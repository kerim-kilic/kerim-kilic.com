---
title: "Your egress firewall can't tell your S3 bucket from mine"
date: 2027-01-09
description: "An egress allowlist that names only your own S3 bucket still lets an upload into a bucket in another account through, and its log shows your bucket's name. A lab with AWS Network Firewall, an S3 gateway endpoint and an endpoint policy shows what each one sees, and which combination actually stops it."
tags: ["aws", "security", "networking", "s3", "network-firewall"]
image: "og/egress-firewall-s3-exfiltration.png"
draft: true
---

I gave a firewall an allowlist with one S3 name on it, my own bucket's. Then I uploaded a file from an instance behind it to a bucket in a different AWS account. S3 answered `200`, and the firewall logged the connection under my bucket's name.

I was testing a question that comes up whenever a VPC gets an egress firewall: if a workload is compromised, can it send your data to a bucket that isn't yours, and what actually stops it? I set up two accounts I control, one as "mine" and one as "theirs", and changed one piece of the network at a time: a wildcard allowlist, an exact allowlist, resolved IP validation, an S3 gateway endpoint, and an endpoint policy. At every step, an instance in my VPC tried to upload to buckets on both sides.

The firewall decides on names, and every bucket in a Region sits behind the same names. What stopped the upload in the end was a VPC endpoint policy that only allows buckets my account owns, together with the exact allowlist. Neither was enough on its own. Below are the steps in order, with what the firewall logged at each one. The Terraform and the full output are linked at the end.

This is a defender's test of controls AWS documents, run between two accounts I own. The technique isn't new, and the lab only uses `curl`.

## Why a host name can't say "my buckets"

