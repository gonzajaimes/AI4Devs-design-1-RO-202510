
# PROMPT INICIAL
- Eres un experto en producto, con experiencia en ATS (Applicant-Tracking System). ¿Qué funcionalidades básicas tiene un ATS? Descríbemelas en un listado, ordenado de mayor a menor prioridad,  usa markdown por favor.
- ¿Qué beneficios obtiene el cliente de un ATS para considerar su uso?
- es necesario hacer un diagrama lean canvas para entender el modelo de negocio para esto creame una version visual del modelo en una imagen

# PROMPT PARA DIAGRAM GPT (Casos de USo)
de acuerdo a los siguientes caso de uso ayudae a generar su diagrama UML

## 1. Crear Vacante
El reclutador registra una nueva posición dentro del sistema, incluyendo título, descripción, requisitos y otros atributos esenciales para iniciar el proceso de selección.

## 2. Aplicar a una Vacante
El candidato accede al portal, visualiza las vacantes activas y completa el formulario de aplicación adjuntando su CV, lo que crea su perfil inicial dentro del ATS.

## 3. Mover Candidato en el Pipeline
El reclutador cambia al candidato entre etapas del proceso de selección (Aplicó → Preselección → Entrevista → Oferta → Contratado/Rechazado), registrando el estado actualizado.


# Modelo de Datos
- Eres un arquitecto de software experto. Cuales son las 3 entidades de modelo de datos esenciales en nuestro sistema ATS Dame algunos campos esenciales de cada una y cómo se relacionan.
- Eres un brillante arquitecto de software. Eres capaz de diseñar, explicar y diagramar los diferentes aspectos de un sistema de software. Estoy construyendo nuestro sistema ATS. He definido las Candidato, Vacante y Postulacion, con sus campos y relaciones como me lo sugeriste Qué otras entidades del modelo de datos son importantes en un sistema ATS? Dame los campos más importantes de cada una y cómo se relacionan entre entidades. (Código diagrama mermaid)

# Diseño de Alto Nivel

- Ahora recordando que eres un brillante arquitecto de software quiero que me ayudes a diseñar la arquitectura de alto nivel de la solucion, generame una explicacion en markdown y un prompt para usar en Diagram GPT para que me genere el diagrama de alto nivel de la aplicacion.

## Prompt optimizado para Diagram GPT
Create a high-level architecture diagram for an ATS (Applicant Tracking System) with the following components:

1. **Frontend Layer**
   - Recruiter Portal (Vacancies management, Pipeline, Interviews)
   - Candidate Portal (Job listing, Application, CV upload)

2. **API Gateway**

3. **Backend Microservices**
   - Candidate Service
   - Job Opening Service
   - Application / Pipeline Service
   - Interview & Evaluation Service
   - Notification Service
   - User & Authentication Service
   - (Optional) Analytics Service

4. **Data Layer**
   - Relational Database (PostgreSQL)
   - File Storage (S3 or equivalent)
   - Cache (Redis)

5. **External Integrations**
   - Email Provider (SendGrid/Mailgun)
   - Calendar Integration (Google Calendar / Outlook)
   - Job Board APIs
   - CV Parsing API

6. **Infrastructure**
   - Docker containers
   - Kubernetes cluster
   - CI/CD pipeline

Show clear arrows of communication between layers and highlight how Frontend → API Gateway → Backend Services interact with the Database and External Providers.

Use a clean cloud-architecture style.

# DIAGRAMA C4
Necesitamos el Diagrama C4 pero en el nivel de abstraccion de componente solo hacerlo para uno solo de los componentes del sistema

## PROMPT para Diagram GPT (C4)

Create a C4 Model – Level 3 (Component Diagram) for the "Application / Pipeline Service" of an ATS system.

Include the following internal components:

- ApplicationController (REST/GraphQL API)
- ApplicationService (Domain Logic)
- ApplicationRepository (PostgreSQL CRUD)
- PipelineRules Engine (validates status transitions)
- EventPublisher (publishes domain events to Kafka/RabbitMQ)
- IntegrationClient (communicates with User Service, Interview Service, Notification Service)
- ApplicationModel (Domain Entity)

External dependencies:
- PostgreSQL Database
- Notification Service
- Interview Service
- User Service
- Event Bus (Kafka/RabbitMQ)

Show clear arrows representing interactions and data flows. Use a standard C4 component diagram layout.

