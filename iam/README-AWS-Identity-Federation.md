# AWS Identity Federation — SAA-C03 Study Guide

## 1. What is identity federation?

Identity federation allows AWS to trust identities authenticated by another identity system. Instead of creating an IAM user for every employee or application customer, AWS can issue temporary credentials with controlled permissions.

- **Authentication:** Who are you? The identity provider verifies the identity.
- **Authorization:** What can you do? AWS evaluates IAM permissions and applicable guardrails.
- **Federation:** Trust between identity systems.
- **SSO:** Sign in once to access multiple applications or accounts.

## 2. How federation is categorized

There are two useful ways to classify federation: by mechanism and by AWS service. These are learning-oriented classifications, not mutually exclusive categories.

### By federation mechanism

| Mechanism | Authentication evidence | Typical identity source | STS API |
|---|---|---|---|
| SAML 2.0 | Signed XML assertion | Corporate IdP, AD FS, Entra ID, Okta | `AssumeRoleWithSAML` |
| Web identity federation | OIDC token (typically JWT) | Google, GitHub Actions, other OIDC providers | `AssumeRoleWithWebIdentity` |
| Custom identity broker | Application-specific authentication | Internal authentication system | `AssumeRole` or legacy `GetFederationToken` |

```mermaid
flowchart TD
    A[Identity federation] --> B[SAML 2.0]
    A --> C[Web identity / OIDC]
    A --> D[Custom identity broker]
    B --> E[AssumeRoleWithSAML]
    C --> F[AssumeRoleWithWebIdentity]
    D --> G[AssumeRole or GetFederationToken]
    E --> H[Temporary AWS credentials]
    F --> H
    G --> H
```

### By AWS service

| AWS service | Primary use | Mechanisms |
|---|---|---|
| IAM Identity Center (formerly AWS SSO) | Centralized workforce access to AWS accounts | External SAML IdP, Active Directory, built-in directory |
| Direct IAM federation | External users and workloads assuming IAM roles | SAML and OIDC |
| Amazon Cognito Identity Pools | Application users who need AWS credentials | Supported OIDC, SAML and social providers, among others |

SAML is not exclusive to IAM Identity Center, and OIDC is not exclusive to Cognito.

## 3. IAM role trusted entity types

A role has a **trust policy** (who may assume the role) and a **permissions policy** (what the role may do).

| Trusted entity | Principal key | STS action |
|---|---|---|
| AWS service | `Service` | `sts:AssumeRole` |
| AWS account or identity | `AWS` | `sts:AssumeRole` |
| SAML provider | `Federated` | `sts:AssumeRoleWithSAML` |
| OIDC provider | `Federated` | `sts:AssumeRoleWithWebIdentity` |

### AWS service role — EC2

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"Service": "ec2.amazonaws.com"},
    "Action": "sts:AssumeRole"
  }]
}
```

An EC2 instance obtains temporary credentials through an instance profile. This is not external identity federation.

### Cross-account role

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

The caller in the other account also needs an identity policy allowing `sts:AssumeRole` on the target role. Ordinary cross-account role assumption does not necessarily involve external federation.

## 4. SAML 2.0 federation

SAML (Security Assertion Markup Language) is commonly used for enterprise SSO. A corporate identity provider authenticates an employee and issues a signed XML assertion. AWS validates it against an established trust configuration.

```mermaid
sequenceDiagram
    participant U as Employee
    participant I as Corporate IdP
    participant S as AWS STS
    participant R as AWS resources
    U->>I: Corporate login and MFA
    I-->>U: Signed SAML assertion
    U->>S: AssumeRoleWithSAML
    S-->>U: Temporary role credentials
    U->>R: Signed AWS API request
```

### Setup

1. Configure the corporate identity provider (for example, AD FS or Entra ID).
2. Create an IAM SAML provider using its metadata.
3. Create a role with a trust policy for that provider.
4. Attach a least-privilege permissions policy to the role.
5. Configure the IdP to issue assertions for authorized users and roles.

### SAML trust policy

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::111111111111:saml-provider/CompanyAD"
    },
    "Action": "sts:AssumeRoleWithSAML",
    "Condition": {
      "StringEquals": {"SAML:aud": "https://signin.aws.amazon.com/saml"}
    }
  }]
}
```

The audience must match the configured SAML endpoint.

### CLI example

