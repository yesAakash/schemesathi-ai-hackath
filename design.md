# SchemeSathi System Design Document

## 1. System Overview

SchemeSathi is an AI-powered government scheme eligibility copilot designed for Indian citizens. The system uses a guided questionnaire approach combined with Retrieval-Augmented Generation (RAG) over a curated corpus of 10-20 government schemes to provide personalized eligibility assessments, document checklists, and application guidance in Hindi and English.

### Core Value Proposition
- **Guided Discovery**: Structured questionnaire eliminates overwhelming scheme browsing
- **AI-Powered Assessment**: LLM reasoning provides accurate eligibility classification
- **Actionable Guidance**: Complete document lists and step-by-step application instructions
- **Trust Through Citations**: All recommendations backed by official government sources
- **Multilingual Access**: Full Hindi and English support for broader accessibility

### MVP Scope
- 10-20 curated government schemes with official documentation
- Guided questionnaire (state, age, income, category, occupation)
- Three-tier eligibility classification: Eligible / Not Eligible / Possibly Eligible
- Structured JSON output with reasoning, documents, steps, and citations
- Web interface optimized for mobile and desktop
- No long-term PII storage, session-based processing only

## 2. Architecture

### High-Level Architecture Diagram (Text Description)
```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Streamlit     │    │   API Gateway    │    │  Lambda Layer   │
│   Frontend      │◄──►│   + CORS        │◄──►│  (4 Functions)  │
│                 │    │   + Rate Limit   │    │                 │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                                         │
                       ┌─────────────────────────────────┼─────────────────┐
                       │                                 ▼                 │
                       │                    ┌─────────────────┐            │
                       │                    │  AWS Bedrock    │            │
                       │                    │  (Claude/Titan) │            │
                       │                    └─────────────────┘            │
                       │                                                   │
┌─────────────────┐    │    ┌──────────────────┐    ┌─────────────────┐   │
│   S3 Bucket     │◄───┼───►│  Vector Database │    │   DynamoDB      │◄──┘
│ Scheme Corpus   │    │    │ (OpenSearch/     │    │ Session Store   │
│ (JSON + PDFs)   │    │    │  Pinecone)       │    │ (TTL: 24h)      │
└─────────────────┘    │    └──────────────────┘    └─────────────────┘
                       │
                       │    ┌──────────────────┐
                       └───►│  AWS Translate   │
                            │ (Hindi/English)  │
                            └──────────────────┘
```

### Component Breakdown

#### Frontend Layer
- **Technology**: Streamlit (rapid MVP development)
- **Responsibilities**: 
  - User questionnaire with validation
  - Results display with structured formatting
  - Language selection and switching
  - Disclaimer presentation
- **Deployment**: AWS EC2 or Amplify for simple hosting

#### API Layer (AWS API Gateway)
- **Endpoints**:
  - `POST /questionnaire` - Process user profile
  - `GET /schemes/{profile_id}` - Retrieve matching schemes
  - `POST /classify` - Get eligibility classification
  - `GET /health` - System health check
- **Features**: CORS, rate limiting, request validation, error handling

#### Lambda Functions (Serverless Compute)
1. **questionnaire-handler**: Validates and stores user profile
2. **scheme-matcher**: RAG-based scheme retrieval and ranking
3. **eligibility-classifier**: LLM-based eligibility determination
4. **result-formatter**: Structures output and adds citations

#### Data Layer
- **S3 Bucket**: Scheme corpus (JSON + PDF documents)
- **Vector Database**: Semantic search index for schemes
- **DynamoDB**: Temporary session storage (auto-expire)

#### AI/ML Layer
- **AWS Bedrock**: LLM reasoning (Claude 3 or Titan)
- **AWS Translate**: Hindi/English translation
- **Embeddings**: Text-embedding-ada-002 via Bedrock

## 3. Data Flow

### Complete User Journey (Step-by-Step)

#### Step 1: User Onboarding
```
User Access → Language Selection → Session Creation
```
1. User visits SchemeSathi web interface
2. System presents language choice (Hindi/English)
3. Creates temporary session ID in DynamoDB (TTL: 24h)
4. Displays welcome message and privacy notice

#### Step 2: Profile Collection
```
Questionnaire Display → Input Validation → Profile Storage
```
1. System presents guided questionnaire:
   - **Mandatory**: State, Age, Annual Income
   - **Optional**: Category (SC/ST/OBC/General), Occupation
2. Frontend validates inputs (age: 18-100, income: positive number)
3. Profile data sent to `questionnaire-handler` Lambda
4. Lambda stores profile in DynamoDB with session ID

#### Step 3: Scheme Matching (RAG Pipeline)
```
Profile → Embedding → Vector Search → Candidate Schemes
```
1. `scheme-matcher` Lambda receives profile data
2. Converts profile to embedding vector using Bedrock
3. Performs semantic search against scheme corpus in vector database
4. Retrieves top 8-10 candidate schemes based on similarity scores
5. Returns candidate list with relevance scores

#### Step 4: Eligibility Classification
```
Candidates → LLM Prompting → Structured Output → Validation
```
1. `eligibility-classifier` Lambda processes each candidate scheme
2. Constructs structured prompt with scheme criteria + user profile
3. Sends prompt to AWS Bedrock (Claude 3)
4. Parses JSON response for eligibility status and reasoning
5. Validates output structure against required schema
6. Handles malformed responses with retry logic

