


# 📘 Design 
# AI Study & Dev Lab Companion
---

## 1. Overview

The **AI Study & Dev Lab Companion** is a cloud-native, serverless web application designed to provide AI-powered academic assistance to Indian engineering students.

The system enables students to:

* Upload study materials (PDF, TXT, DOCX)
* Store and analyze code snippets
* Ask theory questions grounded in their materials
* Debug and understand code
* Generate practice questions and test cases

The platform uses **Retrieval-Augmented Generation (RAG)** powered by AWS services to ensure responses are context-aware and grounded in user-uploaded materials.

The architecture is fully built on AWS to ensure:

* Scalability
* Security
* High availability
* Cost efficiency

---

# 2. Architecture

## High-Level Architecture 
```mermaid
graph TB
    subgraph "Client Layer"
        WebUI[React Web Application]
    end
    
    subgraph "AWS API Layer"
        APIGW[Amazon API Gateway]
        Lambda[AWS Lambda Functions]
        Cognito[Amazon Cognito]
    end
    
    subgraph "AI & Processing Layer"
        Bedrock[Amazon Bedrock]
        Textract[Amazon Textract]
        OpenSearch[Amazon OpenSearch (Vector)]
    end
    
    subgraph "Storage Layer"
        S3[Amazon S3]
        RDS[Amazon RDS]
    end
    
    WebUI --> APIGW
    APIGW --> Lambda
    WebUI --> Cognito
    Lambda --> S3
    Lambda --> Textract
    Lambda --> OpenSearch
    Lambda --> Bedrock
    Lambda --> RDS
```

---

# 3. Technology Stack

## Frontend

* React 18 with TypeScript
* Tailwind CSS
* Monaco Editor (code editing)
* Axios (API communication)

## Backend (Serverless)

* AWS Lambda (business logic)
* Amazon API Gateway (REST APIs)
* Amazon Cognito (authentication)
* Amazon S3 (document storage)
* Amazon Textract (text extraction from PDFs)
* Amazon OpenSearch (vector similarity search)
* Amazon Bedrock (LLM inference)
* Amazon RDS (relational metadata storage)

---

# 4. Core System Flow

---

## 4.1 Study Material Upload Flow

1. Student uploads document via frontend.
2. File is securely stored in Amazon S3.
3. AWS Lambda triggers document processing.
4. Amazon Textract extracts text.
5. Text is chunked into segments.
6. Embeddings are generated using Amazon Bedrock.
7. Embeddings stored in Amazon OpenSearch vector index.

This enables semantic retrieval for future AI queries.

---

## 4.2 Theory Query (RAG Flow)

1. Student submits question.
2. Lambda generates embedding for query using Bedrock.
3. OpenSearch performs similarity search.
4. Top relevant chunks retrieved.
5. Context + question sent to Bedrock.
6. Response generated with citations.
7. Response stored in RDS as conversation history.

---

## 4.3 Code Explanation & Debugging Flow

1. Student pastes code.
2. Lambda detects language.
3. Code sent to Amazon Bedrock.
4. Structured response returned:

   * Explanation
   * Bugs (if any)
   * Suggested fixes
   * Test cases

---

# 5. Components and Interfaces

---

## 5.1 Frontend Components

### MainLayout

```typescript
interface MainLayoutProps {
  user: AuthenticatedUser;
  onLogout: () => void;
}

interface AuthenticatedUser {
  id: string;
  email: string;
  name: string;
}
```

---

### MaterialUploader

```typescript
interface StudyMaterial {
  id: string;
  filename: string;
  fileType: 'pdf' | 'txt' | 'docx';
  uploadDate: Date;
  fileSize: number;
  processingStatus: 'pending' | 'processing' | 'completed' | 'failed';
}
```

---

### CodeEditor

```typescript
interface CodeSnippet {
  id: string;
  title: string;
  code: string;
  language: string;
  createdAt: Date;
}
```

---

### ChatInterface

```typescript
interface Message {
  id: string;
  role: 'user' | 'assistant';
  content: string;
  timestamp: Date;
  citations?: Citation[];
}

interface Citation {
  documentName: string;
  pageNumber?: number;
  excerpt: string;
}
```

---

# 6. Backend API Endpoints (API Gateway)

---

## Authentication (Cognito-Based)

Authentication handled via Amazon Cognito.

Frontend uses JWT issued by Cognito.

---

## Material Endpoints

```typescript
POST /materials/upload
GET /materials
DELETE /materials/{id}
GET /materials/{id}/status
```

---

## Code Snippet Endpoints

```typescript
POST /snippets
GET /snippets
DELETE /snippets/{id}
```

---

## AI Endpoints

```typescript
POST /chat/query
GET /chat/history
GET /chat/conversation/{id}
```

---

# 7. Data Storage Design

---

## 7.1 Amazon RDS Schema

### Users

* id (UUID)
* email
* name
* created_at

### Study Materials

* id
* user_id
* filename
* file_type
* s3_path
* upload_date
* processing_status

### Code Snippets

* id
* user_id
* title
* code
* language
* created_at

### Conversations

* id
* user_id
* created_at
* updated_at

### Messages

* id
* conversation_id
* role
* content
* metadata (JSON)
* created_at

---

## 7.2 OpenSearch Vector Schema

```typescript
interface VectorRecord {
  id: string;
  values: number[];
  metadata: {
    userId: string;
    materialId: string;
    documentName: string;
    chunkText: string;
    pageNumber?: number;
  };
}
```

---

## 7.3 S3 File Structure

```
s3://ai-study-dev-lab/
   └── users/
        └── {userId}/
             └── materials/
                  └── {materialId}/
                       └── file.pdf
```

---

# 8. Security Architecture

* Authentication via Amazon Cognito
* Role-based access control
* Data isolation per user
* S3 bucket access policies
* HTTPS enforced via API Gateway
* IAM roles for Lambda
* Encryption at rest (S3, RDS)
* Encryption in transit (TLS)

---

# 9. Correctness Properties

The system enforces correctness properties aligned with the requirements document.

Key Guarantees:

1. File size validation (≤ 50MB)
2. Supported formats: PDF, TXT, DOCX
3. Citation validity (must reference existing document)
4. User data isolation
5. Conversation retention ≥ 90 days
6. Minimum 5 test cases per generation
7. Difficulty distribution in practice questions
8. Structured debug responses

(All 29 properties from original design remain applicable.)

---

# 10. Error Handling Strategy

## Error Categories

* 400: Validation errors
* 401: Authentication failures
* 403: Authorization failures
* 404: Resource not found
* 422: Processing errors
* 429: Rate limiting
* 500: System failures

AI service timeouts capped at 30 seconds.

---

# 11. Testing Strategy

## Unit Testing

* Lambda business logic
* Input validation
* Authentication checks
* RAG retrieval correctness

## Property-Based Testing

Using `fast-check` for:

* File size validation
* Format validation
* Citation consistency
* Test case completeness
* Question count bounds
* User isolation guarantees

## Coverage Goals

* Backend: 80%+
* Critical flows: 95%+
* All correctness properties: 100% coverage

---

# 12. Scalability & Future Vision

The AWS serverless architecture ensures:

* Horizontal scaling via Lambda
* Elastic storage via S3
* High availability via managed services
* Multi-university deployment capability
* Regional language model extension via Bedrock

Future extensions:

* LMS integration
* Faculty analytics dashboard
* Multi-language academic support
* Offline caching mode

---

