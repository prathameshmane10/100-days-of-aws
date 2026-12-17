# 💾 Day 005 – Create an EBS GP3 Volume

![AWS](https://img.shields.io/badge/AWS-EBS-FF9900?logo=amazonaws)
![Status](https://img.shields.io/badge/Status-Completed-success)
![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-blue)

## 📌 Objective

Create an Amazon EBS General Purpose SSD (gp3) volume
to support scalable and reliable block storage for
AWS cloud infrastructure.

## 🛠️ Implementation

- Navigated to the Amazon EC2 dashboard.
- Selected Volumes under Elastic Block Store.
- Configured the volume type as `gp3`.
- Configured the required size and Availability Zone.
- Created and verified the EBS volume.
- Successfully completed the KodeKloud task.

## 📚 Key Learnings

- Amazon EBS block storage fundamentals.
- GP3 SSD volume characteristics.
- EBS volume types and Availability Zones.
- IOPS and throughput configuration.
- Persistent storage for EC2 instances.

## 📸 Screenshot

### GP3 volume configuration

![GP3 volume configuration](Screenshots/volume_configuration.png)

The volume form shows a 2 GiB General Purpose SSD (`gp3`) volume configured with 3,000 IOPS and 125 MiB/s throughput.

### Volume created

![GP3 volume created](Screenshots/volume_created.png)

The EC2 Volumes page confirms that the new 2 GiB `gp3` volume was created successfully in the selected Availability Zone.

### Task completed

![KodeKloud task completed](Screenshots/Task_Completed.png)

The KodeKloud Engineer completion page verifies that the GP3 volume-creation challenge was completed successfully.

## 💻 Technologies Used

- Amazon EC2
- Amazon EBS
- AWS Management Console
- KodeKloud Engineer

## ✅ Task Status

Successfully Completed | 17 December 2026

---

☁️ Part of my **100 Days of AWS Challenge**.
