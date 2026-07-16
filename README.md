# AI Learning Studio

> An AI-powered Learning Management System (LMS) built using Java, Spring Boot, Microservices, and Large Language Models (LLMs) to deliver intelligent course generation, contextual question answering, document-based learning, and personalized educational experiences.

![Java](https://img.shields.io/badge/Java-17-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen)
![Gradle](https://img.shields.io/badge/Gradle-Build-blue)
![Microservices](https://img.shields.io/badge/Architecture-Microservices-success)
![License](https://img.shields.io/badge/License-MIT-blue)

---

## 📖 Overview

AI Learning Studio is a production-grade Learning Management System that leverages Generative AI and Retrieval-Augmented Generation (RAG) to create personalized learning experiences.

The platform enables users to:

- 📚 Generate AI-powered learning courses
- 🤖 Chat with uploaded documents
- 📝 Generate quizzes automatically
- 💬 Ask contextual questions
- 📈 Track learning progress
- 🔍 Perform semantic search using embeddings
- 📊 Monitor analytics and user engagement

The application follows a modern cloud-native microservices architecture.

---

## 🚀 Features

### Authentication
- JWT Authentication
- Refresh Tokens
- Role-Based Access Control (RBAC)
- Spring Security 6

### AI Features
- AI Course Generation
- Contextual Question Answering
- AI Chat Assistant
- Quiz Generation
- Personalized Learning Paths
- Prompt Templates
- Streaming Responses
- Retrieval-Augmented Generation (RAG)

### Document Processing
- PDF Upload
- DOCX Upload
- Markdown Upload
- Text Extraction
- Chunking
- Embedding Generation
- Semantic Search

### Learning Platform
- Course Management
- Lesson Management
- Quiz Management
- Progress Tracking
- Notifications
- Analytics Dashboard

---

# 🏗 Architecture

```
                        API Gateway
                             │
         ┌───────────────────┼────────────────────┐
         │                   │                    │
         ▼                   ▼                    ▼
   Auth Service        User Service      Course Service
                                               │
                        ┌──────────────────────┴───────────────┐
                        ▼                                      ▼
                Document Service                     LLM Service
                        │                                      │
                        └──────────────┬───────────────────────┘
                                       ▼
                                  Chat Service
                                       │
                          ┌────────────┴────────────┐
                          ▼                         ▼
                 Notification Service      Analytics Service
```

---

# 🧩 Microservices

- Config Server
- Service Registry (Eureka)
- API Gateway
- Auth Service
- User Service
- Course Service
- Document Service
- LLM Service
- Chat Service
- Quiz Service
- Notification Service
- Analytics Service
- Common Library

---

# 🛠 Tech Stack

## Backend

- Java 17
- Spring Boot 3
- Spring Cloud
- Spring Security
- Spring WebFlux
- Spring Data JPA
- Spring Data MongoDB
- Hibernate
- Gradle

## Databases

- PostgreSQL
- MongoDB
- Redis

## Messaging

- Apache Kafka

## AI

- OpenAI API
- Azure OpenAI (Configurable)
- Embeddings
- Retrieval-Augmented Generation (RAG)

## Cloud & DevOps

- Docker
- Docker Compose
- Kubernetes
- GitHub Actions

## Monitoring

- Spring Boot Actuator
- Prometheus
- Grafana

## Testing

- JUnit 5
- Mockito
- Testcontainers

---

# 📂 Repository Structure

```
ai-learning-studio

├── config-server
├── service-registry
├── api-gateway
├── common-library
├── auth-service
├── user-service
├── course-service
├── document-service
├── llm-service
├── chat-service
├── quiz-service
├── notification-service
├── analytics-service
├── docker
├── kubernetes
├── docs
└── README.md
```

---

# 🔐 Security

- JWT Authentication
- Refresh Tokens
- Role-Based Authorization
- Password Encryption (BCrypt)
- Secure REST APIs
- API Gateway Authentication

---

# 📈 Monitoring

- Centralized Logging
- Correlation IDs
- Distributed Tracing
- Prometheus Metrics
- Grafana Dashboards
- Health Checks

---

# 🐳 Deployment

- Docker
- Docker Compose
- Kubernetes
- GitHub Actions CI/CD

---

# 🧪 Testing

- Unit Tests
- Integration Tests
- API Tests
- Testcontainers
- MockMvc
- Mockito

---

# 📋 Development Workflow

```
main
│
└── develop
      │
      ├── feature/auth-service
      ├── feature/course-service
      ├── feature/document-service
      ├── feature/chat-service
      ├── feature/quiz-service
      └── feature/analytics-service
```

---

# 📌 Roadmap

- [ ] Repository Setup
- [ ] Gradle Multi-Module Architecture
- [ ] Config Server
- [ ] Eureka Service Registry
- [ ] API Gateway
- [ ] JWT Authentication
- [ ] User Management
- [ ] AI Course Generation
- [ ] Document Processing
- [ ] RAG Pipeline
- [ ] AI Chat
- [ ] Quiz Generation
- [ ] Kafka Integration
- [ ] Redis Caching
- [ ] Docker
- [ ] Kubernetes
- [ ] Monitoring
- [ ] CI/CD
- [ ] Production Deployment

---

# 🎯 Project Goals

- Demonstrate enterprise-grade Java backend development
- Showcase microservices architecture
- Integrate Generative AI into a real-world application
- Follow modern software engineering best practices
- Build a scalable and cloud-native platform suitable for production

---

## 👨‍💻 Author

**Parth Joshi**

Senior Software Engineer | Java Backend Developer

Specializing in Java, Spring Boot, Microservices, Distributed Systems, Cloud-Native Applications, and AI-powered Backend Solutions.

---

## 📄 License

This project is licensed under the MIT License.
