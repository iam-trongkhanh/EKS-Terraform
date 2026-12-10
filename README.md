# EKS-Terraform: an Amazon EKS lab in Terraform

Personal lab by Khanh Trong Le (Lê Trọng Khánh). Terraform modules for an Amazon EKS
cluster layout: a VPC with private worker subnets and NAT egress, managed node groups,
KMS encryption for Kubernetes Secrets, control-plane logging and an OIDC provider for IRSA.

**Scope.** This repository is infrastructure code and documentation. It was not applied
for the case study, and it does not describe a running cluster. Review `variables.tf` and
`backend.tf` before running `terraform plan`.

**Case study:** [Amazon EKS with Terraform](https://khanhcloud.online/work/eks-terraform/)
follows the private-subnet routes, the NAT path and the API endpoint settings, with links
to the exact lines at commit `8c5873c`.

## Overview

The layout makes the dependencies between AWS pieces visible:

- Networking, cluster, node groups and IAM are separate modules with explicit outputs.
- Worker nodes sit in private subnets. With NAT enabled (the default), outbound traffic goes
  through one shared NAT gateway or one per Availability Zone (`single_nat_gateway`).
- An `aws-auth` mapping for a Jenkins IAM role (`jenkins_iam_role_arn`) is included in
  `main.tf` but commented out; enable it only after the cluster exists.

---

## Architecture Decisions

### 1. **Modular Structure**

- **Rationale**: Separation of concerns enables reuse, testing, and maintainability
- **Modules**: VPC, EKS, Node Groups, IAM
- **Benefits**: Each module can be versioned and tested independently

### 2. **Private Networking by Default**

- **Rationale**: Keep worker nodes off public IPs
- **Implementation**: Nodes run in private subnets. The EKS API has both a private and a public
  endpoint (`modules/eks/main.tf`, `vpc_config`). `public_access_cidrs` is not set, so the public
  endpoint accepts the AWS default range `0.0.0.0/0`; Kubernetes authentication and authorization
  still apply. `eks_allowed_security_group_ids` adds one HTTPS (443) rule to the cluster security
  group, for the first group in the list only.
- **NAT Gateway**: Enabled by default for internet access (cost: ~$32/month per gateway)
- **Optimization**: Option to use single NAT Gateway across AZs for cost savings (reduces HA)

### 3. **Managed Node Groups**

- **Rationale**: AWS-managed updates, security patches, and lifecycle management
- **Default Configuration**: ON_DEMAND instances (SPOT available but not default)
- **Scaling**: Configurable min/desired/max (defaults: 1/2/5)
- **AMI**: Amazon Linux 2 (AL2_x86_64) - widely tested and supported

### 4. **Control Plane Logging Enabled**

- **Types**: api, audit, authenticator, controllerManager, scheduler
- **Rationale**: Required for compliance, security auditing, and troubleshooting
- **Retention**: 7 days (configurable in `modules/eks/main.tf`)

### 5. **OIDC Provider Enabled (IRSA-Ready)**

- **Rationale**: IAM Roles for Service Accounts lets a pod's service account assume an IAM role
  without stored credentials
- **Implementation**: The root module sets `enable_irsa = true`, so `modules/eks` creates the IAM
  OIDC provider and the root module outputs `cluster_oidc_provider_arn`
- **Not yet**: No IAM role in this repository trusts the provider. The VPC CNI policy is attached
  to the node role (`modules/iam/main.tf`); moving it to an IRSA role for `aws-node` is the next
  change to review

### 6. **EKS Version Selection**

- **Version**: `eks_version` defaults to `"1.28"`
- **Action**: Check the Amazon EKS Kubernetes version calendar before `terraform plan`; pick a
  version that is still offered for new clusters in your region

### 7. **KMS Encryption**

- **Scope**: Secrets encryption at rest
- **Key Rotation**: Enabled
- **Rationale**: Encrypt Kubernetes Secrets at rest with a key you control

### 8. **aws-auth ConfigMap Management**

- **Current state**: Terraform does not manage `aws-auth` in this version.
  `manage_aws_auth_configmap` defaults to `false`, and the `kubernetes_config_map_v1_data.aws_auth`
  resource (`main.tf`) and the Kubernetes provider (`providers.tf`) are commented out. The note in
  `main.tf` leaves the node group role mapping to EKS
- **To enable**: Uncomment the resource and the provider, then set the variable to `true` after
  the cluster exists (its description in `variables.tf` says the same)
- **Rationale**: Explicit decision point to avoid conflicts

### 9. **Jenkins Authentication Model**

- **Method (planned)**: IAM role-based authentication via the aws-auth ConfigMap. The Jenkins
  role mapping is part of the commented-out aws-auth resource, so this code does not create it
- **Assumption**: Jenkins assumes an IAM role that is granted cluster access
- **TODO**: Provide Jenkins IAM role ARN in variables
- **Note**: Jenkins must have permissions to assume the role and generate kubeconfig

### 10. **Defaults Are Lab Values**

- Every root variable in `variables.tf` has a default (`ap-southeast-2`, a `10.0.0.0/16` VPC,
  `t3.small` nodes); review them before `terraform plan` (see Inputs to Review)
- No access keys or passwords in the code; the cluster and node groups use IAM roles

---

## Project Structure

```
.
├── main.tf                    # Root module - orchestrates all resources
├── variables.tf               # Input variables with lab defaults
├── outputs.tf                 # Cluster and resource outputs
├── locals.tf                  # Local values and computed variables
├── versions.tf                # Terraform and provider version constraints
├── providers.tf               # AWS and Kubernetes provider configuration
├── backend.tf                 # Remote state configuration (S3 + DynamoDB)
├── .gitignore                 # Git ignore patterns
├── README.md                  # This file
└── modules/
    ├── vpc/                   # VPC, subnets, NAT Gateway, route tables
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    ├── eks/                   # EKS cluster, OIDC provider, KMS, CloudWatch logs
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    ├── node_groups/           # Managed node groups
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    └── iam/                   # IAM roles for cluster and node groups
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

---

## Inputs to Review Before `terraform plan`

Every root variable has a default in `variables.tf`; none of them are placeholders. Check these
first:

| Variable | Default | Check |
|---|---|---|
| `aws_region` | `"ap-southeast-2"` | The region you will plan in |
| `cluster_name` | `"eks-cluster"` | Unique in your account and region |
| `project_name`, `environment` | `"eks-platform"`, `"dev"` | Used in resource names and tags (`locals.tf`) |
| `eks_version` | `"1.28"` | Still offered for new clusters (Architecture Decisions, 6) |
| `vpc_cidr` | `"10.0.0.0/16"` | No overlap with networks you peer or connect to |
| `availability_zones` | `ap-southeast-2a`, `ap-southeast-2b` | Exist in `aws_region`; one subnet CIDR per zone in each list below |
| `private_subnet_cidrs` | `10.0.1.0/24`, `10.0.2.0/24` | Inside `vpc_cidr` |
| `public_subnet_cidrs` | `10.0.101.0/24`, `10.0.102.0/24` | Created when `enable_public_subnets = true`; the NAT gateways need them |
| `node_group_instance_types` | `["t3.small"]` | Enough memory for the pods you plan to run |
| `node_group_min_size`, `_desired_size`, `_max_size` | `1`, `2`, `5` | Your cost ceiling |
| `jenkins_iam_role_arn` | `""` | Read only by the commented-out aws-auth resource and an output message |
| `eks_allowed_security_group_ids` | `[]` | Only the first group in the list gets the 443 rule |

### Backend (`backend.tf`)

`backend.tf` points at an S3 bucket and a DynamoDB lock table in `ap-southeast-2`
(key `dev/eks/terraform.tfstate`, `encrypt = true`). This repository does not create them.
Replace the bucket and table names with ones you own, and create them before the first
`terraform init`.

---

## Security & Operations Notes

### What the Code Sets, and What It Leaves Open

1. **Credentials**

   - No access keys or passwords in the code; the cluster and node groups use IAM roles
   - Kubernetes Secrets are encrypted with a customer-managed KMS key. There is no AWS Secrets
     Manager integration in this repository

2. **IAM Roles**

   - Separate roles for the cluster and the node groups (`modules/iam/main.tf`)
   - The node role carries the AWS managed worker node, VPC CNI and ECR read-only policies. The
     EBS CSI driver attachment is commented out

3. **Networking**

   - Nodes run in private subnets with no public IPs; with NAT enabled (the default), outbound
     traffic goes through a NAT gateway
   - Both API endpoints are on and `public_access_cidrs` is not set, so the public endpoint is
     open to `0.0.0.0/0` (Architecture Decisions, 2). Restricting it is a change to review

4. **Encryption at Rest**

   - Kubernetes Secrets: KMS key with rotation on and a 30-day deletion window
   - Node volumes: this repository does not configure EBS encryption

5. **Logs**

   - Control-plane logs (api, audit, authenticator, controllerManager, scheduler) go to a
     CloudWatch log group with 7-day retention, created before the cluster
   - This repository does not configure CloudTrail

6. **No Auto-Apply**
   - The Jenkinsfile runs `terraform apply` only when `RUN_APPLY` is set and a person approves the
     input step
   - The Jenkinsfile has no destroy stage

### What Must Be Reviewed Before Production

1. **Network Security**

   - Review security groups (default EKS security groups created)
   - Consider Network Policies for pod-to-pod communication
   - Evaluate VPC endpoint usage for AWS service access (cost vs. security)

2. **Node Group Configuration**

   - Instance types and sizes
   - Scaling limits (prevent cost overruns)
   - Taints/labels for workload placement

3. **Access Control**

   - Review aws-auth ConfigMap entries
   - Consider RBAC policies for fine-grained Kubernetes access
   - Evaluate need for additional admin users/roles

4. **Compliance Requirements**

   - Log retention periods (currently 7 days)
   - Encryption key rotation policies
   - Backup/disaster recovery strategy

5. **Cost Optimization**

   - NAT Gateway usage (consider single NAT if HA not required)
   - Node group sizing and scaling
   - Reserved instances for predictable workloads

6. **Monitoring & Observability**
   - Configure CloudWatch Container Insights
   - Set up Prometheus/Grafana (if required)
   - Configure alerting for cluster/node health

### CI/CD Allowed and Forbidden

#### ✅ Allowed (Recommended)

- **Jenkins Jobs**:

  - Run `terraform plan` on pull requests
  - Run `terraform apply` only after human approval
  - Generate and validate kubeconfig via AWS CLI
  - Deploy Kubernetes manifests via kubectl/helm

- **GitOps Workflows**:
  - ArgoCD/Flux for application deployments (if `manage_aws_auth_configmap = false`)
  - Helm charts for application management

#### ❌ Forbidden (Safety)

- **NEVER**:
  - Auto-apply Terraform on merge
  - Run `terraform destroy` in CI/CD (must be manual)
  - Store kubeconfig files in version control
  - Hardcode AWS credentials in Jenkinsfiles
  - Allow unrestricted cluster admin access

---

## Jenkins ↔ EKS Authentication Model

### Overview

The planned model: Jenkins authenticates to the EKS cluster using **IAM role-based
authentication** via the `aws-auth` ConfigMap. The mapping is commented out in `main.tf`, so this
version of the code does not grant Jenkins cluster access.

### Design

1. **Jenkins IAM Role**

   - Jenkins assumes an IAM role (provided via `jenkins_iam_role_arn` variable)
   - The commented-out mapping would put this role in the `system:masters` group (cluster admin);
     review that scope before enabling it

2. **Kubeconfig Generation**

   - Jenkins generates kubeconfig using AWS CLI:
     ```bash
     aws eks update-kubeconfig --region <region> --name <cluster-name>
     ```
   - AWS CLI uses the assumed IAM role credentials

3. **Required Permissions for Jenkins Role**
   - `eks:DescribeCluster` (to generate kubeconfig)
   - `eks:ListClusters` (optional, for discovery)
   - The role must be able to assume itself or use instance profile

### TODO

- [ ] Identify Jenkins IAM role ARN
- [ ] Verify Jenkins has permissions to assume the role
- [ ] Test kubeconfig generation from Jenkins environment
- [ ] Document Jenkins pipeline steps for cluster access

---

## aws-auth ConfigMap Ownership Decision

### Current Configuration

- **Default**: `manage_aws_auth_configmap = false`, and the aws-auth resource and the Kubernetes
  provider are commented out, so Terraform does not manage the ConfigMap today
  (Architecture Decisions, 8)

### Decision Points

#### Option 1: Terraform Manages (Written, Commented Out)

- **Pros**: Infrastructure as Code, versioned, auditable
- **Cons**: Manual changes outside Terraform can cause drift
- **Use Case**: Centralized platform team managing all access

#### Option 2: Platform Team Manages Manually

- **Pros**: Flexibility for rapid access changes
- **Cons**: Not versioned, manual process, potential for mistakes
- **Use Case**: Frequent access changes, smaller teams

#### Option 3: GitOps Manages

- **Pros**: Versioned in Git, auditable, can integrate with approval workflows
- **Cons**: Requires GitOps setup, additional complexity
- **Use Case**: Large organizations with GitOps workflows

### Recommendation

- **To use Option 1**: Create the cluster first, uncomment the aws-auth resource and the
  Kubernetes provider, then set `manage_aws_auth_configmap = true`
- **Long-term**: Consider migrating to GitOps if your organization uses it
- **Manual or GitOps management**: Keep the variable `false` and the resource commented out

---

## Usage

### Prerequisites

1. **AWS CLI configured** with appropriate credentials
2. **Terraform >= 1.5.0** installed
3. **kubectl** installed (for cluster access)
4. **Backend resources created** (S3 bucket, DynamoDB table)

### Initial Setup

1. **Review the defaults** in `variables.tf` and the bucket and table names in `backend.tf`
   (see Inputs to Review Before `terraform plan`)

2. **Create backend resources**:

   ```bash
   # Example (replace placeholders)
   aws s3 mb s3://terraform-state-bucket --region us-east-1
   aws s3api put-bucket-versioning --bucket terraform-state-bucket --versioning-configuration Status=Enabled
   aws s3api put-bucket-encryption --bucket terraform-state-bucket --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'

   aws dynamodb create-table \
     --table-name terraform-locks \
     --attribute-definitions AttributeName=LockID,AttributeType=S \
     --key-schema AttributeName=LockID,KeyType=HASH \
     --billing-mode PAY_PER_REQUEST \
     --region us-east-1
   ```

3. **Initialize Terraform**:

   ```bash
   terraform init
   ```

4. **Review plan** (MANDATORY):

   ```bash
   terraform plan -out=tfplan
   ```

5. **Apply** (after human review):
   ```bash
   terraform apply tfplan
   ```

### Accessing the Cluster

After applying, generate kubeconfig:

```bash
aws eks update-kubeconfig --region <region> --name <cluster-name>
```

Verify access:

```bash
kubectl get nodes
kubectl get namespaces
```

---

## Cost Considerations

### Estimated Monthly Costs (Approximate)

- **EKS Control Plane**: ~$73/month
- **NAT Gateway**: ~$32/month per gateway (3 AZs = ~$96/month with HA, or ~$32/month with single NAT)
- **EC2 Instances**: Depends on instance types and count
  - t3.large (2 instances): ~$60/month
  - m5.large (2 instances): ~$134/month
- **CloudWatch Logs**: ~$0.50/GB ingested (first 5GB free)
- **EBS Volumes**: Included in EC2 (default 50GB per node)
- **Data Transfer**: Varies based on usage

### Cost Optimization Tips

1. Use single NAT Gateway if HA not required
2. Consider SPOT instances for non-critical workloads
3. Right-size node groups based on actual usage
4. Use cluster autoscaler to scale down during low usage
5. Enable VPC endpoints for AWS services (if data transfer costs are high)

---

## Maintenance & Updates

### EKS Version Upgrades

1. Check supported versions:

   ```bash
   aws eks describe-addon-versions --kubernetes-version <current-version> --region <region>
   ```

2. Update `eks_version` variable

3. Plan and apply (AWS handles control plane upgrade automatically)

4. Update node groups (separate operation, can be done via AWS Console or Terraform)

### Node Group Updates

- Managed node groups support automatic AMI updates
- Scaling changes can be made via Terraform variables
- Instance type changes may require node group recreation (plan carefully)

### Security Patches

- EKS control plane: AWS manages automatically
- Node AMIs: Updated via node group updates (can be automated)

---

## Troubleshooting

### Common Issues

1. **"Error: InvalidParameterException: Subnets specified must be in at least two different Availability Zones"**

   - Solution: Ensure subnets span at least 2 AZs

2. **"Error: Insufficient permissions"**

   - Solution: Verify IAM roles have required policies attached

3. **"Error: VPC CIDR conflicts with existing network"**

   - Solution: Choose a different VPC CIDR block

4. **Nodes not joining cluster**
   - Check: Node group IAM role has required policies
   - Check: Security groups allow communication between nodes and control plane
   - Check: Nodes can reach control plane endpoint (if private)

---

## Additional Resources

- [AWS EKS User Guide](https://docs.aws.amazon.com/eks/latest/userguide/)
- [Terraform AWS Provider Documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [EKS Best Practices](https://aws.github.io/aws-eks-best-practices/)
- [IRSA Documentation](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html)

---

## Support & Contributions

This is a learning lab, not a production baseline. Review and adapt it before any real use.

**Remember**: Always review `terraform plan` output before applying.
