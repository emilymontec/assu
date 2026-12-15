# OSSU 2.0 — ROADMAP OFICIAL
## Payment Verification & Reconciliation Platform
### A One Common Foundation Product

**Nombre de trabajo:** Ossu  
**Nombre anterior:** Assu  
**Versión objetivo:** 2.0  
**Organización:** One Common Foundation  
**Categoría:** FinTech / Payment Operations  
**Estado:** Evolución y transformación de producto existente  
**Prioridad:** Alta  
**Modelo de producto:** B2B / API-first / Multi-tenant

---

# 1. Visión del producto

Ossu es una plataforma tecnológica para verificar pagos, conciliar transacciones bancarias y automatizar la confirmación de operaciones comerciales.

Su función principal es determinar si un pago realmente se recibió, utilizando evidencia bancaria y reglas de conciliación verificables.

Ossu no debe limitarse a leer comprobantes. Debe relacionar las órdenes de pago, los comprobantes, los movimientos bancarios y las operaciones comerciales en un flujo completo y auditable.

## 1.1. Propuesta de valor

**Un comprobante es una afirmación; un movimiento bancario es la evidencia.**

Ossu busca reducir:

- Fraudes mediante comprobantes falsos o reutilizados.
- Confirmaciones manuales de pagos.
- Errores de conciliación.
- Tiempo de procesamiento de transacciones.
- Incertidumbre sobre pagos pendientes.
- Dependencia de procesos manuales.
- Costos operativos asociados a la verificación de pagos.

## 1.2. Objetivos

1. Construir un motor de verificación confiable.
2. Automatizar la conciliación de pagos.
3. Admitir múltiples comercios, organizaciones y cuentas bancarias.
4. Incorporar diferentes fuentes autorizadas de información bancaria.
5. Permitir la recepción de pagos desde múltiples canales.
6. Ofrecer API pública, webhooks y SDK.
7. Proporcionar herramientas de análisis y monitoreo.
8. Construir una plataforma extensible para integraciones externas.
9. Preparar el producto para operar en distintos mercados.
10. Integrar Ossu al ecosistema One Common sin acoplar su funcionamiento al resto de productos.

---

# 2. Alcance funcional

## 2.1. Núcleo del producto

Ossu estará compuesto por los siguientes dominios:

1. Identity & Access Management.
2. Organization & Merchant Management.
3. Bank Account Management.
4. Bank Integration.
5. Bank Movement Synchronization.
6. Payment Intake.
7. OCR & Document Processing.
8. Payment Verification.
9. Payment Orders.
10. Reconciliation Engine.
11. Fraud & Risk Intelligence.
12. Payment Channels.
13. Notification System.
14. Developer Platform.
15. Analytics & Reporting.
16. Audit & Compliance.
17. Billing & Subscription Management.

## 2.2. Fuera del alcance inicial

Ossu no debe convertirse inicialmente en:

- Una billetera digital.
- Un banco digital.
- Un procesador o adquirente de pagos.
- Una plataforma de préstamos.
- Un sistema de custodia de fondos.
- Una infraestructura para almacenar dinero de usuarios.
- Un sistema de transferencias que ejecute operaciones bancarias.

Su especialización será la verificación, conciliación y automatización de operaciones de pago.

---

# 3. Principios de arquitectura

## 3.1. Arquitectura general

Mantener una arquitectura de monolito modular con separación estricta de dominios.

No realizar una migración inmediata a microservicios.

La separación debe permitir extraer servicios posteriormente cuando existan razones técnicas, operativas o de escalabilidad.

## 3.2. Stack tecnológico base

Conservar inicialmente las tecnologías identificadas en Assu:

### Backend
- NestJS.
- TypeScript.
- Prisma ORM.
- PostgreSQL.
- Redis.
- BullMQ.

### Frontend
- Next.js.
- React.
- TypeScript.
- Paquete compartido de interfaz.

### Procesamiento
- Tesseract.js como proveedor OCR inicial.
- Extracción de texto PDF.
- Workers BullMQ.
- Playwright únicamente para adaptadores bancarios cuyo uso esté permitido.

### Infraestructura
- Docker.
- Prometheus.
- Grafana.
- Almacenamiento de archivos privado.
- Sistema de gestión de secretos.
- AWS KMS cuando corresponda.

### Desarrollo y calidad
- pnpm.
- Playwright para pruebas E2E.
- Pruebas unitarias e integración.
- OpenAPI.
- CI/CD.

No cambiar el stack sin una evaluación comparativa y una justificación documentada.

---

# 4. Estructura tecnológica objetivo

