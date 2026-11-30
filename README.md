# CloudDrop

A serverless library on AWS where Thapar students share notes, lab manuals,
slides and question papers. UCS531 Cloud Computing project, Thapar Institute of
Engineering and Technology.

**Live on AWS:** https://d1t82n20eqxrkk.cloudfront.net (stack `clouddrop`, region `ap-southeast-2`, Sydney)
**Source:** https://github.com/govinda16293/CloudDrop
**Submission files:** [`submission/`](submission) — proposal, architecture diagram, 5-page report

Students sign in with their `@thapar.edu` e-mail, upload a file once, tag it with
its subject code, semester and type, and everyone on campus can find it next
semester too. There is no server to maintain: every part is a managed AWS
service that runs only when someone uses it.

## Architecture on AWS

```mermaid
flowchart LR
    U[Student browser<br/>React app]
    subgraph AWS["AWS, region ap-southeast-2 (Sydney)"]
        CF[CloudFront<br/>HTTPS + caching]
        SITE[(S3 site bucket<br/>private)]
        COG[Cognito user pool<br/>@thapar.edu only]
        PRE[Lambda: pre sign-up<br/>domain check]
        API[API Gateway REST<br/>Cognito authorizer, throttling]
        FN[Lambda: files<br/>upload, search, download, delete]
        ADM[Lambda: admin<br/>statistics]
        DDB[(DynamoDB<br/>file details)]
        S3[(S3 files bucket<br/>private, versioned)]
        CW[CloudWatch<br/>logs, metrics, dashboard, alarm]
    end
    U -- "1. load site" --> CF --> SITE
    U -- "2. sign in" --> COG
    COG -. "on sign-up" .-> PRE
    U -- "3. /api/* + ID token" --> CF --> API
    API -- "verify token" --> COG
    API --> FN
    API --> ADM
    FN --> DDB
    FN -- "pre-sign" --> S3
    U == "4. file bytes, pre-signed URL" ==> S3
    FN -.-> CW
```

| Concern | AWS service |
|---|---|
| Hosting and CDN | S3 (private site bucket) behind CloudFront, HTTPS |
| Sign-in | Cognito user pool; a pre-sign-up Lambda accepts only `@thapar.edu` |
| Application logic | API Gateway (REST, Cognito authorizer, throttling) calling Python 3.14 Lambda functions |
| File details | DynamoDB (on-demand) |
| Files | Private, versioned S3 bucket; uploads and downloads use 5-minute pre-signed URLs |
| Monitoring | CloudWatch logs, metrics, an alarm on API 5xx errors, and the `clouddrop-overview` dashboard |
| Infrastructure as code | One AWS SAM template, `infra/template.yaml` |

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the design and
[docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) for operating it.

## Screenshots (live AWS deployment)

| | |
|---|---|
| ![Sign-in](docs/screenshots/1-sign-in.webp) Sign-in (Cognito, `@thapar.edu` only) | ![Library](docs/screenshots/2-library.webp) Library with search, filters and sort |
| ![Upload](docs/screenshots/3-upload.webp) Upload straight to S3 | ![Dashboard](docs/screenshots/5-dashboard-cloudwatch.webp) Admin dashboard with CloudWatch metrics |

## Features

| Area | What students can do |
|---|---|
| Accounts | Sign up with a campus e-mail only, confirm with the code Cognito e-mails, sign in, reset a forgotten password |
| Upload | Drag and drop a PDF, Word or PowerPoint file (up to 25 MB) straight to S3, with title, subject code, semester, type, tags and description |
| Library | Search title, tags, file name and uploader; filter by subject, semester and type; sort by newest, most downloaded or title |
| Shortcuts | One-click popular-subject filters and live totals (files, subjects, downloads) |
| Sharing | Every search lives in the address (`#/library?subject=UCS531`), so a link opens the same results |
| Files | Download through a short-lived pre-signed S3 link; download counts |
| My uploads | See and delete your own files |
| Dashboard (admins) | Totals, files by subject, type and semester, most downloaded, latest uploads, and API and Lambda metrics from CloudWatch |

### Second deployment: multi-cloud

The same frontend also runs on a second stack, built while AWS account
verification was pending, which adds saved files, reports, an activity log,
live updates and a PDF analyser:

