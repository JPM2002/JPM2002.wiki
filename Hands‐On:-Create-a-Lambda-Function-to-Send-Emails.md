
# ✉️ Hands-On: Create a Lambda Function to Send Emails

In this tutorial, you'll learn how to create an **AWS Lambda function** that sends emails using **Amazon SES (Simple Email Service)**. This is useful for contact forms, alerts, or automation workflows.

---

## 🔧 What You’ll Need

- AWS account with verified email in SES
- Basic knowledge of Node.js or Python
- AWS CLI configured (optional)

---

## 📬 Step 1: Verify Email in SES

1. Go to [Amazon SES Console](https://console.aws.amazon.com/ses/)
2. Choose your region (e.g., `us-east-1`)
3. Click **"Email Addresses"** → **"Verify a New Email Address"**
4. Enter an email you can access and click **Verify**
5. Click the link in the confirmation email

> ✅ You must verify both **sender and recipient** emails if your SES is in sandbox mode.

---

## 🧠 Step 2: Create a Lambda Function

1. Go to [Lambda Console](https://console.aws.amazon.com/lambda/)
2. Click **“Create function”**
3. Name it `SendEmailFunction`
4. Choose **Python 3.9** or **Node.js 18.x**
5. Create a new role with basic Lambda permissions
6. Click **Create function**

---

## 📝 Step 3: Add the Code

### Python Example (`lambda_function.py`)

```python
import boto3
import os

def lambda_handler(event, context):
    ses = boto3.client('ses', region_name='us-east-1')

    response = ses.send_email(
        Source=os.environ['SENDER_EMAIL'],
        Destination={'ToAddresses': [os.environ['RECIPIENT_EMAIL']]},
        Message={
            'Subject': {'Data': 'Hello from Lambda'},
            'Body': {'Text': {'Data': 'This is a test email sent from AWS Lambda!'}}
        }
    )
    return response
```

### Add Environment Variables
- `SENDER_EMAIL`: your verified SES email
- `RECIPIENT_EMAIL`: verified recipient (in sandbox)

---

## 🔐 Step 4: Add SES Permissions

1. Go to IAM Console → Roles → Find your Lambda’s role
2. Click **Attach policies** and add:
   - `AmazonSESFullAccess` or a custom policy with `ses:SendEmail`

---

## 🚀 Step 5: Test Your Function

1. In the Lambda Console, click **Test**
2. Create a new test event (leave default JSON)
3. Click **Test** again to run

Check your inbox — you should receive an email!

---

## 🧠 Tips

- Move SES out of sandbox mode via a **support request** to send emails to unverified addresses
- Use **Lambda triggers** (e.g., API Gateway, S3, DynamoDB) to send automated emails

---

## 🔗 Helpful Links

- [Amazon SES Docs](https://docs.aws.amazon.com/ses/)
- [AWS Lambda Docs](https://docs.aws.amazon.com/lambda/)
- [SES Sandbox vs Production](https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html)

---

## 📚 Sources

- [AWS Lambda + SES Tutorial](https://docs.aws.amazon.com/ses/latest/dg/send-email-using-sdk.html)
- [Boto3 SES Docs](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/ses.html)