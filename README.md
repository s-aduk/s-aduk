<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/hero-dark.svg">
  <img src="assets/readme/hero-light.svg" alt="Stephen Adu Kwarteng. Cloud Engineer and AWS Serverless Developer. Building and shipping cost-efficient, event-driven systems and LLM backends." width="100%">
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/stephen-adu-kwarteng"><img src="https://img.shields.io/badge/LinkedIn-0F1B2D?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://s-aduk.github.io/"><img src="https://img.shields.io/badge/Portfolio-0F1B2D?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
  <a href="mailto:sadukwarteng7@gmail.com"><img src="https://img.shields.io/badge/Email-0F1B2D?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/AWS_Certified-Cloud_Practitioner-2F5BEA?style=for-the-badge&logo=amazonwebservices&logoColor=white&labelColor=0F1B2D" alt="AWS Certified Cloud Practitioner">
</p>

<br>

I'm a cloud engineer who came from banking operations. I build event-driven systems on AWS, and I care about IAM, cost, and what happens when traffic spikes.

Having worked inside a bank, I design for the things finance teams lose sleep over: money moving under load, audit trails, and alerts that arrive while they still matter. Computer Science, KNUST.

<table>
  <tr>
    <td width="33%" valign="top"><b>Fintech-grade</b><br><sub>Fraud detection pipeline presented at the MTN MoMo fintech lab</sub></td>
    <td width="33%" valign="top"><b>Serverless end to end</b><br><sub>API, queues, data, alerts and infrastructure as code, all on AWS</sub></td>
    <td width="33%" valign="top"><b>Remote-ready</b><br><sub>Full-time roles and freelance engagements, EMEA hours</sub></td>
  </tr>
</table>

## What I do

<table>
  <tr>
    <td width="56" align="center"><img src="assets/readme/icons/bolt.svg" width="28" alt=""></td>
    <td><b>Serverless backends</b><br>Lambda, API Gateway, SQS, SNS, DynamoDB and Step Functions, designed so each part can fail or scale on its own.</td>
  </tr>
  <tr>
    <td align="center"><img src="assets/readme/icons/spark.svg" width="28" alt=""></td>
    <td><b>LLM backends</b><br>Serverless APIs that put language models behind queues, with cost and latency measured, not guessed.</td>
  </tr>
  <tr>
    <td align="center"><img src="assets/readme/icons/window.svg" width="28" alt=""></td>
    <td><b>Web apps on top</b><br>Next.js and TypeScript frontends wired to those backends.</td>
  </tr>
  <tr>
    <td align="center"><img src="assets/readme/icons/layers.svg" width="28" alt=""></td>
    <td><b>Infrastructure as Code</b><br>AWS SAM and CloudFormation, so every environment is repeatable.</td>
  </tr>
</table>

## Selected work

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>SentryNode</h3>
      <sub>Fraud detection</sub>
      <p>Scores transactions and flags anomalies under burst load. API Gateway takes the request, SQS holds the load, Lambda scores the risk, DynamoDB stores state, SNS sends the alert.</p>
      <img src="https://skillicons.dev/icons?i=python,aws&theme=dark" height="32" alt="Python, AWS"><br><br>
      <a href="https://github.com/s-aduk/sentrynode-fraud-engine"><b>View repository</b></a>
    </td>
    <td width="33%" valign="top">
      <h3>Smart Cafe</h3>
      <sub>Commerce platform</sub>
      <p>Ordering and commerce on Next.js, TypeScript and AWS serverless, with PostgreSQL/Prisma, DynamoDB and async queues.</p>
      <img src="https://skillicons.dev/icons?i=nextjs,ts,postgres,prisma,aws&theme=dark" height="32" alt="Next.js, TypeScript, PostgreSQL, Prisma, AWS"><br><br>
      <a href="https://github.com/s-aduk/ubuntu-smart-cafe"><b>View repository</b></a>
    </td>
    <td width="33%" valign="top">
      <h3>MediFind</h3>
      <sub>Health tech</sub>
      <p>Real-time pharmacy medicine finder: Lambda, DynamoDB for live inventory, Next.js, and a Cognito/JWT authorizer.</p>
      <img src="https://skillicons.dev/icons?i=nextjs,react,ts,aws&theme=dark" height="32" alt="Next.js, React, TypeScript, AWS"><br><br>
      <a href="https://github.com/s-aduk/MediFind"><b>View repository</b></a>
    </td>
  </tr>
</table>

## How I build

<table>
  <tr><td width="56" align="center"><img src="assets/readme/icons/shield.svg" width="28" alt=""></td><td><b>Least-privilege IAM by default.</b> Every function gets only the permissions it uses.</td></tr>
  <tr><td align="center"><img src="assets/readme/icons/coin.svg" width="28" alt=""></td><td><b>Cost is a design input.</b> Pay-per-request services, scale to zero, and a known cost per request.</td></tr>
  <tr><td align="center"><img src="assets/readme/icons/wave.svg" width="28" alt=""></td><td><b>Built for the spike.</b> Queues absorb bursts and failed messages are retried, never lost silently.</td></tr>
  <tr><td align="center"><img src="assets/readme/icons/eye.svg" width="28" alt=""></td><td><b>Observable from day one.</b> Structured logs and CloudWatch metrics before the first deploy.</td></tr>
  <tr><td align="center"><img src="assets/readme/icons/check.svg" width="28" alt=""></td><td><b>Tested.</b> Business rules covered in pytest; deploys go through SAM.</td></tr>
</table>

## Toolkit

<p>
  <img src="https://skillicons.dev/icons?i=aws,python,ts,js,nextjs,react,nodejs&theme=dark" height="44" alt="AWS, Python, TypeScript, JavaScript, Next.js, React, Node.js"><br>
  <img src="https://skillicons.dev/icons?i=postgres,prisma,docker,git,githubactions,linux&theme=dark" height="44" alt="PostgreSQL, Prisma, Docker, Git, GitHub Actions, Linux">
</p>

<sub><b>AWS:</b> Lambda, API Gateway, SQS, SNS, DynamoDB, Step Functions, S3, IAM, Cognito, CloudWatch, Amplify, SAM / CloudFormation</sub>

<br>

---

<p align="center">
  <b>Have a system that needs to scale without the bill scaling with it?</b><br>
  <sub>Reach me on <a href="https://www.linkedin.com/in/stephen-adu-kwarteng">LinkedIn</a> or at <a href="mailto:sadukwarteng7@gmail.com">sadukwarteng7@gmail.com</a>. Based in Kumasi, Ghana.</sub>
</p>
