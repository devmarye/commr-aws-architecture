# Commr — AI-Powered Mobile Application on AWS

A technical case study of building a cloud-native, AI-powered
mobile application using AWS serverless technologies.

**Developer:** Mary Eleke  
**Website:** https://getcommr.com  
**Role:** Software & Cloud Engineer  
**Project Type:** Independent Commercial Product

## Overview

Commr is an AI-powered mobile application that helps users
generate thoughtful, contextually relevant social media
comments and replies.

I independently designed and developed Commr, taking ownership
of application architecture, backend development, cloud
infrastructure, AI integration, authentication, testing and
deployment.

## Technology Stack

| Category | Technology |
|----------|------------|
| Compute | AWS Lambda |
| API Management | Amazon API Gateway |
| Database | Amazon DynamoDB |
| Generative AI | Amazon Bedrock |
| Foundation Model | Anthropic Claude |
| Authentication | Amazon Cognito |
| Authorization | AWS IAM |
| Messaging | Amazon SQS |
| Infrastructure as Code | AWS SAM, CloudFormation |
| Monitoring | Amazon CloudWatch |
| Distributed Tracing | AWS X-Ray |

## System Architecture

Commr uses a serverless architecture designed to support
variable workloads while minimizing infrastructure management
overhead.

The backend exposes REST APIs through Amazon API Gateway,
with AWS Lambda handling application logic and DynamoDB
providing persistent data storage.

Amazon Bedrock provides access to Anthropic Claude for
contextual response generation.

## AI-Powered Response Generation

The application processes:

- Original social media post content
- Parent comments, where applicable
- User-selected communication tone

The AI generates three contextual response suggestions,
allowing users to review, edit and select their preferred
response before publishing.

## Engineering Highlights

- Developed serverless REST APIs using Lambda and API Gateway.
- Integrated Amazon Bedrock and Anthropic Claude.
- Implemented authentication using Amazon Cognito.
- Implemented asynchronous processing using SQS and
  dead-letter queues.
- Provisioned cloud infrastructure using AWS SAM.
- Implemented structured logging and distributed tracing
  using CloudWatch and AWS X-Ray.
- Developed automated tests for application reliability.
- Implemented account deletion and data privacy workflows.

## Engineering Challenge — Reliable Account Deletion

Account deletion required coordinating operations across
multiple AWS services while handling potential partial failures.

I implemented a deletion workflow with persistent progress
tracking and retry handling to support recovery from
incomplete operations.

I validated the workflow by confirming successful deletion,
removal of the Cognito identity and the absence of unresolved
deletion errors in application logs.

## About the Developer

**Mary Eleke**

AWS Certified Solutions Architect – Associate  
AWS Certified Developer – Associate

[GitHub](https://github.com/devmarye) |
[Commr](https://getcommr.com)

---

## Source Code

Commr is a proprietary commercial application. This repository
documents its architecture, engineering decisions and
implementation practices while keeping the application
source code private.
