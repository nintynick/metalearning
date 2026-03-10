# Multi-Cloud Terraform Deployment: AWS + GCP with DNS Failover

Here's a complete Terraform configuration for deploying your containerized application across AWS (ECS + ALB) and GCP (Cloud Run + Load Balancer) with Route 53 DNS failover between them.

## Architecture Overview

```
                    ┌─────────────────────┐
                    │   Route 53 DNS      │
                    │  (Failover Routing) │
                    └─────┬─────┬─────────┘
                          │     │
              Primary     │     │  Secondary
                          │     │
                ┌─────────▼─┐ ┌─▼───────────┐
                │    AWS     │ │     GCP      │
                │    ALB     │ │  Cloud LB    │
                │     ↓      │ │     ↓        │
                │    ECS     │ │  Cloud Run   │
                │  (Fargate) │ │              │
                └────────────┘ └──────────────┘
```

## Project Structure

```
.
├── main.tf
├── variables.tf
├── outputs.tf
├── providers.tf
├── aws/
│   ├── vpc.tf
│   ├── ecs.tf
│   ├── alb.tf
│   └── route53.tf
└── gcp/
    ├── cloud_run.tf
    └── load_balancer.tf
```

## providers.tf

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
    google = {
      source  = "hashicorp/google"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}

provider "google" {
  project = var.gcp_project_id
  region  = var.gcp_region
}
```

## variables.tf

```hcl
# General
variable "app_name" {
  description = "Name of the application"
  type        = string
  default     = "myapp"
}

variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "production"
}

variable "domain_name" {
  description = "Primary domain name for the application"
  type        = string
}

# Container
variable "container_image" {
  description = "Container image URI (should be accessible from both clouds)"
  type        = string
}

variable "container_port" {
  description = "Port the container listens on"
  type        = number
  default     = 8080
}

# AWS
variable "aws_region" {
  description = "AWS region for deployment"
  type        = string
  default     = "us-east-1"
}

variable "ecs_task_cpu" {
  description = "CPU units for ECS task (1024 = 1 vCPU)"
  type        = number
  default     = 256
}

variable "ecs_task_memory" {
  description = "Memory in MB for ECS task"
  type        = number
  default     = 512
}

variable "ecs_desired_count" {
  description = "Desired number of ECS tasks"
  type        = number
  default     = 2
}

# GCP
variable "gcp_project_id" {
  description = "GCP project ID"
  type        = string
}

variable "gcp_region" {
  description = "GCP region for deployment"
  type        = string
  default     = "us-central1"
}

variable "cloud_run_max_instances" {
  description = "Max instances for Cloud Run"
  type        = number
  default     = 10
}

variable "cloud_run_min_instances" {
  description = "Min instances for Cloud Run"
  type        = number
  default     = 1
}

# Route 53
variable "route53_zone_id" {
  description = "Route 53 hosted zone ID for the domain"
  type        = string
}

variable "health_check_path" {
  description = "Health check endpoint path"
  type        = string
  default     = "/health"
}
```

## aws/vpc.tf

```hcl
data "aws_availability_zones" "available" {
  state = "available"
}

resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name        = "${var.app_name}-vpc"
    Environment = var.environment
  }
}

resource "aws_subnet" "public" {
  count = 2

  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.${count.index + 1}.0/24"
  availability_zone       = data.aws_availability_zones.available.names[count.index]
  map_public_ip_on_launch = true

  tags = {
    Name        = "${var.app_name}-public-${count.index + 1}"
    Environment = var.environment
  }
}

resource "aws_subnet" "private" {
  count = 2

  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.${count.index + 10}.0/24"
  availability_zone = data.aws_availability_zones.available.names[count.index]

  tags = {
    Name        = "${var.app_name}-private-${count.index + 1}"
    Environment = var.environment
  }
}

resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name        = "${var.app_name}-igw"
    Environment = var.environment
  }
}

resource "aws_eip" "nat" {
  domain = "vpc"

  tags = {
    Name        = "${var.app_name}-nat-eip"
    Environment = var.environment
  }
}

resource "aws_nat_gateway" "main" {
  allocation_id = aws_eip.nat.id
  subnet_id     = aws_subnet.public[0].id

  tags = {
    Name        = "${var.app_name}-nat"
    Environment = var.environment
  }

  depends_on = [aws_internet_gateway.main]
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }

  tags = {
    Name        = "${var.app_name}-public-rt"
    Environment = var.environment
  }
}

resource "aws_route_table" "private" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.main.id
  }

  tags = {
    Name        = "${var.app_name}-private-rt"
    Environment = var.environment
  }
}

