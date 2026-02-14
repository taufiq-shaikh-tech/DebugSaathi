# DebugSaathi – System Design Document

## System Architecture

### High-Level Architecture

DebugSaathi follows a modern microservices architecture with clear separation of concerns, enabling scalability, maintainability, and independent deployment of components.

```
┌─────────────────────────────────────────────────────────────────┐
│                         Client Layer                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │ Web App      │  │ Browser Ext  │  │ IDE Plugin   │          │
│  │ (React)      │  │              │  │ (VS Code)    │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      API Gateway Layer                           │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  API Gateway (Kong/AWS API Gateway)                      │   │
│  │  - Rate Limiting  - Authentication  - Load Balancing     │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Application Layer                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │ Error        │  │ AI Service   │  │ User         │          │
│  │ Analysis     │  │              │  │ Management   │          │
│  │ Service      │  │              │  │ Service      │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │ Learning     │  │ Analytics    │  │ Integration  │          │
│  │ Service      │  │ Service      │  │ Service      │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                        Data Layer                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │ PostgreSQL   │  │ Redis Cache  │  │ MongoDB      │          │
│  │ (User Data)  │  │              │  │ (Sessions)   │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
│  ┌──────────────┐  ┌──────────────┐                             │
│  │ S3/Blob      │  │ Vector DB    │                             │
│  │ Storage      │  │ (Embeddings) │                             │
│  └──────────────┘  └──────────────┘                             │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    External Services                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │ OpenAI/      │  │ Auth0/       │  │ Monitoring   │          │
│  │ Anthropic    │  │ Firebase     │  │ (DataDog)    │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
```

### Architecture Principles

- **Microservices**: Independent, loosely coupled services
- **API-First**: RESTful APIs with OpenAPI specification
- **Event-Driven**: Asynchronous communication via message queues
- **Stateless**: Services don't maintain session state
- **Scalable**: Horizontal scaling for high availability
- **Resilient**: Circuit breakers and fallback mechanisms

## Component Description

### 1. Error Analysis Service

**Responsibility**: Parse, categorize, and preprocess error messages

**Key Functions**:
- Error message parsing and normalization
- Language and framework detection
- Stack trace analysis
- Code context extraction
- Error classification (syntax, runtime, logical)

**Technology**: Node.js/Python, Tree-sitter for parsing

### 2. AI Service

**Responsibility**: Generate explanations and solutions using LLMs

**Key Functions**:
- Prompt engineering and optimization
- LLM orchestration (OpenAI, Anthropic, local models)
- Response streaming for real-time feedback
- Context window management
- Token usage optimization
- Caching frequent queries

**Technology**: Python (FastAPI), LangChain, OpenAI SDK

### 3. User Management Service

**Responsibility**: Handle authentication, authorization, and user profiles

**Key Functions**:
- User registration and login
- JWT token management
- Role-based access control (RBAC)
- Profile management
- Subscription and billing integration

**Technology**: Node.js (Express), Auth0/Firebase Auth

### 4. Learning Service

**Responsibility**: Track user progress and provide personalized insights

**Key Functions**:
- Error pattern tracking
- Skill level assessment
- Learning path recommendations
- Progress analytics
- Resource suggestions

**Technology**: Python (FastAPI), scikit-learn

### 5. Analytics Service

**Responsibility**: Collect and process usage metrics

**Key Functions**:
- Event tracking
- Usage statistics
- Performance monitoring
- Error rate analysis
- User behavior insights

**Technology**: Node.js, ClickHouse/TimescaleDB

### 6. Integration Service

**Responsibility**: Handle external integrations and webhooks

**Key Functions**:
- IDE plugin API endpoints
- Browser extension communication
- Third-party webhooks
- CI/CD pipeline integration
- GitHub/GitLab integration

**Technology**: Node.js (Express), WebSocket support

## Frontend Design

### Architecture Pattern

**Component-Based Architecture** using React with TypeScript

```
src/
├── components/
│   ├── common/           # Reusable UI components
│   │   ├── Button/
│   │   ├── Input/
│   │   ├── CodeEditor/
│   │   └── Modal/
│   ├── error-analysis/   # Error analysis features
│   │   ├── ErrorInput/
│   │   ├── ErrorDisplay/
│   │   └── SolutionCard/
│   ├── chat/             # Chat interface
│   │   ├── ChatWindow/
│   │   ├── MessageList/
│   │   └── InputBox/
│   └── dashboard/        # User dashboard
│       ├── StatsCard/
│       ├── HistoryList/
│       └── LearningPath/
├── hooks/                # Custom React hooks
├── services/             # API client services
├── store/                # State management (Redux/Zustand)
├── utils/                # Helper functions
├── types/                # TypeScript definitions
└── pages/                # Route components
```

