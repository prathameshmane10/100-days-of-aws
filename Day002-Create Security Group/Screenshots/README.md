# 🔐 Day 002 – Create an AWS Security Group

![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonaws)
![Status](https://img.shields.io/badge/Status-Completed-success)
![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-blue)

## 📌 Objective

Create an AWS Security Group to manage network access
and strengthen the security of cloud infrastructure.

## 🛠️ Implementation

- Navigated to the Amazon EC2 dashboard.
- Created a Security Group within the VPC.
- Configured the required inbound traffic rules.
- Verified the Security Group configuration.
- Successfully completed the KodeKloud task.

## 📚 Key Learnings

- AWS Security Groups and their functionality.
- Inbound and outbound traffic rules.
- SSH (Port 22) and HTTP (Port 80).
- Stateful firewall concepts.
- Network security and access control.

## 📸 Screenshot

### Security group configuration

![Security group configuration](Security_group_conf.png)

The configuration form shows the `datacenter-sg` security group in the selected VPC with public HTTP (port 80) and SSH (port 22) inbound rules.

### Security group created

![Security group created](Security_group_created.png)

The VPC console confirms that `datacenter-sg` was created successfully and lists its two inbound rules: SSH and HTTP.

### Task completed

![KodeKloud task completed](Task_completed.png)

The KodeKloud Engineer completion page verifies that the security-group challenge was completed successfully.

## 💻 Technologies Used

- Amazon EC2
- Amazon VPC
- AWS Management Console
- KodeKloud Engineer

## ✅ Task Status

Successfully Completed | 14 December 2026

---

☁️ Part of my **100 Days of AWS Challenge**.
