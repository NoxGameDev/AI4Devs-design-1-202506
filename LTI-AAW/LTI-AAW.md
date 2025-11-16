# LTI Talent Acquisition Platform

## Descripción Breve

LTI ATS es una plataforma de reclutamiento inteligente y simplificada. Diseñada para empresas que necesitan contratar mejor y más rápido, sin perder semanas aprendiendo software complicado.

Tecnología avanzada con la facilidad de uso de las apps que usas todos los días.

---

## Valor Añadido

### Facilidad extrema
Interfaz intuitiva, cero curva de aprendizaje.

### IA que realmente ayuda
Encuentra automáticamente los mejores candidatos con búsqueda agéntica.

### Todo en un solo lugar
Desde publicar vacantes hasta firmar ofertas. Un solo sistema para todo tu proceso de reclutamiento.

---

## Ventajas Competitivas

-  **Ultra fácil de usar** - Diseño intuitivo que cualquiera domina en minutos
-  **Implementación rápida** - Operativo en semanas con capacitación incluida
-  **IA inteligente** - Automatiza tareas repetitivas y mejora tus decisiones
-  **Precio transparente** - Sin costos ocultos, todo incluido
-  **Soporte excepcional** - Equipo dedicado que responde en horas
-  **Escalable** - Crece contigo sin cambiar de plataforma

---

## Funciones Principales

- **Publicación Multi-Canal** - Publica en 50+ job boards con un clic
- **Screening con IA** - Identifica automáticamente los mejores candidatos
- **Pipeline Visual** - Gestiona candidatos con tablero drag-and-drop
- **Auto-Scheduling** - Agenda entrevistas sin intercambiar 20 emails
- **Colaboración en Equipo** - Feedback, chat y decisiones centralizadas
- **Analytics en Tiempo Real** - Dashboards que muestran qué funciona y qué no
- **Portal del Candidato** - Experiencia moderna que atrae mejor talento
- **Integraciones** - Conecta con tus herramientas actuales (HRIS, Slack, calendarios)

---

## Roles del Sistema

### 1. Candidato
Usuario externo que busca empleo y aplica a vacantes publicadas.

**Acciones principales:**
- Ver vacantes publicadas
- Crear perfil y subir CV
- Aplicar a vacantes
- Ver estado de sus aplicaciones
- Recibir notificaciones sobre el proceso

### 2. Reclutador
Profesional de HR que gestiona el proceso completo de reclutamiento.

**Acciones principales:**
- Crear, editar y publicar vacantes con requisitos y detalles del puesto
- Revisar aplicaciones recibidas y perfiles de candidatos
- Filtrar y buscar candidatos según criterios específicos
- Cambiar el estado de candidatos moviéndolos por el pipeline (revisión → entrevista → oferta → contratado/rechazado)
- Programar entrevistas y coordinar el proceso de selección
- Agregar notas y calificaciones sobre cada candidato
- Generar reportes y dashboard para análisis del proceso

### 3. Administrador
Usuario con permisos totales que configura y mantiene el sistema.

**Acciones principales:**
- Gestionar usuarios (crear, editar, eliminar cuentas de reclutadores)
- Asignar roles y permisos a diferentes usuarios
- Configurar el sistema: plantillas de email, flujos de aprobación, campos personalizados
- Administrar la plataforma y sus integraciones

---

## Modelo de Datos

### 1. Usuario

**Atributos:**
- `id` (UUID)
- `email` (String, único)
- `password_hash` (String)
- `nombre` (String)
- `rol` (Enum: 'administrador', 'reclutador')
- `activo` (Boolean)
- `fecha_creacion` (DateTime)

**Relaciones:**
- Crea Vacantes (1:N)
- Realiza Entrevistas (1:N)

### 2. Vacante

**Atributos:**
- `id` (UUID)
- `titulo` (String)
- `descripcion` (Text)
- `departamento` (String)
- `ubicacion` (String)
- `tipo_empleo` (Enum: 'tiempo_completo', 'medio_tiempo', 'contrato')
- `estado` (Enum: 'borrador', 'publicada', 'cerrada')
- `creador_id` (UUID)
- `fecha_creacion` (DateTime)

**Relaciones:**
- Creada por Usuario (N:1)
- Tiene Aplicaciones (1:N)
- Tiene Etapas (1:N)

### 3. Candidato

**Atributos:**
- `id` (UUID)
- `nombre` (String)
- `email` (String, único)
- `telefono` (String)
- `cv_url` (String)
- `ubicacion` (String)
- `anos_experiencia` (Integer)
- `puntuacion_ia` (Decimal, nullable)
- `fecha_creacion` (DateTime)

**Relaciones:**
- Tiene Aplicaciones (1:N)

### 4. Aplicacion

