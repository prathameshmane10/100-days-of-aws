# 📦 Day 013 – Create AMI from EC2 Instance

![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonaws)
![Status](https://img.shields.io/badge/Status-Completed-success)
![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-blue)

## 📌 Objective

Create an Amazon Machine Image (AMI) from an existing
EC2 instance to enable reusable server configurations,
backup, and consistent infrastructure deployment.

## 🛠️ Implementation

- Navigated to the Amazon EC2 dashboard.
- Selected the required EC2 instance.
- Selected Actions → Image and templates → Create image.
- Configured the required AMI details.
- Created the Amazon Machine Image.
- Verified that the AMI status was Available.
- Successfully completed the KodeKloud task.

## 📚 Key Learnings

- Amazon Machine Image (AMI) fundamentals.
- Creating custom AMIs from EC2 instances.
- Relationship between AMIs and EBS snapshots.
- Server cloning and reusable configurations.
- Infrastructure recovery and deployment consistency.

## 📸 Screenshots

### Source EC2 instance

![Source EC2 instance](Screenshots/Ec2_instance.png)

The EC2 console shows the running `nautilus-ec2` instance selected as the source for the AMI.

### Create image action

![Create image action](Screenshots/Create_image_setting_option.png)

The Actions menu shows the **Create image** option under **Image and templates**.

### AMI created

![Created AMI](Screenshots/Image_created.png)

The AMIs page lists the created `nautilus-ec2-ami` image and its details.

### Task completed

![KodeKloud task completed](Screenshots/Task_completed.png)

The KodeKloud completion page confirms that the AMI creation challenge was completed successfully.

## 💻 Technologies Used

- Amazon EC2
- Amazon Machine Image (AMI)
- Amazon EBS
- AWS Management Console
- KodeKloud Engineer

## ✅ Task Status

Successfully Completed

---

☁️ Part of my **100 Days of AWS Challenge**.
