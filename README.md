# Hola, soy Steven 👋

Backend developer enfocado en construir APIs REST robustas y sistemas bien estructurados. Me especializo en **Java con Spring Boot**, seguridad con JWT, integración de servicios externos y arquitecturas orientadas a dominio.

---

## 🛠️ Stack técnico

### Lenguajes
![Java](https://img.shields.io/badge/Java_17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![PL/pgSQL](https://img.shields.io/badge/PL%2FpgSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)

### Frameworks & Librerías
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![Spring Validation](https://img.shields.io/badge/Bean_Validation-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![Lombok](https://img.shields.io/badge/Lombok-A62F21?style=for-the-badge&logo=java&logoColor=white)
![Jackson](https://img.shields.io/badge/Jackson-000000?style=for-the-badge&logo=java&logoColor=white)

### Seguridad & Auth
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

### Bases de datos
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)

### Servicios externos & APIs de terceros
![SendGrid](https://img.shields.io/badge/SendGrid-1A82E2?style=for-the-badge&logo=sendgrid&logoColor=white)
![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?style=for-the-badge&logo=cloudinary&logoColor=white)
![ZXing](https://img.shields.io/badge/ZXing_QR-333333?style=for-the-badge&logo=qrcode&logoColor=white)

### Mensajería & IoT
![MQTT](https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=eclipsemosquitto&logoColor=white)
![EMQX](https://img.shields.io/badge/EMQX-00B4D8?style=for-the-badge&logo=mqtt&logoColor=white)
![Eclipse Paho](https://img.shields.io/badge/Eclipse_Paho-2C2255?style=for-the-badge&logo=eclipse&logoColor=white)

### Documentación de APIs
![Swagger](https://img.shields.io/badge/Swagger_UI-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)
![OpenAPI](https://img.shields.io/badge/OpenAPI_3-6BA539?style=for-the-badge&logo=openapiinitiative&logoColor=white)

### DevOps & Herramientas
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apache-maven&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

---

## 🚀 Proyectos destacados

### 🎬 [CinemaRepository2](https://github.com/Shtven/CinemaRepository2) — Sistema de gestión de cine
API REST completa para una plataforma de cine. Integra múltiples servicios externos: envío de emails transaccionales via SendGrid, subida y gestión de imágenes con Cloudinary, y generación de códigos QR con ZXing (probablemente para tickets digitales). Incluye imagen Docker lista para despliegue.

**Tecnologías:** `Spring Boot 3.5` · `Spring Security` · `JWT` · `PostgreSQL` · `SendGrid` · `Cloudinary` · `ZXing (QR)` · `Bean Validation` · `Docker`

**Características clave:**
- Generación de QR codes para tickets o entradas digitales
- Envío de emails transaccionales con SendGrid
- Gestión de imágenes en la nube con Cloudinary
- Autenticación JWT + Spring Security
- Validación robusta de entidades con Bean Validation

---

### 🌡️ [BackEnfriadores](https://github.com/Shtven/BackEnfriadores) — Sistema de Enfriamiento Inteligente (SEI)
Backend del sistema de monitoreo HACCP para cuartos de refrigeración industrial. Se suscribe a un broker MQTT para consumir lecturas en tiempo real, evalúa umbrales críticos, controla actuadores y persiste toda la trazabilidad de auditoría en PostgreSQL.

**Tecnologías:** `Spring Boot 4` · `Spring Security` · `JWT (jjwt 0.12)` · `Eclipse Paho (MQTT)` · `EMQX 5` · `PostgreSQL` · `JPA` · `Lombok`

**Características clave:**
- Alarmas preventiva (>3.0°C) y crítica (>4.0°C) con silenciado autorizado por rol
- Control automático de cortina, refrigeración y cierre de puerta vía MQTT
- Cola de auditoría asíncrona para trazabilidad HACCP completa
- Control de acceso por roles: `operador` y `supervisor`
- API REST documentada en `API.md`

---

### 📚 [TutoriasBackend](https://github.com/Shtven/TutoriasBackend) — Sistema de tutorías académicas
API REST para gestión de tutorías con esquema de base de datos completo (stored procedures en PL/pgSQL), documentación Swagger/OpenAPI integrada y configuración Docker lista para despliegue.

**Tecnologías:** `Spring Boot 4` · `Spring Security` · `JWT` · `PostgreSQL` · `PL/pgSQL` · `Springdoc OpenAPI` · `Docker`

**Características clave:**
- Documentación automática con Swagger UI (Springdoc 2.5)
- Stored procedures en PL/pgSQL para lógica crítica en la BD
- Schema de base de datos versionado en `/db`
- Autenticación JWT + validación de entidades

---

## 📐 Cómo estructuro mis proyectos

Arquitectura en capas consistente en todos los proyectos:

```
src/
├── config/          # Beans de Spring (CORS, Security, seeds)
├── controllers/     # Endpoints REST
├── dto/             # Request / Response DTOs
│   ├── request/
│   └── response/
├── entities/        # Entidades JPA
├── repositories/    # JpaRepository por entidad
├── services/        # Lógica de negocio
└── security/        # JWT filter + service
```

---

## 🔑 Áreas de enfoque

- **API REST** — diseño limpio de endpoints, DTOs separados, documentación OpenAPI/Swagger
- **Seguridad** — JWT stateless, Spring Security, control por roles
- **Integración de servicios** — emails (SendGrid), imágenes (Cloudinary), QR (ZXing), IoT (MQTT)
- **Persistencia** — JPA, PostgreSQL, stored procedures en PL/pgSQL
- **Containerización** — Docker en todos los proyectos principales
- **Conventional Commits** — historial semántico y legible

---

## 📫 Contacto

[![GitHub](https://img.shields.io/badge/GitHub-Shtven-181717?style=flat-square&logo=github)](https://github.com/Shtven)

---

*Código, comentarios y commits en español — porque el contexto del dominio importa.*
