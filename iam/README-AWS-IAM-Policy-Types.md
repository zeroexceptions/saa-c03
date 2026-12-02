# AWS IAM Policy Types

A practical reference for AWS IAM, cross-account access, security guardrails, and Solutions Architect exam preparation.

## Overview

| Policy type | Grants access? | Applied to |
|---|---|---|
| Identity-based | Yes | IAM user, group, role |
| Resource-based | Yes | Resource (including role trust policy) |
| VPC endpoint | Not independently | VPC endpoint |
| Permissions boundary | No | IAM user or role |
| Service control policy (SCP) | No | Organization root, OU, account |
| Resource control policy (RCP) | No | Organization root, OU, account |
| Access control list (ACL) | Yes | Supported resource |
| AWS RAM resource share | Enables sharing | Supported shared resource |
| Session policy | No | Temporary session |
| Scope down policy | No | Derived temporary credentials |

Examples use Account A (`111111111111`), Account B (`222222222222`), IAM user `Developer`, and S3 bucket `company-data`. Replace placeholders with your own values. CLI examples use Bash and AWS CLI v2. Use a sandbox account and least privilege. The examples are illustrative, not live-tested. Unless stated otherwise, outcomes assume no other grants or restrictions.

## 1. Identity-based policies

**Purpose:** Define what an IAM identity can do. Attach an AWS managed policy, customer managed policy, or inline policy to a user, group, or role as appropriate.

**Example:** Allow a developer to list a bucket and read/write its objects, but not delete them.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {"Effect": "Allow", "Action": "s3:ListBucket", "Resource": "arn:aws:s3:::company-data"},
    {"Effect": "Allow", "Action": ["s3:GetObject", "s3:PutObject"], "Resource": "arn:aws:s3:::company-data/*"}
  ]
}
```

Save as `identity-policy.json` and attach as an inline user policy:

```bash
aws iam put-user-policy --user-name Developer \
  --policy-name CompanyDataAccess --policy-document file://identity-policy.json
```

Result: list, download and upload are allowed; delete is implicitly denied. An implicit deny is not an explicit prohibition if another applicable policy grants access.

**Remember:** What can this identity do?

## 2. Resource-based policies

**Purpose:** Define who can access a resource. Examples include S3 bucket policies and IAM role trust policies.

### S3 bucket policy

Account A allows a developer in Account B to read objects.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"AWS": "arn:aws:iam::222222222222:user/Developer"},
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::company-data/*"
  }]
}
```

Save as `bucket-policy.json`; run in Account A:

```bash
aws s3api put-bucket-policy --bucket company-data --policy file://bucket-policy.json
```

Account B must also grant the developer `s3:GetObject` on the same object ARN. Encryption with a customer-managed KMS key may require additional KMS permissions.

### IAM role trust policy

Account A trusts the developer in Account B to assume `S3AccessRole`.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"AWS": "arn:aws:iam::222222222222:user/Developer"},
    "Action": "sts:AssumeRole"
  }]
}
```

In Account B, attach this identity policy to the developer:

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

```bash
aws sts assume-role --role-arn arn:aws:iam::111111111111:role/S3AccessRole \
  --role-session-name DeveloperSession
```

The trust policy controls who assumes the role; the role permissions policy controls what the resulting session can do. The role must already exist and have appropriate permissions attached.

**Remember:** Who can access this resource?

## 3. VPC endpoint policies

**Purpose:** Restrict requests that pass through a VPC endpoint, independently of the permissions needed to access the target resource.

**Example:** An EC2 instance in a private subnet may access only `company-data` through its S3 gateway endpoint.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:*",
    "Resource": ["arn:aws:s3:::company-data", "arn:aws:s3:::company-data/*"]
  }]
}
```

Save as `endpoint-policy.json`:

```bash
aws ec2 modify-vpc-endpoint --vpc-endpoint-id vpce-EXAMPLE \
  --policy-document file://endpoint-policy.json --region us-east-1
```

Even with full S3 identity permissions, requests to other buckets through this endpoint fail. Requests using another route are not governed by this endpoint policy. To enforce endpoint-only access to a bucket, consider a separate bucket policy using `aws:SourceVpce`, carefully preserving administrative access.

**Remember:** Restricts a network access path, not every request from a VPC.

## 4. Permissions boundaries

**Purpose:** Set a ceiling on the permissions an identity-based policy can grant an IAM user or role.

**Example:** Limit a developer to S3 and DynamoDB even if an administrator policy is attached.

```json
{
  "Version": "2012-10-17",
  "Statement": [{"Effect": "Allow", "Action": ["s3:*", "dynamodb:*"], "Resource": "*"}]
}
```

Save as `boundary.json`:

```bash
aws iam create-policy --policy-name DeveloperBoundary --policy-document file://boundary.json
aws iam put-user-permissions-boundary --user-name Developer \
  --permissions-boundary arn:aws:iam::111111111111:policy/DeveloperBoundary
```

If the user has `AdministratorAccess`, S3 and DynamoDB actions remain possible while EC2 and IAM actions are implicitly denied by the boundary. The boundary grants nothing on its own. Certain direct same-account resource-based grants are not limited by an implicit deny in a boundary; explicit denies still apply.

