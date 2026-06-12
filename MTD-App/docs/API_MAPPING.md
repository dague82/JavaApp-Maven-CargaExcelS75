# HMRC APIs - Mapping for MTD Income Tax

**Documento:** APIs específicas para Income Tax Self Assessment (ITSA)  
**Fuente:** https://developer.service.hmrc.gov.uk/api-documentation/docs/api  
**Estado:** MVP - Only core APIs needed

---

## 🔑 1. Authentication APIs

### OAuth2 Authorization

**Endpoint:**
```
GET https://test-api.service.hmrc.gov.uk/oauth/authorize
  ?client_id={CLIENT_ID}
  &response_type=code
  &scope=read:self-assessment write:self-assessment
  &redirect_uri={CALLBACK_URL}
```

**Response:**
```
Redirect to HMRC login page
↓
User authenticates with NINO
↓
Authorize app access
↓
Redirect to callback with authorization_code
```

**Status:** ✅ Available in Sandbox 24 Mar 2026

---

### Token Exchange

**Endpoint:**
```
POST https://test-api.service.hmrc.gov.uk/oauth/token

Content-Type: application/x-www-form-urlencoded

client_id={CLIENT_ID}
&client_secret={CLIENT_SECRET}
&code={AUTHORIZATION_CODE}
&grant_type=authorization_code
&redirect_uri={CALLBACK_URL}
```

**Response:**
```json
{
  "access_token": "eyJ0eXAiOiJKV1QiLCJhbGc...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "eyJ0eXAiOiJKV1QiLCJhbGc..."
}
```

**Implementation Notes:**
- Access token valid 1 hour
- Refresh token valid 12 months
- Store encrypted in database
- Handle 401 to refresh token

---

## 📊 2. Submission APIs

### Periodic Update Submission

**Endpoint:**
```
POST /income-tax-self-assessment-api/periodic-update-submission/nino/{nino}/from/{from}/to/{to}

Headers:
- Authorization: Bearer {access_token}
- Content-Type: application/json
- X-Correlation-ID: {uuid}
- Gov-Test-Scenario: {scenario} (Sandbox only)
```

**Request Body:**
```json
{
  "taxableIncome": 25000,
  "dedupableExpenses": 5000,
  "expenses": {
    "costOfGood": 2000,
    "constructionIndustry": 0,
    "staffCosts": 1500,
    "depreciation": 500,
    "otherExpenses": 1000
  }
}
```

**Response (201):**
```json
{
  "submissionId": "12345678-1234-1234-1234-123456789012",
  "processingDate": "2026-04-06T09:00:00Z",
  "formBundleId": "119280001"
}
```

**Error Responses:**
- 400: Validation error (missing fields, invalid values)
- 401: Unauthorized (token expired/invalid)
- 403: Forbidden (user not eligible)
- 409: Conflict (duplicate submission for period)
- 500: Server error (HMRC issue, retry)

**Status:** ✅ Core API for MVP

**Implementation Priority:** 🔴 HIGH (Phase 2)

---

### Final Declaration Submission

**Endpoint:**
```
POST /income-tax-self-assessment-api/finalisation/nino/{nino}/tax-year/{taxYear}

Headers:
- Authorization: Bearer {access_token}
- Content-Type: application/json
- X-Correlation-ID: {uuid}
```

**Request Body:**
```json
{
  "declarations": [
    {
      "periodId": "2026-01-01T00:00:00Z_2026-04-05T23:59:59Z",
      "submissionId": "12345678-1234-1234-1234-123456789012"
    }
  ],
  "final": true
}
```

**Response (204):** No Content (success)

**Status:** ✅ Required for year-end

**Implementation Priority:** 🟡 MEDIUM (Phase 2, week 9)

---

## 📋 3. Retrieval APIs

### Get Periodic Update Details

**Endpoint:**
```
GET /income-tax-self-assessment-api/periodic-update-submission/nino/{nino}/id/{submissionId}

Headers:
- Authorization: Bearer {access_token}
- X-Correlation-ID: {uuid}
```

**Response (200):**
```json
{
  "submissionId": "12345678-1234-1234-1234-123456789012",
  "nino": "AB123456C",
  "taxableIncome": 25000,
  "dedupableExpenses": 5000,
  "submissionDate": "2026-04-06T09:00:00Z",
  "processingDate": "2026-04-06T09:00:00Z"
}
```

**Status:** ✅ Available

**Use Case:** Retrieve submission history for audit trail

**Implementation Priority:** 🟢 LOW (Phase 2, week 10)

---

### Get Self Assessment Account

**Endpoint:**
```
GET /self-assessment/individuals/{nino}/self-assessment-accounts

Headers:
- Authorization: Bearer {access_token}
```

**Response (200):**
```json
{
  "selfAssessmentAccountNumber": "123PA12345",
  "nino": "AB123456C",
  "name": "John Doe",
  "dateOfBirth": "1980-01-01",
  "address": {
    "line1": "123 Street",
    "town": "London",
    "postcode": "SW1A 1AA"
  }
}
```

**Status:** ✅ Available

**Use Case:** Validate user identity, get account details

**Implementation Priority:** 🟢 LOW (Phase 3, onboarding)

---

### Get Tax Liability

**Endpoint:**
```
GET /self-assessment/individuals/{nino}/liabilities/tax-year/{taxYear}

Headers:
- Authorization: Bearer {access_token}
```

