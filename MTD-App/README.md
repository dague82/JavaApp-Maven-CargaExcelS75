# Making Tax Digital - Commercial App Platform

## 🎯 Visión del Proyecto

Crear una aplicación SaaS comercial para self-employed y pequeños negocios en UK que automatice completamente el cumplimiento de **Making Tax Digital (MTD)** del HMRC.

**Estado:** Fase de Análisis y Diseño Arquitectónico  
**Objetivo Piloto:** 4-6 meses para MVP  
**Target Market:** Self-employed + micronegocios (£20k-£250k ingresos anuales)

---

## 📋 Viabilidad Confirmada ✅

| Aspecto | Estado | Detalles |
|--------|--------|----------|
| **Acceso APIs HMRC** | ✅ Viable | 140+ APIs disponibles, Developer Hub abierto |
| **Modelo SaaS** | ✅ Viable | Demanda garantizada por obligatoriedad legal |
| **Aprobación HMRC** | ✅ Claro | Proceso documentado y probado (Xero, QB, Coconut) |
| **Demanda Mercado** | ✅ Alta | Rollout por ingresos: 2026 (£50k), 2027 (£30k), 2028 (£20k) |
| **Diferenciación** | ⚠️ Crítica | Mercado competitivo pero con nichos disponibles |

---

## 🏗️ Estructura del Proyecto

```
MTD-App/
├── docs/                    # Documentación completa
│   ├── RESEARCH.md         # Investigación MTD
│   ├── ARCHITECTURE.md     # Diseño técnico
│   ├── COMPLIANCE.md       # Requisitos legales
│   └── API_MAPPING.md      # APIs HMRC mapeadas
├── src/                    # Código fuente
│   ├── backend/           # Spring Boot / Node.js
│   ├── frontend/          # React / Angular
│   └── hmrc-integration/  # APIs HMRC
├── architecture/          # Diagramas y decisiones
│   ├── system-design.md
│   ├── db-schema.md
│   └── deployment.md
├── research/              # Documentos de investigación
│   ├── market-analysis.md
│   ├── competitor-analysis.md
│   └── regulatory-framework.md
├── tests/                 # Suite de tests
├── ROADMAP.md            # Plan de desarrollo
└── TECH_STACK.md        # Decisiones tecnológicas
```

---

## 🚀 Fases de Desarrollo

### **Fase 1: Validación (Semanas 1-2)**
- [ ] Revisión completa de APIs HMRC
- [ ] Análisis de flujos de datos
- [ ] Setup inicial en Developer Hub
- [ ] Creación de data models

### **Fase 2: MVP Core (Semanas 3-8)**
- [ ] Backend: Integración OAuth2 + APIs HMRC
- [ ] Frontend: Captura de ingresos y gastos
- [ ] Cálculos automáticos de impuestos
- [ ] Generación de quarterly updates
- [ ] Testing en Sandbox

### **Fase 3: Aprobación HMRC (Semanas 9-12)**
- [ ] Production Approvals Checklist
- [ ] Testing en entorno HMRC
- [ ] Validación de seguridad
- [ ] Go-live en Producción

### **Fase 4: Go-Live & Monetización (Semana 13+)**
- [ ] Primeros usuarios beta
- [ ] Plan de precios
- [ ] Marketing y validación de mercado

---

## 🔐 Puntos Críticos de Cumplimiento

1. **OAuth2 + 2SV** - Autenticación segura obligatoria
2. **Quarterly Submissions** - Exactitud fiscal crítica
3. **Digital Records Linking** - Trazabilidad de datos
4. **GDPR Compliance** - Datos de usuarios
5. **HMRC Terms of Service** - Revocar acceso es riesgo

---

## 📞 Contactos y Recursos

- **HMRC Developer Hub:** https://developer.service.hmrc.gov.uk
- **Documentation:** https://developer.service.hmrc.gov.uk/api-documentation/docs/api
- **Support:** devhub-support@hmrc.gov.uk
- **Terms of Use:** https://developer.service.hmrc.gov.uk/api-documentation/docs/terms-of-use

---

## 🎯 Métricas de Éxito MVP

- ✅ 100% cobertura de APIs Income Tax Self-Assessment
- ✅ Formulario de captura de datos <5 minutos
- ✅ Cálculos de impuestos verificables contra HMRC
- ✅ Aprobación HMRC en primer intento
- ✅ 10+ usuarios beta validando producto

---

**Creado:** Junio 2026  
**Responsable:** dguerrero@dgsofteng.com  
**Rama:** `claude/making-tax-digital-app-v12tsu`
