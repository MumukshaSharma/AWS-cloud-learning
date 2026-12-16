# AWS Lambda

## Overview

AWS Lambda is a serverless computing service that executes
code in response to events without requiring developers
to provision or manage servers.

## Key Concepts

- Serverless Computing.
- Lambda Functions.
- Runtime Environments.
- Event-Driven Architecture.
- Function Handlers.
- Execution Roles.
- Triggers and Event Sources.
- Memory and Timeout Configuration.
- Cold Starts and Warm Starts.
- Concurrent Executions.

## Basic Python Example

```python
def lambda_handler(event, context):
    return {
        "statusCode": 200,
        "body": "Hello from AWS Lambda!"
    }
```

## Practical Implementation

Implemented a serverless power calculator using Python.

The Lambda function:

- Receives requests from API Gateway.
- Validates user inputs.
- Performs mathematical calculations.
- Stores results in DynamoDB using Boto3.
- Returns structured JSON responses.
- Handles exceptions and publishes execution logs.

## Integrated Services

- Amazon API Gateway
- Amazon DynamoDB
- AWS IAM
- Amazon CloudWatch

## Learning Resources

- [AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/)
- M Prashant - AWS tutorials
- Tiny Technical Tutorials
- ChatGPT and Google Gemini - Implementation and debugging
```
