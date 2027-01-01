# Jesús Alejandro Hernández Segovia

**Tech Lead | Python · Java · React | Microservicios, AWS e IA** · Estado de México, México

[LinkedIn](https://www.linkedin.com/in/alejandro-hernandez-9a5106124/)

Tech Lead con más de 15 años de experiencia en desarrollo de software. Hoy lidero un equipo de 5 personas que moderniza sistemas legacy hacia microservicios. Diseño los servicios, reviso código y también programo.

## Experiencia

- **Technology Lead en Teamcore** (2023 – presente): microservicios con Python, FastAPI, GraphQL y gRPC, interfaces en React y Vue.js, y soporte a una API en Java 8 y Spring Boot. Creo skills de Claude Code que agilizan el desarrollo y enseño al equipo a usarlas.
- **Technology Lead en Pabis Retail** (2015 – 2023): lideré a un equipo de 4 personas, encabecé la migración de Node.js a Java/Spring Boot y React, y estuve a cargo de la infraestructura en AWS (ECS Fargate, EC2, Lambda, RDS y S3).

El código de mi trabajo es privado. Los proyectos de abajo son personales.

## Cómo trabajo con IA

- **Spec-Driven Development:** primero escribo la especificación; después Claude Code implementa.
- **Agentes con permisos limitados:** en Control de Gastos dirijo 7 agentes (CTO, producto, diseño, backend, móvil, QA y seguridad). Un hook en Python bloquea las ediciones fuera del área de cada uno.
- **Nada se acepta sin revisar:** pruebas, reglas de arquitectura, CodeQL, SonarCloud y búsqueda de secretos en cada pull request. Yo apruebo el cambio final.

## Proyectos

### [Control de Gastos](https://github.com/ahernandez986/control-de-gastos) (en desarrollo)

App para registrar compras con tarjeta a partir de notificaciones bancarias. El login está terminado; el registro de gastos es la siguiente fase. Agentes de Claude Code escriben el código; yo defino el alcance, decido la arquitectura y apruebo cada cambio.

Qué revisar primero:

- [Decisiones de arquitectura](https://github.com/ahernandez986/control-de-gastos/tree/main/docs/adr): por qué un monolito modular y qué se dejó fuera
- [Modelo de amenazas](https://github.com/ahernandez986/control-de-gastos/blob/main/docs/threat-model.md): análisis STRIDE y riesgos aceptados
- [Cómo dirigí a los agentes](https://github.com/ahernandez986/control-de-gastos/blob/main/docs/ai-team.md): qué encontraron las revisiones y qué salió mal

`Java 25` `Spring Boot 4` `PostgreSQL` `React Native` `OAuth2/OIDC` `JWT` `Testcontainers`

### [Expo + Spring Login Template](https://github.com/ahernandez986/expo-spring-login-template)

Plantilla reutilizable con login de Google, sesiones, pruebas, CI y análisis de seguridad.

## Tecnologías

- **Backend:** Java, Spring Boot, Hibernate/JPA, Python, FastAPI, Node.js, GraphQL, gRPC
- **Frontend:** React, Vue.js, TypeScript
- **Datos y mensajería:** PostgreSQL, MySQL, MongoDB, Redis, NATS
- **Cloud y DevOps:** AWS, GCP, Docker, Jenkins, CI/CD
- **Calidad y observabilidad:** Playwright, k6, Mockito, Grafana, Datadog, Sentry
- **IA para desarrollo:** Claude Code, agentes, skills, hooks, MCP
