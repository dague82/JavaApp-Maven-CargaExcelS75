# Making Tax Digital App - Tech Stack & Decisiones

**Documento:** Selección de tecnologías y justificación  
**Fecha:** Junio 2026  
**Estado:** Abierto a diskusión, final después week 1

---

## 🔷 Backend

### Opción Recomendada: Java + Spring Boot

**Justificación:**
- ✅ Spring Security (OAuth2) = excelente para HMRC integration
- ✅ Spring Data JPA = ORM robusto para cálculos
- ✅ Ecosistema maduro para aplicaciones financieras
- ✅ Type safety = menos bugs en cálculos de impuestos
- ✅ Performance: ~1,000 req/sec (suficiente MVP)
- ✅ Experiencia previa (tu contexto Maven)

**Stack:**
```
Spring Boot 3.3.x
Java 21 LTS
Gradle (más simple que Maven para este proyecto)
Spring Security + OAuth2
Spring Data JPA
PostgreSQL Driver (org.postgresql)
Flyway (database migrations)
```

### Alternativa: Node.js + Express

**Ventajas:**
- Startup más rápido
- JavaScript full-stack (front + back)
- Mejor para MVP iterativo

**Desventajas:**
- Menos type-safe (TypeScript ayuda pero overhead)
- Performance inferior para cálculos complejos
- Menos documentación tax-specific

**Decisión:** Java recomendado para producción

---

## 🗄️ Base de Datos

### PostgreSQL 14+

**Decisión Final:** PostgreSQL

**Justificación:**
- ✅ ACID compliance (crítico para transacciones de impuestos)
- ✅ JSON support (para HMRC API responses)
- ✅ Excellent triggers/stored procedures (audit logging)
- ✅ Cost effective (open source)
- ✅ Replicación built-in
- ✅ AWS RDS soporte excelente

**Configuración:**
```
- Multi-AZ (High Availability)
- Automated daily backups (30 days retention)
- Read replica para reporting
- Encryption at rest
- SSL for connections
```

**Schema:**
```
PostgreSQL 14+
- Initial setup: Flyway migrations
- Data versioning: Created/updated timestamps
- Audit trail: hmrc_audit_log table
```

---

## 💾 Caching & Sessions

### Redis (ElastiCache AWS)

**Uso:**
- Session store (JWT validation cache)
- Rate limit counters
- Temporary tax calculations
- HMRC token cache (con expiry)

**Justificación:**
- ✅ Muy rápido (< 1ms latency)
- ✅ Built-in expiry (perfect para tokens)
- ✅ AWS integration simple
- ✅ Clustering automatic

**Config:**
```
Redis 7.x
- ElastiCache (AWS managed)
- 2 replicas para HA
- Encryption in transit
- VPC private endpoint
```

---

## 🎨 Frontend

### React 18 + Next.js 14

**Justificación:**
- ✅ Server-side rendering (mejor SEO si ofrecemos blog)
- ✅ API routes (backend + frontend en mismo repo)
- ✅ File-based routing (simple)
- ✅ Image optimization built-in
- ✅ TypeScript support excelente
- ✅ Vercel deployment (simple)

**Stack:**
```
Next.js 14.x
React 18.x
TypeScript 5.x
TailwindCSS (styling)
React Hook Form (formularios)
TanStack Query (data syncing)
Zod (validation)
Shadcn/ui (component library)
```

**Estructura:**
```
src/
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   ├── (auth)/
│   │   ├── login/page.tsx
│   │   └── callback/page.tsx
│   ├── dashboard/
│   │   ├── page.tsx
│   │   ├── income/
│   │   └── expenses/
│   └── api/
│       ├── auth/[...nextauth].ts
│       └── proxy/[...path].ts
├── components/
│   ├── Header.tsx
│   ├── Forms/
│   │   ├── IncomeForm.tsx
│   │   └── ExpenseForm.tsx
│   └── Charts/
│       └── TaxChart.tsx
└── lib/
    ├── api.ts
    └── auth.ts
```

---

## 🚀 DevOps & Infrastructure

### AWS (Recomendado)

**Servicios:**
```
Compute:
  - ECS Fargate (containers, no manage servers)
  - Auto-scaling groups (3+ instances)
  - Application Load Balancer (443 + 80)

Database:
  - RDS PostgreSQL (Multi-AZ)
  - ElastiCache Redis (2+ nodes)

Storage:
  - S3 (receipts/backups)
  - CloudFront (CDN)

Networking:
  - VPC (private subnets)
  - Security groups
  - NAT Gateway

CI/CD:
  - GitHub Actions (free, integrado)
  - ECR (push Docker images)
  - CodeDeploy (blue-green)

Monitoring:
  - CloudWatch (logs, metrics)
  - SNS (alerts)
  - CloudTrail (audit logging)

Optional:
  - WAF (DDoS protection)
  - Secrets Manager (API keys)
  - KMS (key management)
```

**Estimated Monthly Cost:**
```
ECS (2 instances):           £200
RDS PostgreSQL (db.t4.small):£50
ElastiCache (cache.t4.micro):£15
S3 + CloudFront:            £20
Data transfer:              £30
NAT Gateway:                £30
Misc (backups, logs):       £20
─────────────────────────
Subtotal: £365/month ≈ £4,380/year
```

---

## 🔐 Security Stack

### Authentication

```
OAuth2 Flow:
- HMRC as identity provider
- JWT tokens (Backend)
- Secure cookies (Frontend)
- Refresh token rotation
- 2SV integration (HMRC-provided)
```

### Encryption

