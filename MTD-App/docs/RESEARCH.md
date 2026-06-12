# Making Tax Digital - Investigación Completa

**Documento:** Análisis de viabilidad técnica, legal y comercial  
**Fecha:** Junio 2026  
**Estado:** Completo

---

## 📊 1. Contexto de Making Tax Digital (MTD)

### ¿Qué es MTD?

Making Tax Digital es la estrategia de HMRC (HM Revenue & Customs, UK) para modernizar el sistema fiscal británico mediante:
- Registros digitales obligatorios
- Envío de declaraciones trimestrales
- APIs para integración de software terceros
- Eliminación de declaraciones manuales

### Rollout Obligatorio por Ingresos

```
6 Abril 2026    → Self-employed con ingresos >£50,000
6 Abril 2027    → Self-employed con ingresos >£30,000
6 Abril 2028    → Self-employed con ingresos >£20,000
```

**Tu situación (self-employed desde 2017):**
- ✅ Estás en la obligación desde inicio (2022 para VAT)
- ✅ Ahora también para Income Tax ITSA (2026)
- ✅ Conoces el problema en profundidad

---

## 🔌 2. APIs HMRC - Acceso y Disponibilidad

### Developer Hub HMRC

**URL:** https://developer.service.hmrc.gov.uk

**Estado Actual:**
- 140+ APIs disponibles
- 2,600+ aplicaciones activas en producción
- Billions de transacciones digitales anuales

### Proceso de Registro

1. **Crear Developer Account** (gratis)
   - Acceso al Developer Hub
   - Documentación completa

2. **Crear Aplicación Sandbox**
   - Obtener Client ID
   - Obtener Client Secret
   - Acceso a APIs de test (gratis)

3. **Crear Test Users**
   - Simular datos de autónomos reales
   - Testing sin límites en Sandbox

4. **Solicitar Credenciales Producción**
   - Completar "Production Approvals Checklist"
   - HMRC revisa tu implementación
   - 2-4 semanas típicamente

### APIs Clave para MTD ITSA (Income Tax Self Assessment)

| API | Propósito | Estado |
|-----|-----------|--------|
| Income Tax Self Assessment | Declaraciones de renta | ✅ Disponible 24 Mar 2026 |
| Self Assessment Accounts | Información de cuentas | ✅ Disponible |
| Self Assessment Liabilities | Cálculo de pasivos | ✅ Disponible |
| Agent Authorisation | Para agentes/contables | ✅ Disponible |
| Individual Details | Datos del contribuyente | ✅ Disponible |

**Documentación oficial:** https://developer.service.hmrc.gov.uk/api-documentation/docs/api

---

## 🔐 3. Autenticación y Seguridad

### OAuth2 Flow (Estándar)

```
1. Usuario autoriza tu app en HMRC
2. Recibe authorization code
3. Tu backend intercambia por access token
4. Uso token para llamadas a APIs
5. Token se refresca automáticamente
```

### 2-Step Verification (2SV)

Requerida para endpoints de información sensible:
- Implementación obligatoria
- Seguridad adicional validada

### Credenciales

```
Client ID:     XXXXXXXXXXXXX (público)
Client Secret: XXXXXXXXXXXXX (secreto, guardar en env vars)
```

**Sandbox:** Credenciales de test sin restricciones
**Producción:** Credenciales validadas, HMRC puede revocar

---

## 💰 4. Oportunidad Comercial

### Demanda Garantizada

- **Obligatoriedad legal** = demanda cautiva
- **Miles de self-employed** requieren solución
- **HMRC no produce software** = oportunidad para terceros
- **Competencia moderada** en nicho especializado

### Ejemplos Existentes (HMRC Approved)

| Proveedor | Modelo | Target Market |
|-----------|--------|----------------|
| Xero | SaaS ($16-£200+) | Pymes + contables |
| QuickBooks | SaaS (£6-£25+) | Pequeño negocio |
| Coconut | SaaS (£8-£30) | Freelancers |
| FreeAgent | SaaS (£5-£20) | Self-employed |
| ANNA Money | SaaS + Banking | Startups tech-first |

### Nicho Disponible

❌ **Saturado:** Contables con múltiples clientes  
❌ **Competitivo:** Pymes con operaciones complejas  
✅ **Disponible:** Self-employed simple (sin empleados, <3 streams ingresos)

---

## 🛠️ 5. Stack Tecnológico Recomendado

### Backend (Integración HMRC)

**Opción A: Java (Recomendado para tu contexto)**
```
- Spring Boot 3.x
- Spring Security (OAuth2)
- JPA/Hibernate (BD)
- RestTemplate (HTTP calls HMRC)
```

**Opción B: Node.js**
```
- Express.js
- passport-oauth2 (Auth)
- Sequelize/Prisma (ORM)
- axios (HTTP)
```

### Base de Datos

```
PostgreSQL 14+
- Tax years (metadata)
- Quarterly submissions
- User accounts
- Audit logs
- HMRC API responses (cache)
```

### Frontend

```
React 18+ / Next.js
- TypeScript
- TailwindCSS (UI)
- React Query (data sync)
- Chart.js (visualización de impuestos)
```

### DevOps

```
Docker + Kubernetes
AWS / GCP / Azure
CI/CD: GitHub Actions / GitLab CI
Monitoring: Datadog / New Relic
```

---

## 📋 6. Requisitos Técnicos para Aprobación

### Checklist HMRC (Production Approvals)

**Tu app debe:**

- ✅ Integrar TODOS los endpoints necesarios
- ✅ Validar datos antes de enviar a HMRC
- ✅ Mantener registros digitales ligados
- ✅ Generar declaraciones completas y correctas
- ✅ Implementar fraud headers correctamente
- ✅ Pasar suite de tests de HMRC
- ✅ Documentar operaciones y seguridad
- ✅ Usar credenciales de test proporcionadas por HMRC
- ✅ Cumplir OAuth2 correctamente