```bash
aws sts assume-role-with-saml \
  --role-arn arn:aws:iam::111111111111:role/EmployeeRole \
  --principal-arn arn:aws:iam::111111111111:saml-provider/CompanyAD \
  --saml-assertion file://saml-assertion.b64
```

The assertion must be valid and Base64 encoded. The employee does not need pre-existing AWS access keys for this API.

**Exam clue:** Existing corporate directory, enterprise employees, SAML assertions, federated console access.

## 5. Web identity federation (OIDC)

OpenID Connect is an identity protocol built on OAuth 2.0. AWS can validate a trusted identity token and exchange it for temporary role credentials. Typical examples include application customers and CI/CD workloads.

```mermaid
flowchart TD
    A[Application user or workload] --> B[OIDC identity provider]
    B --> C[Signed identity token]
    C --> D[STS AssumeRoleWithWebIdentity]
    D --> E[Temporary IAM role credentials]
    E --> F[AWS resources]
```

### Example A: Google sign-in

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"Federated": "accounts.google.com"},
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "accounts.google.com:aud": "YOUR_GOOGLE_CLIENT_ID",
        "accounts.google.com:sub": "AUTHORIZED_GOOGLE_USER_ID"
      }
    }
  }]
}
```

This illustrative direct IAM example assumes Google's token claims map to the expected audience. Tokens containing `azp` require attention to AWS's Google claim mapping. For customer-facing applications, Cognito Identity Pools are generally preferred for managing credential exchange.

### Example B: GitHub Actions OIDC

Create an IAM OIDC provider for `https://token.actions.githubusercontent.com` with audience `sts.amazonaws.com`, then create a deployment role.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::111111111111:oidc-provider/token.actions.githubusercontent.com"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
        "token.actions.githubusercontent.com:sub": "repo:company/backend:ref:refs/heads/main"
      }
    }
  }]
}
```

This limits the role to the specified repository and main branch. Attach only the deployment permissions required. Workflows using GitHub environments may have a different `sub` claim.

### CLI example

```bash
aws sts assume-role-with-web-identity \
  --role-arn arn:aws:iam::111111111111:role/DeploymentRole \
  --role-session-name DeploymentSession \
  --web-identity-token file://oidc-token.txt
```

Do not commit tokens or temporary credentials to source control.

**Exam clue:** Social login, JWT, OIDC, GitHub Actions, avoiding stored AWS access keys.

## 6. Custom identity broker

A trusted backend authenticates users through an existing custom system and obtains temporary credentials on their behalf. Prefer a role-based approach where possible. The older `GetFederationToken` mechanism requires long-term IAM credentials for ordinary use and cannot be called from an assumed-role session.

```bash
aws sts get-federation-token \
  --name EmployeeJohn \
  --duration-seconds 3600 \
  --policy file://employee-policy.json