#### Step 5: Result Formatting and Presentation
```
Classifications → Citation Addition → Translation → Display
```
1. `result-formatter` Lambda aggregates all classifications
2. Adds official source citations for each recommendation
3. Translates content to user's selected language (AWS Translate)
4. Adds mandatory disclaimer in appropriate language
5. Returns structured JSON to frontend
6. Frontend renders results with clear sections and formatting

## 4. RAG Pipeline Design

### Corpus Preparation
```
Official Documents → Text Extraction → Chunking → Embedding → Indexing
```

#### Document Processing
1. **Source Collection**: Official PDFs and web pages from government portals
2. **Text Extraction**: PyPDF2 for PDFs, BeautifulSoup for web content
3. **Chunking Strategy**: 
   - Semantic chunking by scheme sections (eligibility, documents, process)
   - Maximum 512 tokens per chunk with 50-token overlap
   - Preserve document structure and metadata

#### Embedding and Indexing
1. **Embedding Model**: Amazon Titan Embeddings G1 - Text (1536 dimensions)
2. **Vector Database**: AWS OpenSearch with k-NN plugin
3. **Index Structure**:
   ```json
   {
     "scheme_id": "string",
     "chunk_id": "string", 
     "content": "string",
     "embedding": [1536 floats],
     "metadata": {
       "section_type": "eligibility|documents|process",
       "source_url": "string",
       "page_number": "number"
     }
   }
   ```

### Retrieval Process
```
User Query → Query Embedding → Similarity Search → Reranking → Context Assembly
```

#### Query Processing
1. **Profile Vectorization**: Convert user profile to natural language query
   - Example: "35-year-old farmer from Maharashtra with annual income ₹2,50,000"
2. **Query Embedding**: Generate embedding using same Titan model
3. **Similarity Search**: k-NN search in OpenSearch (k=20)
4. **Reranking**: Score by relevance and recency of scheme information

#### Context Assembly
1. **Chunk Aggregation**: Group related chunks by scheme_id
2. **Context Window Management**: Fit within 4000-token limit for LLM
3. **Metadata Preservation**: Maintain source citations and page references

## 5. LLM Prompting and Output Schema

### Eligibility Classification Prompt
```
SYSTEM: You are an expert government scheme eligibility assessor for India. Analyze user profiles against official scheme criteria and provide structured assessments.

SCHEME INFORMATION:
Name: {scheme_name}
Eligibility Criteria: {criteria_text}
Required Documents: {documents_list}
Application Process: {process_steps}
Official Source: {source_url} (Page {page_number})

USER PROFILE:
State: {state}
Age: {age} years
Annual Income: ₹{income}
Category: {category} (if provided)
Occupation: {occupation} (if provided)

TASK: Classify eligibility and return structured JSON response.

REQUIRED OUTPUT FORMAT:
{
  "eligibility_status": "ELIGIBLE|NOT_ELIGIBLE|POSSIBLY_ELIGIBLE",
  "explanation": "Clear reasoning in simple language (max 150 words)",
  "confidence_score": 0.0-1.0,
  "missing_information": ["list of missing data needed for final determination"],
  "required_documents": [
    {
      "document": "document name",
      "mandatory": true/false,
      "alternatives": ["alternative documents if any"]
    }
  ],
  "application_steps": [
    {
      "step": 1,
      "description": "Simple step description",
      "url": "official link if available",
      "estimated_time": "time estimate"
    }
  ],
  "citations": [
    {
      "source": "document name",
      "page": "page number",
      "url": "official source url",
      "section": "specific section referenced"
    }
  ],
  "important_notes": ["critical deadlines or special requirements"]
}

CLASSIFICATION RULES:
1. ELIGIBLE: User meets ALL mandatory criteria
2. NOT_ELIGIBLE: User fails one or more mandatory criteria  
3. POSSIBLY_ELIGIBLE: Criteria unclear or missing information needed
4. Base decisions ONLY on provided scheme criteria
5. Use simple language, avoid legal jargon
6. Always include specific source citations
7. Never make assumptions about unstated criteria
8. If income limits vary by state/category, specify which applies
```

### Output Schema Validation
```python
ELIGIBILITY_RESPONSE_SCHEMA = {
    "type": "object",
    "required": ["eligibility_status", "explanation", "confidence_score", 
                "required_documents", "application_steps", "citations"],
    "properties": {
        "eligibility_status": {
            "type": "string",
            "enum": ["ELIGIBLE", "NOT_ELIGIBLE", "POSSIBLY_ELIGIBLE"]
        },
        "explanation": {
            "type": "string",
            "maxLength": 500
        },
        "confidence_score": {
            "type": "number",
            "minimum": 0.0,
            "maximum": 1.0
        },
        "missing_information": {
            "type": "array",
            "items": {"type": "string"}
        },
        "required_documents": {
            "type": "array",
            "items": {
                "type": "object",
                "required": ["document", "mandatory"],
                "properties": {
                    "document": {"type": "string"},
                    "mandatory": {"type": "boolean"},
                    "alternatives": {
                        "type": "array",
                        "items": {"type": "string"}
                    }
                }
            }
        },
        "application_steps": {
            "type": "array",
            "items": {
                "type": "object",
                "required": ["step", "description"],
                "properties": {
                    "step": {"type": "integer"},
                    "description": {"type": "string"},
                    "url": {"type": "string"},
                    "estimated_time": {"type": "string"}
                }
            }
        },
        "citations": {
            "type": "array",
            "items": {
                "type": "object",
                "required": ["source", "url"],
                "properties": {
                    "source": {"type": "string"},
                    "page": {"type": "string"},
                    "url": {"type": "string"},
                    "section": {"type": "string"}
                }
            }
        }
    }
}
```

