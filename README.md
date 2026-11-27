# AWS EC2 to Amazon S3 Access Using an IAM Role

A hands-on AWS lab demonstrating how an Amazon EC2 instance can access Amazon S3 using an IAM role instead of storing long-term AWS access keys on the server.

## Project objective

Configure an EC2 instance to access S3 securely through an IAM role, then verify the access from the AWS CLI.

## Architecture

![EC2 to S3 IAM role architecture](assets/ec2-to-s3-iam-role-architecture.svg)

**High-level flow**

1. An IAM role is created for the EC2 use case.
2. The role is attached to the EC2 instance.
3. The EC2 instance obtains temporary credentials through its instance profile.
4. The AWS CLI on the instance uses those credentials to call Amazon S3.
5. S3 returns the bucket listing when the role is authorized.

## Lab environment

| Component | Configuration |
|---|---|
| EC2 AMI | Amazon Linux 2023 (64-bit) |
| Instance type | `t3.micro` |
| EC2 instance | `user_server_Merlin` |
| IAM role | `Custom_EC2_to_S3` |
| Role trusted service | EC2 |
| Permission policy used in this lab | `AmazonS3FullAccess` |
| Verification command | `aws s3 ls` |

Values not captured in the lab notes (such as key-pair name, security-group rules, subnet ID, and exact bucket names) are intentionally not specified.

## What I practised

- Creating an IAM user and granting EC2 access.
- Creating an IAM group and adding a user.
- Exploring managed and customer-managed IAM policies.
- Launching an EC2 instance on Amazon Linux 2023.
- Creating an IAM role trusted by the EC2 service.
- Attaching the role to an existing EC2 instance.
- Verifying S3 access from the EC2 terminal with AWS CLI.

## Key learning

Before the role was attached, running `aws s3 ls` returned an error indicating that credentials could not be found. After attaching the EC2 role, the same command successfully listed the available S3 buckets.

This demonstrates role-based access: the instance uses temporary credentials made available through the EC2 instance profile rather than requiring long-term access keys to be saved on the server.

## Important security note

This lab used `AmazonS3FullAccess` to demonstrate the connection. That policy grants broad S3 permissions and should not be copied into a production environment without review. For real workloads, create a least-privilege policy that grants only the specific S3 actions and bucket/object resources required.

## Repository contents

- [Practical steps](PRACTICAL_STEPS.md) — console workflow and terminal verification.
- [Architecture diagram](assets/ec2-to-s3-iam-role-architecture.svg) — visual request and credential flow.

## Evidence and scope

This documentation reflects the steps and results recorded during the lab. It does not claim that a new S3 bucket was created; the verification command listed buckets already available to the account.

---

**Learning approach:** Learn • Practise • Document • Build • Share