```text
ossu/
│
├── apps/
│   ├── ossu-api/
│   ├── ossu-admin/
│   ├── ossu-merchant/
│   ├── ossu-home/
│   └── ossu-worker/
│
├── packages/
│   ├── ossu-ui/
│   ├── shared-types/
│   ├── shared-config/
│   ├── sdk-typescript/
│   ├── sdk-python/
│   └── sdk-php/
│
├── infrastructure/
│   ├── docker/
│   ├── monitoring/
│   ├── deployment/
│   ├── database/
│   └── security/
│
├── docs/
│   ├── architecture/
│   ├── api/
│   ├── integrations/
│   ├── security/
│   ├── compliance/
│   ├── development/
│   └── deployment/
│
├── scripts/
├── tests/
│
├── roadmap.md
├── README.md
├── CONTRIBUTING.md
├── SECURITY.md
└── package.json
```

La estructura anterior es el objetivo de organización, no una instrucción para eliminar la estructura actual sin analizar dependencias.

## 4.1. Módulos del backend

```text
backend/
└── src/
    ├── common/
    ├── config/
    ├── infrastructure/
    ├── modules/
    │   ├── identity/
    │   ├── organizations/
    │   ├── merchants/
    │   ├── permissions/
    │   ├── bank-accounts/
    │   ├── bank-integrations/
    │   ├── movements/
    │   ├── payment-intake/
    │   ├── payment-orders/
    │   ├── documents/
    │   ├── ocr/
    │   ├── verification/
    │   ├── reconciliation/
    │   ├── fraud-detection/
    │   ├── channels/
    │   ├── notifications/
    │   ├── webhooks/
    │   ├── developer-api/
    │   ├── analytics/
    │   ├── reports/
    │   ├── billing/
    │   ├── audit/
    │   └── monitoring/
    │
    └── main.ts
```

---

# 5. ROADMAP POR FASES

# FASE 0 — Product Identity & Brand Transition

**Prioridad:** Crítica  
**Objetivo:** transformar Assu en Ossu y establecer una identidad coherente con One Common.

## 0.1. Validación del nombre

- Investigar antecedentes marcarios de Ossu.
- Consultar la denominación en SIPI.
- Evaluar similitudes fonéticas y gráficas.
- Revisar las clases de Niza aplicables.
- Revisar dominios y usuarios en redes sociales.
- Evaluar disponibilidad internacional.
- Documentar la decisión definitiva.

No utilizar el nombre como marca comercial definitiva hasta completar esta validación.

## 0.2. Nueva identidad visual

Desarrollar:

- Logotipo.
- Isotipo.
- Paleta de colores.
- Tipografía.
- Sistema de iconografía.
- Aplicaciones de marca.
- Diseño del dashboard.
- Diseño del portal de comercios.
- Diseño de la landing page.
- Sistema de diseño compartido.

La marca debe comunicar:

- Confianza.
- Precisión.
- Seguridad.
- Transparencia.
- Automatización.
- Tecnología financiera.

## 0.3. Integración institucional

Establecer:

- Ossu como producto de One Common Foundation.
- Página propia dentro del catálogo de OC.
- Documentación institucional.
- Identidad independiente.
- Política de privacidad.
- Términos de servicio.
- Canales de soporte.

## 0.4. Migración de identidad técnica

- Renombrar repositorio cuando corresponda.
- Actualizar `package.json`.
- Actualizar workspaces.
- Renombrar paquetes internos.
- Actualizar nombres de aplicaciones.
- Actualizar variables de entorno.
- Actualizar nombres de contenedores.
- Actualizar Dockerfiles y Compose.
- Actualizar pipelines CI/CD.
- Actualizar documentación.
- Actualizar metadatos de aplicaciones.
- Actualizar dominios y URLs.
- Actualizar logos y recursos visuales.

## 0.5. Compatibilidad

- Mantener identificadores internos existentes.
- No cambiar innecesariamente IDs de base de datos.
- Mantener migraciones reversibles cuando sea posible.
- Crear redirecciones de URLs antiguas.
- Documentar cambios de API.
- Mantener compatibilidad con integraciones anteriores.
- Establecer una estrategia de deprecación.

**Criterios de aceptación:**

- Nombre validado o alternativa aprobada.
- Identidad visual aprobada.
- Repositorio actualizado.
- Aplicaciones identificadas correctamente.
- Build y CI funcionando.
- Documentación actualizada.
- Ninguna pérdida de datos durante el cambio.

---

# FASE 1 — Technical Audit & Stabilization

**Prioridad:** Crítica  
**Objetivo:** estabilizar la base técnica existente antes de añadir nuevas capacidades.

## 1.1. Auditoría completa

Inspeccionar:

- Backend.
- Frontend.
- Portal.
- Home.
- Paquetes compartidos.
- Modelos Prisma.
- Controladores.
- Servicios.
- Guards.
- Interceptors.
- Adaptadores bancarios.
- Procesamiento OCR.
- Workers.
- Colas.
- Notificaciones.
- Integraciones Telegram.
- Almacenamiento.
- Configuración Docker.
- Tests.
- CI/CD.

