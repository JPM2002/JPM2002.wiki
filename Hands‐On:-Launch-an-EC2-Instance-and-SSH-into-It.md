
# 🛠️ Hands-On: Launch an EC2 Instance and SSH into It

This tutorial walks you through how to launch a virtual machine using **Amazon EC2**, connect to it via SSH, and understand the core setup concepts.

---

## 🖥️ Step 1: Log in to AWS Console

1. Go to the [AWS Console](https://console.aws.amazon.com/)
2. Search for **EC2** in the search bar and open the service.

---

## 📦 Step 2: Launch an EC2 Instance

1. Click **"Launch instance"**
2. Enter a name (e.g., "MyFirstEC2")
3. Choose an Amazon Machine Image (AMI):
   - Select **Amazon Linux 2023** (free tier eligible)
4. Choose an instance type:
   - Select **t2.micro** or **t3.micro** for Free Tier
5. Create a new key pair or select an existing one
   - Download the `.pem` file and keep it safe
6. Configure networking:
   - Default VPC and subnet are okay for now
7. Click **Launch Instance**

Wait a few seconds — your EC2 instance is now live!

---

## 🔑 Step 3: Connect via SSH (Mac/Linux/WSL)

In your terminal, run:

```bash
chmod 400 your-key.pem
ssh -i your-key.pem ec2-user@<public-ip>
```

- Replace `<public-ip>` with the IP address of your EC2 instance.
- On Windows, use [PuTTY](https://www.putty.org/) or Git Bash.

> 💡 To get the IP address: Go to EC2 Dashboard → Instances → Copy “Public IPv4 address”

---

## 🧱 Step 4: Explore the Instance

Once connected, you’re inside a real virtual Linux machine. Try:

```bash
uname -a           # View system info
sudo yum update    # Update the system
```

---

## 🧼 Step 5: Stop or Terminate

When you're done:
- Stop = pauses the instance and saves data
- Terminate = deletes the instance and all data

Do this via the **Actions** menu in the EC2 Dashboard.

---

## 🧠 Tips

- Always use a secure key pair — never share your `.pem` file.
- Use **Security Groups** to open/close ports (e.g., allow SSH only from your IP).
- Consider creating an **Elastic IP** if you want a static IP.

---

## 🔗 Helpful Links

- [Amazon EC2 User Guide](https://docs.aws.amazon.com/ec2/)
- [AWS Free Tier EC2](https://aws.amazon.com/free/)
- [PuTTY SSH Guide (Windows)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/putty.html)

---

## 📚 Sources

- [AWS EC2 Documentation](https://docs.aws.amazon.com/ec2/)
- [AWS Compute Blog](https://aws.amazon.com/blogs/compute/)