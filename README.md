<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/hero-dark.svg">
  <img src="assets/readme/hero-light.svg" alt="Stephen Adu Kwarteng. Cloud Engineer and AWS Serverless Developer. Building and shipping cost-efficient, event-driven systems and LLM backends." width="100%">
</picture>

<p>
  <a href="https://www.linkedin.com/in/stephen-adu-kwarteng">LinkedIn</a> &nbsp;/&nbsp;
  <a href="https://s-aduk.github.io/">Portfolio</a> &nbsp;/&nbsp;
  <a href="mailto:sadukwarteng7@gmail.com">sadukwarteng7@gmail.com</a>
</p>

## About

I'm a cloud engineer who came from banking operations. I build event-driven systems on AWS, and I care about IAM, cost, and what happens when traffic spikes.

Computer Science, KNUST. AWS Certified Cloud Practitioner.

## What I do

| | |
|---|---|
| **Serverless backends** | Lambda, API Gateway, SQS, SNS, DynamoDB and Step Functions, designed so each part can fail or scale on its own |
| **LLM backends** | Serverless APIs that put language models behind queues, with cost and latency measured, not guessed |
| **Web apps on top** | Next.js and TypeScript frontends wired to those backends |
| **Infrastructure as Code** | AWS SAM / CloudFormation, so every environment is repeatable |

## How I build

- **Least-privilege IAM by default.** Every function gets only the permissions it uses.
- **Cost is a design input.** Pay-per-request services, scale to zero, and a known cost per request.
- **Built for the spike.** Queues absorb bursts, retries go to dead-letter queues, nothing is lost silently.
- **Observable from day one.** Structured logs, CloudWatch metrics and alarms before the first deploy.
- **Tested.** Unit tests in pytest for business rules; deploys go through SAM.

## Selected work

### SentryNode
Fraud detection pipeline that scores transactions and flags anomalies under burst load.
API Gateway takes the request, SQS holds the load, Lambda scores the risk, DynamoDB stores state, SNS sends the alert.

`Python` `AWS SAM` `API Gateway` `SQS` `Lambda` `DynamoDB` `SNS` &nbsp; [Repository](https://github.com/s-aduk/sentrynode-fraud-engine)

### Smart Cafe
Commerce platform on Next.js, TypeScript and AWS serverless, with PostgreSQL/Prisma, DynamoDB and async queues.

`Next.js` `TypeScript` `Lambda` `PostgreSQL` `Prisma` `DynamoDB` `SQS` &nbsp; [Repository](https://github.com/s-aduk/ubuntu-smart-cafe)

### MediFind
Real-time pharmacy medicine finder: Lambda, DynamoDB for live inventory, Next.js, and a Cognito/JWT authorizer.

`Lambda` `API Gateway` `DynamoDB` `Cognito` `Next.js` &nbsp; [Repository](https://github.com/s-aduk/MediFind)

## Stack

**AWS:**  Lambda, API Gateway, SQS, SNS, DynamoDB, Step Functions, S3, IAM, Cognito, CloudWatch, Amplify, SAM / CloudFormation  
**Languages:** Python, TypeScript, JavaScript, SQL  
**Web and data:** Next.js, React, Node.js, PostgreSQL, Prisma  
**Tooling:** Git, GitHub Actions, Docker, Linux

## Work with me

Open to remote full-time roles and freelance work. Based in Kumasi, Ghana.
The fastest way to reach me is [LinkedIn](https://www.linkedin.com/in/stephen-adu-kwarteng) or [email](mailto:sadukwarteng7@gmail.com).