| Concern | Service |
|---|---|
| Hosting | Google Cloud Firebase Hosting, https://clouddrop-473512.web.app (mirror: https://clouddrop-five.vercel.app) |
| Sign-in, database, files, live updates | Supabase (Auth, PostgreSQL with Row Level Security, Storage, Realtime) |
| PDF analyser | Azure App Service, https://clouddrop-analyzer-gp24.azurewebsites.net |

The frontend picks its backend at start-up: Supabase when its build variables
are set, otherwise `/config.json` (AWS Cognito or local mode). See
[docs/LIVE_DEPLOYMENT.md](docs/LIVE_DEPLOYMENT.md) and
[docs/GOOGLE_CLOUD.md](docs/GOOGLE_CLOUD.md).

## Cloud computing concepts (UCS531)

| Topic | Where it appears |
|---|---|
| Service models | AWS managed services (Lambda = FaaS, S3/DynamoDB/Cognito = managed PaaS); students use CloudDrop as SaaS |
| Serverless computing | No provisioned servers: API Gateway invokes Lambda per request, scaling to zero |
| Object storage | Private, versioned S3 bucket; browser uploads and downloads directly with pre-signed URLs |
| Cloud databases | DynamoDB (NoSQL, on-demand); PostgreSQL in the second deployment |
| Identity and access management | Cognito user pool and groups, API Gateway authorizer, least-privilege IAM roles per Lambda |
| Content delivery | CloudFront in front of S3 and API Gateway |
| Infrastructure as code | The whole AWS stack is one SAM/CloudFormation template, deployed with one command |
| Multi-cloud | Second deployment: Google (hosting), Microsoft Azure (PDF analysis), Supabase (auth, database, storage) |
| Event-driven design | Cognito triggers a Lambda on sign-up; in the second deployment, database triggers and Realtime |
| Elasticity and pay-per-use | Free tiers that scale with traffic and cost nothing when idle |
| Multi-tenancy | One database and bucket for all students, separated by per-user policies |
| Monitoring | CloudWatch logs, metrics, alarm and dashboard; metrics shown on the admin dashboard |

## Security

AWS deployment:

- Sign-up only for `@thapar.edu` addresses, enforced by a Cognito pre-sign-up Lambda; e-mail confirmation required.
- API Gateway rejects any request without a valid Cognito ID token; admin routes also require the `admins` group.
- Both S3 buckets block public access; the site is reachable only through CloudFront, files only through 5-minute pre-signed URLs.
- Each Lambda has its own IAM role with only the DynamoDB and S3 actions it uses (checked by a test).
- API Gateway throttling limits abuse; CloudWatch raises an alarm on server errors.

Second deployment (Supabase):

- Sign-up only for `@thapar.edu` addresses, checked in the browser and by a database trigger; e-mail confirmation required.
- Row Level Security on every table: signed-in users read the library; users change only their own files, bookmarks and reports; only admins see reports and the activity log.
- The `resources` bucket is private; every preview or download uses a signed URL that expires after 300 seconds.
- The browser holds only the public (anon) key. Counting downloads and writing the activity log run in `security definer` functions that do one thing each.
- All traffic is HTTPS. Supabase's security advisor reported no warnings.

## Set up the second deployment (Supabase + Google + Azure)

1. **Supabase project** with `profiles` and `files` tables and a private
   `resources` bucket (created in the Supabase dashboard).
2. **Extra features:** run [`supabase/features.sql`](supabase/features.sql)
   once in the SQL Editor. It adds `bookmarks`, `reports` and `activity` with
   Row Level Security, the activity triggers, the download counter, and
   Realtime on `files`. Until it is run, the app hides those features.
3. **Make an admin:**
   ```sql
   update public.profiles set is_admin = true where email = 'name@thapar.edu';
   ```
4. **Auth settings** (Authentication → URL Configuration): Site URL
   `https://clouddrop-five.vercel.app`, Redirect URL
   `https://clouddrop-five.vercel.app/**`.
5. **E-mail** (Authentication → Emails → SMTP Settings): a Gmail account with
   an App Password (`smtp.gmail.com`, port 465), then raise the e-mail rate
   limit under Authentication → Rate Limits. The built-in sender allows only
   about 2 e-mails an hour.
6. **Vercel:** project root directory `frontend`, with environment variables
   `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY`. Deploy from the
   repository root:
   ```bash
   npx vercel --prod
   ```

