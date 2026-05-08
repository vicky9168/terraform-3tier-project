# 🚀 AWS 3-Tier Architecture using Terraform

This project demonstrates a complete AWS 3-tier architecture deployment using Terraform modules.

## 📌 Architecture

The infrastructure includes:

- VPC
- Public & Private Subnets
- Internet Gateway
- Application Load Balancer (ALB)
- Web Tier (Auto Scaling Group)
- App Tier (Auto Scaling Group)
- MySQL RDS Database
- Security Groups
- Remote Backend using S3 + DynamoDB

---

## 📂 Project Structure

```text
.
├── backend.tf
├── main.tf
├── outputs.tf
├── terraform.tfvars
├── variables.tf
└── modules
    ├── network
    ├── web
    ├── app
    └── db
```

---

## ⚙️ Technologies Used

- Terraform
- AWS
- EC2
- ALB
- Auto Scaling
- RDS MySQL
- S3 Backend
- DynamoDB State Locking

---

## ▶️ Commands

### Initialize Terraform

```bash
terraform init
```

### Validate Configuration

```bash
terraform validate
```

### Preview Infrastructure

```bash
terraform plan
```

### Create Infrastructure

```bash
terraform apply --auto-approve
```

### Destroy Infrastructure

```bash
terraform destroy --auto-approve
```

---

## 📌 Outputs

After deployment:

- ALB DNS URL
- RDS Endpoint

---

## 🔐 Backend Configuration

Terraform remote state is stored in:

- S3 Bucket
- DynamoDB Table for state locking
