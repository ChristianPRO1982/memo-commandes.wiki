# COMMANDS

## docker

```bash
docker compose up -d
```
```bash
docker compose exec terraform sh
```

## terraform
> se mettre dans le répertoire des scripts Terraform
```bash
terraform init
```
```bash
terraform plan
```
```bash
terraform apply
```
```bash
terraform destroy
```

## AZURE

### Azure à l'extérieur du docker

connexion :
```bash
az login
```

savoir si on est connecté :
```bash
az account show
```

quels abonnements sont liés à mon compte :
```bash
az account list --output table
```

### Azure à l'intérieur du docker

pour que docker utilise le login Azure :
```bash
az login --use-device-code
```
# fichiers docker

## Dockerfile

```
FROM mcr.microsoft.com/azure-cli:2.60.0

ARG TERRAFORM_VERSION=1.6.6

RUN apk add --no-cache curl unzip \
  && curl -fsSLo /tmp/terraform.zip "https://releases.hashicorp.com/terraform/${TERRAFORM_VERSION}/terraform_${TERRAFORM_VERSION}_linux_amd64.zip" \
  && unzip /tmp/terraform.zip -d /usr/local/bin \
  && rm -f /tmp/terraform.zip

WORKDIR /workspace
ENTRYPOINT ["/bin/sh"]
```

## docker-compose.yml

```
version: "3.9"

services:
  terraform:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: terraform
    working_dir: /workspace
    volumes:
      - ./:/workspace
    tty: true
```