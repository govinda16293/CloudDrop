# CloudDrop — UCS531 Cloud Computing submission

Ashish Bajaj (1024030096) · Govind (1024030968) · Lab group 3C14 · Submitted to Prof. Anil Singh

| # | Deliverable | Where |
|---|---|---|
| 1 | Project proposal (problem statement and objectives) | `1_Project_Proposal.pdf` (1 page) |
| 2 | System architecture diagram | `2_Architecture_Diagram.pdf` and `2_Architecture_Diagram.png` |
| 3 | Cloud deployment with demonstration | Live on AWS: https://d1t82n20eqxrkk.cloudfront.net (demo script below) |
| 4 | Source code with README | https://github.com/govinda16293/CloudDrop (all links: `GitHub_and_Cloud_Deployment_Links.pdf`) |
| 5 | Project report with screenshots (max 5 pages) | `5_Project_Report.pdf` (5 pages including title page) |

## Cloud deployment (AWS, region ap-southeast-2, Sydney)

- Live app: https://d1t82n20eqxrkk.cloudfront.net
- CloudFormation stack `clouddrop`: https://ap-southeast-2.console.aws.amazon.com/cloudformation/home?region=ap-southeast-2#/stacks
- CloudWatch dashboard: https://ap-southeast-2.console.aws.amazon.com/cloudwatch/home?region=ap-southeast-2#dashboards:name=clouddrop-overview

Services: CloudFront, S3, Cognito, API Gateway, Lambda (Python 3.14), DynamoDB, CloudWatch, deployed as one AWS SAM / CloudFormation template.

## Demonstration script

1. Open the live app; show that a non-Thapar e-mail is refused at sign-up.
2. Sign in; upload a PDF tagged UCS531, semester 5; it appears in the Library.
3. Search by tag, click the UCS531 shortcut, sort by most downloaded, download the file; the count rises.
4. Open the Dashboard: totals and live CloudWatch metrics.
5. In the AWS console (Sydney): the CloudFormation stack and its resources, the DynamoDB table, the S3 buckets, the Cognito user pool and the CloudWatch dashboard.