Identificar funcionalidades implementadas, incompletas, simuladas y pendientes.

## 1.2. Refactorización controlada

- Eliminar código duplicado.
- Resolver dependencias circulares.
- Separar lógica de negocio e infraestructura.
- Normalizar errores.
- Unificar DTOs.
- Definir convenciones de módulos.
- Mejorar validaciones.
- Revisar transacciones de base de datos.
- Revisar índices.
- Revisar relaciones y restricciones.

No reescribir funcionalidades que ya sean estables sin una justificación.

## 1.3. Seguridad

- Revisar JWT.
- Revisar API keys.
- Revisar almacenamiento de secretos.
- Revisar cifrado.
- Revisar rotación de claves.
- Revisar permisos por organización.
- Revisar aislamiento entre comercios.
- Revisar endpoints administrativos.
- Revisar validación de archivos.
- Revisar rate limiting.
- Revisar logs y datos sensibles.

## 1.4. Infraestructura

- Revisar Docker.
- Revisar variables de entorno.
- Revisar Redis.
- Revisar BullMQ.
- Revisar PostgreSQL.
- Revisar backups.
- Revisar almacenamiento.
- Revisar observabilidad.

**Criterios de aceptación:**

- Arquitectura documentada.
- Inventario de funcionalidades.
- Lista de deuda técnica priorizada.
- Tests de regresión.
- Builds reproducibles.
- Vulnerabilidades críticas corregidas.
- Procedimiento de recuperación documentado.

---

# FASE 2 — Verification Engine Reliability

**Prioridad:** Crítica  
**Objetivo:** garantizar que Ossu no rechace ni confirme pagos sin evidencia suficiente.

Esta fase es el núcleo de la nueva versión.

## 2.1. Rediseño del ciclo de verificación

Establecer un flujo:

```text
Payment Received
       |
       v
Document Processing
       |
       v
OCR Extraction
       |
       v
Data Validation
       |
       v
Movement Search
       |
       v
Candidate Matching
       |
       v
Evidence Evaluation
       |
       v
Verification Decision
```

## 2.2. Estados de verificación

Conservar y normalizar los estados existentes:

- `RECEIVED`
- `PROCESSING`
- `PENDING_MOVEMENT`
- `VERIFIED`
- `REJECTED`
- `AMBIGUOUS`
- `MANUAL_REVIEW`
- `ERROR`

Agregar, si la implementación lo justifica:

- `INSUFFICIENT_DATA`
- `EXPIRED`
- `CANCELLED`

Definir transiciones permitidas entre estados.

## 2.3. Frescura y cobertura bancaria

Implementar:

- Fecha de última sincronización.
- Estado de conexión bancaria.
- Cobertura temporal disponible.
- Último cursor procesado.
- Estado de sincronización.
- Tiempo máximo de espera.
- Reintentos.
- Recuperación de movimientos atrasados.

Una ausencia de coincidencia no equivale automáticamente a un pago rechazado.

Si el banco todavía no ha sincronizado el período correspondiente, el pago debe permanecer pendiente o pasar a revisión.

## 2.4. Matching determinista

Implementar reglas para comparar:

- Importe.
- Moneda.
- Fecha.
- Referencia.
- Cuenta de destino.
- Cuenta de origen, cuando esté disponible.
- Identificador bancario.
- Tipo de movimiento.
- Estado del movimiento.

Cada decisión debe registrar:

- Evidencia utilizada.
- Reglas aplicadas.
- Coincidencias encontradas.
- Motivos de descarte.
- Nivel de confianza del proceso.
- Versión del algoritmo.

No utilizar un modelo de IA como autoridad final para declarar que un pago fue recibido.

## 2.5. Reintentos

Corregir el manejo de excepciones de BullMQ.

- Reintentos reales.
- Backoff exponencial.
- Clasificación de errores.
- Errores permanentes.
- Dead-letter queue.
- Recuperación de jobs.
- Idempotencia.
- Registro de intentos.

## 2.6. Eventos de movimientos

Implementar consumidores reales para eventos de nuevos movimientos.

Cuando aparezca un movimiento bancario:

1. Identificar pagos pendientes compatibles.
2. Ejecutar matching.
3. Actualizar su estado.
4. Notificar el resultado.
5. Registrar evidencia.

Agregar un proceso periódico para recuperar pagos pendientes que hayan quedado sin reintento.

**Criterios de aceptación:**

- Ningún rechazo prematuro por falta de sincronización.
- Reintentos verificables.
- Jobs idempotentes.
- Eventos procesados correctamente.
- Evidencia disponible para cada decisión.
- Pruebas de concurrencia.
- Pruebas de movimientos tardíos.

---

# FASE 3 — Bank Integration Platform

**Prioridad:** Crítica  
**Objetivo:** construir una infraestructura bancaria modular, confiable y extensible.

