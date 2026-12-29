# Azure Enterprise Cloud Platform Lab

<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:2563EB,100:22D3EE&height=180&section=header&text=Azure%20Enterprise%20Platform&fontSize=34&fontColor=FFFFFF&animation=twinkling" alt="Azure Enterprise Platform banner" />
</p>

<p align="center">
  <strong>A hands-on, cost-conscious Azure infrastructure and DevOps engineering portfolio project.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Cloud-Microsoft_Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="Microsoft Azure" />
  <img src="https://img.shields.io/badge/IaC-Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform" />
  <img src="https://img.shields.io/badge/CI%2FCD-Azure_DevOps-0078D7?style=for-the-badge&logo=azuredevops&logoColor=white" alt="Azure DevOps" />
  <img src="https://img.shields.io/badge/Containers-Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes" />
</p>

## 1. Project Overview

The **Azure Enterprise Cloud Platform Lab** is a self-built engineering lab designed to develop and demonstrate practical skills in Azure infrastructure, Infrastructure as Code (IaC), cloud networking, and delivery automation.

The goal is to build an enterprise-inspired cloud foundation using repeatable Terraform configurations and controlled deployment workflows, while keeping the learning environment cost-aware.

> **Project status:** Active development. This is a learning/portfolio lab, not a production customer environment. The initial implemented scope focuses on Terraform state bootstrap and networking foundations. Future platform capabilities are planned and will be marked as implemented only after they are built and validated.

## 2. Engineering Objectives

- Establish a secure and maintainable Terraform remote-state workflow.
- Build reusable infrastructure modules instead of duplicating resource definitions.
- Create a segmented Azure network foundation with hub/workload connectivity.
- Introduce CI/CD controls for infrastructure formatting, validation, planning, and approval-based deployment.
- Practice Kubernetes application deployment using declarative manifests.
- Document architecture, deployment procedures, cost controls, and operational decisions.

## 3. Architecture — Initial Foundation

```mermaid
flowchart TB
    Dev[Engineer / Git Push] --> Repo[GitHub Repository]
    Repo --> Pipeline[Azure DevOps YAML Pipeline]
    Pipeline --> Checks[Terraform fmt and validate]
    Checks --> Plan[Terraform Plan]
    Plan --> Approval[Environment Approval]
    Approval --> Apply[Terraform Apply]
    Apply --> Azure[Azure Subscription]
    Azure --> State[Azure Storage Remote State]
    Azure --> Hub[Hub VNet]
    Hub <-->|VNet Peering| Workload[Workload VNet]
    Hub --> HSub[Hub Subnets and NSGs]
    Workload --> WSub[Workload Subnets and NSGs]
```

The diagram represents the intended workflow and initial network foundation. It should not be interpreted as proof that every component is currently deployed or that the pipeline has completed a live end-to-end run.

## 4. Implemented Repository Areas

| Area | Current contents |
|---|---|
| Terraform bootstrap | Remote-state Storage Account and container configuration |
| Terraform environment | Initial lab network foundation |
| Terraform modules | Reusable networking module structure |
| Azure DevOps | YAML workflow for Terraform checks, plan artifact, approval stage, and apply |
| Kubernetes | Sample Deployment and Service manifests |
| Documentation | Architecture, deployment guide, cost controls, and GitHub hygiene |
| Application | Containerized sample application source and Dockerfile |

## 5. Infrastructure Design

### Terraform state foundation
- Bootstrap the remote-state backend using a separate Terraform configuration.
- Store state in Azure Storage.
- Use identity-based Azure authentication for backend access.
- Keep state files, plans, credentials, and populated variable files out of source control.

### Network foundation
- Resource group and hub VNet.
- Workload VNet.
- Subnets and Network Security Groups.
- VNet peering between the hub and workload networks.
- Reusable Terraform networking module.

## 6. CI/CD Workflow

The repository includes an Azure DevOps YAML pipeline designed around a controlled infrastructure delivery process:

1. Trigger on relevant infrastructure and pipeline changes.
2. Install the specified Terraform CLI version.
3. Run recursive Terraform formatting checks.
4. Initialize and validate the Terraform configuration.
5. Authenticate to Azure through an Azure DevOps service connection.
6. Generate and publish a Terraform plan artifact.
7. Use an environment approval gate before the apply stage.
8. Apply the saved plan after approval.

Pipeline configuration is present in the repository; successful execution depends on correctly configured Azure service connections, backend resources, permissions, environment approvals, and variables.

## 7. Kubernetes Workload Manifests

The repository includes sample Kubernetes Deployment and Service manifests. These provide a starting point for practicing declarative workload configuration and service exposure. AKS provisioning and a validated live deployment are not part of the initial implemented scope.

## 8. Cost & Security Guardrails

- Start with a minimal infrastructure footprint.
- Review Terraform plans before applying changes.
- Check Azure Cost Management and pricing before adding billable services.
- Use least-privilege identity and role assignments where practical.
- Never commit secrets, credentials, state files, saved plans, or real populated `.tfvars`.
- Keep tenant, subscription, and customer-specific identifiers out of public documentation.
- Tear down temporary resources when experiments are complete.

A budget or alert is a monitoring control, not a hard spending cap.

## 9. Repository Structure

```text
.
├── app/                         # Sample application
├── docs/                        # Architecture, deployment and cost documentation
├── infra/
│   ├── bootstrap/                # Terraform remote-state bootstrap
│   ├── environments/
│   │   └── lab/                  # Initial lab environment
│   └── modules/
│       └── networking/           # Reusable networking module
├── k8s/                          # Kubernetes Deployment and Service manifests
├── tests/                        # Validation and test assets
├── Dockerfile
├── azure-pipelines.yml           # Terraform infrastructure pipeline
└── azure-pipelines-app.yml       # Application pipeline definition
```

## 10. Planned Roadmap

- [x] Establish repository structure and project documentation.
- [x] Add Terraform remote-state bootstrap configuration.
- [x] Add initial hub/workload networking foundation.
- [x] Add Azure DevOps Terraform pipeline definition.
- [x] Add sample Kubernetes Deployment and Service manifests.
- [ ] Validate the complete infrastructure pipeline in the target Azure subscription.
- [ ] Add cost monitoring and operational alerts.
- [ ] Extend the platform with selected Azure services after cost and access review.
- [ ] Provision a small AKS environment and validate workload deployment.
- [ ] Add ingress, private connectivity, and further platform capabilities as staged experiments.

## 11. Learning Outcomes

This project is intended to build practical capability in:

- Azure infrastructure design and cloud networking.
- Terraform modules, remote state, and infrastructure lifecycle.
- Azure DevOps YAML pipelines and gated deployments.
- Kubernetes workload configuration and troubleshooting.
- Cloud cost awareness, secure configuration, and technical documentation.

## 12. Documentation

- [Architecture](docs/architecture.md)
- [Deployment Guide](docs/deployment-guide.md)
- [Cost Control](docs/cost-control.md)
- [GitHub Hygiene](docs/github-hygiene.md)

---

<p align="center">
  <strong>Designed to learn by building — provision carefully, automate repeatably, and troubleshoot methodically.</strong>
</p>
