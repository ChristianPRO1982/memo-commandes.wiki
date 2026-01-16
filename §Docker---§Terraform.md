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

Initialise un projet Terraform (providers, backend, modules)
```bash
terraform init
```

Ré-initialise complètement (utile si backend ou providers changent)
```bash
terraform init -reconfigure
```

Vérifie la syntaxe et la cohérence des fichiers `.tf`
```bash
terraform validate
```

Reformate automatiquement le code Terraform (bonne pratique CI)
```bash
terraform fmt -recursive
```

Montre le plan d’exécution sans rien appliquer
```bash
terraform plan
```

Plan avec un fichier de variables explicite
```bash
terraform plan -var-file="dev.tfvars"
```

Sauvegarde le plan (recommandé en CI/CD)
```bash
terraform plan -out=tfplan
```

Applique le plan interactif
```bash
terraform apply
```

Applique sans confirmation (CI/CD)
```bash
terraform apply -auto-approve
```

Applique un plan déjà validé
```bash
terraform apply tfplan
```

Détruit toutes les ressources gérées
```bash
terraform destroy
```

Destruction sans confirmation (pipeline only)
```bash
terraform destroy -auto-approve
```

Liste les ressources connues par Terraform
```bash
terraform state list
```

Liste toutes les variables connues
```bash
terraform console
```

Affiche les outputs
```bash
terraform output
```

Supprime le cache local Terraform
```bash
rm -rf .terraform .terraform.lock.hcl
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

comment uploadé une image docker sur une ressource ACR :
```bash
az login
az acr login -n acrnyctaxidev

docker build -t nyc-taxi-pipeline:latest .
docker tag nyc-taxi-pipeline:latest acrnyctaxidev.azurecr.io/nyc-taxi-pipeline:latest
docker push acrnyctaxidev.azurecr.io/nyc-taxi-pipeline:latest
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