**Atributos:**
- `id` (UUID)
- `candidato_id` (UUID)
- `vacante_id` (UUID)
- `etapa_id` (UUID)
- `estado` (Enum: 'nueva', 'en_revision', 'entrevista', 'oferta', 'contratado', 'rechazado')
- `puntuacion_reclutador` (Integer, 1-5, nullable)
- `fecha_aplicacion` (DateTime)

**Relaciones:**
- Pertenece a Candidato (N:1)
- Pertenece a Vacante (N:1)
- Está en Etapa (N:1)
- Tiene Entrevistas (1:N)

### 5. EtapaPipeline

**Atributos:**
- `id` (UUID)
- `vacante_id` (UUID)
- `nombre` (String)
- `orden` (Integer)
- `tipo` (Enum: 'screening', 'entrevista_rrhh', 'entrevista_tecnica', 'oferta')

**Relaciones:**
- Pertenece a Vacante (N:1)
- Contiene Aplicaciones (1:N)

### 6. Entrevista

**Atributos:**
- `id` (UUID)
- `aplicacion_id` (UUID)
- `entrevistador_id` (UUID)
- `titulo` (String)
- `fecha_hora` (DateTime)
- `duracion_minutos` (Integer)
- `tipo` (Enum: 'telefonica', 'presencial', 'video')
- `estado` (Enum: 'programada', 'completada', 'cancelada')
- `notas` (Text, nullable)

**Relaciones:**
- Pertenece a Aplicación (N:1)
- Realizada por Usuario (N:1)

### 7. Nota

**Atributos:**
- `id` (UUID)
- `autor_id` (UUID)
- `aplicacion_id` (UUID)
- `contenido` (Text)
- `fecha_creacion` (DateTime)

**Relaciones:**
- Escrita por Usuario (N:1)
- Asociada a Aplicación (N:1)

---

## Diseño del Sistema (Alto Nivel)

### Arquitectura General

El sistema LTI ATS sigue una arquitectura de tres capas con separación clara de responsabilidades, diseñada para ser escalable, mantenible y fácil de implementar en el prototipo.

---

## 1. Capas del Sistema

### Capa de Presentación (Frontend)

**Tecnología sugerida:** React/Next.js + TailwindCSS

**Responsabilidades:**
- Interfaz de usuario intuitiva y responsiva
- Gestión de estado de la aplicación (React Context o Zustand)
- Validación de formularios en cliente
- Comunicación con Backend via REST API
- Gestión de autenticación (tokens JWT)

**Componentes principales:**
- **Dashboard:** Vista general con métricas y accesos rápidos
- **Gestión de Vacantes:** CRUD de vacantes, publicación multi-canal
- **Pipeline Visual:** Tablero Kanban drag-and-drop para gestionar candidatos
- **Perfil de Candidato:** Vista detallada con CV, notas, historial
- **Calendario de Entrevistas:** Programación y gestión de citas
- **Reportes y Analytics:** Gráficos y métricas del proceso

### Capa de Aplicación (Backend)

**Tecnología sugerida:** Node.js/Express o Python/FastAPI

**Responsabilidades:**
- Lógica de negocio del sistema
- Autenticación y autorización (JWT + RBAC)
- Validación de datos
- Orquestación de servicios
- Gestión de APIs externas

**Módulos principales:**

#### 1. Módulo de Autenticación y Usuarios
- Login/Logout
- Gestión de sesiones
- Control de roles y permisos
- Recuperación de contraseña

#### 2. Módulo de Vacantes
- CRUD de vacantes
- Publicación en job boards
- Gestión de estados
- Búsqueda y filtros

#### 3. Módulo de Candidatos
- Registro de candidatos
- Búsqueda y filtrado avanzado
- Scoring con IA
- Gestión de CVs

#### 4. Módulo de Aplicaciones
- Gestión del pipeline
- Cambio de estados
- Asignación de reclutadores
- Tracking de progreso

#### 5. Módulo de Entrevistas
- Programación automática
- Sincronización con calendarios
- Notificaciones
- Gestión de feedback

#### 6. Módulo de IA
- Análisis de CVs
- Matching candidato-vacante
- Scoring automático
- Recomendaciones

#### 7. Módulo de Reportes
- Analytics en tiempo real
- Generación de dashboards
- Métricas de reclutamiento
- Exportación de datos

### Capa de Datos (Persistencia)

**Tecnología sugerida:** PostgreSQL + Redis

**Componentes:**

#### 1. Base de Datos Relacional (PostgreSQL)
- Almacenamiento principal de datos estructurados
- Transacciones ACID
- Relaciones complejas entre entidades

#### 2. Cache (Redis)
- Sesiones de usuario
- Datos de acceso frecuente
- Cola de trabajos asíncronos

