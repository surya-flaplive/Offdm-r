# NoFeez - Zero Commission Property Platform 🏠

> **Enterprise-Grade Real Estate Platform for UAE Market**

**Tech Stack:** React Native • NestJS • MongoDB • AWS • OpenAI GPT

---

[TOC]

---

## Overview

**NoFeez** is a revolutionary zero-commission property listing platform designed specifically for the UAE real estate market. Built with enterprise-grade architecture, the platform leverages cutting-edge AI technologies to deliver intelligent property matching, secure identity verification, and seamless user experiences.

### Key Differentiators

| Feature | Description |
|---------|-------------|
| 🎯 **Zero Commission** | Direct property transactions without intermediary fees |
| 🤖 **AI-First Architecture** | GPT-powered search, recommendations, and voice interactions |
| 🔐 **Bank-Grade Security** | Emirates ID verification with OCR + biometric matching |
| ⚡ **Real-time Communication** | Voice-to-voice AI assistant for property inquiries |
| 🔍 **Semantic Search** | Vector embedding-based intelligent property discovery |

---

## System Architecture

### High-Level Overview

```mermaid
flowchart TB
    subgraph Client["📱 Client Layer"]
        iOS[iOS App<br/>React Native]
        Android[Android App<br/>React Native]
        Web[Web Dashboard]
    end

    subgraph Edge["🌐 Edge & CDN"]
        CF[CloudFront CDN]
        R53[Route 53 DNS]
        WAF[AWS WAF + Shield]
    end

    subgraph Gateway["🚪 API Gateway"]
        APIGW[AWS API Gateway]
        RL[Rate Limiter]
        JWT[JWT Validator]
    end

    subgraph App["⚙️ Application Layer - ECS Fargate"]
        subgraph NestJS["NestJS Backend Services"]
            Auth[Auth Module]
            Listings[Listings Module]
            Search[Search Module]
            Messaging[Messaging Module]
            Users[Users Module]
            NoFi[NoFi Bot]
            Voice[Voice AI]
        end
    end

    subgraph AI["🤖 AI Services"]
        Textract[AWS Textract OCR]
        GPTVision[GPT-4 Vision]
        Embeddings[GPT Embeddings]
        GPTRealtime[GPT Realtime Voice]
    end

    subgraph Data["💾 Data Layer"]
        MongoDB[(MongoDB Atlas)]
        OpenSearch[(OpenSearch Serverless)]
        Redis[(ElastiCache Redis)]
        S3[(S3 Media Storage)]
    end

    Client --> Edge
    Edge --> Gateway
    Gateway --> App
    App <--> AI
    App <--> Data
```

### Detailed Architecture Flow

```mermaid
flowchart LR
    subgraph Mobile["Mobile Apps"]
        RN[React Native]
    end

    subgraph CDN["AWS Edge"]
        CloudFront
        WAF
    end

    subgraph Compute["ECS Fargate"]
        ALB[Load Balancer]
        API1[API Instance 1]
        API2[API Instance 2]
        Worker[Background Workers]
    end

    subgraph Cache["Caching"]
        Redis[ElastiCache]
    end

    subgraph DB["Databases"]
        Mongo[(MongoDB Atlas)]
        OS[(OpenSearch)]
    end

    subgraph Storage["Storage"]
        S3[(S3 Bucket)]
    end

    subgraph Queue["Queues"]
        SQS[Amazon SQS]
    end

    RN --> CloudFront
    CloudFront --> WAF
    WAF --> ALB
    ALB --> API1
    ALB --> API2
    API1 & API2 --> Redis
    API1 & API2 --> Mongo
    API1 & API2 --> OS
    API1 & API2 --> S3
    API1 & API2 --> SQS
    SQS --> Worker
```

---

## Technology Stack

### Frontend (Mobile)

| Technology | Purpose | Version |
|------------|---------|---------|
| React Native | Cross-platform mobile framework | 0.73+ |
| TypeScript | Type-safe development | 5.x |
| Redux Toolkit | State management | 2.x |
| React Navigation | Navigation library | 6.x |
| React Native Reanimated | Smooth animations | 3.x |
| Lottie | Micro-interactions & loading states | Latest |

