# Making Tax Digital App - Arquitectura Técnica

**Documento:** Diseño de arquitectura para MVP  
**Fecha:** Junio 2026  
**Estado:** Borrador - A refinar en próximas fases

---

## 🏗️ 1. Arquitectura General (High-Level)

```
┌─────────────────────────────────────────────────────────────┐
│                    USER BROWSER                             │
│  (React SPA - Captura ingresos/gastos, dashboard)          │
└────────────────────┬────────────────────────────────────────┘
                     │ HTTPS/JSON
                     ▼
┌─────────────────────────────────────────────────────────────┐
│           BACKEND API (Spring Boot / Node.js)              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │  Auth Layer  │  │ Tax Engine   │  │ HMRC Bridge  │     │
│  │  (OAuth2)    │  │ (Cálculos)   │  │ (REST API)   │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└────────────┬──────────────────┬──────────────────┬──────────┘
             │                  │                  │
      ┌──────▼───┐      ┌───────▼────┐     ┌──────▼─────┐
      │PostgreSQL│      │   Redis    │     │    Queue   │
      │(Datos)   │      │   (Cache)  │     │  (Async)   │
      └──────────┘      └────────────┘     └────────────┘
             │
             └──────────────────┬──────────────────┐
                                │                  │
                          ┌─────▼──────┐   ┌──────▼──────┐
                          │   Logging  │   │  Monitoring │
                          │  (Datadog) │   │  (CloudWatch)
                          └────────────┘   └─────────────┘
                                │
                                │
                        ┌───────▼────────┐
                        │ HMRC API       │
                        │ (Producción)   │
                        │ OAuth2 endpoint│
                        └────────────────┘
```

---

## 🔑 2. Módulos Principales

### 2.1 Authentication Module (Autenticación)

**Responsabilidad:** Manejo de identidad y sesiones

**Componentes:**
```
├── OAuth2Service
│   ├── redirectToHMRC()           # Redirige usuario a HMRC login
│   ├── handleAuthorizationCode()  # Intercambia code por token
│   └── refreshAccessToken()       # Refresca token expirado
│
├── UserService
│   ├── createUser()               # Crear usuario app
│   ├── getUserProfile()           # Traer perfil
│   └── updateUserDetails()        # Actualizar datos
│
└── 2SVService
    ├── require2SV()               # Marcar necesidad 2SV
    ├── verify2SVCode()            # Validar código OTP
    └── isAuthenticated()          # Check auth status
```

**Base de datos:**
```sql
users (
  id UUID PK,
  hmrc_utr VARCHAR(10),           -- Unique Taxpayer Reference
  hmrc_nino VARCHAR(9),           -- National Insurance Number
  email VARCHAR(255),
  access_token TEXT,              -- Encriptado
  refresh_token TEXT,             -- Encriptado
  token_expires_at TIMESTAMP,
  created_at TIMESTAMP
)
```

---

### 2.2 Tax Engine (Motor de Cálculo)

**Responsabilidad:** Cálculos de impuestos precisos

**Componentes:**
```
├── IncomeProcessor
│   ├── recordIncome()            # Registrar ingresos
│   ├── categorizeIncome()        # Self-employment, property, etc
│   └── validateIncome()          # Validación datos
│
├── ExpenseProcessor
│   ├── recordExpense()           # Registrar gasto
│   ├── validateExpense()         # Permite tipos de gastos
│   └── getAllowableExpenses()    # Solo gastos deducibles
│
├── TaxCalculator
│   ├── calculateNetProfit()      # Ingresos - gastos
│   ├── calculatePersonalAllowance() # Deducción personal
│   ├── calculateIncomeTax()      # Con bands progresivos
│   ├── calculateNI()             # National Insurance
│   └── calculateTotal()          # Total a pagar
│
└── QuarterlyProcessor
    ├── createQuarterlyUpdate()   # Armar datos para quarter
    ├── calculateQuarterlyLiability() # Cálculo acumulativo
    └── validateForSubmission()   # Validación antes envío
```

