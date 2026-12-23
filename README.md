# DonaTrack — Sistema de Gestión y Trazabilidad de Donaciones

Aplicación web desarrollada como Trabajo Práctico Anual Integrador para **Diseño de Sistemas de Información (UTN FRBA)**.

DonaTrack organiza, registra y realiza el seguimiento integral de donaciones para **UTN Solidaria**, desde el ingreso al depósito hasta la recepción por parte de una entidad beneficiaria. Incluye segmentación por categorías, asignación mediante algoritmos de *matchmaking*, planificación de rutas, seguimiento de entregas en mapa en tiempo real, notificaciones (email/SMS/WhatsApp) y un sistema de incentivos con misiones, insignias y ranking.

---

## 👨‍💻 Mi rol en el proyecto

Proyecto desarrollado de forma colaborativa en equipo, donde mi enfoque principal estuvo en:

- **Frontend y UI/UX:** Diseño visual, mejora de interfaz, responsividad, paleta de colores y soporte de modo claro/oscuro.
- **Pruebas funcionales y entorno local:** Configuración y levantamiento del entorno de desarrollo, validación de flujos de usuario por rol (donante, entidad, administrador, chofer) y detección de errores visuales y de navegación.
- **Integración y control de versiones:** Revisión del consumo de endpoints REST y trabajo colaborativo mediante Git y GitHub.

---

## 🛠️ Stack Tecnológico

- **Frontend:** HTML5, CSS3, JavaScript, Thymeleaf (SSR / BFF).
- **APIs y Datos:** APIs REST, OpenAPI / Swagger, SQL (PostgreSQL / H2), MongoDB.
- **Backend y Arquitectura (equipo):** Java 21, Spring MVC, JPA, Arquitectura Hexagonal, ActiveMQ Artemis (mensajería), JWT (RS256), Docker.
- **Herramientas:** Git, GitHub, Maven Wrapper, Visual Studio Code.

---

## 📸 Vistas del sistema

> Podés ver los bocetos y capturas anotadas de todas las pantallas en [`docs/bocetos/`](docs/bocetos/README.md).

---

## 🏗️ Arquitectura y Documentación

Cada servicio sigue **Arquitectura Hexagonal** (`domain` → `application` → `infrastructure`), desacoplando la lógica de negocio de los adaptadores externos.

| Documento | Descripción |
|---|---|
| [`docs/arquitectura.md`](docs/arquitectura.md) | Decisiones de arquitectura, servicios, mensajería y seguridad |
| [`docs/modelo-dominio.md`](docs/modelo-dominio.md) | Diagramas de clases, estados, secuencia y DER físico |
| [`docs/diagramas/`](docs/diagramas) | Casos de uso y diagramas de despliegue (PlantUML) |
| [`despliegue/README.md`](despliegue/README.md) | Guía de despliegue en la nube (VM + Docker Compose + HTTPS) |

### Estructura del repositorio

```text
├── front/                        # Cliente web (Spring MVC + Thymeleaf)
├── servicios/
│   ├── autenticacion/            # Usuarios, BCrypt, JWT RS256 + JWKS
│   ├── donaciones/               # Donantes, entidades, matchmaking, importación CSV
│   ├── logistica/                # Flota, entregas, rutas, seguimiento GPS (MongoDB)
│   ├── incentivos/               # Misiones, insignias, métricas y ranking
│   └── notificaciones/           # Envío de Email / SMS / WhatsApp
├── plataforma/                   # Contratos compartidos y soporte transversal (JWT, OpenAPI)
├── infraestructura-local/broker/ # Broker Artemis embebido para entorno local
├── docs/                         # Documentación técnica, diagramas y bocetos
└── scripts/                      # Scripts de inicio y parada en local
```

---

## 🚀 Cómo correrlo en local

**Requisito único:** JDK 21 (recomendado [Temurin 21](https://adoptium.net) con `JAVA_HOME` configurado).  
No hace falta instalar bases de datos ni brokers aparte: el entorno local utiliza Maven Wrapper, H2, MongoDB embebido y ActiveMQ Artemis incluidos.

```bash
git clone [https://github.com/LautiiZatta/DonaTrack.git](https://github.com/LautiiZatta/DonaTrack.git)
cd DonaTrack
```

**Windows (PowerShell):**

```powershell
.\scripts\iniciar.ps1
# Para detener:
.\scripts\detener.ps1
```

**Linux / macOS / Git Bash:**

```bash
./scripts/iniciar.sh
# Para detener:
./scripts/detener.sh
```

Una vez iniciado, abrí **<http://localhost:8080>** en tu navegador. *(La primera ejecución descarga dependencias y puede demorar 1–3 minutos).*

### Cuentas de demostración (contraseña: `Demo1234!`)

| Rol | Email | Acceso principal |
|---|---|---|
| **Administrador** | `admin@donatrack.org` | Gestión de donaciones, asignaciones, rutas, estadísticas e importación CSV |
| **Donante** | `ana@donatrack.org` | Mis donaciones, seguimiento en mapa, constancias e incentivos |
| **Entidad beneficiaria** | `comedor@donatrack.org` | Carga de necesidades y confirmación de recepción con fotos |
| **Chofer** | `chofer@donatrack.org` | Rutas asignadas y simulación/reporte de ubicación GPS |

### Documentación de APIs (Swagger)

Con el entorno levantado, los endpoints REST de cada servicio se pueden explorar y probar desde Swagger UI:

- Donaciones: `http://localhost:8081/swagger-ui.html`
- Logística: `http://localhost:8082/swagger-ui.html`
- Incentivos: `http://localhost:8083/swagger-ui.html`
- Notificaciones: `http://localhost:8084/swagger-ui.html`
- Autenticación: `http://localhost:8085/swagger-ui.html`

---

## ✅ Tests

El proyecto cuenta con una suite de **682 tests** (dominio, casos de uso, integración HTTP + JPA + seguridad y accesibilidad):

```bash
./mvnw test
```