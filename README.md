# AWS Two-Tier WordPress Application with High Availability

## 📌 Project Overview
This project demonstrates how to deploy a **Highly Available Two-Tier WordPress Application** on AWS.

The architecture includes:
- Web Tier hosted on EC2 with Auto Scaling and Application Load Balancer
- Database Tier using Amazon RDS MySQL with Multi-AZ deployment

---

## 🏗 Architecture
Internet → ALB → Auto Scaling Group (EC2 in 2 AZs) → WordPress → RDS Multi-AZ MySQL

---

## 🧱 AWS Services Used
- Amazon VPC
- EC2
- Application Load Balancer (ALB)
- Auto Scaling Group (ASG)
- Amazon RDS (MySQL)
- Security Groups
- IAM (basic usage)

---

## 🚀 Implementation Steps

### Part 1: Two-Tier Architecture
1. Created VPC with public and private subnets
2. Launched EC2 and installed WordPress
3. Configured RDS MySQL in private subnet
4. Connected WordPress to RDS and verified application

### Part 2: High Availability
5. Created AMI, Launch Template, ASG, and ALB
6. Enabled RDS Multi-AZ and Read Replica
7. Verified failover and auto scaling

---

## 📂 Repository Structure
- `documentation/` → Full project report
- `architecture/` → Architecture diagram
- `screenshots/` → AWS console screenshots
- `commands/` → WordPress & Linux commands

---

## 🔐 Security Best Practices
- Security Groups for restricted access
- Private subnets for database
- IAM roles instead of access keys
- Backups and monitoring enabled

---

## ✅ Final Outcome
- Highly available WordPress application
- Fault-tolerant web and database layers
- Production-ready AWS architecture
