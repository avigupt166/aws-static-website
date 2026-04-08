
# AWS Static Website Hosting using Amazon S3

This project demonstrates how to host a static website using **Amazon S3**
with public access configuration in a restricted AWS lab environment.

---

## 📌 Project Overview

In this project, a static website was hosted on Amazon S3 by:
- creating an S3 bucket
- uploading website files
- enabling static website hosting
- configuring public access using ACLs

This project was completed using a **temporary AWS lab account**.

---

## 🛠 AWS Services Used

- Amazon S3
- AWS Management Console

---
## 🗂 Project Structure
aws-static-website/
├── index.html
├── README.md
└── screenshots/
    ├── static-hosting-enabled.png
    ├── index-file-uploaded.png
    ├── make-public-acl.png
    ├── make-public-success.png
    └── website-live.png


---

## 🚀 Step-by-Step Implementation

### 1️⃣ Create S3 Bucket
- Created a unique S3 bucket: my-static-website-avi123
- Selected region: **us-east-1**
- Disabled **Block all public access**
- Default encryption: **SSE-S3**

---

### 2️⃣ Upload Website Files
- Uploaded `index.html` file to the bucket
- Verified file presence in **Objects** tab

---

### 3️⃣ Enable Static Website Hosting
- Navigated to **Bucket → Properties**
- Enabled **Static website hosting**
- Hosting type: **Host a static website**
- Index document:

index.html
- Generated S3 website endpoint URL

---

### 4️⃣ Public Access Configuration (ACL Method)

> ⚠️ **Important Note**  
> In the AWS lab environment, **bucket policies were restricted**
> by Service Control Policies (SCPs).

Because of this limitation, **object-level ACLs** were used instead of
bucket policies.

Steps followed:
- Disabled **Block public access**
- Enabled **ACLs** from Object Ownership section
- Set Object Ownership to:
Bucket owner preferred
- Applied **public-read ACL** to `index.html` using:

Actions → Make public using ACL

---

### 5️⃣ Access Website
- Opened the website using the S3 static website endpoint:


http://my-static-website-avi123.s3-website-us-east-1.amazonaws.com

✅ Website successfully loaded in browser.

---

# ⚠️ Issues Faced

- Faced **403 AccessDenied** error after enabling static website hosting due to missing public read permissions.
- Unable to apply **bucket policy** because of Service Control Policy (SCP) restrictions in the AWS lab environment.
- The **Make public using ACL** option was initially disabled due to Object Ownership settings.
- Resolved all issues by enabling ACLs and applying object-level public read access.


## 📸 Screenshots

### 1. Static Website Hosting Enabled
Screenshots/static-hosting-enabled.png

### 2. index.html Uploaded
Screenshots/index-file-uploaded.png

### 3. Public Access Enabled (ACL Method)
Screenshots/make-public-acl.png

### 4. Public Access Success Confirmation
Screenshots/make-public-success.png

### 5. Website Live Output
Screenshots/website-live.png


---

## ⚠️ Lab Environment Note

This project was implemented in a **temporary AWS lab environment**.
Due to **Service Control Policy (SCP)** restrictions:
- Bucket policies could not be saved
- Access Analyzer validation was blocked
- Object-level ACLs were used as an alternative

This approach is commonly required in training and sandbox environments.

---

## ✅ Key Learnings

- Hosting static websites using Amazon S3
- Difference between Bucket Policies and ACLs
- Understanding Block Public Access
- Object Ownership and ACL behavior
- Handling SCP restrictions in AWS organizations

---

## 👤 Author

**Avinash Gupta**
