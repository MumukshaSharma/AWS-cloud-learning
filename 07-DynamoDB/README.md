# Amazon DynamoDB

## Overview

Amazon DynamoDB is a fully managed NoSQL database service
designed for scalable and low-latency data storage.

It supports key-value and document-based data models.

## Key Concepts

- Tables, Items, and Attributes.
- Partition Keys and Sort Keys.
- Primary Keys.
- Global Secondary Indexes (GSI).
- Local Secondary Indexes (LSI).
- On-Demand and Provisioned Capacity.
- Query and Scan Operations.
- Time to Live (TTL).
- Eventually Consistent and Strongly Consistent Reads.

## Practical Implementation

Created a DynamoDB table to store calculation history
for the serverless power calculator.

| Configuration | Value |
|---|---|
| Table Name | calculationHistory |
| Partition Key | id |
| Key Type | String |
| Region | ap-south-1 |

### Example Item

```json
{
    "id": "generated-uuid",
    "base": 2,
    "exponent": 3,
    "result": "8.0",
    "timestamp": "UTC timestamp"
}
```

## Learning Outcomes

- Understood NoSQL database architecture.
- Created a table with a partition key.
- Integrated DynamoDB with Lambda using Boto3.
- Performed PutItem operations.
- Configured IAM permissions for database access.
- Understood DynamoDB data type compatibility.

## Learning Resources

- [Amazon DynamoDB Documentation](https://docs.aws.amazon.com/dynamodb/)
- M Prashant - AWS tutorials
- Tiny Technical Tutorials
- ChatGPT and Google Gemini
