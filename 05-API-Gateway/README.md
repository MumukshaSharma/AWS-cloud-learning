# Amazon API Gateway

## Overview

Amazon API Gateway is a managed service for creating,
publishing, maintaining, and securing APIs.

It acts as an interface between client applications
and backend services.

## Key Concepts

- HTTP APIs.
- REST APIs.
- WebSocket APIs.
- HTTP Methods: GET, POST, PUT, DELETE.
- Routes and Integrations.
- Deployment Stages.
- Lambda Proxy Integration.
- Request and Response Handling.
- Cross-Origin Resource Sharing (CORS).
- Authentication and Throttling.

## Practical Implementation

Created an HTTP API for the serverless power calculator.

| Configuration | Value |
|---|---|
| API Name | powerCalculatorAPI |
| API Type | HTTP API |
| Method | POST |
| Route | /calculate |
| Integration | AWS Lambda |
| Region | ap-south-1 |

### Example Request

```json
{
    "base": 2,
    "exponent": 3
}
```

### Example Response

```json
{
    "result": 8.0,
    "id": "generated-uuid"
}
```

## Learning Outcomes

- Established frontend-backend communication.
- Configured Lambda integration.
- Tested HTTP requests using curl.
- Configured CORS for browser compatibility.
- Understood API request and response structures.

## Learning Resources

- [Amazon API Gateway Documentation](https://docs.aws.amazon.com/apigateway/)
- M Prashant - AWS tutorials
- Tiny Technical Tutorials
- ChatGPT and Google Gemini