```

Example `employee-policy.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::company-data/employees/john/*"
  }]
}
```

The session policy cannot increase the issuing identity's identity-based permissions.

## 7. STS and federated identity ARNs

STS (Security Token Service) issues temporary credentials containing an access key ID, secret access key, session token and expiration. All credential components must be used together.

| Identity | Example ARN |
|---|---|
| IAM user | `arn:aws:iam::111111111111:user/Developer` |
| IAM role | `arn:aws:iam::111111111111:role/DeveloperRole` |
| Assumed role session | `arn:aws:sts::111111111111:assumed-role/DeveloperRole/John` |
| GetFederationToken session | `arn:aws:sts::111111111111:federated-user/John` |

Most modern federated sessions use assumed-role ARNs, not `federated-user` ARNs. Not every assumed role is an externally federated user.

```bash
aws sts get-caller-identity
```

Use this command to verify the currently configured identity.

## 8. IAM Identity Center and SSO

IAM Identity Center centralizes workforce access across AWS Organizations member accounts. Permission sets define role permissions; account assignments connect users or groups to permission sets in particular accounts.

```mermaid
flowchart TD
    A[Employee] --> B[Corporate IdP]
    B -->|SAML authentication| C[IAM Identity Center]
    B -->|SCIM provisioning| C
    C --> D[Development account: Developer role]
    C --> E[Production account: ReadOnly role]
```

| Term | Purpose |
|---|---|
| SAML | Authentication and identity assertions |
| SCIM | User and group provisioning and synchronization |
| Permission set | Centrally managed AWS permissions template |
| STS | Temporary credentials |
| SCP | Maximum permissions guardrail for member-account identities |

An external IdP is optional: Identity Center has a built-in directory. It provisions IAM roles in assigned AWS accounts. Applicable SCPs still restrict those role sessions.

### AWS CLI access without permanent access keys

```bash
aws configure sso
aws sso login --profile dev
aws sts get-caller-identity --profile dev
```

Configure the real access portal URL, region, account and permission set when prompted.

## 9. Cognito: User Pool versus Identity Pool

| Feature | User Pool | Identity Pool |
|---|---|---|
| Main purpose | Application authentication | Temporary AWS credentials |
| Sign-up/sign-in | Yes | Uses trusted identities |
| JWT issuance | Yes | Not its primary purpose |
| Direct IAM-authorized AWS API access | No | Yes |
| Guest AWS access | No | Optional |

```mermaid
flowchart TD
    A[Mobile or web app] --> B[Cognito User Pool or external IdP]
    B -->|Identity token| C[Cognito Identity Pool]
    C -->|Temporary credentials| D[IAM role permissions]
    D --> E[S3 or DynamoDB]
```

A User Pool alone can authenticate users to an application API. An Identity Pool is useful when users need direct, IAM-authorized access to AWS resources. Identity Pools can also use supported external IdPs without a User Pool.

## 10. SAML vs OIDC comparison

| Feature | SAML 2.0 | OIDC |
|---|---|---|
| Typical format | XML assertion | JWT identity token |
| Common use | Enterprise SSO | Web/mobile identities and workloads |
| Direct IAM federation API | AssumeRoleWithSAML | AssumeRoleWithWebIdentity |
| Permanent IAM user required | No | No |
| AWS role session | Yes | Yes |

## 11. SAA-C03 exam decision table

| Scenario | Best-fit answer |
|---|---|
| Employees use existing corporate credentials across many AWS accounts | IAM Identity Center with corporate IdP |
| Direct enterprise federation using signed XML assertions | SAML / AssumeRoleWithSAML |
| Mobile customers need sign-up and login | Cognito User Pool |
| Mobile customers need temporary AWS credentials | Cognito Identity Pool |
| GitHub CI/CD must avoid permanent AWS keys | OIDC / AssumeRoleWithWebIdentity |
| EC2 or Lambda needs AWS access | IAM service role |
| IAM identity needs access to another account | Cross-account AssumeRole |
| Synchronize corporate users and groups | SCIM |
| Prevent federated administrators terminating EC2 across production accounts | SCP on Production OU |

## 12. Practice questions

These are original practice questions, not actual exam questions.

1. Employees in Entra ID need access to 50 AWS accounts with minimal administration. Which service should be used?
2. Google-authenticated mobile users need direct S3 access. Which Cognito component issues AWS credentials?
3. Which STS API accepts a SAML assertion?
4. Is every EC2 service-role session an externally federated identity?
5. Which protocol synchronizes users and groups from a corporate IdP?
6. GitHub Actions needs temporary deployment credentials without stored access keys. Which mechanism should be used?
7. Can a federated AdministratorAccess role override an explicit SCP deny?

<details>
<summary>Answers and explanations</summary>

1. **IAM Identity Center.** Centralizes workforce account access and permission sets.
2. **Cognito Identity Pool.** Exchanges trusted identities for temporary AWS credentials.
3. **AssumeRoleWithSAML.** Validates a trusted SAML assertion.
4. **No.** Service roles use temporary credentials without external federation.
5. **SCIM.** SAML handles authentication; SCIM handles provisioning.
6. **OIDC federation / AssumeRoleWithWebIdentity.** Exchanges a trusted workload token for role credentials.
7. **No.** An applicable explicit deny overrides the administrator allow.

</details>

## 13. Final mental model

**Identity provider → Authentication → Trusted identity evidence → AWS federation → IAM role session → Temporary credentials → Authorized AWS resource access.**

Federation is the concept; SAML and OIDC are protocols; Identity Center and Cognito are services; IAM roles carry permissions; STS supplies temporary credentials.

## Official AWS references

- [Identity providers and federation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers.html)
- [SAML federation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_saml.html)
- [OIDC federation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_oidc.html)
- [STS API reference](https://docs.aws.amazon.com/STS/latest/APIReference/Welcome.html)
- [IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html)
- [Cognito Identity Pools](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-identity.html)
- [SAA-C03 exam guide](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03.html)

> All account IDs, role names, tokens and resource names are illustrative. The examples are educational and have not been executed against a live AWS account.
