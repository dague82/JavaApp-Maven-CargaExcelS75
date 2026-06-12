# Making Tax Digital App - Complete Documentation Index

**Proyecto:** MTD Commercial SaaS Platform  
**Status:** Pre-Development (Architecture & Planning Phase)  
**Timeline:** 6 months to MVP + Go-Live  
**Owner:** dguerrero@dgsofteng.com  
**Branch:** `claude/making-tax-digital-app-v12tsu`

---

## 📚 Documentación Principal

### 1. 🎯 README.md
**Ubicación:** `/MTD-App/README.md`  
**Propósito:** Visión general del proyecto, estructura, fases de desarrollo

**Contenido:**
- Resumen ejecutivo
- Viabilidad confirmada (✅)
- Estructura de carpetas
- Fases de desarrollo (6 meses)
- Puntos críticos
- Métricas de éxito

**Leer si:** Necesitas entender qué es el proyecto en 5 minutos

---

### 2. 📊 docs/RESEARCH.md
**Ubicación:** `/MTD-App/docs/RESEARCH.md`  
**Propósito:** Investigación exhaustiva de Making Tax Digital

**Contenido:**
- Contexto MTD (qué es, obligatoriedad, rollout)
- APIs HMRC disponibles (140+ APIs, Developer Hub)
- Proceso de aprobación (sandbox → producción)
- Autenticación OAuth2 + 2SV
- Oportunidad comercial (demanda, competencia, pricing)
- Stack tecnológico recomendado
- Requisitos de aprobación HMRC
- Riesgos y mitigaciones
- Compliance regulatorio
- Recomendaciones finales

**Leer si:** Eres interesado en la viabilidad técnica/comercial

---

### 3. 🏗️ docs/ARCHITECTURE.md
**Ubicación:** `/MTD-App/docs/ARCHITECTURE.md`  
**Propósito:** Diseño técnico detallado del sistema

**Contenido:**
- Arquitectura high-level (diagrama)
- 4 módulos principales:
  1. Authentication Module (OAuth2, users, 2SV)
  2. Tax Engine (income, expenses, calculations, quarterly)
  3. HMRC Integration (client, submission, retrieval, errors)
  4. Frontend (pages, components, services)
- Flujos críticos (auth, income recording, quarterly submission)
- Modelo de base de datos (schema SQL completo)
- Seguridad (tokens, encriptación, rate limiting)
- Monitoreo (logging, metrics, alertas)
- Deployment (AWS architecture, CI/CD)
- Próximos pasos (fase 2+)

**Leer si:** Eres engineer que implementará el sistema

---

### 4. 📅 ROADMAP.md
**Ubicación:** `/MTD-App/ROADMAP.md`  
**Propósito:** Plan de desarrollo semana-por-semana

**Contenido:**
- Timeline detallado (6 meses)
  - Fase 1 (Semanas 1-2): Validación & Setup
  - Fase 2 (Semanas 3-6): Backend MVP
  - Fase 3 (Semanas 7-10): HMRC Integration
  - Fase 4 (Semanas 11-13): Frontend MVP
  - Fase 5 (Semanas 14-16): Testing & HMRC Approval
  - Fase 6 (Semanas 17-24): Go-Live & Initial Users
- Hitos clave (milestones)
- Composición de equipo (recomendado)
- Budget estimado (€116k-€135k)
- Matriz de riesgos
- Métricas de éxito

**Leer si:** Necesitas entender el plan ejecutivo y timeline

---

### 5. ⚖️ docs/COMPLIANCE.md
**Ubicación:** `/MTD-App/docs/COMPLIANCE.md`  
**Propósito:** Regulaciones, compliance y consideraciones legales

**Contenido:**
- Regulaciones aplicables (HMRC T&C, GDPR, UK Data Protection Act)
- Checklist de compliance pre-launch
- Riesgos específicos (tax calc, data breach, revocation, liability)
- Documentos a crear (internas + externas)
- Data handling procedures (collection, storage, retention, sharing)
- Before go-live checklist (security, compliance, operational, GDPR, HMRC)
- Recomendaciones de consultoría legal

**Leer si:** Eres responsable de legal/compliance o estás realizando auditoría

---

### 6. 🔧 TECH_STACK.md
**Ubicación:** `/MTD-App/TECH_STACK.md`  
**Propósito:** Selección de tecnologías y justificación

**Contenido:**
- Backend: Java 21 + Spring Boot 3.3 (recomendado)
- Base de datos: PostgreSQL 14+ (RDS Multi-AZ)
- Caching: Redis 7 (ElastiCache)
- Frontend: React 18 + Next.js 14
- DevOps: AWS (ECS Fargate, RDS, ElastiCache)
- Security stack (OAuth2, AES-256, TLS 1.3)
- Testing (JUnit5, Vitest, Cypress)
- Monitoring (CloudWatch, Datadog)
- CI/CD (GitHub Actions)
- Dependencias principales (pom.xml, package.json)
- Decisiones finales (tabla resumen)

**Leer si:** Necesitas entender las decisiones técnicas

---

### 7. 🔌 docs/API_MAPPING.md
**Ubicación:** `/MTD-App/docs/API_MAPPING.md`  
**Propósito:** Mapeo detallado de APIs HMRC necesarias

**Contenido:**
- Authentication APIs (OAuth2, token exchange)
- Submission APIs (periodic update, final declaration)
- Retrieval APIs (get details, account, liability)
- Agent Authorization API (optional MVP+)
- Sandbox test scenarios (Gov-Test-Scenario headers)
- Data mapping (app → HMRC API format)
- Implementation checklist (sandbox + production)
- Security considerations (headers, token handling)
- API roadmap (MVP, fase 3, future)

