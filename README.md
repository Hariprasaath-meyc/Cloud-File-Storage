# Cloud File Storage

A cloud-based file storage backend built with **FastAPI, PostgreSQL, and AWS services**. The application uses Amazon Cognito for authentication and Amazon S3 presigned URLs for direct client-to-cloud uploads. PostgreSQL stores application users, file metadata, upload state, and file-version metadata.

The project is designed with a modular backend structure and includes upload idempotency, S3 object versioning support, and structured audit-event publishing through Amazon SNS.

## Features

- **Authentication with Amazon Cognito** — login, Cognito challenge handling, and access-token verification using JWKS.
- **Direct-to-S3 uploads** — generate presigned PUT URLs so clients transfer file contents directly to S3.
- **User-scoped object keys** — organize objects under user-specific prefixes and file categories.
- **Idempotent upload initiation** — use an idempotency key to safely handle repeated upload-initiation requests.
- **File lifecycle tracking** — represent upload and processing states in PostgreSQL.
- **S3 versioning support** — store metadata for logical files and their S3 object versions.
- **Audit event publishing** — publish structured audit events to an Amazon SNS topic.
- **Async database access** — use SQLAlchemy's asynchronous engine and sessions with PostgreSQL.
- **Database migrations** — manage schema changes with Alembic.
- **API documentation** — interactive OpenAPI documentation provided by FastAPI.

## Technology Stack

| Area | Technology |
|---|---|
| Language | Python |
| API framework | FastAPI |
| ASGI server | Uvicorn |
| Authentication | Amazon Cognito |
| Token verification | PyJWT, JWKS, RS256 |
| Object storage | Amazon S3 |
| Event publishing | Amazon SNS |
| AWS SDK | Boto3 |
| Database | PostgreSQL |
| ORM | SQLAlchemy Async |
| Database driver | asyncpg |
| Migrations | Alembic |
| Validation and settings | Pydantic, Pydantic Settings |
| Testing tools | Pytest, HTTPX |

## Architecture

### Current application architecture

The diagram below represents the main integrations present in the application code.

```mermaid
flowchart LR
    Client[Client Application]
    API[FastAPI Backend]
    Cognito[Amazon Cognito]
    DB[(PostgreSQL)]
    S3[Amazon S3]
    SNS[Amazon SNS]

    Client -->|Login / API requests| API
    API <-->|Authenticate and verify identity| Cognito
    API <-->|User and file metadata| DB
    API -->|Generate presigned upload URL| S3
    Client -->|Upload file directly using presigned URL| S3
    API -->|Publish structured audit event| SNS
```

### Presigned upload workflow

The API authorizes the upload request and creates the file metadata record. The client then uploads the file directly to S3 using the returned presigned URL.

```mermaid
sequenceDiagram
    participant Client
    participant API as FastAPI
    participant DB as PostgreSQL
    participant S3 as Amazon S3

    Client->>API: Request upload URL + Idempotency-Key
    API->>DB: Check idempotency key
    DB-->>API: No existing upload
    API->>API: Generate logical file ID
    API->>S3: Generate presigned PUT URL
    S3-->>API: Return presigned URL
    API->>DB: Store file metadata (UPLOADING)
    API-->>Client: Return file ID and upload URL
    Client->>S3: PUT file using presigned URL
    S3-->>Client: Upload response
```

**Note:** The current upload endpoint creates the upload intent and metadata record before the client uploads the object. A successful S3 PUT is not, by itself, proof that the database status has been updated to `ACTIVE`; completion and metadata synchronization require the corresponding processing workflow.

### Planned event-driven processing

The following is a planned architectural extension, not a claim that the complete pipeline is already implemented in this repository.

```mermaid
flowchart TD
    S3[Amazon S3 Object Event]
    EB[Amazon EventBridge]
    Q[Amazon SQS Metadata Queue]
    Lambda[AWS Lambda Metadata Processor]
    DB[(PostgreSQL)]
    Scheduler[EventBridge Scheduler]
    Report[AWS Lambda Report Generator]
    SNS[Amazon SNS]
    SES[Amazon SES]

    S3 --> EB
    EB --> Q
    Q --> Lambda
    Lambda --> DB
    Scheduler --> Report
    Report --> DB
    Report --> SNS
    SNS -. Future email delivery integration .-> SES
```

## File storage design

Objects are stored using a user-specific key structure:

```text
users/
└── {user_id}/
    ├── images/
    ├── documents/
    ├── videos/
    ├── audios/
    ├── text/
    └── others/
```

The generated object key follows this pattern:

```text
users/{user_id}/{category}/{file_id}
```

The file category is derived from the supplied content type. The original filename is retained as metadata in PostgreSQL; the generated object key uses the logical file ID.

## Upload idempotency

The upload URL endpoint requires an `Idempotency-Key` request header.

The service:
1. Checks whether the key has already been used.
2. Creates a new logical file record when the key is new.
3. Reuses the existing file ID and issues a fresh presigned URL for an eligible retry.
4. Rejects reuse of the key with different filename or content-type details.
5. Uses a database uniqueness constraint to help handle concurrent requests.

This protects upload initiation from creating duplicate logical file records when a client retries after a timeout or network interruption.

## File lifecycle

The file model defines these statuses:

| Status | Meaning |
|---|---|
| `UPLOADING` | An upload intent has been created. |
| `PROCESSING` | The file is awaiting or undergoing processing. |
| `ACTIVE` | The file is available for use. |
| `FAILED` | Upload or processing has failed. |
| `EXPIRED` | The upload intent has expired. |

The model provides the lifecycle states; automated transitions depend on the processing and event-consumer workflows.

## File versioning