## 6. Data Model

### User Profile Schema
```json
{
  "session_id": "uuid4",
  "profile": {
    "state": "string (required)",
    "age": "integer (required, 18-100)",
    "annual_income": "integer (required, > 0)",
    "category": "string (optional: SC/ST/OBC/General)",
    "occupation": "string (optional)"
  },
  "language": "string (en|hi)",
  "created_at": "ISO timestamp",
  "ttl": "unix timestamp (24h expiry)",
  "ip_hash": "string (anonymized for rate limiting)"
}
```

### Scheme Record Schema
```json
{
  "scheme_id": "string (unique)",
  "metadata": {
    "name": {
      "english": "string",
      "hindi": "string"
    },
    "description": {
      "english": "string (max 200 chars)",
      "hindi": "string (max 200 chars)"
    },
    "ministry": "string",
    "launch_date": "ISO date",
    "last_updated": "ISO timestamp"
  },
  "eligibility_criteria": {
    "age": {
      "min": "integer (optional)",
      "max": "integer (optional)"
    },
    "income": {
      "max": "integer (annual, INR)",
      "varies_by_state": "boolean"
    },
    "states": ["array of state codes or 'ALL'"],
    "categories": ["array: SC/ST/OBC/General/ALL"],
    "occupations": ["array of occupation types or 'ALL'"],
    "additional_criteria": "string (free text)"
  },
  "benefits": {
    "type": "string (financial|subsidy|service)",
    "amount": "string (if applicable)",
    "description": {
      "english": "string",
      "hindi": "string"
    }
  },
  "required_documents": [
    {
      "document": "string",
      "mandatory": "boolean",
      "alternatives": ["array of strings"],
      "notes": "string (optional)"
    }
  ],
  "application_process": [
    {
      "step": "integer",
      "description": {
        "english": "string",
        "hindi": "string"
      },
      "url": "string (optional)",
      "estimated_time": "string (optional)"
    }
  ],
  "official_sources": [
    {
      "type": "string (pdf|website|notification)",
      "url": "string",
      "title": "string",
      "page_reference": "string (for PDFs)",
      "last_verified": "ISO date"
    }
  ],
  "embedding_metadata": {
    "chunks": ["array of chunk IDs"],
    "last_indexed": "ISO timestamp"
  }
}
```

### Session Management
```python
# DynamoDB Table: user_sessions
{
  "session_id": "partition_key",
  "profile_data": "json_string",
  "language": "string",
  "created_at": "timestamp",
  "ttl": "number (auto-delete after 24h)",
  "request_count": "number (rate limiting)"
}

# DynamoDB Table: scheme_cache
{
  "profile_hash": "partition_key", 
  "results": "json_string",
  "created_at": "timestamp",
  "ttl": "number (auto-delete after 1h)"
}
```

## 7. Trust and Safety Layer

### Citation System
```python
class CitationManager:
    def add_citation(self, claim: str, source: dict) -> str:
        """Add citation link to any factual claim"""
        return f"{claim} [Source: {source['title']}, Page {source['page']}]"
    
    def validate_sources(self, citations: list) -> bool:
        """Verify all source URLs are accessible"""
        for citation in citations:
            if not self.check_url_accessible(citation['url']):
                return False
        return True
```

### Mandatory Disclaimer Implementation
```python
DISCLAIMERS = {
    "en": {
        "text": "⚠️ This is AI-assisted guidance based on public sources. Please verify eligibility and requirements from official government portals before applying.",
        "position": "before_results"
    },
    "hi": {
        "text": "⚠️ यह सार्वजनिक स्रोतों पर आधारित AI सहायता है। आवेदन करने से पहले कृपया आधिकारिक सरकारी पोर्टल से पात्रता और आवश्यकताओं की पुष्टि करें।",
        "position": "before_results"
    }
}
```

### Information Accuracy Controls
1. **Source Verification**: All scheme data traced to official government sources
2. **Version Control**: Track document versions and update timestamps
3. **Dead Link Detection**: Automated checking of citation URLs
4. **Content Validation**: Manual review of scheme data before indexing
5. **User Feedback**: Report incorrect information mechanism

### Low-Literacy Design Principles
1. **Simple Language**: Avoid legal jargon, use common vocabulary
2. **Bullet Points**: Break complex information into digestible chunks
3. **Visual Hierarchy**: Clear headings and sections
4. **Progressive Disclosure**: Show essential information first
5. **Contextual Help**: Explain technical terms in parentheses

## 8. Privacy and Security Design

### Data Minimization Strategy
```python
class PrivacyManager:
    REQUIRED_FIELDS = ['state', 'age', 'annual_income']
    OPTIONAL_FIELDS = ['category', 'occupation']
    
    def collect_minimal_data(self, user_input: dict) -> dict:
        """Collect only essential data for eligibility assessment"""
        profile = {}
        for field in self.REQUIRED_FIELDS:
            if field not in user_input:
                raise ValueError(f"Required field {field} missing")
            profile[field] = user_input[field]
        
        for field in self.OPTIONAL_FIELDS:
            if field in user_input and user_input[field]:
                profile[field] = user_input[field]
        
        return profile
```

