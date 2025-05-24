
# 🔐 Understanding IAM: Users, Roles, and Policies

**IAM (Identity and Access Management)** is one of the most important services in AWS. It allows you to control **who can access what**, and under which conditions, across all AWS services.

---

## 👤 IAM Users

An **IAM user** represents a **person or application**. Each user can have their own:
- Username and password (for AWS Management Console access)
- Access keys (for programmatic access via CLI or SDK)

> 📌 Example: Create a user for your dad with limited access to S3 only.

---

## 👥 IAM Groups

Groups allow you to **organize users** and attach the same set of permissions to all members.

> 📌 Example: A group called “Developers” might have access to EC2 and Lambda, but not to Billing.

---

## 🧰 IAM Roles

**Roles** are like temporary permission sets that AWS services or users can assume. They're commonly used for:
- Granting EC2 instances access to S3
- Cross-account access
- Third-party service integrations (e.g., GitHub Actions deploying to AWS)

> 📌 Example: Your Lambda function assumes a role to access DynamoDB securely.

---

## 📜 IAM Policies

Policies are **JSON documents** that define permissions. They use statements like:

```json
{
  "Effect": "Allow",
  "Action": "s3:*",
  "Resource": "*"
}
```

- `Action`: What is allowed or denied (e.g., `s3:PutObject`)
- `Resource`: Which AWS resource the action applies to
- `Effect`: Allow or Deny

You can attach policies to users, groups, or roles.

---

## 🔐 IAM Best Practices

- ✅ Enable **MFA (Multi-Factor Authentication)** for all users
- ✅ Use **roles** instead of access keys for services
- ✅ Grant **least privilege** — only give the permissions needed
- ✅ Rotate credentials regularly
- ✅ Monitor IAM activity with **CloudTrail**

---

## 🧠 Why IAM Matters

Without IAM, anyone could do anything in your account — delete resources, access private data, or run expensive services. IAM helps enforce **security, accountability, and compliance**.

---

## 🔗 Helpful Links

- [IAM Console](https://console.aws.amazon.com/iam/)
- [AWS IAM Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
- [IAM Policy Simulator](https://policysim.aws.amazon.com/)

---

## 📚 Sources

- [AWS IAM Docs](https://docs.aws.amazon.com/IAM/latest/UserGuide/)
- [AWS Security Best Practices](https://docs.aws.amazon.com/whitepapers/latest/security-best-practices/identity-and-access-management.html)
