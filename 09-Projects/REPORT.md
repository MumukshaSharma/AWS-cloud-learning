# AWS Serverless Power Calculator

A full-stack serverless web application built using AWS cloud services,
Python, HTML, CSS, and JavaScript.

The application features a Casio-inspired calculator interface that
communicates with a cloud-based backend through an HTTP API.
Every successful calculation is processed by AWS Lambda and
persistently stored in Amazon DynamoDB.

The frontend is deployed using AWS Amplify Hosting.

---

## Technology Stack

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

## Live Demo

[Launch Power Calculator]([YOUR_AMPLIFY_WEBSITE_URL](https://aws-cloud-learning3.amplify.app/))

---

## Table of Contents

- [Project Overview](#project-overview)
- [Project Objectives](#project-objectives)
- [System Architecture](#system-architecture)
- [Features](#features)
- [AWS Services](#aws-services)
- [Application Workflow](#application-workflow)
- [API Documentation](#api-documentation)
- [Database Schema](#database-schema)
- [IAM Configuration](#iam-configuration)
- [Frontend Integration](#frontend-integration)
- [CORS Configuration](#cors-configuration)
- [Deployment](#deployment)
- [Project Structure](#project-structure)
- [Running Locally](#running-locally)
- [Testing](#testing)
- [Challenges and Solutions](#challenges-and-solutions)
- [Security and Scalability](#security-and-scalability)
- [Cost Considerations](#cost-considerations)
- [Implementation Status](#implementation-status)
- [Future Enhancements](#future-enhancements)
- [Learning Outcomes](#learning-outcomes)
- [Author](#author)

---

## Project Overview

The AWS Serverless Power Calculator is a practical cloud computing
project developed to understand how multiple AWS services interact
within a full-stack serverless architecture.

Unlike a traditional calculator that performs computations entirely
within the browser, this application sends user inputs to a
cloud-based backend.

The backend validates the inputs, performs mathematical computations,
stores calculation records in a NoSQL database, and returns the
results to the frontend.

The application demonstrates cloud-native development without
requiring manually managed application servers.

---

## Project Objectives

- Understand AWS cloud computing fundamentals.
- Implement a serverless full-stack application.
- Develop backend functionality using AWS Lambda.
- Implement persistent storage using Amazon DynamoDB.
- Create HTTP APIs using Amazon API Gateway.
- Configure secure resource access using AWS IAM.
- Deploy a static frontend using AWS Amplify.
- Monitor and debug applications using Amazon CloudWatch.
- Understand asynchronous frontend-backend communication.
- Explore cloud security, scalability, and deployment workflows.

---

## System Architecture

```mermaid
flowchart TD

    G[GitHub Repository]
    A[AWS Amplify Hosting]
    U[User Browser]
    FE[HTML CSS JavaScript]
    API[Amazon API Gateway]
    L[AWS Lambda - Python]
    DB[(Amazon DynamoDB)]
    CW[Amazon CloudWatch]
    IAM[AWS IAM]

    G -->|Continuous Deployment| A
    A -->|Serve HTTPS Website| U
    U -->|User Input| FE
    FE -->|POST /calculate| API
    API -->|Invoke Function| L
    L -->|PutItem| DB
    L -->|Execution Logs| CW
    IAM -.->|Execution Permissions| L
    L -->|JSON Response| API
    API -->|Calculation Result| FE
    FE -->|Display Result| U

    classDef aws fill:#FF9900,stroke:#232F3E,color:#000
    classDef database fill:#4053D6,stroke:#232F3E,color:#fff
    classDef frontend fill:#232F3E,stroke:#FF9900,color:#fff

    class A,API,L,CW,IAM aws
    class DB database
    class FE frontend
```

### Architecture Explanation

AWS Amplify hosts the static frontend and serves it to users
through an HTTPS endpoint.

The frontend communicates directly with Amazon API Gateway using
asynchronous HTTP requests.

API Gateway invokes AWS Lambda, which processes the request
and stores the calculation in DynamoDB.

AWS IAM manages permissions between cloud resources, while
Amazon CloudWatch provides execution logs and monitoring.

---

## Features

- Casio-inspired calculator interface.
- Cloud-based mathematical computation.
- Integer-based base and exponent inputs.
- Support for mathematically valid negative exponents.
- Persistent calculation history.
- Unique calculation identifiers using UUID.
- UTC-based timestamps.
- Asynchronous API communication.
- Frontend and backend input validation.
- Loading states during API requests.
- Exception and error handling.
- Prevention of repeated requests during processing.
- Managed HTTPS frontend hosting.
- Serverless cloud infrastructure.
- Application logging and monitoring.

---

## AWS Services

The project integrates six AWS services.

| AWS Service | Category | Purpose |
|---|---|---|
| AWS Lambda | Compute | Serverless backend execution |
| Amazon DynamoDB | Database | Persistent NoSQL storage |
| Amazon API Gateway | Application Integration | HTTP API management |
| AWS IAM | Security | Identity and access management |
| AWS Amplify | Hosting | Frontend hosting and deployment |
| Amazon CloudWatch | Observability | Logging and monitoring |

### 1. AWS Lambda

AWS Lambda is a serverless computing service that executes
backend code without requiring developers to provision
or manage servers.

#### Configuration

| Parameter | Value |
|---|---|
| Function Name | powerCalculatorFunction |
| Programming Language | Python |
| AWS Region | ap-south-1 (Mumbai) |
| Handler | lambda_function.lambda_handler |
| Trigger | Amazon API Gateway |

#### Responsibilities

- Receive incoming API requests.
- Deserialize JSON request bodies.
- Validate base and exponent values.
- Perform mathematical computations.
- Generate unique calculation identifiers.
- Generate UTC timestamps.
- Store calculation records in DynamoDB.
- Return structured HTTP responses.
- Handle and log backend exceptions.

The mathematical calculation is performed using Python's
math library.

```python
result = math.pow(base, exponent)
```

Lambda communicates with DynamoDB using Boto3,
the AWS SDK for Python.

```python
import boto3

dynamodb = boto3.resource("dynamodb")
table = dynamodb.Table("calculationHistory")
```

### 2. Amazon DynamoDB

Amazon DynamoDB is a fully managed NoSQL database
service designed for scalable, low-latency data storage.

It is used to persist successful calculation records.

#### Table Configuration

| Parameter | Value |
|---|---|
| Table Name | calculationHistory |
| Partition Key | id |
| Partition Key Type | String |
| AWS Region | ap-south-1 |

#### Database Operation

The Lambda function performs database writes using
the DynamoDB PutItem API.

```python
table.put_item(
    Item={
        "id": calculation_id,
        "base": base,
        "exponent": exponent,
        "result": str(result),
        "timestamp": timestamp
    }
)
```

Each calculation is assigned a unique UUID, allowing
individual calculations to be stored independently.

### 3. Amazon API Gateway

Amazon API Gateway provides a managed HTTP interface
between the frontend and AWS Lambda.

It receives incoming HTTP requests and routes them
to the configured backend integration.

#### API Configuration

| Parameter | Value |
|---|---|
| API Name | powerCalculatorAPI |
| API Type | HTTP API |
| HTTP Method | POST |
| Route | /calculate |
| Stage | $default |
| Integration | AWS Lambda |
| AWS Region | ap-south-1 |

API Gateway uses Lambda proxy integration to forward
HTTP requests to the Lambda function.

### 4. AWS IAM

AWS Identity and Access Management controls access
to AWS services and resources.

The Lambda function uses an IAM execution role to
communicate with DynamoDB and CloudWatch.

The database permission policy follows the principle
of least privilege by granting access only to the
required DynamoDB operation and table.

IAM execution roles eliminate the need to embed
AWS access keys or secret credentials in source code.

### 5. AWS Amplify

AWS Amplify Hosting provides managed frontend hosting
and continuous deployment capabilities.

The GitHub repository is connected to Amplify,
allowing the frontend to be deployed directly
from the repository.

#### Hosting Features

- GitHub repository integration.
- Managed static website hosting.
- HTTPS support.
- Continuous deployment.
- Automated build and deployment workflows.
- No manually managed web servers.

The application uses plain HTML, CSS, and JavaScript
and does not require npm dependencies or a
JavaScript framework.

### 6. Amazon CloudWatch

Amazon CloudWatch provides application logging,
monitoring, and observability.

AWS Lambda publishes execution logs to CloudWatch
when the execution role has the required permissions.

#### Lambda Log Group

```text
/aws/lambda/powerCalculatorFunction
```

CloudWatch provides visibility into:

- Lambda invocation count.
- Function execution duration.
- Execution errors.
- Throttled invocations.
- Backend exceptions.
- Memory usage in execution logs.
- API Gateway metrics.

CloudWatch execution logs were useful for identifying
IAM authorization errors and backend execution failures.

---

## Application Workflow

```mermaid
sequenceDiagram

    actor User

    participant AMP as AWS Amplify
    participant FE as Frontend
    participant API as API Gateway
    participant L as AWS Lambda
    participant DB as DynamoDB
    participant CW as CloudWatch

    User->>AMP: Open website
    AMP-->>User: Serve frontend

    User->>FE: Enter base and exponent

    FE->>FE: Validate inputs

    FE->>API: POST /calculate

    API->>L: Invoke Lambda

    L->>L: Parse JSON and calculate power

    L->>DB: Store calculation record

    DB-->>L: Write successful

    L-->>API: Return JSON response

    API-->>FE: HTTP 200 OK

    FE-->>User: Display result

    L->>CW: Publish execution logs
```

1. The user accesses the website hosted on AWS Amplify.
2. The user enters a base and exponent.
3. JavaScript validates the input values.
4. The Fetch API sends an HTTP POST request.
5. API Gateway invokes AWS Lambda.
6. Lambda deserializes the JSON request body.
7. Lambda validates the inputs.
8. Lambda performs the calculation.
9. A UUID and UTC timestamp are generated.
10. The calculation is stored in DynamoDB.
11. Lambda returns a structured JSON response.
12. API Gateway forwards the response to the frontend.
13. JavaScript updates the calculator display.
14. Execution information is recorded in CloudWatch.

---

## API Documentation

### Calculate Power

Performs a power calculation and stores the result
in Amazon DynamoDB.

#### Endpoint

```http
POST /calculate
```

#### Base URL

```text
https://<API_ID>.execute-api.ap-south-1.amazonaws.com
```

#### Request Headers

```http
Content-Type: application/json
```

#### Request Body

```json
{
    "base": 2,
    "exponent": 3
}
```

#### Request Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| base | Integer | Yes | Base number |
| exponent | Integer | Yes | Power exponent |

#### Successful Response

HTTP Status: 200 OK

```json
{
    "result": 8.0,
    "id": "generated-uuid"
}
```

#### HTTP Status Codes

| Status Code | Description |
|---|---|
| 200 | Calculation successful |
| 400 | Invalid input or mathematical operation |
| 500 | Internal backend error |

---

## Database Schema

DynamoDB uses a flexible NoSQL data model.

The following attributes are stored for each calculation.

| Attribute | Data Type | Description |
|---|---|---|
| id | String | Unique partition key |
| base | Number | Base value |
| exponent | Number | Exponent value |
| result | String | Calculated result |
| timestamp | String | UTC calculation timestamp |

### Example Record

```json
{
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "base": 2,
    "exponent": 3,
    "result": "8.0",
    "timestamp": "2026-12-16T04:00:00+00:00"
}
```

The example record is illustrative.

The result is stored as a string because Boto3's
DynamoDB serializer does not directly support
Python floating-point values.

---

## IAM Configuration

The Lambda execution role is granted permission
to perform the DynamoDB PutItem operation.

### DynamoDB Permission Policy

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowDynamoDBWrite",
            "Effect": "Allow",
            "Action": "dynamodb:PutItem",
            "Resource": "arn:aws:dynamodb:ap-south-1:<ACCOUNT_ID>:table/calculationHistory"
        }
    ]
}
```

The AWS account ID is intentionally replaced
with a placeholder in the documentation.

The Lambda execution role also requires basic
permissions for publishing execution logs
to CloudWatch.

### Security Principles

- Least-privilege access.
- Resource-specific permissions.
- Temporary AWS credentials.
- Role-based authorization.
- No hardcoded AWS access credentials.

---

## Frontend Integration

The frontend is developed using HTML, CSS,
and JavaScript.

JavaScript communicates with the backend using
the Fetch API and asynchronous programming.

```javascript
const response = await fetch(API_URL, {
    method: "POST",

    headers: {
        "Content-Type": "application/json"
    },

    body: JSON.stringify({
        base: base,
        exponent: exponent
    })
});

const data = await response.json();
```

The frontend implementation uses:

- Async/await.
- JSON serialization.
- HTTP POST requests.
- DOM manipulation.
- Input validation.
- Loading states.
- Exception handling.

The final mathematical computation is performed
by AWS Lambda rather than the browser.

---

## CORS Configuration

Cross-Origin Resource Sharing is required because
the frontend and API Gateway operate on different
origins.

The browser sends a preflight OPTIONS request
before certain cross-origin HTTP requests.

### Development Configuration

| Header | Value |
|---|---|
| Access-Control-Allow-Origin | * |
| Access-Control-Allow-Methods | POST, OPTIONS |
| Access-Control-Allow-Headers | content-type |
| Access-Control-Max-Age | 300 |
| Access-Control-Allow-Credentials | Disabled |

For production, the allowed origin should be
restricted to the deployed Amplify domain
where appropriate.

CORS is not a substitute for API authentication.

---

## Deployment

The frontend is deployed using AWS Amplify Hosting
through GitHub repository integration.

### Deployment Pipeline

```mermaid
flowchart LR

    A[Local Development]
    B[Git Commit]
    C[GitHub Repository]
    D[Amplify Build]
    E[Deployment Artifacts]
    F[Live HTTPS Website]

    A --> B --> C --> D --> E --> F
```

### Amplify Build Configuration

The application does not use npm dependencies
or require a framework-specific compilation step.

The build process prepares the static frontend
files for deployment.

| Configuration | Value |
|---|---|
| Source Provider | GitHub |
| Branch | main |
| Install Command | No dependency installation |
| Output Directory | dist |
| Environment Variables | Not required |

The static build process creates a deployment
directory and copies the frontend assets into it.

For frontend files located in the repository root,
the build command is:

```bash
mkdir -p dist && cp index.html style.css dist/
```

The install command can be configured as:

```bash
echo "No dependencies required"
```

### Equivalent Build Specification

The following is an equivalent Amplify build
specification for a root-level static frontend.

```yaml
version: 1
frontend:
  phases:
    preBuild:
      commands:
        - echo "No dependencies required"
    build:
      commands:
        - mkdir -p dist
        - cp index.html style.css dist/
  artifacts:
    baseDirectory: dist
    files:
      - '**/*'
```

The build paths must match the actual location
of the frontend files in the GitHub repository.

### Deployment Benefits

- Automated frontend deployment.
- GitHub integration.
- Managed HTTPS hosting.
- Separation of frontend and backend infrastructure.
- No dependency on a local development server.
- No manually managed application servers.

---

## Project Structure

The application consists of the following
primary components:

```text
AWS-cloud-learning/
|
|-- index.html
|-- style.css
|-- README.md
```

Frontend file locations may vary depending
on repository organization.

### File Responsibilities

| File | Description |
|---|---|
| index.html | Calculator interface and JavaScript |
| style.css | Calculator styling |
| README.md | Project documentation |

The Python backend is maintained within
AWS Lambda.

IAM permissions, API routes, database configuration,
and hosting settings are managed through AWS.

---

## Running Locally

### Prerequisites

- Git
- Python 3
- Modern web browser
- Active AWS backend
- Configured API Gateway endpoint

### Clone the Repository

```bash
git clone https://github.com/MumukshaSharma/AWS-cloud-learning.git
```

### Navigate to the Project

```bash
cd AWS-cloud-learning
```

### Start a Local Development Server

From the directory containing index.html:

```bash
python3 -m http.server 5500
```

### Open the Application

```text
http://localhost:5500
```

Alternatively, the application can be opened
using the VS Code Live Server extension.

---

## Testing

### API Testing Using curl

Replace API_ID with the identifier of the
configured API Gateway instance.

```bash
curl -i -X POST \
  "https://<API_ID>.execute-api.ap-south-1.amazonaws.com/calculate" \
  -H "Content-Type: application/json" \
  -d '{"base": 2, "exponent": 3}'
```

### Verified API Response

```text
HTTP/2 200
content-type: application/json
```

```json
{
    "result": 8.0,
    "id": "8efbae91-2c1a-4ece-b783-a9eee0815ff8"
}
```

The API was successfully tested using curl.

Frontend-backend communication was subsequently
tested successfully through the browser.

### Recommended Test Cases

| Base | Exponent | Expected Result |
|---|---|---|
| 2 | 3 | 8 |
| 5 | 4 | 625 |
| 10 | 3 | 1000 |
| 2 | -2 | 0.25 |
| 7 | 0 | 1 |
| 0 | -1 | Error |
| 2.5 | 3 | Invalid Input |
| Empty | 3 | Missing Input |

---

## Challenges and Solutions

### 1. AWS Region Configuration

**Problem:**

AWS resources must be accessed through their
configured regional endpoints.

**Solution:**

Standardized the regional backend resources
to Asia Pacific (Mumbai), ap-south-1.

**Learning:**

AWS regional services require consistent
region configuration.

### 2. IAM AccessDeniedException

**Problem:**

Lambda was unable to perform the DynamoDB
PutItem operation.

**Root Cause:**

The required permission policy was not attached
to the actual Lambda execution role.

**Solution:**

Identified the active execution role using
the Lambda error logs and attached the
resource-specific DynamoDB permission policy.

**Learning:**

IAM permissions must be assigned to the
identity actually executing the operation.

### 3. Lambda Request Body Parsing

**Problem:**

Direct Lambda test events and API Gateway
events use different request structures.

**Solution:**

Implemented conditional JSON deserialization.

```python
if "body" in event:
    data = json.loads(event["body"])
else:
    data = event
```

**Learning:**

Lambda proxy integration forwards HTTP
request bodies as JSON-encoded strings.

### 4. DynamoDB Floating-Point Serialization

**Problem:**

Boto3 does not directly support Python float
values when writing DynamoDB items.

**Solution:**

Converted the calculated result into a string
before storing it.

```python
"result": str(result)
```

**Learning:**

Data types must be compatible with the
database serialization mechanism.

### 5. Browser CORS Failure

**Problem:**

The API returned HTTP 200 when tested using
curl, but browser requests failed.

**Solution:**

Configured CORS in API Gateway to allow
the required origins, methods, and headers.

**Learning:**

A successful backend API test does not
necessarily guarantee browser compatibility.

### 6. Asynchronous Frontend Communication

**Problem:**

The original calculator performed mathematical
calculations entirely within the browser.

**Solution:**

Replaced local calculations with asynchronous
HTTP requests to API Gateway.

**Learning:**

The Fetch API enables communication between
client-side applications and cloud backends.

### 7. Amplify npm Build Failure

**Problem:**

Amplify attempted to execute npm install,
resulting in the following error:

```text
npm error code ENOENT
Could not read package.json
```

**Root Cause:**

The application is a static website and
does not contain a package.json file.

**Solution:**

Replaced the default npm installation and
build commands with a static website
deployment configuration.

**Learning:**

Deployment pipelines must be configured
according to the application's technology stack.

### 8. Amplify Frontend File Discovery

**Problem:**

The Amplify build process failed to locate
the frontend files.

```text
cp: cannot stat 'index.html': No such file or directory
cp: cannot stat 'style.css': No such file or directory
```

**Solution:**

Corrected the frontend file availability
or build directory configuration so Amplify
could access the required deployment assets.

**Learning:**

Cloud build environments use files available
in the connected source repository, not
uncommitted files in the local environment.

---

## Security and Scalability

### Security

- Resource-specific IAM permissions.
- No embedded AWS access credentials.
- Temporary credentials through execution roles.
- Frontend and backend input validation.
- HTTPS API communication.
- Managed HTTPS frontend hosting.
- Generic backend error responses.
- Restricted CORS origins recommended for production.

The current API does not require user authentication.

Appropriate authorization and API throttling
should be considered before wider public usage.

### Scalability

| AWS Service | Scalability Capability |
|---|---|
| Lambda | Scales function execution with incoming requests |
| API Gateway | Managed HTTP request processing |
| DynamoDB | Managed database capacity and scaling options |
| Amplify | Managed static frontend delivery |
| CloudWatch | Centralized logging and metrics |

The architecture eliminates the requirement
for continuously running application servers.

Scaling remains subject to AWS service quotas
and configured resource limits.

---

## Cost Considerations

The application uses a consumption-based
serverless architecture.

| Service | Potential Billing Factors |
|---|---|
| Lambda | Invocations and execution duration |
| API Gateway | HTTP API requests |
| DynamoDB | Database operations and storage |
| Amplify | Build usage, hosting, and data transfer |
| CloudWatch | Log ingestion, storage, and monitoring |
| IAM | Standard IAM roles and policies have no additional charge |

AWS usage charges may apply depending on
resource consumption and account eligibility.

Billing alerts, API throttling, and appropriate
log retention policies are recommended.

---

## Implementation Status

| Component | Status |
|---|---|
| Frontend Development | Completed |
| AWS Lambda | Completed |
| Amazon DynamoDB | Completed |
| AWS IAM | Completed |
| Amazon API Gateway | Completed |
| Amazon CloudWatch Logging | Available |
| CORS Configuration | Completed |
| Frontend-Backend Integration | Completed |
| API Testing | Successful |
| Local Browser Testing | Successful |
| AWS Amplify Deployment | Completed |
| GitHub Repository Integration | Completed |
| Advanced Monitoring | Future Enhancement |
| API Authentication | Future Enhancement |

---

## Future Enhancements

- Display previous calculation records.
- Implement a GET endpoint for calculation history.
- Add support for decimal inputs.
- Improve mathematical precision.
- Implement user authentication.
- Configure API throttling.
- Add CloudWatch alarms and dashboards.
- Configure automated backend deployment.
- Implement infrastructure as code.
- Add automated unit and integration tests.

---

## Learning Outcomes

This project provided practical experience with:

### Cloud Computing

- AWS cloud computing fundamentals.
- Serverless architecture.
- Event-driven computing.
- Managed cloud services.
- Cloud resource configuration.

### Backend Development

- Python-based serverless functions.
- REST-style HTTP API design.
- JSON serialization and deserialization.
- Exception handling.
- AWS SDK integration using Boto3.

### Database Management

- NoSQL database operations.
- DynamoDB partition keys.
- Persistent data storage.
- UUID-based record identification.

### Cloud Security

- IAM execution roles.
- Identity-based permission policies.
- Least-privilege access control.
- Service-to-service authorization.
- Cross-Origin Resource Sharing.

### Deployment and Monitoring

- GitHub repository integration.
- Continuous deployment concepts.
- AWS Amplify Hosting.
- Static website build configuration.
- CloudWatch logging and monitoring.
- Cloud infrastructure troubleshooting.

### Frontend Development

- Asynchronous JavaScript programming.
- Fetch API integration.
- DOM manipulation.
- Client-side validation.
- Frontend-backend communication.

---

## Author

**Mumuksha Sharma**

B.Tech Computer Science and Engineering (Data Science)

- GitHub: [MumukshaSharma](https://github.com/MumukshaSharma)
- Repository: [AWS-cloud-learning](https://github.com/MumukshaSharma/AWS-cloud-learning)

---

Built as a practical AWS cloud learning project demonstrating
serverless full-stack application development, cloud infrastructure
integration, deployment, security, and monitoring.