## 3.1. Abstracción de integraciones

Crear interfaces comunes:

- `BankProvider`.
- `BankConnection`.
- `BankAccountProvider`.
- `BankMovementProvider`.
- `BankSyncProvider`.

Cada integración debe implementar contratos comunes.

## 3.2. Integraciones bancarias reales

Evaluar y desarrollar integraciones autorizadas para:

- Bancolombia.
- Nequi.
- Daviplata.
- Otros bancos y entidades relevantes.

Importante: los adaptadores encontrados en la auditoría contienen selectores y URLs placeholder. No deben considerarse integraciones funcionales hasta completar y probar cada flujo.

## 3.3. Open Finance

Investigar las posibilidades de acceso a través de APIs oficiales.

Implementar:

- Autorización de usuarios.
- Consentimientos.
- Revocación de permisos.
- Gestión de conexiones.
- Sincronización de movimientos.
- Renovación de autorizaciones.
- Registro de accesos.
- Gestión de errores.
- Auditoría.

Evaluar las condiciones de participación y acceso aplicables a cada proveedor.

## 3.4. Fuentes alternativas

Admitir:

- Importación CSV.
- Importación XLSX.
- Importación de extractos PDF.
- Integraciones API.
- Integraciones bancarias autorizadas.

## 3.5. Sincronización

- Paginación.
- Cursores.
- Deduplicación.
- Reintentos.
- Rate limiting.
- Circuit breaker.
- Sincronización incremental.
- Historial de sincronizaciones.
- Monitor de conexiones.

## 3.6. Portal de conexiones

Implementar un flujo para que cada comercio gestione sus propias cuentas bancarias, sin depender exclusivamente de endpoints administrativos.

**Criterios de aceptación:**

- Cada adaptador tiene pruebas independientes.
- No se utilizan selectores placeholder.
- Las conexiones son aisladas por comercio.
- Los permisos son verificables.
- La sincronización es idempotente.
- Los errores son observables.
- La revocación de acceso funciona.

---

# FASE 4 — Multi-Tenant & Merchant Management

**Prioridad:** Muy alta  
**Objetivo:** permitir que Ossu funcione como una plataforma para múltiples organizaciones y comercios.

## 4.1. Organizaciones

Crear:

- Organización.
- Comercios.
- Sucursales.
- Usuarios.
- Roles.
- Permisos.
- Cuentas bancarias.
- Configuraciones.

## 4.2. Roles

Implementar roles:

- Organization Owner.
- Organization Admin.
- Merchant Admin.
- Finance Manager.
- Operator.
- Reviewer.
- Developer.
- Read Only.

## 4.3. Aislamiento

- Tenant ID obligatorio en recursos correspondientes.
- Guards de autorización.
- Consultas aisladas.
- Restricciones de acceso.
- Auditoría.
- Pruebas de aislamiento entre tenants.

## 4.4. Gestión de cuentas

- Varias cuentas por comercio.
- Varias entidades bancarias.
- Configuración de cuenta principal.
- Estado de conexión.
- Historial de sincronización.
- Desactivación.
- Revocación.

## 4.5. Telegram multi-merchant

Corregir la asignación global de cuentas.

Implementar:

- Relación chat-comercio.
- Relación chat-cuenta.
- Identificación del canal.
- Identificación del mensaje.
- Idempotencia por conversación.
- Gestión de actualizaciones pendientes.
- Ingesta durable.

**Criterios de aceptación:**

- Múltiples comercios independientes.
- Usuarios con permisos diferenciados.
- Sin filtración de datos entre tenants.
- Telegram correctamente asociado a cada comercio.

---

# FASE 5 — Payment Orders

**Prioridad:** Muy alta  
**Objetivo:** incorporar órdenes de pago para relacionar cada comprobante con una obligación comercial concreta.

## 5.1. Crear órdenes

Cada orden debe incluir:

- ID.
- Organización.
- Comercio.
- Cliente.
- Importe esperado.
- Moneda.
- Referencia.
- Descripción.
- Fecha de creación.
- Fecha de vencimiento.
- Estado.
- Cuenta de destino.
- Metadatos.

## 5.2. Estados

- `CREATED`
- `AWAITING_PAYMENT`
- `PARTIALLY_PAID`
- `PAID`
- `OVERPAID`
- `EXPIRED`
- `CANCELLED`
- `UNDER_REVIEW`

## 5.3. Relación con comprobantes

- Una orden puede recibir varios comprobantes.
- Un comprobante puede estar asociado a una orden.
- Validar pagos parciales.
- Identificar pagos duplicados.
- Detectar sobrepagos.
- Permitir revisión manual.
- Asociar movimientos reales.

## 5.4. Gestión de clientes

- Datos del cliente.
- Historial de órdenes.
- Historial de pagos.
- Estado de cuenta.
- Referencias comerciales.

**Criterios de aceptación:**

