
# 🔒 Security Best Practice: The Principle of Least Privilege

The **Principle of Least Privilege (PoLP)** is a fundamental security concept:  
> **Users and systems should only have the permissions they need — nothing more.**

By minimizing access, you reduce the risk of accidental misuse, malicious behavior, or system compromise.

---

## 🧠 Why Least Privilege Matters

- 🚫 Prevents unnecessary access to sensitive resources
- 🛡️ Reduces attack surface for compromised users or services
- 🧾 Helps meet compliance and audit requirements
- 🔍 Improves traceability by assigning permissions with intent

---

## ⚙️ How to Apply Least Privilege in AWS

### ✅ 1. Use IAM Policies with Specific Actions
Avoid using `"Action": "*"` unless absolutely required.  
Instead, define only the actions needed:

```json
{
  "Effect": "Allow",
  "Action": ["s3:GetObject", "s3:PutObject"],
  "Resource": "arn:aws:s3:::example-bucket/*"
}
```

### ✅ 2. Scope Resources Properly
Don't grant access to all resources when only one is needed:

```json
"Resource": "arn:aws:s3:::example-bucket/*"
```

> ❌ Avoid using `"Resource": "*"` unless scoped intentionally (e.g., for `iam:ListUsers`)

### ✅ 3. Separate Admin vs. User Roles
- Admins: Can create users, manage billing, modify infrastructure
- Developers: Can deploy apps, read logs, etc.
- Read-only users: Monitor without making changes

### ✅ 4. Apply IAM Conditions
Use condition blocks to restrict access based on:
- IP address
- MFA usage
- Time of day
- Tags or account

---

## 🛠️ Tools to Help

- **IAM Access Analyzer**: Identify overly permissive policies
- **Policy Simulator**: Test if a user has the intended permissions
- **AWS Config**: Detect non-compliant permissions

---

## 🧠 Tips

- **Start with no permissions**, and gradually add what's needed
- **Use groups and roles**, not just user-attached policies
- **Review and rotate policies regularly**
- **Tag resources** and use tag-based conditions for fine-grained control

---

## 🔗 Helpful Links

- [IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)
- [Policy Simulator Tool](https://policysim.aws.amazon.com/home/index.jsp)

---

## 📚 Sources

- [AWS IAM Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/)
- [Security Best Practices Whitepaper](https://docs.aws.amazon.com/whitepapers/latest/security-best-practices/welcome.html)