resource "aws_route_table_association" "public" {
  count = 2

  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.public.id
}

resource "aws_route_table_association" "private" {
  count = 2

  subnet_id      = aws_subnet.private[count.index].id
  route_table_id = aws_route_table.private.id
}
```

## aws/alb.tf

```hcl
resource "aws_security_group" "alb" {
  name_prefix = "${var.app_name}-alb-"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name        = "${var.app_name}-alb-sg"
    Environment = var.environment
  }

  lifecycle {
    create_before_destroy = true
  }
}

resource "aws_lb" "main" {
  name               = "${var.app_name}-alb"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb.id]
  subnets            = aws_subnet.public[*].id

  enable_deletion_protection = true

  tags = {
    Name        = "${var.app_name}-alb"
    Environment = var.environment
  }
}

resource "aws_lb_target_group" "app" {
  name        = "${var.app_name}-tg"
  port        = var.container_port
  protocol    = "HTTP"
  vpc_id      = aws_vpc.main.id
  target_type = "ip"

  health_check {
    enabled             = true
    healthy_threshold   = 3
    unhealthy_threshold = 3
    timeout             = 5
    interval            = 30
    path                = var.health_check_path
    protocol            = "HTTP"
    matcher             = "200"
  }

  tags = {
    Name        = "${var.app_name}-tg"
    Environment = var.environment
  }
}

resource "aws_lb_listener" "https" {
  load_balancer_arn = aws_lb.main.arn
  port              = "443"
  protocol          = "HTTPS"
  ssl_policy        = "ELBSecurityPolicy-TLS13-1-2-2021-06"
  certificate_arn   = aws_acm_certificate_validation.main.certificate_arn

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.app.arn
  }
}

resource "aws_lb_listener" "http_redirect" {
  load_balancer_arn = aws_lb.main.arn
  port              = "80"
  protocol          = "HTTP"

  default_action {
    type = "redirect"

    redirect {
      port        = "443"
      protocol    = "HTTPS"
      status_code = "HTTP_301"
    }
  }
}

# ACM Certificate for the ALB
resource "aws_acm_certificate" "main" {
  domain_name       = var.domain_name
  validation_method = "DNS"

  tags = {
    Name        = "${var.app_name}-cert"
    Environment = var.environment
  }

  lifecycle {
    create_before_destroy = true
  }
}

resource "aws_route53_record" "cert_validation" {
  for_each = {
    for dvo in aws_acm_certificate.main.domain_validation_options : dvo.domain_name => {
      name   = dvo.resource_record_name
      record = dvo.resource_record_value
      type   = dvo.resource_record_type
    }
  }

  allow_overwrite = true
  name            = each.value.name
  records         = [each.value.record]
  ttl             = 60
  type            = each.value.type
  zone_id         = var.route53_zone_id
}

resource "aws_acm_certificate_validation" "main" {
  certificate_arn         = aws_acm_certificate.main.arn
  validation_record_fqdns = [for record in aws_route53_record.cert_validation : record.fqdn]
}
```

## aws/ecs.tf

```hcl
resource "aws_security_group" "ecs_tasks" {
  name_prefix = "${var.app_name}-ecs-tasks-"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port       = var.container_port
    to_port         = var.container_port
    protocol        = "tcp"
    security_groups = [aws_security_group.alb.id]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name        = "${var.app_name}-ecs-tasks-sg"
    Environment = var.environment
  }

  lifecycle {
    create_before_destroy = true
  }
}

resource "aws_ecs_cluster" "main" {
  name = "${var.app_name}-cluster"

  setting {
    name  = "containerInsights"
    value = "enabled"
  }

  tags = {
    Name        = "${var.app_name}-cluster"
    Environment = var.environment
  }
}

resource "aws_ecs_cluster_capacity_providers" "main" {
  cluster_name = aws_ecs_cluster.main.name

  capacity_providers = ["FARGATE", "FARGATE_SPOT"]

  default_capacity_provider_strategy {
    base              = 1
    weight            = 1
    capacity_provider = "FARGATE"
  }
}

resource "aws_cloudwatch_log_group" "ecs" {
  name              = "/ecs/${var.app_name}"
  retention_in_days = 30

  tags = {
    Name        = "${var.app_name}-ecs-logs"
    Environment = var.environment
  }
}

