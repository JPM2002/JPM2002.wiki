
# 🖥️ Hands-On: Use AWS CLI from Your Terminal

The **AWS Command Line Interface (CLI)** lets you interact with AWS services directly from your terminal. It’s a powerful tool for automation, scripting, and quick operations — especially for developers and sysadmins.

---

## 🧰 Step 1: Install AWS CLI

### On macOS/Linux:

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```

### On Windows:

1. Download the installer: [AWS CLI MSI](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2-windows.html)
2. Run the `.msi` and follow the instructions.

> 💡 Run `aws --version` to confirm installation.

---

## 🔑 Step 2: Configure CLI with Credentials

```bash
aws configure
```

You’ll be prompted to enter:
- AWS Access Key ID
- AWS Secret Access Key
- Default region (e.g., `us-east-1`)
- Output format (default: `json`)

> ✅ These credentials are tied to your IAM user.

---

## ⚙️ Step 3: Try Basic Commands

### List all S3 buckets:

```bash
aws s3 ls
```

### Upload a file to S3:

```bash
aws s3 cp myfile.txt s3://your-bucket-name/
```

### Launch an EC2 instance (advanced):

```bash
aws ec2 run-instances --image-id ami-1234567890abcdef0 --instance-type t2.micro --key-name my-key --security-groups my-sg
```

---

## 📁 Step 4: CLI Structure

Each command follows this pattern:

```
aws <service> <operation> [parameters]
```

Examples:

- `aws ec2 describe-instances`
- `aws s3 ls`
- `aws lambda invoke`

---

## 🔐 Step 5: Use Named Profiles (Optional)

You can set up multiple profiles:

```bash
aws configure --profile my-second-account
```

Use them like:

```bash
aws s3 ls --profile my-second-account
```

---

## 🧠 Tips

- Store credentials securely with [AWS Vault](https://github.com/99designs/aws-vault)
- Use `--dry-run` when experimenting
- Use `aws help` or `aws <service> help` for built-in docs

---

## 🔗 Helpful Links

- [Install AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html)
- [AWS CLI Command Reference](https://docs.aws.amazon.com/cli/latest/index.html)
- [Configuring the CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html)

---

## 📚 Sources

- [AWS CLI Official Docs](https://docs.aws.amazon.com/cli/)
- [Security Best Practices](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-profiles.html)