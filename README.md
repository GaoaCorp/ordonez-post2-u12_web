# MicroInternships · Plataforma de Micropasantías

> Aplicación web construida con **Spring Boot 3.3** y **Clean Architecture**
> Universidad de Santander · Programación Web · 2026

[![CI/CD Status](https://github.com/GaoaCorp/ordonez-post2-u12_web/actions/workflows/ci.yml/badge.svg)](https://github.com/GaoaCorp/ordonez-post2-u12_web/actions/workflows/ci.yml)
[![Java](https://img.shields.io/badge/Java-17-orange.svg)](#)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3.4-brightgreen.svg)](#)
[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-gustavoordonez%2Fmicrointernships-blue.svg)](https://hub.docker.com/r/gustavoordonez/microinternships)

---

## 🎯 ¿Qué es MicroInternships?

Plataforma para conectar **estudiantes universitarios** con **publicadores** (empresas y personas)
que necesitan trabajos cortos remunerados (micropasantías). Soporta postulaciones,
pagos en escrow, calificaciones bidireccionales, chat por tarea y portafolio público.

---

## 🚀 Pipeline CI/CD

El pipeline se activa automáticamente en cada push a `main` y realiza:

1. **Compilación con Maven** y ejecución de pruebas unitarias
2. **Generación de reporte de cobertura JaCoCo** (disponible como artefacto descargable en GitHub Actions)
3. **Construcción de imagen Docker** con multi-stage build
4. **Publicación de la imagen en Docker Hub** con tags `latest` y `sha-<commit>`

### Estructura del Workflow

```
ci.yml
├── build-and-test      → Compilar + pruebas + JaCoCo
│   (needs: -)
└── docker-publish      → Build Docker + push a Docker Hub
    (needs: build-and-test, solo en push a main)
```

### GitHub Secrets Requeridos

| Secret | Valor configurado |
|--------|-------------------|
| `DOCKERHUB_USERNAME` | `gustavoordonez` |
| `DOCKERHUB_TOKEN` | Access Token de Docker Hub (Read & Write) |

**Ruta:** Repositorio → Settings → Secrets and variables → Actions

---

## 🐳 Imagen Docker

```bash
# Descargar la imagen desde Docker Hub
docker pull gustavoordonez/microinternships:latest

# Ejecutar en modo desarrollo (H2 en memoria)
docker run -p 8080:8080 \
  -e SPRING_PROFILES_ACTIVE=dev \
  gustavoordonez/microinternships:latest

# Ejecutar con Docker Compose (PostgreSQL incluido)
docker compose up -d --build
```

---

## 🛠 Ejecución Local

### Con Docker Compose (recomendado)
```bash
docker compose up -d --build
# App:     http://localhost:8080
# Health:  http://localhost:8080/actuator/health
# Swagger: http://localhost:8080/swagger-ui.html
```

### Sin Docker (desarrollo)
```bash
mvn spring-boot:run
# Perfil dev (H2 en memoria) se activa por defecto
```

---

## 📊 API REST

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/roles` | Listar roles |
| GET | `/api/roles/{id}` | Obtener rol por ID |
| POST | `/api/roles` | Crear rol |
| GET | `/api/users` | Listar usuarios |
| GET | `/api/users/{id}` | Obtener usuario por ID |
| POST | `/api/users` | Crear usuario |
| POST | `/api/auth/register` | Registro público |
| GET | `/api/notifications` | Listar notificaciones |
| GET | `/actuator/health` | Health check |

Documentación interactiva: `/swagger-ui.html`

---

## 🏛 Arquitectura — Clean / Hexagonal

```
src/main/java/co/udes/microinternships/
├── application/          ← Casos de uso
├── domain/               ← Núcleo puro (sin frameworks)
│   ├── model/            ← Modelos POJO
│   ├── port/in/          ← Interfaces de casos de uso
│   ├── port/out/         ← Interfaces de repositorios
│   └── service/          ← Implementación de casos de uso
├── infrastructure/       ← Detalles (Spring, JPA, Web)
│   ├── config/           ← Configuración
│   ├── persistence/      ← Adaptadores JPA
│   ├── security/         ← Spring Security
│   └── web/rest/         ← Controllers REST
└── shared/               ← DTOs y mappers
```
