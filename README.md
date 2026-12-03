<div align="center">

# ☁️ AWS Static Website Hosting

**Hosting a static website on Amazon S3 with public access and a bucket policy**

![AWS](https://img.shields.io/badge/AWS-S3-orange?logo=amazons3&logoColor=white)
![Region](https://img.shields.io/badge/Region-ap--south--1%20(Mumbai)-blue)
![HTML5](https://img.shields.io/badge/HTML5-Static%20Site-E34F26?logo=html5&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

</div>

---

## 👤 Intern Details

| Field | Details |
|-------|---------|
| **Intern ID** | CIS259 |
| **Full Name** | Dharm Mavani |
| **No. of Weeks** | 1 |
| **Project Name** | AWS Static Website Hosting |
| **Project Scope** | Host a static HTML website on Amazon S3 in the Asia Pacific (Mumbai) region, enable S3 static website hosting, and make the site publicly readable using a bucket policy. |
| **Internship** | Cloud Computing Internship, CodTech IT Solutions |

---

## 📌 Table of Contents
1. [Project Overview](#-project-overview)
2. [Objectives](#-objectives)
3. [Architecture](#-architecture)
4. [Technologies Used](#-technologies-used)
5. [Project Structure](#-project-structure)
6. [Source Code](#-source-code)
7. [Step-by-Step Implementation](#-step-by-step-implementation)
8. [Screenshots](#-screenshots)
9. [Testing and Verification](#-testing-and-verification)
10. [Troubleshooting](#-troubleshooting)
11. [Security Considerations](#-security-considerations)
12. [Cleanup](#-cleanup)
13. [Key Learnings](#-key-learnings)
14. [Conclusion](#-conclusion)

---

## 📖 Project Overview
This project demonstrates how to host a **static website** on **Amazon S3** without managing any server. The site consists of an `index.html` home page and an `error.html` page. S3 static website hosting is enabled on the bucket, and a **bucket policy** grants public read access so anyone on the internet can open the site through the S3 website endpoint.

## 🎯 Objectives
- Create an S3 bucket in the `ap-south-1` (Mumbai) region.
- Upload website files to the bucket.
- Enable static website hosting with an index and error document.
- Allow public read access using a bucket policy.
- Verify the website is live in a browser.

## 🏗️ Architecture

```
   User (Browser)
        │  HTTP request
        ▼
 S3 Website Endpoint
 http://dharm-mavani-static-site-2026.s3-website.ap-south-1.amazonaws.com
        │
        ▼
 S3 Bucket: dharm-mavani-static-site-2026
   ├── index.html   (home page)
   └── error.html   (404 page)
        ▲
        │ allowed by
 Bucket Policy (public s3:GetObject)
```

## 🛠️ Technologies Used
- **Amazon S3** (storage and static website hosting)
- **AWS Management Console**
- **HTML5**
- **JSON** (bucket policy)

## 📂 Project Structure

```
aws-static-website-hosting/
├── README.md
├── source-code/
│   ├── index.html
│   └── error.html
├── screenshots/
│   ├── 01-bucket-created.png
│   ├── 02-files-uploaded.png
│   ├── 03-static-website-hosting-enabled.png
│   ├── 04-bucket-policy.png
│   └── 05-live-website.png
└── documentation/
    └── bucket-policy.json
```

## 💻 Source Code

### `source-code/index.html`
```html
<!DOCTYPE html>
<html>
<head>
  <title>My AWS Website</title>
</head>
<body>
  <!-- This is my first website hosted on AWS S3 -->
  <h1>Hello! Welcome to my AWS S3 Website</h1>
  <p>Made by Dharm Mavani</p>
</body>
</html>
```

### `source-code/error.html`
```html
<html>
<body>
  <!-- Shown when the requested page is not found -->
  <h1>404 - Page Not Found</h1>
</body>
</html>
```

### `documentation/bucket-policy.json`
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::dharm-mavani-static-site-2026/*"
    }
  ]
}
```

---

## 🚀 Step-by-Step Implementation

### Step 1: Create the website files
1. Create `index.html` and `error.html` using any text editor (code is shown above).
2. Add comments in the code for better understanding.
3. Save both files in the `source-code` folder.

### Step 2: Create an S3 bucket
1. Sign in to the **AWS Management Console** and search for **S3**.
2. Click **Create bucket**.
3. **Bucket name:** `dharm-mavani-static-site-2026` (must be globally unique).
4. **AWS Region:** Asia Pacific (Mumbai) `ap-south-1`.
5. Under **Block Public Access settings**, uncheck **Block all public access** and tick the acknowledgement box.
6. Leave other settings as default and click **Create bucket**.

📸 *Screenshot: `01-bucket-created.png`*

### Step 3: Upload the website files
1. Open the bucket and click **Upload**.
2. Click **Add files** and select `index.html` and `error.html`.
3. Click **Upload** and wait for the "Upload succeeded" message.

📸 *Screenshot: `02-files-uploaded.png`*

### Step 4: Enable static website hosting
1. Open the **Properties** tab and scroll to **Static website hosting**.
2. Click **Edit** and choose **Enable**.
3. Hosting type: **Host a static website**.
4. **Index document:** `index.html`  |  **Error document:** `error.html`.
5. Click **Save changes**.
6. Copy the **Bucket website endpoint** shown at the bottom of the section.

📸 *Screenshot: `03-static-website-hosting-enabled.png`*

### Step 5: Add the bucket policy
1. Open the **Permissions** tab and scroll to **Bucket policy**, then click **Edit**.
2. Paste the policy from [`documentation/bucket-policy.json`](documentation/bucket-policy.json).
3. Click **Save changes**. The message "Successfully edited bucket policy" appears.

📸 *Screenshot: `04-bucket-policy.png`*

### Step 6: Test the website
1. Open the **Bucket website endpoint** URL in a browser.
2. The page "Hello! Welcome to my AWS S3 Website" loads successfully.

📸 *Screenshot: `05-live-website.png`*

---

## 🖼️ Screenshots

### 1. Bucket created
![Bucket created](screenshots/01-bucket-created.png)

### 2. Files uploaded
![Files uploaded](screenshots/02-files-uploaded.png)

### 3. Static website hosting enabled
![Static website hosting enabled](screenshots/03-static-website-hosting-enabled.png)

### 4. Bucket policy
![Bucket policy](screenshots/04-bucket-policy.png)

### 5. Live website output
![Live website](screenshots/05-live-website.png)

---

## ✅ Testing and Verification

| Test | Expected Result | Status |
|------|-----------------|--------|
| Open website endpoint | Home page (`index.html`) loads | ✅ Passed |
| Open a non-existing page, e.g. `/abc.html` | Custom `error.html` page shows | ✅ Passed |
| Public access via bucket policy | Anyone can read objects | ✅ Passed |

## 🧰 Troubleshooting

| Problem | Cause | Fix |
|---------|-------|-----|
| `403 Forbidden` | Public access blocked or policy missing | Turn off Block Public Access and add the bucket policy |
| `404 Not Found` | Wrong file name or index document | Ensure the file is named `index.html` and set as index document |
| Bucket name error | Name already taken or has capital letters | Use a unique, lowercase name |
| Policy not saving | Block Public Access is still on | Disable it first, then save the policy |

## 🔒 Security Considerations
- The bucket policy allows **only read access (`s3:GetObject`)**, nothing else.
- Public access is meant only for static, non-sensitive website content.
- Never store private data in a public bucket.
- For production, use **CloudFront** with HTTPS and restrict bucket access.
- Account ID and personal identifiers were hidden (blurred) in the screenshots.

## 🧹 Cleanup
To avoid unwanted charges after the project:
1. Open the bucket → select all objects → **Delete**.
2. Go back to **Buckets** → select the bucket → **Delete**.

## 📚 Key Learnings
- How Amazon S3 buckets and objects work.
- How to host a static website without a web server.
- How bucket policies and Block Public Access control permissions.
- How to verify, troubleshoot, and clean up AWS resources.

## 🏁 Conclusion
The static website was successfully hosted on Amazon S3 and is accessible through the S3 website endpoint. This project built practical, hands-on knowledge of S3, static hosting, and access control on AWS.

---

<div align="center">

**Made by Dharm Mavani** | Intern ID: CIS259 | CodTech IT Solutions

</div>
