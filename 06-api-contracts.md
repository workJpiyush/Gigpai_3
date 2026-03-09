# 06. API Contracts & Specifications

**Project:** Gigpai  
**Version:** 1.0  
**Last Updated:** March 2025

---

## 1. API Overview

**Base URL:** `https://api.gigpai.com` (Production)  
**API Version:** `v1`  
**Authentication:** Bearer Token (JWT)  
**Response Format:** JSON  
**Rate Limit:** 100 requests/minute per user

---

## 2. Authentication Endpoints

### 2.1 Register User

```
POST /api/v1/auth/register
Content-Type: application/json

Request Body:
{
  "email": "user@example.com",
  "password": "SecurePass123!",
  "full_name": "John Doe",
  "role": "candidate" | "client"
}

Response: 201 Created
{
  "user": {
    "id": "uuid",
    "email": "user@example.com",
    "role": "candidate"
  },
  "access_token": "eyJhbGc...",
  "refresh_token": "eyJhbGc...",
  "expires_in": 3600
}

Error: 400 Bad Request
{
  "error": "email_already_exists",
  "message": "Email already registered"
}
```

### 2.2 Login

```
POST /api/v1/auth/login
Content-Type: application/json

Request Body:
{
  "email": "user@example.com",
  "password": "SecurePass123!"
}

Response: 200 OK
{
  "user": {
    "id": "uuid",
    "email": "user@example.com",
    "role": "candidate"
  },
  "access_token": "eyJhbGc...",
  "refresh_token": "eyJhbGc...",
  "expires_in": 3600
}

Error: 401 Unauthorized
{
  "error": "invalid_credentials",
  "message": "Email or password is incorrect"
}
```

### 2.3 Refresh Token

```
POST /api/v1/auth/refresh
Content-Type: application/json
Authorization: Bearer <refresh_token>

Response: 200 OK
{
  "access_token": "eyJhbGc...",
  "expires_in": 3600
}
```

### 2.4 Logout

```
POST /api/v1/auth/logout
Authorization: Bearer <access_token>

Response: 204 No Content
```

### 2.5 Get Current User

```
GET /api/v1/auth/me
Authorization: Bearer <access_token>

Response: 200 OK
{
  "id": "uuid",
  "email": "user@example.com",
  "profile": {
    "full_name": "John Doe",
    "avatar_url": "https://...",
    "headline": "Software Engineer",
    "bio": "Passionate developer..."
  },
  "role": "candidate"
}
```

---

## 3. Profile Endpoints

### 3.1 Get Own Profile

```
GET /api/v1/profile
Authorization: Bearer <access_token>

Response: 200 OK
{
  "id": "uuid",
  "user_id": "uuid",
  "full_name": "John Doe",
  "avatar_url": "https://...",
  "headline": "Software Engineer",
  "bio": "...",
  "location": "San Francisco, CA",
  "website_url": "https://johndoe.com",
  "github_url": "https://github.com/johndoe",
  "profile_completeness": 85,
  "skills": [
    {
      "id": "uuid",
      "skill_name": "React",
      "proficiency_level": "advanced",
      "endorsements": 5
    }
  ],
  "experience": [...],
  "education": [...]
}
```

### 3.2 Update Profile

```
PUT /api/v1/profile
Authorization: Bearer <access_token>
Content-Type: application/json

Request Body:
{
  "full_name": "John Doe",
  "headline": "Senior Software Engineer",
  "bio": "...",
  "location": "SF, CA",
  "avatar_url": "https://...",
  "website_url": "https://..."
}

Response: 200 OK
{
  "id": "uuid",
  "full_name": "John Doe",
  "headline": "Senior Software Engineer",
  ...
}
```

### 3.3 Get Public Profile

```
GET /api/v1/profile/public/{username}

Response: 200 OK
{
  "id": "uuid",
  "full_name": "John Doe",
  "avatar_url": "https://...",
  "headline": "Software Engineer",
  "bio": "...",
  "location": "San Francisco, CA",
  "website_url": "https://johndoe.com",
  "github_url": "https://github.com/johndoe",
  "skills": [...],
  "experience": [...],
  "education": [...],
  "projects": [...],
  "evaluations": [
    {
      "id": "uuid",
      "skill_category": "React",
      "score": 8,
      "completed_at": "2025-03-01T10:00:00Z"
    }
  ]
}
```

---

## 4. Resume Endpoints

### 4.1 Upload Resume

```
POST /api/v1/resume/upload
Authorization: Bearer <access_token>
Content-Type: multipart/form-data

Form Data:
- file: <PDF/DOCX file, max 5MB>

Response: 202 Accepted
{
  "id": "uuid",
  "file_name": "resume.pdf",
  "status": "processing",
  "message": "Resume is being parsed..."
}
```