- Órdenes trazables.
- Pagos parciales correctamente calculados.
- Sobrepagos identificados.
- Ningún movimiento aplicado a dos pagos incompatibles.

---

# FASE 6 — Advanced Reconciliation Engine

**Prioridad:** Muy alta  
**Objetivo:** convertir la conciliación en una capacidad central y diferenciadora de Ossu.

## 6.1. Matching avanzado

Implementar:

- Coincidencia exacta.
- Coincidencia por referencia.
- Coincidencia por importe y fecha.
- Coincidencia aproximada.
- Coincidencias múltiples.
- Referencias incompletas.
- Pagos parciales.
- Pagos agrupados.
- Sobrepagos.
- Comisiones.
- Reembolsos.
- Reversiones.

## 6.2. Motor de reglas

Permitir configurar:

- Tolerancias de fecha.
- Tolerancias de importe.
- Referencias esperadas.
- Cuentas permitidas.
- Tipos de movimiento.
- Reglas específicas por comercio.
- Prioridad de reglas.

## 6.3. Explicabilidad

Mostrar al operador:

- Por qué se seleccionó un movimiento.
- Qué candidatos fueron descartados.
- Qué datos coincidieron.
- Qué datos no coincidieron.
- Qué regla produjo la decisión.

## 6.4. Conciliación manual

- Selección de movimientos.
- Asociación manual.
- Desasociación controlada.
- Justificación obligatoria.
- Identidad real del operador.
- Registro de auditoría.

No aceptar la identidad del operador desde un campo editable del body. Debe derivarse de una sesión autenticada.

**Criterios de aceptación:**

- Motor reproducible.
- Reglas versionadas.
- Decisiones explicables.
- Operaciones manuales auditables.
- Pruebas con escenarios ambiguos.

---

# FASE 7 — OCR & Document Intelligence

**Prioridad:** Alta  
**Objetivo:** mejorar la extracción de información de comprobantes y documentos financieros.

## 7.1. Formatos

Admitir:

- PNG.
- JPG.
- JPEG.
- WebP.
- PDF digital.
- PDF escaneado.

## 7.2. Procesamiento

- Detección de formato.
- Validación MIME.
- Validación de contenido real.
- Extracción de texto.
- OCR de imágenes.
- OCR de páginas PDF.
- Normalización.
- Detección de campos.
- Validación cruzada.

## 7.3. Campos

- Importe.
- Fecha.
- Hora.
- Referencia.
- Entidad bancaria.
- Cuenta de destino.
- Cuenta de origen, si existe.
- Nombre del destinatario.
- Identificador de transacción.

## 7.4. Confianza

Implementar confianza por campo, no solamente por cantidad de campos encontrados.

## 7.5. Procesamiento avanzado

- Perfiles por banco.
- Preprocesamiento de imágenes.
- Rotación automática.
- Detección de imágenes borrosas.
- Extracción de tablas.
- Detección de duplicados.
- Revisión humana de campos inciertos.

## 7.6. IA

Utilizar IA como herramienta complementaria para:

- Interpretar formatos desconocidos.
- Clasificar documentos.
- Detectar inconsistencias.
- Proponer extracción de campos.

La IA no debe confirmar la recepción de dinero.

**Criterios de aceptación:**

- Precisión medida por campo.
- Dataset de pruebas representativo.
- Manejo de PDF escaneado.
- Revisión de resultados inciertos.
- Trazabilidad del proveedor y versión de OCR.

---

# FASE 8 — Fraud & Risk Intelligence

**Prioridad:** Alta  
**Objetivo:** detectar comportamientos y evidencias sospechosas sin realizar acusaciones automáticas.

## 8.1. Detección de duplicados

- Mismo comprobante.
- Mismo identificador.
- Misma referencia.
- Mismo movimiento.
- Misma imagen con transformaciones.
- Reutilización entre comercios.

## 8.2. Análisis de documentos

- Inconsistencias de importes.
- Referencias alteradas.
- Fechas incompatibles.
- Campos contradictorios.
- Señales de edición de imagen.
- Documentos incompletos.

## 8.3. Análisis de operaciones

- Múltiples intentos.
- Patrones de pago anormales.
- Reutilización de movimientos.
- Frecuencia inusual.
- Diferencias de importe.
- Comportamientos anómalos.

## 8.4. Risk Engine

Cada señal debe incluir:

- Tipo.
- Severidad.
- Evidencia.
- Fecha.
- Reglas aplicadas.
- Acción recomendada.

Estados:

- `LOW_RISK`
- `MEDIUM_RISK`
- `HIGH_RISK`
- `REQUIRES_REVIEW`

## 8.5. Gestión de alertas

- Dashboard.
- Historial.
- Asignación de revisión.
- Resolución.
- Justificación.
- Auditoría.

**Criterios de aceptación:**