For delegated IAM administration, enforce the required boundary at identity creation and prevent unauthorized removal or modification.

**Remember:** Identity policy intersection with boundary.

## 5. Service control policies (SCPs)

**Purpose:** Apply organization-level guardrails to identities in member accounts.

**Example:** Prevent EC2 termination in production member accounts.

```json
{
  "Version": "2012-10-17",
  "Statement": [{"Sid": "PreventEC2Termination", "Effect": "Deny", "Action": "ec2:TerminateInstances", "Resource": "*"}]
}
```

Save as `scp.json`:

```bash
aws organizations create-policy --name PreventEC2Termination \
  --description "Production EC2 protection" --type SERVICE_CONTROL_POLICY --content file://scp.json
aws organizations attach-policy --policy-id p-EXAMPLE --target-id ou-EXAMPLE
```

Applies to IAM users, ordinary roles, administrators, and root users in affected member accounts. Does not restrict the management account or service-linked roles. Keep the necessary allow policies in the SCP hierarchy; an SCP does not grant permissions.

### Region restriction example (EC2 only)

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Deny", "Action": "ec2:*", "Resource": "*",
    "Condition": {"StringNotEquals": {"aws:RequestedRegion": ["us-east-1", "us-west-2"]}}
  }]
}
```

**Remember:** SCP limits the principal's actions, including actions on resources outside its account.

## 6. Resource control policies (RCPs)

**Purpose:** Apply organization-level guardrails to supported resources in member accounts, including requests from external principals.

**Example:** Deny S3 access from outside the organization, except direct AWS service principals.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "RestrictExternalS3Access",
    "Effect": "Deny", "Principal": "*", "Action": "s3:*", "Resource": "*",
    "Condition": {
      "StringNotEqualsIfExists": {"aws:PrincipalOrgID": "o-1234567890"},
      "BoolIfExists": {"aws:PrincipalIsAWSService": "false"}
    }
  }]
}
```

Save as `rcp.json`:

```bash
aws organizations create-policy --name RestrictExternalS3Access \
  --description "S3 resource perimeter" --type RESOURCE_CONTROL_POLICY --content file://rcp.json
aws organizations attach-policy --policy-id p-EXAMPLE --target-id ou-EXAMPLE
```

Enable the appropriate Organizations policy type before attaching an SCP or RCP. Test service integrations and external access dependencies before deploying. RCPs do not apply to resources in the management account and only cover supported services.

| SCP | RCP |
|---|---|
| Principal-side restriction | Resource-side restriction |
| Restricts member-account identities | Protects supported member-account resources |
| No Principal field | Principal field required |
| Does not grant access | Does not grant access |

## 7. Access control lists (ACLs)

**Purpose:** Legacy resource-sharing permissions, commonly associated with S3. S3 ACLs grant access to accounts or predefined groups, rather than naming individual IAM users.

**Example:** Allow Account B to read `report.pdf`.

```xml
<AccessControlPolicy>
  <Owner><ID>ACCOUNT_A_CANONICAL_ID</ID></Owner>
  <AccessControlList>
    <Grant>
      <Grantee xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="CanonicalUser">
        <ID>ACCOUNT_A_CANONICAL_ID</ID>
      </Grantee>
      <Permission>FULL_CONTROL</Permission>
    </Grant>
    <Grant>
      <Grantee xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="CanonicalUser">
        <ID>ACCOUNT_B_CANONICAL_ID</ID>
      </Grantee>
      <Permission>READ</Permission>
    </Grant>
  </AccessControlList>
</AccessControlPolicy>
```

```bash
aws s3api list-buckets --query Owner.ID --output text
aws s3api put-object-acl --bucket company-data --key report.pdf \
  --grant-full-control 'id="ACCOUNT_A_CANONICAL_ID"' \
  --grant-read 'id="ACCOUNT_B_CANONICAL_ID"'
```

| Permission | Object | Bucket |
|---|---|---|
| READ | Read object | List objects |
| WRITE | N/A | Create/delete objects, subject to ownership rules |
| READ_ACP | Read ACL | Read ACL |
| WRITE_ACP | Modify ACL | Modify ACL |
| FULL_CONTROL | All applicable ACL permissions | All applicable ACL permissions |

S3 Bucket owner enforced disables ACLs by default for new buckets. Prefer bucket policies; do not enable ACLs merely to use this example in production. Account B must delegate access to its IAM identities. S3 ACLs are unrelated to VPC network ACLs.

## 8. AWS RAM resource shares

**Purpose:** Share supported resources across accounts, OUs, or an organization while retaining ownership in the source account.

**Example:** A networking account shares a subnet with development and production accounts in the same organization.

```bash
aws ram create-resource-share --name SharedSubnet \
  --resource-arns arn:aws:ec2:us-east-1:111111111111:subnet/subnet-0123456789abcdef0 \
  --principals 222222222222 333333333333 \
  --no-allow-external-principals --region us-east-1
```

