
# 🔐 Security Best Practice: Enable MFA for IAM Users

**Multi-Factor Authentication (MFA)** is one of the easiest and most effective ways to protect your AWS account. It adds an additional layer of security beyond just your password and access keys.

---

## 🧠 What is MFA?

MFA requires users to provide **two types of credentials**:
1. Something they **know** — like a password
2. Something they **have** — like a code from a mobile app or hardware device

This prevents unauthorized access even if a password is compromised.

---

## 🔧 Step-by-Step: Enabling MFA for IAM Users

### Step 1: Log into AWS Console
- Go to the [IAM Console](https://console.aws.amazon.com/iam/)

### Step 2: Choose a User
- Select the IAM user (e.g., your dad’s account)

### Step 3: Security Credentials Tab
- Scroll to **“Multi-factor authentication (MFA)”**
- Click **“Assign MFA device”**

### Step 4: Choose MFA Type
- Most common: **Virtual MFA device** (e.g., Authy, Google Authenticator)

### Step 5: Configure the App
1. Open the MFA app on your phone
2. Scan the QR code shown on AWS
3. Enter **two consecutive codes** from the app
4. Click **Assign**

> ✅ Done! The user must now use MFA codes every time they log in.

---

## 💡 Best Practices

- Require **MFA for all IAM users**, especially those with admin access
- Enforce MFA via **IAM policies or SCPs** (in AWS Organizations)
- For critical accounts, consider **hardware MFA devices** like YubiKey
- Rotate devices periodically and always keep backup access

---

## 🧪 Testing MFA

Try logging in with the IAM user:
- AWS Console will prompt for the 6-digit code from the MFA app
- Without the code, login will fail — even if the password is correct

---

## 🔗 Helpful Links

- [Enabling MFA for IAM Users](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa_enable_virtual.html)
- [Virtual MFA Apps](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa_enable_virtual.html#virtual-mfa-apps)
- [IAM MFA Policy Examples](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_examples_iam-mfa.html)

---

## 📚 Sources

- [AWS IAM User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html)
- [AWS Security Best Practices](https://docs.aws.amazon.com/whitepapers/latest/security-best-practices/welcome.html)