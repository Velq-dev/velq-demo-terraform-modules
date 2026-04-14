# velq-demo-terraform-modules

> **Simulation status: Platform Module Registry**
> This repository is part of the [Velq demo environment](https://github.com/Velq-dev/velq-demo-docs). It represents the shared infrastructure module registry used across the organization.

## Purpose

This repository contains reusable Terraform modules that services in the organization are expected to consume. It represents the **platform team's infrastructure building blocks**.

Platform-aligned services reference these modules instead of writing raw resources. Low module adoption across the org is a platform maturity signal that Velq tracks.

## Available Modules

| Module | Description |
|--------|-------------|
| [vpc](./modules/vpc) | Standard VPC with public/private subnets across AZs |
| [ecs_service](./modules/ecs_service) | Fargate ECS service with ALB, IAM roles, and CloudWatch logging |

## Usage

Reference modules from your service's Terraform code:

```hcl
module "vpc" {
  source = "github.com/Velq-dev/velq-demo-terraform-modules//modules/vpc"

  name        = "service-one"
  environment = "prod"
}

module "ecs_service" {
  source = "github.com/Velq-dev/velq-demo-terraform-modules//modules/ecs_service"

  service_name    = "service-one"
  environment     = "prod"
  vpc_id          = module.vpc.vpc_id
  subnet_ids      = module.vpc.private_subnet_ids
  container_image = "your-image:latest"
}
```

## Platform Alignment

Services that use these modules are considered **platform-aligned**. Services that write raw resources instead of using these modules are flagged by Velq as lacking platform adoption.

See [velq-demo-service-one](https://github.com/Velq-dev/velq-demo-service-one) for an example of a service that correctly uses these modules.

See [velq-demo-service-two](https://github.com/Velq-dev/velq-demo-service-two) for an example of a service that does **not** use these modules.
