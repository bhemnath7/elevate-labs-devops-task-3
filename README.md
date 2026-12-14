# Terraform Docker Container

## Objective

Use Terraform to provision an NGINX container on the local Docker engine, exposing container port `80` on host port `8080`. The container is destroyed after verification so the local environment is left clean.

## Prerequisites

- Terraform installed and available on `PATH`
- Docker Desktop installed and running, with its Docker engine available

## Project structure

- `main.tf` — Docker provider configuration, NGINX image, and container definition
- `execution_logs.txt` — captured output from initialization, planning, apply, verification, state inspection, and destroy

Terraform's dependency lock file (`.terraform.lock.hcl`) is intentionally not ignored, so the selected provider version can be kept reproducible. Terraform's local plugin cache and state files are ignored.

## Commands executed

Run these commands from the project directory, in order:

```powershell
terraform init
terraform plan
terraform apply -auto-approve
docker ps
terraform state list
terraform state show docker_container.nginx
terraform destroy -auto-approve
```

`execution_logs.txt` records the actual command output and exit statuses. All commands completed successfully: Terraform installed Docker provider `4.7.0`, planned and created the image and container, and `docker ps` showed `terraform-nginx-container` with host port `8080` mapped to container port `80`. Terraform state inspection listed both resources and showed the container configuration. The final destroy removed both resources, leaving no container or Terraform state entries.
