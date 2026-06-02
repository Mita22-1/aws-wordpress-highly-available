# ☁️ Highly Available WordPress Deployment on AWS

**SIT706 Cloud Computing — Deakin University**
**Student:** Mitali Kaur | s224582251
**Grade:** Pass (6.1P) ✅

---

## 📌 Project Overview

This project deploys a **production-grade, highly available WordPress application** on AWS using industry best practices. The architecture spans two phases:

- **Phase 1** — Manual deployment via AWS Console: custom VPC, Multi-AZ RDS MySQL, Application Load Balancer, Auto Scaling Group, and S3 storage.
- **Phase 2** — Infrastructure-as-Code (IaC) using AWS CloudFormation with two parameterised YAML stacks deployed via a CodePipeline CI/CD pipeline.

The application is verified and accessible via ALB DNS, confirming full end-to-end functionality.

---

## 🏗️ Architecture

### Phase 1 — Multi-AZ AWS Architecture

```
AWS Cloud — us-east-1 (VPC: 192.168.0.0/16)
┌─────────────────────────────────────────────────────┐
│  Public Subnet 1 (us-east-1a) 192.168.0.0/24       │
│  NAT Gateway | ALB Node                             │
│                                                     │
│  Public Subnet 2 (us-east-1b) 192.168.1.0/24       │
│  AMI Server | ALB Node                             │
│                                                     │
│  Private Subnet 1 (us-east-1a) 192.168.2.0/24      │
│  Web Server (ASG) | RDS Primary                    │
│                                                     │
│  Private Subnet 2 (us-east-1b) 192.168.3.0/24      │
│  Web Server (ASG) | RDS Replica                    │
└─────────────────────────────────────────────────────┘
         Internet → ALB → EC2 (ASG) → RDS
```

### Phase 2 — CloudFormation IaC Data Flow

```
Users → Route 53 (Latency Routing) → CloudFront (450+ Edge Locations)
                        ↓
          Application Load Balancer (HTTPS - ACM TLS)
                        ↓
         ECS Fargate (Auto Scaling - Private Subnets, Multi-AZ)
          ↙                  ↓                    ↘
   DynamoDB            ElastiCache Redis       S3 + CloudFront
   Shopping Cart       Session Data            Static Assets
   Streams → Lambda    Sub-ms Access           Global Cache
                        ↓
         Lambda → SNS → SQS → (Inventory | Payment | Notifications)
         KMS (Encryption at Rest) | ACM (TLS) | Secrets Manager
```

---

## 🛠️ Technologies Used

| Category | Technology |
|---|---|
| Cloud Provider | Amazon Web Services (AWS) |
| Networking | VPC, Subnets, IGW, NAT Gateway, Route Tables |
| Compute | EC2 (t2.micro, Amazon Linux 2), Auto Scaling Group |
| Load Balancing | Application Load Balancer (ALB) |
| Database | RDS MySQL 8.0, Multi-AZ, Read Replica |
| Storage | S3 |
| IaC | AWS CloudFormation (YAML) |
| CI/CD | AWS CodePipeline, CodeCommit, CodeBuild |
| Security | IAM, Security Groups (least-privilege) |
| Proposed (Phase 2) | ECS Fargate, DynamoDB, ElastiCache Redis, CloudFront, Lambda, SNS, SQS, KMS, Secrets Manager |

---

## 📁 Repository Structure

```
├── wordpress-network.yaml   # CloudFormation Stack 1 — VPC, Subnets, IGW, NAT, Route Tables
├── wordpress-app.yaml       # CloudFormation Stack 2 — RDS, ALB, EC2, ASG, Security Groups
└── README.md
```

---

## 🚀 Deployment Guide

### Prerequisites
- AWS CLI configured with appropriate permissions
- AWS Academy account or standard AWS account

### Step 1 — Deploy Network Stack
```bash
aws cloudformation create-stack \
  --stack-name wordpress-network \
  --template-body file://wordpress-network.yaml \
  --region us-east-1
```

### Step 2 — Deploy Application Stack
```bash
aws cloudformation create-stack \
  --stack-name wordpress-app \
  --template-body file://wordpress-app.yaml \
  --parameters ParameterKey=NetworkStackName,ParameterValue=wordpress-network \
               ParameterKey=DBPassword,ParameterValue=<your-secure-password> \
  --capabilities CAPABILITY_IAM \
  --region us-east-1
```

### Step 3 — Access WordPress
Once deployed, retrieve the ALB DNS from CloudFormation Outputs and open it in your browser.

---

## ✅ Phase 1 — Implementation Summary

| Component | Configuration |
|---|---|
| VPC & Network | WordPress-VPC (192.168.0.0/16), 4 subnets across us-east-1a/1b, IGW, NAT Gateway |
| Security Groups | SG-ALB (HTTP/HTTPS), SG-WebServer (from ALB only), SG-RDS (MySQL 3306 from WebServer only) |
| RDS MySQL 8.0 | Multi-AZ enabled, no public access, Read Replica in us-east-1b |
| S3 Bucket | Public access disabled |
| ALB | Internet-facing, HTTP:80, wordpress-targets target group |
| EC2 / WordPress | t2.micro, Amazon Linux 2, Apache + PHP 7.4 + WordPress |
| Auto Scaling Group | Desired 2, Min 1, Max 4 — Target Tracking at 50% CPU, 300s warmup |

---

## 📋 Phase 2 — Business Requirements & CloudFormation Solutions

| # | Requirement | AWS Solution |
|---|---|---|
| R1 | Exponential Scalability | Auto Scaling Group with Target Tracking |
| R2 | Low Latency + Session Persistence | ElastiCache Redis (Multi-AZ) |
| R3 | Serverless / Event-Driven | Lambda + DynamoDB Streams + SNS + SQS |
| R4 | Managed Services | ECS Fargate |
| R5 | Cost-Efficient Database | DynamoDB (PAY_PER_REQUEST) |
| R6 | Encryption In Transit + At Rest | KMS + ACM + Secrets Manager |
| R7 | Global Performance | CloudFront + Route 53 Latency Routing |
| R8 | RPO 15min / RTO 1hr | DynamoDB Global Tables + RDS Multi-AZ Backups |

---

## 💡 Key Learnings & Challenges

**What Worked Well:**
- Layered defence-in-depth security across three tiers (ALB → WebServer → RDS)
- RDS Multi-AZ achieved ~1–2 min RTO and near-zero RPO
- ASG with ELB health checks provided automatic self-healing
- WordPress fully accessible and verified via ALB DNS

**Challenges:**
- S3 media offload plugins incompatible with AWS Academy temporary IAM credentials (ASIA... session tokens) — documented and confirmed as a known Academy limitation by the unit lecturer
- Multi-instance WordPress file sync would require Amazon EFS in production

---

## 🎥 Presentation

Watch the full project walkthrough including live ALB DNS demo:
**[YouTube Presentation →](https://youtu.be/93nBj2qp4Rw)**

---

## 📚 References

- [NIST Definition of Cloud Computing — SP 800-145](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-145.pdf)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [Amazon RDS Multi-AZ Deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)
- [AWS CloudFormation User Guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/)
- [Target Tracking Scaling Policies](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-target-tracking.html)

---

*Deakin University — School of Information Technology | SIT706 Cloud Computing*
