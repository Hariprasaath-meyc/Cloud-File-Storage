# Cloud File Storage

A cloud-based file storage backend built with **FastAPI, PostgreSQL, and AWS serverless services**. It provides authenticated file-upload initiation, direct uploads to Amazon S3 through presigned URLs, file metadata and version tracking in PostgreSQL, and an event-driven processing and reporting workflow using AWS messaging and compute services.

## Features

- Amazon Cognito authentication and JWT access-token verification.
- FastAPI backend with asynchronous SQLAlchemy and PostgreSQL.
- Direct-to-S3 uploads using presigned PUT URLs.
- User-scoped object keys and file categories.
- Idempotent upload initiation using an `Idempotency-Key`.
- S3 object version tracking and ETag metadata.
- S3 Object Created events routed through EventBridge and SQS to Lambda.
- Lambda-based metadata processing, database updates, and audit-event publishing.
- Scheduled storage-report generation to CSV in S3.
- SNS/SQS-based report and audit message routing, with Lambda processing and SES email delivery integration.
- Alembic database migrations and FastAPI OpenAPI documentation.

## Technology Stack

| Area | Technology |
|---|---|
| Backend | Python, FastAPI, Uvicorn |
| Authentication | Amazon Cognito, PyJWT, JWKS, RS256 |
| Object storage | Amazon S3 |
| Event routing | Amazon EventBridge |
| Messaging | Amazon SQS, Amazon SNS |
| Serverless compute | AWS Lambda |
| Scheduling | Amazon EventBridge Scheduler |
| Email | Amazon SES |
| Database | PostgreSQL, SQLAlchemy Async, asyncpg |
| Migrations and validation | Alembic, Pydantic |
| AWS SDK | Boto3 |

## Architecture

### Figure 1. Cloud file storage system architecture

The architecture connects the upload path with asynchronous metadata processing, audit handling, and scheduled report delivery.

![Figure 1. Cloud File Storage architecture](docs/images/fig-01-architecture.png)

**Upload and metadata-processing flow**

1. The user requests an upload URL from the FastAPI backend.
2. The backend authenticates the user, creates the upload record, and returns an S3 presigned URL.
3. The client uploads the object directly to the S3 upload bucket.
4. S3 Object Created events are routed by Amazon EventBridge to an SQS queue.
5. A Lambda function consumes the queue message, reads object metadata, updates the PostgreSQL file and file-version records, and publishes an audit event to SNS.
6. Audit messages are routed to an audit queue and processed asynchronously for persistence in PostgreSQL.

**Scheduled report flow**

1. EventBridge Scheduler invokes the report-generation Lambda on its configured schedule.
2. The Lambda retrieves the required file data from PostgreSQL and generates a CSV report.
3. The report is stored in the reporting S3 bucket.
4. The report notification is published to SNS and delivered to the email queue.
5. An email-processing Lambda handles the queued message and integrates with Amazon SES to send the report notification to the user.

> **Configuration note:** The supplied EventBridge Scheduler screenshot shows the schedule named `Hari-report-scheduler` as **Disabled** at the time the screenshot was captured. Enable it in AWS when scheduled report delivery is intended to run.

### Figure 2. Audit log records in PostgreSQL

The audit log table contains events such as file uploads and report-generation started, completed, and failed actions.

![Figure 2. PostgreSQL audit log records](docs/images/fig-02-audit-logs.png)

## AWS implementation evidence

The following screenshots document the AWS resources and observed execution evidence for the workflow.

### Figure 3. Lambda function and SQS trigger

The Lambda function overview shows an SQS event source configured to invoke the function.

![Figure 3. Lambda function overview](docs/images/fig-03-lambda-trigger.png)

### Figure 4. Lambda metadata-processing implementation

The code excerpt shows the database connection and file-upload event processing logic, including the publication of audit events.

![Figure 4. Lambda function code](docs/images/fig-04-lambda-code.png)

### Figure 5. CloudWatch execution logs

