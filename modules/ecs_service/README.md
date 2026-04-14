# Module: ecs_service

Deploys a containerized service on AWS ECS Fargate with an Application Load Balancer, CloudWatch logging, and IAM roles.

## Usage

```hcl
module "ecs_service" {
  source = "github.com/Velq-dev/velq-demo-terraform-modules//modules/ecs_service"

  service_name    = "my-service"
  environment     = "prod"
  vpc_id          = module.vpc.vpc_id
  subnet_ids      = module.vpc.private_subnet_ids
  container_image = "123456789.dkr.ecr.us-east-1.amazonaws.com/my-service:latest"
  container_port  = 8080
  desired_count   = 2

  environment_variables = [
    { name = "LOG_LEVEL", value = "info" }
  ]
}
```

## Resources created

- `aws_ecs_cluster`
- `aws_ecs_task_definition`
- `aws_ecs_service` (Fargate)
- `aws_security_group`
- `aws_lb` (Application Load Balancer)
- `aws_lb_target_group` + `aws_lb_listener`
- `aws_iam_role` (execution + task roles)
- `aws_cloudwatch_log_group`

## Inputs

| Name | Description | Type | Default |
|------|-------------|------|---------|
| service_name | Service name | string | required |
| environment | Environment name | string | required |
| vpc_id | VPC ID | string | required |
| subnet_ids | Subnet IDs | list(string) | required |
| container_image | Docker image URI | string | required |
| container_port | Container port | number | `8080` |
| cpu | Fargate CPU units | number | `256` |
| memory | Fargate memory (MiB) | number | `512` |
| desired_count | Task count | number | `1` |
| health_check_path | ALB health check path | string | `"/health"` |
| environment_variables | Env vars for container | list(object) | `[]` |

## Outputs

| Name | Description |
|------|-------------|
| cluster_id | ECS cluster ID |
| cluster_arn | ECS cluster ARN |
| service_name | ECS service name |
| task_definition_arn | Task definition ARN |
| alb_dns_name | Load balancer DNS name |
| alb_arn | Load balancer ARN |
| security_group_id | Security group ID |
| log_group_name | CloudWatch log group name |