### Backend

| Technology | Purpose | Version |
|------------|---------|---------|
| NestJS | Enterprise Node.js framework | 10.x |
| TypeScript | Type-safe backend | 5.x |
| GraphQL | API layer (Apollo Server) | Latest |
| Mongoose | MongoDB ODM | 8.x |
| Passport | Authentication strategies | Latest |
| Bull | Job queue management | Latest |

### Database & Storage

| Service | Purpose |
|---------|---------|
| MongoDB Atlas | Primary database (M30+ cluster) |
| AWS OpenSearch Serverless | Vector store & semantic search |
| Amazon S3 | Object storage for media |
| Amazon ElastiCache | Redis for caching & sessions |

### AI/ML Services

| Service | Purpose |
|---------|---------|
| AWS Textract | Emirates ID OCR scanning |
| OpenAI GPT-4 Vision | Selfie-to-ID face matching |
| OpenAI text-embedding-3-large | Property vector embeddings |
| OpenAI GPT Realtime API | Voice-to-voice conversations |

---

## AI-Powered Capabilities

### 1. Identity Verification System

Emirates ID verification using AWS Textract + GPT-4 Vision for secure user onboarding.

```mermaid
flowchart TB
    subgraph Step1["Step 1: Document Upload"]
        Upload[Emirates ID Front/Back] --> Encrypt[Encrypted Upload]
        Encrypt --> S3Store[S3 KMS Encrypted]
    end

    subgraph Step2["Step 2: OCR Extraction"]
        S3Store --> Textract[AWS Textract]
        Textract --> Fields[Extracted Fields]
    end

    subgraph ExtractedData["Extracted Data"]
        Fields --> Name[Full Name EN/AR]
        Fields --> IDNum[ID Number]
        Fields --> DOB[Date of Birth]
        Fields --> Expiry[Expiry Date]
        Fields --> Nationality[Nationality]
    end

    subgraph Step3["Step 3: Selfie Capture"]
        Selfie[Live Selfie] --> Liveness[Liveness Detection]
        Liveness --> FaceExtract[Face Extraction]
    end

    subgraph Step4["Step 4: Face Matching"]
        IDPhoto[ID Photo] --> GPT4V[GPT-4 Vision]
        FaceExtract --> GPT4V
        GPT4V --> Score[Match Score 0-100]
    end

    subgraph Step5["Step 5: Decision"]
        Score --> Decision{Score Check}
        Decision -->|≥85%| Verified[✅ Verified]
        Decision -->|70-84%| Review[⚠️ Manual Review]
        Decision -->|under 70%| Rejected[❌ Retry Allowed]
    end
```

**Verification Criteria:**
- Facial feature matching
- Age consistency check
- Liveness verification
- Document authenticity validation

---

### 2. Vector Embedding Recommendation Engine

Semantic search and personalized recommendations using GPT embeddings + OpenSearch.

```mermaid
flowchart TB
    subgraph Ingestion["Property Ingestion Pipeline"]
        NewListing[New Listing] --> Extract[Feature Extraction]
        Extract --> Concat[Text Concatenation]
        Concat --> EmbedAPI[OpenAI text-embedding-3-large]
        EmbedAPI --> VectorStore[OpenSearch k-NN Index]
    end

    subgraph Query["Query Processing"]
        UserQuery[User Query] --> QueryEmbed[Query Embedding]
        QueryEmbed --> KNN[k-NN Search]
        KNN --> Hybrid[Hybrid Ranking]
    end

    subgraph Ranking["Hybrid Ranking Factors"]
        Hybrid --> VS[Vector Similarity]
        Hybrid --> BM25[BM25 Keyword Score]
        Hybrid --> Geo[Geospatial Distance]
        Hybrid --> Pref[User Preferences]
        Hybrid --> Recency[Recency Boost]
    end

    subgraph Results["Results"]
        VS & BM25 & Geo & Pref & Recency --> Final[Ranked Results]
    end
```

**Example Query Flow:**

