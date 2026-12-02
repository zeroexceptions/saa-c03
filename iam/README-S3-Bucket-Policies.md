# AWS IAM Lab 2 — S3 bucket policies: same account vs cross account

## Objective
Give IAM users direct access to an S3 bucket using a resource-based policy, without creating or assuming an IAM role. Compare this with the role-assumption lab.

## Lab setup

| Resource | Value |
|---|---|
| Account A (bucket owner) | `111111111111` |
| Account B (external account) | `222222222222` |
| Account A user | `Developer` |
| Account B user | `ExternalDeveloper` |
| Account A private bucket | `YOUR-LAB-BUCKET` |

Replace fictional IDs and the bucket name with your actual values. Create the users before referring to their ARNs. Create a general-purpose S3 bucket in Account A using default Bucket owner enforced Object Ownership, SSE-S3 encryption, and Block Public Access enabled. Upload `test.txt` as administrator. Use separate CLI profiles `account-a-user` and `account-b-user` for testing; neither should have other S3 permissions initially. Never use root credentials for these tests.

The examples grant only listing and reading. They do not make the bucket public.

## Part 1 — Same-account user accesses the bucket directly

Flow: Developer (Account A) → S3 bucket (Account A).

1. Create the IAM user `Developer` in Account A with no direct S3 permission policy.
2. In Account A, go to S3 → YOUR-LAB-BUCKET → Permissions → Bucket policy → Edit.
3. Paste and save this resource-based policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowSameAccountList",
      "Effect": "Allow",
      "Principal": {"AWS": "arn:aws:iam::111111111111:user/Developer"},
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::YOUR-LAB-BUCKET"
    },
    {
      "Sid": "AllowSameAccountRead",
      "Effect": "Allow",
      "Principal": {"AWS": "arn:aws:iam::111111111111:user/Developer"},
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR-LAB-BUCKET/*"
    }
  ]
}
```

### Why this works
The bucket policy directly grants the named same-account IAM user access. A separate identity-based Allow on that user is not required. An applicable explicit Deny still overrides an Allow.

Alternatively, a same-account identity-based Allow granting these S3 actions can work without a bucket policy, provided no other applicable restriction denies it.

### Test

Configure the user CLI profile with `aws configure --profile account-a-user`.

```sh
aws sts get-caller-identity --profile account-a-user
aws s3 ls s3://YOUR-LAB-BUCKET --profile account-a-user
aws s3 cp s3://YOUR-LAB-BUCKET/test.txt ./test.txt --profile account-a-user
```

Expected: the caller is the IAM user; listing and download succeed. No AssumeRole request is necessary.

## Part 2 — Cross-account IAM user accesses the bucket directly

Flow: ExternalDeveloper (Account B) → S3 bucket (Account A).

### Step 1 — Account A: grant the external user access in the bucket policy

Replace the Part 1 bucket policy with this one (or merge the statements if you want both users to retain access):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowExternalList",
      "Effect": "Allow",
      "Principal": {"AWS": "arn:aws:iam::222222222222:user/ExternalDeveloper"},
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::YOUR-LAB-BUCKET"
    },
    {
      "Sid": "AllowExternalRead",
      "Effect": "Allow",
      "Principal": {"AWS": "arn:aws:iam::222222222222:user/ExternalDeveloper"},
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR-LAB-BUCKET/*"
    }
  ]
}
```

This is not sufficient by itself because the requester belongs to a different account.

### Step 2 — Account B: grant S3 access in the IAM user's identity policy

IAM → Users → ExternalDeveloper → Add permissions → Create inline policy → JSON:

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

Notice: the identity policy has no `Principal` field. Its principal is the user to which it is attached. Both policies must authorize the requested action on the requested resource.

### Step 3 — Test

Configure the external user CLI profile with `aws configure --profile account-b-user`.

```sh
aws sts get-caller-identity --profile account-b-user
aws s3 ls s3://YOUR-LAB-BUCKET --profile account-b-user
aws s3 cp s3://YOUR-LAB-BUCKET/test.txt ./test.txt --profile account-b-user
```

Expected: the caller remains an IAM user in Account B. Listing and download succeed once both policies allow them. Try the commands before Step 2 as well; they should fail at that point.

The S3 console may require extra permissions such as `s3:ListAllMyBuckets`, and it may not display external buckets in the normal bucket list. Use the CLI commands above to test the actual permissions without granting unrelated access.

## Part 3 — Understand bucket ARN vs object ARN

| Action | Correct resource ARN |
|---|---|
| `s3:ListBucket` | `arn:aws:s3:::YOUR-LAB-BUCKET` |
| `s3:GetObject` | `arn:aws:s3:::YOUR-LAB-BUCKET/*` |
| `s3:PutObject` | `arn:aws:s3:::YOUR-LAB-BUCKET/*` |
| `s3:DeleteObject` | `arn:aws:s3:::YOUR-LAB-BUCKET/*` |

For optional write practice, add `s3:PutObject` to the object-level statement in the relevant policies (both for cross-account access). Then upload a harmless lab file. Do not grant DeleteObject unless needed.

## Part 4 — Same-account vs cross-account direct access

| Configuration (specific IAM user) | Same account | Cross account |
|---|---|---|
| Bucket policy Allow only | Allowed | Denied |
| User identity policy Allow only | Allowed | Denied |
| Both policies Allow | Allowed | Allowed |
| Neither policy Allows | Denied | Denied |
| Applicable explicit Deny | Denied | Denied |

This table assumes a bucket owned by Account A, no other permission grants or governing restrictions, and the bucket/object setup described above.

## Part 5 — Bucket policy vs role trust policy

| Concept | Direct bucket policy access | IAM role assumption |
|---|---|---|
| Resource-based policy attached to | S3 bucket | IAM role |
| Action in resource policy | `s3:GetObject`, `s3:ListBucket` | `sts:AssumeRole` |
| Cross-account user identity policy | Allow S3 actions on bucket/object ARNs | Allow `sts:AssumeRole` on role ARN |
| Role permission policy | Not needed | Grants S3 actions in our role lab |
| Caller accessing S3 | Original IAM user | Assumed-role session |
| STS AssumeRole | Not needed | Needed |
| Bucket policy in cross-account example | Needed for direct access | Not needed when role and bucket are in Account A |

`aws sts get-caller-identity` is only used to verify the caller; it does not assume a role or change credentials. Direct access can also use temporary credentials obtained through other mechanisms; the key distinction is that no AssumeRole operation is required here.

## Practice challenges

1. Same account: remove the bucket policy and add the equivalent identity-based S3 policy to Developer. Confirm access still works.
2. Cross account: remove the user's S3 identity policy while keeping the bucket policy. Confirm access fails.
3. Restore the user policy and remove the bucket policy. Confirm cross-account access fails.
4. Restore both policies and remove only `s3:GetObject` from one of them. Listing should succeed; downloading should fail.

Keep Block Public Access enabled. Fixed, specific IAM user grants are not public grants. SSE-KMS-encrypted objects can require additional KMS permissions and key-policy authorization; use SSE-S3 for this lab. IAM propagation, SCPs, RCPs, endpoint policies, explicit denies and other applicable restrictions can affect results.

## Exam memory trick
- Same account: identity-based OR resource-based Allow can be sufficient.
- Cross account: identity-based AND resource-based authorization is generally needed for direct access.
- IAM role trust policy authorizes role assumption; S3 bucket policy authorizes S3 operations.
- Cross-account direct S3 access and cross-account role assumption are different designs.

## Cleanup
Remove the lab bucket policy, test IAM policies, lab users and access keys. Delete lab objects and the bucket if no longer needed. Remove lab CLI profiles and downloaded files. S3 storage and requests may incur small charges.

## Official references
- [IAM policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [Cross-account policy evaluation](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic-cross-account.html)
- [S3 cross-account bucket permissions walkthrough](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-walkthroughs-managing-access-example2.html)
- [S3 bucket policy examples](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-bucket-policies.html)
