# AWS Serverless S3 Upload Email Alert System

An event-driven, serverless notification system on AWS that automatically sends an email alert whenever a new file is uploaded to an Amazon S3 bucket.

👉 **[Read the Step-by-Step Setup Guide (`SETUP.md`)](./SETUP.md)**

---

## 📌 About the Project

### Overview
Instead of running a dedicated server to check for file uploads, AWS triggers a lightweight Python script only when a new object lands in S3—keeping infrastructure maintenance at zero and costs within the AWS Free Tier.

### How It Works (Architecture)
```text
[File Uploaded to Amazon S3] 
        │
        ▼ (Triggers s3:ObjectCreated:* Event)
[AWS Lambda (NotifyOnUpload)] 
        │
        ▼ (Publishes Message via boto3)
[Amazon SNS (MyUploadAlerts)] 
        │
        ▼ (Sends Email Notification)
[Subscriber Email Inbox]
```

### AWS Services Used
* **Amazon S3 (Simple Storage Service):** Stores uploaded files and emits `ObjectCreated` event notifications.
* **AWS Lambda:** Runs the serverless Python (`boto3`) function to parse the uploaded file name and forward the alert.
* **AWS IAM (Identity and Access Management):** Grants the Lambda execution role permission to publish messages to SNS.
* **Amazon SNS (Simple Notification Service):** Handles topic subscriptions and delivers the formatted alert to your email.

### Prerequisites
* An active **AWS Account** with console access.
* A valid **email address** to confirm the SNS subscription.
