# 🚀 AWS Three-Tier Architecture Deployment  
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

> 🏗️ Production-Style | ☁️ AWS | 🔐 Secure | 📈 Scalable | 🧠 DevOps Practice Project  

---

## 📌 📖 Project Overview

This project demonstrates a **Highly Available, Scalable, and Secure Three-Tier Web Application Architecture** deployed on Amazon Web Services (AWS).

The architecture follows real-world production best practices including:

✔️ Multi-AZ Deployment  
✔️ Auto Scaling  
✔️ Load Balancing  
✔️ Private & Public Subnet Segmentation  
✔️ Secure RDS Deployment  
✔️ SSL/TLS Configuration  
✔️ Bastion Host Access  

> ⚠️ Note: All AWS resources were deleted after successful implementation to prevent unnecessary billing. This repository contains architecture diagrams and implementation screenshots for documentation purposes.

---

# 🏗️ Architecture Design

                         🌍 User
                            │
                            ▼
        ┌──────────────────────────────────┐
        │        Amazon Route 53 (DNS)     │
        └──────────────────────────────────┘
                            │
                            ▼
        ┌──────────────────────────────────┐
        │  Application Load Balancer (ALB)│
        │      (Public Subnets - Multi AZ)│
        └──────────────────────────────────┘
                            │
                            ▼
        ┌──────────────────────────────────┐
        │   Frontend EC2 - Auto Scaling    │
        │      (Private Subnets - AZ1,2)   │
        └──────────────────────────────────┘
                            │
                            ▼
        ┌──────────────────────────────────┐
        │   Backend EC2 - Auto Scaling     │
        │      (Private Subnets - AZ1,2)   │
        └──────────────────────────────────┘
                            │
                            ▼
        ┌──────────────────────────────────┐
        │     Amazon RDS - MySQL (DB)      │
        │      (Private Subnets - Multi AZ)│
        └──────────────────────────────────┘


---

# 🧩 AWS Services Used

| Service | Purpose |
|----------|----------|
| 🌐 Amazon VPC | Custom isolated network |
| 🛣️ Subnets (Public/Private) | Network segmentation |
| 🌍 Internet Gateway | Public internet access |
| 🔁 NAT Gateway | Private subnet outbound internet |
| 🖥️ Amazon EC2 | Frontend & Backend servers |
| 📈 Auto Scaling Group | Dynamic instance scaling |
| ⚖️ Application Load Balancer | Traffic distribution |
| 🗄️ Amazon RDS (MySQL) | Managed database |
| 🌎 Route 53 | DNS management |
| 🔐 AWS Certificate Manager | SSL Certificate |
| 👁️ CloudWatch | Monitoring |
| 🛡️ Security Groups | Access control |
| 🧱 Bastion Host | Secure private access |

---

# 🔄 Application Traffic Flow

| Step | Description |
|------|-------------|
| 1️⃣ | User request hits Route 53 |
| 2️⃣ | Route 53 routes traffic to ALB |
| 3️⃣ | ALB distributes traffic to Frontend |
| 4️⃣ | Frontend calls Backend API |
| 5️⃣ | Backend queries Amazon RDS |
| 6️⃣ | Response sent back securely via HTTPS |

---

# 🔐 Security Architecture

🛡️ Separate Security Groups per Tier  
🔒 RDS deployed in Private Subnet  
🚫 No Public Access to Database  
🔑 Bastion Host for Secure Access  
🔐 SSL Enabled via ACM  
🌐 Private Hosted Zone for RDS  

---

# 📈 High Availability & Scalability

| Feature | Implementation |
|----------|----------------|
| Multi-AZ Deployment | Yes |
| Auto Scaling | Enabled |
| Load Balancing | Across AZs |
| Private Subnet DB | Yes |
| Stateless Servers | Yes |


---

# 🧹 Resource Cleanup (Cost Optimization)

To avoid ongoing AWS charges, the following resources were removed after testing:

✔️ RDS Instance  
✔️ Auto Scaling Groups  
✔️ Launch Templates  
✔️ Load Balancers  
✔️ Target Groups  
✔️ Bastion Host  
✔️ NAT Gateway  
✔️ Elastic IP  
✔️ ACM Certificate  
✔️ Route 53 Hosted Zones  
✔️ Custom VPC  

💡 Demonstrates cost awareness and cloud responsibility.

---

# 🎯 Key Learning Outcomes

✨ Real-world VPC design  
✨ Private/Public subnet architecture  
✨ ALB & Target Group configuration  
✨ Auto Scaling configuration  
✨ RDS Multi-AZ deployment  
✨ SSL setup using ACM  
✨ DNS configuration using Route 53  
✨ Bastion host access pattern  
✨ Infrastructure cost management  

---

# 🚀 Future Enhancements

🔧 Rebuild using Terraform (Infrastructure as Code)  
🐳 Containerize using Docker  
🔄 CI/CD integration  
📊 Monitoring & Alert automation  

---

