# AWS IAM Lab: Create an IAM User with Console and CLI Access

## 📌 Objective

This lab demonstrates how to create and manage **AWS IAM users** using both the **AWS Management Console** and **AWS CLI (CloudShell)** while enforcing the **principle of least privilege**.

By completing this lab, you will understand how IAM permissions work and how access is validated across AWS services.

---

## 🧠 Skills Demonstrated

* AWS Identity and Access Management (IAM)
* Least privilege access control
* AWS Management Console usage
* AWS CLI via CloudShell
* IAM policy attachment and validation

---

## 🛠 Tools & Services Used

* AWS IAM
* AWS S3
* AWS CloudShell
* AWS CLI

---

## 🏗 Architecture Overview

* S3 bucket created using root/lab account
* IAM users created using:

  * AWS Console
  * AWS CLI (CloudShell)
* IAM users granted **AmazonS3ReadOnlyAccess**
* Permissions validated via Console and CLI

---

## 🧪 Lab Tasks

### 1️⃣ Sign in to AWS Console

* Logged in using lab-provided IAM credentials
* Region set to **us-east-1**

---

### 2️⃣ Create an S3 Bucket

* Bucket name: `mys3bucketwhizlabs-test`
* Region: `us-east-1`
* Public access manually configured
* Bucket created successfully

---

### 3️⃣ Create IAM User (Console)

* IAM user created with console access
* Policy attached: `AmazonS3ReadOnlyAccess`
* Login tested using IAM user credentials

✅ S3 access allowed
❌ EC2 access denied

This confirms **least privilege enforcement**.

---

### 4️⃣ Create IAM User Using AWS CLI (CloudShell)

**Create IAM user**

```bash
aws iam create-user --user-name test-user-cli
```

**Create access keys**

```bash
aws iam create-access-key --user-name test-user-cli
```

**Attach S3 read-only policy**

```bash
aws iam attach-user-policy \
--policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess \
--user-name test-user-cli
```

---

### 5️⃣ Configure AWS CLI

```bash
aws configure
```

---

### 6️⃣ Validate Permissions Using CLI

**List S3 buckets**

```bash
aws s3 ls
```

✅ Access allowed

**Attempt EC2 access**

```bash
aws ec2 describe-instances
```

❌ Unauthorized operation

---

## 🔐 Security Outcome

* IAM users can only access permitted services
* Unauthorized actions are blocked
* Demonstrates correct IAM policy enforcement

---

## 📚 Key Takeaways

* IAM enables fine-grained access control
* Least privilege is critical for cloud security
* CloudShell simplifies CLI usage
* Console and CLI access serve different operational needs

---

## 🚀 Next Improvements

* Replace managed policy with custom IAM policy
* Add IAM group-based access
* Enable MFA for IAM users
* Log IAM activity using CloudTrail

---

## 👤 Author

**Suriya**
Cybersecurity | Cloud Security Enthusiast