- Alertas explicables.
- Falsos positivos medidos.
- No bloquear automáticamente sin reglas explícitas.
- Datos sensibles protegidos.

---

# FASE 9 — Multi-Channel Payment Intake

**Prioridad:** Alta  
**Objetivo:** permitir que los pagos y comprobantes ingresen por distintos canales.

## 9.1. Canales

- Portal web.
- API REST.
- Telegram.
- WhatsApp Business Cloud API.
- Widget embebible.
- E-commerce.
- Integraciones externas.

## 9.2. Ingesta unificada

Todos los canales deben utilizar el mismo flujo:

```text
Channel
   |
   v
Payment Intake
   |
   v
Validation
   |
   v
Document Processing
   |
   v
Verification
   |
   v
Reconciliation
```

## 9.3. Funcionalidades

- Recepción de archivos.
- Recepción de mensajes.
- Asociación a órdenes.
- Identificación de clientes.
- Detección de duplicados.
- Seguimiento de procesamiento.
- Notificaciones.

## 9.4. WhatsApp

Integrar mediante la API oficial de WhatsApp Business.

No depender de automatizaciones no oficiales.

**Criterios de aceptación:**

- Canales independientes.
- Flujo de procesamiento unificado.
- Idempotencia.
- Registro del origen.
- Gestión de errores.

---

# FASE 10 — Merchant Intelligence Dashboard

**Prioridad:** Alta  
**Objetivo:** ofrecer a los comercios una visión integral de sus pagos y operaciones.

## 10.1. Dashboard principal

Mostrar:

- Pagos recibidos.
- Pagos verificados.
- Pagos pendientes.
- Pagos rechazados.
- Pagos ambiguos.
- Pagos en revisión.
- Total conciliado.
- Tiempo medio de verificación.
- Porcentaje de automatización.

## 10.2. Analítica

- Histórico diario.
- Histórico mensual.
- Evolución de pagos.
- Volumen por cuenta.
- Volumen por canal.
- Tasa de coincidencia.
- Tasa de revisión manual.
- Movimientos sin comprobante.
- Pagos sin movimiento.
- Duplicados detectados.

## 10.3. Reportes

- CSV.
- XLSX.
- PDF.
- Reportes programados.
- Filtros.
- Exportación por período.
- Exportación por comercio.
- Exportación por cuenta.

## 10.4. Panel operativo

- Sincronización bancaria.
- Errores.
- Colas.
- Jobs pendientes.
- Alertas.
- Estado de integraciones.

**Criterios de aceptación:**

- Datos consistentes con el backend.
- Filtros por tenant.
- Exportaciones auditables.
- Métricas documentadas.

---

# FASE 11 — Developer Platform

**Prioridad:** Alta  
**Objetivo:** permitir que terceros integren Ossu en sus propios sistemas.

## 11.1. API pública

Diseñar API REST versionada.

Base:

```text
/api/v1/
```

Endpoints iniciales:

```text
POST   /payment-orders
GET    /payment-orders
GET    /payment-orders/:id
PATCH  /payment-orders/:id

POST   /payments
GET    /payments
GET    /payments/:id

POST   /payments/:id/documents
GET    /payments/:id/verification

GET    /movements
GET    /bank-accounts

POST   /webhooks
GET    /webhooks
```

## 11.2. API Keys

- Keys por organización.
- Permisos por scopes.
- Rotación.
- Revocación.
- Fecha de expiración.
- Registro de uso.
- Rate limiting.

## 11.3. Webhooks

Eventos:

```text
payment.received
payment.processing
payment.pending
payment.verified
payment.rejected
payment.ambiguous
payment.manual_review
payment.failed

payment_order.created
payment_order.expired
payment_order.completed

bank_account.connected
bank_account.disconnected
bank_sync.completed
bank_sync.failed
```

Implementar:

- Firmas HMAC.
- Reintentos.
- Idempotencia.
- Delivery logs.
- Secret rotation.
- Gestión de suscripciones.

## 11.4. SDK

Desarrollar progresivamente:

- TypeScript.
- Python.
- PHP.

## 11.5. Sandbox

- Datos ficticios.
- Cuentas simuladas.
- Movimientos de prueba.
- Comprobantes de ejemplo.
- Webhooks de prueba.
- API Keys sandbox.

**Criterios de aceptación:**

- OpenAPI actualizado.
- API documentada.
- Webhooks verificables.
- Sandbox funcional.
- SDK con ejemplos y pruebas.

---

# FASE 12 — E-commerce & Business Integrations

**Prioridad:** Media-Alta  
**Objetivo:** conectar Ossu con las herramientas utilizadas por los comercios.

## 12.1. Integraciones

Evaluar:

- WooCommerce.
- Shopify.
- Tiendas personalizadas.
- Sistemas ERP.
- Sistemas contables.
- Sistemas POS.
- CRM.
- Plataformas de gestión comercial.