| Step | Action |
|------|--------|
| 1 | User: "Spacious 2BR with sea view near JBR beach" |
| 2 | Query Embedding (3072 dimensions) |
| 3 | k-NN Search + BM25 + Geo Filter |
| 4 | Personalized Ranked Results |

---

### 3. Voice-to-Voice AI Assistant

Real-time voice conversations powered by GPT Realtime API.

```mermaid
flowchart LR
    subgraph Device["User Device"]
        Mic[🎤 Microphone] --> Codec[Audio Codec Opus]
        Speaker[🔊 Speaker]
    end

    subgraph Connection["Real-time Connection"]
        Codec --> WS[WebSocket API Gateway]
        WS --> AudioOut
    end

    subgraph GPT["GPT Realtime API"]
        WS --> STT[Speech-to-Text]
        STT --> LLM[LLM Processing]
        LLM --> TTS[Text-to-Speech]
        TTS --> AudioOut[Audio Response]
    end

    subgraph Functions["Available Functions"]
        LLM --> F1[search_properties]
        LLM --> F2[get_property_details]
        LLM --> F3[schedule_viewing]
        LLM --> F4[contact_owner]
        LLM --> F5[compare_properties]
    end

    AudioOut --> Speaker
```

**Example Conversation:**

| Speaker | Message |
|---------|---------|
| **User** | "Find me apartments in Downtown Dubai under 80k" |
| **NoFi** | "I found 23 apartments in Downtown Dubai within your budget. The top option is a 1-bedroom in Burj Khalifa Tower at 75,000 AED annually. Would you like details?" |
| **User** | "Yes, and schedule a viewing for this weekend" |
| **NoFi** | "I've scheduled a viewing for Saturday at 2 PM. You'll receive a confirmation shortly." |

---

## NoFi Bot - Intelligent Messaging

```mermaid
flowchart TB
    subgraph Input["User Input"]
        Msg[User Message]
    end

    subgraph Process["Processing"]
        Msg --> Intent[Intent Classification]
        Intent --> Context[Context Engine]
        Context --> Response[Response Generator]
    end

    subgraph ContextData["Context Sources"]
        Context <--> PD[Property Data]
        Context <--> UH[User History]
        Context <--> Pref[Preferences]
    end

    subgraph Output["Output Actions"]
        Response --> QR[Quick Replies]
        Response --> Schedule[Smart Scheduling]
        Response --> Follow[Auto Follow-up]
        Response --> Notify[Push Notifications]
    end
```

**Features:**
- ✅ Automated property inquiry responses
- ✅ Smart viewing appointment scheduling
- ✅ Multi-language support (English, Arabic)
- ✅ Context-aware conversation threading
- ✅ Push notification integration

---

## AWS Infrastructure

### Production Environment

```mermaid
flowchart TB
    subgraph Internet["Internet"]
        Users[Users]
    end

    subgraph EdgeLayer["Edge Layer"]
        R53[Route 53<br/>DNS + Health Checks]
        CF[CloudFront<br/>Global CDN]
        WAF[AWS WAF<br/>+ Shield]
    end

    subgraph GatewayLayer["API Layer"]
        APIGW[API Gateway<br/>REST + WebSocket]
    end

    subgraph ComputeLayer["Compute - ECS Fargate"]
        ALB[Application<br/>Load Balancer]
        subgraph Services["Auto-Scaling Services"]
            API[API Service<br/>4x instances]
            Worker[Worker Service<br/>2x instances]
            Scheduler[Scheduler<br/>1x instance]
        end
    end

    subgraph DataLayer["Data Layer"]
        Mongo[(MongoDB Atlas<br/>M30 3-Node RS)]
        OS[(OpenSearch<br/>Serverless)]
        Redis[(ElastiCache<br/>Redis Cluster)]
        S3[(S3<br/>Media Storage)]
        SQS[SQS Queues]
    end

    subgraph Security["Security & Monitoring"]
        KMS[AWS KMS]
        SM[Secrets Manager]
        CW[CloudWatch]
        XRay[X-Ray Tracing]
    end

    Users --> R53
    R53 --> CF
    CF --> WAF
    WAF --> APIGW
    APIGW --> ALB
    ALB --> Services
    Services <--> DataLayer
    Services --> Security
```

