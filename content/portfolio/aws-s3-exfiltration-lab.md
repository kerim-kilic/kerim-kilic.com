---
title: "S3 exfiltration lab: testing an egress firewall on AWS"
description: "A small, short-lived lab with two AWS accounts that tries to upload a file past AWS Network Firewall to a bucket in the other account, and records which controls stop it."
stack: ["AWS Network Firewall", "Amazon S3", "VPC endpoints", "Route 53 Resolver", "Terraform", "Bash", "Python", "GitHub Actions"]
weight: 4
date: 2027-01-09
draft: true
---

## Overview

A lab I built to test the claims in the article [Your egress firewall can't tell your S3 bucket from mine]({{< relref "articles/egress-firewall-s3-exfiltration" >}}). It puts an instance behind an egress allowlist and has it upload a small file to a bucket in its own account and to buckets in a second account, both accounts being mine. The network changes one piece at a time, and each step tries the uploads again. The code and the full output of my three runs are in the [`aws-s3-exfiltration-lab`](https://github.com/kerim-kilic/aws-s3-exfiltration-lab) repository.

## How it's set up

- Terraform builds both sides. Mine is a VPC with Network Firewall, a NAT gateway and one `t3.micro` instance running Amazon Linux 2023; theirs is two buckets, one in the same Region and one in another. Each of the eight steps is a small file of settings: no firewall, a wildcard allowlist, an exact one, resolved IP validation, an S3 gateway endpoint, and three combinations with an endpoint policy.
- A Bash script on the instance runs every three minutes. It uploads to my bucket with the instance's role, and to theirs with presigned URLs in up to ten ways: the plain name, path-style, the dual-stack name, Transfer Acceleration, plain HTTP, the other Region, and versions with a forged name. It also checks whether package updates still work.
- The presigned URLs are signed in the other account and reach the instance through an encrypted Systems Manager parameter, so they stay out of Terraform's state and the logs.
- Collection scripts save each step's network settings, the instance's reports and the firewall's logs. A Python script then replaces account IDs, bucket names, credentials and public addresses before anything is published.
- GitHub Actions checks the Terraform and the scripts, runs the tests for the scrubber and the URL signer, and scans for secrets on every push, without AWS credentials.

## What it showed

An allowlist with only my bucket's exact names still let an upload into the other account's bucket through, when the TLS handshake carried my bucket's name and the encrypted request carried theirs. Resolved IP validation didn't stop it, and a gateway endpoint with its default policy took same-Region S3 traffic around the firewall altogether. An endpoint policy that only allows buckets my account owns stopped every same-Region upload, and the exact allowlist stopped the rest. That policy also blocked Amazon Linux's package repositories, and `dnf` skipped them without failing, until I allowed that one bucket by name. The lab costs about $0.41 an hour while it runs, and everything is destroyed at the end.