**Response (200):**
```json
{
  "nino": "AB123456C",
  "taxYear": 2026,
  "liabilities": [
    {
      "type": "incomeTax",
      "amount": 5000.00,
      "dueDate": "2027-01-31"
    },
    {
      "type": "nationalInsurance",
      "amount": 1500.00,
      "dueDate": "2027-01-31"
    }
  ],
  "totalTaxDue": 6500.00
}
```

**Status:** ✅ Available

**Use Case:** Show user their tax liability calculated by HMRC

**Implementation Priority:** 🟡 MEDIUM (Phase 2, week 10)

---

## 🔗 4. Agent Authorization (Optional MVP+)

### Get Agent Authorization Status

**Endpoint:**
```
GET /agent-authorisation-api/agent/authorisations/nino/{nino}

Headers:
- Authorization: Bearer {access_token}
```

**Status:** ✅ Available for accountants/agents

**Note:** MVP focuses on individual users, not agents yet

**Implementation Priority:** 🟢 LOW (MVP+, Phase 3)

---

## 🧪 5. Sandbox Test Scenarios

### Gov-Test-Scenario Header

Used in Sandbox to simulate different responses:

```
gov-test-scenario: ALREADY_SUBMITTED
  → Simulates duplicate submission error (409)

gov-test-scenario: INVALID_NINO
  → Simulates invalid NINO (400)

gov-test-scenario: INVALID_INCOME_SOURCE
  → Simulates income source validation error (400)

gov-test-scenario: SERVER_ERROR
  → Simulates HMRC server error (500)
```

**Usage in Tests:**
```
POST /periodic-update-submission/nino/{nino}/from/2026-04-06/to/2026-07-05
Headers:
  Gov-Test-Scenario: ALREADY_SUBMITTED

Expected: 409 Conflict
```

---

## 📐 6. Data Mapping

### Our App → HMRC API

```
User Input:
┌─────────────────────────────────┐
│ Income Records (quarterly)      │
│ - Sales: £25,000               │
│ - Services: £0                 │
│ - Property: £0                 │
└─────────────────────────────────┘
                ↓
Tax Calculator:
├─ Gross Income: £25,000
├─ Allowable Expenses: £5,000
│  ├─ Office supplies: £1,500
│  ├─ Professional fees: £1,500
│  ├─ Travel: £1,000
│  └─ Other: £1,000
└─ Net Profit: £20,000

        ↓
HMRC API Request:
{
  "taxableIncome": 20000,
  "dedupableExpenses": 5000,
  "expenses": {
    "costOfGoods": 1500,
    "staffCosts": 1500,
    "depreciation": 0,
    "constructionIndustry": 0,
    "otherExpenses": 2000
  }
}
```

---

## ✅ 7. API Implementation Checklist

### Sandbox Phase (Week 3-4)

- [ ] Setup OAuth2 flow (request + token exchange)
- [ ] Implement access token refresh logic
- [ ] Call Get Self Assessment Account (validate setup)
- [ ] Call Periodic Update Submission (quarterly)
- [ ] Handle all error responses (400, 401, 409, 500)
- [ ] Implement retry with exponential backoff
- [ ] Test with 5+ sandbox test scenarios
- [ ] Implement X-Correlation-ID tracking
- [ ] Setup audit logging for all calls

### Production Phase (Week 15-16)

- [ ] Switch to production endpoint
- [ ] Request production credentials from HMRC
- [ ] Load testing (concurrent submissions)
- [ ] Rate limiting tests
- [ ] Token refresh stress test
- [ ] Document API behaviors observed
- [ ] Get final sign-off for Production Approvals

---

## 🔐 8. Security Considerations

### Headers Always Required

```
Authorization: Bearer {access_token}        (OAuth2)
Content-Type: application/json              (POST/PUT)
X-Correlation-ID: {uuid}                   (Audit trail)
```

### Headers Never Send

```
❌ X-API-Key (HMRC doesn't use)
❌ Client-ID (already in OAuth token)
❌ Authorization-Basic (use OAuth Bearer)
```

### Token Handling

```
✅ Store encrypted in DB
✅ Refresh before expiry (3500 sec after getting it)
✅ Clear on logout
✅ Never log tokens
✅ Use HTTPS always
```

---

## 📚 9. Related Documentation

**Official Sources:**
- [HMRC API Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api)
- [MTD ITSA Service Guide](https://developer.service.hmrc.gov.uk/guides/income-tax-mtd-end-to-end-service-guide/)
- [API Testing Guide](https://developer.service.hmrc.gov.uk/api-documentation/docs/testing)

**Useful Scenarios:**
- Test with same NINO multiple times
- Test quarter boundaries (exact dates)
- Test expense categories
- Test multiple income sources

---

## 🚀 10. API Roadmap

### MVP (Phase 2-3)
- ✅ OAuth2 + Token Management
- ✅ Periodic Update Submission
- ✅ Final Declaration
- ✅ Get Tax Liability

### Phase 3 (MVP+)
- ⏳ Get Periodic Update Details (audit trail)
- ⏳ Get Self Assessment Account (profile)
- ⏳ Agent Authorization APIs (if accountants feature)

### Future (Year 2)
- 🔮 VAT APIs (if expanding)
- 🔮 PAYE APIs (if adding employment)
- 🔮 CIS APIs (if expanding)

---

**Documento Actualizado:** Junio 2026  
**Próxima Revisión:** Semana 1 de desarrollo  
**Validación:** Requiere confirmación con HMRC sandbox
