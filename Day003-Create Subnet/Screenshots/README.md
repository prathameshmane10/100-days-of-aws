# 🌐 Day 003 – Create an AWS VPC Subnet

![AWS](https://img.shields.io/badge/AWS-VPC-FF9900?logo=amazonaws)
![Status](https://img.shields.io/badge/Status-Completed-success)
![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-blue)

## 📌 Objective

Create a subnet within the default AWS VPC to support
network segmentation and the phased migration of the
Nautilus DevOps team's infrastructure.

## 📋 Task Requirements

| Parameter | Value |
|-----------|-------|
| AWS Service | Amazon VPC |
| Subnet Name | datacenter-subnet |
| VPC | Default VPC |
| IPv4 CIDR Block | 172.31.100.0/24 |
| Region | us-east-1 |

## 🛠️ Implementation

- Navigated to the AWS VPC dashboard.
- Selected the default VPC in the us-east-1 region.
- Created a subnet named `datacenter-subnet`.
- Configured the IPv4 CIDR block as `172.31.100.0/24`.
- Verified the subnet configuration.
- Successfully completed the KodeKloud task.

## 📚 Key Learnings

- AWS VPC and subnet fundamentals.
- IPv4 CIDR block configuration.
- Network segmentation in AWS.
- Subnets and Availability Zones.
- IP address allocation within a VPC.

## 📸 Screenshot

### Subnet configuration

![Subnet configuration](subnet-conf.png)

The subnet form shows `datacenter-subnet` configured in the default VPC with the IPv4 CIDR block `172.31.100.0/24`.

### Subnet created

![Subnet created](subnet-created.png)

The Amazon VPC console confirms that the `datacenter-subnet` subnet was created successfully and is available.

### Task completed

![KodeKloud task completed](Task-done.png)

The KodeKloud Engineer completion page verifies that the subnet-creation challenge was completed successfully.

## 💻 Technologies Used

- Amazon VPC
- AWS Networking
- AWS Management Console
- KodeKloud Engineer

## ✅ Task Status

Successfully Completed | 15 December 2026

---

☁️ Part of my **100 Days of AWS Challenge**.