### 4.2 Get Parse Status

```
GET /api/v1/resume/{resumeId}/status
Authorization: Bearer <access_token>

Response: 200 OK
{
  "id": "uuid",
  "status": "completed",
  "parsed_data": {
    "full_name": "John Doe",
    "email": "john@example.com",
    "phone": "+1-555-0123",
    "location": "SF, CA",
    "experience": [
      {
        "company_name": "Tech Corp",
        "position": "Senior Engineer",
        "start_date": "2020-01-01",
        "end_date": null
      }
    ],
    "education": [
      {
        "school_name": "Stanford",
        "degree": "BS",
        "field": "Computer Science"
      }
    ],
    "skills": ["React", "Node.js", "TypeScript"]
  },
  "extraction_confidence": 0.92
}
```

---

## 5. Job Endpoints

### 5.1 List Jobs

```
GET /api/v1/jobs?page=1&limit=20&job_type=full-time&salary_min=50000
Authorization: Bearer <access_token> (Optional)

Query Parameters:
- page: number (default: 1)
- limit: number (default: 20, max: 100)
- job_type: string (full-time, part-time, intern, contract, freelance)
- industry: string
- salary_min: number
- salary_max: number
- search: string (full-text search)
- location: string
- radius: number (in km)

Response: 200 OK
{
  "data": [
    {
      "id": "uuid",
      "title": "Senior React Developer",
      "company": {
        "id": "uuid",
        "name": "Tech Corp",
        "logo_url": "https://..."
      },
      "location": "San Francisco, CA",
      "salary_min": 120000,
      "salary_max": 180000,
      "currency": "USD",
      "job_type": "full-time",
      "posted_at": "2025-03-01T10:00:00Z",
      "match_score": 92 (if authenticated)
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 250,
    "pages": 13
  }
}
```

### 5.2 Get Job Details

```
GET /api/v1/jobs/{jobId}
Authorization: Bearer <access_token> (Optional)

Response: 200 OK
{
  "id": "uuid",
  "title": "Senior React Developer",
  "description": "We are looking for...",
  "requirements": [
    "5+ years React experience",
    "TypeScript proficiency"
  ],
  "nice_to_have": [...],
  "company": {
    "id": "uuid",
    "name": "Tech Corp",
    "description": "...",
    "logo_url": "https://..."
  },
  "location": "San Francisco, CA",
  "latitude": 37.7749,
  "longitude": -122.4194,
  "salary_min": 120000,
  "salary_max": 180000,
  "job_type": "full-time",
  "industry": "Technology",
  "experience_level": "senior",
  "available_positions": 2,
  "posted_at": "2025-03-01T10:00:00Z",
  "applications_count": 15,
  "match_score": 92 (if authenticated),
  "matching_skills": ["React", "TypeScript"],
  "missing_skills": ["GraphQL"]
}
```

### 5.3 Create Job (Client Only)

```
POST /api/v1/jobs
Authorization: Bearer <client_access_token>
Content-Type: application/json

Request Body:
{
  "title": "Senior React Developer",
  "description": "We are looking for...",
  "requirements": ["5+ years React", "TypeScript"],
  "nice_to_have": ["GraphQL", "AWS"],
  "location": "San Francisco, CA",
  "latitude": 37.7749,
  "longitude": -122.4194,
  "salary_min": 120000,
  "salary_max": 180000,
  "currency": "USD",
  "job_type": "full-time",
  "industry": "Technology",
  "experience_level": "senior",
  "available_positions": 2
}

Response: 201 Created
{
  "id": "uuid",
  "title": "Senior React Developer",
  "status": "draft",
  ...
}
```

---

## 6. Skill Evaluation Endpoints

### 6.1 Start Evaluation

```
POST /api/v1/evaluation/start
Authorization: Bearer <access_token>
Content-Type: application/json

Request Body:
{
  "skill_category": "React"
}

Response: 202 Accepted
{
  "id": "uuid",
  "skill_category": "React",
  "status": "in_progress",
  "expires_at": "2025-03-01T11:30:00Z"
}
```

### 6.2 Get Questions

```
GET /api/v1/evaluation/{evaluationId}/questions
Authorization: Bearer <access_token>

Response: 200 OK
{
  "id": "uuid",
  "skill_category": "React",
  "questions": [
    {
      "id": 1,
      "text": "In React, what is the purpose of useEffect?"
    },
    {
      "id": 2,
      "text": "How do you handle errors in async/await?"
    },
    ...
  ],
  "total_questions": 20,
  "time_limit": 30
}
```

### 6.3 Submit Answers

