# 📸 Day 015 – Create Volume Snapshot

![AWS](https://img.shields.io/badge/AWS-EBS-FF9900?logo=amazonaws)
![Status](https://img.shields.io/badge/Status-Completed-success)
![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-blue)

## 📌 Objective

Create a snapshot of an Amazon EBS volume to enable
data backup, recovery, and disaster recovery management.

## 🛠️ Implementation

- Navigated to the Amazon EC2 dashboard.
- Selected Volumes under Elastic Block Store.
- Selected the required EBS volume.
- Created a snapshot with the required configuration.
- Verified that the snapshot status was Completed.
- Successfully completed the KodeKloud task.

## 📚 Key Learnings

- Amazon EBS snapshot fundamentals.
- Incremental backups and point-in-time recovery.
- Restoring EBS volumes from snapshots.
- Backup and disaster recovery strategies.
- Snapshot lifecycle management.

## 📸 Screenshots

### Source EBS volume

![Source EBS volume](Screenshots/Current_volume.png)

The EC2 Volumes page shows the available 5 GiB `nautilus-vol` volume selected for the snapshot.

### Snapshot configuration

![Snapshot configuration](Screenshots/Snapshot_conf.png)

The snapshot form shows the description and the `nautilus-vol-ss` name tag before creation.

### Snapshot created

![Completed volume snapshot](Screenshots/Snapshot_created.png)

The Snapshots page shows `nautilus-vol-ss` with 100% progress and a **Completed** status.

### Task completed

![KodeKloud task completed](Screenshots/Task%20Done.png)

The KodeKloud completion page confirms that the volume snapshot challenge was completed successfully.

## 💻 Technologies Used

- Amazon EC2
- Amazon EBS
- AWS Management Console
- KodeKloud Engineer

## ✅ Task Status

Successfully Completed

---

☁️ Part of my **100 Days of AWS Challenge**.
