
# 💻 AWS Compute Services: EC2 and Lambda

Compute is at the heart of everything you do in AWS — whether you're running a server, automating tasks, or hosting web apps. In this section, we’ll cover two major AWS compute services: **Amazon EC2** and **AWS Lambda**.

---

## 🖥️ Amazon EC2 (Elastic Compute Cloud)

**Amazon EC2** provides resizable virtual machines in the cloud. It's like renting a server in a secure data center — you control the OS, network, and storage.

### Key Features
- Choose your OS (Linux, Windows)
- Scale vertically (change instance type) or horizontally (add more instances)
- Pay by the second (or commit to save costs)
- Full SSH access to configure the instance however you want

### Use Cases
- Host a website or web app
- Run a game server or backend API
- Perform batch data processing
- Train a machine learning model

> 💡 EC2 comes with 750 hours/month free (t2.micro or t3.micro) under the Free Tier.

---

## ⚡ AWS Lambda

**AWS Lambda** is a serverless compute service — you write code, and AWS runs it **only when needed**.

You don’t worry about servers, OS patches, or scaling — just upload your code and define when it should run (e.g., via API call, S3 upload, DynamoDB update).

### Key Features
- Automatic scaling
- Billed per request and compute time (very cost-effective)
- Supports Node.js, Python, Java, Go, .NET, and more
- Great for short-lived functions and automation

### Use Cases
- Backend for serverless web/mobile apps
- Data transformation (triggered by S3 uploads)
- Automated task runners (e.g., sending emails)
- REST APIs using Lambda + API Gateway

> 💡 Lambda includes 1M free requests and 400,000 GB-seconds per month.

---

## 🤔 EC2 vs. Lambda

| Feature             | EC2                            | Lambda                           |
|---------------------|--------------------------------|----------------------------------|
| Control             | Full OS & network control      | Limited, just your code          |
| Billing             | Per hour/second                | Per request & duration           |
| Startup Time        | Minutes                        | Milliseconds                     |
| Use Case            | Long-running apps              | Event-driven, short-lived logic  |
| Scaling             | Manual or Auto Scaling Group   | Automatic                        |

---

## 🧠 Tips

- Use **EC2** when you need full control, a long-running environment, or complex setups
- Use **Lambda** when you want fast, cheap, scalable, and minimal infrastructure
- Combine both: use Lambda for automation, EC2 for main workload

---

## 🔗 Helpful Links

- [Amazon EC2 Documentation](https://docs.aws.amazon.com/ec2/)
- [AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/)
- [EC2 Pricing](https://aws.amazon.com/ec2/pricing/)
- [Lambda Pricing](https://aws.amazon.com/lambda/pricing/)
- [AWS Compute Blog](https://aws.amazon.com/blogs/compute/)

---

## 📚 Sources

- [AWS Compute Services Overview](https://aws.amazon.com/products/compute/)
- [AWS Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)