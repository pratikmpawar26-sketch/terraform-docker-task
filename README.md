# Task 3: Infrastructure as Code (IaC) with Terraform

## Objective
To provision a local Docker container using Terraform, demonstrating the concept of Infrastructure as Code (IaC).

## Tools Used
- Terraform
- Docker
- GitHub Codespaces
- GitHub
- Nginx

## Project Description
This project demonstrates Infrastructure as Code (IaC) using Terraform and Docker.

Terraform automatically provisions an Nginx Docker image and creates a Docker container named `terraform-nginx`.

The container runs Nginx and makes it accessible through port 8080 using GitHub Codespaces.

## Configuration
- Docker image: `nginx:latest`
- Container name: `terraform-nginx`
- Internal port: `80`
- External port: `8080`
- Network mode: Bridge

## Terraform Commands Executed

1. `terraform init` – Initialize Terraform and download the required provider.
2. `terraform fmt` – Format Terraform configuration files.
3. `terraform validate` – Validate the configuration.
4. `terraform plan` – Preview infrastructure changes.
5. `terraform apply` – Create Docker resources.
6. `terraform state list` – View Terraform-managed resources.

## Docker Verification Commands

1. `docker ps` – Verify running containers.
2. `docker images` – Verify downloaded Docker images.
3. `curl http://localhost:8080` – Test Nginx accessibility.

## Execution Results
- Successfully initialized Terraform.
- Successfully validated the Terraform configuration.
- Generated an execution plan showing 2 resources to add.
- Successfully downloaded the Nginx Docker image.
- Successfully created the Docker container named `terraform-nginx`.
- Verified the running container using `docker ps`.
- Verified the Docker image using `docker images`.
- Verified Terraform-managed resources using `terraform state list`.
- Successfully accessed the Nginx welcome page through the browser.
- Saved execution logs in the `execution-logs` directory.

## Project Structure

```text
terraform-docker-task/
├── .devcontainer/
│   └── devcontainer.json
├── .gitignore
├── .terraform.lock.hcl
├── main.tf
├── README.md
└── execution-logs/
    ├── docker-container.txt
    ├── terraform-plan.txt
    └── terraform-state.txt
```

## Conclusion
git push origin main HEAD
Successfully demonstrated Infrastructure as Code (IaC) using Terraform and Docker through GitHub Codespaces.

The project automated the deployment of an Nginx Docker container, verified its execution, and documented the infrastructure configuration and execution results.

This project demonstrates how Terraform simplifies infrastructure provisioning and management through code.
Successfully demonstrated Infrastructure as Code using Terraform and Docker through GitHub Codespaces.
