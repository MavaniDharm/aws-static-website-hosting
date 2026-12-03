AWS Static Website Hosting
Field	Details
Intern ID	CIS259
Full Name	Dharm Mavani
No. of Weeks	1
Project Name	AWS Static Website Hosting
Project Scope	Host a static HTML website on Amazon S3 in the Asia Pacific (Mumbai) region, enable S3 static website hosting, and make the site publicly readable using a bucket policy.
Overview
This project hosts a simple static website (`index.html` and `error.html`) on Amazon S3 and serves it publicly over the S3 website endpoint, without running any server.
Project Structure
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
Steps Performed
Created the website files `index.html` and `error.html` (with comments).
Created an S3 bucket named `dharm-mavani-static-site-2026` in `ap-south-1` (Mumbai).
Turned off "Block all public access" for the bucket so the site can be public.
Uploaded `index.html` and `error.html` to the bucket.
Enabled Static website hosting with `index.html` as the index document and `error.html` as the error document.
Added a bucket policy that allows public `s3:GetObject` on all objects in the bucket.
Opened the bucket website endpoint in the browser and verified the site is live.
Bucket Policy
See `documentation/bucket-policy.json`.
Screenshots
1. Bucket created
![Bucket created](screenshots/01-bucket-created.png)
2. Files uploaded
![Files uploaded](screenshots/02-files-uploaded.png)
3. Static website hosting enabled
![Static website hosting enabled](screenshots/03-static-website-hosting-enabled.png)
4. Bucket policy
![Bucket policy](screenshots/04-bucket-policy.png)
5. Live website output
![Live website](screenshots/05-live-website.png)
Result
The website is successfully hosted on Amazon S3 and loads in the browser through the S3 static website endpoint.
Technologies Used
Amazon S3
HTML