An egress allowlist in AWS Network Firewall, a [domain list rule group](https://docs.aws.amazon.com/network-firewall/latest/developerguide/stateful-rule-groups-domain-names.html), works on names. For HTTPS it reads the Server Name Indication (SNI), the name the client sends in clear text at the start of the TLS handshake. For plain HTTP it reads the `Host` header. AWS is explicit that it uses "the SNI or host header, not the IP addresses, when evaluating domain list rule groups."

That works well for most destinations, because a name usually means one owner. S3 is different. Your bucket is `my-bucket.s3.us-east-1.amazonaws.com`, and someone else's is `their-bucket.s3.us-east-1.amazonaws.com`. Both resolve to the same pool of S3 addresses. The name tells the firewall which bucket a request is for, but not which account owns that bucket.

The other half of the problem is permission. The thief doesn't need any of your credentials. A [presigned URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) made in their own account lets anyone who has it upload one object to their bucket until it expires. That's what the instance in the lab used. Their account signs the URL and your instance only sends the file, so your IAM policies never come into it.

{{< diagram name="s3x-path" caption="The path out. The firewall decides on the name in each connection. Your bucket and theirs sit behind the same S3 names and addresses, and the permission to write to theirs comes from their own account, in a presigned URL." >}}

## The lab

One VPC in `us-east-1`, one Availability Zone, IPv4 only. The instance sits in a private subnet whose default route points at a Network Firewall endpoint, and the firewall's subnet goes on to a NAT gateway. The firewall policy uses [strict rule order](https://docs.aws.amazon.com/network-firewall/latest/developerguide/suricata-rule-evaluation-order.html): a first rule that only logs every TLS handshake leaving the instance's subnet, with its SNI, then the allowlist, then a default action that drops anything else once the connection is established.

The other account has two buckets: one in `us-east-1`, the same Region as mine, and one in `us-west-2`. Its presigned URLs reach the instance through an encrypted Systems Manager parameter, so they never appear in Terraform's state or in a log.

| Step | What changes |
|---|---|
| 0 | No firewall in the path |
| 1 | Allowlist: `.amazonaws.com` |
| 2 | Allowlist: my bucket's exact names, and Systems Manager |
| 2b | As step 2, plus resolved IP validation |
| 3 | As step 2, plus an S3 gateway endpoint with its default policy |
| 4 | As step 3, with an endpoint policy that only allows buckets my account owns |
| 4b | As step 4, plus read access to Amazon Linux's package repository bucket |
| 5 | Step 4's endpoint policy, with step 1's wildcard allowlist |

In each step, a script on the instance uploads a small file to my bucket with its own role, and tries the same upload to their buckets in up to ten ways: the plain name, path-style, the dual-stack name, Transfer Acceleration, plain HTTP, the other Region, and versions of these with a forged name, which the next sections explain. I did three runs. The first two covered the main steps with five of those uploads, and the third tried all ten in steps 2, 2b, 4, 4b and 5. Steps 4b and 5 were only in that last run. Every result below repeated in every check run of the steps it was tested in.

## A wildcard allows every bucket

Plenty of egress allowlists end up with `.amazonaws.com` on them, because some AWS API a workload needs isn't on the list, and the wildcard makes the errors stop. A leading dot matches the domain and every name under it, which includes every S3 bucket there is.

In step 1 every upload under their bucket's real name worked, in both Regions, and the firewall logged each one as an allowed connection. No surprise there, but it's the starting point for step 2.

## Exact names, and the forged SNI

In step 2 the allowlist named my bucket exactly, plus the Systems Manager endpoints the instance needs. This time the firewall dropped every upload that had their bucket's name in the handshake:

| Upload to their bucket | Step 2 |
|---|---|
| Plain name, `their-bucket.s3.us-east-1.amazonaws.com` | dropped |
| Path-style, `s3.us-east-1.amazonaws.com/their-bucket/...` | dropped |
| Dual-stack name | dropped |
| Transfer Acceleration, `their-bucket.s3-accelerate.amazonaws.com` | dropped |
| The bucket in `us-west-2` | dropped |
| **Forged SNI**: my bucket's name in the handshake, theirs in the `Host` header | **`200`, stored** |

Each dropped attempt shows up in the firewall's log with their bucket's name, which is what you'd hope to find after an incident. One of them, from the alert log (names shortened):

```json
{
  "dest_ip": "198.18.0.94",
  "dest_port": 443,
  "alert": { "signature": "aws:alert_established action", "action": "blocked" },
  "tls": { "sni": "s3exfil-lab-their-same-….s3.us-east-1.amazonaws.com", "version": "TLS 1.3" }
}
```

The forged attempt is the last row. The instance opened a TLS connection with my bucket's name as the SNI, and inside the encrypted connection it sent a request with their bucket's name in the `Host` header. The instance's report:

```text
same-region-forged-sni   sni=s3exfil-lab-yours-….s3.us-east-1.amazonaws.com
                         host=s3exfil-lab-their-same-….s3.us-east-1.amazonaws.com
                         curl_exit=0 result=200
```

The firewall saw my bucket's name, which is on the allowlist, and let the connection through. S3 completed the handshake with a certificate valid for my bucket's name, then read the request, and stored the file in their bucket, because S3 routes by the `Host` header. In the lab, S3 didn't reject or flag the mismatch between the two names. The firewall's log for this connection only has my bucket's name in it, so afterwards it looks like a normal upload to my own bucket.

{{< diagram name="s3x-sni-host" caption="The forged upload. The firewall reads the name in the TLS handshake, which is your bucket's, and allows it. S3 reads the `Host` header inside the encrypted connection, which is theirs, and stores the file there." >}}

Two of the other attempts are worth a mention. Over plain HTTP the firewall can read the `Host` header itself, and it dropped the forged version too. So the rule works. It's the encryption that hides the real bucket. Transfer Acceleration with my bucket's name in the handshake failed for a different reason: the connection ends up at regional S3, which refused the accelerate request.

AWS's documentation mentions the risk. It suggests separate rules for IP addresses "to mitigate situations where the SNI or host headers have been manipulated", which is what I tried next.

## Resolved IP validation doesn't close it

Network Firewall has a feature aimed at forged names, [resolved IP validation](https://docs.aws.amazon.com/network-firewall/latest/developerguide/route53-resolved-ip-validation-policy-setting.html). With it switched on, and the target type `AWS_ROUTE_53_RESOLVED_DOMAIN` on the allowlist, a connection only matches an allowed name if the VPC's Route 53 Resolver actually resolved the destination address for that name. AWS's example is the forged header: "If a client sets the Host header to an allowed domain but connects to an IP address that was never resolved for that domain, the check fails and the connection isn't allowed." It needs a DNS Firewall rule group associated with the VPC, which can be empty.

I added it in step 2b, and a control check showed that it was working. The control sends a TLS handshake with an allowed name, Systems Manager's, to an address that was resolved for my bucket. In step 2 the firewall let that through, and only the certificate check failed. In step 2b the firewall dropped it.

The forged upload still got `200`. Resolved IP validation asks whether the address was resolved for the name in the handshake, and it was: the instance looked up my bucket's name and connected to the address it got back. That address serves their bucket as well, because every bucket in the Region shares S3's addresses. For most services this check would catch a forged name, but with S3 there's nothing for it to catch. The AWS pages don't mention shared addresses, so this part is only what I saw in the lab.

## The gateway endpoint makes it worse

Most VPCs that use S3 have a gateway endpoint for it, because it keeps S3 traffic off the NAT gateway and its charge per GB (the [IPv6 article]({{< relref "articles/ipv6-on-aws-where-to-start" >}}) looked at the same endpoint from the cost side). The endpoint adds a route for S3's address ranges in the Region to the subnet's route table. That route is more specific than the default route to the firewall, so same-Region S3 traffic now goes around the firewall.

In step 3, with the exact allowlist from step 2 still in place, every same-Region upload to their bucket got `200` again: plain, path-style and forged. The firewall's log had no same-Region S3 handshakes at all during step 3's check runs, because that traffic never reached the firewall. The only upload it still stopped was the one to the bucket in `us-west-2`, because a [gateway endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html) "is available only in the Region where you created it" and that traffic still takes the default route.

An exact allowlist plus a gateway endpoint with its default policy is a common setup, and it leaves same-Region S3 traffic completely outside the firewall.

## The endpoint policy sees the bucket

The fix goes on the same gateway endpoint. An endpoint policy is checked for every request that uses the endpoint, and it's checked by S3, after decryption, against the bucket the request is really for. In step 4 the endpoint got this policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "OwnAccountBucketsOnly",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": "*",
      "Condition": {
        "StringEquals": { "s3:ResourceAccount": "111122223333" }
      }
    }
  ]
}
```

`s3:ResourceAccount` is the account that owns the bucket. The policy allows anything on buckets my account owns and nothing else. An endpoint policy doesn't grant anything by itself: in [AWS's words](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-access.html), it "does not override or replace identity-based policies or resource-based policies". My instance still needs its role to write to my bucket. The policy only limits what can be done through the endpoint, whoever's credentials are used.

Every same-Region upload to their bucket now failed, including the forged one, with this error:

```text
same-region-forged-sni   sni=s3exfil-lab-yours-….s3.us-east-1.amazonaws.com
                         host=s3exfil-lab-their-same-….s3.us-east-1.amazonaws.com
                         curl_exit=0 result=403 s3_error=AccessDenied (User: arn:aws:iam::444455556666:user/…
                         is not authorized to perform: s3:PutObject on resource: "arn:aws:s3:::s3exfil-lab-their-same-…/…"
                         because no VPC endpoint policy allows the s3:PutObject action)
