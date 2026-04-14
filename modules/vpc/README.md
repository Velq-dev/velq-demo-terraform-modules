# Module: vpc

Creates a standard VPC with public and private subnets across multiple availability zones.

## Usage

```hcl
module "vpc" {
  source = "github.com/Velq-dev/velq-demo-terraform-modules//modules/vpc"

  name        = "my-service"
  environment = "prod"

  cidr_block           = "10.0.0.0/16"
  public_subnet_cidrs  = ["10.0.1.0/24", "10.0.2.0/24"]
  private_subnet_cidrs = ["10.0.10.0/24", "10.0.11.0/24"]
  availability_zones   = ["us-east-1a", "us-east-1b"]
}
```

## Resources created

- `aws_vpc`
- `aws_subnet` (public and private)
- `aws_internet_gateway`
- `aws_route_table` + associations

## Inputs

| Name | Description | Type | Default |
|------|-------------|------|---------|
| name | Name prefix | string | required |
| environment | Environment name | string | required |
| cidr_block | VPC CIDR | string | `10.0.0.0/16` |
| public_subnet_cidrs | Public subnet CIDRs | list(string) | `["10.0.1.0/24","10.0.2.0/24"]` |
| private_subnet_cidrs | Private subnet CIDRs | list(string) | `["10.0.10.0/24","10.0.11.0/24"]` |
| availability_zones | AZs to deploy into | list(string) | `["us-east-1a","us-east-1b"]` |

## Outputs

| Name | Description |
|------|-------------|
| vpc_id | VPC ID |
| public_subnet_ids | List of public subnet IDs |
| private_subnet_ids | List of private subnet IDs |
| internet_gateway_id | Internet Gateway ID |
