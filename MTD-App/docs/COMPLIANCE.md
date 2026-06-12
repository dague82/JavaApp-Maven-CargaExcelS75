# Making Tax Digital App - Compliance & Legal

**Documento:** Requisitos legales, regulatorios y de conformidad  
**Fecha:** Junio 2026  
**Estado:** Requiere revisión legal profesional

---

## ⚖️ 1. Regulaciones Aplicables

### 1.1 HMRC Terms of Use

**URL:** https://developer.service.hmrc.gov.uk/api-documentation/docs/terms-of-use

**Puntos Críticos:**

✅ **Permitido:**
- Acceder a APIs para integración
- Cobrar a usuarios finales
- Mantener registros del usuario
- Usar datos para cumplimiento fiscal

❌ **Prohibido:**
- Usar logo/marca HMRC en marketing
- Compartir datos con terceros sin consentimiento
- Vender datos a terceros
- Usar APIs para otros propósitos (no-tax)

⚠️ **Riesgos:**
- HMRC puede revocar acceso sin previo aviso
- HMRC proporciona APIs "as-is" sin garantías
- No hay relación legal formal

**Acción Requerida:**
- [ ] Leer completo Terms of Use (10-15 horas legal)
- [ ] Consular con abogado especializado UK
- [ ] Ajustar TOS de tu app según requisitos

---

### 1.2 GDPR (General Data Protection Regulation)

**Aplicabilidad:** Cualquier dato de usuarios UK = GDPR compliance

**Requisitos Clave:**

```
✅ Data Protection Officer (si >250 employees o procesar datos sensibles)
✅ Privacy Policy (visible y clara)
✅ Data Processing Agreement (con clientes)
✅ Consent management (opt-in/opt-out)
✅ Right to access (user data export)
✅ Right to erasure (delete user data)
✅ Right to rectification (cambiar datos)
✅ Data breach notification (within 72 hours)
✅ Encrypted data transmission (HTTPS)
✅ Encrypted data at rest (AES-256)
✅ Data retention policy (no indefinido)
```

**Fines por Incumplimiento:**
- Hasta 20 millones EUR o 4% de revenue global
- Daños reputacionales severos

**Acciones Requeridas:**
- [ ] Redactar Privacy Policy
- [ ] Crear Data Processing Agreement (DPA)
- [ ] Implementar data deletion workflows
- [ ] Setup breach notification procedures
- [ ] Regular GDPR audits

---

### 1.3 UK Data Protection Act 2018

**Complementa GDPR** con legislación UK específica

**Requisitos Adicionales:**
- Legitimate Interest Assessment (LIA)
- Data Protection Impact Assessment (DPIA)
- Consent records documentados

---

### 1.4 HMRC API Security Standards

**Obligatorio para Producción:**

```
✅ OAuth2 authentication
✅ TLS 1.2+ (HTTPS)
✅ Token encryption
✅ Rate limiting implementation
✅ Audit logging
✅ Error handling seguro (no leak datos)
✅ CORS properly configured
✅ CSRF protection
✅ Input validation
✅ SQL injection prevention
```

---

### 1.5 Accounting Standards (HMRC Compliance)

**Tax Calculation Accuracy:**

```
✅ Personal Allowance: £12,570 (2026/27)
✅ Tax Bands: 0%, 20%, 40%, 45%
✅ National Insurance: 8%, 2%
✅ Quarterly deadlines: 7th of following month
✅ Final declaration: 31 Jan año siguiente
✅ Digital record linking: Auditable trail
```

**Validación:**
- [ ] Test calculations vs HMRC examples
- [ ] Have accountant review formulas
- [ ] Create audit trail for all calculations
- [ ] Test edge cases (multiple income sources)

---

## 📋 2. Checklist Compliance para MVP

### Pre-Launch (Obligatorio)

- [ ] **Legal**
  - [ ] Terms of Service for users (redactados)
  - [ ] Privacy Policy (GDPR-compliant)
  - [ ] Data Processing Agreement
  - [ ] Disclaimer de responsabilidad fiscal
  - [ ] Revisión legal (abogado UK)

- [ ] **Security**
  - [ ] Penetration testing (ethical hacker)
  - [ ] Vulnerability scanning (OWASP top 10)
  - [ ] SSL/TLS certificate (valid, not self-signed)
  - [ ] Encryption key management policy
  - [ ] Data breach response plan

- [ ] **GDPR**
  - [ ] Privacy Policy on website
  - [ ] Data deletion functionality working
  - [ ] User data export working (GDPR right)
  - [ ] Consent forms (if applicable)
  - [ ] DPA prepared

- [ ] **HMRC Compliance**
  - [ ] Production Approvals Checklist completado
  - [ ] All endpoints tested vs HMRC docs
  - [ ] Fraud headers implemented correctly
  - [ ] Error handling per HMRC spec
  - [ ] Audit logging implemented

- [ ] **Operational**
  - [ ] Monitoring and alerting setup
  - [ ] Incident response plan
  - [ ] Backup and disaster recovery tested
  - [ ] Runbooks for common issues
  - [ ] Support SLA defined

---

## 🎯 3. Risk Areas Específicas

### 3.1 Tax Calculation Risk

**Riesgo:** Usuario calcula mal impuestos = HMRC issues

**Mitigación:**
```
✅ Validación exhaustiva en backend
✅ Mostrar cálculos desglosados a usuario
✅ Disclaimer: "We calculate based on info you provide"
✅ Allow user override/correction
✅ Audit trail de todos los cambios
✅ Have certified accountant review formulas
```