Prerequisites: organization sharing enabled in RAM, eligible subnet, accounts in the same organization, and participant IAM permissions. The owner manages the VPC/subnet; participants can deploy supported resources within the shared subnet.

Other examples include Transit Gateway, Route 53 Resolver rules, and IPAM pools. Supported principal types and permissions vary by resource type.

**Remember:** Share resources, not unrestricted access to an account.

## 9. Session policies

**Purpose:** Restrict the identity-based permissions of an individual temporary session at creation time without changing the underlying role.

**Example:** A role has full S3 access, but this contractor session should only download files.

Role policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [{"Effect": "Allow", "Action": "s3:*", "Resource": "*"}]
}
```

Session policy (`session-policy.json`):

```json
{
  "Version": "2012-10-17",
  "Statement": [{"Effect": "Allow", "Action": "s3:GetObject", "Resource": "arn:aws:s3:::company-data/*"}]
}
```

```bash
aws sts assume-role --role-arn arn:aws:iam::111111111111:role/S3AccessRole \
  --role-session-name ContractorSession --policy file://session-policy.json \
  --duration-seconds 900
```

The returned access key, secret key, and session token are temporary. Keep them secure. Download is permitted, while upload, delete, and bucket listing are implicitly denied in this example. Other sessions are unaffected. Direct same-account resource-based grants to a session principal can escape implicit session-policy denies.

Do not rely on a contractor voluntarily supplying a restrictive session policy: use a dedicated least-privilege role for mandatory restrictions.

## 10. Scope down policies

**Purpose:** Derive more restricted credentials from existing temporary AWS credentials while retaining the source identity.

**Example:** A backend gives a worker access only to Customer 123's objects.

The source session must have effective permission to invoke `sts:GetScopedCredentials` and read the relevant objects. Example identity-based grant for the STS call:

```json
{
  "Version": "2012-10-17",
  "Statement": [{"Effect": "Allow", "Action": "sts:GetScopedCredentials", "Resource": "*"}]
}
```

Scope down policy (`scope-down.json`):

```json
{
  "Version": "2012-10-17",
  "Statement": [{"Effect": "Allow", "Action": "s3:GetObject", "Resource": "arn:aws:s3:::company-data/customer-123/*"}]
}
```

Using existing temporary credentials and a recent AWS CLI:

```bash
aws sts get-scoped-credentials --policy file://scope-down.json \
  --duration-seconds 900 --region us-east-1
```

Use a regional STS endpoint, not the global endpoint. Long-term IAM user credentials cannot directly invoke this operation. The resulting credentials cannot exceed the original session's permissions or expiration. Each scope down layer must permit the requested operation, including any further authorized scoping call; this example intentionally does not permit further scoping. AWS supports up to three scope down policy layers per session. `GetCallerIdentity` is a notable exception because it requires no authorization.

| Session policy | Scope down policy |
|---|---|
| Supplied at session creation | Applied to existing temporary credentials |
| Common API: AssumeRole | API: GetScopedCredentials |
| Some direct same-account resource grants can bypass implicit limits | Scope down layers also restrict those grants |
| Cannot add permissions | Cannot add permissions |

AWS also uses scope down policies in delegated access token flows.

## Policy evaluation

```mermaid
flowchart TD
    A[AWS API request] --> B{Applicable explicit deny?}
    B -->|Yes| D[Deny]
    B -->|No| C{Effective authorization after applicable controls?}
    C -->|Yes| E[Allow]
    C -->|No| D
```

- Default outcome: implicit deny.
- Access requires an effective grant and satisfaction of applicable guardrails.
- An applicable explicit deny wins over an allow.
- Same-account identity and resource grants can combine, subject to exceptions and applicable controls. Cross-account access generally needs authorization on both sides.
- For ordinary identity-based access, the effective permission is constrained by the applicable boundary, session policy, SCP, RCP, endpoint policy (if traversed), and scope down layers. This is a conceptual model, not a universal policy evaluation formula.

## Exam cheat sheet

| Scenario | Choose |
|---|---|
| Give an EC2 role S3 access | Identity-based policy |
| Give another account access to an S3 bucket | Resource-based policy |
| Define who can assume a role | Role trust policy |
| Restrict traffic through a private endpoint | VPC endpoint policy |
| Limit a delegated administrator's IAM identities | Permissions boundary |
| Prevent member-account administrators from terminating EC2 | SCP |
| Protect organization resources from external access | RCP |
| Legacy object sharing | ACL |
| Share VPC subnets across accounts | AWS RAM |
| Restrict one newly assumed session | Session policy |
| Restrict previously issued temporary credentials | Scope down policy |

## Official AWS references

- [IAM policies and permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html)
- [Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [Permissions boundaries](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html)
- [Service control policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)
- [Resource control policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html)
- [S3 ACL overview](https://docs.aws.amazon.com/AmazonS3/latest/userguide/acl-overview.html)
- [AWS RAM](https://docs.aws.amazon.com/ram/latest/userguide/what-is.html)
- [GetScopedCredentials CLI](https://docs.aws.amazon.com/cli/latest/reference/sts/get-scoped-credentials.html)
- [GetScopedCredentials permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_control-access_getscopedcredentials.html)
