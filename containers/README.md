# AWS Containers: ECS, EC2, Fargate, ECR, and EKS

Detailed study notes for **AWS Certified Solutions Architect – Associate (SAA-C03)**, covering service selection, architecture, important concepts, and common exam traps.

Based on AWS documentation reviewed on December 8, 2026. Features evolve; use the linked documentation when checking platform-specific restrictions. Practice questions below are original examples, not actual exam questions.

## Contents

1. [The container service model](#1-the-container-service-model)
2. [ECS building blocks](#2-ecs-building-blocks)
3. [ECS on EC2](#3-ecs-on-ec2)
4. [ECS on Fargate](#4-ecs-on-fargate)
5. [ECS IAM roles](#5-ecs-iam-roles)
6. [ECS networking](#6-ecs-networking)
7. [Private ECR image pulls](#7-private-ecr-image-pulls)
8. [Load balancing and availability](#8-load-balancing-and-availability)
9. [ECS scaling](#9-ecs-scaling)
10. [Capacity providers, Spot, and placement](#10-capacity-providers-spot-and-placement)
11. [Storage and deployments](#11-storage-and-deployments)
12. [ECR fundamentals](#12-ecr-fundamentals)
13. [ECR security, scanning, lifecycle, and replication](#13-ecr-security-scanning-lifecycle-and-replication)
14. [EKS fundamentals](#14-eks-fundamentals)
15. [EKS compute and scaling](#15-eks-compute-and-scaling)
16. [EKS on Fargate](#16-eks-on-fargate)
17. [EKS IAM](#17-eks-iam)
18. [Complete architecture example](#18-complete-architecture-example)
19. [Exam decision table and traps](#19-exam-decision-table-and-traps)
20. [Practice scenarios](#20-practice-scenarios)

## 1. The container service model

Start with three separate decisions:

1. **Where are images stored?** Amazon ECR.
2. **What schedules and manages containers?** Amazon ECS or Amazon EKS.
3. **What compute runs containers?** Amazon EC2 or AWS Fargate.

A **container image** packages application code, libraries, and dependencies. A **container** is a running instance of an image. A **registry** stores images for deployment systems to download. An **orchestrator** schedules workloads, maintains replicas, replaces failures, and coordinates deployments.

```text
Developer builds image
        |
        v
ECR stores image
        |
        v
ECS or EKS schedules workload
        |
        v
EC2 or Fargate supplies compute
```

| Service | Responsibility | Memory cue |
|---|---|---|
| ECR | Store and distribute container images | Registry |
| ECS | AWS-native container orchestration | Tasks and services |
| EKS | Managed Kubernetes | Pods and nodes |
| EC2 | Virtual machines you provision and manage | Host control |
| Fargate | Container compute without managing hosts | Serverless compute |

**Exam trap:** ECR does not run applications. Fargate supplies compute; ECS or EKS still provides orchestration. EKS is not required simply because an application uses containers.

ECS, ECR, and EKS are included in the [official SAA-C03 service scope](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/saa-03-in-scope-services.html). Focus on secure, resilient, performant, and cost-effective architecture decisions.

## 2. ECS building blocks

Amazon Elastic Container Service is AWS's native container orchestrator.

| Term | Meaning | Example |
|---|---|---|
| Cluster | Logical grouping of workloads and compute capacity | Production cluster |
| Task definition | Versioned blueprint for one or more containers | API image, CPU, memory, ports, roles |
| Task | Running instance of a task definition | One running API copy |
| Service | Maintains a desired number of tasks | Keep four API tasks running |
| Container instance | EC2 host registered with ECS | Machine running the ECS agent |

A task definition specifies images, CPU and memory requirements, ports, networking mode, roles, environment variables, secret references, logs, and volumes. Changes are registered as new task definition revisions.

A task can contain multiple containers. For example, an application and a logging sidecar can run together in one task. Four copies of that task produce four application containers and four logging sidecars.

### Standalone task versus service

- **Standalone task:** finite work that starts, completes, and exits. Example: generate a report.
- **Service:** continuously running application whose desired task count must be maintained. Example: keep three API replicas running.

If a task belonging to a service fails, ECS starts a replacement. A standalone task does not have the same service-level replacement behavior. EventBridge Scheduler can launch tasks on a schedule.

**Exam trap:** A task definition is a blueprint, not running compute. Creating one does not launch an application.

[AWS: Task definitions](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definitions.html)

## 3. ECS on EC2

You provision EC2 instances and register them with ECS. ECS places tasks on those instances according to requirements and available capacity.

```text
ECS cluster
|-- EC2 instance A
|   |-- Task 1
|   `-- Task 2
`-- EC2 instance B
    |-- Task 3
    `-- Task 4
```

AWS manages ECS orchestration. You manage the EC2 fleet, including:

- Instance types and capacity.
- Host operating systems, AMIs, patching, and hardening.
- ECS agent maintenance.
- Host software and configuration.
- Sufficient capacity and placement across AZs.

Choose this model when requirements include custom AMIs, specialized hardware such as GPUs, privileged containers, host software, or extensive infrastructure control.

Predictable, well-utilized fleets can be economical. However, idle instances still cost money, and managing them requires operational effort.

**Exam trap:** ECS on EC2 is not serverless. The scheduler cannot place a task if no compatible instance has sufficient resources.

[AWS: ECS shared responsibility](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/security-shared-model.html)

## 4. ECS on Fargate

Specify task resources and networking; AWS provisions and maintains the underlying compute. You do not select host instances, patch their operating systems, or maintain a pool of container hosts.

You still configure images, supported CPU/memory combinations, IAM, subnets, security groups, task count, scaling, logs, secrets, and application storage.

Choose Fargate when the question emphasizes containers with minimal server administration, variable demand, and no requirement for host customization.

| Dimension | ECS on EC2 | ECS on Fargate |
|---|---|---|
| Host provisioning | You manage fleet | AWS manages hosts |
| Host OS maintenance | Your responsibility | AWS responsibility |
| Host customization | Extensive | Restricted |
| Capacity planning | Tasks and EC2 hosts | Task resources and task count |
| Billing basis | Provisioned instances | Requested task resources over runtime |
| Main advantage | Control and fleet efficiency | Reduced infrastructure administration |

**Exam traps:**

- Serverless does not remove application, IAM, or networking responsibilities.
- Fargate does not decide how many application replicas you need. ECS services and scaling policies control task count.
- Fargate is not automatically the cheapest option for every workload.
- CPU and memory requests must use supported combinations.

AWS also offers **ECS Managed Instances**. Keep this newer option distinct from traditional self-managed ECS on EC2 when reviewing current material.

[AWS: ECS compute options](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/capacity-launch-type-comparison.html)

## 5. ECS IAM roles

Separate application permissions from platform startup permissions.

| Role | Used by | Purpose |
|---|---|---|
| Task role | Application code in task | Access S3, DynamoDB, SQS, and other AWS APIs |
| Task execution role | ECS/Fargate infrastructure acting for task | Pull private ECR images, deliver configured logs, retrieve referenced secrets |
| EC2 container instance role | ECS agent on EC2 host | Register and communicate with ECS; support host operations |

Examples:

- Application reads S3: **task role**.
- Application sends SQS messages: **task role**.
- Fargate pulls a private ECR image: **execution role**.
- ECS injects a secret referenced in the task definition: **execution role** needs relevant secret permissions.
- Application calls Secrets Manager itself after startup: **task role** needs permission.

Execution-role requirements depend on launch type and features. Private ECR pulls on EC2 commonly use the container instance role.

> Task role = what the application can do. Execution role = what the platform needs to launch and support the task.

**Exam traps:** Adding S3 permissions to the execution role does not grant them to application code. Avoid embedded access keys and broadly privileged shared instance roles. Use temporary credentials and least privilege.

[AWS: ECS IAM roles](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/security-iam-roles.html)

## 6. ECS networking

Fargate tasks use **`awsvpc` networking**. Each task receives its own ENI and private IP address. Security groups apply to the task's networking. Containers in the same task can communicate through `localhost`.

ECS on EC2 supports additional modes:

| Mode | Behavior | Implication |
|---|---|---|
| `awsvpc` | Task gets its own ENI and IP | Task-level networking and security groups |
| `bridge` | Uses host's Docker bridge network | Dynamic host port mapping is possible |
| `host` | Uses host networking directly | Fixed host ports can conflict |
| `none` | No external connectivity | Isolated networking |

In bridge mode, multiple containers can listen on the same container port while using different host ports. An ALB can route to those host-port combinations. Host mode cannot reuse the same host port for multiple tasks on one host.

**Exam trap:** EC2-backed ECS also supports `awsvpc`; it is not exclusive to Fargate.

### Public versus private subnets

For a typical IPv4 Fargate task needing outbound internet access:

- Public subnet: assign a public IP and provide an internet gateway route.
- Private subnet: generally use a NAT gateway for outbound internet access.
- Private access to supported AWS services: use appropriate VPC endpoints.

A public subnet alone does not give a task internet connectivity. Routing, addressing, and security rules must all allow the traffic.

```text
Internet
   |
Internet-facing ALB in public subnets
   |-- Task in private subnet, AZ A
   `-- Task in private subnet, AZ B
```

Allow task inbound traffic from the ALB security group on the application port. Tasks do not need public IP addresses to receive traffic from the ALB. NAT provides outbound access; it is not how the ALB reaches private targets.

[AWS: EC2 task networking](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-networking.html) · [AWS: Fargate networking](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/fargate-task-networking.html)

## 7. Private ECR image pulls

For standard private ECR pulls without NAT on current ECS Fargate platforms, understand this combination:

| Endpoint | Type | Purpose |
|---|---|---|
| `ecr.api` | Interface | ECR API operations |
| `ecr.dkr` | Interface | Registry operations |
| S3 | Gateway | Download image layers |

Configure private DNS, endpoint security groups, endpoint policies, and route tables correctly. Interface endpoint security groups must permit the necessary HTTPS traffic.

Other services may need additional endpoints, such as CloudWatch Logs and Secrets Manager. Private ECR endpoints do not provide access to arbitrary external registries or external APIs.

**Major trap:** ECR interface endpoints alone can be insufficient because image layers are downloaded from S3.

**Nuance:** The initial pull through an ECR pull-through cache rule can require NAT access even when ECR endpoints exist. Subsequent cached pulls behave differently.

[AWS: ECR VPC endpoints](https://docs.aws.amazon.com/AmazonECR/latest/userguide/vpc-endpoints.html)

## 8. Load balancing and availability

Use an **ALB** for HTTP/HTTPS, host-based routing, and path-based routing. Multiple services can share a listener with separate routing rules and target groups.

```text
example.com/api/*     -> API service
example.com/images/*  -> Image service
```

Use an **NLB** for TCP/UDP and relevant layer 4 requirements.

For Fargate and other ECS tasks using `awsvpc`, use target group type **`ip`** because targets are task network interfaces.

For high availability:

- Run multiple replicas across AZs.
- Provide sufficient replacement capacity.
- Configure application and load balancer health checks.
- Keep durable state outside disposable task storage.
- Ensure downstream dependencies are also resilient.

**Exam traps:**

- One task still creates a recovery gap when it fails.
- Several tasks on one EC2 host share a host failure risk.
- A managed control plane does not automatically make the application highly available.
- Health checks must reflect application readiness; a listening port alone may not mean the application can serve requests.

ECS services replace tasks that fail relevant health checks.

[AWS: ECS load balancing](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-load-balancing.html) · [AWS: ECS services](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs_services.html)

## 9. ECS scaling

There are two separate layers.

### Service Auto Scaling: number of tasks

Common target-tracking metrics include average CPU, average memory, and ALB requests per target. Queue workers can scale using an appropriate queue backlog metric. Scheduled scaling can prepare for known demand.

For SQS workers, **backlog per running task** is often more meaningful than raw queue length because it accounts for existing worker capacity. Design processing to tolerate retries and duplicate deliveries.

### Cluster capacity scaling: number of EC2 hosts

An Auto Scaling group capacity provider with managed scaling can add or remove EC2 container instances according to workload capacity requirements.

```text
Traffic increases
      |
Service scaling requests more tasks
      |
Existing EC2 fleet cannot fit tasks
      |
Capacity provider scales EC2 fleet
```

**Exam traps:**

- More EC2 instances do not automatically mean more application replicas.
- More desired tasks do not guarantee sufficient EC2 resources.
- Tasks may also be blocked by placement constraints, IP availability, or quotas.
- Fargate removes host scaling management, but task scaling still needs configuration.

[AWS: Target tracking](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/target-tracking-create-policy.html) · [AWS: SQS scaling](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-autoscaling-queue.html) · [AWS: Cluster auto scaling](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/cluster-auto-scaling.html)

## 10. Capacity providers, Spot, and placement

A capacity provider connects ECS workloads to compute capacity. Important examples include EC2 Auto Scaling group providers, `FARGATE`, and `FARGATE_SPOT`.

A strategy can define a **base** amount of tasks for one provider and **weights** for distributing additional tasks among eligible providers. For example, maintain a regular Fargate baseline and use Fargate Spot for interruption-tolerant capacity.

### Fargate Spot

Fargate Spot uses discounted spare capacity for eligible ECS workloads. Interruptions have a **two-minute warning**.

Suitable workloads include retryable workers, batch processing, and applications designed to tolerate task loss. Handle termination gracefully and preserve required progress outside local storage.

**Exam traps:**

- Spot availability is not guaranteed.
- Fargate Spot does not automatically fall back to regular Fargate when Spot capacity is unavailable.
- A cluster can contain EC2 and Fargate providers, but a single strategy cannot mix those provider types.
- Fargate Spot is supported for ECS, not EKS.

### EC2 task placement

| Strategy or constraint | Purpose |
|---|---|
| `spread` | Distribute across hosts or AZs |
| `binpack` | Reduce unused CPU or memory through consolidation |
| `random` | Random placement |
| `distinctInstance` constraint | Require tasks to use different container instances |

Strategies express preferences; constraints are binding and can prevent placement. Spreading across AZs improves resilience. Bin packing can improve utilization but does not itself terminate unused EC2 instances; capacity scaling must handle that.

[AWS: Fargate capacity providers](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/fargate-capacity-providers.html) · [AWS: Placement strategies](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-placement-strategies.html)

## 11. Storage and deployments

### Storage

Treat container writable layers and task-local storage as disposable. They are not a substitute for durable application storage.

| Requirement | Typical choice |
|---|---|
| Temporary processing files | Ephemeral task storage |
| Shared Linux filesystem across tasks and AZs | EFS |
| Durable objects | S3 |
| Structured application records | Appropriate database |
| Supported block-storage workload | EBS, subject to integration restrictions |

**EFS** supports shared filesystem access and is a common answer when multiple Linux tasks across AZs need the same files. Configure mount targets, permissions, and network access.

**EBS** is block storage tied to an AZ. It is not the general solution for a shared cross-AZ filesystem.

**Updated fact:** ECS supports EBS with EC2 and Fargate in supported configurations. Do not memorize “Fargate never supports EBS.” ECS service-managed EBS volumes have task lifecycle restrictions; do not assume they behave like independently managed persistent database disks. EKS Fargate has different restrictions and cannot mount EBS.

[AWS: ECS storage options](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/using_data_volumes.html)

### Deployments

- **Rolling deployment:** gradually replace old tasks with new ones. Healthy-task minimums and deployment maximums influence availability and extra capacity.
- **Blue/green deployment:** run a new version alongside the old one, validate it, and shift traffic. Useful for controlled releases and fast rollback, with additional capacity requirements.

Use versioned images and task definition revisions to make releases reproducible. Deployment failure detection and rollback help avoid leaving an unhealthy release serving traffic.

**Exam trap:** Pushing an image to ECR does not automatically replace running containers. Deploy tasks or pods using the intended image.

## 12. ECR fundamentals

Amazon Elastic Container Registry stores Docker/OCI images and related artifacts. It offers private repositories and a public registry offering.

```text
Build image -> Push to ECR -> ECS/EKS pulls image -> Run workload
```

Example private repository URI:

```text
123456789012.dkr.ecr.us-east-1.amazonaws.com/orders-api:v12
```

- Account: `123456789012`.
- Region: `us-east-1`.
- Repository: `orders-api`.
- Tag: `v12`.

Private repositories are regional. ECS and EKS can also pull from other compatible registries; using ECR is not mandatory.

A **tag** is a label. A **digest** identifies image content. Use specific digests or a controlled versioning process with immutable tags for reproducible deployments.

**Tag immutability** prevents covered tags from being overwritten. It does not make an image undeletable or replace a retention policy.

**Exam trap:** `latest` is simply a tag name. It does not guarantee automatic updates or consistent versions across already running workloads.

[AWS: ECR overview](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html) · [AWS: Tag immutability](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-tag-mutability.html)

## 13. ECR security, scanning, lifecycle, and replication

### Access and encryption

Use IAM and repository policies to control push/pull access. For cross-account pulls, the consuming principal needs appropriate permissions and the owning account must allow the access.

The identity also requires **`ecr:GetAuthorizationToken`** through IAM. A repository policy alone does not grant this authentication permission.

ECR encrypts stored images; supported KMS encryption options provide additional key control. Encryption does not replace authorization or vulnerability management.

[AWS: Repository policies](https://docs.aws.amazon.com/AmazonECR/latest/userguide/repository-policy-examples.html)

### Vulnerability scanning

| Mode | Coverage | Frequency |
|---|---|---|
| Basic | Operating system vulnerabilities | Manual or scan on push |
| Enhanced, using Amazon Inspector | OS and programming language package vulnerabilities | Scan on push and continuous scanning options |

**Exam trap:** Scanning identifies vulnerabilities. It does not patch images or automatically establish a deployment-blocking policy. Remediate, rebuild, and deploy corrected images.

[AWS: ECR scanning](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning.html)

### Lifecycle policies

Automate image cleanup using rules, such as retaining a chosen number of releases or expiring old untagged images. Preview rules before applying them.

**Exam trap:** Preserve versions needed for rollback and future launches. An already running container does not prove its image is safe to delete; replacements may need to pull it again.

[AWS: Lifecycle policies](https://docs.aws.amazon.com/AmazonECR/latest/userguide/LifecyclePolicies.html)

### Replication and caching

ECR supports **cross-Region** and **cross-account** replication. Cross-account replication requires destination registry permissions allowing the source. Use it for image availability near workloads and disaster recovery.

Pull-through cache rules cache supported upstream registry images in private ECR repositories.

**Exam trap:** Image replication does not replicate ECS/EKS clusters, databases, networking, IAM, or deployment configuration. Those need their own disaster recovery design.

[AWS: ECR replication](https://docs.aws.amazon.com/AmazonECR/latest/userguide/replication.html)

## 14. EKS fundamentals

Amazon Elastic Kubernetes Service provides managed Kubernetes. Choose it for Kubernetes compatibility, existing Kubernetes workloads/tooling, operators, or ecosystem integrations.

AWS manages a Kubernetes control plane distributed across multiple AZs. Application compute is a separate decision.

| Term | Meaning | Approximate ECS comparison |
|---|---|---|
| Pod | Smallest scheduled unit; one or more containers | Task |
| Deployment | Maintains replicas and manages updates | Some ECS service responsibilities |
| Node | Worker machine running pods | EC2 container instance |
| Service | Stable network endpoint for selected pods | Different from ECS service |
| Ingress | HTTP/HTTPS routing rules handled by a controller | Related to load balancer routing |
| Namespace | Logical grouping within a cluster | No exact equivalent |
| Service account | Kubernetes workload identity | Used with workload IAM integration |

These are conceptual comparisons, not exact one-to-one equivalents.

**Exam traps:**

- An ECS service maintains tasks; a Kubernetes Service provides networking access to pods.
- An Ingress resource needs a controller to implement its routing behavior.
- Managed Kubernetes does not make application replicas or data automatically highly available.
- Portability of Kubernetes manifests does not eliminate dependencies on AWS-specific storage, IAM, and load balancers.

[AWS: EKS architecture](https://docs.aws.amazon.com/eks/latest/userguide/eks-architecture.html)

## 15. EKS compute and scaling

| Option | What it provides | Tradeoff |
|---|---|---|
| Self-managed EC2 nodes | Worker fleet you maintain | Extensive control and administration |
| Managed node groups | Automated provisioning and lifecycle operations | Workload and update decisions remain |
| Fargate | Compute for eligible pods without managing nodes | More workload restrictions |
| EKS Auto Mode | Broader AWS management of cluster infrastructure | Different control and operating model |

Managed node groups use EC2 Auto Scaling groups in your account. They simplify provisioning, draining, and updating nodes, but do not remove every operational responsibility. Do not assume a node group automatically implements all required application and node scaling policies.

[AWS: Managed node groups](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-groups.html)

### Scaling layers

| Mechanism | Changes |
|---|---|
| Horizontal Pod Autoscaler | Number of pod replicas |
| Vertical Pod Autoscaler | Pod resource requests, according to configuration |
| Cluster Autoscaler | Node capacity through Auto Scaling groups |
| Karpenter | Suitable node capacity based on workload requirements |
| EKS Auto Mode | Automatically managed compute capacity and other infrastructure functions |

**Exam trap:** Increasing replicas does not create capacity on full nodes. Pod scaling and EC2 node scaling are different controls. With Fargate, you do not manage an EC2 node fleet, but you still manage workload replica requirements.

For persistent data on EC2-backed EKS, understand EBS versus EFS: EBS has AZ and attachment considerations; EFS supports shared filesystem access. Kubernetes storage abstractions do not remove the underlying storage service's restrictions.

[AWS: EKS compute scaling](https://docs.aws.amazon.com/eks/latest/userguide/autoscaling.html)

## 16. EKS on Fargate

A **Fargate profile** selects eligible pods by namespace and optional labels. Pods must match a profile to be scheduled onto Fargate.

Important restrictions:

- Private subnets only.
- No DaemonSets.
- No privileged containers.
- No GPU workloads.
- Cannot mount EBS volumes.
- EFS is supported with static provisioning considerations.
- No Fargate Spot.
- No custom host AMIs or SSH access to the host.
- Load balancers use IP targets for Fargate pods.

| Capability | ECS on Fargate | EKS on Fargate |
|---|---|---|
| Fargate Spot | Supported for eligible workloads | Unsupported |
| Public-subnet workload placement | Supported | Unsupported |
| EBS integration | Supported in eligible configurations | Cannot mount EBS |
| EFS | Supported for eligible Linux tasks | Supported |
| Scheduled unit | Task | Pod |

**Exam cue:** Kubernetes plus GPUs, privileged containers, or node-level DaemonSets generally points toward compatible EC2-backed compute.

**Exam trap:** The same Fargate brand does not mean ECS and EKS offer identical features. Check the orchestrator-specific restriction.

[AWS: EKS Fargate considerations](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html)

## 17. EKS IAM

Pods calling AWS APIs need AWS permissions. Kubernetes scheduling or RBAC permissions do not automatically grant S3, DynamoDB, or SQS access.

Two workload identity mechanisms:

- **IRSA — IAM roles for service accounts:** associate IAM permissions with a Kubernetes service account using OIDC federation.
- **EKS Pod Identity:** associate an IAM role with a Kubernetes service account using EKS identity integration.

Use workload-specific permissions instead of a broadly privileged node role.

**Fargate distinction:** EKS Pod Identity does not support Fargate pods. Use a supported mechanism such as IRSA for application AWS access there.

The **Fargate pod execution role** supports infrastructure operations such as image pulls. It does not grant application containers their AWS API permissions.

| Question | Authorization system |
|---|---|
| Can this identity manage Kubernetes objects? | Kubernetes authorization/RBAC |
| Can this application read S3? | AWS IAM |

**Exam trap:** Do not confuse the EKS node role, Fargate pod execution role, workload IAM role, and Kubernetes service account.

[AWS: IRSA](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html) · [AWS: EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)

## 18. Complete architecture example

Requirement: a highly available containerized REST API with minimal host administration and no Kubernetes dependency.

```text
Build pipeline -> Versioned image in private ECR
                              |
                              v
Internet -> Public ALB -> ECS service using Fargate
                          |-- Private subnet, AZ A: task replicas
                          `-- Private subnet, AZ B: task replicas
                                       |
                                       |-- Task role -> S3 / DynamoDB / SQS
                                       |-- Durable records -> external database
                                       `-- Application logs -> CloudWatch Logs
```

Design decisions:

1. ECS provides AWS-native orchestration.
2. Fargate removes host administration.
3. ECR provides controlled image distribution.
4. ALB supplies HTTP/HTTPS routing and health checks.
5. Multiple tasks across AZs improve resilience.
6. Task role grants application permissions.
7. Execution role grants required startup and logging permissions.
8. Service Auto Scaling adjusts task count.
9. NAT or endpoints provide required outbound connectivity.
10. Durable storage lives outside disposable task storage.

If Kubernetes compatibility becomes mandatory, evaluate EKS and select compute that meets its workload requirements.

For asynchronous work, add SQS and an independently scaling worker service. This separates request handling from background processing and absorbs bursts.

## 19. Exam decision table and traps

These are starting points; use all requirements in the question.

| Requirement | Likely answer |
|---|---|
| Store private images | ECR |
| AWS-native containers with minimal host administration | ECS on Fargate |
| Kubernetes without managing eligible worker hosts | EKS on Fargate |
| Existing Kubernetes tooling or operators | EKS |
| Custom host configuration or specialized hardware | EC2-backed compute |
| ECS application needs S3 | Task role |
| Fargate cannot pull private ECR image | Check execution permissions and network access |
| Private ECR pulls without NAT | ECR interface endpoints plus S3 gateway endpoint |
| Shared Linux filesystem across AZs | EFS |
| More ECS task replicas | Service Auto Scaling |
| More ECS EC2 hosts | ASG capacity provider managed scaling |
| More Kubernetes replicas | Horizontal Pod Autoscaler |
| More Kubernetes EC2 capacity | Cluster Autoscaler, Karpenter, or Auto Mode |
| Continuous image vulnerability findings | ECR enhanced scanning with Inspector |
| Automatic old-image cleanup | ECR lifecycle policy |
| Prevent covered tag replacement | Tag immutability |
| Images needed in another Region/account | ECR replication |
| Discounted interruption-tolerant ECS serverless compute | Fargate Spot |

### Common misleading statements

| Statement | Correction |
|---|---|
| ECR runs containers | ECR stores images |
| Every container application needs Kubernetes | ECS is another orchestrator |
| Fargate replaces ECS/EKS | Fargate supplies their compute |
| ECS on EC2 removes host maintenance | You still manage EC2 hosts |
| Execution role grants application S3 access | Application uses task role |
| Public subnet guarantees internet connectivity | Addressing, routing, and security must permit it |
| Private tasks need public IPs behind a public ALB | ALB can reach private targets |
| ECR endpoints alone always complete image pulls | S3 connectivity is also required |
| More EC2 hosts automatically create more tasks | Separate scaling controls |
| Managed EKS guarantees app availability | Replicas, placement, and dependencies still matter |
| EKS Fargate supports Fargate Spot | It does not |
| Fargate never supports EBS | ECS supports eligible configurations; EKS Fargate cannot mount it |
| Scanning patches vulnerable images | Remediation and redeployment are required |
| Replicated images provide complete disaster recovery | Application infrastructure and data also need recovery |
| Pushing `latest` updates running containers | A deployment must replace them |

### Cost reasoning

Neither EC2 nor Fargate is always cheaper. Evaluate utilization, resource requests, operational effort, interruption tolerance, and supporting infrastructure. Include ALB, NAT, logging, storage, and data transfer costs. EKS cluster charges and additional feature charges may also matter; compare the complete architecture.

For exam questions, first identify hard constraints, then optimize the requested dimension: lowest operational effort, lowest cost, strongest availability, or required compatibility.

## 20. Practice scenarios

### 1. Minimal server administration

**Question:** A containerized REST API has no Kubernetes dependency. The team wants minimal host administration.

**Answer:** ECS on Fargate, typically behind an ALB. ECS provides orchestration and Fargate removes host management.

### 2. Application access denied

**Question:** A Fargate task starts successfully but its application receives `AccessDenied` reading S3.

**Answer:** Inspect the task role and relevant resource policies. Successful startup does not establish application permissions. The execution role is not the application's S3 role.

### 3. Private image download failure

**Question:** Private tasks have no NAT. Both ECR interface endpoints exist, but image-layer downloads fail.

**Answer:** Check the S3 gateway endpoint, route table association, and policies, along with DNS and endpoint security rules.

### 4. Pending ECS tasks

**Question:** Service scaling requests 20 tasks but the EC2 fleet can fit only 10.

**Answer:** Increase compatible EC2 capacity, potentially using a capacity provider with managed scaling. Also check constraints and quotas.

### 5. Kubernetes DaemonSet requirement

**Question:** A required monitoring agent must run as a DaemonSet on each Kubernetes worker node. Can it run on EKS Fargate?

**Answer:** No. Use compatible EC2-backed nodes for the DaemonSet requirement. Fargate may still be suitable for other eligible workloads in the cluster.

### 6. Shared files across AZs

**Question:** Linux containers in multiple AZs need simultaneous access to the same filesystem.

**Answer:** EFS is the usual fit. EBS is not a general shared cross-AZ filesystem.

### 7. Kubernetes Spot compute

**Question:** A team wants Fargate Spot for Kubernetes pods on EKS.

**Answer:** EKS does not support Fargate Spot. Evaluate compatible EC2 Spot-backed EKS capacity.

### 8. Disaster recovery readiness

**Question:** Images are replicated to a second Region. Is application failover ready?

**Answer:** Image availability is only one dependency. Compute, networking, configuration, IAM, and application data also require recovery arrangements.

### 9. Mutable image tag

**Question:** A developer pushes a new image using `latest`. Do running tasks immediately change?

**Answer:** No. Deploy replacement tasks using the intended image. Controlled versions or digests improve reproducibility.

### 10. Vulnerability finding

**Question:** Enhanced scanning reports a critical vulnerability. Has AWS repaired the image?

**Answer:** No. Remediate dependencies or the base image, rebuild, rescan, and deploy the corrected image.

### 11. Fargate pod needs DynamoDB

**Question:** An EKS Fargate pod needs DynamoDB access. Should permissions be added to its pod execution role?

**Answer:** No. Configure application permissions using a supported workload identity mechanism such as IRSA. Pod execution permissions support infrastructure operations.

### 12. Strongest host control

**Question:** Containers require a custom host AMI, specialized GPU hardware, and host-level software.

**Answer:** Choose compatible EC2-backed compute. Then choose ECS or EKS according to orchestration requirements.

### Final recall checklist

- [ ] Explain registry versus orchestration versus compute.
- [ ] Distinguish task definition, task, service, and cluster.
- [ ] Compare ECS on EC2 with ECS on Fargate.
- [ ] Distinguish task role, execution role, and EC2 instance role.
- [ ] Explain `awsvpc`, private tasks, NAT, and endpoints.
- [ ] Recall ECR API + registry endpoints + S3 for private image pulls.
- [ ] Separate task scaling from host scaling.
- [ ] Explain Spot interruption tolerance and capacity limitations.
- [ ] Choose EFS versus EBS versus disposable storage.
- [ ] Explain ECR immutability, scanning, lifecycle, and replication.
- [ ] Compare ECS and EKS using workload requirements.
- [ ] Distinguish Kubernetes Service from ECS service.
- [ ] Recall EKS Fargate restrictions and differences from ECS Fargate.
- [ ] Separate pod scaling from node scaling.
- [ ] Distinguish workload IAM from Kubernetes RBAC.

