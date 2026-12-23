# 🔌 Day 011 – Attach Elastic Network Interface to EC2 Instance

![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonaws)
![Status](https://img.shields.io/badge/Status-Completed-success)
![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-blue)

## 📌 Objective

Attach an Elastic Network Interface (ENI) to an Amazon
EC2 instance to provide additional network connectivity.

## 🛠️ Implementation

- Navigated to the Amazon EC2 dashboard.
- Selected Network Interfaces under Network & Security.
- Selected the required Elastic Network Interface.
- Attached the ENI to the target EC2 instance.
- Verified the network interface attachment.
- Successfully completed the KodeKloud task.

## 📚 Key Learnings

- Elastic Network Interface (ENI) fundamentals.
- Primary and secondary network interfaces.
- Private IP addressing and security groups.
- ENI attachment and detachment.
- Availability Zone requirements for ENI attachment.

## 📸 Screenshot

### Target EC2 instance

![Target EC2 instance](Screenshots/Current_ec2_instance.png)

The EC2 Instances page shows the running `devops-ec2` instance selected as the target for the additional network interface.

### Network interface selected

![Network interface selected](Screenshots/Network_interface.png)

The Network Interfaces page shows the available `devops-eni` Elastic Network Interface selected for attachment.

### Network interface attachment configuration

![Network interface attachment configuration](Screenshots/Attach_ANI_conf.png)

The attachment dialog shows the selected `devops-eni` interface and the target EC2 instance before attachment.

### Network interface attached

![Network interface attached](Screenshots/Attched_Network_interface.png)

The EC2 instance details show the attached network interface in the Network Interfaces section.

### Task completed

![KodeKloud task completed](Screenshots/Task_completed.png)

The KodeKloud Engineer completion page verifies that the Elastic Network Interface attachment challenge was completed successfully.

## 💻 Technologies Used

- Amazon EC2
- Amazon VPC
- Elastic Network Interface (ENI)
- AWS Management Console
- KodeKloud Engineer

## ✅ Task Status

Successfully Completed

---

☁️ Part of my **100 Days of AWS Challenge**.