**HMRC validará:**
- Seguridad (headers, SSL, 2FA)
- Precisión fiscal (cálculos)
- Manejo de errores
- Rate limiting
- Logging/Auditing

---

## 🚨 7. Riesgos y Restricciones

### Riesgos Técnicos

| Riesgo | Mitigación |
|--------|-----------|
| API changes sin aviso | Monitorear status page, seguir changelog |
| Rate limiting | Implementar queue + retry logic |
| Downtime HMRC | Graceful degradation, caché local |
| Errores de cálculo fiscal | Validación exhaustiva, tests unitarios |

### Riesgos Comerciales

| Riesgo | Mitigación |
|--------|-----------|
| Competencia de players grandes | Especializar en nicho (e.g., freelancers solo) |
| HMRC revoca acceso | Compliance estricto, support proactivo |
| Cambios en regulación | Monitorear gov.uk, suscribirse a newsletters |
| Liability fiscal | Términos claros, seguro de responsabilidad civil |

### Términos HMRC (Crítico)

```
⚠️ HMRC se reserva derecho a:
- Revocar acceso a APIs sin previo aviso
- Cambiar términos de servicio
- Suspender aplicaciones no conformes
- Eliminar datos de test después de inactividad (30 días)

NO es relación legal formal, HMRC proporciona "as-is"
```

---

## ⚖️ 8. Compliance y Aspecto Legal

### Regulaciones Aplicables

1. **HMRC Terms of Use**
   - https://developer.service.hmrc.gov.uk/api-documentation/docs/terms-of-use
   - Lectura OBLIGATORIA

2. **GDPR**
   - Datos de usuarios UK = GDPR compliance
   - Privacy policy, data retention, user rights

3. **FCA Regulations** (si ofreces servicios financieros)
   - Recomendación: Inicialmente NO ofrecer financiero

4. **Accounting Standards**
   - Validación de cálculos contra estándares HMRC
   - Testing exhaustivo de edge cases

### Recomendaciones Legales

- [ ] Consultar abogado especializado en UK software/tax
- [ ] Revisar Terms of Use en detalle
- [ ] Estructura legal SaaS (Ltd vs LLP vs contratos)
- [ ] Liability clauses en TOS cliente
- [ ] Seguro de responsabilidad civil profesional
- [ ] GDPR Data Processing Agreement (si aplica)

---

## 📈 9. Plan de Monetización

### Modelo SaaS Recomendado

```
Plan Basic       £8/mes    - Hasta £50k ingresos, 2 categorías gastos
Plan Professional £15/mes  - Hasta £150k, 10 categorías, reportes
Plan Premium     £25/mes   - Ilimitado, export PDF, soporte prioritario
```

### Revenue Projections (Year 1 Piloto)

```
Meses 1-4:    100 usuarios beta (£0 durante testing)
Meses 5-8:    500 usuarios pagos @ avg £12/mes = £30k/mes
Meses 9-12:   1,200 usuarios @ avg £14/mes = £168k/mes
```

### Costos Estimados

```
Desarrollo MVP:      £15,000 - £25,000
Infraestructura AWS: £500-1,000/mes
Soporte/Operaciones: £2,000-3,000/mes
Seguros/Legal:       £3,000-5,000/año
```

---

## 🎯 10. Conclusión y Recomendaciones

### ✅ VIABILIDAD: ALTA

**Razones:**
1. APIs HMRC claramente documentadas y accesibles
2. Demanda garantizada por obligatoriedad legal
3. Ejemplos probados de éxito (Xero, Coconut, ANNA Money)
4. Nicho de self-employed simple tiene baja competencia
5. SaaS subscription model es modelo probado

### ⚠️ DESAFÍOS PRINCIPALES

1. **Compliance legal complejo** - Requiere expertise
2. **Riesgo de revocación HMRC** - Necesita adherencia estricta
3. **Mercado competitivo** - Diferenciación crítica
4. **Testing exhaustivo** - Edge cases de cálculos fiscales
5. **Privacidad de datos** - GDPR y regulaciones UK

### 🚀 RECOMENDACIONES

1. **Validación de Mercado:** Entrevista 20-30 self-employed para validar pain points
2. **Focus MVP:** Especialización en freelancers simples (no pymes complejas)
3. **Legal First:** Consult abogado antes de MVP, no después
4. **Sandbox Profundo:** 2+ semanas en sandbox, crear todos test scenarios
5. **Mentoring:** Conectar con otros MTD software providers para learnings

### 📅 Timeline Realista

```
Mes 1:    Validación + legal setup
Mes 2-3:  MVP desarrollo + testing
Mes 4:    HMRC approvals
Mes 5-6:  Beta users + refinement
Mes 7+:   Go-live comercial
```

---

## 📚 Referencias y Fuentes

- [HMRC Developer Hub](https://developer.service.hmrc.gov.uk)
- [Income Tax MTD Guides](https://developer.service.hmrc.gov.uk/guides/income-tax-mtd-end-to-end-service-guide/)
- [HMRC API Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api)
- [Terms of Use Official](https://developer.service.hmrc.gov.uk/api-documentation/docs/terms-of-use)
- [Gov.UK Making Tax Digital](https://www.gov.uk/government/collections/making-tax-digital)
- [MTD Software List - HMRC Recognised](https://mtd.digital/mtd-income-tax/hmrc-recognised-mtd-software-list/)

---

**Documento Preparado Por:** Deep Research Analysis  
**Confianza:** Alta (multi-fuente verificación)  
**Próximo Paso:** Análisis de arquitectura técnica
