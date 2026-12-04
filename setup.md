# Step-by-Step Setup Guide

Set up automated S3 upload email alerts directly in the AWS Management Console in under 5 minutes.

### Step 1: Create the SNS Notification Topic
1. Open the **Amazon SNS Console**.
2. Click **Topics** on the left menu, then click **Create topic**.
3. Select **Standard**, name it `MyUploadAlerts`, and click **Create topic**.
4. Inside your new topic, click **Create subscription**.
5. Change **Protocol** to `Email`, type your email address in the **Endpoint** box, and click **Create subscription**.
6. **Important:** Check your email inbox. Open the confirmation email from AWS and click **Confirm subscription**.
7. Copy the **ARN** string (e.g., `arn:aws:sns:...:MyUploadAlerts`) from the top of the page. You will need it in Step 2.

### Step 2: Create the Lambda Function
1. Open the **AWS Lambda Console** and click **Create function**.
2. Select **Author from scratch**.
3. Set **Function name** to `NotifyOnUpload` and **Runtime** to `Python 3.12` (or latest). Click **Create function**.
4. In the **Code** tab, delete the default code, paste the script below, and replace `PASTE_YOUR_SNS_ARN_HERE` with the ARN you copied in Step 1:

```python
import boto3

def lambda_handler(event, context):
    # Extract file name from the S3 event data
    file_name = event['Records'][0]['s3']['object']['key']

    # Send email via SNS
    sns = boto3.client('sns')
    sns.publish(
        TopicArn='PASTE_YOUR_SNS_ARN_HERE', 
        Subject='🚀 File Uploaded!',
        Message=f'The file "{file_name}" was successfully uploaded to your bucket.'
    )
```

5. Click the **Deploy** button at the top of the code editor.

### Step 3: Give Lambda Permission to Use SNS
1. Click the **Configuration** tab under your Lambda function name.
2. Click **Permissions** on the left side, then click the blue link under **Role name** (this opens the IAM Console).
3. Click **Add permissions** > **Attach policies**.
4. Search for `AmazonSNSFullAccess`, check the box next to it, and click **Add permissions** (you can close the IAM tab afterward).

### Step 4: Create the S3 Bucket and Link It
1. Open the **Amazon S3 Console** and click **Create bucket**.
2. Give it a globally unique name (e.g., `my-unique-upload-bucket-2026`) and click **Create bucket**.
3. Click on your new bucket name and go to the **Properties** tab.
4. Scroll down to the **Event notifications** section and click **Create event notification**.
5. Set **Event name** to `OnUpload`.
6. Under **Event types**, check the box for **All object create events (`s3:ObjectCreated:*`)**.
7. Scroll down to **Destination**, select **Lambda Function**, choose `NotifyOnUpload` from the dropdown, and click **Save changes**.

### Step 5: Test Your Setup
1. Upload any file (such as an image or text document) into your new S3 bucket.
2. Check your inbox—you will receive an email alert within seconds displaying the uploaded file's name.
3. *(Troubleshooting)* If the email does not arrive, check **Amazon CloudWatch Logs** for your Lambda function to view any error details.

---

[⬅️ Back to Project Overview](./README.md)