#### 3. Almacenamiento de Archivos (S3/Cloud Storage)
- CVs de candidatos
- Documentos adjuntos
- Fotos de perfil
- Archivos de exportación

---

## 2. Servicios Externos e Integraciones

### Servicios de IA

**OpenAI API / Anthropic Claude API:**
- Análisis de CVs
- Extracción de información
- Matching inteligente
- Generación de descripciones

### Servicios de Comunicación

**Email Service (SendGrid/AWS SES):**
- Notificaciones automáticas
- Invitaciones a entrevistas
- Confirmaciones de aplicación

**Calendar API (Google Calendar/Outlook):**
- Sincronización de entrevistas
- Disponibilidad de reclutadores
- Recordatorios automáticos

### Job Boards API

**LinkedIn, Indeed, Glassdoor:**
- Publicación automática
- Sincronización de aplicaciones
- Tracking de métricas

### Servicios de Autenticación

**OAuth 2.0 Providers:**
- Login con Google/LinkedIn
- SSO empresarial (opcional)

---

## 3. Flujos de Datos Principales

### Flujo 1: Publicación de Vacante

```
Reclutador → Frontend → Backend API → Base de Datos
                              ↓
                        Job Boards APIs
                              ↓
                        Confirmación → Frontend
```

### Flujo 2: Aplicación de Candidato

```
Candidato → Portal → Backend API → Análisis IA
                                      ↓
                                  Score + Extracción
                                      ↓
                              Base de Datos → Notificación Email
                                      ↓
                              Dashboard Reclutador
```

### Flujo 3: Proceso de Entrevista

```
Reclutador → Programar Entrevista → Backend
                                       ↓
                              Calendar API Sync
                                       ↓
                              Email Notificación
                                       ↓
                              Candidato + Reclutador
```

### Flujo 4: Cambio de Estado en Pipeline

```
Reclutador → Drag & Drop → Frontend → Backend API
                                          ↓
                                    Actualizar BD
                                          ↓
                                    Trigger Acciones
                                          ↓
                              (Email, Webhook, Analytics)
```

---

## 4. Seguridad

### Autenticación
- JWT tokens con refresh tokens
- Expiración de sesión configurable
- Hash de contraseñas (bcrypt)

### Autorización
- Role-Based Access Control (RBAC)
- Permisos granulares por recurso
- Validación en cada endpoint

### Protección de Datos
- HTTPS obligatorio
- Encriptación de datos sensibles
- Rate limiting en APIs
- Validación de inputs (SQL injection, XSS)
- CORS configurado correctamente

### Auditoría
- Logs de acciones críticas
- Tracking de cambios en datos sensibles
- Monitoreo de accesos sospechosos

---

## 5. Escalabilidad y Performance

### Estrategias de Optimización

**Backend:**
- Paginación en listados
- Índices en BD para queries frecuentes
- Conexión pooling a BD
- Compresión de respuestas (gzip)

**Frontend:**
- Lazy loading de componentes
- Code splitting
- Optimización de imágenes
- Cache de recursos estáticos

**Base de Datos:**
- Índices estratégicos
- Queries optimizadas
- Materialized views para reportes
- Particionamiento de tablas grandes (futuro)

**Cache:**
- Redis para datos de acceso frecuente
- Cache de respuestas API
- Session storage

---

## 6. Monitoreo y Logging

### Herramientas Sugeridas
- **Application Monitoring:** Sentry/DataDog
- **Logs Centralizados:** ELK Stack o CloudWatch
- **Uptime Monitoring:** UptimeRobot/Pingdom
- **Performance:** New Relic/Google Analytics

### Métricas Clave
- Tiempo de respuesta API
- Errores 4xx/5xx
- Uso de recursos (CPU, memoria)
- Tasa de conversión de candidatos
- Tiempo promedio de contratación

---

## 7. Deployment

### Infraestructura Sugerida
- **Frontend:** Vercel/Netlify (JAMstack)
- **Backend:** AWS EC2/ECS, Google Cloud Run, o Railway
- **Base de Datos:** AWS RDS PostgreSQL o Supabase
- **Storage:** AWS S3 o Cloudflare R2
- **Cache:** Redis Cloud o ElastiCache

### CI/CD Pipeline

```
Git Push → GitHub Actions → Tests → Build → Deploy
                                              ↓
                                    Dev → Staging → Production
```

---

## Diagrama de Arquitectura

