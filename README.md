# AWS S3 Bucket Management Project

## 📌 Overview

This project demonstrates the creation, configuration, and cleanup of an Amazon S3 bucket using AWS best practices. It covers secure storage setup, lifecycle management, and access control.

---

## 📑 Table of Contents

- [📌 Overview](#-overview)
- [🏗️ Architecture](#️-architecture)
- [🚀 Objectives](#-objectives)
- [📋 Prerequisites](#-prerequisites)
- [🛠️ Steps Performed](#️-steps-performed)
  - [1. Create S3 Bucket](#1-create-s3-bucket)
  - [2. Enforce Object Ownership](#2-enforce-object-ownership)
  - [3. Configure Security Settings](#3-configure-security-settings)
  - [4. Create Lifecycle Policy](#4-create-lifecycle-policy)
  - [5. Configure Bucket Policy](#5-configure-bucket-policy)
  - [6. Delete Lifecycle Policy](#6-delete-lifecycle-policy)
  - [7. Cleanup (Resource Deletion)](#7-cleanup-resource-deletion)
- [🔐 Key Concepts Learned](#-key-concepts-learned)
- [💡 Outcome](#-outcome)
- [📚 Tools Used](#-tools-used)
- [🧠 Author](#-author)

---

## 🏗️ Architecture

This project follows a simple secure S3 architecture:

* **User Interaction:** Interacts with AWS S3 via AWS Console or CLI.
* **Bucket Configuration:**
    * Block Public Access enabled.
    * Server-side encryption (SSE-S3).
    * Bucket owner enforced (ACLs disabled).
* **Automation:** Lifecycle policy automates object deletion after 30 days.

```
User → AWS CLI / Console → S3 Bucket → Lifecycle Rule → Auto Deletion
```

---

## 🚀 Objectives

* Create an S3 bucket with secure configurations
* Enforce bucket ownership (disable ACLs)
* Implement lifecycle policies for cost optimization
* Configure and remove bucket policies
* Perform full cleanup of resources

---

## 📋 Prerequisites

Before starting, ensure you have:
* An **AWS Account**
* **IAM User** with `AmazonS3FullAccess` permissions
* (Optional) **AWS CLI** installed and configured for command-line steps

---

## 🛠️ Steps Performed

### 1. Create S3 Bucket
* **Console:** Created a bucket with a globally unique name: `my-devops-bucket-00001` in `us-east-1`.
* **CLI Command:**
  ```bash
  aws s3api create-bucket --bucket my-devops-bucket-00001 --region us-east-1
  ```

### 2. Enforce Object Ownership
* **Console:** Disabled ACLs (**Bucket owner enforced**).
* **CLI Command:**
  ```bash
  aws s3api put-bucket-ownership-controls --bucket my-devops-bucket-00001 --ownership-controls="Rules=[{ObjectOwnership=BucketOwnerEnforced}]"
  ```
![Object Ownership](images/s3bucket-object-ownership.png)

### 3. Configure Security Settings
* **Public Access:** Enabled **Block all public access**.
* **Encryption:** Enabled default encryption (**SSE-S3**).
* **CLI Command (Security):**
  ```bash
  aws s3api put-public-access-block --bucket my-devops-bucket-00001 --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"
  ```
* **CLI Command (Encryption):**
  ```bash
  aws s3api put-bucket-encryption --bucket my-devops-bucket-00001 --server-side-encryption-configuration '{"Rules": [{"ApplyServerSideEncryptionByDefault": {"SSEAlgorithm": "AES256"}}]}'
  ```

### 4. Create Lifecycle Policy
* **Rule Name:** `delete-old-files`
* **Configuration:** Automatically delete objects after **30 days**.
* **CLI Command:**
  ```bash
  aws s3api put-bucket-lifecycle-configuration --bucket my-devops-bucket-00001 --lifecycle-configuration '{"Rules": [{"ID": "delete-old-files", "Status": "Enabled", "Prefix": "", "Expiration": {"Days": 30}}]}'
  ```

### 5. Configure Bucket Policy
* **Action:** Added a bucket policy for granular access control testing.
* **Purpose:** Demonstrated how policies control access instead of legacy ACLs.

### 6. Delete Lifecycle Policy
* **Action:** Removed lifecycle rule to verify cleanup procedures.
* **CLI Command:**
  ```bash
  aws s3api delete-bucket-lifecycle --bucket my-devops-bucket-00001
  ```

### 7. Cleanup (Resource Deletion)
* **Action:** Deleted all objects, removed policies, and finally deleted the bucket.
* **CLI Commands:**
  ```bash
  # Empty bucket
  aws s3 rm s3://my-devops-bucket-00001 --recursive
  # Delete bucket
  aws s3api delete-bucket --bucket my-devops-bucket-00001
  ```

---

## 🔐 Key Concepts Learned

### ✅ ACLs vs Policies
* ACLs are **legacy**; modern AWS uses **IAM and Bucket Policies**.
* **Best practice:** Disable ACLs and use policy-based access control for consistency.

### ✅ Security & Optimization
* **Block Public Access:** A critical first line of defense for data privacy.
* **Lifecycle Policies:** Essential for cost optimization and automated data retention.

---

## 💡 Outcome
Successfully implemented a secure and cost-optimized S3 bucket following AWS best practices, including proper access control and lifecycle management.

---

## 📚 Tools Used
* **AWS S3**
* **AWS Management Console**
* **AWS CLI**

---

## 🧠 Author
**Gideon Owadara**
Aspiring DevOps Engineer | Cloud | Linux | Security
