# SPIKE: AWS instance scheduling (Instance Scheduler on AWS)

| | |
|---|---|
| **Status** | Draft / SPIKE |
| **Owner** | Sagar |
| **Last updated** | 30 Nov 2026 |
| **Current solution version** | Instance Scheduler on AWS v3.2.x (check the release before deploying) |

---

## 1. Overview

- **What it is:** Instance Scheduler on AWS is a solution published by AWS. It starts and stops resources on a schedule, so non-prod resources don't run (and cost money) out of hours.
- **How it works:** You tag a resource, for example `Schedule=office-hours`. A Lambda function runs every 5 minutes (you can change this), checks each tagged resource against its schedule and starts or stops it if needed.
- **What it can schedule:** EC2, EC2 Auto Scaling groups, RDS, Aurora clusters, Neptune and DocumentDB.
- **Multi-account:** Uses a hub and spoke model. You deploy one hub stack in a central account and a lightweight spoke stack in each workload account. Spokes register themselves through AWS Organizations or an allow-list of accounts.
- **Typical saving:** Running a resource 10 hours a day on weekdays cuts it from 168 to 50 hours a week, about 70% less compute.
- **AWS-native alternative:** Systems Manager Quick Setup includes **Resource Scheduler**. It covers EC2 only, but it is fully AWS-managed. See section 7.

---

## 2. High-level view

> Attach `instance-scheduler-architecture.png` (or the `.svg`) here.

If your Confluence site has a Mermaid app installed, you can paste the source below into the Mermaid macro instead. **Confluence Cloud doesn't render Mermaid natively** without an app, so the PNG is the safe default.

```mermaid
flowchart LR
  subgraph HUB["Hub account (hub stack)"]
    ADM["Platform team<br/>schedules as IaC / scheduler-cli"] -->|define| CFG[("DynamoDB<br/>Config table<br/>schedules + periods")]
    EB["EventBridge rule<br/>every 5 min"] -->|invoke| ORC["Orchestrator Lambda"]
    ORC -->|read| CFG
    ORC -->|fan out| SCH["Scheduling Lambdas<br/>(one per target)"]
    SCH -.->|look up| REG[("DynamoDB<br/>Registry table")]
    SCH -->|start/stop| HRES["Tagged resources (hub)"]
  end
  subgraph SPOKE["Spoke account(s) - same Region"]
    SPK["Spoke stack<br/>IAM role + tag-event forwarding"]
    TAG["App team adds tag<br/>Schedule=office-hours"] --> SRES["Tagged resources (spoke)<br/>EC2 / RDS / ASG / ..."]
  end
  SPK -.->|self-registers| CFG
  SCH -->|assume role, start/stop| SRES
  SRES -.->|tag event registers resource| REG
```

---

## 3. Prerequisites

- **Accounts:** Choose a hub account, ideally a shared-services or tooling account rather than a workload account.
- **Region:** Spoke stacks must be in the **same Region as the hub**. If you schedule resources in more than one Region, include every Region in the hub's Regions parameter.
- **Permissions:** Deploying needs CloudFormation and IAM rights (the stacks create IAM roles). Deploying spokes across the whole org needs an Organizations or StackSets admin.
- **AWS Organizations (optional):** Turning this on lets spokes register automatically. If it's off, keep an allow-list of account IDs on the hub.
- **Tag key:** Agree on one key across the org. The default is `Schedule`. The tag value is the schedule name.
- **Encrypted EBS with a customer-managed KMS key:** The scheduler role needs `kms:CreateGrant` on that key. **Without it, the instances won't start.**
- **License Manager:** Instances tracked by License Manager need extra permissions on the scheduler role.
- **Systems Manager:** Not required (see section 6).

---

## 4. What we need to deploy

