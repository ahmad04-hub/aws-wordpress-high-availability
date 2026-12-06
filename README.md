# Highly Available WordPress on AWS (VPC · ALB · EC2 · Nginx · Aurora MySQL)

Architecture and deployment write-up of a **WordPress site on AWS** built for a Cloud Computing course project at Bahçeşehir University (January 2026). The goal was a production-style, **highly available web tier** in a **custom VPC** (the default VPC was not allowed), with **Nginx** web servers behind an **Application Load Balancer** and **MySQL on Amazon RDS**.

> This repository documents the infrastructure: design, configuration and verification. It was deployed manually in the AWS console in a course lab account, which is no longer running. Account, resource IDs, IP addresses and endpoints have been removed.

## Architecture

```mermaid
flowchart TB
    U[Users] -->|HTTP :80| ALB
    Admin[Admin, my IP only] -->|SSH :22| BAS
    subgraph VPC["Custom VPC 10.0.0.0/16"]
        subgraph AZa["Availability Zone us-east-1a"]
            PUBA["Public subnet 10.0.0.0/20<br/>NAT Gateway · Bastion host"]
            PRIVA["Private subnet 10.0.128.0/20<br/>wp-web-1: Nginx + PHP-FPM + WordPress"]
        end
        subgraph AZb["Availability Zone us-east-1b"]
            PUBB["Public subnet 10.0.16.0/20<br/>NAT Gateway"]
            PRIVB["Private subnet 10.0.144.0/20<br/>wp-web-2: Nginx + PHP-FPM + WordPress"]
        end
        ALB["Application Load Balancer<br/>internet-facing, spans both AZs"]
        BAS[Bastion host]
        DB[("Aurora MySQL (RDS)<br/>private")]
    end
    ALB -->|target group, health check /health.php| PRIVA
    ALB --> PRIVB
    PRIVA -->|3306| DB
    PRIVB -->|3306| DB
    BAS -.->|SSH| PRIVA
    BAS -.->|SSH| PRIVB
```

**Traffic flow:** Internet → ALB (public subnets) → web servers (private subnets) → database (private subnets)

## What was built

### Network
- **Custom VPC** `10.0.0.0/16` across **2 Availability Zones** (us-east-1a, us-east-1b)
- **4 subnets:** 2 public (`/20`) and 2 private (`/20`)
- **Internet Gateway** for the public subnets
- **One NAT Gateway per AZ**, so the private subnets keep outbound internet access (for example, for package updates) if one AZ fails
- **Route tables:** one public (`0.0.0.0/0 → IGW`) and one private table per AZ (`0.0.0.0/0 → that AZ's NAT Gateway`)

### Compute
- **2 web servers** (`wp-web-1` in 1a, `wp-web-2` in 1b) in **private subnets with no public IP**, running **Nginx + PHP-FPM + WordPress**
- A **bastion host** in a public subnet as the only SSH entry point to the private instances

### Load balancing
- **Internet-facing Application Load Balancer**, HTTP :80 listener, spanning both public subnets
- **Target group** (instance targets, HTTP :80) with both web servers registered; health checks verified **2/2 healthy**
- A dedicated **`/health.php` endpoint** returns `OK` for the load balancer's health checks

### Database
- **Amazon Aurora MySQL** cluster (single instance, private subnets)
- WordPress `wp-config.php` points to the RDS cluster endpoint (dedicated database user, no local database)
- Multi-AZ was not enabled: the requirement was high availability **except** for the database

## Security design

| Security group | Allows inbound | Purpose |
|---|---|---|
| `wp-alb-sg` | HTTP 80 from anywhere | Only the load balancer is internet-facing |
| `wp-web-sg` | HTTP 80 **only from `wp-alb-sg`** | Web servers are unreachable directly from the internet |
| `wp-db-sg` | MySQL 3306 **only from the web tier** | The database accepts connections only from WordPress |
| `wp-bastion-sg` | SSH 22 **only from my IP** | Administrative access is restricted to one address |

Key principles: **no public IPs on application or database instances**, **security-group chaining** between tiers, and a **single, IP-restricted administrative entry point**.

## Verification

| Check | Result |
|---|---|
| Site through the ALB DNS name | WordPress home page loads |
| `systemctl status nginx` / `php-fpm` on both servers | active (running) |
| `curl -I http://127.0.0.1/` on each server | `HTTP/1.1 200 OK` |
| `curl -s http://127.0.0.1/health.php` | `OK` |
| Target group health | 2 healthy, 0 unhealthy |
| `wp-config.php` `DB_HOST` | RDS cluster endpoint |

## High availability

| Layer | How it stays available |
|---|---|
| Load balancer | ALB spans both AZs |
| Web tier | One web server per AZ behind the ALB, the ALB stops sending traffic to a server that fails its health check |
| Outbound internet | One NAT Gateway per AZ |
| Database | Single instance, by requirement (see improvements) |

## What I would improve for production

- **HTTPS** with an ACM certificate on the ALB and an HTTP → HTTPS redirect
- **Auto Scaling group** with a launch template instead of two fixed instances
- **Multi-AZ Aurora** (a reader replica in the second AZ) to remove the database single point of failure
- **AWS Systems Manager Session Manager** instead of a bastion host and SSH keys
- Database credentials in **AWS Secrets Manager**, plus shared media storage (**EFS** or S3) so uploads are consistent across web servers
- Infrastructure as code (**Terraform** or **CloudFormation**) so the whole stack is reproducible

## Tech stack

AWS VPC · Subnets & Route Tables · Internet Gateway · NAT Gateway · EC2 · Application Load Balancer · Target Groups · Amazon Aurora MySQL (RDS) · Security Groups · Bastion host · Nginx · PHP-FPM · WordPress

## Author

**Ahmad Saeedy** · [LinkedIn](https://www.linkedin.com/in/ahmad-saeedy) · [GitHub](https://github.com/ahmad04-hub)
