# Hybrid AI Job Queue — Distributed Background Processing and Intelligent Failure Diagnosis

A distributed job queue system featuring asynchronous processing, real-time monitoring, AI-powered failure diagnosis, hybrid local and cloud model routing, and priority-based scheduling.

Built using **Node.js, Express.js, BullMQ, Redis, Socket.io, Google Gemini API, Python, FastAPI, and fine-tuned local language models**.

The platform provides centralized job management, background worker execution, real-time queue monitoring, intelligent error analysis, and configurable priority-based scheduling.

---

## Table of Contents

- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [System Capabilities](#system-capabilities)
- [Application Screenshots](#application-screenshots)
- [System Architecture](#system-architecture)
- [Core Features](#core-features)
- [AI-Powered Failure Diagnosis](#ai-powered-failure-diagnosis)
- [Hybrid AI Triage Architecture](#hybrid-ai-triage-architecture)
- [Priority-Based Job Scheduling](#priority-based-job-scheduling)
- [Job Processing Workflow](#job-processing-workflow)
- [Real-Time Communication](#real-time-communication)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [API Overview](#api-overview)
- [Reliability and Security](#reliability-and-security)
- [Performance Optimization](#performance-optimization)
- [Installation and Setup](#installation-and-setup)
- [Environment Variables](#environment-variables)
- [Usage Guide](#usage-guide)
- [Testing](#testing)
- [Future Improvements](#future-improvements)
- [Engineering Concepts](#engineering-concepts)
- [Contributing](#contributing)
- [Author](#author)

---

## Overview

Modern applications frequently execute resource-intensive or time-consuming operations such as sending emails, generating reports, processing images, and handling notifications.

Executing these operations directly within an API request can increase response latency, reduce application responsiveness, and make failure recovery more difficult.

The Hybrid AI Job Queue addresses these challenges through a distributed asynchronous processing architecture.

It uses BullMQ and Redis to manage background jobs, dedicated worker processes to execute tasks, and Socket.io to communicate job status changes to the frontend in real time.

The platform also introduces an AI-powered failure diagnosis system that analyzes failed jobs and provides actionable debugging recommendations.

A hybrid AI architecture combines a fine-tuned local language model with Google Gemini API as a fallback provider.

### Core Capabilities

- Distributed job processing using BullMQ and Redis.
- Independent background worker execution.
- Real-time job monitoring through WebSockets.
- Job lifecycle management.
- Priority-based scheduling.
- Automatic retries with exponential backoff.
- Dead Letter Queue (DLQ) support.
- AI-powered failure diagnosis.
- Hybrid local and cloud AI inference.
- Redis-based diagnosis caching.
- Centralized administrative monitoring.
- Queue analytics and throughput monitoring.

---

## Problem Statement

Traditional synchronous application architectures face several challenges when handling background operations.

### 1. Long-Running API Requests

Operations such as email delivery, image processing, and report generation can take significant time.

Executing these tasks synchronously increases API response latency.

### 2. Lack of Reliable Failure Recovery

Background operations may fail due to:

- Network interruptions.
- External service failures.
- Invalid input data.
- Database connectivity problems.
- Application-level exceptions.

Without a proper retry mechanism, these failures can result in lost or incomplete operations.

### 3. Limited Job Visibility

Developers and administrators need visibility into:

- Active jobs.
- Completed jobs.
- Failed jobs.
- Delayed jobs.
- Job execution history.
- Worker performance.

### 4. Inefficient Failure Diagnosis

Manually inspecting stack traces and error logs increases debugging time.

Traditional queue systems provide failure information but do not automatically explain the likely root cause or suggest debugging actions.

### 5. Uncontrolled Job Scheduling

Not all background jobs have equal importance.

For example, password reset emails may require higher priority than non-urgent analytics processing.

Without priority-aware scheduling, important jobs may remain behind less important work.

### 6. High AI Inference Costs

Using an external LLM provider for every failure diagnosis can introduce unnecessary API costs and additional network latency.

A local inference model can handle common failure patterns before escalating ambiguous cases to a cloud provider.

---

## System Capabilities

| Challenge | Solution |
|---|---|
| Blocking API requests | Asynchronous job processing |
| Unreliable background tasks | Automatic retry mechanisms |
| Limited job visibility | Real-time monitoring dashboard |
| Delayed status updates | Socket.io WebSocket communication |
| Manual debugging | AI-powered failure diagnosis |
| High cloud inference usage | Hybrid local and cloud AI routing |
| Repeated diagnosis requests | Redis-based caching |
| Uncontrolled scheduling | Priority-based job processing |
| Persistent job failures | Dead Letter Queue support |

---

## Application Screenshots

The following screenshots demonstrate the administrative monitoring dashboard and the user-facing job management interface.

### 1. Administrative Dashboard — Bull Board

Bull Board provides an administrative interface for monitoring and managing background job queues.

**Monitoring capabilities:**

- Active jobs.
- Completed jobs.
- Failed jobs.
- Delayed jobs.
- Prioritized jobs.
- Job logs and error details.

<p align="center">
  <img src="https://github.com/user-attachments/assets/18b7d184-6c6a-4be6-819b-c59d9e2d17d2" width="95%" alt="Bull Board Administrative Dashboard"/>
</p>

### 2. User Dashboard

The React-based dashboard provides centralized job management and real-time operational visibility.

**Dashboard capabilities:**

- Create new jobs.
- Select job priority.
- View job execution status.
- Monitor queue analytics.
- Retry failed jobs.
- Access AI-powered failure diagnosis.
- Control queue operations.

<p align="center">
  <img src="https://github.com/user-attachments/assets/00260342-9d98-4fdc-a10b-b552e427600b" width="95%" alt="Hybrid AI Job Queue User Dashboard"/>
</p>

### 3. System Architecture

The following diagram illustrates the overall system architecture, including job queues, background workers, realtime communication, and AI failure diagnosis.

<p align="center">
  <img src="https://github.com/user-attachments/assets/fdc80e18-cd35-4de8-8fe6-572f8394c968" width="95%" alt="Hybrid AI Job Queue System Architecture"/>
</p>

---

## System Architecture

The application follows a distributed architecture that separates job submission, queue management, background execution, monitoring, and AI-based failure analysis.

### High-Level Architecture

```mermaid
flowchart TB
    U[User]

    subgraph Frontend
        UI[React Dashboard]
        ANALYTICS[Analytics and Job Status]
    end

    subgraph Backend
        API[Node.js and Express API]
        JSERVICE[Job Management Service]
        DIAG[AI Diagnosis Service]
        ROUTER[Hybrid Triage Router]
    end

    subgraph Queue Infrastructure
        REDIS[(Redis)]
        QUEUE[BullMQ Job Queue]
        DLQ[Dead Letter Queue]
    end

    subgraph Worker Infrastructure
        WORKER[Background Worker]
        PROCESSOR[Job Processor]
    end

    subgraph Realtime
        SOCKET[Socket.io Server]
    end

    subgraph AI Services
        LOCAL[FastAPI Local Model Service]
        MODEL[Fine-Tuned Local LLM]
        GEMINI[Google Gemini API]
    end

    U --> UI
    UI --> API
    UI --> ANALYTICS

    API --> JSERVICE
    JSERVICE --> QUEUE
    QUEUE <--> REDIS

    QUEUE --> WORKER
    WORKER --> PROCESSOR
    PROCESSOR --> QUEUE

    WORKER --> DLQ

    WORKER --> SOCKET
    SOCKET --> UI

    API --> DIAG
    DIAG --> ROUTER

    ROUTER --> LOCAL
    LOCAL --> MODEL

    ROUTER --> GEMINI

    DIAG --> REDIS
```

### Architecture Components

| Component | Responsibility |
|---|---|
| React Dashboard | Job management and monitoring interface |
| Express.js API | Processes client requests |
| BullMQ | Job creation, scheduling, and queue management |
| Redis | Queue storage, messaging, and diagnosis caching |
| Worker Service | Executes asynchronous jobs |
| Socket.io | Real-time status communication |
| Bull Board | Administrative queue monitoring |
| Diagnosis Service | Coordinates failure analysis |
| Hybrid Triage Router | Selects local or cloud AI inference |
| FastAPI Microservice | Hosts local model inference |
| Fine-Tuned LLM | Performs first-pass failure classification |
| Gemini API | Handles fallback failure diagnosis |

### Architectural Approach

The system separates the main API, background workers, and Python-based model inference service.

This separation improves modularity and allows different workloads to be managed independently.

The Node.js backend remains responsible for application APIs and queue orchestration, while the Python microservice handles local AI inference.

---

## Core Features

### 1. Distributed Job Queue

The platform uses BullMQ and Redis to manage asynchronous jobs.

**Features:**

- Distributed job queue.
- Background job processing.
- Independent worker execution.
- Job lifecycle management.
- Queue monitoring.
- REST API integration.
- Priority-based scheduling.

### 2. Background Worker Processing

Dedicated workers execute jobs independently of the main API request lifecycle.

**Supported job examples:**

- Email processing.
- Image processing.
- Report generation.

**Worker capabilities:**

- Concurrent job execution.
- Error handling.
- Automatic retries.
- Job status tracking.
- Failure logging.

### 3. Real-Time Job Monitoring

Socket.io provides bidirectional communication between the backend and frontend.

**Features:**

- Instant job status updates.
- Live dashboard synchronization.
- Toast notifications.
- Job completion events.
- Job failure events.
- Retry notifications.

The frontend receives job updates without relying on periodic polling.

### 4. Administrative Queue Dashboard

Bull Board provides centralized queue monitoring.

Administrators can monitor:

- Active jobs.
- Completed jobs.
- Failed jobs.
- Delayed jobs.
- Prioritized jobs.
- Job execution details.
- Error logs.

### 5. User Dashboard and Analytics

The React dashboard provides:

- Job creation.
- Priority selection.
- Job status monitoring.
- Live analytics.
- Bar and pie charts.
- Job details.
- Failed job retry operations.
- AI failure diagnosis.

### 6. Reliability and Error Recovery

The queue processing system includes:

- Retry mechanisms.
- Exponential backoff.
- Dead Letter Queue support.
- Job failure tracking.
- Input validation using Joi.
- Centralized error handling.

### 7. AI-Powered Failure Diagnosis

The platform integrates Google Gemini API to analyze failed jobs and generate debugging recommendations.

The diagnosis includes:

- Root cause explanation.
- Error classification.
- Suggested debugging steps.
- Retry recommendations.

Diagnosis results are cached in Redis to reduce repeated API requests.

### 8. Hybrid AI Failure Triage

The system introduces a fine-tuned local language model as the first stage of failure classification.

- Local model inference through FastAPI.
- Confidence-based classification.
- Gemini fallback for uncertain results.
- Configurable feature flag.
- Inference latency tracking.
- Local-versus-cloud handling metrics.

---

## AI-Powered Failure Diagnosis

Traditional background job systems record failure messages and stack traces, leaving developers responsible for manually identifying the underlying problem.

This project introduces an AI-powered diagnosis service that analyzes actual job execution information and generates structured debugging recommendations.

### Information Used for Diagnosis

The diagnosis service analyzes:

- Job `failedReason`.
- Job `stacktrace`.
- Job `data`.

### Diagnosis Output

| Output | Description |
|---|---|
| Root Cause | Plain-English explanation of why the job failed |
| Error Type | Classification of the failure |
| Suggested Fix | Recommended debugging or corrective action |
| Retry Recommendation | Whether the job should be retried or manually investigated |

### Example Failure Categories

- Network timeout.
- Invalid input.
- External service failure.
- Application-level exception.
- Database connectivity issue.

### AI Diagnosis Workflow

```mermaid
flowchart TD
    A[Job Execution] --> B{Job Successful?}

    B -->|Yes| C[Mark Completed]

    B -->|No| D[Record Failure Details]

    D --> E[Diagnosis Request]

    E --> F[Read Job Error Data]

    F --> G[Failure Diagnosis Service]

    G --> H[AI Analysis]

    H --> I[Generate Diagnosis]

    I --> J[Cache Result in Redis]

    J --> K[Return Structured Diagnosis]

    K --> L[Display in Dashboard]
```

### Redis-Based Diagnosis Caching

Diagnosis responses are cached using the job identifier to avoid redundant Gemini API calls.

**Benefits:**

- Reduced external API requests.
- Lower repeated diagnosis latency.
- Improved dashboard responsiveness.
- Reduced inference costs.

The diagnosis service uses available job failure information as its evidence. AI-generated suggestions should be treated as debugging guidance rather than proof of the underlying cause.

---

## Hybrid AI Triage Architecture

The project extends the original Gemini-based diagnosis workflow through a hybrid inference architecture.

Instead of sending every failed job directly to a cloud LLM, the system first attempts classification using a fine-tuned local language model.

### Architecture Overview

The system uses:

- Fine-tuned Phi-3-mini / Llama-3.2-3B local model configuration.
- LoRA fine-tuning.
- Hugging Face Transformers.
- PEFT.
- TRL SFTTrainer.
- FastAPI inference microservice.
- Google Gemini API fallback.

### Why Hybrid AI?

A cloud-only diagnosis architecture can increase inference costs and introduce network latency for common failure patterns.

The local model provides a first-pass classification mechanism, while Gemini handles uncertain or unsupported cases.

### Hybrid Triage Workflow

```mermaid
flowchart TD
    A[Failed Job] --> B[Diagnosis Service]

    B --> C[Hybrid Triage Router]

    C --> D[Local FastAPI Service]

    D --> E[Fine-Tuned LLM]

    E --> F{Confidence Above Threshold?}

    F -->|Yes| G[Accept Local Classification]

    F -->|No| H[Gemini API Fallback]

    D -->|Unavailable| H

    H --> I[Gemini Diagnosis]

    G --> J[Structured Diagnosis]

    I --> J

    J --> K[Cache Result in Redis]

    K --> L[Display Diagnosis]
```

### Local Model First Strategy

1. A failed job triggers a diagnosis request.
2. The Node.js diagnosis service sends the failure information to the hybrid triage router.
3. The router calls the isolated FastAPI inference service.
4. The fine-tuned local model attempts to classify the failure.
5. The router evaluates the returned confidence score.
6. High-confidence results are accepted locally.
7. Low-confidence results are forwarded to Google Gemini.
8. If the local service is unavailable, the existing Gemini diagnosis flow is used.
9. The final diagnosis is returned and cached in Redis.

### Feature Flag Configuration

The hybrid architecture can be controlled through an environment variable.

```env
ENABLE_LOCAL_TRIAGE=true
LOCAL_MODEL_SERVICE_URL=http://localhost:8001
LOCAL_TRIAGE_CONFIDENCE_THRESHOLD=0.75
```

Setting the feature flag to `false` disables the local model path and restores the Gemini-only diagnosis flow.

### Benefits of Hybrid AI

| Capability | Benefit |
|---|---|
| Local inference | Reduces dependency on external inference services |
| Confidence-based routing | Escalates uncertain classifications |
| Gemini fallback | Preserves the cloud diagnosis path |
| Feature flag | Allows controlled activation or rollback |
| Isolated microservice | Separates inference workload from Node.js services |
| Redis caching | Avoids repeated diagnosis requests |
| Inference metrics | Enables local-versus-cloud performance comparison |

---

## Priority-Based Job Scheduling

The system supports priority-based scheduling to process important jobs before lower-priority workloads.

### Supported Priority Levels

| Priority | Example |
|---|---|
| Critical | Essential time-sensitive operations |
| High | Password reset emails |
| Normal | Regular application jobs |
| Low | Non-urgent analytics processing |

### Scheduling Workflow

```mermaid
flowchart TD
    A[User Creates Job] --> B[Select Priority]
    B --> C[Validate Job Data]
    C --> D[BullMQ Queue]
    D --> E[Priority-Based Scheduling]
    E --> F[Worker Executes Job]
    F --> G[Update Job Status]
    G --> H[Realtime Dashboard Update]
```

### Key Features

- Jobs receive a priority value during creation.
- Higher-priority jobs are scheduled ahead of lower-priority jobs.
- Priority information is displayed in the Jobs table.
- The prioritized jobs view in Bull Board displays priority-based queue information.
- The default priority is Normal.
- Existing job creation flows remain backward-compatible.

This allows important operations to be processed ahead of less urgent background workloads.

---

## Job Processing Workflow

The complete system follows an asynchronous processing lifecycle.

### End-to-End Workflow

```mermaid
flowchart TD
    A[User Submits Job] --> B[Express API]
    B --> C[Validate Request]
    C --> D[Create BullMQ Job]
    D --> E[(Redis Queue)]

    E --> F[Worker Picks Job]
    F --> G[Execute Job Processor]

    G --> H{Execution Successful?}

    H -->|Yes| I[Mark Completed]
    H -->|No| J[Record Failure]

    J --> K{Retry Available?}

    K -->|Yes| L[Schedule Retry with Backoff]
    L --> E

    K -->|No| M[Move to Failed / DLQ Handling]

    I --> N[Emit Socket.io Event]
    M --> N

    N --> O[Update Frontend Dashboard]
```

### Job Lifecycle

| State | Description |
|---|---|
| Waiting | Job is waiting for execution |
| Active | Worker is processing the job |
| Completed | Job execution finished successfully |
| Failed | Job execution failed |
| Delayed | Job execution is scheduled for later |

---

## Real-Time Communication

Socket.io enables real-time communication between the backend and frontend dashboard.

### Event Flow

```text
Job Added
    |
    v
Redis Queue
    |
    v
Background Worker
    |
    v
Job Processing
    |
    v
Job Status Change
    |
    v
Socket.io Event
    |
    v
Frontend Dashboard Update
```

### Events

| Event | Description |
|---|---|
| Job Added | A new job enters the queue |
| Job Completed | A job finishes successfully |
| Job Failed | A job execution fails |
| Job Retried | A failed job is scheduled for retry |

### Why WebSockets?

Traditional polling requires the frontend to repeatedly request job status from the backend.

Socket.io provides event-driven updates, allowing the application to notify clients when job states change.

This reduces unnecessary status requests and improves monitoring responsiveness.

---

## Technology Stack

### Backend

| Technology | Purpose |
|---|---|
| Node.js | Server-side JavaScript runtime |
| Express.js | REST API framework |
| BullMQ | Distributed job queue |
| Redis | Queue storage and caching |
| Socket.io | Real-time communication |
| Joi | Request validation |
| Helmet | HTTP security headers |
| Express Rate Limit | API rate limiting |
| Google Gemini API | AI-powered failure diagnosis |

### AI and Machine Learning

| Technology | Purpose |
|---|---|
| Python | Local inference service |
| FastAPI | Model inference API |
| Hugging Face Transformers | Transformer model loading and inference |
| PEFT | Parameter-efficient fine-tuning |
| LoRA | Low-Rank Adaptation |
| TRL | Supervised fine-tuning with SFTTrainer |
| Phi-3-mini / Llama-3.2-3B | Local model configurations |

### Frontend

| Technology | Purpose |
|---|---|
| React.js | User interface |
| Axios | HTTP communication |
| Chart.js | Analytics visualization |
| Custom CSS | Interface styling |

### Infrastructure

| Technology | Purpose |
|---|---|
| Docker | Containerization |
| Docker Compose | Multi-service orchestration |
| Redis | Queue and cache infrastructure |

---

## Project Structure

```text
distributed-job-queue/
│
├── dashboard/
│   ├── Bull Board administrative dashboard
│
├── frontend/
│   ├── React client application
│
├── logs/
│
├── python-model-service/
│   ├── Dockerfile
│   ├── main.py
│   └── requirements.txt
│
├── server/
│   ├── config/
│   │   └── Redis and application configuration
│   │
│   ├── dashboard/
│   │   ├── bullBoard.js
│   │   └── index.js
│   │
│   ├── jobs/
│   │   ├── emailJob.js
│   │   ├── imageJob.js
│   │   └── reportJob.js
│   │
│   ├── logs/
│   │
│   ├── queue/
│   │   └── BullMQ queue configuration
│   │
│   ├── services/
│   │   ├── triage-router/
│   │   ├── diagnosisService.js
│   │   ├── geminiService.js
│   │   └── queueService.js
│   │
│   ├── utils/
│   │
│   ├── worker/
│   │   ├── logs/
│   │   ├── clusterWorker.js
│   │   └── worker.js
│   │
│   ├── .env.example
│   ├── docker-compose.yml
│   ├── index.js
│   ├── package.json
│   └── socket.js
│
├── .gitignore
└── README.md
```

---

## API Overview

The following endpoints provide the primary application operations.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/metrics` | Retrieve system metrics |
| GET | `/jobs` | Fetch jobs including priority |
| POST | `/add-job` | Create a new job |
| POST | `/retry/:id` | Retry a failed job |
| POST | `/api/jobs/:id/diagnose` | Generate AI-powered failure diagnosis |
| POST | `/classify` | Local model classification endpoint (internal Python service) |

### 1. Retrieve System Metrics

```http
GET /metrics
```

Returns job queue metrics and processing information.

### 2. Retrieve Jobs

```http
GET /jobs
```

Fetches jobs and their associated priority and execution status.

### 3. Create a Job

```http
POST /add-job
Content-Type: application/json
```

Example request:

```json
{
  "type": "email",
  "data": {
    "to": "user@example.com",
    "subject": "Welcome"
  },
  "priority": "High"
}
```

The request body is illustrative; actual fields depend on the configured job schema.

### 4. Retry a Failed Job

```http
POST /retry/:id
```

Schedules a failed job for reprocessing.

### 5. Diagnose a Failed Job

```http
POST /api/jobs/:id/diagnose
```

Initiates hybrid AI failure diagnosis using the local inference model and Gemini fallback.

### 6. Local Model Classification

```http
POST /classify
Content-Type: application/json
```

Internal FastAPI endpoint used by the Node.js hybrid triage router.

---

## Reliability and Security

The system incorporates multiple mechanisms to improve operational reliability and protect its APIs.

### 1. Job Reliability

- Retry mechanism with exponential backoff.
- Dead Letter Queue handling.
- Background worker execution.
- Job failure tracking.
- Job execution logging.
- Queue status monitoring.

### 2. API Security

- Helmet for HTTP security headers.
- API rate limiting.
- Request validation using Joi.
- Centralized error handling.
- Controlled API responses.

The configured rate limit is 50 requests per minute.

### 3. Redis Optimization

- Redis-based queue management.
- Diagnosis response caching.
- Reduced repeated external API calls.
- Efficient queue operations.

### 4. AI Service Isolation

The local model inference service runs independently through FastAPI.

This separation helps prevent the local model inference workload from directly blocking the Node.js application server.

### 5. Failure Handling

- Graceful local model fallback.
- Gemini-based diagnosis.
- Confidence-based routing.
- Cached diagnosis results.
- Feature-flag-controlled local inference.

---

## Performance Optimization

The architecture includes several mechanisms intended to improve throughput, reduce unnecessary requests, and lower inference costs.

### 1. Asynchronous Processing

BullMQ separates job execution from the request-response lifecycle.

This allows the API to submit work to a queue without waiting for the entire background operation to finish.

### 2. Concurrent Worker Processing

Background workers can process multiple jobs concurrently, depending on configured worker concurrency and available infrastructure.

### 3. WebSocket-Based Updates

Socket.io replaces repeated frontend polling for job status updates with event-driven communication.

### 4. Retry Optimization

Exponential backoff helps control repeated attempts after transient job failures.

### 5. AI Inference Optimization

The hybrid triage system attempts local inference before using Gemini.

This can reduce cloud inference usage for high-confidence local classifications.

### 6. Diagnosis Caching

Redis caches diagnosis results per job identifier to avoid unnecessary repeated inference requests.

### Performance Characteristics

| Mechanism | Expected Benefit |
|---|---|
| BullMQ | Decoupled background execution |
| Concurrent Workers | Parallel job processing |
| Redis | Efficient queue and cache operations |
| Socket.io | Reduced polling overhead |
| Exponential Backoff | Controlled retry behavior |
| Local LLM | Reduced external inference dependency |
| Gemini Fallback | Diagnosis path for uncertain cases |
| Redis Diagnosis Cache | Reduced repeated inference requests |

Actual throughput, latency, and cost improvements depend on worker concurrency, infrastructure, model configuration, and workload characteristics.

---

## Installation and Setup

Follow these steps to run the application locally.

### Prerequisites

Install the following:

- Node.js
- npm
- Python 3.10+
- Redis
- Docker and Docker Compose (optional for containerized deployment)

For local model inference, ensure the machine has sufficient memory and compute resources for the selected model.

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/distributed-job-queue.git

cd distributed-job-queue
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd server
```

Install dependencies:

```bash
npm install
```

Create a `.env` file:

```env
PORT=5000
REDIS_URL=your_redis_connection_string
GEMINI_API_KEY=your_gemini_api_key

ENABLE_LOCAL_TRIAGE=true
LOCAL_MODEL_SERVICE_URL=http://localhost:8001
LOCAL_TRIAGE_CONFIDENCE_THRESHOLD=0.75
```

Start the API server and worker using the configured development script:

```bash
npm run dev
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the frontend:

```bash
npm run dev
```

### 4. Local AI Model Service Setup

Open another terminal:

```bash
cd python-model-service
```

Install Python dependencies:

```bash
pip install -r requirements.txt
```

Start the FastAPI service:

```bash
uvicorn main:app --reload --port 8001
```

The local model service is now available at:

```text
http://localhost:8001
```

### 5. Docker Compose Setup

Alternatively, start the configured infrastructure and application services using Docker Compose:

```bash
docker-compose up --build
```

Make sure the service URLs in the environment configuration are appropriate for container-to-container communication when running inside Docker.

### 6. Disable Local AI Triage

Set the feature flag to `false` to disable local model inference and use the original Gemini-only diagnosis flow.

```env
ENABLE_LOCAL_TRIAGE=false
```

This provides a controlled fallback without requiring changes to the existing Node.js application routes.

---

## Environment Variables

| Variable | Description |
|---|---|
| `PORT` | Backend server port |
| `REDIS_URL` | Redis connection string |
| `GEMINI_API_KEY` | Google Gemini API key |
| `ENABLE_LOCAL_TRIAGE` | Enables or disables local inference |
| `LOCAL_MODEL_SERVICE_URL` | FastAPI inference service URL |
| `LOCAL_TRIAGE_CONFIDENCE_THRESHOLD` | Minimum confidence threshold for accepting local classification |

### Security Guidelines

- Never commit `.env` files to GitHub.
- Use environment variables for API credentials.
- Protect local model service endpoints from unauthorized access.
- Configure Redis authentication and network restrictions in production.
- Validate all incoming API requests.
- Avoid exposing stack traces or sensitive job payloads to unauthorized users.

---

## Usage Guide

### 1. Add a Job

1. Open the user dashboard.
2. Click the **Add Job** button.
3. Select the job type.
4. Choose a priority level: Critical, High, Normal, or Low.
5. Submit the job.
6. The job is added to the Redis-backed BullMQ queue.
7. A worker processes the job according to the configured scheduling rules.

### 2. Monitor Jobs

- View active jobs.
- Track completed and failed jobs.
- Monitor queue statistics.
- Observe live status updates without manual refresh.
- Inspect job execution details.

### 3. Retry Failed Jobs

1. Open the failed jobs section.
2. Select the failed job.
3. Click the Retry button.
4. The job is submitted for reprocessing.
5. Monitor its updated status.

### 4. Diagnose Failed Jobs

1. Open the failed jobs section.
2. Select a failed job.
3. Click Diagnose.
4. The hybrid triage router sends failure information to the local model service.
5. High-confidence classifications are returned locally.
6. Uncertain or unavailable local inference results fall back to Gemini.
7. View the root cause, error type, suggested fix, and retry recommendation.

---

## Testing

API endpoints can be tested using:

- Postman.
- Thunder Client.
- FastAPI interactive documentation for the local model service.

### Suggested Test Scenarios

| Test Case | Expected Behavior |
|---|---|
| Create a normal-priority job | Job is added to the queue |
| Create a critical-priority job | Job receives critical scheduling priority |
| Successful job execution | Job reaches completed status |
| Failed job execution | Failure details are recorded |
| Retry a failed job | Job is scheduled for reprocessing |
| Exceed retry attempts | Job enters failed or DLQ handling |
| Trigger a diagnosis | AI diagnosis is returned |
| Repeat a diagnosis request | Cached result is reused |
| High-confidence local classification | Local inference result is accepted |
| Low-confidence local classification | Gemini fallback is triggered |
| Disable local triage | Gemini-only diagnosis is used |
| Job state changes | Dashboard receives real-time updates |

---

## Future Improvements

Potential enhancements for future releases include:

- [ ] Notification history panel.
- [ ] Advanced analytics dashboard.
- [ ] Multi-queue support.
- [ ] Docker and AWS deployment.
- [ ] Anomaly detection on failure and throughput spikes.
- [ ] AI-generated natural-language job creation.
- [ ] Continual fine-tuning of the local model using Gemini fallback results as reviewed training data.
- [ ] Advanced worker autoscaling.
- [ ] Distributed tracing and centralized observability.
- [ ] Advanced queue-level resource management.
- [ ] More comprehensive automated integration tests.

---

## Engineering Concepts

This project demonstrates practical backend, distributed systems, and AI engineering concepts.

### Backend Engineering

- REST API development.
- Asynchronous processing.
- Queue management.
- Background workers.
- Input validation.
- Error handling.

### Distributed Systems

- Redis-backed job queues.
- Worker concurrency.
- Event-driven architecture.
- Fault tolerance.
- Retry mechanisms.
- Distributed job execution.

### Real-Time Systems

- WebSocket communication.
- Socket.io events.
- Live dashboard updates.
- Event-driven frontend synchronization.

### AI and Machine Learning

- LLM-based failure diagnosis.
- LoRA fine-tuning.
- Local model inference.
- Confidence-based classification.
- Hybrid inference routing.
- Cloud fallback architecture.
- Model evaluation and latency tracking.

### Performance and Reliability

- Redis caching.
- Exponential backoff.
- Dead Letter Queue handling.
- Priority-based scheduling.
- Microservice isolation.
- Reduced unnecessary API calls.

---

## Contributing

Contributions, suggestions, and improvements are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push your branch.
5. Open a Pull Request.

```bash
git checkout -b feature/your-feature-name

git add .

git commit -m "feat: add your feature"

git push origin feature/your-feature-name
```

---

## Author

**Rohit Kumar**

Computer Science and Engineering  
IIIT Nagpur

**Areas of Interest:**

- Backend Engineering
- Distributed Systems
- System Design
- Applied AI
- Machine Learning
- Scalable Application Architecture

**Connect with me:**

- GitHub: [rohi5431](https://github.com/rohi5431)
- LinkedIn: [Rohit Kumar](https://www.linkedin.com/in/rohit-kumar-3707382a2/)

---

<p align="center">
  <strong>Hybrid AI Job Queue</strong>
  <br/>
  Distributed Processing, Real-Time Monitoring, and Intelligent Failure Diagnosis.
</p>
