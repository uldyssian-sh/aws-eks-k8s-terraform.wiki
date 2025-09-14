# AWS EKS Kubernetes Terraform - Wiki

Infrastructure as Code for Amazon EKS clusters using Terraform with comprehensive Kubernetes configuration.

## 📚 Documentation Index

### 🚀 Getting Started
- **[Quick Start](Quick-Start)** - Deploy EKS cluster in 20 minutes
- **[Prerequisites](Prerequisites)** - Required tools and AWS setup
- **[Installation Guide](Installation-Guide)** - Terraform and tool setup
- **[Configuration Overview](Configuration-Overview)** - Architecture and design

### 🏗️ Infrastructure as Code
- **[Terraform Modules](Terraform-Modules)** - Reusable infrastructure components
- **[State Management](State-Management)** - Remote state and locking
- **[Variable Configuration](Variable-Configuration)** - Environment-specific settings
- **[Output Management](Output-Management)** - Resource information export

### ☸️ Kubernetes Configuration
- **[Cluster Setup](Cluster-Setup)** - EKS cluster configuration
- **[Node Groups](Node-Groups)** - Worker node management
- **[Networking](Networking)** - VPC and subnet configuration
- **[Storage Classes](Storage-Classes)** - Persistent volume configuration

### 🔧 Add-ons and Extensions
- **[AWS Load Balancer Controller](AWS-Load-Balancer-Controller)** - Ingress management
- **[Cluster Autoscaler](Cluster-Autoscaler)** - Automatic scaling
- **[EBS CSI Driver](EBS-CSI-Driver)** - Storage provisioning
- **[CoreDNS](CoreDNS)** - DNS resolution

### 🛡️ Security and Compliance
- **[IAM Roles](IAM-Roles)** - Service account permissions
- **[Pod Security](Pod-Security)** - Container security policies
- **[Network Policies](Network-Policies)** - Traffic control
- **[Secrets Management](Secrets-Management)** - Credential handling

### 📊 Monitoring and Logging
- **[CloudWatch Integration](CloudWatch-Integration)** - AWS native monitoring
- **[Prometheus Stack](Prometheus-Stack)** - Open source monitoring
- **[Logging Configuration](Logging-Configuration)** - Centralized logging
- **[Alerting Rules](Alerting-Rules)** - Proactive notifications

### 💰 Cost Optimization
- **[Spot Instances](Spot-Instances)** - Cost-effective compute
- **[Resource Optimization](Resource-Optimization)** - Right-sizing strategies
- **[Cost Monitoring](Cost-Monitoring)** - Expense tracking
- **[Reserved Capacity](Reserved-Capacity)** - Long-term savings

### 🔄 CI/CD Integration
- **[GitOps Workflow](GitOps-Workflow)** - Automated deployments
- **[Pipeline Integration](Pipeline-Integration)** - CI/CD setup
- **[Environment Promotion](Environment-Promotion)** - Multi-stage deployment
- **[Testing Strategies](Testing-Strategies)** - Infrastructure validation

## 🎯 Architecture Overview

### Standard EKS Terraform Stack
```
┌─────────────────────────────────────────────────────────────┐
│                    Terraform State                         │
├─────────────────┬─────────────────┬─────────────────────────┤
│   VPC Module    │   EKS Module    │    Add-ons Module       │
│   - Subnets     │   - Cluster     │    - ALB Controller     │
│   - Route Tables│   - Node Groups │    - Autoscaler         │
│   - NAT Gateway │   - IRSA        │    - Monitoring         │
└─────────────────┴─────────────────┴─────────────────────────┘
```

### Multi-Environment Setup
```
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│   Development   │  │     Staging     │  │   Production    │
│   Environment   │  │   Environment   │  │   Environment   │
├─────────────────┤  ├─────────────────┤  ├─────────────────┤
│ - Small nodes   │  │ - Medium nodes  │  │ - Large nodes   │
│ - Basic monitoring│ │ - Full monitoring│ │ - HA setup      │
│ - Single AZ     │  │ - Multi AZ      │  │ - Multi AZ      │
└─────────────────┘  └─────────────────┘  └─────────────────┘
```

## 📈 Terraform Module Structure

### Core Modules
- **vpc** - Network infrastructure
- **eks** - Kubernetes cluster
- **node-groups** - Worker nodes
- **addons** - Cluster extensions
- **monitoring** - Observability stack

### Module Dependencies
```hcl
module "vpc" {
  source = "./modules/vpc"
}

module "eks" {
  source = "./modules/eks"
  vpc_id = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnet_ids
}

module "addons" {
  source = "./modules/addons"
  cluster_name = module.eks.cluster_name
  depends_on = [module.eks]
}
```

## 🛠️ Supported Configurations

### Kubernetes Versions
- **1.28** - Latest stable (recommended)
- **1.27** - Previous stable
- **1.26** - Legacy support

### Node Instance Types
| Type | vCPU | Memory | Use Case |
|------|------|--------|----------|
| t3.medium | 2 | 4GB | Development |
| m5.large | 2 | 8GB | General workloads |
| c5.xlarge | 4 | 8GB | CPU intensive |
| r5.xlarge | 4 | 32GB | Memory intensive |

### Storage Options
- **gp3** - General purpose SSD (default)
- **io2** - High IOPS SSD
- **st1** - Throughput optimized HDD
- **EFS** - Shared file storage

## 🚨 Common Patterns

### Development Environment
```hcl
cluster_version = "1.28"
node_groups = {
  general = {
    instance_types = ["t3.medium"]
    min_size = 1
    max_size = 3
    desired_size = 2
  }
}
```

### Production Environment
```hcl
cluster_version = "1.28"
node_groups = {
  system = {
    instance_types = ["m5.large"]
    min_size = 2
    max_size = 5
    desired_size = 3
    taints = [{
      key = "CriticalAddonsOnly"
      value = "true"
      effect = "NO_SCHEDULE"
    }]
  }
  applications = {
    instance_types = ["m5.xlarge", "m5.2xlarge"]
    min_size = 3
    max_size = 20
    desired_size = 5
  }
}
```

## 🤝 Community and Support

### Getting Help
- **[GitHub Discussions](https://github.com/uldyssian-sh/aws-eks-k8s-terraform/discussions)** - Community Q&A
- **[Issues Tracker](https://github.com/uldyssian-sh/aws-eks-k8s-terraform/issues)** - Bug reports
- **[AWS EKS Documentation](https://docs.aws.amazon.com/eks/)** - Official AWS docs

### Contributing
- **[Contribution Guidelines](Contribution-Guidelines)** - How to contribute
- **[Module Development](Module-Development)** - Creating new modules
- **[Testing Framework](Testing-Framework)** - Validation procedures

---

**Ready to deploy?** Start with our [Quick Start](Quick-Start) guide!