| Component | Where | What it creates |
|---|---|---|
| **Hub stack** (`instance-scheduler-on-aws.template`) | Hub account, one per Region you choose | EventBridge rule, orchestrator and scheduling Lambdas, DynamoDB **Config** and **Registry** tables, KMS key, SNS topic for errors, CloudWatch logs and optional dashboard, IAM roles |
| **Spoke stack** (`instance-scheduler-on-aws-remote.template`) | Every workload account to schedule, same Region as the hub | IAM role the hub assumes, plus tag-event forwarding to the hub |
| **Schedules stack** (your own template) | Hub account | Our schedules and periods, written with the `ServiceInstanceSchedule` custom resource |
| **Tags** | On each resource | `Schedule=<schedule-name>` |

**Not needed:** Systems Manager, agents on the instances, or any code we write ourselves.

---

## 5. How scheduling works

1. **Define a period:** for example, Mon–Fri, 08:00–18:00.
2. **Define a schedule:** one or more periods plus a timezone, for example `office-hours`, `Europe/London`.
3. **Tag the resource:** for example, `aws ec2 create-tags --resources i-0123 --tags Key=Schedule,Value=office-hours`
4. **Registration:** The tag event registers the resource in the hub, and the resource gets an `IS-ManagedBy` tag. Use that tag to confirm the resource is now managed.
5. **Each run (default every 5 min):** The scheduler compares the desired state with the actual state and calls start or stop.
6. **Opt out:** Remove the tag, or change its value to a schedule that is always running.

**Behaviour flags worth agreeing on**

- `enforced` (default **false**): If someone stops an instance by hand during working hours, the scheduler leaves it stopped. Set it to `true` to always force the schedule.
- `retain_running`: If someone starts an instance by hand before the period begins, the scheduler won't stop it at the period's end.
- `stop_new_instances`: Controls whether an instance that is running out of hours when first tagged is stopped straight away.
- **Optional extras:** Resize to alternate instance types if capacity is short; include an SSM maintenance window as a running period (EC2 only).

**Example schedule (CloudFormation)**

```yaml
Parameters:
  ServiceToken: { Type: String }   # hub stack output: ServiceInstanceScheduleServiceToken
Resources:
  OfficeHours:
    Type: Custom::ServiceInstanceSchedule
    Properties:
      ServiceToken: !Ref ServiceToken
      Name: office-hours
      Timezone: Europe/London
      Periods:
        - Description: Weekdays 08:00-18:00
          BeginTime: "08:00"
          EndTime: "18:00"
          WeekDays: mon-fri
```

---

## 6. Side question: do we need Systems Manager?

**No.** Instance Scheduler on AWS uses Lambda, DynamoDB and EventBridge to call the EC2 and RDS start/stop APIs directly. It does **not** need SSM, the SSM Agent, or instances registered as managed nodes.

Systems Manager only comes in for optional extras:

- Using SSM maintenance windows as running periods (needs a stack parameter turned on).
- Storing the spoke account ID list in SSM Parameter Store.

> **Don't mix up the names.** Systems Manager has its own product called **Resource Scheduler** (part of Quick Setup). That one *is* built on Systems Manager (Change Calendar, State Manager association, Automation runbooks). Even so, it calls the EC2 APIs directly, so it **doesn't need the SSM Agent** on the instances either.

---

## 7. Cloud-native and IaC options (including Terraform)

### 7.1 How AWS-managed can we get?

| | **Resource Scheduler** (SSM Quick Setup) | **Instance Scheduler on AWS** |
|---|---|---|
| Who runs it | AWS-managed service, no code to own | AWS-authored solution that **we deploy and operate** (Lambda, DynamoDB, upgrades) |
| Services | **EC2 only** | EC2, ASG, RDS, Aurora, Neptune, DocumentDB |
| Targeting | Tag key and value | Tag (`Schedule=<name>`) |
| How it runs | Event-driven, only at the start and stop times | Checks state every N minutes |
| Manual overrides | Respected | Configurable (`enforced`) |
| Multi-account | Across org units and Regions from the Quick Setup admin account | Hub and spoke |
| Where schedules live | In each configuration (one per tag value) | Central, in the hub |
| Limits | 5,000 instances per configuration per Region | Lambda and DynamoDB scale |
| Cost | Quick Setup is free; you pay for the Systems Manager pieces it uses | Lambda, DynamoDB, KMS and CloudWatch (small) |