### 3.2 Data Breach Risk

**Riesgo:** Datos de usuario comprometidos

**Mitigación:**
```
✅ Encryption at rest (AES-256)
✅ Encryption in transit (TLS 1.3)
✅ Regular security updates
✅ Rate limiting & DDoS protection
✅ Intrusion detection
✅ Regular backups (tested)
✅ Security incident response plan
✅ Insurance de cyber liability
```

### 3.3 HMRC Revocation Risk

**Riesgo:** HMRC revoca acceso a APIs

**Mitigación:**
```
✅ Compliance estricta con términos
✅ No usar APIs para otros propósitos
✅ Regular testing vs HMRC spec
✅ Monitor HMRC status page
✅ Update app cuando HMRC hace cambios
✅ Quick response to HMRC communications
```

### 3.4 Legal Liability Risk

**Riesgo:** Usuario sues por mal asesoramiento fiscal

**Mitigación:**
```
✅ Clear Terms: "Not tax advice, use accountant"
✅ Insurance: Professional indemnity (£1-5M)
✅ Disclaimers: prominentes en app
✅ Data handling: audit trail completo
✅ Document conservator approach
```

---

## 📜 4. Documentos Requeridos a Crear

### Documentos Internos (Equipo)

1. **Data Protection Impact Assessment (DPIA)**
   - Análisis de riesgos con datos personales
   - Evaluación de técnicas de protección
   - Timeline: Antes de producción

2. **Information Security Policy**
   - Standards de seguridad internas
   - Acceso a credenciales (how-to)
   - Incident response procedures

3. **Disaster Recovery Plan**
   - RTO (Recovery Time Objective): < 4 horas
   - RPO (Recovery Point Objective): < 1 hora
   - Backup strategy y testing

### Documentos Externos (Usuarios)

1. **Terms of Service**
   - Liability disclaimers
   - Acceptable use policy
   - Service level agreements
   - Payment terms

2. **Privacy Policy**
   - What data we collect
   - How we use it
   - How long we keep it
   - User rights (access, delete, export)

3. **Acceptable Use Policy**
   - No illegal activity
   - No scraping/automation
   - API rate limits
   - Consequences of violations

---

## 🔐 5. Data Handling Procedures

### Data Collection

```
✅ Only collect datos needed para tax filing
❌ No collect: phone, address, employment history (unless needed)
❌ No collect: credit score, medical info
❌ No collect: bank account details (unless UK bank integration)
```

### Data Storage

```
User passwords:   bcrypt + salt
Access tokens:    AES-256 encryption
Tax data:         PII-level encryption
Audit logs:       Immutable, 7 years retention
```

### Data Retention Policy

```
Active user:      Keep while account active + 6 months
Deleted account:  Delete within 30 days (GDPR right)
Tax year ended:   Keep 7 years (UK tax law)
Support logs:     Keep 1 year, then delete
```

### Data Sharing

```
NEVER share without:
❌ Written user consent
❌ Specific opt-in (not pre-ticked)
❌ Clear explanation of who + why

ALLOWED sharing (within scope):
✅ HMRC (required for tax filing)
✅ Accountant (if user authorizes)
✅ Payment processor (for billing only)
```

---

## ✅ 6. Before Go-Live Checklist

```
SECURITY
- [ ] Penetration test completed (report)
- [ ] OWASP top 10 review (all OK)
- [ ] SSL certificate installed (A+ rating)
- [ ] Data encryption working (verified)
- [ ] Rate limiting tested
- [ ] DDoS protection enabled

COMPLIANCE
- [ ] Legal review completed (signed off)
- [ ] GDPR audit passed
- [ ] Privacy policy published
- [ ] Terms of Service published
- [ ] HMRC approval letter obtained
- [ ] Disclaimers visible in app

OPERATIONAL
- [ ] Disaster recovery tested (documented)
- [ ] Monitoring alerts working
- [ ] Runbooks for common issues
- [ ] Support team trained
- [ ] Incident response plan ready
- [ ] Insurance policy in place (cyber liability)

GDPR
- [ ] Data deletion working
- [ ] User export working
- [ ] Consent forms working
- [ ] Privacy policy accurate
- [ ] DPA signed with customers

HMRC
- [ ] Production Approvals Checklist passed
- [ ] All endpoints tested
- [ ] Fraud headers correct
- [ ] Error handling correct
- [ ] Audit logging complete
```

---

## 👨‍⚖️ 7. Recomendaciones de Consultoría

### Consultor Requerido

**UK Tax Law Specialist** (2-4 horas)
- Review HMRC Terms of Use interpretation
- Validate tax calculation logic
- Advise on liability disclaimers
- Cost: £500-1,000

**Data Protection Lawyer** (4-8 horas)
- GDPR compliance review
- Privacy Policy redaction
- DPA template review
- Cost: £800-1,500

**Cybersecurity Expert** (Penetration Testing)
- Vulnerability assessment
- OWASP validation
- Report writing
- Cost: £2,000-5,000

**Total Legal Budget:** £3,300 - £7,500

---

## 📞 8. Contactos Útiles

```
HMRC Support:         devhub-support@hmrc.gov.uk
HMRC Developer Hub:   https://developer.service.hmrc.gov.uk
ICO (Data Protection):https://ico.org.uk
UK Gov Making Tax Digital: https://www.gov.uk/government/collections/making-tax-digital
```

---

**Revisado:** Junio 2026  
**Próxima Revisión:** Antes de MVP Go-Live  
**Responsable Legal:** [TBD - Consultor]
