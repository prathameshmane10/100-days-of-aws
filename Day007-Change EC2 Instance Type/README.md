# 🔄 Day 007 – Change EC2 Instance Type

![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonaws)
![Status](https://img.shields.io/badge/Status-Completed-success)
![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-blue)

## 📌 Objective

Modify an existing Amazon EC2 instance type to meet
changing compute and performance requirements.

## 🛠️ Implementation

- Navigated to the Amazon EC2 dashboard.
- Selected the required EC2 instance.
- Stopped the instance.
- Changed the instance type as required.
- Restarted the EC2 instance.
- Verified the updated instance configuration.
- Successfully completed the KodeKloud task.

## 📚 Key Learnings

- EC2 instance type modification.
- Vertical scaling in AWS.
- EC2 instance lifecycle management.
- Compute resource optimization.
- Performance and cost optimization.

## 📸 Screenshot

### Initial instance status

![Initial instance status](Screenshots/Current_instance_status.png)

The EC2 console shows the `nautilus-ec2` instance running with the original `t3.micro` instance type.

### Instance stopped

![Instance stopping](Screenshots/Instance_stopped.png)

The EC2 console confirms that the stop operation was initiated so the instance type could be changed.

### Change-instance-type action

![Change instance type action](Screenshots/Select_change_instance_type_option.png)

The Actions menu shows the **Change instance type** option selected for the stopped instance.

### New instance type selected

![New instance type selected](Screenshots/Select_new_instance_type.png)

The change form shows the instance type being updated from `t3.micro` to `t3.nano`.

### Updated instance verified

![Updated instance type verified](Screenshots/changed_instance_type.png)

The EC2 Instances page confirms that `nautilus-ec2` is running with the new `t3.nano` instance type.

### Task completed

![KodeKloud task completed](Screenshots/Task_completed.png)

The KodeKloud Engineer completion page verifies that the EC2 instance-type change challenge was completed successfully.

## 💻 Technologies Used

- Amazon EC2
- AWS Management Console
- KodeKloud Engineer

## ✅ Task Status

Successfully Completed

---

☁️ Part of my **100 Days of AWS Challenge**.