resource "aws_iam_role" "ecs_task_execution" {
  name = "${var.app_name}-ecs-task-execution"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Action = "sts:AssumeRole"
        Effect = "Allow"
        Principal = {
          Service = "ecs-tasks.amazonaws.com"
        }
      }
    ]
  })

  tags = {
    Name        = "${var.app_name}-ecs-execution-role"
    Environment = var.environment
  }
}

resource "aws_iam_role_policy_attachment" "ecs_task_execution" {
  role       = aws_iam_role.ecs_task_execution.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy"
}

resource "aws_iam_role" "ecs_task" {
  name = "${var.app_name}-ecs-task"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Action = "sts:AssumeRole"
        Effect = "Allow"
        Principal = {
          Service = "ecs-tasks.amazonaws.com"
        }
      }
    ]
  })

  tags = {
    Name        = "${var.app_name}-ecs-task-role"
    Environment = var.environment
  }
}

resource "aws_ecs_task_definition" "app" {
  family                   = "${var.app_name}-task"
  network_mode             = "awsvpc"
  requires_compatibilities = ["FARGATE"]
  cpu                      = var.ecs_task_cpu
  memory                   = var.ecs_task_memory
  execution_role_arn       = aws_iam_role.ecs_task_execution.arn
  task_role_arn            = aws_iam_role.ecs_task.arn

  container_definitions = jsonencode([
    {
      name  = var.app_name
      image = var.container_image
      portMappings = [
        {
          containerPort = var.container_port
          hostPort      = var.container_port
          protocol      = "tcp"
        }
      ]
      essential = true
      logConfiguration = {
        logDriver = "awslogs"
        options = {
          "awslogs-group"         = aws_cloudwatch_log_group.ecs.name
          "awslogs-region"        = var.aws_region
          "awslogs-stream-prefix" = "ecs"
        }
      }
      environment = [
        {
          name  = "CLOUD_PROVIDER"
          value = "aws"
        },
        {
          name  = "ENVIRONMENT"
          value = var.environment
        }
      ]
    }
  ])

  tags = {
    Name        = "${var.app_name}-task-def"
    Environment = var.environment
  }
}

resource "aws_ecs_service" "app" {
  name            = "${var.app_name}-service"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.app.arn
  desired_count   = var.ecs_desired_count
  launch_type     = "FARGATE"

  network_configuration {
    subnets          = aws_subnet.private[*].id
    security_groups  = [aws_security_group.ecs_tasks.id]
    assign_public_ip = false
  }

  load_balancer {
    target_group_arn = aws_lb_target_group.app.arn
    container_name   = var.app_name
    container_port   = var.container_port
  }

  deployment_circuit_breaker {
    enable   = true
    rollback = true
  }

  depends_on = [aws_lb_listener.https]

  tags = {
    Name        = "${var.app_name}-ecs-service"
    Environment = var.environment
  }
}
```

## gcp/cloud_run.tf

```hcl
resource "google_cloud_run_v2_service" "app" {
  name     = "${var.app_name}-service"
  location = var.gcp_region
  ingress  = "INGRESS_TRAFFIC_INTERNAL_LOAD_BALANCER"

  template {
    scaling {
      max_instance_count = var.cloud_run_max_instances
      min_instance_count = var.cloud_run_min_instances
    }

    containers {
      image = var.container_image

      ports {
        container_port = var.container_port
      }

      env {
        name  = "CLOUD_PROVIDER"
        value = "gcp"
      }

      env {
        name  = "ENVIRONMENT"
        value = var.environment
      }

      resources {
        limits = {
          cpu    = "1"
          memory = "512Mi"
        }
      }

      startup_probe {
        http_get {
          path = var.health_check_path
          port = var.container_port
        }
        initial_delay_seconds = 5
        period_seconds        = 10
        failure_threshold     = 3
      }

      liveness_probe {
        http_get {
          path = var.health_check_path
          port = var.container_port
        }
        period_seconds    = 30
        failure_threshold = 3
      }
    }
  }

  labels = {
    app         = var.app_name
    environment = var.environment
  }
}

# Allow unauthenticated access (the LB handles auth/TLS)
resource "google_cloud_run_v2_service_iam_member" "public" {
  project  = google_cloud_run_v2_service.app.project
  location = google_cloud_run_v2_service.app.location
  name     = google_cloud_run_v2_service.app.name
  role     = "roles/run.invoker"
  member   = "allUsers"
}
```

## gcp/load_balancer.tf

```hcl
# Reserve a global external IP
resource "google_compute_global_address" "app" {
  name = "${var.app_name}-lb-ip"
}

