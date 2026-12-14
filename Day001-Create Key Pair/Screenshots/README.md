# Day 001 – Create an EC2 Key Pair

![AWS](https://img.shields.io/badge/AWS-EC2-FF9900)
![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-green)

## Project Overview

As part of the 100 Days of AWS challenge on KodeKloud
Engineer, I created an Amazon EC2 key pair to support
the phased migration of the Nautilus DevOps team's
infrastructure to AWS.

The objective was to understand how EC2 key pairs are
created and used for secure, key-based authentication
to EC2 instances.

## Task Requirements

| Parameter | Value |
| --- | --- |
| AWS Service | Amazon EC2 |
| Resource | Key Pair |
| Key Pair Name | datacenter-kp |
| Key Pair Type | RSA |
| AWS Region | us-east-1 (N. Virginia) |
| Platform | KodeKloud Engineer |
| Date | 13 December 2026 |

## Implementation Steps

1. Logged in to the AWS Management Console using
   the KodeKloud lab account.
2. Selected the US East (N. Virginia) region.
3. Navigated to the Amazon EC2 dashboard.
4. Selected Key Pairs under Network & Security.
5. Clicked on Create key pair.
6. Entered `datacenter-kp` as the key pair name.
7. Selected RSA as the key pair type.
8. Clicked Create key pair.
9. Verified the newly created key pair in the
   EC2 console.

## Verification

The AWS Management Console displayed the message:

"Successfully created key pair"

The resource list confirmed the required key pair
name, key type and AWS region.

## Screenshot

![EC2 Key Pair Created](key-pair-created.png)

The EC2 Key Pairs page confirms that the `datacenter-kp` RSA key pair was created successfully in the US East (N. Virginia) region.

## Key Learnings

- Understood the purpose of EC2 key pairs.
- Learned how to create an RSA key pair using
  the AWS Management Console.
- Understood public and private key authentication.
- Learned that EC2 key pairs are regional resources.
- Understood the importance of securely storing
  private keys.

## Real-World Use Case

In cloud infrastructure, EC2 key pairs can be used
for secure SSH authentication to Linux EC2 instances.

Cloud and DevOps engineers use key-based authentication
to manage servers, deploy applications, perform
maintenance, and troubleshoot infrastructure.

## Tools and Technologies

- Amazon Web Services (AWS)
- Amazon EC2
- AWS Management Console
- RSA Cryptography
- KodeKloud Engineer
- Git and GitHub

## Task Status

- [x] EC2 key pair created successfully.
- [x] Resource verified in AWS Console.
- [ ] KodeKloud task validation.

---

Part of my **100 Days of AWS** hands-on cloud
engineering challenge.