### State Management

**Zustand** for lightweight, scalable state management

```typescript
// Store structure
{
  user: {
    profile: UserProfile,
    isAuthenticated: boolean,
    preferences: UserPreferences
  },
  errorAnalysis: {
    currentError: ErrorData,
    solutions: Solution[],
    isLoading: boolean,
    history: ErrorHistory[]
  },
  chat: {
    messages: Message[],
    isTyping: boolean
  },
  ui: {
    theme: 'light' | 'dark',
    sidebarOpen: boolean
  }
}
```

### Key Frontend Features

1. **Code Editor Integration**
   - Monaco Editor for syntax highlighting
   - Multi-language support
   - Diff view for before/after comparison

2. **Real-Time Updates**
   - WebSocket connection for streaming responses
   - Optimistic UI updates
   - Loading states and skeletons

3. **Responsive Design**
   - Mobile-first approach
   - Breakpoints: 320px, 768px, 1024px, 1440px
   - Progressive enhancement

4. **Accessibility**
   - ARIA labels and roles
   - Keyboard navigation
   - Screen reader support
   - Color contrast compliance

## Backend Design

### Service Architecture

Each microservice follows a layered architecture:

```
Service/
├── controllers/      # HTTP request handlers
├── services/         # Business logic
├── repositories/     # Data access layer
├── models/           # Data models/schemas
├── middleware/       # Auth, validation, logging
├── utils/            # Helper functions
├── config/           # Configuration
└── tests/            # Unit and integration tests
```

### Error Analysis Service Design

```python
# Core workflow
class ErrorAnalysisService:
    def analyze_error(self, error_data: ErrorInput) -> ErrorAnalysis:
        # 1. Parse and normalize error
        parsed = self.parser.parse(error_data.message)
        
        # 2. Detect language and framework
        context = self.detector.detect_context(
            error_data.code,
            parsed.stack_trace
        )
        
        # 3. Extract relevant code context
        code_context = self.extractor.extract_context(
            error_data.code,
            parsed.line_number
        )
        
        # 4. Classify error type
        classification = self.classifier.classify(parsed)
        
        # 5. Check cache for similar errors
        cached = self.cache.get_similar(parsed, context)
        if cached:
            return cached
        
        # 6. Send to AI service
        analysis = self.ai_client.analyze(
            error=parsed,
            context=code_context,
            classification=classification
        )
        
        # 7. Cache result
        self.cache.store(analysis)
        
        return analysis
```

### AI Service Design

```python
# Prompt engineering and LLM orchestration
class AIService:
    def __init__(self):
        self.llm = OpenAI(model="gpt-4")
        self.embeddings = OpenAIEmbeddings()
        self.vector_store = PineconeVectorStore()
    
    def analyze(self, error, context, classification):
        # 1. Build context-aware prompt
        prompt = self.prompt_builder.build(
            error=error,
            code_context=context,
            error_type=classification,
            user_level=context.user_level
        )
        
        # 2. Retrieve similar solutions from vector DB
        similar = self.vector_store.similarity_search(
            self.embeddings.embed(error.message),
            k=3
        )
        
        # 3. Generate response with streaming
        response = self.llm.stream(
            prompt,
            context=similar,
            temperature=0.7
        )
        
        return response
    
    def generate_solutions(self, analysis):
        # Generate multiple solution approaches
        solutions = []
        for approach in ['quick_fix', 'best_practice', 'refactor']:
            solution = self.llm.generate(
                f"Provide {approach} solution for: {analysis}"
            )
            solutions.append(solution)
        
        return solutions
```

### Database Schema

**PostgreSQL Schema**:

```sql
-- Users table
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    username VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255),
    skill_level VARCHAR(50),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Error sessions table
CREATE TABLE error_sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    error_message TEXT NOT NULL,
    language VARCHAR(50),
    framework VARCHAR(100),
    error_type VARCHAR(50),
    code_snippet TEXT,
    stack_trace TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Solutions table
CREATE TABLE solutions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id UUID REFERENCES error_sessions(id),
    solution_text TEXT NOT NULL,
    solution_type VARCHAR(50),
    code_example TEXT,
    confidence_score FLOAT,
    upvotes INT DEFAULT 0,
    downvotes INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT NOW()
);

-- User progress table
CREATE TABLE user_progress (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    error_type VARCHAR(50),
    occurrences INT DEFAULT 1,
    resolved_count INT DEFAULT 0,
    last_occurrence TIMESTAMP DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_sessions_user ON error_sessions(user_id);
CREATE INDEX idx_sessions_created ON error_sessions(created_at);
CREATE INDEX idx_solutions_session ON solutions(session_id);
CREATE INDEX idx_progress_user ON user_progress(user_id);
```