The data model separates the logical file from its individual S3 versions:

- `files` stores the logical file, owner, bucket, object key, content type, status, ETag, and upload metadata.
- `file_versions` stores S3 version identifiers and per-version metadata, including size, content type, and ETag.

A uniqueness constraint on `bucket_name`, `object_key`, and `s3_version_id` prevents duplicate records for the same S3 object version.

The API currently exposes an endpoint to generate an upload URL for an existing file version. Full version discovery, persistence, and retrieval workflows should be treated as future work unless separately implemented.

## Authentication

Amazon Cognito manages user authentication. The backend supports the Cognito `USER_PASSWORD_AUTH` flow and the `NEW_PASSWORD_REQUIRED` challenge.

For protected requests, the backend:
- Retrieves the signing key from the Cognito JWKS endpoint.
- Verifies the JWT signature using RS256.
- Validates token expiration and issuer.
- Checks that the token is an access token.
- Checks the Cognito app client ID.
- Resolves the Cognito subject to an application user record in PostgreSQL.

Send the Cognito access token as a bearer token:

```http
Authorization: Bearer <access-token>
```

## Audit events

The audit module defines structured events for file and report-related actions. The publisher sends event payloads to a configured Amazon SNS topic.

An event can include:
- Event ID and actor ID
- Action and resource type
- Resource ID
- Status and source
- Timestamp
- Additional structured details

The repository also defines a PostgreSQL `audit_logs` model for persisted audit records. Publishing to SNS and persisting processed events are separate responsibilities.

## Project structure

```text
Cloud-File-Storage/
├── app/
│   ├── main.py
│   ├── core/
│   │   ├── config.py
│   │   ├── exceptions.py
│   │   ├── exception_handlers.py
│   │   └── decorators/
│   ├── infrastructure/
│   │   ├── aws/
│   │   │   ├── clients/
│   │   │   └── cognito.py
│   │   └── database/
│   └── modules/
│       ├── auth/
│       ├── users/
│       ├── files/
│       └── audit/
├── migrations/
│   └── versions/
├── scripts/
├── alembic.ini
├── requirements.txt
└── README.md
```

## API endpoints

The following endpoints are currently registered in the application:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Application health check |
| POST | `/auth/login` | Authenticate with Cognito |
| POST | `/auth/complete-password-change` | Complete a Cognito password challenge |
| POST | `/api/v1/files/upload-url` | Create an upload intent and generate a presigned URL |
| POST | `/api/v1/files/{file_id}/versions/upload-url` | Generate a presigned URL for uploading a new version |

Interactive API documentation is available at `/docs` when the application is running.

## Getting started

### Prerequisites

- Python 3.12 or a compatible Python version
- PostgreSQL
- An AWS account with an S3 bucket
- An Amazon Cognito User Pool and App Client
- An Amazon SNS topic for audit events
- AWS credentials configured for Boto3
- Appropriate IAM permissions for the configured AWS resources

### 1. Clone the repository

```bash
git clone https://github.com/Hariprasaath-meyc/Cloud-File-Storage.git
cd Cloud-File-Storage
```

### 2. Create and activate a virtual environment

Windows PowerShell:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

Linux/macOS:

```bash
python -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root:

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

Use your own values. The Cognito client secret is optional if your App Client does not use one. Do not commit the `.env` file or AWS credentials to version control.

### 5. Apply database migrations

Ensure PostgreSQL is running and the configured database exists, then run:

```bash
alembic upgrade head
```

### 6. Start the API

```bash
uvicorn app.main:app --reload
```

The API will be available at:

- Base URL: `http://127.0.0.1:8000`
- Swagger UI: `http://127.0.0.1:8000/docs`
- Health check: `http://127.0.0.1:8000/health`

## Example: request an upload URL

Request:

```http
POST /api/v1/files/upload-url
Authorization: Bearer <access-token>
Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000
Content-Type: application/json
```

Body:

```json
{
  "filename": "document.pdf",
  "content_type": "application/pdf"
}
```

Example response (values are illustrative):

```json
{
  "file_id": "generated-file-uuid",
  "filename": "document.pdf",
  "status": "UPLOADING",
  "upload_url": "https://presigned-s3-url",
  "object_key": "users/user-id/documents/file-id",
  "expires_in": 500
}
```

Upload the file directly to S3 using an HTTP `PUT` request to the returned URL. Use the same `Content-Type` value supplied when requesting the URL. Treat the URL as a temporary credential and do not expose it publicly.

## Database entities

| Table | Responsibility |
|---|---|
| `users` | Application users linked to Cognito identities |
| `files` | Logical file records and upload metadata |
| `file_versions` | S3 object-version metadata |
| `audit_logs` | Structured audit-log records |

## Security notes

- Keep the S3 bucket private and restrict access through IAM policies.
- Grant the application only the AWS permissions it needs.
- Use HTTPS in deployed environments.
- Treat presigned URLs as temporary credentials; avoid logging or sharing them.
- Validate ownership before allowing file operations.
- Keep secrets out of source control.
- Configure CORS on S3 only for the trusted client origins that need browser-based uploads.

## Roadmap

Potential next steps for the project include:

- S3 event notifications routed through Amazon EventBridge.
- SQS buffering and Lambda-based metadata processing.
- Automated file metadata synchronization and lifecycle transitions.
- File-version metadata capture and retrieval.
- Scheduled storage reports using EventBridge Scheduler.
- CSV report generation and delivery integrations using SNS and SES.
- Expanded automated tests and deployment automation.

These items describe planned extensions; they should not be interpreted as completed functionality unless implemented and configured.

## License

No license is currently specified. Add a license file before granting others permission to reuse or distribute this project.