**Leer si:** Estás implementando integración HMRC

---

## 🗂️ Estructura de Carpetas

```
MTD-App/
├── README.md                    # Resumen proyecto (START HERE)
├── INDEX.md                     # Este archivo
├── ROADMAP.md                   # Timeline + plan ejecución
├── TECH_STACK.md                # Decisiones tecnológicas
│
├── docs/                        # Documentación técnica
│   ├── RESEARCH.md              # Investigación exhaustiva
│   ├── ARCHITECTURE.md          # Diseño del sistema
│   ├── COMPLIANCE.md            # Legal + regulaciones
│   └── API_MAPPING.md           # APIs HMRC detalladas
│
├── src/                         # Código fuente (vacío, para desarrollo)
│   ├── backend/                 # Spring Boot backend
│   ├── frontend/                # React frontend
│   └── hmrc-integration/        # Integración HMRC
│
├── architecture/                # Diagrams y ADR (Architectural Decision Records)
│   ├── system-design.md
│   ├── db-schema.md
│   └── deployment.md
│
├── research/                    # Documentación de investigación
│   ├── market-analysis.md
│   ├── competitor-analysis.md
│   └── regulatory-framework.md
│
└── tests/                       # Suite de tests
    ├── unit/
    ├── integration/
    └── e2e/
```

---

## 🎯 Cómo Usar Esta Documentación

### Escenario 1: Nuevo al Proyecto

1. **Leer primero:** README.md (5 min)
2. **Entender contexto:** RESEARCH.md, secciones 1-4 (20 min)
3. **Plan ejecución:** ROADMAP.md (10 min)
4. **Decisión:** ROADMAP.md + TECH_STACK.md (15 min)

**Tiempo total:** ~50 minutos

---

### Escenario 2: Engineer Implementador

1. **Arquitectura:** ARCHITECTURE.md completo (1-2 horas)
2. **APIs:** API_MAPPING.md completo (1 hora)
3. **Tech:** TECH_STACK.md (30 min)
4. **Setup:** Crear ambiente de desarrollo (variable)

**Tiempo total:** ~3-4 horas

---

### Escenario 3: Responsable Legal/Compliance

1. **Contexto:** RESEARCH.md, sección 8 (Compliance)
2. **Compliance detallada:** docs/COMPLIANCE.md completo (2-3 horas)
3. **Action items:** Crear checklist antes de launch

**Tiempo total:** ~3-4 horas

---

### Escenario 4: Executive/Investor

1. **Visión:** README.md (5 min)
2. **Mercado:** RESEARCH.md, secciones 4-5 (30 min)
3. **Plan:** ROADMAP.md (15 min)
4. **Budget:** ROADMAP.md, sección Budget (5 min)

**Tiempo total:** ~55 minutos

---

## ⚡ Quick Reference

### Viabilidad: ✅ CONFIRMED

| Aspecto | Veredicto |
|---------|-----------|
| APIs HMRC Acceso | ✅ SÍ |
| Modelo Comercial | ✅ SÍ |
| Demanda Mercado | ✅ ALTA |
| Timeline Realista | ✅ 6 meses |
| Aprobación HMRC | ✅ VIABLE |

### Timeline Summary

```
Semana 2:   Setup completo
Semana 6:   Backend MVP
Semana 10:  HMRC integration
Semana 13:  Frontend completo
Semana 16:  HMRC approval + Production
Semana 24:  Public launch
```

### Budget Summary

```
Desarrollo:      £78,960
Infraestructura: £27,000
Compliance:      £10,000
─────────────────────────
Total:          £115,960
```

### Risk Summary

| Riesgo | Probabilidad | Impacto |
|--------|-------------|---------|
| HMRC revoca acceso | Baja | Alto |
| Errores de cálculo | Muy baja | Crítico |
| Mercado saturación | Media | Medio |
| Security breach | Muy baja | Crítico |

---

## 📋 Próximos Pasos

### Semana 1 de Desarrollo

1. **Setup Infrastructure**
   - [ ] Git repo + CI/CD
   - [ ] PostgreSQL + Redis
   - [ ] AWS dev environment

2. **Registrations**
   - [ ] HMRC Developer Hub
   - [ ] Sandbox account setup
   - [ ] Test credentials

3. **Legal**
   - [ ] Consultoría legal (abogado UK)
   - [ ] Privacy policy draft
   - [ ] TOS draft

4. **Team**
   - [ ] Engineers onboarding
   - [ ] Architecture review
   - [ ] Development kickoff

---

## 🔗 Enlaces Importantes

**HMRC Oficial:**
- Developer Hub: https://developer.service.hmrc.gov.uk
- API Documentation: https://developer.service.hmrc.gov.uk/api-documentation/docs/api
- MTD Info: https://www.gov.uk/government/collections/making-tax-digital

**Documentos Internos:**
- README: `README.md`
- Architecture: `docs/ARCHITECTURE.md`
- APIs: `docs/API_MAPPING.md`
- Roadmap: `ROADMAP.md`

---

## 📞 Contactos

**Project Owner:** dguerrero@dgsofteng.com  
**HMRC Support:** devhub-support@hmrc.gov.uk  
**Git Branch:** `claude/making-tax-digital-app-v12tsu`

---

## 📝 Control de Versiones

| Versión | Fecha | Cambios |
|---------|-------|---------|
| v1.0 | Jun 2026 | Documentación inicial completa |

---

**Última actualización:** Junio 2026  
**Próxima revisión:** Semana 1 de desarrollo  
**Estado:** 🟢 Ready for development kickoff
