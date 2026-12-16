# AWS Amplify

## Overview

AWS Amplify provides tools and managed infrastructure
for developing, deploying, and hosting web applications.

Amplify Hosting supports Git-based deployment workflows
and managed HTTPS hosting.

## Key Concepts

- Managed Frontend Hosting.
- GitHub Repository Integration.
- Continuous Integration and Deployment.
- Build Configuration.
- Deployment Artifacts.
- Environment Variables.
- Custom Domains.
- HTTPS Hosting.

## Practical Implementation

Used AWS Amplify to deploy the frontend of the
serverless power calculator.

The application was developed using plain HTML,
CSS, and JavaScript without npm dependencies.

## Deployment Workflow

```mermaid
flowchart LR
    A[Local Development]
    B[GitHub Repository]
    C[AWS Amplify]
    D[Live HTTPS Website]

    A --> B --> C --> D
```

## Challenges Encountered

- Default npm build commands failed because the project
  did not contain a package.json file.
- Incorrect build paths prevented Amplify from locating
  frontend files.
- Configured the deployment process for a static website.

## Learning Outcomes

- Connected a GitHub repository to Amplify.
- Understood cloud-based build environments.
- Configured static website deployment.
- Explored automated frontend deployment.
- Resolved deployment configuration errors.

## Learning Resources

- [AWS Amplify Documentation](https://docs.aws.amazon.com/amplify/)
- M Prashant - AWS tutorials
- Tiny Technical Tutorials
- ChatGPT and Google Gemini - Deployment troubleshooting