# Serverless NEG for Cloud Run
resource "google_compute_region_network_endpoint_group" "cloud_run_neg" {
  name                  = "${var.app_name}-neg"
  network_endpoint_type = "SERVERLESS"
  region                = var.gcp_region

  cloud_run {
    service = google_cloud_run_v2_service.app.name
  }
}

# Backend service
resource "google_compute_backend_service" "app" {
  name                  = "${var.app_name}-backend"
  protocol              = "HTTPS"
  load_balancing_scheme = "EXTERNAL_MANAGED"

  backend {
    group = google_compute_region_network_endpoint_group.cloud_run_neg.id
  }

  log_config {
    enable      = true
    sample_rate = 1.0
  }

  health_checks = [] # Cloud Run handles its own health checks via NEG
}

# URL map
resource "google_compute_url_map" "app" {
  name            = "${var.app_name}-url-map"
  default_service = google_compute_backend_service.app.id
}

# Managed SSL certificate
resource "google_compute_managed_ssl_certificate" "app" {
  name = "${var.app_name}-ssl-cert"

  managed {
    domains = [var.domain_name]
  }
}

# HTTPS proxy
resource "google_compute_target_https_proxy" "app" {
  name             = "${var.app_name}-https-proxy"
  url_map          = google_compute_url_map.app.id
  ssl_certificates = [google_compute_managed_ssl_certificate.app.id]
}

# Global forwarding rule (HTTPS)
resource "google_compute_global_forwarding_rule" "https" {
  name                  = "${var.app_name}-https-forwarding"
  ip_protocol           = "TCP"
  load_balancing_scheme = "EXTERNAL_MANAGED"
  port_range            = "443"
  target                = google_compute_target_https_proxy.app.id
  ip_address            = google_compute_global_address.app.address
}

# HTTP to HTTPS redirect
resource "google_compute_url_map" "http_redirect" {
  name = "${var.app_name}-http-redirect"

  default_url_redirect {
    https_redirect         = true
    redirect_response_code = "MOVED_PERMANENTLY_DEFAULT"
    strip_query            = false
  }
}

resource "google_compute_target_http_proxy" "http_redirect" {
  name    = "${var.app_name}-http-redirect-proxy"
  url_map = google_compute_url_map.http_redirect.id
}

resource "google_compute_global_forwarding_rule" "http_redirect" {
  name                  = "${var.app_name}-http-redirect-forwarding"
  ip_protocol           = "TCP"
  load_balancing_scheme = "EXTERNAL_MANAGED"
  port_range            = "80"
  target                = google_compute_target_http_proxy.http_redirect.id
  ip_address            = google_compute_global_address.app.address
}
```

## aws/route53.tf -- DNS Failover

```hcl
# Health check for the AWS ALB (primary)
resource "aws_route53_health_check" "aws_primary" {
  fqdn              = aws_lb.main.dns_name
  port               = 443
  type               = "HTTPS"
  resource_path      = var.health_check_path
  failure_threshold  = 3
  request_interval   = 30
  measure_latency    = true

  tags = {
    Name        = "${var.app_name}-aws-health-check"
    Environment = var.environment
  }
}

# Health check for the GCP Load Balancer (secondary)
resource "aws_route53_health_check" "gcp_secondary" {
  ip_address         = google_compute_global_address.app.address
  port               = 443
  type               = "HTTPS"
  resource_path      = var.health_check_path
  failure_threshold  = 3
  request_interval   = 30
  measure_latency    = true

  tags = {
    Name        = "${var.app_name}-gcp-health-check"
    Environment = var.environment
  }
}

# Primary DNS record -> AWS ALB
resource "aws_route53_record" "primary" {
  zone_id = var.route53_zone_id
  name    = var.domain_name
  type    = "A"

  failover_routing_policy {
    type = "PRIMARY"
  }

  set_identifier  = "aws-primary"
  health_check_id = aws_route53_health_check.aws_primary.id

  alias {
    name                   = aws_lb.main.dns_name
    zone_id                = aws_lb.main.zone_id
    evaluate_target_health = true
  }
}

# Secondary DNS record -> GCP Load Balancer
resource "aws_route53_record" "secondary" {
  zone_id = var.route53_zone_id
  name    = var.domain_name
  type    = "A"
  ttl     = 60

  failover_routing_policy {
    type = "SECONDARY"
  }

  set_identifier  = "gcp-secondary"
  health_check_id = aws_route53_health_check.gcp_secondary.id

  records = [google_compute_global_address.app.address]
}
```

## outputs.tf

```hcl
output "aws_alb_dns" {
  description = "DNS name of the AWS Application Load Balancer"
  value       = aws_lb.main.dns_name
}

