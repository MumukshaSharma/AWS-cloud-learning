# ⚡ Serverless Power Calculator

## 1. Project Overview

The **Serverless Power Calculator** is a basic web application that calculates the power of a number using a given base and exponent.

The application allows users to enter numerical values, submit a calculation request, and receive the calculated result.

The project uses AWS serverless services to process requests and store calculation history without requiring a continuously running backend server.

---

## 2. Objective

The primary objective is to understand how different AWS services integrate to build and deploy a simple serverless application.

The project demonstrates:

- Frontend-backend communication.
- API integration.
- Serverless function execution.
- Database operations.
- Application monitoring.

---

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| HTML | Frontend structure |
| CSS | Frontend styling |
| JavaScript | User interactions and API requests |
| AWS Amplify | Frontend hosting |
| Amazon API Gateway | HTTP request handling |
| AWS Lambda | Calculation logic |
| Amazon DynamoDB | Calculation history storage |
| Amazon CloudWatch | Logging and monitoring |
| AWS IAM | Permissions and access management |

---

## 4. Application Architecture

The application follows a serverless architecture where the frontend communicates with backend AWS services through API Gateway.

### Architecture Flow

```text
                 USER
                   |
                   v
             AWS AMPLIFY
                   |
                   v
          HTML / CSS / JavaScript
                   |
                   v
             API GATEWAY
                   |
                   v
              AWS LAMBDA
                   |
              +----+----+
              |         |
              v         v
          DYNAMODB   CLOUDWATCH
          (Storage)  (Monitoring)