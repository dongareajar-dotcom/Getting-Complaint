🚀 Serverless Complaint Management System (AWS Lambda + DynamoDB)
📌 Project Overview

This project is a serverless complaint management system built using AWS services.

The system allows users to submit complaints through an API, which is processed by an AWS Lambda function (getComplaints) and stored in Amazon DynamoDB for persistent storage.

It demonstrates a real-world event-driven serverless architecture using AWS.

🏗️ Architecture
Client / API Request
        ↓
Amazon API Gateway
        ↓
AWS Lambda (getComplaints)
        ↓
Amazon DynamoDB
        ↓
Stored Complaint Data
⚙️ AWS Services Used
⚡ AWS Lambda – Serverless backend logic (getComplaints)
🌐 Amazon API Gateway – REST API endpoint for requests
📦 Amazon DynamoDB – NoSQL database for storing complaints
🔐 IAM Role – Secure permissions for Lambda execution
📊 Amazon CloudWatch – Logs and monitoring
📁 Project Structure
complaint-system/
│
├── lambda_function.py
├── requirements.txt (if needed)
├── template.yaml (optional SAM)
│
└── README.md
🧠 How It Works
User sends complaint via API Gateway
API Gateway triggers Lambda function (getComplaints)
Lambda processes the request
Complaint data is stored in DynamoDB
Response is returned to the user
🧾 DynamoDB Table Design
Table Name: Complaints
Attribute Name	Type	Description
complaint_id	String	Unique ID (Primary Key)
name	String	User name
email	String	User email
message	String	Complaint description
timestamp	String	Time of submission

🔐 IAM Permissions (Execution Role)

Lambda role includes permissions for:

dynamodb:PutItem
dynamodb:GetItem
dynamodb:Scan
logs:CreateLogGroup
logs:CreateLogStream
logs:PutLogEvents
📸 Screenshots
1️⃣ Lambda Function Overview
<img width="1312" height="746" alt="Screenshot 2026-06-21 140332" src="https://github.com/user-attachments/assets/a9b883f5-396a-49fc-b314-e4fc62c2c169" />



2️⃣ API Gateway Endpoint
<img width="1140" height="495" alt="Screenshot 2026-06-21 141036" src="https://github.com/user-attachments/assets/d25dcc8f-0e71-4393-a075-d20ff9d4f646" />


3️⃣ DynamoDB Table (Complaints)
<img width="1296" height="688" alt="Screenshot 2026-06-21 141218" src="https://github.com/user-attachments/assets/9b4636cf-338a-4f66-8831-f527fbd47033" />



4️⃣ CloudWatch Logs
<img width="1386" height="343" alt="Screenshot 2026-06-21 141341" src="https://github.com/user-attachments/assets/5769c3e8-0295-4682-9179-f4ee73b377d3" />



5️⃣ Postman / API Test
<img width="1915" height="576" alt="Screenshot 2026-06-21 134354" src="https://github.com/user-attachments/assets/d03a65e6-4d05-42be-93fb-af9c9f53e7d5" />



🚀 API Testing Example
Endpoint:
POST https://<api-id>.execute-api.ap-south-1.amazonaws.com/prod/complaints
Request Body:
{
  "name": "Sahil",
  "email": "sahil@example.com",
  "message": "Internet is not working"
}
Response:
{
  "message": "Complaint submitted successfully",
  "complaint_id": "a1b2c3d4-xxxx-xxxx"
}
🎯 Key Learnings
Building serverless APIs using AWS Lambda
Integrating Lambda with DynamoDB
Working with API Gateway REST APIs
IAM role configuration for secure access
Event-driven architecture design
CloudWatch logging and debugging
🔥 Outcome

A fully functional serverless complaint management system that automatically stores user complaints in DynamoDB using AWS Lambda and API Gateway.
