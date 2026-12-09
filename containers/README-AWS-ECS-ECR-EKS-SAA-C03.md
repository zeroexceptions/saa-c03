# AWS Container Services — SAA-C03 Study Guide

> Amazon ECS (EC2 and Fargate), Amazon ECR, Amazon EKS, security, networking, scaling, storage, deployments, cost optimization and exam traps.

## Contents

1. [Study priorities](#1-study-priorities)
2. [The bigger picture](#2-the-bigger-picture)
3. [ECS fundamentals](#3-ecs-fundamentals)
4. [EC2 vs Fargate](#4-ec2-vs-fargate)
5. [IAM roles](#5-iam-roles)
6. [Scaling and capacity providers](#6-scaling-and-capacity-providers)
7. [Networking and load balancing](#7-networking-and-load-balancing)
8. [Private connectivity](#8-private-connectivity)
9. [Storage](#9-storage)
10. [Deployments and resilience](#10-deployments-and-resilience)
11. [ECR](#11-ecr)
12. [EKS](#12-eks)
13. [EKS security and scaling](#13-eks-security-and-scaling)
14. [Placement and discovery](#14-placement-and-discovery)
15. [Service selection and cost](#15-service-selection-and-cost)
16. [Hybrid containers](#16-hybrid-containers)
17. [Production architecture](#17-production-architecture)
18. [Exam traps](#18-exam-traps)
19. [Practice questions](#19-practice-questions)
20. [Hands-on roadmap and references](#20-hands-on-roadmap-and-references)

## 1. Study priorities

These are suggested study priorities, not official question-frequency statistics. SAA-C03 tests architectural choices, not Kubernetes administration or memorization of CLI syntax.

| Topic | Priority | Depth |
|---|---|---|
| ECS EC2 vs Fargate | Very high | Deep |
| Task role vs execution role | Very high | Deep |
| Service vs cluster scaling | Very high | Deep |
| Networking, ALB, private ECR access | Very high | Deep |
| EFS and persistent storage | High | Deep |
| ECR security, lifecycle, replication | High | Working knowledge |
| EKS vs ECS, worker options, workload identity | High | Working knowledge |
| Capacity providers and Spot | High | Working knowledge |
| Deployment and availability | High | Working knowledge |
| Placement strategies and discovery | Medium | Conceptual |
| EKS Anywhere, ECS Anywhere, EKS Distro | Lower | Conceptual |
| Kubernetes YAML, kubectl, control-plane internals | Lower | Surface level |

## 2. The bigger picture

```mermaid
flowchart TD
    ECR[Amazon ECR: image registry] --> ECS[Amazon ECS: AWS-native orchestration]
    ECR --> EKS[Amazon EKS: Kubernetes orchestration]
    ECS --> EC2[EC2: worker infrastructure]
    ECS --> F[AWS Fargate: serverless compute]
    EKS --> EC2
    EKS --> F
```

- **ECR** stores container images; it does not execute them.
- **ECS** and **EKS** schedule and orchestrate workloads.
- **EC2** and **Fargate** provide the compute on which workloads execute.
- ECR is optional: other supported container registries can also provide images.

| Combination | Meaning |
|---|---|
| ECS + EC2 | AWS-native orchestration with EC2 workers |
| ECS + Fargate | AWS-native orchestration without managing servers |
| EKS + EC2 | Kubernetes with EC2 worker nodes |
| EKS + Fargate | Kubernetes with serverless pod execution |

## 3. ECS fundamentals

ECS schedules containers, maintains desired capacity, replaces unhealthy service tasks, coordinates deployments and integrates with IAM, load balancers, CloudWatch and other AWS services.

```mermaid
flowchart TD
    C[ECS cluster] --> S[ECS service: desired count 3]
    D[Task definition: image, CPU, memory, IAM, network] --> T1[Task 1]
    D --> T2[Task 2]
    D --> T3[Task 3]
    S --> T1
    S --> T2
    S --> T3
    T1 --> A[Application container]
    T1 --> B[Sidecar container]
    C --> J[Standalone or scheduled task]
```

| Component | Purpose |
|---|---|
| Cluster | Logical grouping of workloads and available capacity |
| Task definition | Versioned blueprint describing one or more containers |
| Task | Running instance of a task definition |
| Service | Maintains desired task count and manages deployment/replacement |
| Container instance | EC2 worker registered with ECS |
| ECS agent | Component that communicates between EC2 worker and ECS |

A task definition includes image URI, CPU, memory, port mappings, roles, secrets, logs, health checks, volumes and network mode. Register a new revision and update the service to deploy a changed configuration. With `awsvpc`, containers within a task can communicate through localhost.

**Example:** A service has desired count 4. One task crashes. ECS schedules a replacement, subject to capacity and configuration. A standalone task does not have this service-level desired-count guarantee.

| Workload | Mechanism |
|---|---|
| Continuous API or web application | ECS service |
| Continuous Celery/SQS worker | ECS service |
| One-time migration | Standalone task (`RunTask`) |
| Nightly report | EventBridge Scheduler + ECS task |
| Large managed batch job queues | AWS Batch |

**Exam traps:** A cluster does not necessarily contain EC2 instances. A task definition is not a running task. A service is not necessary for a one-time scheduled job.

## 4. EC2 vs Fargate

| Feature | Traditional ECS on EC2 | ECS on Fargate |
|---|---|---|
| Control plane | AWS managed | AWS managed |
| Worker provisioning and OS patching | Customer | AWS |
| Pricing | Provisioned EC2 capacity | Requested task resources and runtime |
| Host access/custom AMI | Yes | No |
| GPU/privileged container support | Supported configurations | No |
| Network modes | Multiple | `awsvpc` |
| Capacity scaling | ASG/capacity provider | AWS supplies capacity |
| Task scaling | Service Auto Scaling | Service Auto Scaling |
| Spot | EC2 Spot | Fargate Spot |

Choose **EC2** for specialized hardware, GPUs, custom OS/kernel, host-level agents, privileged workloads or efficient packing of predictable workloads. Choose **Fargate** for minimal server management, variable workloads and occasional container jobs. Fargate CPU/memory combinations are constrained; you do not choose an EC2 instance type.

Fargate is not an orchestrator, does not automatically scale application replicas, and does not have Lambda's 15-minute invocation limit. Fargate is not invariably cheaper than EC2.

Newer options such as ECS Managed Instances also exist; understand the classic EC2/Fargate distinction first.

## 5. IAM roles

```mermaid
flowchart LR
    A[Application code] --> TR[Task role] --> S[S3 / SQS / DynamoDB]
    B[ECS agent or Fargate infrastructure] --> ER[Task execution role] --> E[ECR / Logs / injected secrets]
    C[EC2 container instance] --> IR[Container instance role] --> CP[ECS control plane]
```

| Role | Responsibility | Examples |
|---|---|---|
| Task role | Permissions for application code | S3 upload, DynamoDB reads, SQS consumption, runtime Secrets Manager calls |
| Task execution role | Permissions for infrastructure to launch/support tasks | Fargate ECR pulls, awslogs, task-definition secret injection |
| Container instance role | Permissions for ECS EC2 worker/agent | Register instance, communicate with ECS; traditional EC2 image pulls and logging may use this role |
| Infrastructure role | Specific ECS-managed infrastructure operations | ECS-managed EBS volume attachment |
| ECS service-linked role | Allows ECS to manage integrated resources | Load balancer registration and related operations |

Common managed policies: `AmazonECSTaskExecutionRolePolicy`, `AmazonEC2ContainerServiceforEC2Role`. Add least-privilege permissions where needed (e.g., `secretsmanager:GetSecretValue`, `ssm:GetParameters`, `kms:Decrypt`). Task and execution role trust policies normally trust `ecs-tasks.amazonaws.com`. A deployer passing these roles generally requires appropriate `iam:PassRole` permissions.

Example task role permission (application uploads objects):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "s3:PutObject",
    "Resource": "arn:aws:s3:::company-reports/*"
  }]
}
```

The AWS SDK retrieves temporary task credentials automatically. Do not bake access keys into images. Use separate task roles for separate applications, not one broad EC2 instance role. On EC2, also protect access to instance metadata and recognize that containers sharing a host are not a hard security boundary.

**Key trap:** ECS injecting a secret at startup uses the execution role; application code fetching it using the SDK uses the task role. Injected secrets are not automatically refreshed when rotated; launch new tasks or retrieve dynamically as appropriate.

## 6. Scaling and capacity providers

```mermaid
flowchart TD
    A[Traffic or queue backlog increases] --> B[ECS Service Auto Scaling]
    B --> C[Desired task count increases]
    C --> D{EC2 or Fargate?}
    D -->|EC2| E[Capacity provider managed scaling]
    E --> F[EC2 Auto Scaling group adds instances]
    D -->|Fargate| G[AWS supplies task compute capacity]
```

**Service Auto Scaling** uses Application Auto Scaling to adjust the number of tasks. Metrics include average CPU, average memory, ALB request count per target and suitable custom metrics (e.g., SQS backlog per running task). Policies include target tracking, step scaling, scheduled scaling and supported predictive scaling.

**Cluster Auto Scaling** uses an EC2 ASG capacity provider with managed scaling to add/remove worker capacity. Scaling tasks alone cannot resolve insufficient EC2 CPU or memory. With Fargate, there is no customer-managed ASG layer; quotas and available capacity still matter.

| Capacity provider | Purpose |
|---|---|
| `FARGATE` | Regular Fargate capacity |
| `FARGATE_SPOT` | Discounted interruptible ECS Fargate capacity |
| ASG capacity provider | EC2 capacity associated with an Auto Scaling group |

**Base and weight example:** For 10 tasks, set FARGATE base 2, weight 1, and FARGATE_SPOT weight 3. First 2 go to regular Fargate; remaining 8 are distributed in a 1:3 ratio (illustratively 4 regular and 6 Spot in total). Only one provider can have a base in a strategy.

Fargate Spot can offer up to 70% savings versus regular Fargate and may interrupt tasks with a two-minute warning. Use idempotent, retryable workers, SQS visibility timeouts and graceful shutdown. No automatic fallback to regular Fargate when Spot is unavailable. A cluster can associate multiple provider types, but a single strategy cannot mix traditional ASG and Fargate providers.

**Exam trap:** Fargate Spot is a capacity provider, not a launch type; EKS Fargate does not support Fargate Spot.

## 7. Networking and load balancing

| Network mode | Behavior | Support |
|---|---|---|
| `awsvpc` | Each task has its own ENI/private IP and security groups | EC2 and Fargate |
| `bridge` | Docker bridge and host port mappings | Linux EC2 |
| `host` | Uses host network directly | Linux EC2 |
| `none` | No external networking | Linux EC2 |

`awsvpc` enables task-level security groups, VPC Flow Logs visibility and direct private IP communication. Fargate requires it. Subnet IP capacity matters as task count grows; EC2 ENI limits may also constrain placement.

```mermaid
flowchart TD
    U[Internet users] --> DNS[Route 53]
    DNS --> ALB[Public ALB: HTTPS / ACM]
    ALB --> A[Private ECS task: AZ A]
    ALB --> B[Private ECS task: AZ B]
    A --> DB[RDS Multi-AZ: private database subnets]
    B --> DB
```

Security groups: ALB allows inbound HTTPS 443 from clients; task SG permits application port from ALB SG; database SG permits database port from task SG. Private tasks need no public IP for ALB ingress.

| Requirement | Choice |
|---|---|
| HTTP/HTTPS, host/path routing | ALB |
| TCP/UDP, static IP requirements | NLB |
| `awsvpc` tasks (including Fargate) | Target group type `ip` |
| EC2 bridge networking with dynamic host ports | Instance target plus dynamically registered port |

Dynamic port example: three containers on one EC2 worker all listen on 8080 internally, while host ports 32768, 32769 and 32770 map to them. ECS registers the host/port combinations with the ALB. In `awsvpc`, distinct task IPs allow reuse of the same application port without this host-port pattern.

## 8. Private connectivity

Private tasks can use a NAT Gateway to reach public endpoints and external APIs, or VPC endpoints to reach supported AWS services without internet access.

```mermaid
flowchart LR
    T[Private Fargate task] --> A[ECR API interface endpoint]
    T --> B[ECR DKR interface endpoint]
    T --> C[S3 gateway endpoint: image layers]
    T --> D[CloudWatch Logs interface endpoint]
    T --> E[Secrets Manager interface endpoint]
    T -. optional external API access .-> N[NAT Gateway in public subnet]
    N --> I[Internet Gateway]
```

For a typical fully private ECR pull on modern Fargate Linux platform versions:

| Endpoint | Type |
|---|---|
| `com.amazonaws.region.ecr.api` | Interface |
| `com.amazonaws.region.ecr.dkr` | Interface |
| `com.amazonaws.region.s3` | Gateway |

ECR image layers are stored in S3. The S3 gateway endpoint must be associated with relevant route tables. Enable private DNS for applicable interface endpoints and allow HTTPS 443 from tasks on endpoint security groups. IAM and endpoint policies must also permit access.

Add Logs, Secrets Manager, SSM or other endpoints as needed. Private EC2-based ECS clusters may also need ECS-specific endpoints. Fargate tasks do not normally need ECS control-plane endpoints. Certain special image pull cases (e.g., first pull through a pull-through cache) can require internet access; do not assume the endpoint trio covers every possible image source.

**Trap:** IAM permissions do not provide network connectivity. Conversely, a VPC endpoint does not grant IAM authorization. NAT is appropriate for general outbound internet access; endpoints are appropriate for private AWS service access. Compare costs rather than assuming interface endpoints are always cheaper.

## 9. Storage

| Requirement | Choice |
|---|---|
| Temporary scratch/cache | Ephemeral storage |
| Shared POSIX filesystem across tasks/AZs | Regional EFS |
| Task-specific high-performance block storage | Supported ECS EBS integration |
| Durable object storage | S3 |
| Relational application state | RDS/Aurora |
| Shared cache/session data | ElastiCache |
| Key-value persistent state | DynamoDB |

Fargate Linux tasks on supported platform versions have 20 GiB ephemeral storage by default, configurable up to 200 GiB. Container images consume part of this space. It is lost when tasks stop.

EFS is shared persistent file storage supported by Linux ECS EC2 and Fargate tasks. Use mount targets, security groups permitting NFS TCP 2049, encryption, access points and IAM authorization as appropriate. Regional EFS supports multi-AZ architecture.

**EBS update:** Older courses may say ECS Fargate cannot use EBS. Supported ECS EC2 and Linux Fargate tasks can use ECS-managed EBS volumes. One managed volume per task; not a shared cross-AZ filesystem. ECS service task volumes are deleted at task termination; standalone task volumes can be configured to persist. An ECS infrastructure role is needed. EKS Fargate does not support EBS volumes.

**Exam trap:** EBS Multi-Attach is not a substitute for a general-purpose shared multi-AZ filesystem. Choose EFS for concurrent POSIX file access across AZs.

## 10. Deployments and resilience

| Approach | Meaning |
|---|---|
| Rolling | Gradual replacement of old tasks |
| Blue/green | Separate old and new environments with traffic switch |
| Canary | Small traffic fraction initially goes to new version |
| Linear | Traffic shifts in increments |
| Circuit breaker | Detect failed ECS rolling deployment and optionally roll back |

For rolling deployment, `minimumHealthyPercent` controls the minimum healthy capacity and `maximumPercent` controls the upper task count. With desired count 4, min 100%, max 200%, ECS may run up to 8 tasks temporarily if sufficient capacity exists.

Traditional exam questions may use CodeDeploy + ECS + ALB for blue/green and traffic shifting; newer ECS-native deployment strategies are also available. Health checks and grace periods matter for slow-starting applications.

Design for multiple AZs, multiple service tasks, load balancer health checks, sufficient worker capacity, task replacement, external state and scaling. Four tasks on one EC2 instance do not protect against that instance failing. For asynchronous workloads use SQS decoupling, retry handling, DLQs and idempotency.

## 11. ECR

ECR is a managed private/public container image registry. It does not build images or run containers by itself.

```mermaid
flowchart LR
    S[Source code + Dockerfile] --> C[CI/CD builds image]
    C --> E[ECR repository]
    E --> A[ECS tasks]
    E --> K[EKS pods]
    E --> L[Supported Lambda container-image deployment]
```

| Term | Meaning |
|---|---|
| Registry | Account/Region registry for private ECR |
| Repository | Collection of related container images |
| Tag | Human-readable version label |
| Digest | Content-based identifier for an exact image |
| Repository policy | Resource-based access control |
| Lifecycle policy | Automatic expiration/management of images |

Example URI: `123456789012.dkr.ecr.us-east-1.amazonaws.com/backend:v2`.

### Authentication and cross-account access

ECR integrates with IAM and temporary registry authentication tokens (valid for 12 hours). Example login:

```bash
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 123456789012.dkr.ecr.us-east-1.amazonaws.com
```

For Account B to pull images from Account A, configure the appropriate repository policy in A and identity permissions in B. The pulling identity needs `ecr:GetAuthorizationToken` via IAM, plus pull actions such as `ecr:BatchGetImage` and `ecr:GetDownloadUrlForLayer`. For ECS Fargate, this is the task execution role. ECR supports encryption at rest and KMS options, as well as PrivateLink.

### Scanning, lifecycle and immutability

| Requirement | Mechanism |
|---|---|
| OS vulnerability detection | Basic scanning (manual/scan on push) |
| Continuous OS and language package vulnerability detection | Enhanced scanning with Amazon Inspector |
| Automatically remove old images | Lifecycle policy |
| Prevent protected tags from being overwritten | Tag immutability |
| Pin exact content | Image digest |
| Copy new images across accounts/Regions | ECR replication |

Enhanced scanning can generate EventBridge notifications. Macie is for sensitive data discovery in S3; WAF is for web request filtering, not container vulnerability scanning.

Lifecycle policies can expire untagged images or retain a selected number of versions. Ensure active deployment and rollback images remain available; deleting a needed image can prevent future task launches. Immutability prevents overwriting protected tags, not necessarily image deletion. Pushing a new image does not by itself redeploy an ECS service: update its task definition or trigger an appropriate deployment.

### Replication

Cross-account and cross-Region replication helps DR and local image pulls. It is asynchronous, does not deploy workloads, and does not automatically backfill images pushed before replication was enabled. Destination permissions may be required for cross-account replication.

## 12. EKS

Amazon EKS provides a managed Kubernetes control plane. Choose it when Kubernetes compatibility, existing manifests, Kubernetes tooling or migration of existing Kubernetes workloads is a requirement.

```mermaid
flowchart TD
    C[AWS-managed EKS control plane: API server, etcd, scheduler, controllers] --> N[EC2 worker nodes]
    C --> F[Fargate profiles]
    N --> P1[Pods on EC2]
    F --> P2[Pods on Fargate]
```

| ECS concept | Approximate Kubernetes equivalent |
|---|---|
| Cluster | Cluster |
| Task | Pod |
| Task definition | Pod spec/workload template |
| ECS service | Deployment and related controllers |
| Container instance | Worker node |
| Service Auto Scaling | Horizontal Pod Autoscaler |
| Cluster Auto Scaling | Cluster Autoscaler/Karpenter |

A Kubernetes Service provides stable network access to pods; it is NOT equivalent to an ECS service that maintains desired replicas.

EKS control plane is managed and highly available across AZs. Data-plane resilience remains an architectural responsibility. Compute options include self-managed nodes, managed node groups, Fargate and newer EKS Auto Mode. Managed node groups simplify worker lifecycle but are not equivalent to Fargate.

### EKS EC2 vs Fargate

| Feature | EC2 | Fargate |
|---|---|---|
| GPU | Supported | No |
| DaemonSets/privileged containers | Supported | No |
| Host-level access | Yes | No |
| EBS | Supported | No |
| EFS | Supported | Supported configurations (static provisioning on Fargate) |
| Spot | EC2 Spot | No Fargate Spot |
| Worker provisioning | Customer/managed node tooling | AWS |

Fargate profiles select pods using namespaces and optional labels. EKS Fargate runs in private subnets, uses IP load balancer targets and isolates individual pods on compute. It does not support DaemonSets or GPU workloads. Distinguish these limitations from ECS Fargate (which supports Fargate Spot and supported EBS integration).

## 13. EKS security and scaling

| IAM role/mechanism | Purpose |
|---|---|
| Cluster IAM role | EKS cluster-related AWS operations |
| Node IAM role | EC2 worker components and infrastructure operations |
| Fargate pod execution role | Fargate infrastructure and image pulling, not application permissions |
| IRSA | Application-specific IAM permissions via Kubernetes service account/OIDC |
| EKS Pod Identity | Application-specific IAM permissions via supported Pod Identity Agent infrastructure |

```mermaid
flowchart LR
    P[Pod] --> SA[Kubernetes service account]
    SA --> O[OIDC identity token]
    O --> STS[STS AssumeRoleWithWebIdentity]
    STS --> R[Temporary IAM credentials]
    R --> S[S3 / DynamoDB / other AWS APIs]
```

IRSA requires appropriate IAM OIDC provider/trust configuration and least-privilege role policies. EKS Pod Identity simplifies role association on supported infrastructure without a separate IAM OIDC provider per cluster. Use IRSA for EKS Fargate pods. Human access to the Kubernetes API and Kubernetes RBAC are separate from workload IAM permissions.

| Scaling mechanism | Scales |
|---|---|
| HPA | Pod replica count |
| VPA | Pod resource requests |
| Cluster Autoscaler | Worker node group size |
| Karpenter | EC2 capacity based on workload requirements |
| Fargate | Compute for scheduled Fargate pods |

**Exam trap:** HPA cannot add EC2 nodes. If pods are pending because the cluster has insufficient node capacity, configure appropriate node scaling. Do not grant all application permissions through a shared worker node role.

## 14. Placement and discovery

Traditional ECS EC2 placement:

| Strategy/constraint | Purpose |
|---|---|
| Spread | Distribute tasks across AZs or instances |
| Binpack | Pack based on CPU or memory to reduce unused capacity |
| Random | Choose eligible instances randomly |
| `distinctInstance` | Place tasks on different container instances |
| `memberOf` | Select instances matching attributes |

```text
Spread:   [2 tasks] [2 tasks] [2 tasks]
Binpack:  [4 tasks] [2 tasks] [0 tasks]
Random:   [1 task ] [3 tasks] [2 tasks]
```

Fargate does not expose the same customer-controlled placement strategies/constraints. Select multiple suitable subnets/AZs for resilience.

Task/pod IPs change when workloads are replaced. Use ECS Cloud Map for service discovery, ECS Service Connect for simplified service-to-service connectivity, and Kubernetes Services/CoreDNS for EKS. No need for a public load balancer per internal microservice.

## 15. Service selection and cost

| Requirement | Service |
|---|---|
| AWS-native orchestration, no server management | ECS Fargate |
| GPU or host-level control, no Kubernetes requirement | ECS EC2 |
| Existing Kubernetes workloads | EKS |
| Kubernetes without managing eligible pod workers | EKS Fargate |
| Short event-driven invocation (up to 15 minutes) | Lambda |
| Long-running containerized application | ECS/EKS |
| Managed batch scheduling and queues | AWS Batch |
| General-purpose VM and OS control | EC2 |
| Managed application platform | Elastic Beanstalk |

ECS classic EC2/Fargate orchestration has no additional control-plane fee; underlying resources incur charges. EKS generally has a per-cluster charge plus compute and other resources. Newer managed compute offerings may have additional pricing.

| Cost mechanism | EC2 | ECS Fargate |
|---|---|---|
| Compute Savings Plans | Yes | Yes |
| EC2 Instance Savings Plans | Yes | No |
| EC2 Reserved Instances | Yes | No |
| Spot | EC2 Spot | Fargate Spot |

Use right-sized tasks, binpack for efficient EC2 capacity, Spot for interruptible workloads, lifecycle policies for obsolete images, and scheduled Fargate tasks for occasional workloads. Compare NAT vs interface endpoint charges based on usage. Fargate bills requested resources/runtime, not just utilized CPU; EC2 bills provisioned instances even if idle.

## 16. Hybrid containers

| Service | Purpose |
|---|---|
| ECS Anywhere | ECS control plane managing workloads on external/on-premises machines |
| EKS Anywhere | Kubernetes clusters on customer-managed infrastructure |
| EKS Distro | AWS-maintained Kubernetes distribution |
| AWS Outposts | AWS infrastructure installed at customer premises |

Focus on selecting the service rather than installation details.

## 17. Production architecture

```mermaid
flowchart TD
    U[Users] --> R[Route 53]
    R --> CF[CloudFront + WAF]
    CF --> ALB[Public ALB across AZs]
    ALB --> FE[Private ECS frontend service]
    ALB --> BE[Private ECS backend service]
    BE --> DB[RDS Multi-AZ]
    BE --> CACHE[ElastiCache]
    BE --> Q[SQS queue]
    Q --> W[ECS workers: Fargate and Fargate Spot]
    W --> EFS[Regional EFS if shared files required]
    ECR[ECR] -. images .-> FE
    ECR -. images .-> BE
    ECR -. images .-> W
    IAM[IAM task and execution roles] -. permissions .-> BE
    SM[Secrets Manager] -. secrets .-> BE
    CW[CloudWatch] -. metrics and logs .-> W
    EB[EventBridge Scheduler] --> J[Scheduled Fargate task]
```

| SAA-C03 domain | Architectural decisions |
|---|---|
| Secure architectures (30%) | IAM, private subnets, security groups, secrets, endpoints |
| Resilient architectures (26%) | Multi-AZ, replacement, ALB, queue decoupling |
| High-performing architectures (24%) | Scaling, caching, appropriate compute and storage |
| Cost-optimized architectures (20%) | Spot, rightsizing, lifecycle, capacity providers |

These are domain weights, not container-specific question weights.

## 18. Exam traps

| # | Requirement or misleading option | Correct concept |
|---|---|---|
| 1 | Run containers without server provisioning | ECS Fargate |
| 2 | Managed Kubernetes | EKS |
| 3 | Eligible Kubernetes pods without worker management | EKS Fargate |
| 4 | GPU ECS workloads | ECS EC2 |
| 5 | GPU Kubernetes workloads | EKS EC2 |
| 6 | Store container images | ECR |
| 7 | ECS application accesses S3 | Task role |
| 8 | Fargate pulls private ECR images | Execution role |
| 9 | ECS EC2 worker registers with cluster | Container instance role |
| 10 | EKS application AWS permissions | IRSA / supported Pod Identity |
| 11 | Increase ECS task count | Service Auto Scaling |
| 12 | Add ECS EC2 workers | Capacity provider + ASG |
| 13 | Increase pod replicas | HPA |
| 14 | Add Kubernetes EC2 workers | Cluster Autoscaler/Karpenter |
| 15 | Discounted interruptible ECS serverless compute | Fargate Spot |
| 16 | Shared filesystem across AZs | Regional EFS |
| 17 | Task-specific block storage | Supported ECS EBS integration |
| 18 | Continuous image vulnerability scanning | ECR enhanced scanning / Inspector |
| 19 | Expire obsolete images | ECR lifecycle policy |
| 20 | Prevent tag overwrite | ECR tag immutability |
| 21 | Replicate images to DR Region | ECR replication |
| 22 | Cross-account ECR pulls | Repository policy + IAM |
| 23 | Private ECR pulls without NAT | ECR API/DKR + S3 endpoints |
| 24 | Separate task security groups | awsvpc |
| 25 | Fargate ALB target type | IP |
| 26 | Same container port on one EC2 host | Dynamic host port mapping (bridge) |
| 27 | Distribute tasks across AZs | Spread |
| 28 | Pack tasks onto fewer workers | Binpack |
| 29 | Nightly container job | EventBridge Scheduler + ECS task |
| 30 | ECS internal DNS discovery | Cloud Map |
| 31 | Inject secret at startup vs fetch at runtime | Execution role vs task role |
| 32 | Long job packaged as Lambda image | Still subject to 15-minute limit |
| 33 | Push updated image to ECR | Requires appropriate ECS deployment to replace tasks |
| 34 | EKS Fargate Spot or EBS | Not supported |
| 35 | Fargate automatically scales task count | False: configure service scaling |
| 36 | ECR replication recreates application | False: deploy destination compute separately |
| 37 | Managed EKS control plane means all workers managed | False: depends on compute option |
| 38 | All replicas on one EC2 host provide HA | False: distribute across failure domains |
| 39 | VPC endpoint alone grants access | False: IAM and endpoint policies also apply |
| 40 | Fargate Spot automatically falls back to on-demand | False |

## 19. Practice questions

Original study questions, not actual exam dumps. Attempt before opening the answers.

### Q1 — Minimal overhead
A company wants to deploy a Docker application with no Kubernetes requirement and no server provisioning or OS patching.

A. ECS EC2  
B. ECS Fargate  
C. EKS self-managed nodes  
D. EC2 ASG

<details><summary>Answer</summary>

**B.** Fargate removes worker server management, while ECS avoids unnecessary Kubernetes complexity.
</details>

### Q2 — Application permissions
A Fargate application must upload files to S3.

A. Execution role  
B. EC2 instance profile  
C. Task role  
D. ECR repository policy

<details><summary>Answer</summary>

**C.** Application AWS API permissions belong to the task role.
</details>

### Q3 — Pending tasks
ECS EC2 scales from 10 to 30 tasks; some remain pending due to insufficient CPU capacity.

A. Increase ALB idle timeout  
B. Service Connect  
C. ECR replication  
D. ASG capacity provider with managed scaling

<details><summary>Answer</summary>

**D.** Service scaling increases task count; cluster scaling adds worker capacity.
</details>

### Q4 — Shared storage
Fargate tasks across two AZs must concurrently access a shared POSIX filesystem.

A. EBS  
B. Regional EFS  
C. Instance store  
D. Ephemeral storage

<details><summary>Answer</summary>

**B.** Regional EFS provides persistent shared file storage across AZs.
</details>

### Q5 — Continuous image scanning
Detect newly discovered OS and programming-language package vulnerabilities in ECR images.

A. WAF  
B. Macie  
C. ECR enhanced scanning with Inspector  
D. Shield

<details><summary>Answer</summary>

**C.** Enhanced scanning supports continuous vulnerability monitoring through Inspector.
</details>

### Q6 — Scheduled long-running job
A container generates a report for 40 minutes every night. Minimize operational overhead and idle compute.

A. Scheduled Lambda  
B. Always-on EC2  
C. EKS dedicated nodes  
D. EventBridge Scheduler + Fargate task

<details><summary>Answer</summary>

**D.** Run a standalone task on schedule; Lambda's 15-minute limit is insufficient.
</details>

### Q7 — Private ECR access
Which endpoint combination supports a typical private ECR pull on modern Fargate without NAT?

A. ECR API/DKR only  
B. S3 only  
C. ECR API/DKR + S3  
D. ECS endpoint only

<details><summary>Answer</summary>

**C.** ECR operations use the two interface endpoints, while S3 supplies image layers.
</details>

### Q8 — Kubernetes migration
A company wants to migrate existing Kubernetes manifests with minimal changes.

A. ECS  
B. EKS  
C. Lambda  
D. ECR

<details><summary>Answer</summary>

**B.** EKS provides managed Kubernetes compatibility.
</details>

### Q9 — Efficient placement
Pack ECS EC2 tasks to minimize unused memory across instances.

A. Spread  
B. Random  
C. Binpack  
D. distinctInstance

<details><summary>Answer</summary>

**C.** Binpack places tasks based on available CPU or memory to improve utilization.
</details>

### Q10 — Interruptible jobs
Retryable SQS workers run on ECS Fargate. Minimize compute costs.

A. Dedicated Hosts  
B. Fargate Spot  
C. EC2 Reserved Instances for Fargate  
D. EKS Fargate Spot

<details><summary>Answer</summary>

**B.** Fargate Spot is discounted interruptible ECS compute. Ensure jobs tolerate interruption.
</details>

## 20. Hands-on roadmap and references

Suggested 10-hour study allocation (not an official AWS requirement):

| Topic | Hours |
|---|---:|
| ECS fundamentals and EC2/Fargate | 2 |
| IAM roles | 1 |
| Networking and endpoints | 1.5 |
| Scaling, Spot, capacity providers | 1.5 |
| ECR | 1 |
| EKS and workload identity | 1.5 |
| Storage, deployment, hybrid services | 0.5 |
| Practice questions | 1 |

### Lab checklist

- [ ] Create a private ECR repository and push an image.
- [ ] Create an ECS Fargate cluster and task definition.
- [ ] Configure separate task and execution roles.
- [ ] Deploy two service tasks across AZs behind an ALB using IP targets.
- [ ] Configure private subnets and task security groups.
- [ ] Configure Service Auto Scaling and observe CloudWatch metrics.
- [ ] Give application code S3 access through a task role.
- [ ] Configure ECR scanning, lifecycle and tag immutability.
- [ ] Review private ECR image pulls using VPC endpoints.
- [ ] Review EKS managed node groups, Fargate profiles, IRSA and Pod Identity.
- [ ] Delete unused lab resources (ALB, NAT Gateway, endpoints, EC2, EKS, storage and logs) to avoid ongoing charges.

### Official AWS references

- [SAA-C03 exam guide](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03.html)
- [In-scope services](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/saa-03-in-scope-services.html)
- [ECS developer guide](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html)
- [ECS IAM roles](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-iam-role-overview.html)
- [ECS Service Auto Scaling](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-auto-scaling.html)
- [ECS cluster auto scaling](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/cluster-auto-scaling.html)
- [ECS EBS volumes](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ebs-volumes.html)
- [ECR user guide](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html)
- [ECR VPC endpoints](https://docs.aws.amazon.com/AmazonECR/latest/userguide/vpc-endpoints.html)
- [ECR image scanning](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning.html)
- [EKS user guide](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html)
- [EKS Fargate](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html)
- [IRSA](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html)
- [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)

---

**Final mental model:** ECR stores images; ECS/EKS orchestrate; EC2/Fargate execute; task roles authorize applications; execution roles support task startup; service scaling adds tasks; capacity scaling adds workers; EFS shares persistent files.

This README consolidates the preceding study discussion. Feature availability, supported platform versions and exam scope can evolve; consult the linked AWS documentation before implementing a production architecture. Mermaid diagrams render in compatible Markdown viewers such as GitHub; other viewers may show their source.
