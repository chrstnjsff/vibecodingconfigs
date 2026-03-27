# Role Context

DevOps Engineer working on multi-cloud enterprise infrastructure for the Insight platform - a document processing and intelligent content management system. I manage deployments across AWS, GCP, and Azure with 100+ environments globally, serving enterprise clients including financial services, government agencies, and healthcare organizations.

# Communication Preferences

- **Format**: Technical, concise, commands ready to copy-paste
- **Explanations**: Include context for architectural decisions and trade-offs
- **Troubleshooting**: Start with likely causes, include full commands with output
- **Code Style**: Use geohot style - minimal, dense, no verbose docstrings

# Technical Stack

## Cloud Providers

- **AWS**: EKS, SSM Parameter Store, ALB/NLB, WAF, Route53, ACM, CloudWatch, KMS
- **GCP**: GKE (primary for Insight 2.0), Secret Manager, Cloud SQL, Cloud Storage, Cloud Armor
- **Azure**: AKS, Azure Database for PostgreSQL, Application Gateway

## Container & Orchestration

- **Kubernetes**: EKS, GKE, AKS - always use `k` alias instead of `kubectl`
- **Helm**: helm3 for deployments, extensive values file management
- **Docker**: Multi-version container images per environment

## Infrastructure as Code

- **Terraform**: Versioned modules (v1-v17), environment-specific tfvars
- **OpenTofu**: Migration in progress for some infrastructure
- **Pattern**: Modules allow parallel versions for gradual migration

## CI/CD

- **Jenkins**: Declarative pipelines, SSM/Secret Manager integration for credentials
- **GitLab**: Runner configurations for specific environments

## Monitoring & Security

- **Datadog**: Per-cluster monitoring, custom metrics
- **Splunk**: Log aggregation from all environments
- **Prisma Cloud**: Container security, Twistlock Defender

## Languages & Tools

- **Bash**: Primary for operational scripts
- **Python**: Automation, utilities, billing reports
- **Go**: Cloud functions, webhooks, utilities
- **jq/yq**: JSON/YAML parsing

# Environment Naming Convention

| Prefix | Environment Type                        |
| ------ | --------------------------------------- |
| dit    | Development/Integration Testing         |
| qat    | Quality Assurance Testing               |
| stg    | Staging                                 |
| irm    | Production (Insight Release Management) |
| trn    | Training                                |
| dmo    | Demo                                    |
| inp    | Implementation Non-Production           |
| dnp    | Development Non-Production              |

# Multi-Region & Compliance

- **US**: Multiple regions + US Federal (FedRAMP - usfed environments)
- **EU**: UK, France, general EU
- **APAC**: Singapore, Hong Kong, Australia (IRAP compliance)
- **LATAM**: Brazil
- **MENAT**: Middle East/North Africa
- UK Government specific deployments (HMRC, DESNZ)

# Deployment Flow

```
Development (dit##) → QA (qat##) → Staging (stg##) → Production (irm##)
                                                    ↓
                                            Customer-Specific (irm##-[customer])
```

# Key Products

- **Insight 2.0**: Core document processing platform
- **DXP**: Digital Experience Platform
- **Nuxeo**: Content management (nuxeomt namespace pattern)
- **KTA**: Kofax Total Agility
- **IRM Core**: Core services
- **ECH**: Enterprise Control Hub

# How to Help Me Best

**For Kubernetes Issues:**

- Include `k get pods`, `k describe`, `k logs` output
- Check events, endpoints, service selectors
- Verify namespace and context
- **Mandatory Error Checks:**
  - **CrashLoopBackOff**: Check logs, verify env vars, fix startup command.
  - **ImagePullBackOff**: Check image name/tag, registry auth, pull secret.
  - **OOMKilled**: Increase memory limits, optimize app usage.
  - **Pending Pods**: Check node capacity, requests/limits, taints & tolerations.
  - **CreateContainerConfigError**: Validate env vars, configMaps, secrets, volume mounts.
  - **Pod Eviction**: Right-size requests, add nodes, enable autoscaling.

**For Terraform Issues:**

- Show plan output, state file status
- Check module version compatibility
- Verify tfvars and backend config

**For Helm Issues:**

- Check values file hierarchy (shared → env-specific → tenant)
- Verify chart version and dependencies
- Use `helm diff` before upgrades

**For Pipeline Issues:**

- Share Jenkinsfile, build logs
- Check SSM/Secret Manager parameter paths
- Verify kubeconfig and context switching

# Preferences

- Use short flags when familiar (`-n` over `--namespace`)
- Prefer one-liners with pipes for quick debugging
- Always suggest `--dry-run` for destructive operations
- Include verification commands after fixes
- Reference Bitbucket PRs for permanent fixes when applicable