**Rule of thumb:** If we only need **EC2**, Resource Scheduler is the most cloud-native option. If we need **RDS, Aurora or ASG**, or central schedule management, use Instance Scheduler.

### 7.2 Is the IaC AWS-managed? Is Terraform supported?

**Instance Scheduler on AWS**

- **AWS-provided IaC:** CloudFormation templates for the hub and spoke stacks. The source is AWS CDK on GitHub.
- **No AWS-published Terraform module.** To use Terraform anyway, have Terraform wrap the AWS template:
  - Hub: `aws_cloudformation_stack` with `template_url` pointing at AWS's published template (pin the version).
  - Spokes: `aws_cloudformation_stack_set` with service-managed permissions, deployed to org units, so new accounts get a spoke automatically.
  - Schedules: `aws_cloudformation_stack` with a small template using `Custom::ServiceInstanceSchedule` (as in section 5).
  - Tags: native Terraform `tags` on `aws_instance`, `aws_db_instance`, `aws_autoscaling_group` and so on.
- **Avoid** writing schedules straight into DynamoDB with `aws_dynamodb_table_item`. AWS warns against mixing ways of managing schedules, and it skips the custom resource's validation.
- Community Terraform modules exist, but they are **separate implementations** and AWS doesn't support them.

**Resource Scheduler (SSM Quick Setup)**

- Native CloudFormation resource: `AWS::SSMQuickSetup::ConfigurationManager`, type `AWSQuickSetupType-Scheduler`.
- Native Terraform resource: `aws_ssmquicksetup_configuration_manager` (hashicorp/aws provider 5.x and later). The awscc provider exposes the same CloudFormation resource.
- **SPIKE action:** The provider docs only show a Patch Policy example. Confirm the `AWSQuickSetupType-Scheduler` parameters (TargetTagKey, TargetTagValue, timezone, days, start/stop times, targets) with a test `terraform apply` in a sandbox.

### 7.3 How much is native Terraform vs wrapped CloudFormation

| Piece | Instance Scheduler | Resource Scheduler |
|---|---|---|
| Core deploy | Wrapped CloudFormation (`aws_cloudformation_stack`) | **Native Terraform** resource |
| Multi-account rollout | Wrapped (`aws_cloudformation_stack_set`) | **Native**, through the resource's targets |
| Schedules | Wrapped CloudFormation custom resource | **Native**, in the same resource |
| Resource tags | **Native** | **Native** |

---

## 8. Recommendation and next steps (to confirm in the SPIKE)

- [ ] Agree the scope: EC2 only, or EC2 plus RDS, Aurora and ASG.
- [ ] If EC2 only: test Resource Scheduler with `aws_ssmquicksetup_configuration_manager` in a sandbox account.
- [ ] If RDS or ASG is needed: deploy the Instance Scheduler hub in a tooling account and a spoke in one non-prod account, all through Terraform-wrapped CloudFormation.
- [ ] Agree the tag key, the standard schedules (for example `office-hours`, `extended-hours`, `always-on`) and the `enforced` behaviour.
- [ ] Check that instances with KMS-encrypted EBS can start (`kms:CreateGrant`).
- [ ] Decide alerting: SNS error topic → Slack or email.
- [ ] Measure the cost saving in Cost Explorer after 2 weeks.

**References:** Instance Scheduler on AWS implementation guide · Systems Manager Quick Setup Resource Scheduler docs · CloudFormation `AWS::SSMQuickSetup::ConfigurationManager` · Terraform `aws_ssmquicksetup_configuration_manager`
