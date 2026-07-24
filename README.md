# Terraform AWS VPC Module

## Objective
A small, standalone, reusable Terraform module provisioning a VPC with
public subnets, an Internet Gateway, and route tables — built to be
called by other Terraform projects rather than duplicated each time.

## Technologies
Terraform | AWS (VPC, Subnets, Internet Gateway, Route Tables)

## Structure
modules/vpc/ - the reusable module itself
examples/basic/ - a working example calling the module
## How to Use It
```hcl
module "vpc" {
  source = "github.com/rajeswari-aws/terraform-aws-vpc-module//modules/vpc"

  name_prefix         = "myproject"
  vpc_cidr            = "10.0.0.0/16"
  public_subnet_cidrs = ["10.0.1.0/24", "10.0.2.0/24"]
  availability_zones  = ["eu-north-1a", "eu-north-1b"]
}
```

## Design Notes
Subnets use a `count`/`length()` pattern rather than hardcoded resources
per subnet, so the module works with any number of subnets a caller
provides, not just two. Subnet CIDRs and Availability Zones are
required inputs rather than defaults, since a wrong default here could
silently provision resources in the wrong region or zone.

## Verified
Applied live against a real AWS account — created a real VPC (confirmed
independently via `aws ec2 describe-vpcs`, not just Terraform's own
state), before being destroyed after verification.