## 12.2. Funcionalidades

- Crear órdenes desde plataformas externas.
- Recibir referencias.
- Asociar clientes.
- Confirmar pagos.
- Actualizar estados.
- Enviar notificaciones.
- Sincronizar información.

## 12.3. Integración desacoplada

Cada integración debe funcionar mediante adaptadores independientes.

**Criterios de aceptación:**

- Integraciones aisladas.
- Credenciales protegidas.
- Reintentos.
- Logs.
- Webhooks.
- Documentación.

---

# FASE 13 — Billing & SaaS Platform

**Prioridad:** Media-Alta  
**Objetivo:** preparar Ossu para ofrecerse como plataforma SaaS.

## 13.1. Planes

Evaluar:

- Free / Sandbox.
- Starter.
- Growth.
- Business.
- Enterprise.

## 13.2. Límites

- Número de comercios.
- Cuentas bancarias.
- Verificaciones.
- Almacenamiento.
- Retención.
- Usuarios.
- API requests.
- Webhooks.

## 13.3. Administración

- Suscripciones.
- Facturación.
- Historial.
- Renovaciones.
- Cambios de plan.
- Cancelaciones.
- Consumo.
- Límites.

No implementar cobros automáticos hasta definir el modelo comercial y las condiciones legales aplicables.

---

# FASE 14 — One Common Integration

**Prioridad:** Media  
**Objetivo:** integrar Ossu con el ecosistema OC mediante interfaces controladas.

## 14.1. Catálogo institucional

Presentar:

**Ossu — A One Common Foundation Product**

Mantener:

- Identidad independiente.
- Sitio propio.
- Repositorio propio.
- Documentación propia.
- Roadmap propio.
- Ciclo de desarrollo propio.

## 14.2. Connector

Integrar con Connector mediante APIs, eventos y permisos explícitos.

Casos de uso:

- Sincronización de información autorizada.
- Envío de eventos de pagos.
- Integración con sistemas empresariales.
- Conexión con sistemas contables.

Connector no debe acceder directamente a credenciales bancarias ni a la base de datos interna de Ossu.

## 14.3. Nura Intelligence

Posibles integraciones:

- Análisis de volumen.
- Tendencias.
- Tiempo de conciliación.
- Rendimiento operativo.
- Métricas agregadas.
- Reportes empresariales.

Solo compartir datos autorizados y necesarios.

No enviar comprobantes originales ni datos financieros identificables por defecto.

## 14.4. One Common Identity

Evaluar integración OIDC para identidad institucional.

Mantener permisos y roles propios de Ossu.

## 14.5. Eventos OC

Definir contratos de eventos independientes del proveedor de mensajería.

Ejemplos:

```text
ossu.payment.verified
ossu.payment.rejected
ossu.payment.pending
ossu.reconciliation.completed
ossu.bank_connection.status_changed
```

**Criterios de aceptación:**

- Integración documentada.
- Permisos explícitos.
- Datos minimizados.
- Sin dependencias obligatorias entre productos.
- Capacidad de operar independientemente.

---

# FASE 15 — Enterprise Readiness & Global Expansion

**Prioridad:** Media  
**Objetivo:** preparar Ossu para operaciones de mayor volumen y expansión internacional.

## 15.1. Seguridad

- Auditorías periódicas.
- Pruebas de penetración.
- Gestión de vulnerabilidades.
- Políticas de retención.
- Gestión de incidentes.
- Backups.
- Disaster Recovery.
- Rotación de secretos.
- Gestión de accesos.

## 15.2. Observabilidad

- Métricas.
- Logs estructurados.
- Tracing.
- Alertas.
- SLO.
- SLAs.
- Monitoreo de integraciones.
- Monitoreo de workers.

## 15.3. Escalabilidad

Evaluar extracción de módulos a servicios independientes solamente cuando existan necesidades demostrables.

Posibles candidatos:

- OCR Processing.
- Bank Synchronization.
- Reconciliation Engine.
- Notification Delivery.
- Webhook Delivery.

## 15.4. Internacionalización

- Multi-moneda.
- Timezones.
- Formatos regionales.
- Adaptadores bancarios regionales.
- Configuración fiscal según mercado.
- Localización.
- Políticas de datos por jurisdicción.

## 15.5. Cumplimiento

Evaluar requisitos según los servicios efectivamente prestados y los mercados donde se opere.

Documentar privacidad, protección de datos, tratamiento de información financiera, contratos con proveedores y condiciones de acceso bancario.

No presentar certificaciones ni cumplimiento regulatorio como alcanzados hasta contar con evidencia verificable.

---

# 6. Modelo de datos objetivo

Entidades principales:

```text
Organization
Merchant
Branch
User
Role
Permission

BankProvider
BankConnection
BankAccount
BankSync
BankMovement

Customer
PaymentOrder
Payment
PaymentDocument
PaymentVerification
VerificationEvidence
Reconciliation
ReconciliationRule

RiskSignal
RiskAssessment
ManualReview

PaymentChannel
ChannelConnection
Notification

ApiKey
Webhook
WebhookDelivery
ApiRequest

Subscription
Plan
UsageRecord

AuditLog
```

## Reglas fundamentales

- Toda entidad comercial debe tener un contexto de organización.
- Los movimientos bancarios deben conservar su identificador de origen.
- No permitir aplicar un movimiento a dos verificaciones incompatibles.
- Registrar cada cambio de estado.
- Mantener evidencia de las decisiones.
- Aplicar idempotencia a todas las entradas externas.
- No almacenar credenciales bancarias en texto plano.
- Separar datos de autenticación, operaciones y auditoría.
- Definir políticas de retención y eliminación.

---

# 7. Estrategia de pruebas

## Unitarias

- OCR.
- Matching.
- Validaciones.
- Reglas.
- Estados.
- Permisos.
- Cálculos.
- Idempotencia.

## Integración

- PostgreSQL.
- Prisma.
- Redis.
- BullMQ.
- Storage.
- Adaptadores.
- Webhooks.
- API.

## E2E

- Crear comercio.
- Conectar cuenta.
- Crear orden.
- Recibir comprobante.
- Extraer datos.
- Sincronizar movimientos.
- Verificar pago.
- Notificar resultado.
- Conciliar operación.
- Exportar reporte.

## Seguridad

- Aislamiento multi-tenant.
- Accesos no autorizados.
- Exposición de credenciales.
- Reutilización de comprobantes.
- Inyección.
- Rate limiting.
- Validación de archivos.
- Abuso de webhooks.

## Casos críticos obligatorios

1. Comprobante válido con movimiento disponible.
2. Comprobante válido con movimiento tardío.
3. Comprobante sin movimiento.
4. Dos movimientos candidatos.
5. Movimiento ya utilizado.
6. Importe diferente.
7. Referencia incompleta.
8. Pago parcial.
9. Sobrepago.
10. OCR fallido.
11. Banco desconectado.
12. Worker interrumpido.
13. Reintento duplicado.
14. Usuario de otro comercio intentando acceder.
15. Revisión manual por operador no autorizado.

---

# 8. Prioridades de desarrollo

## Prioridad P0 — Imprescindible

- Cambio de identidad.
- Estabilización.
- Seguridad.
- Motor de verificación.
- Reintentos.
- Sincronización bancaria.
- Integraciones bancarias reales.
- Multi-tenant.
- Trazabilidad.

## Prioridad P1 — Producto comercial

- Payment Orders.
- Advanced Reconciliation.
- Portal de comercios.
- OCR avanzado.
- Fraud & Risk Intelligence.
- Dashboard.

## Prioridad P2 — Plataforma

- API pública.
- Webhooks.
- SDK.
- Sandbox.
- Canales adicionales.
- Integraciones e-commerce.
- Billing.

## Prioridad P3 — Ecosistema y expansión

- Connector.
- Nura Intelligence.
- One Common Identity.
- Enterprise readiness.
- Internacionalización.

---

# 9. Entregables obligatorios

Cada fase debe producir:

1. Código funcional.
2. Tests.
3. Documentación técnica.
4. Documentación de usuario cuando aplique.
5. Migraciones de base de datos.
6. Actualización de API.
7. Evidencia de pruebas.
8. Registro de decisiones técnicas.
9. Registro de riesgos.
10. Criterios de aceptación cumplidos.

No marcar una funcionalidad como terminada únicamente porque exista un controlador, una pantalla o una documentación.

---

# 10. Definition of Done

Una fase se considera terminada cuando:

- Cumple todos sus criterios de aceptación.
- Tiene pruebas automatizadas.
- No presenta errores críticos conocidos.
- Tiene documentación actualizada.
- Se encuentra integrada con el resto del sistema.
- Sus permisos están revisados.
- Tiene observabilidad suficiente.
- Se ha validado en un entorno de pruebas.
- Cuenta con evidencia de funcionamiento.

---

# 11. Resultado final esperado

Ossu 2.0 debe convertirse en una plataforma especializada de verificación y conciliación de pagos.

Su evolución debe permitir:

- Recibir pagos y comprobantes.
- Crear órdenes de pago.
- Consultar movimientos bancarios mediante fuentes autorizadas.
- Extraer información documental.
- Conciliar operaciones.
- Detectar inconsistencias y riesgos.
- Automatizar confirmaciones.
- Gestionar múltiples comercios.
- Integrarse con plataformas externas.
- Exponer APIs y SDK.
- Analizar operaciones financieras.
- Operar como producto independiente dentro de One Common.

**Posicionamiento final:**

Ossu — Payment Verification & Reconciliation Platform.

**A One Common Foundation Product.**