### Session-Based Processing
1. **No Persistent Storage**: User data deleted after session expires
2. **Auto-Expiry**: DynamoDB TTL set to 24 hours maximum
3. **Session Isolation**: Each session gets unique ID, no cross-session data
4. **Memory Cleanup**: Lambda functions clear variables after execution

### Anonymization and Logging
```python
class LoggingManager:
    def anonymize_profile(self, profile: dict) -> dict:
        """Remove PII while preserving analytics value"""
        return {
            'state': profile['state'],
            'age_range': self.get_age_range(profile['age']),
            'income_bracket': self.get_income_bracket(profile['annual_income']),
            'has_category': 'category' in profile,
            'has_occupation': 'occupation' in profile
        }
    
    def log_request(self, session_id: str, profile: dict, results: list):
        """Log anonymized request for analytics"""
        log_entry = {
            'timestamp': datetime.utcnow().isoformat(),
            'session_hash': hashlib.sha256(session_id.encode()).hexdigest()[:8],
            'profile': self.anonymize_profile(profile),
            'schemes_matched': len(results),
            'eligible_count': len([r for r in results if r['status'] == 'ELIGIBLE'])
        }
        logger.info(json.dumps(log_entry))
```

### Security Controls
1. **API Rate Limiting**: 10 requests per minute per IP
2. **Input Validation**: Strict validation of all user inputs
3. **CORS Configuration**: Restrict to frontend domain only
4. **HTTPS Only**: All communications encrypted in transit
5. **IAM Roles**: Least privilege access for all AWS services

## 9. AWS Service Mapping

### Service Architecture
```
┌─────────────────────────────────────────────────────────────┐
│                     AWS Account                             │
├─────────────────────────────────────────────────────────────┤
│  Compute Layer                                              │
│  ├─ API Gateway (REST API)                                  │
│  ├─ Lambda Functions (Python 3.9)                          │
│  │  ├─ questionnaire-handler (512MB, 30s timeout)          │
│  │  ├─ scheme-matcher (1GB, 60s timeout)                   │
│  │  ├─ eligibility-classifier (1GB, 120s timeout)          │
│  │  └─ result-formatter (512MB, 30s timeout)               │
│  └─ EC2 t3.micro (Streamlit frontend)                      │
├─────────────────────────────────────────────────────────────┤
│  Storage Layer                                              │
│  ├─ S3 Bucket (scheme-corpus)                              │
│  │  ├─ /schemes/*.json (structured data)                   │
│  │  └─ /documents/*.pdf (source documents)                 │
│  ├─ DynamoDB Tables                                         │
│  │  ├─ user_sessions (on-demand billing)                   │
│  │  └─ scheme_cache (on-demand billing)                    │
│  └─ OpenSearch Domain (t3.small.search, 1 node)           │
├─────────────────────────────────────────────────────────────┤
│  AI/ML Layer                                               │
│  ├─ Bedrock (Claude 3 Haiku)                              │
│  ├─ Bedrock (Titan Embeddings G1)                         │
│  └─ Translate (on-demand)                                  │
├─────────────────────────────────────────────────────────────┤
│  Monitoring & Security                                      │
│  ├─ CloudWatch (logs, metrics, alarms)                     │
│  ├─ IAM Roles & Policies                                   │
│  └─ VPC (optional, for enhanced security)                  │
└─────────────────────────────────────────────────────────────┘
```

### Cost Optimization Strategy
```python
# Estimated Monthly Costs (100 users/day)
COST_BREAKDOWN = {
    "Lambda": "$5-10 (3000 invocations/day)",
    "API Gateway": "$3-5 (3000 requests/day)", 
    "DynamoDB": "$1-2 (on-demand, auto-expire)",
    "S3": "$1 (20 schemes + documents)",
    "OpenSearch": "$25 (t3.small.search)",
    "Bedrock": "$15-30 (Claude 3 Haiku)",
    "Translate": "$2-5 (cached translations)",
    "EC2": "$8 (t3.micro for frontend)",
    "Total": "$60-86/month"
}
```

### Resource Configuration
```yaml
# Lambda Function Configurations
questionnaire_handler:
  runtime: python3.9
  memory: 512MB
  timeout: 30s
  environment:
    DYNAMODB_TABLE: user_sessions
    
scheme_matcher:
  runtime: python3.9
  memory: 1024MB
  timeout: 60s
  environment:
    OPENSEARCH_ENDPOINT: ${opensearch_domain}
    S3_BUCKET: scheme-corpus
    
eligibility_classifier:
  runtime: python3.9
  memory: 1024MB
  timeout: 120s
  environment:
    BEDROCK_REGION: us-east-1
    MODEL_ID: anthropic.claude-3-haiku-20240307-v1:0
    
result_formatter:
  runtime: python3.9
  memory: 512MB
  timeout: 30s
  environment:
    TRANSLATE_REGION: us-east-1
```

## 10. Scalability Model