```
┌─────────────────────────────────────────────────────────────────┐
│                         USUARIOS                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │ Administrador│  │  Reclutador  │  │  Candidato   │          │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘          │
└─────────┼──────────────────┼──────────────────┼──────────────────┘
          │                  │                  │
          └──────────────────┼──────────────────┘
                             │
          ┌──────────────────▼──────────────────┐
          │                                     │
          │    CAPA DE PRESENTACIÓN (FRONTEND)  │
          │                                     │
          │  ┌────────────┐  ┌──────────────┐  │
          │  │ Dashboard  │  │   Pipeline   │  │
          │  └────────────┘  └──────────────┘  │
          │  ┌────────────┐  ┌──────────────┐  │
          │  │  Vacantes  │  │  Candidatos  │  │
          │  └────────────┘  └──────────────┘  │
          │  ┌────────────┐  ┌──────────────┐  │
          │  │ Entrevistas│  │   Reportes   │  │
          │  └────────────┘  └──────────────┘  │
          │                                     │
          └──────────────────┬──────────────────┘
                             │
                    REST API (HTTPS/JSON)
                             │
          ┌──────────────────▼──────────────────┐
          │                                     │
          │   CAPA DE APLICACIÓN (BACKEND)      │
          │                                     │
          │  ┌────────────────────────────────┐ │
          │  │  API Gateway + Auth Middleware │ │
          │  └────────────┬───────────────────┘ │
          │               │                     │
          │  ┌────────────┴───────────────────┐ │
          │  │      Módulos de Negocio        │ │
          │  │ ┌──────────┐  ┌──────────────┐ │ │
          │  │ │ Usuarios │  │   Vacantes   │ │ │
          │  │ └──────────┘  └──────────────┘ │ │
          │  │ ┌──────────┐  ┌──────────────┐ │ │
          │  │ │Candidatos│  │ Aplicaciones │ │ │
          │  │ └──────────┘  └──────────────┘ │ │
          │  │ ┌──────────┐  ┌──────────────┐ │ │
          │  │ │Entrevistas│ │   Reportes   │ │ │
          │  │ └──────────┘  └──────────────┘ │ │
          │  │ ┌──────────┐                   │ │
          │  │ │ Motor IA │                   │ │
          │  │ └──────────┘                   │ │
          │  └────────────────────────────────┘ │
          │                                     │
          └──────────┬────────────┬─────────────┘
                     │            │
        ┌────────────▼────┐   ┌───▼──────────────┐
        │                 │   │                  │
        │  CAPA DE DATOS  │   │   INTEGRACIONES  │
        │                 │   │                  │
        │ ┌─────────────┐ │   │ ┌──────────────┐ │
        │ │ PostgreSQL  │ │   │ │   OpenAI     │ │
        │ │  (Datos)    │ │   │ │   Claude     │ │
        │ └─────────────┘ │   │ └──────────────┘ │
        │ ┌─────────────┐ │   │ ┌──────────────┐ │
        │ │   Redis     │ │   │ │   SendGrid   │ │
        │ │  (Cache)    │ │   │ │   (Email)    │ │
        │ └─────────────┘ │   │ └──────────────┘ │
        │ ┌─────────────┐ │   │ ┌──────────────┐ │
        │ │     S3      │ │   │ │   Google     │ │
        │ │  (Archivos) │ │   │ │   Calendar   │ │
        │ └─────────────┘ │   │ └──────────────┘ │
        │                 │   │ ┌──────────────┐ │
        └─────────────────┘   │ │  Job Boards  │ │
                              │ │  APIs        │ │
                              │ └──────────────┘ │
                              │                  │
                              └──────────────────┘

                    INFRAESTRUCTURA CLOUD
        ┌────────────────────────────────────────────┐
        │  CDN │ Load Balancer │ Auto-Scaling        │
        │  Monitoring │ Logging │ Backup & Recovery  │
        └────────────────────────────────────────────┘
```

---

## Resumen de Decisiones Técnicas

| Componente | Tecnología Recomendada | Justificación |
|------------|------------------------|---------------|
| Frontend | React + Next.js | Rápido desarrollo, SSR, gran ecosistema |
| Backend | Node.js/Express o FastAPI | Performance, escalable, async |
| Base de Datos | PostgreSQL | Relacional, robusto, JSONB para flexibilidad |
| Cache | Redis | Rápido, versátil, cola de trabajos |
| Storage | AWS S3 | Escalable, económico, confiable |
| IA | OpenAI/Anthropic | APIs maduras, fácil integración |
| Hosting | Vercel + AWS/GCP | Deploy rápido, escalable |

---

Este diseño permite empezar con un prototipo funcional e ir escalando según las necesidades del producto.


# Diagrama C4 - Módulo de Entrevistas
## LTI ATS Platform

---

## Nivel 1: Contexto del Sistema

### Descripción
Vista de alto nivel mostrando cómo los usuarios interactúan con el sistema LTI ATS y sus dependencias externas.

