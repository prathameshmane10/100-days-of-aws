# 🔐 Day 018 – Create Read-Only IAM Policy for EC2 Console Access

![AWS](https://img.shields.io/badge/AWS-IAM-FF9900?logo=amazonaws)
![Status](https://img.shields.io/badge/Status-Completed-success)
![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-blue)

## 📌 Objective

Create a custom IAM policy that provides read-only
access to the Amazon EC2 console without granting
permissions to modify or delete resources.

## 🛠️ Implementation

- Navigated to the AWS IAM dashboard.
- Selected Policies under Access management.
- Configured read-only permissions for Amazon EC2.
- Defined the required IAM policy configuration.
- Created and verified the IAM policy.
- Successfully completed the KodeKloud task.

## 📚 Key Learnings

- IAM policy creation and management.
- JSON-based permission policies.
- Read-only access control.
- AWS managed vs. customer managed policies.
- Principle of least privilege.
- Secure cloud resource access management.

## 📸 Screenshots

### Policy permissions

![IAM policy permissions](Screenshots/IAM_policy.png)

The policy editor shows a JSON statement allowing `ec2:Describe*` actions.

### Policy review

![IAM policy review](Screenshots/Policy_form_conf.png)

The review form shows the policy name `iampolicy_jim` before creation.

### Policy created

![IAM policy created](Screenshots/Policy_created.png)

The IAM Policies page confirms that the customer-managed `iampolicy_jim` policy was created.

### Task completed

![KodeKloud task completed](Screenshots/Task_completed.png)

The KodeKloud completion page confirms that the IAM policy challenge was completed successfully.

## 💻 Technologies Used

- AWS IAM
- Amazon EC2
- JSON
- AWS Management Console
- KodeKloud Engineer

## ✅ Task Status

Successfully Completed

---

☁️ Part of my **100 Days of AWS Challenge**.