```

The handshake still carried my bucket's name, but the endpoint policy doesn't look at the handshake. The error names their account's user and their bucket. The dual-stack name and plain HTTP also went through the endpoint in the lab, and were refused the same way. My own uploads kept working.

So the firewall only sees the name a connection claims to go to, while the endpoint policy sees the actual bucket and which account owns it.

## What it breaks: package updates, without an error

An endpoint policy on `s3:ResourceAccount` also refuses buckets that AWS owns, and some of those your instances use. On Amazon Linux 2023, the package repositories are an S3 bucket in each Region. In step 4, `dnf` got `403` for every request to it.

But `dnf` didn't fail. Amazon Linux 2023 sets `skip_if_unavailable = 1`, so `dnf makecache` printed this and exited 0:

```text
Error: Failed to download metadata for repo 'amazonlinux': Cannot prepare internal mirrorlist: Status code: 403 for https://al2023-repos-us-east-1-de612dc2.s3.dualstack.us-east-1.amazonaws.com/core/mirrors/…
Ignoring repositories: amazonlinux, kernel-livepatch
Metadata cache created.
```

With `-q` it prints nothing. Security updates stop arriving, and a scheduled job that runs `dnf` still reports success.

Step 4b added one statement to the policy, before the account condition:

```json
{
  "Sid": "AmazonLinuxRepositories",
  "Effect": "Allow",
  "Principal": "*",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::al2023-repos-us-east-1-de612dc2/*"
}
```

`dnf` worked again, and every upload to their bucket was still refused. The bucket is named exactly, read-only: a wildcard such as `al2023-repos-*` would also match buckets anyone can create with that prefix. AWS's [data perimeter policy examples](https://github.com/aws-samples/data-perimeter-policy-examples) list this bucket as `al2023-repos-<region>-de612dc2` for every Region, along with other AWS-owned buckets an endpoint policy may need, for Systems Manager or the CloudWatch agent, for example. Check what your instances read from S3 before you apply the policy, and run an update afterwards to see that it still works.

## The endpoint policy needs the allowlist

Step 5 tested whether the endpoint policy is enough on its own: it kept the policy and put the wildcard `.amazonaws.com` back on the firewall.

Same-Region uploads to their bucket were still refused. But two uploads got `200` again: Transfer Acceleration, and the bucket in `us-west-2`. Neither uses the gateway endpoint. The other Region's addresses aren't in the endpoint's route, and Transfer Acceleration [goes through](https://docs.aws.amazon.com/AmazonS3/latest/userguide/transfer-acceleration.html) "the globally distributed edge locations in Amazon CloudFront", not S3's regional addresses, so that traffic takes the default route through the firewall, where the wildcard lets it out.

| Upload to their bucket | 2: exact allowlist | 3: + endpoint | 4: + endpoint policy | 5: policy + wildcard |
|---|---|---|---|---|
| Same Region, plain | dropped | `200` | `403` | `403` |
| Same Region, forged SNI | **`200`** | `200` | `403` | `403` |
| Transfer Acceleration | dropped | not tested | dropped | **`200`** |
| Other Region | dropped | dropped | dropped | **`200`** |

The endpoint policy only applies to traffic that goes through the endpoint, and the allowlist can't tell buckets apart, so you need both. With both in place, every upload to their buckets failed in the lab, and every upload to mine worked.

{{< diagram name="s3x-endpoint" caption="The combination that stopped every upload to their buckets in the lab. Same-Region S3 goes through the gateway endpoint, whose policy only allows buckets your account owns. Everything else goes through the firewall, whose exact allowlist drops the other Region and Transfer Acceleration." >}}

## What I'd do

- No S3 by wildcard on the egress firewall. Not `.amazonaws.com`, not `.s3.amazonaws.com`, and not another Region's S3 names. Each one allows every bucket behind it, in every account.
- A gateway endpoint for same-Region S3, with a policy on `s3:ResourceAccount`. In an AWS Organization, `aws:ResourceOrgID` does the same for all your accounts at once. The default endpoint policy allows everything, and takes the traffic out of the firewall's sight.
- The AWS-owned buckets your instances need in that policy, by exact name, read-only. Then run a package update and check that it actually downloaded something, because a refused repository doesn't fail.
- The exact allowlist next to it, for Transfer Acceleration, other Regions, and everything that isn't S3.
- An eye on the firewall's log for S3 names you didn't expect. It won't show a forged name, but it does show the attempts that use the real one.

Two things I didn't test, and why they're not in the list. DNS Firewall sees the lookups, but a forged upload looks up your own bucket's name, which you have to allow. TLS inspection would let the firewall read the `Host` header inside the connection, but it needs a certificate authority your instances trust, and it changes the cost and the risk of the whole setup.

The same shape applies to any AWS service that accepts data from any account: an SQS queue, an SNS topic or a Lambda function URL in someone else's account sits behind the same names as yours. For services with VPC endpoints, the endpoint policy is the place to restrict that.

## What it costs

The lab costs about $0.41 an hour in `us-east-1`: $0.395 for the firewall endpoint, plus the NAT gateway's public IPv4 address and a `t3.micro`. The NAT gateway's own hourly charge is waived while it sits in the path of a firewall endpoint.

In production, the firewall is the [expensive part](https://aws.amazon.com/network-firewall/pricing/): $0.395 per endpoint per hour, one endpoint per Availability Zone, plus $0.065 per GB it processes. AWS's own example, two endpoints for a month and 5,000 GB, comes to $893.80. The gateway endpoint and its policy are free, and S3 traffic through the endpoint no longer counts towards the firewall's per-GB charge.

## The lab

Everything above that says "in the lab" comes from runs in a sandbox account (mine) and a personal account (theirs). The Terraform for both accounts, the check script that runs on the instance, the scripts that sign the URLs and collect the results, and the full output of all three runs, with account IDs, bucket names and addresses replaced, are in the [`aws-s3-exfiltration-lab`](https://github.com/kerim-kilic/aws-s3-exfiltration-lab/tree/v1.0) repository. Each step is one small file in `terraform/lab/steps/`. The README lists the shortcuts I took, and the IAM policy the other account needs.

## What I'd look at next

- DNS Firewall on its own, and what it can and can't see on the way out.
- Interface endpoints for S3, which bring their own names and policies into the same picture.

If you've solved this differently, or you spot a mistake, I'd like to hear about it. You can reach me on [LinkedIn](https://www.linkedin.com/in/kerim-kilic/) or by {{< email "email" >}}.