### Current MVP Limits
- **Concurrent Users**: 100 simultaneous users
- **Schemes**: 10-20 curated schemes
- **Languages**: 2 (Hindi, English)
- **Response Time**: <10 seconds end-to-end
- **Daily Requests**: 3,000 eligibility assessments

### Horizontal Scaling Strategy
```python
class ScalingConfiguration:
    LAMBDA_SCALING = {
        "concurrent_executions": 100,
        "reserved_concurrency": 50,
        "provisioned_concurrency": 10  # for cold start reduction
    }
    
    OPENSEARCH_SCALING = {
        "instance_type": "t3.small.search",  # MVP
        "instance_count": 1,
        "upgrade_path": "t3.medium.search",  # 10x users
        "multi_az": False  # enable for production
    }
    
    CACHING_STRATEGY = {
        "elasticache": False,  # not needed for MVP
        "lambda_cache": True,  # in-memory caching
        "api_gateway_cache": False,  # enable for production
        "cloudfront": False  # enable for global distribution
    }
```

### Performance Optimization
1. **Lambda Optimization**:
   - Connection pooling for database connections
   - Reuse of embedding models across invocations
   - Async processing where possible

2. **Vector Search Optimization**:
   - Reduce embedding dimensions if accuracy permits
   - Implement approximate nearest neighbor search
   - Cache frequent query embeddings

3. **LLM Optimization**:
   - Use Claude 3 Haiku (fastest, cheapest)
   - Implement prompt caching for repeated patterns
   - Batch multiple scheme evaluations when possible

### Future Scaling Path (Post-MVP)
```
Phase 1 (MVP): 100 users/day
├─ Single region deployment
├─ Basic monitoring
└─ Manual scheme updates

Phase 2 (Growth): 1,000 users/day  
├─ Multi-AZ deployment
├─ ElastiCache for caching
├─ CloudFront CDN
└─ Automated monitoring

Phase 3 (Scale): 10,000 users/day
├─ Multi-region deployment
├─ Auto-scaling groups
├─ Advanced caching strategies
└─ ML-based optimization
```

## 11. Observability and Logging

### Monitoring Dashboard
```python
CLOUDWATCH_METRICS = {
    "business_metrics": [
        "schemes_matched_per_user",
        "eligibility_success_rate", 
        "user_completion_rate",
        "language_preference_distribution"
    ],
    "technical_metrics": [
        "lambda_duration",
        "lambda_errors", 
        "api_gateway_latency",
        "bedrock_token_usage",
        "opensearch_query_time"
    ],
    "cost_metrics": [
        "bedrock_cost_per_day",
        "lambda_invocation_cost",
        "opensearch_cost_trend"
    ]
}
```

### Structured Logging
```python
import structlog

logger = structlog.get_logger()

class RequestLogger:
    def log_eligibility_request(self, session_id: str, profile: dict, 
                              schemes_found: int, processing_time: float):
        logger.info(
            "eligibility_assessment_completed",
            session_id=session_id[:8],  # truncated for privacy
            user_state=profile['state'],
            age_bracket=self.get_age_bracket(profile['age']),
            income_bracket=self.get_income_bracket(profile['annual_income']),
            schemes_matched=schemes_found,
            processing_time_ms=processing_time * 1000,
            timestamp=datetime.utcnow().isoformat()
        )
```

### Error Tracking and Alerting
```python
CLOUDWATCH_ALARMS = {
    "high_error_rate": {
        "metric": "lambda_errors",
        "threshold": "> 5% in 5 minutes",
        "action": "SNS notification"
    },
    "slow_response_time": {
        "metric": "api_latency_p95", 
        "threshold": "> 15 seconds",
        "action": "SNS notification"
    },
    "bedrock_quota_exceeded": {
        "metric": "bedrock_throttling",
        "threshold": "> 0 in 1 minute",
        "action": "SNS notification + auto-scaling"
    }
}
```

### User Analytics (Privacy-Preserving)
```python
class AnalyticsCollector:
    def track_user_journey(self, session_hash: str, events: list):
        """Track user behavior without storing PII"""
        journey = {
            'session_hash': session_hash,
            'events': [
                {
                    'event': event['type'],
                    'timestamp': event['timestamp'],
                    'metadata': self.anonymize_metadata(event['data'])
                }
                for event in events
            ]
        }
        self.send_to_analytics(journey)
```

## 12. Error Handling Strategy

### Error Classification
```python
class ErrorTypes:
    USER_INPUT_ERROR = "user_input_error"      # 400 Bad Request
    SCHEME_NOT_FOUND = "scheme_not_found"      # 404 Not Found  
    LLM_SERVICE_ERROR = "llm_service_error"    # 502 Bad Gateway
    RATE_LIMIT_ERROR = "rate_limit_exceeded"   # 429 Too Many Requests
    SYSTEM_ERROR = "internal_server_error"     # 500 Internal Error
```

