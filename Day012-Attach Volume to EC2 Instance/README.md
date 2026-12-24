# Day 012 – Attach Volume to EC2 Instance

![AWS](https://img.shields.io/badge/AWS-EBS-FF9900?logo=amazonaws)
![Status](https://img.shields.io/badge/Status-Completed-success)
![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-blue)

## Objective

Attach an Amazon EBS volume to an existing EC2 instance
to provide additional persistent block storage.

## Implementation

- Navigated to the Amazon EC2 dashboard.
- Selected Volumes under Elastic Block Store.
- Selected the required EBS volume.
- Attached the volume to the target EC2 instance.
- Verified the attachment and volume status.
- Successfully completed the KodeKloud task.

## Key Learnings

- Amazon EBS volume attachment and detachment.
- Persistent block storage management.
- Availability Zone requirements for volume attachment.
- EBS volume lifecycle and device mapping.
- Difference between attaching and mounting a volume.

## Screenshots

### Target EC2 instance

![Running EC2 instance](Screenshots/current_instance_status.png)

The EC2 console shows the running `datacenter-ec2` instance selected for the volume attachment.

### Available EBS volume

![Available EBS volume](Screenshots/volume.png)

The Volumes page shows the available 5 GiB `datacenter-volume` in the same Availability Zone as the instance.

### Attachment configuration

![EBS volume attachment configuration](Screenshots/attach_volume_conf.png)

The attachment form selects `datacenter-ec2` and the device name `/dev/sdb` for the volume.

### Volume attached

![EBS volume attached](Screenshots/Volume_attached.png)

The instance storage details show the 5 GiB volume attached and in use as `/dev/sdb`.

### Task completed

![KodeKloud task completed](Screenshots/Task_completed.png)

The KodeKloud completion page confirms that the volume attachment challenge was completed successfully.

## Technologies Used

- Amazon EC2
- Amazon EBS
- AWS Management Console
- KodeKloud Engineer

## Task Status

Successfully Completed

---

Part of my **100 Days of AWS Challenge**.