## API Structure

### RESTful API Endpoints

**Base URL**: `https://api.debugsaathi.com/v1`

#### Authentication Endpoints

```
POST   /auth/register          # Register new user
POST   /auth/login             # User login
POST   /auth/logout            # User logout
POST   /auth/refresh           # Refresh JWT token
GET    /auth/me                # Get current user
```

#### Error Analysis Endpoints

```
POST   /errors/analyze         # Analyze error and get explanation
GET    /errors/:id             # Get specific error session
GET    /errors/history         # Get user's error history
DELETE /errors/:id             # Delete error session
POST   /errors/:id/feedback    # Provide feedback on solution
```

#### Solutions Endpoints

```
GET    /solutions/:sessionId   # Get solutions for error session
POST   /solutions/:id/vote     # Upvote/downvote solution
POST   /solutions/:id/apply    # Mark solution as applied
```

#### Learning Endpoints

```
GET    /learning/progress      # Get user progress
GET    /learning/insights      # Get personalized insights
GET    /learning/resources     # Get recommended resources
GET    /learning/path          # Get learning path
```

#### Chat Endpoints

```
POST   /chat/message           # Send chat message
GET    /chat/history/:sessionId # Get chat history
WS     /chat/stream            # WebSocket for real-time chat
```

### API Request/Response Examples

**POST /errors/analyze**

Request:
```json
{
  "error_message": "TypeError: Cannot read property 'map' of undefined",
  "code_snippet": "const items = data.items;\nconst list = items.map(item => item.name);",
  "language": "javascript",
  "framework": "react",
  "stack_trace": "at Component.render (App.js:15:30)",
  "user_context": {
    "skill_level": "beginner",
    "file_path": "src/App.js"
  }
}
```

Response:
```json
{
  "session_id": "550e8400-e29b-41d4-a716-446655440000",
  "analysis": {
    "error_type": "runtime_error",
    "severity": "high",
    "explanation": "You're trying to use the .map() method on 'items', but 'items' is undefined. This happens when 'data.items' doesn't exist or hasn't loaded yet.",
    "root_cause": "The 'data' object likely hasn't been populated before this code runs, or the API response doesn't include an 'items' property.",
    "affected_line": 2,
    "confidence": 0.95
  },
  "solutions": [
    {
      "id": "sol_1",
      "type": "quick_fix",
      "title": "Add null check",
      "description": "Check if items exists before calling map",
      "code": "const items = data?.items || [];\nconst list = items.map(item => item.name);",
      "explanation": "Using optional chaining (?.) and default value ([]) ensures items is always an array."
    },
    {
      "id": "sol_2",
      "type": "best_practice",
      "title": "Conditional rendering",
      "description": "Only render when data is available",
      "code": "if (!data?.items) return <Loading />;\nconst list = data.items.map(item => item.name);",
      "explanation": "This prevents the component from rendering until data is ready."
    }
  ],
  "learning_resources": [
    {
      "title": "Understanding Optional Chaining in JavaScript",
      "url": "https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Optional_chaining",
      "type": "documentation"
    }
  ],
  "created_at": "2026-02-14T10:30:00Z"
}
```

## Data Flow

### Error Analysis Flow

```
1. User Input
   ↓
2. Frontend validates and formats request
   ↓
3. API Gateway authenticates and routes
   ↓
4. Error Analysis Service receives request
   ↓
5. Parse and normalize error message
   ↓
6. Check Redis cache for similar errors
   ↓
   ├─ Cache Hit → Return cached response
   │
   └─ Cache Miss
      ↓
7. Extract code context and metadata
   ↓
8. Send to AI Service via message queue
   ↓
9. AI Service queries vector DB for similar errors
   ↓
10. Generate prompt with context
    ↓
11. Call LLM API (streaming)
    ↓
12. Stream response back to client via WebSocket
    ↓
13. Store session in PostgreSQL
    ↓
14. Cache result in Redis
    ↓
15. Update user progress in Learning Service
    ↓
16. Log analytics event
```

### Real-Time Chat Flow

```
1. User sends message via WebSocket
   ↓
2. API Gateway validates connection
   ↓
3. Message queued in Redis
   ↓
4. Chat Service processes message
   ↓
5. Retrieve conversation context from MongoDB
   ↓
6. Send to AI Service with full context
   ↓
7. AI generates response (streaming)
   ↓
8. Stream chunks back via WebSocket
   ↓
9. Store message in MongoDB
   ↓
10. Update session metadata
```

