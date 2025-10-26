AWS Automated Billing Alerting System
This project uses a fully serverless AWS architecture:

Service	Purpose
AWS Lambda	Automates daily cost checks and evaluates thresholds
AWS Cost Explorer API	Fetches real-time billing and usage data
Amazon SNS	Sends instant email notifications when cost limits are exceeded
Amazon CloudWatch Event Rule	Triggers the Lambda function automatically every 24 hours

⚙️ How It Works

CloudWatch Event Rule triggers the Lambda function daily.

The Lambda function calls the Cost Explorer API to fetch total AWS spending for the current month.

If the spending exceeds the predefined threshold, the Lambda publishes an alert message to an SNS topic.

The SNS topic instantly sends an mother to the configured recipient(s).

This setup ensures complete automation — no manual checks are needed. 

🪜 Step-by-Step Setup Guide
1. Create

Go to Amazon SNS → Create Topic → Select Standard type.

Give it a name like billing-alerts.

Add your email address as a subscription and confirm the subscription from your inbox.

2. Create the Lambda Function

Navigate to AWS Lambda→ Create Functions → Choose Author from Scratch.

Runtime: Python 3.x (or Node.js, depending on your code)

Paste the Lambda function code from this repository into the editor.

Add the following environment variables:

THRESHOLD→ and50

SNS_TOPIC_ARN→

3.Attach a policy to the Lambda role with the following permissions:

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ce:GetCostAndUsage",
        "sns:Publish"
      ],
      "Resource": "*"
    }
  ]
}

4. Create CloudWatch Event Rule

Go to Amazon EventBridge (CloudWatch Events)→ Created.

Set Schedule Expression: rate(1 day)

Set Target: your Lambda function.

Save and enable the rule.

5. Test the Setup

Manually invoke the Lambda function.

If the current month’s spend exceeds the threshold, you’ll receive an email alertvia SNS.

📈 Architecture Diagram
[CloudWatch Event Rule] ---> [Lambda Function] ---> [Cost Explorer API]
                                       |
                                       v
                                   [SNS Topic] ---> [Email Alert]
                                   
🧩 Tech Stack

Amazon SNS

CloudWatch EventBridge

🧑‍💻 Author

Anushka Choudhary 