```
                    ┌─────────────┐
                    │ Reclutador  │
                    └──────┬──────┘
                           │
                           │ Programa y gestiona
                           │ entrevistas
                           │
        ┌──────────────────▼──────────────────┐
        │                                     │
        │         LTI ATS Platform            │
        │    (Sistema de Reclutamiento)       │
        │                                     │
        └──────┬────────────────────┬─────────┘
               │                    │
               │ Sincroniza         │ Envía
               │ calendario         │ notificaciones
               │                    │
    ┌──────────▼──────────┐  ┌──────▼──────────┐
    │  Google Calendar    │  │  SendGrid       │
    │  (Calendario)       │  │  (Email)        │
    └─────────────────────┘  └─────────────────┘
```

### Elementos

**Usuarios:**
- **Reclutador:** Programa, gestiona y completa entrevistas con candidatos

**Sistemas:**
- **LTI ATS Platform:** Sistema completo de reclutamiento
- **Google Calendar:** Servicio externo para sincronización de calendario
- **SendGrid:** Servicio externo para envío de notificaciones por email

---

## Nivel 2: Contenedores

### Descripción
Vista de los principales contenedores de la aplicación y cómo se comunican entre sí.

```
┌─────────────┐
│ Reclutador  │
└──────┬──────┘
       │ HTTPS
       │
┌──────▼───────────────────────────────────────────────────┐
│                    Frontend Web App                       │
│                   (React + Next.js)                       │
│                                                           │
│  ┌─────────────────────┐  ┌─────────────────────────┐   │
│  │ Calendario UI       │  │ Formulario Entrevista   │   │
│  └─────────────────────┘  └─────────────────────────┘   │
└──────┬────────────────────────────────────────────────────┘
       │ JSON/HTTPS (REST API)
       │
┌──────▼────────────────────────────────────────────────────┐
│                   Backend API Server                       │
│                 (Node.js + Express)                        │
│                                                            │
│  ┌──────────────────────────────────────────────────────┐ │
│  │            Módulo de Entrevistas                     │ │
│  │  ┌────────────┐  ┌────────────┐  ┌──────────────┐  │ │
│  │  │Controller  │  │  Service   │  │  Repository  │  │ │
│  │  └────────────┘  └────────────┘  └──────────────┘  │ │
│  └──────────────────────────────────────────────────────┘ │
└──────┬────────────────────────┬───────────────────────────┘
       │                        │
       │ SQL                    │ HTTPS
       │                        │
┌──────▼──────────┐    ┌────────▼─────────────────────────┐
│   PostgreSQL    │    │   Servicios Externos             │
│   (Base Datos)  │    │                                  │
│                 │    │  ┌──────────────┐ ┌────────────┐ │
│ ┌─────────────┐ │    │  │Google Calendar│ │ SendGrid  │ │
│ │ Entrevistas │ │    │  └──────────────┘ └────────────┘ │
│ │ Aplicaciones│ │    │                                  │
│ │ Usuarios    │ │    └──────────────────────────────────┘
│ └─────────────┘ │
└─────────────────┘
```

### Elementos

**Frontend Web App (React + Next.js):**
- Interfaz de usuario para gestionar entrevistas
- Componentes: Calendario UI, Formulario de entrevistas
- Comunicación: REST API sobre HTTPS

**Backend API Server (Node.js + Express):**
- Lógica de negocio y orquestación
- Módulo de Entrevistas con arquitectura en capas
- Maneja autenticación y autorización

**PostgreSQL Database:**
- Almacenamiento persistente de datos
- Tablas: Entrevistas, Aplicaciones, Usuarios, Candidatos

**Servicios Externos:**
- Google Calendar: Sincronización de eventos
- SendGrid: Envío de notificaciones por email

---

## Nivel 3: Componentes (Módulo de Entrevistas)

### Descripción
Vista detallada de los componentes internos del Módulo de Entrevistas.