```
POST /api/v1/evaluation/{evaluationId}/submit
Authorization: Bearer <access_token>
Content-Type: application/json

Request Body:
{
  "answers": [
    {
      "question_id": 1,
      "answer": "useEffect is a hook that runs side effects in functional components..."
    },
    {
      "question_id": 2,
      "answer": "..."
    },
    ...
  ],
  "time_spent": 1200 (seconds)
}

Response: 202 Accepted
{
  "id": "uuid",
  "status": "evaluating",
  "message": "Your answers are being evaluated. Results will be available in 2-3 minutes.",
  "will_notify_at": "2025-03-01T10:05:00Z"
}
```

### 6.4 Get Evaluation Results

```
GET /api/v1/evaluation/{evaluationId}/results
Authorization: Bearer <access_token>

Response: 200 OK
{
  "id": "uuid",
  "skill_category": "React",
  "overall_score": 8,
  "feedback": {
    "summary": "Strong foundational knowledge with good grasp of hooks...",
    "strengths": [
      "Excellent understanding of component lifecycle",
      "Good knowledge of hooks"
    ],
    "improvements": [
      "Could improve on error handling patterns",
      "Need more experience with performance optimization"
    ],
    "detailed_feedback": [
      {
        "question_id": 1,
        "feedback": "Good answer...",
        "score": 8
      },
      ...
    ]
  },
  "completed_at": "2025-03-01T10:03:00Z"
}
```

---

## 7. Matching Endpoints

### 7.1 Get Matches (Candidate)

```
GET /api/v1/matches?sort=score&status=matched
Authorization: Bearer <candidate_token>

Query Parameters:
- sort: score | recent
- status: matched | viewed | applied | accepted | rejected
- page: number
- limit: number

Response: 200 OK
{
  "data": [
    {
      "id": "uuid",
      "job": {
        "id": "uuid",
        "title": "Senior React Developer",
        "company": {
          "name": "Tech Corp",
          "logo_url": "https://..."
        }
      },
      "match_score": 92,
      "skill_score": 0.95,
      "experience_score": 0.88,
      "location_score": 1.0,
      "culture_fit_score": 0.85,
      "matching_skills": ["React", "TypeScript"],
      "missing_skills": ["GraphQL"],
      "status": "matched"
    }
  ],
  "pagination": {...}
}
```

### 7.2 Get Matched Candidates (Client)

```
GET /api/v1/jobs/{jobId}/matches
Authorization: Bearer <client_token>

Response: 200 OK
{
  "data": [
    {
      "id": "uuid",
      "candidate": {
        "id": "uuid",
        "full_name": "John Doe",
        "headline": "Senior Engineer",
        "avatar_url": "https://...",
        "location": "San Francisco, CA"
      },
      "match_score": 92,
      "evaluation_scores": {
        "React": 8,
        "TypeScript": 7
      },
      "status": "matched"
    }
  ]
}
```

---

## 8. Message Endpoints

### 8.1 Send Message

```
POST /api/v1/messages
Authorization: Bearer <access_token>
Content-Type: application/json

Request Body:
{
  "recipient_id": "uuid",
  "content": "Hi, I'm interested in your profile..."
}

Response: 201 Created
{
  "id": "uuid",
  "sender_id": "uuid",
  "recipient_id": "uuid",
  "content": "Hi...",
  "created_at": "2025-03-01T10:00:00Z"
}
```

### 8.2 Get Messages

```
GET /api/v1/messages?conversation_id={conversationId}
Authorization: Bearer <access_token>

Response: 200 OK
{
  "data": [
    {
      "id": "uuid",
      "sender_id": "uuid",
      "content": "Hi...",
      "created_at": "2025-03-01T10:00:00Z",
      "is_read": true
    }
  ]
}
```

---

## 9. Error Responses

### Standard Error Format

```json
{
  "error": "error_code",
  "message": "Human readable message",
  "status": 400,
  "details": {
    "field": "email",
    "reason": "invalid_format"
  }
}
```

### Common Error Codes

| Code | Status | Reason |
|------|--------|--------|
| unauthorized | 401 | Missing or invalid token |
| forbidden | 403 | User lacks permission |
| not_found | 404 | Resource not found |
| validation_error | 400 | Invalid request data |
| rate_limited | 429 | Too many requests |
| server_error | 500 | Internal server error |

---

## 10. Pagination

All list endpoints support pagination:

```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 250,
    "pages": 13,
    "has_next": true,
    "has_previous": false
  }
}
```

---

## 11. Rate Limiting

**Headers in Response:**
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1625097600
```

---

## Document Control

**Version:** 1.0  
**Last Updated:** March 2025  
**API Status:** In Development