output "gcp_lb_ip" {
  description = "IP address of the GCP Cloud Load Balancer"
  value       = google_compute_global_address.app.address
}

output "app_url" {
  description = "Application URL (Route 53 failover endpoint)"
  value       = "https://${var.domain_name}"
}

output "aws_health_check_id" {
  description = "Route 53 health check ID for AWS"
  value       = aws_route53_health_check.aws_primary.id
}

output "gcp_health_check_id" {
  description = "Route 53 health check ID for GCP"
  value       = aws_route53_health_check.gcp_secondary.id
}

output "ecs_cluster_name" {
  description = "ECS cluster name"
  value       = aws_ecs_cluster.main.name
}

output "cloud_run_service_url" {
  description = "Cloud Run service URL"
  value       = google_cloud_run_v2_service.app.uri
}
```

## main.tf

```hcl
# This file ties the modules together. If you're using a flat structure
# (all .tf files in one directory), this isn't strictly needed.
# But if you modularize, you'd call them here:

# All resources are defined in the aws/ and gcp/ subdirectories.
# Terraform will automatically load all .tf files in the working directory.
# If using subdirectories as shown, convert them to modules:

# module "aws_infra" {
#   source = "./aws"
#   ...pass variables...
# }
#
# module "gcp_infra" {
#   source = "./gcp"
#   ...pass variables...
# }
```

## terraform.tfvars (example)

```hcl
app_name        = "myapp"
environment     = "production"
domain_name     = "app.example.com"
container_image = "us-docker.pkg.dev/my-project/my-repo/myapp:latest"
container_port  = 8080

# AWS
aws_region        = "us-east-1"
ecs_task_cpu      = 512
ecs_task_memory   = 1024
ecs_desired_count = 2

# GCP
gcp_project_id         = "my-gcp-project"
gcp_region             = "us-central1"
cloud_run_max_instances = 10
cloud_run_min_instances = 1

# DNS
route53_zone_id   = "Z1234567890ABC"
health_check_path = "/health"
```

## Deployment Steps

1. **Prepare your container image.** Push it to a registry accessible from both clouds. Options include Docker Hub, or maintain parallel images in ECR and Artifact Registry. If using cloud-specific registries, use separate variables for each image URI.

2. **Initialize and apply:**
   ```bash
   terraform init
   terraform plan -out=tfplan
   terraform apply tfplan
   ```

3. **Verify the deployment:**
   ```bash
   # Check ECS service status
   aws ecs describe-services \
     --cluster myapp-cluster \
     --services myapp-service

   # Check Cloud Run service
   gcloud run services describe myapp-service \
     --region us-central1

   # Verify Route 53 health checks
   aws route53 get-health-check-status \
     --health-check-id <health-check-id>
   ```

4. **Test failover** by temporarily stopping the ECS service and confirming Route 53 routes traffic to GCP.

## Key Design Decisions

- **AWS is primary, GCP is secondary.** Route 53 failover routing sends all traffic to AWS under normal conditions. If the AWS health check fails, traffic automatically shifts to GCP.
- **Health check TTL is 60 seconds** on the secondary record, which means failover happens within roughly 1-2 minutes depending on health check intervals and DNS propagation.
- **ECS runs on Fargate** so there are no EC2 instances to manage. The tasks run in private subnets and egress through a NAT gateway.
- **Cloud Run ingress is restricted** to `INGRESS_TRAFFIC_INTERNAL_LOAD_BALANCER` so traffic must flow through the GCP load balancer rather than hitting Cloud Run directly.
- **Both paths terminate TLS** -- ACM for the ALB, Google-managed SSL for the GCP LB.

## Important Considerations

- **Container registry access:** Both ECS and Cloud Run need to pull your container image. If you use ECR, Cloud Run will not have native access to it. Consider Docker Hub, or push to both ECR and GCP Artifact Registry and use separate image variables.
- **State management:** For production, configure a remote backend (S3 + DynamoDB for locking, or Terraform Cloud).
- **Secrets:** Use AWS Secrets Manager and GCP Secret Manager respectively. Do not hardcode secrets in the task/container definitions. Wire them through environment variable references.
- **Cost:** The NAT Gateway in AWS, the global load balancer in GCP, and Route 53 health checks all incur baseline costs even at zero traffic.
- **Monitoring:** Set up CloudWatch alarms for the ECS service and Cloud Monitoring alerts for Cloud Run. Consider a unified observability tool (Datadog, Grafana Cloud) for cross-cloud visibility.