```
┌─────────────────────────────────────────────────────────────┐
│              MÓDULO DE ENTREVISTAS (Backend)                 │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐ │
│  │                   API Layer                            │ │
│  │                                                        │ │
│  │  ┌──────────────────────────────────────────────────┐ │ │
│  │  │         InterviewController                      │ │ │
│  │  │  - POST /api/interviews                          │ │ │
│  │  │  - GET /api/interviews/:id                       │ │ │
│  │  │  - PUT /api/interviews/:id                       │ │ │
│  │  │  - DELETE /api/interviews/:id                    │ │ │
│  │  │  - GET /api/interviews/calendar                  │ │ │
│  │  │  - PATCH /api/interviews/:id/status              │ │ │
│  │  └───────────────────┬──────────────────────────────┘ │ │
│  └──────────────────────┼─────────────────────────────────┘ │
│                         │                                   │
│  ┌──────────────────────▼─────────────────────────────────┐ │
│  │                 Business Logic Layer                   │ │
│  │                                                        │ │
│  │  ┌──────────────────────────────────────────────────┐ │ │
│  │  │         InterviewService                         │ │ │
│  │  │  - createInterview()                             │ │ │
│  │  │  - updateInterview()                             │ │ │
│  │  │  - cancelInterview()                             │ │ │
│  │  │  - completeInterview()                           │ │ │
│  │  │  - getInterviewsByDateRange()                    │ │ │
│  │  │  - checkInterviewerAvailability()                │ │ │
│  │  │  - rescheduleInterview()                         │ │ │
│  │  └───────┬──────────────────┬───────────────────────┘ │ │
│  └──────────┼──────────────────┼─────────────────────────┘ │
│             │                  │                           │
│  ┌──────────▼────────┐  ┌──────▼──────────────────────┐   │
│  │                   │  │                             │   │
│  │ InterviewValidator│  │  NotificationManager        │   │
│  │  - validateDates()│  │  - sendInvitation()         │   │
│  │  - checkConflicts()│  │  - sendReminder()           │   │
│  │  - validateInput()│  │  - sendCancellation()       │   │
│  │                   │  │                             │   │
│  └───────────────────┘  └──────┬──────────────────────┘   │
│                                │                           │
│  ┌─────────────────────────────▼─────────────────────────┐ │
│  │              Integration Layer                        │ │
│  │                                                       │ │
│  │  ┌──────────────────┐     ┌──────────────────────┐  │ │
│  │  │CalendarIntegration│    │  EmailService         │  │ │
│  │  │ - syncToGoogle() │     │  - sendEmail()        │  │ │
│  │  │ - createEvent()  │     │  - useTemplate()      │  │ │
│  │  │ - updateEvent()  │     │  - sendBulk()         │  │ │
│  │  │ - deleteEvent()  │     │                       │  │ │
│  │  └──────────────────┘     └──────────────────────┘  │ │
│  └───────────────────────────────────────────────────────┘ │
│                                                            │
│  ┌─────────────────────────────────────────────────────┐  │
│  │               Data Access Layer                     │  │
│  │                                                     │  │
│  │  ┌──────────────────────────────────────────────┐  │  │
│  │  │         InterviewRepository                  │  │  │
│  │  │  - create(interview)                         │  │  │
│  │  │  - findById(id)                              │  │  │
│  │  │  - update(id, data)                          │  │  │
│  │  │  - delete(id)                                │  │  │
│  │  │  - findByApplicationId(applicationId)        │  │  │
│  │  │  - findByInterviewerId(userId, dateRange)    │  │  │
│  │  │  - findUpcoming(limit)                       │  │  │
│  │  └──────────────────┬───────────────────────────┘  │  │
│  └─────────────────────┼──────────────────────────────┘  │
└────────────────────────┼─────────────────────────────────┘
                         │
                         │ SQL Queries
                         │
                  ┌──────▼──────┐
                  │ PostgreSQL  │
                  │  Database   │
                  └─────────────┘
```

### Componentes Principales

#### 1. **InterviewController** (API Layer)
- **Responsabilidad:** Manejo de peticiones HTTP
- **Endpoints:**
  - `POST /api/interviews` - Crear nueva entrevista
  - `GET /api/interviews/:id` - Obtener detalles de entrevista
  - `PUT /api/interviews/:id` - Actualizar entrevista
  - `DELETE /api/interviews/:id` - Cancelar entrevista
  - `GET /api/interviews/calendar` - Vista de calendario
  - `PATCH /api/interviews/:id/status` - Cambiar estado

#### 2. **InterviewService** (Business Logic)
- **Responsabilidad:** Lógica de negocio principal
- **Métodos clave:**
  - `createInterview()` - Orquesta la creación completa
  - `updateInterview()` - Actualiza y notifica cambios
  - `cancelInterview()` - Cancela y notifica a participantes
  - `completeInterview()` - Marca como completada, solicita feedback
  - `rescheduleInterview()` - Reprograma y actualiza calendarios
  - `checkInterviewerAvailability()` - Verifica disponibilidad

#### 3. **InterviewValidator**
- **Responsabilidad:** Validación de datos y reglas de negocio
- **Métodos:**
  - `validateDates()` - Valida fechas futuras, horarios laborales
  - `checkConflicts()` - Detecta conflictos de horario
  - `validateInput()` - Valida formato de datos

#### 4. **NotificationManager**
- **Responsabilidad:** Gestión de notificaciones
- **Métodos:**
  - `sendInvitation()` - Envía invitación inicial
  - `sendReminder()` - Recordatorios 24h antes
  - `sendCancellation()` - Notifica cancelaciones
  - `sendReschedule()` - Notifica cambios de horario