```
At Rest:
- AES-256-GCM (user data)
- AWS KMS for key management

In Transit:
- TLS 1.3 (HTTPS)
- HSTS headers
- Secure cookies
```

### Secret Management

```
.env.local (dev only):
- HMRC_CLIENT_ID
- HMRC_CLIENT_SECRET
- DATABASE_URL
- REDIS_URL

AWS Secrets Manager (prod):
- All above
- Automatic rotation
- Audit logging
```

---

## 🧪 Testing Stack

### Unit Tests

```
Backend (Java):
- JUnit 5
- Mockito (mocking)
- AssertJ (assertions)
- Test coverage > 80%

Frontend (React):
- Vitest (fast unit testing)
- React Testing Library
- Mock Service Worker
- Test coverage > 70%
```

### Integration Tests

```
Backend:
- TestContainers (PostgreSQL + Redis)
- Spring Boot Test
- MockMvc (API testing)

Frontend:
- Cypress (E2E browser testing)
- Playwright alternative (cross-browser)
```

### Load Testing

```
Backend:
- JMeter (simulate 100+ concurrent users)
- Target: < 500ms P99 latency
- Threshold: < 1% error rate
```

---

## 📊 Monitoring & Logging

### Logging

```
Backend:
- Log4j2 (structured logging)
- JSON format (easy parsing)
- Levels: INFO/WARN/ERROR/DEBUG
- Centralized: Datadog

Frontend:
- Sentry (error tracking)
- Browser console logs (dev)
```

### Metrics

```
CloudWatch:
- Request count
- Latency (p50, p95, p99)
- Error rate
- Database connections
- Cache hit ratio

Custom Metrics:
- Tax calculations submitted
- HMRC API latency
- User signup conversion
- Quarterly submissions success rate
```

### Alerting

```
Critical (PagerDuty):
- HMRC API down
- Database unavailable
- Error rate > 5%

Warning (Slack):
- Latency > 1 second
- Cache hit < 80%
- Disk space > 80%
```

---

## 🔄 CI/CD Pipeline

### GitHub Actions

```yaml
name: Deploy

on:
  push:
    branches: [main, staging]

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:14
        env:
          POSTGRES_PASSWORD: test
      redis:
        image: redis:7
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Build Backend
        run: gradle build
      
      - name: Test Backend
        run: gradle test
      
      - name: Build Frontend
        run: npm run build
      
      - name: Test Frontend
        run: npm run test:ci
      
      - name: Security Scan
        run: |
          gradle dependencyCheckAnalyze
          npm audit

  deploy:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Build Docker Image
        run: docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG .
      
      - name: Push to ECR
        run: docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
      
      - name: Deploy to ECS (Blue-Green)
        run: |
          aws ecs update-service \
            --cluster production \
            --service mtd-app \
            --force-new-deployment
```

---

## 📦 Dependencias Principales

### Backend (pom.xml / build.gradle)

```gradle
dependencies {
    // Spring
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    implementation 'org.springframework.boot:spring-boot-starter-security'
    implementation 'org.springframework.security:spring-security-oauth2-client'
    
    // Database
    runtimeOnly 'org.postgresql:postgresql'
    implementation 'org.flywaydb:flyway-core'
    
    // HTTP Client
    implementation 'org.apache.httpcomponents.client5:httpclient5'
    
    // JSON Processing
    implementation 'com.fasterxml.jackson.core:jackson-databind'
    implementation 'com.fasterxml.jackson.datatype:jackson-datatype-jsr310'
    
    // Validation
    implementation 'org.springframework.boot:spring-boot-starter-validation'
    implementation 'org.hibernate:hibernate-validator'
    
    // Logging
    implementation 'org.springframework.boot:spring-boot-starter-log4j2'
    
    // Testing
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
    testImplementation 'org.testcontainers:testcontainers'
    testImplementation 'org.testcontainers:postgresql'
    testImplementation 'org.mockito:mockito-core'
}
```

### Frontend (package.json)

```json
{
  "dependencies": {
    "next": "^14.0.0",
    "react": "^18.2.0",
    "typescript": "^5.0.0",
    "tailwindcss": "^3.3.0",
    "react-hook-form": "^7.48.0",
    "@tanstack/react-query": "^5.0.0",
    "zod": "^3.22.0",
    "axios": "^1.6.0"
  },
  "devDependencies": {
    "vitest": "^1.0.0",
    "@testing-library/react": "^14.0.0",
    "cypress": "^13.0.0"
  }
}
```

---

## 🎯 Decisiones Finales (Pending Team Review)

| Componente | Tecnología | Confianza |
|-----------|-----------|-----------|
| Backend | Java 21 + Spring Boot 3.3 | ✅ Alta |
| Frontend | React 18 + Next.js 14 | ✅ Alta |
| Database | PostgreSQL 14 + RDS | ✅ Alta |
| Cache | Redis 7 + ElastiCache | ✅ Alta |
| Infrastructure | AWS (ECS + RDS + ElastiCache) | ✅ Alta |
| CI/CD | GitHub Actions | ✅ Media |
| Monitoring | CloudWatch + Datadog | ✅ Alta |
| Testing | JUnit5 + Vitest + Cypress | ✅ Alta |

---

## 🔄 Próximos Pasos

- [ ] Validar tech stack con team
- [ ] Setup development environments
- [ ] Create starter templates
- [ ] Document local dev setup
- [ ] Create CI/CD pipeline

---

**Documento Preparado:** Junio 2026  
**Próxima Revisión:** Semana 1 de desarrollo