**Business Rules (Critical):**
```
Personal Allowance (2026/27): £12,570
Tax Bands:
  - £0 - £12,570: 0%
  - £12,571 - £50,270: 20%
  - £50,271 - £125,140: 40%
  - £125,140+: 45%

National Insurance (2026/27):
  - £12,570 - £50,270: 8%
  - £50,270+: 2%

Quarterly Deadline: 7th of month after quarter ends
```

**Base de datos:**
```sql
income_records (
  id UUID PK,
  user_id UUID FK,
  tax_year INT,
  quarter INT,
  amount DECIMAL(12,2),
  category VARCHAR(50),         -- 'sales', 'fees', 'property'
  source VARCHAR(255),
  recorded_date DATE,
  created_at TIMESTAMP
)

expense_records (
  id UUID PK,
  user_id UUID FK,
  tax_year INT,
  quarter INT,
  amount DECIMAL(12,2),
  category VARCHAR(50),         -- 'office', 'travel', 'supplies'
  description VARCHAR(255),
  receipt_url VARCHAR(500),     -- opcional
  recorded_date DATE,
  created_at TIMESTAMP
)

quarterly_calculations (
  id UUID PK,
  user_id UUID FK,
  tax_year INT,
  quarter INT,
  gross_income DECIMAL(12,2),
  allowable_expenses DECIMAL(12,2),
  net_profit DECIMAL(12,2),
  tax_liability DECIMAL(12,2),
  ni_liability DECIMAL(12,2),
  total_liability DECIMAL(12,2),
  submitted_to_hmrc BOOLEAN,
  submission_date TIMESTAMP,
  hmrc_response JSON,
  created_at TIMESTAMP
)
```

---

### 2.3 HMRC Integration Module

**Responsabilidad:** Comunicación con APIs HMRC

**Componentes:**
```
├── HMRCClient
│   ├── authenticateWithHMRC()   # OAuth2 con HMRC
│   ├── refreshToken()            # Token refresh
│   └── handleTokenExpiry()       # Re-auth automático
│
├── SubmissionService
│   ├── prepareQuarterlyUpdate() # Armar JSON para HMRC
│   ├── submitQuarterlyUpdate()  # POST a HMRC
│   ├── submitFinalDeclaration() # End-of-year declaration
│   └── validateHMRCResponse()   # Parse response
│
├── RetrievalService
│   ├── getUserAccount()         # GET /self-assessment-account
│   ├── getCalculationDetails()  # GET /calculation details
│   ├── getTaxLiability()        # GET /liability info
│   └── getSubmissionHistory()   # GET /submission history
│
└── ErrorHandler
    ├── mapHMRCErrors()          # Traducir errores HMRC
    ├── retryWithBackoff()       # Reintentos exponenciales
    └── logForAudit()            # Auditoría de errores
```

**Endpoints HMRC Utilizados:**
```
POST   /income-tax-self-assessment-api/periodic-update-submission/nino/{nino}/from/{from}/to/{to}
PUT    /self-assessment/individuals/{nino}/self-assessment-accounts
GET    /self-assessment/individuals/{nino}/self-assessment-accounts
GET    /self-assessment/individuals/{nino}/liabilities
GET    /self-assessment/individuals/{nino}/liabilities/tax-year/{taxYear}
```

**Headers Críticos:**
```
Authorization: Bearer {access_token}
Content-Type: application/json
X-Correlation-ID: {uuid}           # Para auditoría
Gov-Test-Scenario: {scenario}      # En Sandbox
```

**Base de datos:**
```sql
hmrc_submissions (
  id UUID PK,
  user_id UUID FK,
  tax_year INT,
  quarter INT,
  request_payload JSON,           -- Lo que enviamos
  response_payload JSON,          -- Lo que HMRC retorna
  status VARCHAR(50),             -- 'pending', 'success', 'failed'
  hmrc_processing_date TIMESTAMP,
  retries INT,
  last_error_message TEXT,
  created_at TIMESTAMP
)

hmrc_audit_log (
  id UUID PK,
  user_id UUID FK,
  endpoint VARCHAR(255),
  method VARCHAR(10),
  request_body JSON,
  response_code INT,
  response_body JSON,
  timestamp TIMESTAMP
)
```