### Graceful Degradation
```python
class FallbackManager:
    def handle_bedrock_failure(self, scheme: dict, profile: dict) -> dict:
        """Fallback to rule-based classification when LLM fails"""
        logger.warning("bedrock_unavailable_using_fallback")
        
        # Simple rule-based eligibility check
        eligible = self.check_basic_eligibility(scheme, profile)
        
        return {
            "eligibility_status": "POSSIBLY_ELIGIBLE" if eligible else "NOT_ELIGIBLE",
            "explanation": "Basic eligibility check completed. LLM service temporarily unavailable.",
            "confidence_score": 0.6,
            "required_documents": scheme.get('required_documents', []),
            "application_steps": scheme.get('application_process', []),
            "citations": scheme.get('official_sources', []),
            "fallback_used": True
        }
    
    def handle_opensearch_failure(self, profile: dict) -> list:
        """Fallback to cached popular schemes when search fails"""
        logger.warning("opensearch_unavailable_using_cache")
        
        # Return most popular schemes for user's state
        cached_schemes = self.get_cached_schemes_by_state(profile['state'])
        return cached_schemes[:5]  # Return top 5
```

### Retry Logic with Exponential Backoff
```python
import backoff

class ServiceClient:
    @backoff.on_exception(
        backoff.expo,
        (ConnectionError, TimeoutError),
        max_tries=3,
        max_time=30
    )
    def call_bedrock(self, prompt: str) -> dict:
        """Call Bedrock with automatic retry on transient failures"""
        try:
            response = self.bedrock_client.invoke_model(
                modelId='anthropic.claude-3-haiku-20240307-v1:0',
                body=json.dumps({
                    'prompt': prompt,
                    'max_tokens': 1000,
                    'temperature': 0.1
                })
            )
            return json.loads(response['body'].read())
        except Exception as e:
            logger.error("bedrock_call_failed", error=str(e))
            raise
```

### User-Friendly Error Messages
```python
ERROR_MESSAGES = {
    "en": {
        "invalid_age": "Please enter a valid age between 18 and 100 years.",
        "invalid_income": "Please enter a valid annual income amount.",
        "service_unavailable": "Our service is temporarily unavailable. Please try again in a few minutes.",
        "no_schemes_found": "We couldn't find any schemes matching your profile. Try adjusting your information.",
        "processing_timeout": "Processing is taking longer than expected. Please try again."
    },
    "hi": {
        "invalid_age": "कृपया 18 से 100 वर्ष के बीच एक वैध आयु दर्ज करें।",
        "invalid_income": "कृपया एक वैध वार्षिक आय राशि दर्ज करें।", 
        "service_unavailable": "हमारी सेवा अस्थायी रूप से अनुपलब्ध है। कृपया कुछ मिनट बाद पुनः प्रयास करें।",
        "no_schemes_found": "हमें आपकी प्रोफ़ाइल से मेल खाने वाली कोई योजना नहीं मिली। अपनी जानकारी को समायोजित करने का प्रयास करें।",
        "processing_timeout": "प्रसंस्करण में अपेक्षा से अधिक समय लग रहा है। कृपया पुनः प्रयास करें।"
    }
}
```

## 13. MVP Implementation Plan (Solo Developer Friendly)

### Hackathon MVP Build Plan (Day 1–Day 4)

**Day 1: Data Foundation**
- Finalize 10–20 scheme corpus + sources (PDF/URLs)
- Run ingestion: extract text + chunk + attach metadata (scheme_id, section_type, url, page_number)
- Generate embeddings + index into OpenSearch k-NN
- Set up basic AWS infrastructure (S3, DynamoDB, Lambda shells)

**Day 2: Core Backend**
- Build Streamlit UI questionnaire + validation
- Implement scheme-matcher Lambda (top-k retrieval)
- Implement eligibility-classifier Lambda with structured prompt
- Test basic RAG pipeline with sample queries

**Day 3: Integration & Polish**
- Add JSON schema validation + retry + fallback handling
- Add citations rendering + disclaimer block
- Add Hindi/English output (Translate or LLM output)
- Connect frontend to backend APIs

**Day 4: Demo Preparation**
- Test 3 demo profiles end-to-end
- Capture screenshots/video + finalize PPT diagrams
- Push repo + final submission
- Prepare demo script and presentation

### Post-Hackathon Development Plan (4 Weeks)

### Week 1: Foundation Setup
```
Day 1-2: AWS Environment Setup
├─ Create AWS account and configure IAM
├─ Set up S3 bucket for scheme corpus
├─ Configure DynamoDB tables
└─ Set up basic Lambda functions

Day 3-4: Data Preparation  
├─ Research and collect 5 government schemes
├─ Create JSON schema for scheme data
├─ Structure first 5 schemes in JSON format
└─ Upload to S3 with proper metadata

Day 5-7: Basic Backend
├─ Implement questionnaire-handler Lambda
├─ Create simple scheme-matcher (without RAG)
├─ Set up API Gateway endpoints
└─ Test basic API functionality
```

### Week 2: AI Integration
```
Day 8-10: RAG Pipeline
├─ Set up OpenSearch domain
├─ Implement embedding generation
├─ Index scheme documents
└─ Test vector search functionality

Day 11-12: LLM Integration
├─ Set up AWS Bedrock client
├─ Implement eligibility-classifier Lambda
├─ Create structured prompts
└─ Test JSON output parsing

Day 13-14: Frontend Development
├─ Create basic Streamlit application
├─ Implement questionnaire form
├─ Add results display page
└─ Test end-to-end flow
```

### Week 3: Enhancement and Testing
```
Day 15-17: Scheme Expansion
├─ Add 10 more schemes to corpus
├─ Test with diverse user profiles
├─ Refine eligibility classification
└─ Add citation system

Day 18-19: Multilingual Support
├─ Integrate AWS Translate
├─ Add Hindi language support
├─ Test translation accuracy
└─ Add language switching

Day 20-21: Error Handling
├─ Implement fallback mechanisms
├─ Add comprehensive error handling
├─ Test failure scenarios
└─ Add monitoring and logging
```

