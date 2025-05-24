
# 🕸️ Hands-On: Deploy a Static Website on Amazon S3

In this tutorial, you’ll learn how to use **Amazon S3** to host a static website (HTML, CSS, JS). This is a great first project — fast, simple, and free!

---

## 🧱 What You’ll Need

- An AWS account
- A simple website folder with `index.html` (and optionally `style.css`, `script.js`)

---

## 📁 Step 1: Create an S3 Bucket

1. Go to [S3 Console](https://s3.console.aws.amazon.com/s3/home)
2. Click **“Create bucket”**
3. Set a unique bucket name (e.g., `my-first-s3-site`)
4. Choose a Region close to your users
5. **Uncheck** “Block all public access” under permissions
6. Acknowledge the warning and click **Create bucket**

---

## 📤 Step 2: Upload Website Files

1. Click your bucket name
2. Go to the **Objects** tab → click **Upload**
3. Add `index.html` and any other assets (CSS, images, etc.)
4. Click **Upload**

---

## 🌐 Step 3: Enable Static Website Hosting

1. Go to **Properties** tab in your bucket
2. Scroll down to **Static website hosting**
3. Enable it and set:
   - Index document: `index.html`
   - (Optional) Error document: `404.html`
4. Save changes

---

## 🔓 Step 4: Make Files Public

1. Go to the **Permissions** tab → **Bucket policy**
2. Add the following policy (replace `YOUR_BUCKET_NAME`):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::YOUR_BUCKET_NAME/*"
  }]
}
```

3. Click **Save**

---

## 🔗 Step 5: Access Your Website

1. Go back to the **Properties** tab
2. Copy the **Static website hosting endpoint**
3. Paste it into your browser — your site is live!

---

## 🧠 Tips

- Use **CloudFront** for HTTPS and global CDN
- Organize assets in folders (e.g., `/css`, `/images`)
- Bucket name must be **globally unique**

---

## 🔗 Helpful Links

- [Amazon S3 Documentation](https://docs.aws.amazon.com/s3/)
- [S3 Static Hosting Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html)
- [AWS Free Tier for S3](https://aws.amazon.com/free/)

---

## 📚 Sources

- [AWS Developer Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/)
- [AWS S3 Console](https://s3.console.aws.amazon.com/s3/home)