# Funcionalidades básicas de nuestro ATS
(ordenadas de mayor a menor prioridad)

## 1. Gestión del ciclo de vida de candidatos (core del ATS)
- Creación y actualización de perfiles de candidatos.
- Almacenamiento de CVs, portafolios y otros documentos.
- Definición y gestión del pipeline del proceso:
  - Aplicó → Preselección → Entrevista(s) → Oferta → Contratado / Rechazado.
- Historial de interacciones y notas internas.

## 2. Publicación y gestión de vacantes
- Crear, editar, duplicar, archivar y cerrar vacantes.
- Formularios personalizados por posición (campos requeridos, preguntas extra).
- Publicación en múltiples canales (job boards, LinkedIn, portal interno).
- Uso de plantillas de ofertas de empleo.

## 3. Captura automática de CVs
- Parsing de CV para extraer datos clave (nombre, email, skills, experiencia).
- Importación de candidatos desde:
  - Formularios web.
  - Correo electrónico.
  - Portales de empleo integrados.
- Detección y manejo de candidatos duplicados.

## 4. Filtros y búsquedas avanzadas
- Búsqueda por:
  - Palabras clave.
  - Skills.
  - Años de experiencia.
  - Ubicación.
- Filtros por:
  - Estado en el proceso.
  - Vacante asociada.
  - Fuente de reclutamiento.
- Etiquetas (tags) para agrupar y segmentar candidatos.

## 5. Gestión y programación de entrevistas
- Agendamiento de entrevistas (sincronización con Google Calendar / Outlook).
- Definición de tipos de entrevistas:
  - Telefónica.
  - Virtual.
  - Presencial.
  - Técnica.
- Envío de invitaciones y recordatorios.
- Registro de feedback de entrevistadores (scorecards o formularios de evaluación).

## 6. Comunicación automatizada con candidatos
- Envío de correos automáticos según etapa del proceso:
  - Confirmación de recepción de CV.
  - Invitación a entrevista.
  - Rechazo.
  - Oferta.
- Plantillas de correo personalizables.
- Envío de mensajes masivos sgm

# Beneficios que obtiene un cliente al usar un ATS

## 1. Ahorro de tiempo en el proceso de selección
- Automatiza tareas repetitivas (revisión de CVs, envíos de correos, filtrado inicial).
- Centraliza toda la información del candidato en un solo lugar.
- Reduce significativamente el tiempo de contratación (time-to-hire).

## 2. Mejor calidad de contratación
- Filtrado más preciso mediante búsquedas avanzadas, palabras clave y skills.
- Scorecards y evaluaciones estructuradas que reducen la subjetividad.
- Facilita identificar candidatos más alineados con la vacante.

## 3. Organización total del proceso de reclutamiento
- Pipeline visual del estado de cada candidato.
- Historial completo de interacciones y entrevistas.
- Gestión de múltiples vacantes sin perder información.

## 4. Mejor experiencia del candidato
- Comunicación oportuna y automática.
- Proceso de aplicación más sencillo y profesional.
- Mayor claridad sobre el estado de su postulación.
- Mejora la marca empleadora (Employer Branding).

## 5. Comunicación eficiente dentro del equipo de reclutamiento
- Comentarios internos centralizados por candidato.
- Asignación de responsables por vacante o etapa.
- Agendamiento y recordatorios automáticos de entrevistas.

## 6. Datos y métricas para tomar mejores decisiones
- Reportes sobre fuentes más efectivas.
- Funnels de conversión para identificar cuellos de botella.
- Métricas clave como:
  - Time to Hire
  - Time to Fill
  - Cost per Hire
- Permite optimizar estrategias de reclutamiento.

## 7. Reducción de errores humanos
- Menos riesgo de perder CVs o información importante.
- Detección automática de duplicados.
- Plantillas estandarizadas para correos y evaluaciones.

## 8. Ahorro en costos operativos
- Menos horas invertidas en administración manual.
- Menor dependencia de agencias externas de reclutamiento.
- Optimización de canales de adquisición de candidatos.

## 9. Cumplimiento normativo y seguridad
- Manejo adecuado de datos personales (GDPR, Habeas Data).
- Control de acceso por roles.
- Mayor trazabilidad y registros de auditoría.

## 10. Escalabilidad del proceso de reclutamiento
- Permite manejar cientos o miles de aplicaciones sin caos.
- Ideal para empresas en crecimiento que requieren estructura.

# Diagrama Lean Canvas 
- Adjunto PDF

# Casos de Uso Principales del Sistema ATS (Funcionalidad Básica) (Ver casos_de_uso.png adjunto)