The logs show S3 object details being processed, including object key, version ID, ETag, file size, content type, database update, and audit-event publication.

![Figure 5. CloudWatch Lambda logs](docs/images/fig-05-cloudwatch-logs.png)

### Figure 6. Lambda execution role permissions

The execution role includes permissions for the services used by the function, including S3 access, Lambda execution, SQS event-source access, and SNS publishing.

![Figure 6. Lambda IAM role permissions](docs/images/fig-06-lambda-iam-role.png)

### Figure 7. Amazon Cognito user pool

The Cognito user pool screenshot shows registered users and their confirmation and enabled status.

![Figure 7. Cognito user pool users](docs/images/fig-07-cognito-users.png)

### Figure 8. Amazon SQS file queue

The SQS queue configuration shows the file-processing queue, encryption setting, and dead-letter queue configuration.

![Figure 8. SQS file queue](docs/images/fig-08-sqs-queue.png)

### Figure 9. Amazon EventBridge S3 object-created rule

The EventBridge rule filters S3 Object Created events for the configured upload bucket and routes matching events to its target.

![Figure 9. EventBridge S3 object-created rule](docs/images/fig-09-eventbridge-rule.png)

### Figure 10. EventBridge Scheduler configuration

The scheduler screenshot shows the report schedule, cron configuration, execution time zone, and its disabled state at capture time.

![Figure 10. EventBridge Scheduler](docs/images/fig-10-eventbridge-scheduler.png)

### Figure 11. S3 uploaded file objects

The S3 console view shows uploaded objects stored beneath the user-specific prefix and the `images/` category.

![Figure 11. S3 uploaded objects](docs/images/fig-11-s3-uploaded-objects.png)

### Figure 12. Generated CSV report in S3

The reporting bucket view shows a generated `storage-report.csv` object under the dated report prefix.

![Figure 12. Generated CSV report](docs/images/fig-12-storage-report.png)

## File storage design

Objects use a user-scoped key structure:

```text
users/{user_id}/{category}/{file_id}
```

Supported categories include `images`, `documents`, `videos`, `audios`, `text`, and `others`. The original filename is retained as metadata; the generated object key uses the logical file ID.

## Upload idempotency

The upload URL endpoint requires an `Idempotency-Key` header. The service checks whether the key has already been used, creates a logical file record for a new request, and supports eligible retries without creating duplicate logical file records. Reusing a key with different request details is rejected.

## File lifecycle and versioning

The file model defines the following states:

| Status | Meaning |
|---|---|
| `UPLOADING` | Upload intent created |
| `PROCESSING` | File is being processed |
| `ACTIVE` | File is available |
| `FAILED` | Upload or processing failed |
| `EXPIRED` | Upload intent expired |

The `files` table stores logical file metadata. The `file_versions` table stores S3 version identifiers and version-specific metadata such as size, content type, and ETag. The database enforces uniqueness for a bucket, object key, and S3 version ID combination.

## Authentication

Amazon Cognito manages user authentication. The backend supports the `USER_PASSWORD_AUTH` flow and the `NEW_PASSWORD_REQUIRED` challenge. For protected requests, the backend verifies JWT signatures using Cognito JWKS and validates the issuer, expiration, token use, and app client ID. The Cognito subject is mapped to the local application user.

Pass the Cognito access token as a bearer token:

```http
Authorization: Bearer <access-token>
```

## Audit events and reporting

The metadata-processing Lambda publishes structured audit events to SNS after processing file events. The event records shown in Figure 2 include actions such as `FILE_UPLOADED`, `REPORT_GENERATION_STARTED`, `REPORT_GENERATED`, and `REPORT_GENERATION_FAILED`.

The report workflow queries file metadata, generates a CSV report, stores it in S3, and routes a notification through SNS and SQS for email processing with SES. The screenshots provide operational evidence of the resources and execution logs; exact delivery behavior depends on the active AWS configuration and enabled schedule.