---

### 2.4 Frontend Module

**Responsabilidad:** Interfaz usuario

**Páginas Críticas:**
```
/auth/login
  └─ Redirect a HMRC OAuth
  └─ Callback handling

/dashboard
  └─ Resumen de tax year actual
  └─ Liabilities por quarter
  └─ Charts de ingresos/gastos

/income/record
  └─ Formulario para registrar ingresos
  └─ Categorización automática
  └─ Validación en tiempo real

/expenses/record
  └─ Formulario para gastos
  └─ Upload de receipts (opcional MVP)
  └─ Categorización con IA (MVP+)

/quarterly-updates
  └─ Ver todos updates enviados
  └─ Resumen de cada quarter
  └─ HMRC submission status

/settings
  └─ Cambiar password
  └─ Export de datos
  └─ Delete account
```

**Componentes React:**
```
src/
├── components/
│   ├── Auth/
│   │   ├── LoginButton.tsx
│   │   └── AuthCallback.tsx
│   ├── Dashboard/
│   │   ├── IncomeChart.tsx
│   │   ├── ExpenseChart.tsx
│   │   └── LiabilitySummary.tsx
│   ├── Forms/
│   │   ├── IncomeForm.tsx
│   │   ├── ExpenseForm.tsx
│   │   └── ValidationErrors.tsx
│   └── Common/
│       ├── Navigation.tsx
│       └── Footer.tsx
├── pages/
│   ├── Login.tsx
│   ├── Dashboard.tsx
│   ├── RecordIncome.tsx
│   ├── RecordExpense.tsx
│   └── Quarterly.tsx
└── services/
    ├── api.ts
    ├── auth.ts
    └── calculations.ts
```

---

## 🔄 3. Flujos Críticos

### 3.1 Flujo de Autenticación

```
1. Usuario hace login en app
2. Click "Login with HMRC"
3. App redirige a: 
   https://test-api.service.hmrc.gov.uk/oauth/authorize?
   client_id={CLIENT_ID}&
   response_type=code&
   scope=read:self-assessment write:self-assessment&
   redirect_uri={CALLBACK_URL}

4. Usuario autentica en HMRC
5. HMRC redirige a tu callback con authorization code
6. Backend intercambia code por access_token:
   POST /oauth/token
   client_id={CLIENT_ID}
   client_secret={CLIENT_SECRET}
   code={AUTHORIZATION_CODE}
   grant_type=authorization_code

7. Backend guarda tokens (encriptados) en BD
8. Usuario inicia sesión en app
```

### 3.2 Flujo de Registro de Ingresos

```
1. Usuario entra a /income/record
2. Completa forma:
   - Monto
   - Categoría (sales, services, other)
   - Fecha
   - Nota (opcional)

3. Frontend valida:
   - Monto > 0
   - Fecha dentro del tax year
   - Categoría válida

4. POST /api/income
   {
     "amount": 500.00,
     "category": "sales",
     "date": "2026-06-01",
     "note": "Consultoría web"
   }

5. Backend:
   - Verifica autenticación (JWT)
   - Inserta en income_records
   - Recalcula quarterly totals
   - Retorna confirmación

6. Frontend:
   - Muestra "Registered successfully"
   - Actualiza dashboard charts
```

### 3.3 Flujo de Submission Trimestral

```
1. Cron job en servidor (cada quarter):
   - Identifica users que deben enviar
   - Por cada user:
     a. Calcula totales del quarter
     b. Genera payload JSON HMRC-compliant
     c. Valida contra reglas de negocio
     d. Prepara submission

2. POST /api/quarterly/submit
   {
     "tax_year": 2026,
     "quarter": 2,
     "user_id": "uuid"
   }

3. Backend:
   - Obtiene access_token de BD
   - Genera X-Correlation-ID único
   - POST a HMRC endpoint
   - Guarda response en hmrc_submissions
   - Actualiza status

4. Respuesta HMRC:
   - Success (201): Retorna processingDate
   - Validation Error (400): Retorna detalles
   - Unauthorized (401): Refresh token + retry
   - Rate limit (429): Exponential backoff

5. Frontend notifica usuario (email + dashboard)
```

