# 🌐 Day 010 – Attach Elastic IP to EC2 Instance

![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonaws)
![Status](https://img.shields.io/badge/Status-Completed-success)
![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-blue)

## 📌 Objective

Associate an Elastic IP address with an Amazon EC2
instance to provide a persistent public IPv4 address
and ensure consistent network accessibility.

## 🛠️ Implementation

- Navigated to the Amazon EC2 dashboard.
- Selected Elastic IPs under Network & Security.
- Allocated an Elastic IP address.
- Associated the Elastic IP with the required EC2 instance.
- Verified the Elastic IP association.
- Successfully completed the KodeKloud task.

## 📚 Key Learnings

- Elastic IP address allocation and association.
- Static vs. dynamic public IP addresses.
- EC2 public network connectivity.
- Elastic IP management and pricing considerations.
- Persistent IP addressing for cloud applications.

## 📸 Screenshot

### Initial instance status

![Initial instance status](Screenshots/Ec2_instance.png)

The EC2 Instances page shows the `nautilus-ec2` instance running before an Elastic IP address is associated.

### Elastic IP association configuration

![Elastic IP association configuration](Screenshots/Allocate_elastic_IP_configuration.png)

The association form shows Elastic IP `50.16.39.237` configured for the selected EC2 instance and its private IP address.

### Elastic IP allocated

![Elastic IP allocated](Screenshots/Elastic_IP_allocated.png)

The Elastic IP addresses page confirms that public IPv4 address `50.16.39.237` was allocated successfully.

### Elastic IP associated

![Elastic IP associated](Screenshots/Elastic_IP_associated.png)

The EC2 Instances page confirms that the Elastic IP address is associated with the running `nautilus-ec2` instance.

### Task completed

![KodeKloud task completed](Screenshots/Task_done.png)

The KodeKloud Engineer completion page verifies that the Elastic IP association challenge was completed successfully.

## 💻 Technologies Used

- Amazon EC2
- Amazon VPC
- AWS Management Console
- KodeKloud Engineer

## ✅ Task Status

Successfully Completed

---

☁️ Part of my **100 Days of AWS Challenge**.