#### 5. **CalendarIntegration**
- **Responsabilidad:** Sincronización con Google Calendar
- **Métodos:**
  - `createEvent()` - Crea evento en calendario
  - `updateEvent()` - Actualiza evento existente
  - `deleteEvent()` - Elimina evento
  - `syncToGoogle()` - Sincronización bidireccional

#### 6. **EmailService**
- **Responsabilidad:** Envío de emails vía SendGrid
- **Métodos:**
  - `sendEmail()` - Envío simple
  - `useTemplate()` - Usa plantillas predefinidas
  - `sendBulk()` - Envío masivo

#### 7. **InterviewRepository**
- **Responsabilidad:** Acceso a datos de entrevistas
- **Métodos:**
  - `create()` - Inserta nueva entrevista
  - `findById()` - Busca por ID
  - `update()` - Actualiza registro
  - `delete()` - Soft delete
  - `findByApplicationId()` - Entrevistas por aplicación
  - `findByInterviewerId()` - Entrevistas por entrevistador
  - `findUpcoming()` - Próximas entrevistas

---

## Nivel 4: Código (Detalles de Implementación)

### InterviewService - Método createInterview()

**Flujo de ejecución:**

```
1. Validar datos de entrada
   ↓
2. Verificar que la aplicación existe y está activa
   ↓
3. Verificar que el entrevistador existe y está disponible
   ↓
4. Verificar conflictos de horario
   ↓
5. Crear objeto de entrevista con ID único
   ↓
6. Guardar en base de datos
   ↓
7. Sincronizar con Google Calendar
   ↓
8. Enviar notificaciones por email
   ↓
9. Actualizar estado de la aplicación
   ↓
10. Retornar entrevista creada
```

**Pseudocódigo:**

```javascript
async createInterview(interviewData) {
  // 1. Validación
  validator.validate(interviewData)
  
  // 2. Verificar aplicación
  application = await applicationRepo.findById(interviewData.aplicacion_id)
  if (!application || application.estado === 'cerrado')
    throw Error('Aplicación no válida')
  
  // 3. Verificar entrevistador
  interviewer = await userRepo.findById(interviewData.entrevistador_id)
  if (!interviewer || !interviewer.activo)
    throw Error('Entrevistador no disponible')
  
  // 4. Verificar conflictos
  hasConflict = await validator.checkScheduleConflicts(
    interviewData.entrevistador_id,
    interviewData.fecha_hora,
    interviewData.duracion_minutos
  )
  if (hasConflict)
    throw Error('Conflicto de horario')
  
  // 5. Crear objeto
  interview = {
    id: generateUUID(),
    ...interviewData,
    estado: 'programada',
    fecha_creacion: now()
  }
  
  // 6. Guardar
  savedInterview = await interviewRepo.create(interview)
  
  // 7. Sincronizar calendario
  try {
    calendarEventId = await calendar.createEvent({
      summary: interview.titulo,
      start: interview.fecha_hora,
      duration: interview.duracion_minutos,
      attendees: [interviewer.email, candidate.email]
    })
    await interviewRepo.update(savedInterview.id, { calendar_event_id: calendarEventId })
  } catch (error) {
    log.error('Calendar sync failed', error)
    // No fallar si calendario falla
  }
  
  // 8. Notificar
  await notificationManager.sendInterviewInvitation({
    interview: savedInterview,
    candidate: candidate,
    interviewer: interviewer
  })
  
  // 9. Actualizar aplicación
  if (application.estado !== 'entrevista') {
    await applicationRepo.updateStatus(application.id, 'entrevista')
  }
  
  // 10. Retornar
  return savedInterview
}
```

### Estructura de Datos

**Entrevista (Interview):**
```javascript
{
  id: UUID,
  aplicacion_id: UUID,
  candidato_id: UUID,
  entrevistador_id: UUID,
  titulo: String,
  tipo: Enum('telefonica', 'presencial', 'video'),
  fecha_hora: DateTime,
  duracion_minutos: Integer,
  ubicacion: String (nullable),
  estado: Enum('programada', 'completada', 'cancelada'),
  notas: Text (nullable),
  calificacion: Integer (1-5, nullable),
  feedback: Text (nullable),
  calendar_event_id: String (nullable),
  fecha_creacion: DateTime,
  fecha_actualizacion: DateTime
}
```

### Query SQL - findByInterviewerId

```sql
SELECT 
  i.*,
  c.nombre as candidato_nombre,
  c.email as candidato_email,
  a.vacante_id,
  v.titulo as vacante_titulo
FROM entrevistas i
INNER JOIN aplicaciones a ON i.aplicacion_id = a.id
INNER JOIN candidatos c ON i.candidato_id = c.id
INNER JOIN vacantes v ON a.vacante_id = v.id
WHERE i.entrevistador_id = $1
  AND i.fecha_hora BETWEEN $2 AND $3
  AND i.estado != 'cancelada'
ORDER BY i.fecha_hora ASC;
```

