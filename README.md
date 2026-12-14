# Task 3: Infrastructure as Code (IaC) with Terraform

## Objective
Provision a local Docker container using Terraform.

## Tools Used
- Terraform
- Docker
- GitHub Codespaces
- GitHub

## Project Description
This project demonstrates Infrastructure as Code (IaC) using Terraform and Docker.

Terraform provisions an Nginx Docker image and creates a Docker container named `terraform-nginx`.

## Configuration
- Docker image: nginx:latest
- Container name: terraform-nginx
- Internal port: 80
- External port: 8080

## Terraform Commands Executed
1. `terraform init` – Initialize Terraform.
2. `terraform validate` – Validate configuration.
3. `terraform plan` – Preview infrastructure changes.
4. `terraform apply` – Create Docker resources.
5. `terraform state list` – View Terraform-managed resources.
6. `docker ps` – Verify running containers.
7. `terraform destroy` – Remove created resources.

## Execution Results
- Successfully initialized Terraform.
- Successfully validated configuration.
- Planned two resources.
- Successfully created Docker image and container.
- Verified Terraform state.
- Successfully destroyed two resources.

## Project Structure
```text
terraform-docker-task/
├── .devcontainer/
│   └── devcontainer.json
├── main.tf
├── README.md
└── execution-logs/
```

## Conclusion
Successfully demonstrated Infrastructure as Code using Terraform and Docker through GitHub Codespaces.