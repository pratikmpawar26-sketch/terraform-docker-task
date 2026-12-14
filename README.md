# Task 3: Infrastructure as Code (IaC) with Terraform

## Objective
To provision and manage a local Docker container using Terraform, demonstrating the concept of Infrastructure as Code (IaC).

## Tools and Technologies Used
- Terraform
- Docker
- GitHub Codespaces
- Git and GitHub
- Nginx

## Project Description
This project demonstrates Infrastructure as Code (IaC) using Terraform and Docker.

Terraform is used to automatically download the Nginx Docker image and create a Docker container named `terraform-nginx`.

The Nginx container is exposed on port 8080, allowing access through a web browser.

## Infrastructure Configuration

| Configuration | Value |
|---|---|
| Docker Image | nginx:latest |
| Container Name | terraform-nginx |
| Internal Port | 80 |
| External Port | 8080 |
| Network Mode | Bridge |

## Terraform Commands Executed

1. `terraform init` – Initialize Terraform and download the required provider.
2. `terraform fmt` – Format Terraform configuration files.
3. `terraform validate` – Validate the Terraform configuration.
4. `terraform plan` – Preview infrastructure changes.
5. `terraform apply` – Create Docker resources.
6. `terraform state list` – Display Terraform-managed resources.

## Docker Verification Commands

1. `docker ps` – Verify the running Docker container.
2. `docker images` – Verify the downloaded Docker image.
3. `curl http://localhost:8080` – Test Nginx accessibility.

## Execution Results

- Successfully initialized Terraform.
- Successfully validated the Terraform configuration.
- Generated an execution plan showing 2 resources to add.
- Successfully downloaded the Nginx Docker image.
- Successfully created and started the `terraform-nginx` container.
- Verified the container using `docker ps`.
- Verified the Docker image using `docker images`.
- Confirmed Terraform state using `terraform state list`.
- Successfully accessed the Nginx welcome page through the browser.
- Saved Terraform execution logs in the `execution-logs` directory.

## Project Structure

```text
terraform-docker-task/
├── .devcontainer/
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

Successfully demonstrated Infrastructure as Code (IaC) using Terraform and Docker in GitHub Codespaces.

The project successfully automated the deployment of an Nginx Docker container, verified its execution, and documented the infrastructure state and execution results.

This project demonstrates how Terraform simplifies infrastructure provisioning and management through code.
