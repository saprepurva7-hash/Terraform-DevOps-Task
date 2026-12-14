# Infrastructure as Code (IaC) Using Terraform and Docker

## Project Overview
This project demonstrates Infrastructure as Code (IaC) using Terraform and Docker. Terraform is used to automate the creation and management of a Docker container running an Nginx web server.

## Tools and Technologies
- Terraform
- Docker
- Nginx
- Visual Studio Code
- Windows

## Project Structure
```text
Terraform-DevOps-Task/
│
├── main.tf
├── .terraform.lock.hcl
├── .gitignore
└── README.md
```

## Implementation Steps

1. Installed Terraform and Docker.
2. Configured the Docker provider in Terraform.
3. Created a Docker image resource using Nginx.
4. Created a Docker container using Terraform.
5. Configured port mapping to access the Nginx web server.
6. Initialized Terraform using `terraform init`.
7. Reviewed infrastructure changes using `terraform plan`.
8. Created infrastructure using `terraform apply`.
9. Verified resources using `terraform state list`.
10. Removed the infrastructure using `terraform destroy`.

## Terraform Commands

| Command | Description |
|---|---|
| `terraform init` | Initializes the project |
| `terraform plan` | Previews infrastructure changes |
| `terraform apply` | Creates infrastructure |
| `terraform state list` | Lists managed resources |
| `terraform destroy` | Removes created infrastructure |

## Learning Outcomes
- Understanding Infrastructure as Code.
- Learning Terraform basics.
- Connecting Terraform with Docker.
- Automating Docker container creation.
- Managing infrastructure using Terraform commands.

## Author
Purva Sapre