## UI/UX Design Approach

### Design Principles

1. **Clarity First**: Clear, jargon-free explanations
2. **Progressive Disclosure**: Show basic info first, details on demand
3. **Immediate Feedback**: Real-time responses and loading states
4. **Learning-Focused**: Educational tone, not just fixes
5. **Accessible**: WCAG 2.1 AA compliance

### Key User Flows

#### Primary Flow: Error Analysis

```
1. Landing Page
   ↓
2. Paste Error / Upload File / Connect IDE
   ↓
3. [Optional] Add code context
   ↓
4. Click "Analyze Error"
   ↓
5. Loading state with progress indicator
   ↓
6. Results Page:
   - Error explanation (collapsible sections)
   - Multiple solution tabs
   - Code diff viewer
   - Related resources
   - Chat for follow-up questions
   ↓
7. Apply solution or ask follow-up
   ↓
8. Provide feedback (thumbs up/down)
```

### Design System

**Color Palette**:
- Primary: #6366F1 (Indigo)
- Secondary: #8B5CF6 (Purple)
- Success: #10B981 (Green)
- Error: #EF4444 (Red)
- Warning: #F59E0B (Amber)
- Background: #F9FAFB (Light) / #111827 (Dark)

**Typography**:
- Headings: Inter (600-700 weight)
- Body: Inter (400-500 weight)
- Code: JetBrains Mono

**Spacing**: 4px base unit (4, 8, 12, 16, 24, 32, 48, 64)

### Component Library

- Buttons: Primary, Secondary, Outline, Ghost
- Inputs: Text, Textarea, Select, File Upload
- Cards: Elevated, Outlined, Interactive
- Modals: Dialog, Drawer, Popover
- Feedback: Toast, Alert, Banner
- Navigation: Navbar, Sidebar, Tabs
- Data Display: Table, List, Code Block

## Technology Stack

### Frontend

- **Framework**: React 18 with TypeScript
- **Build Tool**: Vite
- **State Management**: Zustand
- **Routing**: React Router v6
- **UI Components**: Radix UI + Tailwind CSS
- **Code Editor**: Monaco Editor
- **API Client**: Axios + React Query
- **WebSocket**: Socket.io-client
- **Testing**: Vitest + React Testing Library
- **Linting**: ESLint + Prettier

### Backend

- **API Services**: Node.js (Express) + Python (FastAPI)
- **Language**: TypeScript (Node), Python 3.11+
- **API Documentation**: OpenAPI/Swagger
- **Authentication**: JWT + Auth0
- **Message Queue**: RabbitMQ / AWS SQS
- **Caching**: Redis
- **WebSocket**: Socket.io
- **Testing**: Jest (Node), pytest (Python)
- **Linting**: ESLint, Black, Ruff

### AI/ML

- **LLM**: OpenAI GPT-4, Anthropic Claude
- **Framework**: LangChain
- **Vector Database**: Pinecone / Weaviate
- **Embeddings**: OpenAI text-embedding-3
- **Code Parsing**: Tree-sitter
- **ML Libraries**: scikit-learn, pandas

### Database

- **Primary DB**: PostgreSQL 15
- **Document Store**: MongoDB
- **Cache**: Redis 7
- **Vector DB**: Pinecone
- **Analytics DB**: ClickHouse / TimescaleDB

### Infrastructure

- **Cloud Provider**: AWS / Google Cloud
- **Container**: Docker
- **Orchestration**: Kubernetes
- **API Gateway**: Kong / AWS API Gateway
- **CDN**: CloudFront / Cloudflare
- **Storage**: S3 / Google Cloud Storage
- **Monitoring**: DataDog / New Relic
- **Logging**: ELK Stack (Elasticsearch, Logstash, Kibana)
- **CI/CD**: GitHub Actions / GitLab CI

### DevOps

- **IaC**: Terraform
- **Configuration**: Kubernetes ConfigMaps/Secrets
- **Service Mesh**: Istio (optional)
- **Load Balancer**: AWS ALB / NGINX
- **Secrets Management**: AWS Secrets Manager / HashiCorp Vault

## Deployment Strategy

### Environment Setup

```
Development → Staging → Production
```

**Development**:
- Local Docker Compose setup
- Hot reload enabled
- Mock external services
- Seed data for testing

**Staging**:
- Mirrors production architecture
- Automated deployments from `develop` branch
- Integration testing
- Performance testing

