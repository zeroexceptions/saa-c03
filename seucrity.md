# AWS Security Services — SAA-C03 Study Guide

This guide covers your original list, with Inspector included once, plus the additions from our discussion: AWS Config, Firewall Manager, Route 53 Resolver DNS Firewall, and Security Lake. IAM, basic account governance, KMS, VPC foundations, and ACM are assumed knowledge and appear only for comparisons.

**How to use this guide:** identify the requirement first: prevent an attack, discover sensitive data, detect suspicious activity, find vulnerabilities, investigate an incident, evaluate configuration, or govern accounts. Then choose the service whose primary purpose matches it.

**Exam scope:** AWS explicitly lists most of these services in its [SAA-C03 in-scope services](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/saa-03-in-scope-services.html). IAM Access Analyzer and DNS Firewall are useful features of IAM and Route 53. Security Lake is included for completeness but is not separately named in that list at the time of review. The list is non-exhaustive. The traps and practice scenarios below are study guidance, not claims about actual exam questions or their frequency.

## Contents

1. [Quick selection table](#quick-selection-table)
2. [AWS WAF](#1-aws-waf)
3. [AWS Shield](#2-aws-shield)
4. [AWS Secrets Manager](#3-aws-secrets-manager)
5. [Amazon GuardDuty](#4-amazon-guardduty)
6. [Amazon Inspector](#5-amazon-inspector)
7. [Amazon Macie](#6-amazon-macie)
8. [AWS Network Firewall](#7-aws-network-firewall)
9. [AWS Security Hub and Security Hub CSPM](#8-aws-security-hub-and-security-hub-cspm)
10. [Amazon Detective](#9-amazon-detective)
11. [IAM Access Analyzer](#10-iam-access-analyzer)
12. [AWS Config](#11-aws-config)
13. [AWS Control Tower](#12-aws-control-tower)
14. [AWS Firewall Manager](#13-aws-firewall-manager)
15. [Route 53 Resolver DNS Firewall](#14-route-53-resolver-dns-firewall)
16. [Amazon Security Lake](#15-amazon-security-lake)
17. [Comparisons and combined architectures](#comparisons-and-combined-architectures)
18. [Practice scenarios](#practice-scenarios)
19. [Revision checklist](#revision-checklist)

## Quick selection table

| Requirement in a scenario | First service to consider | Deciding clue |
|---|---|---|
| Filter malicious HTTP requests | WAF | SQL injection, XSS, headers, URI, request rate |
| Protect availability during DDoS attacks | Shield | Flood attacks; Advanced adds enhanced protection and response support |
| Store and rotate application passwords | Secrets Manager | Credential lifecycle and automatic rotation |
| Detect potentially compromised workloads or credentials | GuardDuty | Suspicious behavior and threat intelligence |
| Find vulnerable packages in workloads | Inspector | CVEs, vulnerable dependencies, unintended network exposure |
| Discover sensitive information in S3 | Macie | PII, financial data, custom sensitive-data patterns |
| Inspect and block routed VPC traffic | Network Firewall | Managed network inspection and IDS/IPS |
| Aggregate security findings and check security standards | Security Hub CSPM | Posture checks and centralized findings |
| Correlate security signals to prioritize exposures | Security Hub | Unified risk and exposure prioritization |
| Investigate relationships behind suspicious activity | Detective | Behavioral context and root-cause investigation |
| Identify unintended policy-based access | IAM Access Analyzer | External sharing, unused access, policy validation |
| Record resource configurations and evaluate rules | Config | Historical state and configuration compliance |
| Establish a governed multi-account landing zone | Control Tower | Account Factory and organization-wide controls |
| Apply firewall policies across many accounts | Firewall Manager | Central administration of protection services |
| Filter VPC Resolver DNS queries | Resolver DNS Firewall | Domain allow/block lists and DNS exfiltration |
| Centralize normalized security logs in S3 | Security Lake | OCSF, security data lake, analytics subscribers |

## 1. AWS WAF

**Purpose:** inspect HTTP/HTTPS requests reaching supported applications and apply web access control list (web ACL) rules.

### Use cases and selection

- A store receives SQL injection attempts in query parameters: apply managed or custom WAF rules.
- A login endpoint receives excessive requests: use rate-based rules, potentially combined with bot controls or challenges.
- An application needs country, IP, header, or path-based request filtering.
- A team wants to trial a rule without blocking customers: use the Count action and review matches before enforcing it.

Choose WAF when the requirement describes **web request content or application-layer request filtering**. Common SAA architectures associate it with CloudFront, an Application Load Balancer, or an API Gateway REST API.

### Exam traps

- Security groups and NACLs do not inspect SQL injection strings in HTTP requests.
- Do not attach a web ACL directly to an EC2 instance or assume an NLB supports WAF association. Use a supported application entry point.
- WAF filtering complements Shield DDoS protection; neither replaces the other.
- A rule in Count mode observes matching requests; it does not block them.
- Protecting CloudFront does not secure an independently reachable origin automatically. The architecture must also restrict origin access appropriately.

**Memory cue:** inspect the web request → WAF.

Source: [AWS WAF overview and supported resources](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html).

## 2. AWS Shield

**Purpose:** protect application availability against distributed denial-of-service attacks.

### Standard versus Advanced

| Option | Selection guidance |
|---|---|
| Shield Standard | Automatic baseline protection against common network/transport-layer DDoS attacks, without an additional Shield subscription charge |
| Shield Advanced | Enhanced protection for eligible resources, additional visibility, response capabilities, and conditional DDoS cost protection |

### Use cases and selection

- A public application needs baseline protection against SYN floods or volumetric attacks: understand Shield Standard and resilient edge architecture.
- A business-critical public service needs specialist assistance during attacks: consider Shield Advanced.
- A company specifically requests DDoS-related scaling cost protection: consider Advanced and verify eligibility requirements.

### Exam traps

- Standard is already provided automatically; do not select Advanced merely because the question mentions basic DDoS protection.
- Advanced protects eligible resources that are configured for protection; a subscription is not a promise that every resource is covered.
- WAF remains the primary answer for custom SQL injection and XSS request rules.
- Advanced can support application-layer DDoS mitigation through WAF; saying Shield only ever addresses layers 3 and 4 is too absolute.
- Cost protection and response-team access have conditions. Do not assume unlimited reimbursement or unconditional support entitlements.

**Memory cue:** keep the application available during a flood → Shield.

Sources: [Shield overview](https://docs.aws.amazon.com/waf/latest/developerguide/shield-chapter.html), [Shield Advanced capabilities](https://docs.aws.amazon.com/waf/latest/developerguide/ddos-advanced-summary.html).

## 3. AWS Secrets Manager

**Purpose:** store, retrieve, and rotate credentials such as database passwords and third-party API keys.

### Use cases and selection

- An application must stop embedding an RDS password in source code: retrieve the secret at runtime using its IAM role.
- A security policy requires regular password rotation: configure Secrets Manager rotation.
- Several applications need controlled access to the same third-party credential.
- A recovery design needs a regional copy of a secret: consider secret replication alongside the rest of the recovery architecture.

### Exam traps

- Parameter Store also supports encrypted values through `SecureString`; encryption alone does not force the Secrets Manager answer.
- **Credential rotation and lifecycle management** are stronger Secrets Manager clues than simply “store configuration.”
- Rotation must update both the stored secret and the target system. It is not just generating a different string in a vault.
- Depending on the integration, rotation can be managed by the service or use a Lambda function. Do not assume every rotation path requires customer-written Lambda code.
- Use workload IAM roles for AWS API credentials rather than storing long-lived IAM access keys when temporary role credentials meet the requirement.
- KMS manages encryption keys; Secrets Manager manages secret values. They commonly work together.
- Cached credentials must refresh appropriately after rotation.

**Memory cue:** application password plus rotation → Secrets Manager.

Sources: [Secrets Manager overview](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html), [Rotation options](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotating-secrets.html), [Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html).

## 4. Amazon GuardDuty

**Purpose:** continuously detect potentially malicious activity using AWS telemetry, threat intelligence, and behavioral analysis.

### Use cases and selection

- An EC2 instance communicates with a known malicious destination.
- API activity suggests stolen credentials or unusual account behavior.
- A workload appears to be performing unauthorized cryptocurrency mining.
- Additional protection plans are needed for supported S3 activity, databases, containers, runtime behavior, or malware scenarios.

Choose GuardDuty when the question asks **whether suspicious or malicious activity is occurring**.

### Exam traps

- GuardDuty is not the primary tool for listing vulnerable software packages: choose Inspector.
- S3 malicious-access detection differs from discovering PII inside S3 objects: choose Macie for sensitive content.
- Foundational analysis uses independent streams of CloudTrail management events, VPC flow data, and DNS data. You do not have to create your own trails or log delivery configurations for that analysis to begin.
- “GuardDuty is agentless” describes foundational detection, not every feature. Runtime Monitoring can use a security agent.
- Enabling foundational detection does not mean every optional protection plan is configured for every workload.
- A threat finding does not, by itself, isolate an instance. A response can use EventBridge with Lambda, Systems Manager, or another configured workflow.

**Memory cue:** suspicious behavior or compromised credentials → GuardDuty.

Sources: [GuardDuty overview](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html), [GuardDuty FAQ](https://aws.amazon.com/guardduty/faqs/).

## 5. Amazon Inspector

**Purpose:** discover and assess supported workloads for software vulnerabilities and, for supported resources, unintended network exposure.

### Use cases and selection

- Find CVEs in packages on supported EC2 instances.
- Scan ECR container images for vulnerable operating-system or language packages.
- Assess supported Lambda functions and dependencies.
- Prioritize vulnerability remediation using findings and available risk context.

Choose Inspector when the requirement asks **what weaknesses exist in the deployed software or supported workload exposure**.

### Exam traps

- A vulnerable package is an Inspector problem; evidence of an attacker exploiting a workload is a GuardDuty problem. Both may be needed.
- Inspector identifies issues; patching still requires an appropriate deployment or patch-management process.
- Macie examines sensitive S3 content, not operating-system CVEs.
- Do not assume every resource receives identical scanning. Coverage, scan types, and eligibility depend on the resource and configuration.
- ECR basic scanning and Inspector-backed enhanced scanning are different choices. Read whether the scenario requires broader package coverage or continuous reassessment.
- Older Inspector Classic tutorials describe assessment templates and scheduled assessment runs. Avoid treating that model as the current Inspector workflow.

**Memory cue:** CVEs and vulnerable dependencies → Inspector.

Source: [Amazon Inspector overview](https://docs.aws.amazon.com/inspector/latest/user/what-is-inspector.html).

## 6. Amazon Macie

**Purpose:** discover sensitive data in supported S3 objects and provide visibility into S3 data-security risks.

### Use cases and selection

- Locate files containing personal information in a large S3 data estate.
- Find financial or credential-like data using managed identifiers.
- Detect company-specific sensitive patterns with custom identifiers.
- Review sensitive-data findings alongside risky bucket access settings.

Choose Macie when the requirement asks **what sensitive information is stored in S3 and where it resides**.

### Exam traps

- Do not choose Macie to directly scan every RDS database, EBS volume, or arbitrary data store. Its core discovery target is supported S3 data.
- Encryption at rest does not establish that data is nonsensitive. Macie may analyze supported encrypted objects when it has the necessary access.
- A sensitive-data finding is not automatic deletion, masking, encryption, or access revocation. Configure the required response separately.
- Access Analyzer evaluates permissions; Macie examines sensitive content and S3 security posture.
- GuardDuty S3 protection addresses suspicious activity; Macie addresses sensitive-data discovery.
- Discovery depends on supported formats, permissions, and configured coverage. Do not assume every byte in every bucket has been fully classified.

**Memory cue:** PII discovery in S3 → Macie.

Source: [Macie overview](https://docs.aws.amazon.com/macie/latest/user/what-is-macie.html).

## 7. AWS Network Firewall

**Purpose:** managed network traffic inspection and intrusion detection/prevention for VPC architectures.

### Use cases and selection

- Apply detailed egress inspection to workload traffic.
- Detect or block traffic matching supported intrusion signatures.
- Inspect traffic crossing VPC, subnet, internet, or hybrid boundaries in an appropriately designed traffic path.
- Centralize inspection through a dedicated inspection VPC when the architecture requires it.

For the classic endpoint-based architecture taught in SAA courses, route inspected traffic through firewall endpoints. Classic policies support stateless and stateful rule processing, including Suricata-compatible stateful rules.

### Exam traps

- Deploying a firewall endpoint is insufficient if traffic bypasses it. Inspect the route tables in the proposed answer.
- Stateful inspection needs symmetric routing through the appropriate endpoint; careless return routing breaks inspection.
- Network Firewall does not replace NAT or act as a general-purpose NAT gateway.
- Basic security-group rules may be enough for simple port/source restrictions; choose detailed inspection when the requirements justify it.
- WAF is usually the more direct answer for SQL injection rules on an ALB-hosted web application.
- Network Firewall does not see queries handled internally by VPC Resolver; DNS Firewall addresses that control point.
- Encrypted payload inspection needs appropriate TLS inspection configuration; do not assume every HTTPS payload is visible automatically.

**Current-product note:** AWS documentation also describes newer policy and automated deployment options. The route-table advice above refers specifically to the classic endpoint-based design, not every newer deployment model.

**Memory cue:** inspect traffic traversing the network → Network Firewall.

Sources: [Network Firewall overview](https://docs.aws.amazon.com/network-firewall/latest/developerguide/what-is-aws-network-firewall.html), [Routing troubleshooting](https://docs.aws.amazon.com/network-firewall/latest/developerguide/troubleshooting-general-issues.html), [TLS inspection](https://docs.aws.amazon.com/network-firewall/latest/developerguide/tls-inspection-configurations.html).

## 8. AWS Security Hub and Security Hub CSPM

**Purpose:** bring security information together for posture assessment and risk prioritization.

### Understand the naming

Older SAA-C03 courses commonly use **Security Hub** for centralized findings and security-standard checks. Current documentation distinguishes **Security Hub CSPM**, which provides those posture-management capabilities, from the broader **Security Hub**, which correlates security signals and prioritizes exposures. Read the requested behavior rather than relying only on a product label.

### Use cases and selection

- A security team needs a central view of GuardDuty, Inspector, Macie, and supported partner findings.
- A company wants automated checks against AWS Foundational Security Best Practices or supported external standards.
- A central team needs findings across accounts and Regions, with the appropriate organization and aggregation configuration.
- Analysts need correlated risk information to prioritize critical exposures.

### Exam traps

- Aggregating Inspector findings does not replace Inspector's scanning; aggregating GuardDuty findings does not replace GuardDuty's detection.
- Many CSPM controls depend on AWS Config recording the required resource types. Enable the dependencies needed by the selected controls.
- A security score or passing controls does not establish complete regulatory compliance or certification.
- Config records/evaluates resource configuration; Security Hub CSPM presents broader security posture and integrated findings.
- Do not assume all accounts and Regions are covered automatically without configuration.
- Finding updates and triage automation are different from changing infrastructure. Actual remediation requires the appropriate response mechanism and permissions.

**Memory cue:** central security findings and posture → Security Hub CSPM; correlated exposures → Security Hub.

Sources: [Security Hub CSPM introduction](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html), [Security Hub versus Security Hub CSPM](https://docs.aws.amazon.com/securityhub/latest/userguide/what-are-securityhub-services.html).

## 9. Amazon Detective

**Purpose:** help analysts investigate suspicious activity using linked behavioral data, contextual summaries, and visualizations.

### Use cases and selection

- After a GuardDuty finding, investigate the IAM identity, IP addresses, and resources involved.
- Compare activity around an incident with historical behavior.
- Explore related findings to understand the possible scope of a compromise.
- Reduce manual correlation during root-cause analysis.

Choose Detective when the question asks **how to investigate what happened and how the entities relate**.

### Exam traps

- GuardDuty raises threat findings; Detective helps investigate them.
- Security Hub centralizes findings and posture information; Detective supplies investigative context.
- Detective does not patch packages, change IAM policies, or block network traffic as its primary job.
- Investigative evidence supports an analyst's conclusion; a visualization is not a guarantee of complete attribution.
- Do not assume Detective reconstructs unlimited historical activity from before its data collection began.

**Memory cue:** investigate the finding → Detective.

Source: [Detective overview](https://docs.aws.amazon.com/detective/latest/userguide/what-is-detective.html).

## 10. IAM Access Analyzer

**Purpose:** help identify unintended access and refine permissions through policy analysis, access analysis, validation, and policy generation.

### Use cases and selection

- Identify supported resources whose policies permit public or cross-account access.
- Review an S3 bucket policy before exposing data outside the intended trust boundary.
- Find unused access granted to IAM identities.
- Validate policies and generate policy suggestions from observed CloudTrail activity.

### Exam traps

- A finding means access is permitted by the analyzed policies; it does not prove an external principal actually used that access.
- External-access findings depend on the chosen zone of trust, such as an account or organization. Intended partner sharing can produce a finding that needs review.
- Access Analyzer does not automatically revoke every permission it flags.
- It analyzes authorization, not PII inside objects; use Macie for content discovery.
- It does not replace GuardDuty for suspicious behavior detection.
- Generated policies reflect observed activity. A short observation period may miss rare legitimate operations, so review before deployment.
- **IAM Access Analyzer** and **VPC Network Access Analyzer** answer different questions: authorization versus network access paths.

**Memory cue:** who could access this resource? → IAM Access Analyzer.

Source: [IAM Access Analyzer capabilities](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html).

## 11. AWS Config

**Purpose:** record supported resource configurations and relationships over time, then evaluate configuration compliance using rules.

### Use cases and selection

- Determine how a security group's configuration changed during the past week.
- Evaluate whether resources meet requirements for encryption, tags, or approved settings.
- Aggregate configuration/compliance information across accounts and Regions.
- Attach a remediation action to an applicable rule, such as a Systems Manager Automation runbook.

### Concepts to know

- **Configuration recorder:** records configured resource types within the selected scope.
- **Configuration history:** historical resource state and relationships.
- **Rules:** managed or custom evaluations; triggers depend on the rule.
- **Conformance packs:** bundles of rules and remediation definitions.
- **Aggregator:** central visibility into supported configuration and compliance data.

### Exam traps

- “Who called the API?” points to CloudTrail. “What did the resource look like?” points to Config. Use both when attribution and state are required.
- A noncompliant result does not necessarily prevent the change. Detective evaluation and preventive enforcement differ.
- Config rules do not automatically fix every violation. Configure remediation and its execution permissions explicitly.
- A Config aggregator does not automatically enable recording or rules in every source account.
- Config is not an operating-system package vulnerability scanner.
- Recording scope matters: unrecorded resources do not provide the expected history or support all dependent checks.

**Memory cue:** configuration history and rule compliance → Config.

Sources: [AWS Config overview](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html), [Config remediation](https://docs.aws.amazon.com/config/latest/developerguide/remediation.html).

## 12. AWS Control Tower

**Purpose:** orchestrate a governed AWS multi-account environment using a landing zone, account provisioning, and controls.

### Use cases and selection

- A company wants a standardized environment for many application teams.
- New accounts must inherit governance baselines and centralized security arrangements.
- Teams need repeatable account provisioning through Account Factory.
- Administrators need visibility into governed accounts and control compliance.

### Controls: the important distinction

| Behavior | What it does | Implementation to recognize |
|---|---|---|
| Preventive | Restricts actions that would violate policy | SCPs; current offerings also use other policy types for some controls |
| Detective | Identifies noncompliant deployed resources | AWS Config rules |
| Proactive | Evaluates supported resource properties before CloudFormation provisioning | CloudFormation hooks |

### Exam traps

- Organizations provides account organization and policy capabilities. Control Tower adds an opinionated orchestration and governance layer.
- A request only to deny a specific API across member accounts may need an SCP, not an entire Control Tower deployment.
- Detective controls report violations; they do not necessarily prevent them.
- Proactive controls apply to their supported CloudFormation provisioning paths, not every possible API action.
- Preventive controls restrict permissions; they do not grant permissions that IAM never allowed.
- “Mandatory,” “strongly recommended,” and “elective” describe control guidance, not the preventive/detective/proactive behavior.
- Governance controls do not automatically make application code secure or replace workload-specific protection services.

**Memory cue:** governed landing zone and standardized account creation → Control Tower.

Sources: [Control Tower overview](https://docs.aws.amazon.com/controltower/latest/userguide/what-is-control-tower.html), [Control behavior](https://docs.aws.amazon.com/controltower/latest/controlreference/control-behavior.html).

## 13. AWS Firewall Manager

**Purpose:** centrally administer supported protection policies across organization accounts and resources.

### Use cases and selection

- Apply a common WAF policy to application entry points across many accounts.
- Ensure newly created, in-scope resources inherit required protection policies.
- Centrally manage supported Shield Advanced, security-group, Network Firewall, or DNS Firewall policies.
- Scope protections by organization structure, resource type, or tags where supported.

### Exam traps

- Firewall Manager manages the policies; WAF, Network Firewall, and other underlying services enforce the relevant protections.
- “One ALB needs SQL injection filtering” points to WAF. “All teams' ALBs need centrally enforced web protection” adds Firewall Manager.
- It is distinct from Security Hub's central findings and posture view.
- It is distinct from Control Tower's landing-zone and account-governance workflow.
- Organization setup, administrator configuration, and applicable Config prerequisites must be satisfied. Do not assume it works as a universal switch without onboarding.
- Scope matters: automatically protected new resources must match the policy's supported resource types and inclusion rules.
- Central management does not remove underlying service charges.

**Memory cue:** administer protection policies across accounts → Firewall Manager.

Source: [Firewall Manager overview](https://docs.aws.amazon.com/waf/latest/developerguide/fms-chapter.html).

## 14. Route 53 Resolver DNS Firewall

**Purpose:** filter DNS queries passing through VPC Resolver using associated DNS Firewall rule groups.

### Use cases and selection

- Prevent workloads from resolving known malicious domains.
- Allow resolution only for approved domains.
- Reduce opportunities for DNS-based data exfiltration.
- Monitor matching queries before enforcing a blocking policy.

### Exam traps

- This controls the VPC Resolver DNS path; it does not inspect every application connection or HTTP request.
- It does not provide the same control as WAF rules for a public website.
- Blocking resolution does not necessarily block direct connections to an already known IP address.
- It does not automatically cover DNS traffic sent through alternative resolvers or encrypted DNS paths that bypass VPC Resolver. The architecture must control those paths separately.
- Route 53 authoritative DNS hosting and Resolver DNS Firewall are different capabilities.
- Network Firewall and DNS Firewall can work together; they enforce controls at different points.

**Memory cue:** control which domains workloads can resolve → DNS Firewall.

Source: [Resolver DNS Firewall and its relationship to Network Firewall](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-dns-firewall.html).

## 15. Amazon Security Lake

**Purpose:** centralize security logs and events into a purpose-built S3 data lake in your account, with normalization for analytics.

### Use cases and selection

- A security team wants a common data foundation across AWS, supported third-party, and custom sources.
- Analysts need normalized datasets for investigation or long-term analytics.
- Multiple analytics tools need subscriber access to centrally collected security data.
- A company wants managed collection and lifecycle handling rather than building every ingestion pipeline itself.

### Exam traps

- Security Lake supplies the data foundation; it is not automatically a complete SIEM, threat detector, or dashboard solution.
- Security Hub focuses on findings/posture and correlated risks; Security Lake focuses on centralized security data.
- Know **OCSF** as the normalization schema and **Parquet** as a storage format.
- Supported native integrations do not mean arbitrary custom logs are automatically understood. Custom sources must meet integration requirements.
- Storing security logs does not block traffic or remediate incidents.

**Study priority:** understand its purpose and contrast with Security Hub; prioritize explicitly listed SAA-C03 services before deeper Security Lake implementation details.

**Memory cue:** normalized security data lake in S3 → Security Lake.

Source: [Security Lake overview](https://docs.aws.amazon.com/security-lake/latest/userguide/what-is-security-lake.html).

## Comparisons and combined architectures

### Similar services, different questions

| Comparison | Choose the first when… | Choose the second when… |
|---|---|---|
| WAF / Shield | Filtering web requests by content, source, or rate | Protecting availability against DDoS attacks |
| WAF / Network Firewall | Protecting a supported HTTP application entry point | Inspecting traffic across designed network paths |
| Network Firewall / Firewall Manager | Deploying traffic inspection | Centrally administering protection policies |
| GuardDuty / Inspector | Detecting suspicious activity | Discovering vulnerabilities |
| GuardDuty / Detective | Raising threat findings | Investigating relationships behind findings |
| Macie / Access Analyzer | Discovering sensitive S3 content | Analyzing permitted resource access |
| Config / CloudTrail | Examining historical configuration and compliance | Examining API activity and callers |
| Config / Security Hub CSPM | Recording state and evaluating configuration rules | Centralizing broader security posture and findings |
| Organizations / Control Tower | Organizing accounts and applying policies | Establishing an orchestrated governed landing zone |
| Security Hub / Security Lake | Prioritizing security findings and exposures | Centralizing normalized security data |
| Secrets Manager / Parameter Store | Managing rotating application credentials | Managing configuration or encrypted parameters without the same secret lifecycle needs |

### Example A: public web application

An online store uses CloudFront in front of an ALB and application servers.

1. **Shield** addresses DDoS resilience for the applicable public resources.
2. **WAF** filters malicious web requests at the selected supported entry point.
3. **Secrets Manager** supplies database credentials to the application.
4. **Inspector** identifies vulnerabilities in supported workloads or images.
5. **GuardDuty** looks for suspicious activity.
6. **Config** evaluates selected resource configuration rules.
7. **Security Hub CSPM** brings security posture and integrated findings together.

The services address separate requirements. A question asking for just SQL injection filtering still points directly to WAF, even though the full design uses several services.

### Example B: suspicious access to sensitive S3 data

A bucket might contain customer records, and an IAM identity starts behaving unusually.

- **Macie:** where is the sensitive information?
- **Access Analyzer:** which supported policies allow access beyond the intended trust boundary?
- **CloudTrail:** what recorded API activity occurred, and who performed it? Appropriate S3 data-event logging is needed for object-level audit activity.
- **GuardDuty:** does the observed activity indicate a threat, with the relevant protection configured?
- **Detective:** how do the identities, destinations, resources, and findings relate?
- **Security Hub CSPM:** where can the team review integrated findings centrally?
- **Response workflow:** what approved action should isolate, restrict, notify, or investigate further?

Do not confuse **sensitive content**, **permitted access**, and **actual suspicious access**. They require different evidence.

### Example C: growing to many AWS accounts

1. Use **Control Tower** to establish and govern the landing zone and account provisioning.
2. Use **Config** for selected configuration recording and compliance evaluations.
3. Use **Firewall Manager** to administer supported protection policies across scoped accounts/resources.
4. Configure delegated administration and organization features for applicable detection services.
5. Use **Security Hub CSPM** for central posture/finding visibility and **Security Lake** if normalized security-log analytics is also required.

Do not assume deploying one central service configures all the others. Each integration has its own coverage, permissions, and onboarding requirements.

## Practice scenarios

These are original learning exercises, not recalled exam questions. Pick the smallest service or combination that satisfies the stated requirements.

| # | Scenario | Best fit | Why the close alternative loses |
|---|---|---|---|
| 1 | An ALB application receives SQL injection strings in query parameters. | WAF | Security groups cannot evaluate SQL strings. |
| 2 | A critical public service requires enhanced DDoS protection and specialist response assistance. | Shield Advanced | Standard does not provide the same enhanced capabilities. |
| 3 | Rotate a database password regularly without hard-coding it in application code. | Secrets Manager | KMS handles keys, not the full database-password lifecycle. |
| 4 | Detect API activity suggesting stolen AWS credentials. | GuardDuty | Inspector looks for weaknesses rather than this behavioral threat. |
| 5 | Find vulnerable libraries in ECR images. | Inspector enhanced scanning | Macie classifies sensitive S3 content. |
| 6 | Locate personal information in uploaded S3 documents. | Macie | Access Analyzer evaluates access permissions. |
| 7 | Enforce stateful intrusion prevention for routed outbound VPC traffic. | Network Firewall | WAF is focused on supported web application entry points. |
| 8 | Apply a common WAF policy to current and future in-scope applications across an organization. | Firewall Manager with WAF | Config can assess settings but is not the central WAF policy-management service. |
| 9 | Centrally view threat findings, vulnerability findings, and security-standard checks. | Security Hub CSPM | GuardDuty alone does not provide all of those functions. |
| 10 | Investigate relationships between an IAM identity, IP address, and suspicious instance activity. | Detective | A findings dashboard alone does not provide the same investigation workflow. |
| 11 | Identify an S3 policy that permits access from outside the organization. | IAM Access Analyzer | Macie is unnecessary if no content classification is requested. |
| 12 | Reconstruct a security group's previous configuration and evaluate compliance. | Config | CloudTrail records API activity rather than serving as the resource configuration history service. |
| 13 | Determine which principal changed a security group's ingress rules. | CloudTrail | Config supplies state/history, not the primary API caller audit record. |
| 14 | Provision standardized governed accounts for new business units. | Control Tower | Organizations alone does not provide the complete landing-zone orchestration. |
| 15 | Deny a specific API action across existing member accounts. | Organizations SCP | A full Control Tower deployment is not required just for this policy. |
| 16 | Block VPC Resolver queries for a list of malicious domains. | Resolver DNS Firewall | Network Firewall does not inspect the internal Resolver query path. |
| 17 | Build a normalized S3 security-data foundation for several analytics subscribers. | Security Lake | Security Hub is not the equivalent security-log data lake. |
| 18 | Detect an unapproved setting and automatically run a repair procedure. | Config rule plus configured remediation | A rule result alone does not perform the repair. |
| 19 | Detect a compromised EC2 instance and then quarantine it automatically. | GuardDuty plus a configured response workflow | Detection alone does not implement quarantine. |
| 20 | Check supported CloudFormation resource properties before provisioning in governed accounts. | Control Tower proactive control | A detective Config rule evaluates deployed resource state instead. |

## Revision checklist

Before choosing an answer, ask:

1. **What is the object?** Web request, network packet, DNS query, secret, software package, S3 content, policy, resource configuration, or account?
2. **What is the action?** Prevent, detect, classify, audit, investigate, aggregate, rotate, or govern?
3. **What is the scope?** One resource, one account, multiple accounts, or multiple Regions?
4. **What must actually change?** A finding is different from blocking traffic or repairing infrastructure.
5. **What dependencies matter?** Supported resources, Config recording, agents for selected features, routing, permissions, or organization onboarding?
6. **What is the simplest complete answer?** Prefer managed capabilities that meet the requirements, but do not add unrelated services.

### One-line recall

- **WAF:** filter web requests.
- **Shield:** defend availability against DDoS.
- **Secrets Manager:** manage and rotate application secrets.
- **GuardDuty:** detect threats.
- **Inspector:** find vulnerabilities.
- **Macie:** discover sensitive S3 data.
- **Network Firewall:** inspect and filter network traffic.
- **Security Hub CSPM:** centralize posture checks and findings.
- **Security Hub:** correlate signals and prioritize exposures.
- **Detective:** investigate suspicious activity.
- **Access Analyzer:** analyze permissions and unintended access.
- **Config:** record configuration and evaluate compliance.
- **Control Tower:** establish and govern multi-account environments.
- **Firewall Manager:** administer protection policies centrally.
- **DNS Firewall:** filter VPC Resolver queries.
- **Security Lake:** centralize normalized security data.
