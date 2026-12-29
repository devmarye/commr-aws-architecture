# Commr | Building an AI writing assistant on AWS

**Mary Eleke** · AWS development and solution architecture · [Commr](https://getcommr.com) · [GitHub](https://github.com/devmarye)

I built Commr for the moment when you've read a post, have something to say, and can't quite find the words. Commr uses the conversation and your writing preferences to suggest three replies. You decide what to edit, copy and publish.

My work covered the iOS experience, the serverless API, integration with Anthropic Claude through Amazon Bedrock, and the infrastructure behind the application. Two questions shaped the design. How could I give users useful choices while keeping them in control? And how would I know whether a sensitive operation like account deletion had actually finished?

## One post, three ways into the conversation

<table>
<tr><th>1 · Set a voice</th><th>2 · Review the drafts</th></tr>
<tr><td align="center"><img src="assets/voice.png" width="285" alt="Your Voice screen with Professional selected and editable personality and background fields"></td><td align="center"><img src="assets/replies.png" width="285" alt="A post about kindness at work with three comment ideas, copy controls and a More Ideas button"></td></tr>
</table>

In the example above, the author writes about how people remember the way a colleague made them feel. One draft connects consistency to trust. Another asks the author what they remember about a particular person. The third offers a first-person reflection.

That third option illustrates a risk. A sentence can sound convincing while describing an experience the user never had. I kept the post visible beside the drafts and left publication to the user. They can copy a suggestion, change it, ask for more ideas or discard all three.

<!-- optional: share-extension -->
## How a request moves through AWS

![Logical architecture showing iOS sign-in through Cognito and a request through API Gateway and Lambda to Bedrock, with DynamoDB for application state](assets/architecture.png)


1. **Capture context.** The user supplies a post directly or through the iOS share extension. A parent comment changes who the reply addresses. The user's tone helps shape how it reads.
2. **Handle identity and requests.** Amazon Cognito handles sign-in. The app calls a REST API exposed through Amazon API Gateway. Lambda handles the application logic, keeping the model integration on the server.
3. **Generate drafts.** The backend sends the relevant context to Claude through Amazon Bedrock. DynamoDB stores application state. The model's job is to propose text.
4. **Return control.** The app displays the three suggestions. Selecting **More Ideas** initiates another generation. Copying an existing suggestion requires no new model response.

<!-- optional: api -->

### REST API Design and Integration

I implemented a REST API using Amazon API Gateway to
provide a communication layer between the mobile
application and the serverless backend.

The API supports multiple application features, including
comment generation, user profiles, credit management,
notifications and feedback.

The POST /generate-comment endpoint uses a Cognito
authorizer to validate authenticated requests before
invoking the backend Lambda function through Lambda
proxy integration.

![API Gateway Method Execution](assets/api.png)

*Figure 2 — Amazon API Gateway method execution showing
Cognito authorization and Lambda proxy integration for
the comment generation endpoint.*
## Where the architecture earns its complexity

| Choice | What it gives Commr | What I have to manage |
| --- | --- | --- |
| Lambda behind a REST API | I can change generation logic without shipping a new iOS build. | Installed clients still need a compatible response. |
| Bedrock in the interactive request | The user sees suggestions in the same screen where they supplied the post. | Model latency contributes directly to the wait. Repeated generations also consume inference capacity. |
| DynamoDB with secondary indexes | The application can look up records using more than one key pattern. | Each additional index can add storage and write cost. |
| Manual publishing | The user reviews text in context and controls their social account. | Copying the final reply adds a step. |

## The harder failure case: deleting an account

Suppose the backend removes a user's application records and then loses contact with the identity provider. The next request can't safely infer that deletion finished just because the records are gone. The identity might still exist.

I implemented a deletion journal that records progress across steps. The workflow can use that state to identify unfinished work on a retry. It also gives me a way to investigate a request after the mobile session ends.

For release verification, I look for three independent signals on a disposable account. The journal must show completion, the Cognito identity must be absent, and the logs must show no unresolved retry. The updated implementation passed local tests. Provider-backed confirmation for that revision was still outstanding at the audit date.

## Infrastructure and release evidence

I defined the serverless infrastructure with AWS SAM and CloudFormation. The December 2026 repository audit counted **23 Lambda functions, 22 REST API operations, 7 DynamoDB tables and 6 global secondary indexes**. These counts describe the definitions in source control. They don't establish which revision is currently deployed.

<!-- optional: stack -->
### Infrastructure as Code

I provisioned and managed Commr's backend infrastructure
using AWS SAM and AWS CloudFormation, enabling repeatable
and version-controlled infrastructure deployments.

The backend CloudFormation stack manages 83 resources,
including Lambda functions, IAM roles, invocation
permissions, Cognito user pools and DynamoDB tables.

Defining infrastructure as code allowed me to manage
application dependencies, maintain consistent resource
configurations and simplify infrastructure updates.

![CloudFormation Resources](assets/stack.png)

*Figure 3 — AWS CloudFormation stack showing a selection
of provisioned resources and their deployment statuses.*

| Verification | December 2026 result |
| --- | ---: |
| Backend tests passed | 617 |
| Mobile tests passed | 180 |
| **Total tests passed** | **797 across 41 files** |
| TypeScript projects passing checks | 3 of 3 |

Deployment records showed successful production AWS deployments and an iOS over-the-air update. The audit did not confirm live deployment parity or App Store availability.

<!-- optional: tests -->
## Testing and Quality Assurance

I implemented automated testing across Commr's backend
services and mobile application using Vitest.

The test suites validate application behaviour, business
rules, transaction integrity and failure scenarios.

### Backend Testing

Backend testing includes:

- Credit allocation and consumption
- Subscription and purchase lifecycle events
- Refund and reversal handling
- Duplicate financial transaction prevention
- Referral reward eligibility
- Credit migration and ledger consistency

![Backend Test Results](assets/backend-tests.png)

*Figure 5 — Backend automated testing results showing
617 passing tests across 31 test files.*

### Mobile Application Testing

Mobile testing includes:

- Authentication and application initialization
- Account deletion workflows
- Social media content extraction
- Share extension functionality
- Subscription purchase handling
- Referral rewards and user interface behaviour

![Mobile Test Results](assets/mobile-tests.png)

*Figure 6 — Mobile application testing results showing
180 passing tests across 10 test files.*

### Test Results Summary

| Metric | Backend | Mobile | Total |
|--------|---------|--------|-------|
| Test Files | 31 | 10 | 41 |
| Tests Passed | 617 | 180 | 797 |
| Failed Tests | 0 | 0 | 0 |

All 797 automated tests passed during the December
2026 validation run.
## What I would measure next

I would start with the time between tapping **More Ideas** and seeing three usable drafts. I'd compare the median and 95th percentile with the time spent in the model call. If the slowest requests spend most of their time in inference, tuning Lambda memory alone is unlikely to improve the experience. If the gap is mostly outside inference, I'd look at API latency and client rendering first.

<!-- optional: monitoring -->
### Monitoring and Observability

I used Amazon CloudWatch to monitor the execution
behaviour of the comment generation Lambda function,
tracking invocation counts, execution duration, errors,
throttling and concurrency.

![CloudWatch Metrics](assets/monitoring.png)

*Figure 4 — CloudWatch metrics captured during a
July–August 2026 observation period.*

| Performance Metric | Observed Result |
|---|---:|
| Total Invocations | 20 |
| Average Execution Duration | 4.29 seconds |
| Minimum Execution Duration | 3.17 seconds |
| Maximum Execution Duration | 5.44 seconds |
| Execution Errors | 0 |
| Throttles | 0 |

These results provided an initial performance baseline
under low-volume workloads. Further load testing would
be required to evaluate performance under sustained
concurrent traffic.

#### Performance Optimization Opportunities

- Measure Amazon Bedrock inference latency independently.
- Evaluate Lambda memory configurations against execution costs.
- Monitor p95 and p99 execution durations.
- Implement CloudWatch alarms for abnormal error rates
  and execution duration.
[Engineering notes — API behaviour, failure scenarios and release checks](docs/engineering.md)

---

**Mary Eleke** · AWS Certified Developer – Associate · AWS Certified Solutions Architect – Associate

Commr is a commercial application. This case study shares design decisions and verification results while keeping the source code private.