### AWS Services Summary

| Service | Purpose | Configuration |
|---------|---------|---------------|
| **ECS Fargate** | Container orchestration | Auto-scaling, spot instances |
| **API Gateway** | API management | REST + WebSocket APIs |
| **CloudFront** | Global CDN | Edge caching, SSL |
| **Route 53** | DNS management | Health checks, failover |
| **S3** | Object storage | Intelligent tiering |
| **ElastiCache** | Redis caching | Session, rate limiting |
| **OpenSearch** | Vector search | k-NN, semantic search |
| **SQS** | Message queuing | Async job processing |
| **Textract** | OCR service | Document analysis |
| **KMS** | Key management | Encryption at rest |
| **Secrets Manager** | Secret storage | Auto-rotation |
| **CloudWatch** | Monitoring | Logs, metrics, alarms |
| **X-Ray** | Distributed tracing | Performance analysis |
| **WAF** | Web firewall | DDoS protection |

---

## Security & Compliance

### Security Layers

```mermaid
flowchart TB
    subgraph L1["Layer 1: Network Security"]
        VPC[VPC Private Subnets]
        NAT[NAT Gateway]
        SG[Security Groups]
        NACL[Network ACLs]
        Flow[VPC Flow Logs]
    end

    subgraph L2["Layer 2: Application Security"]
        WAFRules[WAF OWASP Rules]
        Shield[AWS Shield]
        RateLimit[Rate Limiting]
        InputVal[Input Validation]
        CORS[CORS Policy]
    end

    subgraph L3["Layer 3: Authentication"]
        JWTAuth[JWT RS256 Tokens]
        Refresh[Token Rotation]
        RBAC[Role-Based Access]
        OTP[SMS OTP]
        Biometric[Emirates ID Biometric]
    end

    subgraph L4["Layer 4: Data Security"]
        AtRest[AES-256 Encryption]
        InTransit[TLS 1.3]
        FieldLevel[Field-Level Encryption]
        BucketPolicy[S3 Bucket Policies]
    end

    subgraph L5["Layer 5: Compliance"]
        CloudTrail[AWS CloudTrail]
        AuditLog[MongoDB Audit Logs]
        GDPR[GDPR Compliance]
        UAEData[UAE Data Residency]
    end

    L1 --> L2 --> L3 --> L4 --> L5
```

### Data Protection

| Data Type | Protection Method | Retention |
|-----------|------------------|-----------|
| Emirates ID Images | KMS encryption, auto-delete | 24 hours |
| Selfies | Encrypted S3, in-memory processing | Immediate deletion |
| User PII | Field-level encryption | As per policy |
| Passwords | bcrypt (cost factor 12) | Never stored plain |
| API Keys | AWS Secrets Manager | Auto-rotation |
| Session Data | Redis with TLS | 24-hour TTL |

---

## Performance Optimizations

### Database Indexing Strategy

```javascript
// MongoDB Indexes
{
  // Compound index for listing search
  "listings": {
    "location.coordinates": "2dsphere",
    "price": 1,
    "bedrooms": 1,
    "status": 1,
    "createdAt": -1
  },
  
  // Text index for full-text search
  "listings_text": {
    "title": "text",
    "description": "text",
    "amenities": "text"
  },
  
  // User lookup optimization
  "users": {
    "email": 1,        // unique
    "phone": 1,        // unique
    "emiratesId": 1    // unique, sparse
  }
}
```

### Multi-Layer Caching Strategy

```mermaid
flowchart TB
    subgraph L1["Layer 1: CDN Cache - CloudFront"]
        Static[Static Assets TTL: 1 year]
        APICache[API Responses TTL: 60-300s]
        Images[Images TTL: 30 days]
    end

    subgraph L2["Layer 2: Application Cache - Redis"]
        Session[Session Data TTL: 24h]
        Profile[User Profiles TTL: 1h]
        Listing[Listing Details TTL: 15m]
        SearchCache[Search Results TTL: 5m]
        RateLim[Rate Limiting Sliding Window]
    end

    subgraph L3["Layer 3: Database Cache"]
        WiredTiger[WiredTiger Cache 50% RAM]
        ReadPref[Read Preference Nearest]
    end

    subgraph L4["Layer 4: Vector Cache"]
        KNNGraph[k-NN Graph In-Memory]
    end

    L1 --> L2 --> L3 --> L4
```