## Run it on your computer (no cloud account needed)

You need Python 3.11+ and Node.js 20+.

```bash
make setup
```

```bash
make dev
```

Open http://localhost:5173 and sign in with any `@thapar.edu` address (local
mode has no passwords). Tick "Sign in as an admin" to see the dashboard.
Local mode runs the AWS version's Lambda code against mocked AWS (the `moto`
library); data is gone when you stop it. Saved files, reports, the activity log
and live updates exist only in the Supabase version.

## Deploy the AWS version

```bash
aws login
```

```bash
./scripts/deploy.sh
```

The script builds the Lambda package with SAM, deploys the stack to the CLI's
region, builds the site, uploads it to S3 and refreshes CloudFront, then prints
the live address. The live stack was deployed this way to `ap-southeast-2`.
Read [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) for what to install, how to make
an admin, costs, and how to delete it all (`aws cloudformation delete-stack
--stack-name clouddrop`).

## Tests

```bash
make test
```

| Check | What it covers |
|---|---|
| 90 frontend tests (`vitest`) | REST and Supabase API clients, saved files, reports, activity log, live updates, download counting, upload rules, sign-in logic |
| 241 backend tests (`pytest`) | Validation, DynamoDB and S3 access, every API route, permissions, local mode over real HTTP |
| `cfn-lint` | The CloudFormation/SAM template |
| IAM coverage test | Records every AWS call the code makes and checks the template's policy allows it |

## Tech stack

AWS: Python 3.14 Lambda, API Gateway, Cognito, DynamoDB, S3, CloudFront,
CloudWatch, AWS SAM. Frontend: React 18, Vite, Tailwind CSS v4. Second
deployment: Supabase, Google Firebase Hosting, Azure App Service (Node), Vercel.

## What is where

| Path | What it is |
|---|---|
| `frontend/` | The React app (Vite, Tailwind) |
| `frontend/src/lib/api.js` | API clients: REST (AWS and local) and Supabase |
| `frontend/src/lib/auth/supabase.js` | Supabase sign-in, sign-up and password reset |
| `frontend/src/views/` | Sign-in, Library, Upload, Dashboard screens |
| `frontend/public/` | Campus photos used as backgrounds |
| `supabase/features.sql` | Saved files, reports, activity log, download counter, Realtime |
| `backend/src/clouddrop/` | The AWS Lambda code (Python, no third-party packages) |
| `backend/tests/` | Backend tests |
| `infra/template.yaml` | Every AWS resource, as one AWS SAM template |
| `local/` | Local mode: mocked AWS, API Gateway stand-in, sample data |
| `loadtest/loadtest.py` | Load test script |
| `scripts/deploy.sh` | One-command AWS deploy |
| `docs/LIVE_DEPLOYMENT.md` | The live Vercel + Supabase deployment |
| `docs/GOOGLE_CLOUD.md` | Firebase Hosting and the PDF analyser (Azure App Service / Cloud Run) |
| `cloud-run/analyzer/` | PDF analyser (Node): reads a PDF, returns pages, words, subject code and tags; runs on Azure App Service |
| `docs/ARCHITECTURE.md` | The AWS design and its syllabus mapping |
| `docs/DEPLOYMENT.md` | Deploy, operate and delete the AWS version |
| `docs/SERVERLESS_VS_EC2.md` | Serverless vs an EC2-hosted version, with cost analysis |
| `docs/SUBMISSION_READINESS.md` | Submission checklist |

## What has been verified

- **Second deployment (Supabase):** sign-up, sign-in, upload, search, filters,
  sort, preview, download, delete, saved files, reports, activity log and live
  updates work at https://clouddrop-five.vercel.app. Gmail SMTP is configured
  for confirmation and reset e-mails.
- **Locally:** all tests above pass; the full flow was run in a browser in
  local mode, and a downloaded file matched the upload byte for byte.
- **AWS:** the stack `clouddrop` deployed to account region `ap-southeast-2`
  (CREATE_COMPLETE); the site is served by CloudFront at
  https://d1t82n20eqxrkk.cloudfront.net, and the API rejects unsigned requests
  with 401.

## Team

| Name | Roll number |
|---|---|
| Ashish Bajaj | 1024030096 |
| Govind | 1024030968 |

Lab group: 3C14 · Advisor: Prof. Anil Singh