**Production**:
- Multi-region deployment
- Auto-scaling enabled
- Blue-green deployment
- Automated rollback on failure

### Deployment Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Load Balancer (ALB)                      │
└─────────────────────────────────────────────────────────────┘
                              │
                ┌─────────────┴─────────────┐
                ▼                           ▼
┌──────────────────────────┐  ┌──────────────────────────┐
│   Kubernetes Cluster 1   │  │   Kubernetes Cluster 2   │
│   (us-east-1)            │  │   (us-west-2)            │
│                          │  │                          │
│  ┌────────────────────┐  │  │  ┌────────────────────┐  │
│  │ Frontend Pods      │  │  │  │ Frontend Pods      │  │
│  │ (3 replicas)       │  │  │  │ (3 replicas)       │  │
│  └────────────────────┘  │  │  └────────────────────┘  │
│                          │  │                          │
│  ┌────────────────────┐  │  │  ┌────────────────────┐  │
│  │ Backend Pods       │  │  │  │ Backend Pods       │  │
│  │ (5 replicas)       │  │  │  │ (5 replicas)       │  │
│  └────────────────────┘  │  │  └────────────────────┘  │
│                          │  │                          │
│  ┌────────────────────┐  │  │  ┌────────────────────┐  │
│  │ AI Service Pods    │  │  │  │ AI Service Pods    │  │
│  │ (3 replicas)       │  │  │  │ (3 replicas)       │  │
│  └────────────────────┘  │  │  └────────────────────┘  │
└──────────────────────────┘  └──────────────────────────┘
                │                           │
                └─────────────┬─────────────┘
                              ▼
                ┌──────────────────────────┐
                │   Managed Databases      │
                │  - RDS (PostgreSQL)      │
                │  - ElastiCache (Redis)   │
                │  - DocumentDB (MongoDB)  │
                └──────────────────────────┘
```

### CI/CD Pipeline

```yaml
# GitHub Actions workflow
name: Deploy Pipeline

on:
  push:
    branches: [main, develop]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - Checkout code
      - Run unit tests
      - Run integration tests
      - Generate coverage report
  
  build:
    needs: test
    steps:
      - Build Docker images
      - Push to container registry
      - Tag with commit SHA
  
  deploy-staging:
    needs: build
    if: branch == 'develop'
    steps:
      - Deploy to staging cluster
      - Run smoke tests
      - Notify team
  
  deploy-production:
    needs: build
    if: branch == 'main'
    steps:
      - Deploy to production (blue-green)
      - Run health checks
      - Switch traffic to new version
      - Monitor error rates
      - Rollback if error rate > threshold
```

### Scaling Strategy

**Horizontal Scaling**:
- Frontend: Auto-scale based on CPU (50-80% threshold)
- Backend Services: Auto-scale based on request queue length
- AI Service: Scale based on GPU utilization

**Vertical Scaling**:
- Database: Increase instance size during peak hours
- Cache: Increase memory allocation as needed

**Caching Strategy**:
- CDN: Static assets (HTML, CSS, JS, images)
- Redis: API responses, session data, frequent queries
- Browser: Service workers for offline capability

### Monitoring & Observability

**Metrics**:
- Request latency (p50, p95, p99)
- Error rates by service
- AI response time
- Database query performance
- Cache hit ratio

**Alerts**:
- Error rate > 1%
- Response time > 3s
- Database connection pool exhaustion
- High memory/CPU usage
- Failed deployments

**Logging**:
- Structured JSON logs
- Centralized in ELK stack
- Log levels: DEBUG, INFO, WARN, ERROR
- Request tracing with correlation IDs

### Security Measures

- HTTPS/TLS encryption
- API rate limiting (100 req/min per user)
- Input validation and sanitization
- SQL injection prevention (parameterized queries)
- XSS protection (Content Security Policy)
- CORS configuration
- Regular security audits
- Dependency vulnerability scanning
- Secrets rotation
- DDoS protection (CloudFlare)

### Disaster Recovery

- **Backup Strategy**:
  - Database: Daily automated backups, 30-day retention
  - Code: Git version control
  - Configuration: Infrastructure as Code

- **Recovery Time Objective (RTO)**: < 1 hour
- **Recovery Point Objective (RPO)**: < 15 minutes

- **Failover Plan**:
  - Multi-region deployment
  - Automated health checks
  - DNS failover to backup region
  - Database replication across regions

---

**Document Version:** 1.0  
**Last Updated:** February 14, 2026  
**Status:** Technical Design for Hackathon Submission  
**Reviewed By:** Architecture Team