---

## 🗄️ 4. Modelo de Base de Datos

### Schema PostgreSQL

```sql
-- Usuarios
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) NOT NULL UNIQUE,
  password_hash VARCHAR(255),
  hmrc_utr VARCHAR(10),
  hmrc_nino VARCHAR(9),
  name VARCHAR(255),
  access_token TEXT,              -- Encriptado AES-256
  refresh_token TEXT,             -- Encriptado AES-256
  token_expires_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT now(),
  updated_at TIMESTAMP DEFAULT now(),
  deleted_at TIMESTAMP
);

-- Ingresos
CREATE TABLE income_records (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  tax_year INT NOT NULL,
  quarter INT NOT NULL,
  amount DECIMAL(12, 2) NOT NULL,
  category VARCHAR(50) NOT NULL,
  source VARCHAR(255),
  recorded_date DATE NOT NULL,
  created_at TIMESTAMP DEFAULT now(),
  updated_at TIMESTAMP DEFAULT now(),
  CONSTRAINT amount_positive CHECK (amount > 0)
);

CREATE INDEX idx_income_user_tax_year ON income_records(user_id, tax_year);

-- Gastos
CREATE TABLE expense_records (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  tax_year INT NOT NULL,
  quarter INT NOT NULL,
  amount DECIMAL(12, 2) NOT NULL,
  category VARCHAR(50) NOT NULL,
  description VARCHAR(255),
  receipt_url VARCHAR(500),
  recorded_date DATE NOT NULL,
  created_at TIMESTAMP DEFAULT now(),
  updated_at TIMESTAMP DEFAULT now(),
  CONSTRAINT amount_positive CHECK (amount > 0)
);

CREATE INDEX idx_expense_user_tax_year ON expense_records(user_id, tax_year);

-- Cálculos Trimestrales
CREATE TABLE quarterly_calculations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  tax_year INT NOT NULL,
  quarter INT NOT NULL,
  gross_income DECIMAL(12, 2) NOT NULL,
  allowable_expenses DECIMAL(12, 2) NOT NULL,
  net_profit DECIMAL(12, 2) NOT NULL,
  tax_liability DECIMAL(12, 2) NOT NULL,
  ni_liability DECIMAL(12, 2) NOT NULL,
  total_liability DECIMAL(12, 2) NOT NULL,
  submitted_to_hmrc BOOLEAN DEFAULT false,
  submission_date TIMESTAMP,
  hmrc_response JSON,
  created_at TIMESTAMP DEFAULT now(),
  updated_at TIMESTAMP DEFAULT now(),
  UNIQUE(user_id, tax_year, quarter)
);

-- Submissiones a HMRC
CREATE TABLE hmrc_submissions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  tax_year INT NOT NULL,
  quarter INT NOT NULL,
  request_payload JSON NOT NULL,
  response_payload JSON,
  status VARCHAR(50) NOT NULL,     -- pending, success, failed
  hmrc_processing_date TIMESTAMP,
  retries INT DEFAULT 0,
  last_error_message TEXT,
  created_at TIMESTAMP DEFAULT now(),
  updated_at TIMESTAMP DEFAULT now()
);

CREATE INDEX idx_submissions_status ON hmrc_submissions(status);

-- Audit Log
CREATE TABLE hmrc_audit_log (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id),
  endpoint VARCHAR(255) NOT NULL,
  method VARCHAR(10) NOT NULL,
  request_body JSON,
  response_code INT,
  response_body JSON,
  timestamp TIMESTAMP DEFAULT now()
);

CREATE INDEX idx_audit_user ON hmrc_audit_log(user_id, timestamp);
```

---

## 🔒 5. Seguridad

### Tokens y Secretos