### Performance Targets

| Metric | Target | Measurement |
|--------|--------|-------------|
| API Response (p50) | < 100ms | CloudWatch |
| API Response (p99) | < 500ms | CloudWatch |
| Search Latency | < 200ms | OpenSearch metrics |
| Voice Response | < 1s | Custom metrics |
| App Cold Start | < 2s | Firebase Performance |
| Time to First Byte | < 100ms | CloudFront |
| Uptime SLA | 99.9% | Route 53 health checks |

---

## Deployment Strategy

### CI/CD Pipeline

```mermaid
flowchart TB
    subgraph Trigger["Trigger"]
        Push[Code Push]
    end

    subgraph Build["Build & Test"]
        Lint[Lint & Format]
        Unit[Unit Tests]
        Integration[Integration Tests]
        Security[Security Scan]
        Docker[Docker Build]
    end

    subgraph Staging["Staging"]
        DeployStaging[Deploy to Staging]
        E2E[E2E Tests]
        Perf[Performance Tests]
        QA[Manual QA Gate]
    end

    subgraph Production["Production"]
        BlueGreen[Blue-Green Deploy]
        Traffic[Traffic Shift 10% to 50% to 100%]
        Monitor[CloudWatch Monitoring]
        Rollback[Auto Rollback on Error Spike]
    end

    subgraph Post["Post-Deploy"]
        Smoke[Smoke Tests]
        Synthetic[Synthetic Monitoring]
        Notify[Slack Notification]
    end

    Push --> Build
    Build --> Staging
    Staging --> Production
    Production --> Post
```

### Mobile Release Pipeline

```mermaid
flowchart LR
    subgraph iOS["iOS Pipeline"]
        XCode[Xcode Cloud] --> TestFlight[TestFlight]
        TestFlight --> AppReview[App Store Review]
        AppReview --> iOSRelease[Production Phased Release]
    end

    subgraph Android["Android Pipeline"]
        Gradle[Gradle Build] --> Internal[Internal Test]
        Internal --> PlayReview[Play Store Review]
        PlayReview --> AndroidRelease[Production Staged Rollout]
    end

    subgraph OTA["OTA Updates"]
        CodePush[CodePush or EAS Update]
        CodePush --> HotFix[Critical Fixes No Store Review]
    end
```

---

## Monitoring & Observability

```mermaid
flowchart TB
    subgraph Sources["Data Sources"]
        Metrics[CloudWatch Metrics]
        Logs[CloudWatch Logs]
        Traces[X-Ray Traces]
    end

    subgraph Dashboard["CloudWatch Dashboards"]
        APIHealth[API Health]
        ErrorRates[Error Rates]
        Latency[Latency p50/p99]
        AIUsage[AI API Usage]
        Cost[Cost Tracking]
    end

    subgraph Alerts["Alert System"]
        SNS[Amazon SNS]
        PagerDuty[PagerDuty]
    end

    Sources --> Dashboard
    Dashboard --> Alerts
```

### Alert Configuration

| Alert | Threshold | Priority |
|-------|-----------|----------|
| Error Rate | > 1% | P1 - Immediate |
| Latency p99 | > 2s | P2 - 15 min |
| CPU Sustained | > 80% | P3 - 1 hour |
| DB Connections | > 80% pool | P2 - 15 min |
| AI API Failures | > 5% | P2 - 15 min |

---

## Cost Optimization

| Strategy | Implementation | Estimated Savings |
|----------|---------------|-------------------|
| **Spot Instances** | ECS Fargate Spot for workers | ~70% compute |
| **Reserved Capacity** | MongoDB Atlas reserved | ~30% database |
| **Intelligent Tiering** | S3 lifecycle policies | ~40% storage |
| **Aggressive Caching** | CloudFront + Redis | ~50% API calls |
| **Right-sizing** | Regular instance review | ~20% overall |
| **Serverless** | OpenSearch Serverless | Pay-per-use |

---
