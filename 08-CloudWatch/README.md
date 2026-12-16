# Amazon CloudWatch

## Overview

Amazon CloudWatch is a monitoring and observability
service used to collect metrics, logs, and operational
information from AWS resources and applications.

## Key Concepts

- CloudWatch Metrics.
- CloudWatch Logs.
- Log Groups and Log Streams.
- CloudWatch Alarms.
- CloudWatch Dashboards.
- Log Retention Policies.
- Application Monitoring.
- CloudWatch Logs Insights.

## Practical Implementation

Used Lambda execution logs to troubleshoot backend
issues in the serverless power calculator project.

### Lambda Log Group

```
/aws/lambda/powerCalculatorFunction
```

### Important Lambda Metrics

| Metric | Description |
|---|---|
| Invocations | Number of function executions |
| Duration | Function execution time |
| Errors | Number of failed executions |
| Throttles | Requests limited by concurrency |
| ConcurrentExecutions | Simultaneous function executions |

## Learning Outcomes

- Understood application logging and monitoring.
- Explored Lambda execution logs.
- Identified IAM authorization errors.
- Understood backend exception troubleshooting.
- Explored performance and resource monitoring.

## Use Cases

- Application debugging.
- Infrastructure monitoring.
- Performance analysis.
- Error detection.
- Automated alerts.

## Learning Resources

- [Amazon CloudWatch Documentation](https://docs.aws.amazon.com/cloudwatch/)
- M Prashant - AWS tutorials
- Tiny Technical Tutorials
- ChatGPT and Google Gemini