### Week 4: Polish and Demo Preparation
```
Day 22-24: UI/UX Polish
├─ Improve Streamlit interface design
├─ Add disclaimer and trust elements
├─ Optimize for mobile devices
└─ Add accessibility features

Day 25-26: Performance Optimization
├─ Implement caching strategies
├─ Optimize Lambda function performance
├─ Test under load
└─ Monitor costs and usage

Day 27-28: Demo Preparation
├─ Create demo scenarios and test data
├─ Prepare presentation materials
├─ Record demo videos
└─ Final testing and bug fixes
```

### Development Priorities (Solo Developer)
1. **Start Simple**: Begin with rule-based matching before implementing RAG
2. **Iterate Quickly**: Deploy early and test frequently
3. **Focus on Core**: Prioritize eligibility classification over advanced features
4. **Use Managed Services**: Leverage AWS managed services to reduce complexity
5. **Document Everything**: Keep detailed notes for demo preparation

## 14. Demo Flow Definition

### Demo Scenario 1: Rural Farmer (Hindi)
```
User Profile:
├─ Name: राम कुमार (demonstration only)
├─ State: उत्तर प्रदेश (Uttar Pradesh)
├─ Age: 45 years
├─ Annual Income: ₹1,50,000
├─ Category: General
├─ Occupation: Farmer
└─ Language: Hindi

Expected Results:
├─ PM-KISAN (Eligible)
├─ Pradhan Mantri Fasal Bima Yojana (Eligible)  
├─ Soil Health Card Scheme (Eligible)
└─ Kisan Credit Card (Possibly Eligible - bank verification needed)

Demo Script:
1. "मैं आपको दिखाता हूं कि एक किसान कैसे सरकारी योजनाओं की जानकारी पा सकता है"
2. Fill questionnaire in Hindi
3. Show loading and processing
4. Display results with explanations
5. Click through to official sources
6. Highlight disclaimer and trust elements
```

### Demo Scenario 2: Urban Student (English)
```
User Profile:
├─ Name: Priya Sharma (demonstration only)
├─ State: Maharashtra  
├─ Age: 22 years
├─ Annual Income: ₹3,00,000 (family)
├─ Category: SC
├─ Occupation: Student
└─ Language: English

Expected Results:
├─ Post Matric Scholarship (Eligible)
├─ National Scholarship Portal schemes (Eligible)
├─ Pradhan Mantri Mudra Yojana (Possibly Eligible - for future business)
└─ Stand Up India (Not Eligible - age criteria)

Demo Script:
1. "Let me show how a student can discover scholarship opportunities"
2. Fill questionnaire in English
3. Demonstrate structured output format
4. Show document checklist and application steps
5. Explain "Possibly Eligible" vs "Eligible" distinction
6. Demonstrate citation verification
```

### Demo Scenario 3: Senior Citizen (Mixed Language)
```
User Profile:
├─ Name: Lakshmi Devi (demonstration only)
├─ State: Tamil Nadu
├─ Age: 68 years  
├─ Annual Income: ₹80,000
├─ Category: OBC
├─ Occupation: Retired
└─ Language: English (switch to Hindi mid-demo)

Expected Results:
├─ Pradhan Mantri Vaya Vandana Yojana (Eligible)
├─ National Social Assistance Programme (Eligible)
├─ Ayushman Bharat (Eligible)
└─ Senior Citizen Savings Scheme (Eligible)

Demo Script:
1. "Here's how senior citizens can find relevant schemes"
2. Start in English, switch to Hindi mid-way
3. Show language switching functionality
4. Demonstrate multiple eligible schemes
5. Highlight healthcare and pension schemes
6. Show complete application guidance
```

### Technical Demo Points
```
Performance Metrics to Highlight:
├─ Response time: <10 seconds end-to-end
├─ Accuracy: Show manual verification of results
├─ Coverage: 15-20 schemes in corpus
├─ Languages: Seamless Hindi/English switching
└─ Trust: Every claim has official source citation

Architecture Highlights:
├─ Serverless AWS architecture
├─ RAG-based intelligent matching
├─ Structured LLM output
├─ Privacy-preserving design
└─ Scalable and cost-effective

Business Value Demonstration:
├─ Reduces scheme discovery time from hours to minutes
├─ Eliminates language barriers
├─ Provides actionable guidance, not just information
├─ Builds trust through official source citations
└─ Accessible to users with varying literacy levels
```

### Demo Success Criteria
1. **Complete Flow**: Questionnaire → Results → Citations (all 3 scenarios)
2. **Multi-language**: Demonstrate Hindi and English functionality
3. **Structured Output**: Show consistent JSON-formatted responses
4. **Trust Elements**: Highlight citations and disclaimer
5. **Performance**: Sub-10 second response times
6. **Error Handling**: Demonstrate graceful error recovery
7. **Mobile Responsive**: Show mobile device compatibility

## 15. Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Based on the prework analysis of acceptance criteria, the following properties have been identified for property-based testing. After reviewing all properties for redundancy, these represent the unique validation requirements:

