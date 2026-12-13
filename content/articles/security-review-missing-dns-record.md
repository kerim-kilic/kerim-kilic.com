---
title: "The only real gap on my static site was a missing DNS record"
date: 2026-12-13
description: "I reviewed my own website: the AWS setup, the deploy pipeline, the headers and the DNS. Nothing in AWS or the pipeline was exploitable. The gap was a DMARC record that didn't exist, and fixing it turned up a few things I didn't expect."
tags: ["security", "dns", "email", "aws", "cloudfront"]
image: "og/security-review-missing-dns-record.png"
draft: false
---

In November I reviewed this website the way I'd review someone else's: the Terraform, the deploy pipeline, the IAM policies, the CloudFront function, the response headers and the public DNS. I've written up [how it's built]({{< relref "articles/how-this-website-works" >}}) and the repository is public, so I wanted to know what someone else would find. It wasn't a penetration test: I read the code and the live configuration, and checked what the site and its DNS return. Nothing in AWS or the pipeline was exploitable. The one real gap was a DNS record that didn't exist.

There was no DMARC record. Anyone could send mail claiming to be from my domain, and whether it was delivered was up to each receiver. Since the record went in, the reports have shown mail from two servers that aren't mine. The second one, on 9 December, was quarantined. The policy has been `p=reject` since 12 December.

## Four records, and what each one doesn't do

I added DKIM, DMARC, CAA and DNSSEC on the same day. Each one did less than I'd assumed.

| Record | What it does | What it doesn't do |
|---|---|---|
| DKIM | Shows when a signed message was changed on the way | Stop forgery on its own: a forger signs with their own domain |
| DMARC | Stops mail from my domain that passes neither SPF nor DKIM for it, once the policy is `quarantine` or `reject` | Anything at `p=none`, which only reports. Or stop lookalike domains |
| CAA | Stops CAs I haven't listed from issuing certificates, as long as they follow the rules | Stop a CA that ignores it, or the CAs my DNS provider adds for me |
| DNSSEC | Stops forged answers for my zone, at resolvers that validate | Cover the addresses behind `www`: its CNAME is signed, but it points into CloudFront's unsigned zone. Or encrypt anything |

The lines that prove each one is working:

```text
dkim=pass header.i=@kerim-kilic.com header.s=google
dmarc=pass (p=REJECT sp=REJECT dis=NONE)
kerim-kilic.com.  300  IN  CAA  0 issue "amazon.com"
;; flags: qr rd ra ad
```

I didn't go straight to `reject`. DMARC ran at `p=none` for two weeks, which only collects reports, then at `quarantine` for two weeks, then `reject`. The reports arrive as zipped XML from each mail provider, and a short script turned them into a list of who sends mail as my domain and whether it passes.

## What surprised me

- Gmail showed `dkim=pass` before I had set DKIM up. Without a key of its own, the domain's mail was signed by a Google domain ending in `gappssmtp.com`. That pass doesn't align with my domain, so DMARC can't use it.
- My first test to Outlook passed SPF, DKIM, DMARC and Microsoft's own spoofing check, and still went to Junk, most likely because the sender was new and the body was one word.
- The first reports showed my home server sending a daily notification from a subdomain, straight to Gmail, with neither SPF nor DKIM. Subdomains inherit the policy unless you set `sp=`, so `quarantine` would have sent my own alerts to spam. I moved it to send through Google first.
- [Cloudflare served my one CAA record with five more next to it](https://developers.cloudflare.com/ssl/edge-certificates/caa-records/): the CAs it uses for its own certificates, wildcards included. `dig` shows what everyone else sees.
- In the first minute after the DS record appeared, Cloudflare's 1.1.1.1 resolver returned SERVFAIL for 4 of 41 lookups, and still the odd one a quarter of an hour later. After that, none. Undoing DNSSEC is slow: `.com` caches the DS record for a day, so you remove it at the registrar and wait before turning signing off.

## The rest of the review

- A policy that can create IAM roles can usually make itself an administrator. Mine, the one I run Terraform with, can now only create roles that carry a permissions boundary I made by hand.
- The site now sends a Content-Security-Policy. Inline styles looked unavoidable until I counted: 287 style attributes, only 14 distinct values. The policy has allowed none since 18 November.
- Most of the changes are in the [site's repository](https://github.com/kerim-kilic/kerim-kilic.com), pull requests 6 to 15. The pipeline and CI ones are housekeeping.

If I had an hour for a personal domain, I'd do DKIM and DMARC first, CAA next because it takes five minutes, and DNSSEC only once I'd accepted that undoing it takes a day. The quickest check is `dig TXT _dmarc.` followed by your domain.

If you've done this differently, or you spot a mistake, I'd like to hear about it. You can reach me on [LinkedIn](https://www.linkedin.com/in/kerim-kilic/) or by {{< email "email" >}}.
