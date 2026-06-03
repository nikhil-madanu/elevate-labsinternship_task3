# Task 3 - Infrastructure as Code (IaC) with Terraform

## Objective

Provision a local Docker container using Terraform.

## Tools Used

* Terraform
* Docker Desktop

## Steps Performed

1. Created a Terraform configuration file (`main.tf`).
2. Initialized Terraform using `terraform init`.
3. Reviewed the execution plan using `terraform plan`.
4. Created the Docker image and container using `terraform apply`.
5. Verified the container using `docker ps`.
6. Checked Terraform state using `terraform state list`.
7. Removed the infrastructure using `terraform destroy`.

## Commands Used

```bash
terraform init
terraform plan
terraform apply
docker ps
terraform state list
terraform destroy
```

## Outcome

Successfully provisioned and managed a Docker Nginx container using Terraform, demonstrating Infrastructure as Code (IaC) principles.
