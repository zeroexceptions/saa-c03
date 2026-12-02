# AWS IAM Lab 1 — Assume an IAM role to access S3

## Objective
Understand same-account and cross-account role assumption, identity-based policies, resource-based trust policies, and AWS STS.

## Lab setup
Replace these fictional IDs and bucket name with your own values.

| Resource | Value |
|---|---|
| Account A (resource owner) | `111111111111` |
| Account B (external account) | `222222222222` |
| Account A IAM user | `Developer` |
| Account B IAM user | `ExternalDeveloper` |
| Role in Account A | `S3AccessRole` |
| Private S3 bucket in Account A | `YOUR-LAB-BUCKET` |

Use administrator access for setup only. Use separate IAM user CLI profiles `account-a-user` and `account-b-user` for testing. For this learning exercise, users may have temporary lab access keys; prefer temporary credentials in production. Keep S3 Block Public Access enabled and use SSE-S3 encryption for the lab. Upload a harmless `test.txt` object as administrator.

## Part 1 — Create the role and its permissions (Account A)

IAM → Roles → Create role → Custom trust policy. Use the trust policy from Part 2 initially. Name the role `S3AccessRole`. Under Permissions, create an inline policy with the following JSON (replace the bucket name).

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::YOUR-LAB-BUCKET"
    },
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR-LAB-BUCKET/*"
    }
  ]
}
```

This is an **identity-based policy attached to the role**. It defines what the assumed role can do. The earlier example used `AmazonS3FullAccess`; this lab instead uses least-privilege read access to one bucket.

## Part 2 — Same-account IAM user assumes the role

1. Create `Developer` in Account A. Do not grant direct S3 access or `sts:AssumeRole` permission.
2. In Account A, open IAM → Roles → S3AccessRole → Trust relationships → Edit trust policy.
3. Set the following trust policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"AWS": "arn:aws:iam::111111111111:user/Developer"},
    "Action": "sts:AssumeRole"
  }]
}
```

This is a **resource-based policy on the IAM role**. Directly trusting the same-account IAM user is sufficient to authorize assumption without an identity-based Allow on the user, provided no applicable deny or other governing restriction prevents it.

### Test with AWS CLI

Configure the lab user's credentials with `aws configure --profile account-a-user`. Run:

```sh
aws sts get-caller-identity --profile account-a-user
aws s3 ls s3://YOUR-LAB-BUCKET --profile account-a-user
aws sts assume-role --role-arn arn:aws:iam::111111111111:role/S3AccessRole --role-session-name SameAccountLab --profile account-a-user
```

Expected: direct S3 access fails; AssumeRole succeeds and returns an access key, secret key, session token and expiration. Do not share these credentials.

To let the CLI manage the temporary credentials automatically:

```sh
aws configure set role_arn arn:aws:iam::111111111111:role/S3AccessRole --profile same-role
aws configure set source_profile account-a-user --profile same-role
aws sts get-caller-identity --profile same-role
aws s3 ls s3://YOUR-LAB-BUCKET --profile same-role
aws s3 cp s3://YOUR-LAB-BUCKET/test.txt ./test.txt --profile same-role
```

Expected: caller ARN contains `assumed-role/S3AccessRole/`; listing and download succeed.

### Console alternative
Sign in as Developer → account menu → Switch Role → Account ID `111111111111`, role `S3AccessRole`. The limited role may not have permission to list all buckets in the S3 console, so use the CLI tests above as the definitive test of bucket access.

## Part 3 — Cross-account IAM user assumes the role

1. In Account B, create `ExternalDeveloper` without direct S3 access.
2. In Account A, replace the role trust policy with the following (this replaces the same-account trust for the next test):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"AWS": "arn:aws:iam::222222222222:user/ExternalDeveloper"},
    "Action": "sts:AssumeRole"
  }]
}
```

3. Test assuming the role before granting the external user any identity-based permission. It should fail.
4. In Account B, open IAM → Users → ExternalDeveloper → Add permissions → Create inline policy. Attach:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "sts:AssumeRole",
    "Resource": "arn:aws:iam::111111111111:role/S3AccessRole"
  }]
}
```

Both accounts must authorize the cross-account assumption. The role's S3 permissions remain unchanged.

### Test

Configure the external user's credentials with `aws configure --profile account-b-user`.

```sh
aws configure set role_arn arn:aws:iam::111111111111:role/S3AccessRole --profile cross-role
aws configure set source_profile account-b-user --profile cross-role
aws sts get-caller-identity --profile cross-role
aws s3 ls s3://YOUR-LAB-BUCKET --profile cross-role
aws s3 cp s3://YOUR-LAB-BUCKET/test.txt ./test.txt --profile cross-role
```

Expected: caller is an assumed role in Account A, not an IAM user in Account B. S3 access succeeds without a bucket policy granting Account B access.

Console alternative: sign in as ExternalDeveloper → Switch Role → Account A ID and `S3AccessRole`.

## Part 4 — Trust an entire account instead of a specific user

Replace the trust policy principal with `arn:aws:iam::111111111111:root` to delegate authority to Account A. This does not mean only the root user. An ordinary IAM user now needs an identity-based `sts:AssumeRole` Allow on the role ARN. The same principle applies to Account B's account principal.

## Comparison

| Requirement | Same-account specific user | Cross-account specific user |
|---|---|---|
| Role trust policy | Required | Required |
| User identity-based AssumeRole Allow | Not required | Required |
| Role permission policy for S3 in this lab | Required | Required |
| Direct S3 permissions on user | Not needed | Not needed |
| S3 bucket policy | Not needed | Not needed |
| STS temporary credentials | Yes | Yes |

Flow: IAM user → STS AssumeRole → temporary role credentials → S3.

## Practice challenges

- Remove the cross-account user's AssumeRole permission and retry with a fresh session: expect failure.
- Restore it but remove the user from the trust policy: expect failure on fresh assumption.
- Restore trust but remove the role's S3 policy: assumption should succeed, while S3 access should fail.
- Trust both users by placing both user ARNs in an array under `Principal.AWS`.

Existing STS sessions or cached credentials can affect retests; obtain fresh sessions when testing assumption permissions. IAM changes can take time to propagate. Examples assume no explicit denies, restrictive organization policies, session policies, or other applicable restrictions.

## Cleanup
Remove lab IAM policies, role, users and access keys; delete the lab object and bucket if no longer needed. Remove lab CLI profiles and securely delete downloaded files and temporary credentials. S3 storage and requests may incur small charges.

## Official references
- [STS AssumeRole](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html)
- [IAM cross-account resource access](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies-cross-account-resource-access.html)
- [CLI role profiles](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-role.html)