---

## Flujos de Interacción

### Flujo 1: Crear Entrevista

```
Reclutador → Frontend (Formulario)
              ↓
          POST /api/interviews
              ↓
      InterviewController
              ↓
      InterviewService.createInterview()
              ↓
      ┌───────┴───────┐
      ↓               ↓
InterviewValidator  InterviewRepository
      ↓               ↓
  Validaciones    PostgreSQL (INSERT)
      ↓               ↓
      └───────┬───────┘
              ↓
      CalendarIntegration
              ↓
      Google Calendar API
              ↓
      NotificationManager
              ↓
      EmailService → SendGrid
              ↓
      Response → Frontend → Reclutador
```

### Flujo 2: Actualizar Estado a Completada

```
Reclutador → Frontend (Completar Entrevista)
              ↓
          PATCH /api/interviews/:id/status
              ↓
      InterviewController
              ↓
      InterviewService.completeInterview()
              ↓
      InterviewRepository.update()
              ↓
      PostgreSQL (UPDATE estado, notas, calificacion)
              ↓
      NotificationManager.sendFeedbackRequest()
              ↓
      EmailService → SendGrid
              ↓
      Response → Frontend → Reclutador
```

---

## Consideraciones de Diseño

### Principios Aplicados

1. **Separación de Responsabilidades:**
   - Cada capa tiene una responsabilidad clara
   - Controller maneja HTTP, Service maneja lógica, Repository maneja datos

2. **Inyección de Dependencias:**
   - Los componentes no crean sus dependencias
   - Facilita testing y mantenibilidad

3. **Single Responsibility:**
   - Cada clase tiene una única razón para cambiar
   - Validator solo valida, EmailService solo envía emails

4. **Error Handling:**
   - Errores se propagan desde capas inferiores
   - Controller transforma errores en respuestas HTTP apropiadas

5. **Transaccionalidad:**
   - Operaciones críticas en transacciones de BD
   - Rollback automático en caso de error

### Decisiones Técnicas

**¿Por qué Node.js?**
- Excelente para I/O asíncrono (llamadas a APIs externas)
- Gran ecosistema de librerías
- Fácil de desarrollar y desplegar

**¿Por qué PostgreSQL?**
- Soporte robusto para relaciones complejas
- JSONB para flexibilidad en campos adicionales
- Excelente performance en queries complejos

**¿Por qué separar Validator?**
- Reutilizable en diferentes contextos
- Testeable independientemente
- Reglas de negocio centralizadas

---

## Testing

### Tipos de Tests

**Unit Tests (InterviewService):**
```javascript
describe('InterviewService.createInterview', () => {
  test('should create interview successfully', async () => {
    // Mock dependencies
    // Call method
    // Assert result
  })
  
  test('should throw error if application not found', async () => {
    // Mock applicationRepo to return null
    // Expect error
  })
  
  test('should handle calendar sync failure gracefully', async () => {
    // Mock calendar to throw error
    // Assert interview still created
  })
})
```

**Integration Tests:**
```javascript
describe('Interview API', () => {
  test('POST /api/interviews should create and return interview', async () => {
    // Seed database
    // Make HTTP request
    // Assert response
    // Assert database state
  })
})
```

---

## Métricas y Monitoreo

### KPIs del Módulo

- **Tiempo promedio de programación:** < 2 minutos
- **Tasa de éxito de sincronización con calendario:** > 99%
- **Tasa de entrega de emails:** > 98%
- **Conflictos de horario detectados:** 100%

### Logs Importantes

```javascript
log.info('Interview created', { interviewId, applicationId, interviewerId })
log.warn('Calendar sync failed', { interviewId, error })
log.error('Failed to create interview', { error, interviewData })
```

---

## Evolución Futura

### Mejoras Planificadas (Post-Prototipo)

1. **Auto-scheduling con IA:**
   - Sugerir horarios óptimos basados en disponibilidad
   - Machine learning para predecir mejores momentos

2. **Integraciones adicionales:**
   - Zoom/Teams para videollamadas automáticas
   - Slack para notificaciones en tiempo real

3. **Recordatorios inteligentes:**
   - SMS 1 hora antes
   - Notificaciones push

4. **Panel de feedback:**
   - Formularios estructurados post-entrevista
   - Scoring automático de candidatos

5. **Analytics avanzado:**
   - Tasa de conversión por entrevistador
   - Tiempo promedio por etapa
   - Predicción de éxito de contratación