## API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Application health check |
| POST | `/auth/login` | Authenticate with Cognito |
| POST | `/auth/complete-password-change` | Complete a Cognito password challenge |
| POST | `/api/v1/files/upload-url` | Create an upload intent and generate a presigned URL |
| POST | `/api/v1/files/{file_id}/versions/upload-url` | Generate a presigned URL for a new file version |

FastAPI interactive documentation is available at `/docs`.

## Project structure

```text
Cloud-File-Storage/
├── app/
│   ├── core/
│   ├── infrastructure/
│   │   ├── aws/
│   │   └── database/
│   └── modules/
│       ├── auth/
│       ├── users/
│       ├── files/
│       └── audit/
├── migrations/
│   └── versions/
├── scripts/
├── docs/
│   └── images/
├── alembic.ini
├── requirements.txt
└── README.md
```

## Getting started

### Prerequisites

- Python 3.12 or a compatible version supported by the dependencies
- PostgreSQL
- AWS account and permissions for the configured services
- Amazon S3 bucket(s), Cognito User Pool and App Client, SNS topic, and SQS queues
- AWS credentials configured through the Boto3 credential provider chain

### 1. Clone the repository

```bash
git clone https://github.com/Hariprasaath-meyc/Cloud-File-Storage.git
cd Cloud-File-Storage
```

### 2. Create a virtual environment and install dependencies

Windows PowerShell:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Linux/macOS:

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 3. Configure environment variables

Create a `.env` file in the project root and provide the values expected by the application configuration:

```env
APP_NAME=Cloud File Storage
DATABASE_URL=postgresql+asyncpg://username:password@localhost:5432/cloud_storage

AWS_REGION=ap-south-1
S3_BUCKET_NAME=your-s3-bucket-name
SNS_AUDIT_TOPIC_ARN=arn:aws:sns:ap-south-1:YOUR_ACCOUNT_ID:your-audit-topic

COGNITO_USER_POOL_ID=your-user-pool-id
COGNITO_CLIENT_ID=your-app-client-id
COGNITO_CLIENT_SECRET=your-app-client-secret
```

Use your own resource values. The Cognito client secret is only required when the configured app client uses one. Never commit `.env` files, AWS credentials, presigned URLs, or other secrets.

### 4. Apply database migrations

Ensure PostgreSQL is running and the database exists, then execute:

```bash
alembic upgrade head
```

### 5. Run the API

```bash
uvicorn app.main:app --reload
```

The local API is available at `http://127.0.0.1:8000`.

- Swagger UI: `http://127.0.0.1:8000/docs`
- Health check: `http://127.0.0.1:8000/health`

## Example upload request

```http
POST /api/v1/files/upload-url
Authorization: Bearer <access-token>
Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000
Content-Type: application/json
```

Request body:

```json
{
  "filename": "document.pdf",
  "content_type": "application/pdf"
}
```

The response contains a file identifier and a temporary presigned S3 URL. Upload the file bytes directly to that URL using HTTP `PUT` and the matching `Content-Type`. Treat the presigned URL as a temporary credential.

## Database tables

| Table | Responsibility |
|---|---|
| `users` | Application users mapped to Cognito identities |
| `files` | Logical file records and upload metadata |
| `file_versions` | S3 object-version metadata |
| `audit_logs` | Audit event records |

## Security considerations

- Keep S3 buckets private and scope IAM permissions to the required resources and actions.
- Validate file ownership before allowing file operations.
- Use HTTPS in deployed environments.
- Restrict S3 CORS to trusted browser-client origins.
- Do not log or expose presigned URLs, tokens, or credentials.
- Configure queue visibility timeouts, retry policies, and dead-letter queues for asynchronous processing.
- Make Lambda processing idempotent because event delivery can be repeated.

## Roadmap

Potential enhancements include expanded automated tests, infrastructure-as-code for AWS resources, monitoring and alerting dashboards, and additional file retrieval and lifecycle-management APIs.

## License

No license is currently specified. Add a license file before granting others permission to reuse or distribute this project.
