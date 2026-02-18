# AWS Serverless Web Application

## Project Overview
This project demonstrates a fully serverless web application built using AWS. The frontend is hosted as a static website in **Amazon S3** and delivered globally via **CloudFront**. The backend logic runs on **AWS Lambda**, triggered through **API Gateway**, and dynamically fetches data from **Amazon DynamoDB**.

This architecture eliminates the need to manage servers, making it scalable, cost-effective, and highly available.

---

## Architecture Flow
1. User opens the website in a browser.
2. CloudFront delivers the static website from S3.
3. Frontend JavaScript calls API Gateway endpoint.
4. API Gateway triggers the Lambda function.
5. Lambda retrieves user data from DynamoDB.
6. Response is returned to the browser and displayed on the webpage.

---

## AWS Services Used
- **Amazon S3** – Static website hosting  
- **Amazon CloudFront** – CDN and HTTPS delivery  
- **Amazon API Gateway** – REST API endpoint  
- **AWS Lambda** – Backend logic  
- **Amazon DynamoDB** – NoSQL database  
- **IAM** – Permissions for Lambda to access DynamoDB  

---

## Features
- Fully serverless architecture (no servers to manage)
- Fetches user data dynamically from DynamoDB
- API integration using Lambda and API Gateway
- CORS configured for browser-based frontend communication
- Delivered globally via CloudFront

---

## Project Setup Instructions

### 1. Frontend
- Create `index.html` with HTML, CSS, and JavaScript
- JavaScript uses `fetch()` to call the API Gateway endpoint

### 2. Backend
- Create a Lambda function in AWS
- Attach IAM role with DynamoDB access
- Use Python (or preferred runtime) to fetch items from DynamoDB

### 3. Database
- Create DynamoDB table: `user-data`
- Partition key: `userid` (String)
- Add sample items:
  ```json
  {
    "userid": "1",
    "name": "vasavi",
    "email": "vasavi@gmail.com",
    "mobile": "9132783339",
    "Degree": "Masters in computer science"
  }
