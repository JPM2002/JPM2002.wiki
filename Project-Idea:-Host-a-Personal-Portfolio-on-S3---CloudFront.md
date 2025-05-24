
# 🚀 Project Idea: Host a Personal Portfolio on S3 + CloudFront

Showcase your skills, projects, and resume by hosting a sleek, fast, and secure **personal portfolio website** using **Amazon S3** and **Amazon CloudFront**.

This project is ideal for students, job seekers, or developers who want a professional online presence with zero server maintenance.

---

## 🧱 Tech Stack

- **Frontend**: HTML/CSS/JS or frameworks like React (static build)
- **Storage**: Amazon S3 (static website hosting)
- **CDN**: Amazon CloudFront (for speed and HTTPS)
- **Optional**: Route 53 (custom domain), IAM for secure access

---

## 🧰 Step-by-Step Guide

### Step 1: Build Your Website
- Use a static site generator (e.g., Next.js, Astro) or hand-code your site.
- Run a production build:
  ```bash
  npm run build
  ```

### Step 2: Create an S3 Bucket for Hosting
- Name the bucket exactly as your domain (e.g., `javierpozo.com`)
- Uncheck **“Block all public access”**
- Enable **Static Website Hosting** in bucket properties
- Upload your site build (HTML, CSS, JS files)

### Step 3: Make Files Public
Set a **bucket policy** like:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "PublicReadGetObject",
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::your-domain.com/*"
  }]
}
```

### Step 4: Set Up CloudFront
- Create a new CloudFront distribution
- Origin: your S3 bucket static endpoint
- Enable **“Redirect HTTP to HTTPS”**
- (Optional) Add a custom domain with an SSL certificate from **AWS Certificate Manager (ACM)**

---

## 🌐 Add a Custom Domain with Route 53

- Register your domain in **Route 53** or connect one from another registrar
- Create an **A record (alias)** pointing to the CloudFront distribution
- Now your portfolio is live at `https://yourdomain.com`

---

## 🔐 Security Enhancements

- Use **CloudFront signed URLs** if needed for private assets
- Add **IAM policies** to restrict upload access
- Enable **CloudWatch** for monitoring page views and usage

---

## 🧠 Why This Project?

- Learn end-to-end hosting with AWS
- Understand domains, DNS, static hosting, and CDNs
- Build your **personal brand** with a modern, professional website
- Set up a pipeline for future CI/CD integration (e.g., GitHub Actions → S3)

---

## 🔗 Helpful Links

- [Static Website Hosting on S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html)
- [CloudFront Distributions Guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)
- [Free SSL with AWS ACM](https://docs.aws.amazon.com/acm/latest/userguide/gs-acm-request.html)
- [Route 53 Domain Setup](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/domain-transfer-to-route-53.html)

---

## 📚 Sources

- [AWS S3 + CloudFront Tutorial](https://aws.amazon.com/blogs/)
- [Fullstack Portfolio Hosting](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/GettingStarted.html)