A continuación se listan y describen brevemente los **casos de uso esenciales** para un sistema ATS funcional.

---

## 1. Crear Vacante 
El reclutador registra una nueva posición dentro del sistema, incluyendo título, descripción, requisitos y otros atributos esenciales para iniciar el proceso de selección.

## 2. Aplicar a una Vacante
El candidato accede al portal, visualiza las vacantes activas y completa el formulario de aplicación adjuntando su CV, lo que crea su perfil inicial dentro del ATS.

## 3. Mover Candidato en el Pipeline
El reclutador cambia al candidato entre etapas del proceso de selección (Aplicó → Preselección → Entrevista → Oferta → Contratado/Rechazado), registrando el estado actualizado.

# Modelo de Datos
erDiagram

    CANDIDATE ||--o{ APPLICATION : aplica
    JOBOPENING ||--o{ APPLICATION : recibe

    APPLICATION ||--o{ INTERVIEW : genera
    INTERVIEW ||--o{ EVALUATION : evalua

    CANDIDATE ||--o{ DOCUMENT : posee
    APPLICATION ||--o{ NOTIFICATION : notifica

    USER ||--o{ JOBOPENING : crea
    USER ||--o{ EVALUATION : realiza
    USER ||--o{ INTERVIEW : participa

    CANDIDATE {
        int id
        string nombre
        string email
        string telefono
        string cv_url
        string experiencia
        date fecha_registro
    }

    JOBOPENING {
        int id
        string titulo
        string descripcion
        string requisitos
        string ubicacion
        string estado
        int creada_por
    }

    APPLICATION {
        int id
        int candidato_id
        int vacante_id
        string estado_pipeline
        date fecha_aplicacion
        string notas
    }

    INTERVIEW {
        int id
        int postulacion_id
        int entrevistador_id
        date fecha
        string modo
        string estado
    }

    EVALUATION {
        int id
        int interview_id
        int evaluador_id
        int calificacion
        string fortalezas
        string debilidades
        string recomendacion
    }

    DOCUMENT {
        int id
        int candidato_id
        string nombre
        string tipo
        string url_archivo
        date fecha_subida
    }

    NOTIFICATION {
        int id
        int postulacion_id
        string tipo
        string asunto
        string contenido
        date fecha_envio
    }

    USER {
        int id
        string nombre
        string email
        string rol
        boolean activo
    }

# Arquitectura de Alto Nivel – Sistema ATS

La arquitectura propuesta sigue un enfoque modular y escalable, con separación clara de responsabilidades. El objetivo es permitir que el sistema crezca sin fricción, mantenga buen rendimiento y posibilite futuras integraciones.

---

## 1. Frontend (Web + Portal de Candidatos)
El sistema tiene dos interfaces principales:

### • Portal de Reclutadores
- Dashboard de vacantes
- Gestión del pipeline
- Programación de entrevistas
- Evaluación (scorecards)
- Administración de usuarios

### • Portal de Candidatos
- Lista de vacantes
- Formulario de aplicación
- Subida de CV
- Panel de estado opcional (track de postulación)

Ambos interactúan con el backend mediante API REST/GraphQL.

Tecnologías sugeridas: React, Next.js, Vue.js, Svelte.

---

## 2. Backend (Core del Sistema)
Expuesto mediante **API Gateway**, contiene los servicios clave del ATS:

### • Servicio de Candidatos
- CRUD de candidatos
- Documentos
- Perfil enriquecido (CV Parsing)

### • Servicio de Vacantes
- Creación y administración de vacantes
- Publicación a portales externos

### • Servicio de Postulaciones
- Gestión del pipeline
- Historial y notas
- Notificaciones automáticas

### • Servicio de Entrevistas y Evaluaciones
- Agendamiento
- Scorecards
- Retroalimentación

### • Servicio de Notificaciones
- Emails, SMS, mensajes internos
- Plantillas de comunicación
- Integración con SendGrid/Mailgun

### • Servicio de Usuarios y Autenticación
- Roles y permisos
- Gestión de sesiones
- Autenticación JWT/OAuth2

**Opcional (adicional)**  
- Servicio de Analytics (reportes, KPIs, funnels)

Tecnologías sugeridas: Node.js (NestJS), Java (Spring Boot), Python (FastAPI), Go.

---

## 3. Data Layer
Base de datos transaccional principal:

### • Base de datos relacional (PostgreSQL o MySQL)
- Tablas para Candidato, Vacante, Postulación, Usuario, Entrevista, Evaluaciones, Notificaciones, Documentos.

### • Almacenamiento de archivos
- CVs, certificados y documentos se almacenan en S3, GCP Storage o Azure Blob.

### • Cache (Redis)
- Optimiza búsquedas y consultas repetitivas.

### • Bus de eventos (opcional)
- RabbitMQ / Kafka para procesamiento asíncrono (envío de emails, parsing de CV).

---

## 4. Servicios Externos Integrados
- APIs de correo (SendGrid, Mailgun)
- Calendarios (Google Calendar / Outlook)
- Job boards (LinkedIn, Indeed API si se habilita)
- Servicios de CV Parsing (affinda, sovren, etc.)

---

## 5. Seguridad y Observabilidad
- Autenticación y autorización con JWT o OAuth2.
- Logs centralizados (ELK Stack, Datadog, CloudWatch).
- Monitoreo (Prometheus + Grafana).
- Rate limiting y validación de entradas.
- CORS y HTTPS obligatorio.

---

## 6. Infraestructura / DevOps
- Despliegue en contenedores Docker.
- Orquestación con Kubernetes o ECS.
- CD/CI en GitHub Actions, GitLab CI o CircleCI.

---
# C4 – Component Diagram: Application / Pipeline Service

El *Application / Pipeline Service* es el componente encargado de gestionar el ciclo de vida completo de una postulación dentro del ATS. Su función es coordinar el movimiento del candidato a través del pipeline, relacionarlo con entrevistas, evaluaciones y disparar notificaciones.

---

## Principales responsabilidades del componente
- Crear una postulación
- Cambiar estado del pipeline (screening, entrevista, oferta, etc.)
- Registrar notas internas
- Exponer endpoints para el frontend reclutador
- Publicar eventos (ej. "Candidato movido a entrevista")
- Relacionarse con Entrevistas, Evaluaciones y Notificaciones

---

## Componentes internos

### 1. ApplicationController  
- Expone API REST/GraphQL  
- Validación de entradas  
- Comunicaciones con otros servicios (User, Notifications, Interviews)

### 2. ApplicationService (Dominio)  
- Contiene la lógica del negocio:  
  - validar transiciones del pipeline  
  - aplicar reglas de negocio  
  - disparar eventos internos  
- Orquesta las operaciones entre repositorios e integra a otros servicios

### 3. ApplicationRepository  
- CRUD de postulaciones  
- Consultas con filtros (por etapa, por vacante, por candidato)  
- Se comunica con la BD relacional

### 4. PipelineRules Engine  
- Define reglas permitidas de transición  
- Evita estados inválidos (ej. pasar de “rechazado” a “contratado”)  
- Permite customizaciones por empresa

### 5. EventPublisher  
- Publica eventos hacia:  
  - Notification Service  
  - Interview Service  
  - Analytics Service  
- Útil para integraciones asíncronas por RabbitMQ/Kafka

### 6. IntegrationClient  
- Cliente para consumir otros servicios:  
  - User Service (para identificar entrevistadores)  
  - Interview Service (para generar entrevistas)  
  - Notification Service (para avisar al candidato)

### 7. ApplicationModel  
- Entidad raíz de dominio  
- Incluye: estado actual, historial de cambios, notas, timestamps

---

## Dependencias externas
- Database (PostgreSQL)
- Notification Service
- Interview Service
- User Service
- Event Bus (Kafka/RabbitMQ)

## Diagrama C4 Application pipeline service (mermaid)

  flowchart TB

    subgraph ApplicationService["Application / Pipeline Service"]
        
        Controller["ApplicationController\n(REST/GraphQL API)"]

        ServiceLogic["ApplicationService\n(Domain Logic)"]

        Repo["ApplicationRepository\n(PostgreSQL CRUD)"]

        PipelineRules["PipelineRules Engine\n(Transition Validator)"]

        EventPub["EventPublisher\n(Kafka/RabbitMQ)"]

        Integration["IntegrationClient\n(User, Interview, Notification)"]

        Model["ApplicationModel\n(Domain Entity)"]

        Controller --> ServiceLogic
        ServiceLogic --> Repo
        ServiceLogic --> PipelineRules
        ServiceLogic --> EventPub
        ServiceLogic --> Integration
        ServiceLogic --> Model

    end

    DB[(PostgreSQL Database)]
    Notifications[(Notification Service)]
    Interviews[(Interview Service)]
    Users[(User Service)]
    EventBus[(Event Bus\nKafka/RabbitMQ)]

    Repo --> DB
    EventPub --> EventBus
    Integration --> Notifications
    Integration --> Interviews
    Integration --> Users