### Property 1: Questionnaire Field Validation
*For any* user input to the questionnaire, the system should validate that mandatory fields (state, age, income) are present and optional fields (category, occupation) are properly handled when provided.
**Validates: Requirements 1.1, 1.2, 1.5**

### Property 2: Language Consistency
*For any* language selection (Hindi or English), all UI elements, error messages, and results should be consistently presented in the selected language throughout the session.
**Validates: Requirements 1.4, 7.1, 7.2, 15.2**

### Property 3: Scheme Corpus Integrity
*For any* scheme stored in the corpus, it should contain all required metadata fields (eligibility criteria, required documents, application procedures, source citations) and maintain source traceability.
**Validates: Requirements 2.2, 2.3, 2.4**

### Property 4: RAG Retrieval Relevance
*For any* user profile provided to the RAG system, retrieved schemes should be ranked by relevance scores and prioritize official government sources over secondary sources.
**Validates: Requirements 3.1, 3.2, 3.3, 3.4**

### Property 5: Eligibility Classification Format
*For any* scheme classification result, the output should use only the three allowed status values ("Eligible", "Not Eligible", "Possibly Eligible") and include structured fields for explanation, documents, steps, and citations.
**Validates: Requirements 4.1, 4.2, 14.1, 14.2**

### Property 6: Missing Information Identification
*For any* "Possibly Eligible" classification, the system should identify and list the specific missing information required for final eligibility determination.
**Validates: Requirements 4.3**

### Property 7: Document and Application Guidance Completeness
*For any* eligible scheme result, the system should provide a comprehensive document checklist and step-by-step application guidance customized for the user's profile attributes.
**Validates: Requirements 5.1, 5.2, 5.3, 5.4**

### Property 8: Citation Completeness and Granularity
*For any* information presented to users, the system should provide citations to official government sources with specific page numbers, document versions, and clear distinction between official and system-generated content.
**Validates: Requirements 6.1, 6.2, 6.3, 6.4**

### Property 9: Translation Preservation
*For any* scheme information translated between Hindi and English, official terminology should be preserved and technical terms should include explanatory text in parentheses when no direct translation exists.
**Validates: Requirements 7.3, 7.4**

### Property 10: Result Structure and Ranking
*For any* query returning multiple schemes, results should be displayed in a structured format with clear sections for eligibility, documents, and steps, ranked by relevance.
**Validates: Requirements 8.2, 8.3, 8.4**

### Property 11: Privacy and Data Protection
*For any* user session, sensitive PII should not be stored beyond the session duration, and any logged information should be anonymized or pseudonymized.
**Validates: Requirements 9.1, 9.3, 9.4**

### Property 12: Performance Requirements
*For any* questionnaire submission, the system should respond within 10 seconds, and RAG retrieval should complete within 5 seconds.
**Validates: Requirements 10.1, 10.2**

### Property 13: Error Handling and Fallbacks
*For any* external service failure, the system should provide fallback responses with cached information, implement retry logic with exponential backoff, and present user-friendly error messages in the selected language.
**Validates: Requirements 12.1, 12.2, 12.5**

### Property 14: Structured Output Validation
*For any* system output, the JSON structure should be validated against the required schema before display, ensuring all required fields are present and properly formatted.
**Validates: Requirements 14.3**

### Property 15: Mandatory Disclaimer Display
*For any* result presentation, the system should display the mandatory disclaimer ("This is AI-assisted guidance based on public sources. Please verify from official portals.") in the selected language before application steps.
**Validates: Requirements 15.1, 15.3**

### Property 16: Recommendation Completeness
*For any* scheme recommendation, it should include complete information for documents, application steps, and source citations to enable user action.
**Validates: Requirements 16.3**

### Property 17: Low-Literacy Formatting
*For any* complex information presented, the system should format it as bullet points and include explanatory text for technical terms to improve accessibility.
**Validates: Requirements 17.2, 17.3**

## 16. Testing Strategy

### Dual Testing Approach

The SchemeSathi system requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests** focus on:
- Specific examples of scheme eligibility scenarios
- Edge cases like empty results, invalid inputs, and service failures
- Integration points between AWS services
- Error conditions and fallback mechanisms
- Demo scenario validation with predefined profiles

**Property Tests** focus on:
- Universal properties that hold across all user profiles and schemes
- Comprehensive input coverage through randomization
- Data integrity and format validation
- Cross-language consistency verification
- Performance characteristics under varied loads

### Property-Based Testing Configuration

- **Testing Library**: Use Hypothesis for Python-based Lambda functions
- **Minimum Iterations**: 100 iterations per property test (due to randomization)
- **Test Tagging**: Each property test must reference its design document property
- **Tag Format**: **Feature: scheme-sathi, Property {number}: {property_text}**
- **Coverage**: Each correctness property must be implemented by a single property-based test

### Unit Testing Balance

Unit tests complement property tests by providing:
- Concrete examples that demonstrate correct behavior
- Validation of specific demo scenarios and edge cases
- Integration testing between AWS services (Bedrock, S3, DynamoDB)
- Error handling verification for specific failure modes
- Performance benchmarking with known inputs

Property tests handle comprehensive input coverage, while unit tests ensure specific critical paths work correctly.

This comprehensive design document provides a complete blueprint for implementing SchemeSathi as a hackathon-ready MVP while maintaining professional standards and scalability for future growth.