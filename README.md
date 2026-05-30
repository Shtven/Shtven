# Hola, soy Steven 👋

Backend developer enfocado en construir sistemas robustos, escalables y bien documentados. Me especializo en **Java con Spring Boot**, diseño de **APIs REST** y arquitecturas que integran múltiples tecnologías (bases de datos, mensajería, seguridad).

---

## 🛠️ Stack técnico

### Lenguajes
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![PL/pgSQL](https://img.shields.io/badge/PL%2FpgSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)

### Frameworks & Librerías
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![Lombok](https://img.shields.io/badge/Lombok-A62F21?style=for-the-badge&logo=java&logoColor=white)
![Jackson](https://img.shields.io/badge/Jackson-000000?style=for-the-badge&logo=java&logoColor=white)

### Seguridad & Auth
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![BCrypt](https://img.shields.io/badge/BCrypt-525252?style=for-the-badge&logo=lock&logoColor=white)

### Bases de datos
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![H2](https://img.shields.io/badge/H2-003545?style=for-the-badge&logo=databricks&logoColor=white)

### Mensajería & IoT
![MQTT](https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=eclipsemosquitto&logoColor=white)
![EMQX](https://img.shields.io/badge/EMQX-00B4D8?style=for-the-badge&logo=mqtt&logoColor=white)
![Eclipse Paho](https://img.shields.io/badge/Eclipse_Paho-2C2255?style=for-the-badge&logo=eclipse&logoColor=white)

### DevOps & Herramientas
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apache-maven&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

---

## 🚀 Proyectos destacados

### 🌡️ [BackEnfriadores](https://github.com/Shtven/BackEnfriadores) — Sistema de Enfriamiento Inteligente (SEI)
Backend del sistema de monitoreo HACCP para cuartos de refrigeración industrial. Se conecta a un broker MQTT para consumir lecturas en tiempo real de temperatura y presencia, evalúa umbrales críticos, activa actuadores y persiste toda la trazabilidad de auditoría.

**Tecnologías:** `Spring Boot 4` · `Spring Security` · `JWT (jjwt 0.12)` · `Eclipse Paho (MQTT)` · `EMQX 5` · `PostgreSQL` · `JPA` · `Lombok`

**Características clave:**
- Autenticación stateless con JWT (HS256) y control de roles (operador / supervisor)
- Lógica de alarmas preventiva (>3.0°C) y crítica (>4.0°C) con silenciado autorizado
- Control automático de cortina, refrigeración y cierre de puerta vía MQTT
- Cola de auditoría asíncrona para trazabilidad HACCP
- API REST completa documentada en `API.md`

---

### 🎬 [CinemaRepository2](https://github.com/Shtven/CinemaRepository2)
Aplicación backend para gestión de cine con contenedor Docker incluido.

**Tecnologías:** `Spring Boot` · `Java` · `Docker` · `Maven`

---

### 📚 [TutoriasBackend](https://github.com/Shtven/TutoriasBackend)
API REST para un sistema de tutorías académicas. Incluye esquema de base de datos completo con stored procedures en PL/pgSQL y configuración lista para despliegue con Docker.

**Tecnologías:** `Spring Boot` · `PostgreSQL` · `PL/pgSQL` · `Docker` · `Maven`

---

## 📐 Cómo estructuro mis proyectos

Sigo una arquitectura en capas clara y mantenible:

```
src/
├── config/          # Beans de Spring (CORS, Security, MQTT, seeds)
├── controllers/     # Endpoints REST
├── dto/             # Request / Response DTOs
│   ├── request/
│   └── response/
├── entities/        # Entidades JPA
├── repositories/    # JpaRepository por entidad
├── services/        # Lógica de negocio
├── security/        # JWT filter + service
├── mqtt/            # Suscriptor y publicador MQTT
└── audit/           # Auditoría asíncrona
```

---

## 🔑 Áreas de enfoque

- **Arquitectura REST** — diseño de endpoints limpios, versionados y documentados
- **Seguridad** — autenticación JWT, filtros de Spring Security, control de acceso por roles
- **Integración IoT / MQTT** — sistemas reactivos que consumen eventos en tiempo real
- **Persistencia** — modelado de bases de datos relacionales, JPA, stored procedures
- **Containerización** — imágenes Docker y configuración para entornos reproducibles
- **Conventional Commits** — historial de cambios legible y semántico

---

## 📫 Contacto

[![GitHub](https://img.shields.io/badge/GitHub-Shtven-181717?style=flat-square&logo=github)](https://github.com/Shtven)

---

*Código, comentarios y commits en español — porque el contexto del dominio importa.*
