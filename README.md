# Lab M4.09 - Recreate Project 1 with Terraform

## What I built
Full 3-tier architecture recreated as Infrastructure as Code.
Same setup as Project 1 but deployed with a single terraform apply.

## Architecture

```mermaid
graph TD
    Internet -->|port 80| ALB
    ALB -->|round-robin| App1[App Instance 1 - AZ-a]
    ALB -->|round-robin| App2[App Instance 2 - AZ-b]
    ALB -->|round-robin| App3[App Instance 3 - AZ-a]
    App1 --> DataSubnets[Data Subnets - isolated]
    App2 --> DataSubnets
    App3 --> DataSubnets
```

## Infrastructure

- VPC: 10.0.0.0/16 across 2 AZs
- 2 public subnets for ALB
- 2 app subnets for EC2 instances
- 2 data subnets isolated
- Internet Gateway + NAT Gateway
- ALB with health checks and round-robin
- 3 app instances registered in target group
- Security groups per tier

## Security Groups

ALB SG: ports 80/443 open to the world
App SG: port 80 only from ALB SG
Data SG: port 3306 only from App SG

## Access

Application URL: http://dieciocho-project1-tf-alb-797517372.us-east-1.elb.amazonaws.com

ALB distributes traffic across 3 instances in different AZs.

## Manual vs Terraform

Manual (Project 1): 2-3 hours clicking in the console
Terraform: 5 minutes, fully reproducible, version controlled