# 🛡️ Highly Available 3-Tier Web Application with Automated Scaling & Secure Networking on AWS

## 📌 Project Overview
This project demonstrates the architecture and deployment of a **production-grade, fault-tolerant 3-Tier Web Application (Apache, PHP, MySQL)** on **Amazon Web Services (AWS)**. Designed across **two Availability Zones (`us-east-1a` and `us-east-1b`)**, it enforces strict network isolation using public and private subnets, automated horizontal scaling with **Auto Scaling Groups (ASG)**, high database availability via **Multi-AZ Amazon RDS**, and encrypted user traffic using **Route 53 + AWS ACM**.

---

## 🏗️ 3-Tier Network & Traffic Architecture
```text
End Users (HTTPS / Port 443)
       │
       ▼
Amazon Route 53 Hosted Zone (Alias DNS) + AWS ACM (SSL/TLS Certificate)
       │
       ▼
Application Load Balancer (ALB) [Public Subnets: us-east-1a, us-east-1b | ALB-SG]
       │
       ▼ (Target Group Health Checks)
EC2 Auto Scaling Group (Ubuntu 22.04 | Apache + PHP | App-SG)
  ├── Automated Code Deployment via Git/GitHub
  ├── CPU-Based Scaling Policies + Amazon SNS Email Alerts
  └── Outbound Internet via NAT Gateways (for OS/Package Updates)
       │
       ▼ (Port 3306 Restricted Strictly to App-SG)
Multi-AZ Amazon RDS MySQL [Isolated DB Private Subnets: us-east-1a, us-east-1b | DB-SG]
  └── Automated Backups & Synchronous Standby Failover
```

---

## 🛠️ Tech Stack & Tools
* **Cloud & Networking:** AWS VPC, Subnets (Public, App Private, DB Private), Route Tables, Internet Gateway, NAT Gateways, Application Load Balancer (ALB), Route 53, AWS Certificate Manager (ACM)
* **Compute & Scaling:** AWS EC2 (Launch Templates), Auto Scaling Groups (ASG), Amazon SNS, AWS IAM
* **Database:** Amazon RDS for MySQL (Multi-AZ Deployment)
* **Application & SCM:** Ubuntu 22.04 LTS, Apache Web Server, PHP, MySQL, Git, GitHub

---

## ✨ Key Implementation Highlights
1. **Multi-AZ 3-Tier VPC Architecture:** Architected a custom VPC spanning two Availability Zones (`us-east-1a` and `us-east-1b`) segmented into **6 subnets** (2 Public, 2 Private App, 2 Private DB) with dedicated route tables and NAT Gateways to completely isolate application servers and databases from direct internet access.
2. **Automated Horizontal Scaling & Code Pull:** Configured EC2 Launch Templates and CPU-based Auto Scaling Groups paired with Amazon SNS notifications and an Application Load Balancer (ALB) for continuous health checks, pulling versioned PHP/Apache application code directly from GitHub via Git.
3. **Multi-AZ Database & Layered Security:** Deployed a **Multi-AZ Amazon RDS MySQL** instance in an isolated private subnet group for automated backups and zero-downtime failover, hardening Security Group rules so port `3306` accepts inbound traffic strictly from the application tier (`App-SG`).
4. **Encrypted Custom Domain Routing:** Configured Route 53 Hosted Zones, ACM DNS validation records, and ALB HTTPS (Port 443) listeners (with HTTP-to-HTTPS redirection) for secure, encrypted end-user traffic.

---

## 📂 Repository Structure
```text
├── app/                    # PHP & Apache web application source code
├── scripts/
│   └── bootstrap.sh        # EC2 Launch Template User Data script (Apache, PHP, Git clone)
├── architecture/
│   └── vpc-3tier-diagram.png # Network & subnet topology diagram
└── README.md               # Project documentation
```

---

## 👤 Author
**Rasikhuz Zaman**  
* **LinkedIn:** https://linkedin.com  
* **GitHub:** https://github.com
