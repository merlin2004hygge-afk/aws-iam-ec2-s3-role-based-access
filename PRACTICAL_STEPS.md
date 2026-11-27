# Practical Steps: EC2 to S3 Access Using an IAM Role

This guide records the hands-on sequence used in the lab. AWS console labels can change slightly over time.

## 1. Create an IAM user

1. Sign in to the AWS Management Console using the root account for the initial account setup.
2. Open **IAM** and choose **Users**.
3. Create the user `user1`.
4. Configure console access and the password as done in the lab.
5. Finish creating the user.

> Security practice: use the root user only for tasks that require it. Enable MFA on the root account and do not use root for routine administration.

## 2. Grant EC2 permissions to the IAM user

1. Open the new IAM user.
2. Go to **Permissions** → **Add permissions**.
3. Attach the `AmazonEC2FullAccess` managed policy used in this practice lab.
4. Sign in as `user1` using the IAM sign-in URL.
5. Open EC2 and confirm that the user can access the EC2 service.

The initial EC2 access attempt returned **Access Denied**. After the policy was attached, EC2 access was available.

> `AmazonEC2FullAccess` is broad. In a real environment, prefer a custom policy limited to the required EC2 actions and resources.

## 3. Create an IAM group

1. In IAM, open **User groups**.
2. Create a group named `Server_team`.
3. Add `user1` to the group.

Groups help organize users and assign permissions consistently. The exact group policy assignments should be reviewed in the AWS console before treating this lab as a complete access-control design.

## 4. Create the EC2 instance

Using the IAM user with EC2 access:

1. Open **EC2** → **Instances** → **Launch instances**.
2. Set the instance name to `user_server_Merlin`.
3. Select **Amazon Linux 2023 (64-bit)**.
4. Select instance type `t3.micro`.
5. Select or create a key pair.
6. Configure the network, security group, and storage appropriate for the lab.
7. Launch the instance and wait until it is running.

The exact key pair, VPC, subnet, security-group rules, and storage size were not preserved in the lab notes. Use the actual values shown in your AWS account rather than assuming values from this guide.

## 5. Create the EC2-to-S3 IAM role

1. Open **IAM** → **Roles** → **Create role**.
2. Select **AWS service** as the trusted entity.
3. Select **EC2** as the use case.
4. Attach the `AmazonS3FullAccess` policy used for this demonstration.
5. Name the role `Custom_EC2_to_S3`.
6. Review and create the role.

The role's trust relationship allows the EC2 service to assume the role. The attached permission policy determines which S3 actions the role can perform.

## 6. Connect to the EC2 instance

1. Open **EC2** → **Instances**.
2. Select `user_server_Merlin`.
3. Connect using the browser-based EC2 Instance Connect option used in the lab.
4. In the terminal, elevate to a root shell for the demonstrated commands:

```bash
sudo -i
```

## 7. Test before attaching the role

Run:

```bash
aws s3 ls
```

In this lab, the command returned an error indicating that AWS CLI could not locate credentials. This was the expected before-state for the demonstration.

## 8. Attach the IAM role to EC2

1. Return to the EC2 Instances page.
2. Select `user_server_Merlin`.
3. Choose **Actions** → **Security** → **Modify IAM role**.
4. Select `Custom_EC2_to_S3`.
5. Save or update the role attachment.

## 9. Verify access after attaching the role

Return to the EC2 terminal and run:

```bash
aws s3 ls
```

In this lab, the command successfully returned the S3 bucket listing after the role was attached.

This confirms that the AWS CLI on the instance could make the S3 request using the permissions provided through the attached role.

## 10. Understand what happened

- EC2 has an attached IAM role through an instance profile.
- The instance can obtain temporary role credentials from the EC2 instance metadata service.
- AWS CLI can use those credentials when signing AWS service requests.
- S3 evaluates the role's permissions and allows or denies the request.

No long-term IAM user's access keys need to be stored on the EC2 instance for this role-based access pattern.

## IAM user and policy notes from the wider practice session

The session also included an IAM customer-managed policy noted as `custom_policy_merlin`, and a second IAM user named `user2` for a storage-related exercise. The exact policy JSON, resource ARNs, and final permissions assigned to `user2` were not retained in the available notes. Verify those details in the AWS account before documenting them as completed configurations.

## Security improvements for a production design

- Replace `AmazonS3FullAccess` with a least-privilege policy.
- Restrict access to only the required bucket and object paths.
- Grant only required actions, such as listing a specific bucket and reading selected objects, where applicable.
- Avoid storing long-term access keys on EC2.
- Use MFA for human IAM access and avoid routine root-account use.
- Review IAM policies and CloudTrail activity regularly.

## Lab result

| Test | Observed result |
|---|---|
| `aws s3 ls` before role attachment | Credentials could not be located |
| Attach `Custom_EC2_to_S3` to EC2 | Role attachment completed |
| `aws s3 ls` after role attachment | S3 bucket listing returned |

The lab demonstrated EC2-to-S3 access through an IAM role.