```
.env file (NEVER commit):
DATABASE_URL=postgresql://...
HMRC_CLIENT_ID=xxx
HMRC_CLIENT_SECRET=xxx
JWT_SECRET=very-long-random-string
ENCRYPTION_KEY=32-byte-hex-key
REDIS_URL=redis://...
```

### Encriptación

```java
// Java + Spring Security
@Service
public class TokenEncryptionService {
    private final Cipher cipher;
    
    public String encryptToken(String token) {
        // AES-256-GCM
        return Base64.encode(cipher.doFinal(token.getBytes()));
    }
    
    public String decryptToken(String encrypted) {
        return new String(cipher.doFinal(Base64.decode(encrypted)));
    }
}
```

### Rate Limiting

```
Endpoint: /api/income     → 100 requests/hour per user
Endpoint: /api/submit    → 10 requests/day per user
HMRC calls              → Respetar limits de HMRC
```

### JWT Tokens

```json
{
  "sub": "user_id_uuid",
  "email": "user@example.com",
  "hmrc_nino": "AB123456C",
  "iat": 1686067200,
  "exp": 1686153600,
  "iss": "mtd-app"
}
```

---

## 📊 6. Monitoreo y Observabilidad

### Logging (Datadog)

```
INFO:  User submissions, API calls exitosas
WARN:  Rate limits, token refreshes, retries
ERROR: HMRC API errors, validation failures
DEBUG: Request/response payloads (production NO)
```

### Metrics (CloudWatch)

```
mtd.user.registrations     # Nuevos usuarios
mtd.submissions.success    # Submissions HMRC exitosos
mtd.submissions.failed     # Submissions fallidos
mtd.api.latency            # Tiempo promedio requests
mtd.hmrc.rate_limits       # Hitting HMRC rate limits
```

### Alertas

```
❌ HMRC API down 5+ min
❌ Error rate > 5%
❌ DB connection pool saturated
⚠️  Retry rate > 10%
⚠️  Token refresh failures
```

---

## 🚀 7. Deployment

### Architecture Producción

```
┌─────────────────────────────────────────┐
│  CloudFront (CDN)                       │
│  - Static assets (React SPA)            │
│  - SSL/TLS                              │
└────────────────┬────────────────────────┘
                 │
    ┌────────────┴────────────┐
    │                         │
┌───▼─────────┐      ┌───────▼──┐
│ ALB         │      │ ALB      │
│ (Port 443)  │      │ (Port 80)│
└───┬─────────┘      └────┬─────┘
    │                     │
    │  ┌──────────────────┴──────┐
    │  │                         │
┌───▼──▼───────────────────────┐
│  ECS Cluster (Fargate)       │
│  ┌─────┬─────┬─────┐        │
│  │Task1│Task2│Task3│(ASG)  │
│  └─────┴─────┴─────┘        │
└────┬────────────────────────┘
     │
┌────┴──────────────────────────┐
│  RDS PostgreSQL (Multi-AZ)    │
│  - Automated backups          │
│  - Read replicas              │
└───────────────────────────────┘
     │
┌────┴──────────────────────────┐
│  ElastiCache Redis            │
│  - Session store              │
│  - Rate limit cache           │
└───────────────────────────────┘
```

### CI/CD Pipeline

```yaml
GitHub Actions:
1. Push to claude/making-tax-digital-app-v12tsu
2. Trigger:
   - Linting (ESLint + Prettier)
   - Unit Tests (Jest)
   - Integration Tests (TestContainers)
   - Build Docker image
   - Push to ECR
   - Deploy to ECS staging
   - Run e2e tests (Cypress)
   - Deploy to production (BlueGreen)
```

---

## 🔄 8. Próximos Pasos en Diseño

**Fase 2 (después de MVP):**
- [ ] Integración de Receipt OCR (para gastos)
- [ ] Categorización de gastos con ML
- [ ] Multi-tenant accounting (para contables)
- [ ] API para integraciones (e.g., Stripe, Square)
- [ ] Mobile app (React Native)
- [ ] Reporting avanzado (PDF, excel)

---

**Documento Preparado:** Junio 2026  
**Próximo Review:** Al inicio de desarrollo
