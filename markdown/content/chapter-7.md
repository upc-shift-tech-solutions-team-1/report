# 7. DevOps Practices

Las prácticas DevOps de AutoService automatizan la verificación, empaquetado, despliegue y supervisión de la plataforma. Para facilitar su consulta durante la evaluación, la siguiente tabla resume los procesos vigentes por producto y la sección donde se detallan:

| Producto | Continuous Integration (`7.1`) | Continuous Delivery (`7.2`) | Continuous Deployment (`7.3`) | Monitoring (`7.4`) |
|---|---|---|---|---|
| **Backend RESTful API** (`.NET 10`) | `.github/workflows/ci.yml` (**98 pruebas** aprobadas) | `.github/workflows/release.yml` (tags `v*.*.*`, `AutoServiceAW.zip` en `v1.0.0` y `v1.0.1`) | Render Web Service con Docker (`main`, `After CI Checks Pass`) + Railway MySQL | Render Dashboard/Logs, `/health` (`Healthy`), GitHub Actions y SonarQube Cloud |
| **Frontend Web** (`Vue / Vite`) | `.github/workflows/vue-ci.yml` (dependencias, E2E y `vite build`) | N/A (despliegue directo por rama) | Integrado en plataforma web | GitHub Actions y checks de Pull Request |
| **Native Mobile Android** (`Kotlin`) | Pipeline de build y pruebas JVM/instrumentadas (ver `6.1`) | Distribución de artefactos `.apk` mediante Firebase App Distribution (ver `5.1.4`) | N/A (distribución móvil) | Registros de ejecución en CI |

---

## 7.1. Continuous Integration

La integración continua de AutoService se implementó mediante **GitHub Actions** con workflows independientes para el Backend (`Backend Continuous Integration` en `.github/workflows/ci.yml`) y el Frontend (`Vue Continuous Integration` en `.github/workflows/vue-ci.yml`). Su finalidad es restaurar dependencias, compilar y ejecutar las pruebas automatizadas ante eventos `push` y `pull_request` sobre `main`, `develop` y ramas `feature/**`.

### 7.1.1. Tools and Practices

| Herramienta o práctica | Aplicación en AutoService |
|---|---|
| **GitHub Actions** | Ejecución automatizada de workflows en runners `ubuntu-latest` |
| **.NET 10 / Node.js 22** | Entornos de compilación y ejecución para Backend y Frontend (`Vue` + `Vite`) |
| **GitFlow y Pull Requests** | Desarrollo en ramas `feature/**`, integración a `develop` y publicación en `main` tras aprobar checks |
| **Automated Testing** | Ejecución automática de suites de pruebas antes de integrar cambios |
| **Least-Privilege Permissions** | Restricción explícita de permisos en CI (`permissions: contents: read`) |

**Configuración de disparadores y permisos del Backend (`.github/workflows/ci.yml`):**

```yaml
on:
  push:
    branches: [main, develop, 'feature/**']
  pull_request:
    branches: [main, develop]

permissions:
  contents: read
```

### 7.1.2. Build & Test Suite Pipeline Components

#### Pipeline del Backend

El job `build-and-test` (**Build and Test**) se ejecuta en `ubuntu-latest` e incluye una validación de seguridad para detectar archivos no permitidos antes de compilar y probar la solución `AutoServiceAW.sln`:

| Orden | Etapa | Comando o acción | Propósito |
|---:|---|---|---|
| 1 | Checkout source code | `actions/checkout@v4` | Descargar el código fuente del commit |
| 2 | Security file validation | Verificación en workflow | Detectar archivos ajenos o no permitidos en el repositorio |
| 3 | Setup .NET 10 | `actions/setup-dotnet@v4` | Configurar el SDK de .NET 10 |
| 4 | Restore dependencies | `dotnet restore AutoServiceAW.sln` | Restaurar paquetes NuGet |
| 5 | Build solution | `dotnet build AutoServiceAW.sln --configuration Release --no-restore` | Compilar en modo Release sin repetir restauración |
| 6 | Run automated tests | `dotnet test AutoServiceAW.sln --configuration Release --no-build --verbosity normal` | Ejecutar pruebas sobre los binarios compilados |

```text
Push / Pull Request -> Checkout -> Security Check -> Setup .NET 10 -> Restore -> Build (Release) -> Test -> CI Validation
```

**Resultados vigentes del Backend en GitHub Actions:**

La ejecución más reciente de `AutoServiceAW.sln` (que incluye `AutoServiceAW.API.Tests` con pruebas unitarias, de integración, BDD y aceptación) registró **98 pruebas ejecutadas, 98 aprobadas, 0 fallidas y 0 omitidas** (estado `Success`), superando la línea base inicial de 31 pruebas e incorporando verificaciones de aislamiento entre talleres.

![Resultados de las pruebas automatizadas del Backend en GitHub Actions](../assets/images/chapter-7/chapter-7-backend-ci-automated-tests.png)

*Figura 7.1. Ejecución del pipeline Backend Continuous Integration con 98 pruebas automatizadas aprobadas en GitHub Actions.*

#### Pipeline del Frontend

El workflow **Vue Continuous Integration** (`.github/workflows/vue-ci.yml`) utiliza Node.js 22, Vue y Vite para validar la interfaz web antes de integrar cambios:

| Orden | Etapa | Comando o acción | Propósito |
|---:|---|---|---|
| 1 | Checkout repository | `actions/checkout@v4` | Obtener el código fuente del commit o Pull Request |
| 2 | Setup Node.js | `actions/setup-node@v4` | Configurar Node.js 22 y caché de dependencias |
| 3 | Install dependencies | `npm ci` | Instalar versiones exactas definidas en `package-lock.json` |
| 4 | Run E2E tests | `npm run dev & npx wait-on http://localhost:5173 && npm run test:e2e` | Levantar la app en modo desarrollo y ejecutar pruebas E2E en navegador headless |
| 5 | Build Vue app | `npx vite build` | Generar los archivos estáticos optimizados en el directorio `dist` |

```text
Push / Pull Request -> Checkout -> Setup Node.js 22 -> npm ci -> E2E Tests (wait-on + Selenium/Vitest) -> Vite Build (dist)
```

![Ejecución del pipeline de Continuous Integration del Frontend](../assets/images/chapter-7/frontend-continous-integration-success.png)

*Figura 7.2. Ejecución satisfactoria del workflow Vue Continuous Integration mediante GitHub Actions.*

---

## 7.2. Continuous Delivery

La entrega continua del Backend se automatiza mediante el workflow `Build and Release ASP.NET Core` (`.github/workflows/release.yml`), encargado de compilar, publicar y empaquetar versiones distribuibles del Backend cada vez que se crea un Git Tag bajo el esquema de Semantic Versioning (`v*.*.*`).

### 7.2.1. Tools and Practices

| Herramienta o práctica | Aplicación en AutoService |
|---|---|
| **GitHub Actions** | Automatización del empaquetado y generación de releases en `ubuntu-latest` |
| **Git Tags + Semantic Versioning** | Activación del workflow mediante etiquetas `vMAJOR.MINOR.PATCH` (`v*.*.*`) |
| **`.NET 10` y `dotnet publish`** | Compilación en modo `Release` y generación de archivos distribuibles |
| **GitHub Releases (`softprops/action-gh-release`)** | Publicación del artefacto comprimido `AutoServiceAW.zip` (con referencia fija por SHA y permiso `contents: write`) |

**Activación y permisos del workflow:**

```yaml
on:
  push:
    tags:
      - 'v*.*.*'

permissions:
  contents: write
```

**Versiones publicadas:**

| Versión | Mecanismo | Artefacto generado | Observación |
|---|---|---|---|
| `v1.0.0` | Git Tag en `main` + GitHub Actions | `AutoServiceAW.zip` | Primer release estable documentado del Backend |
| `v1.0.1` | Git Tag en `main` + GitHub Actions | `AutoServiceAW.zip` (~4.32 MB) | Versión correctiva posterior asociada a su commit específico |

![Ejecución satisfactoria del workflow de Continuous Delivery](../assets/images/chapter-7/chapter-7-continuous-delivery-workflow-success.png)

*Figura 7.3. Ejecución satisfactoria del workflow Build and Release ASP.NET Core para la versión v1.0.0.*

![GitHub Release v1.0.0 generado por el pipeline](../assets/images/chapter-7/chapter-7-continuous-delivery-github-release.png)

*Figura 7.4. Publicación del GitHub Release v1.0.0 con el artefacto AutoServiceAW.zip.*

![GitHub Release v1.0.1 del Backend de AutoService](../assets/images/chapter-7/chapter-7-backend-github-release-v1.0.1.png)

*Figura 7.5. GitHub Release v1.0.1 con el archivo AutoServiceAW.zip generado mediante GitHub Actions.*

### 7.2.2. Stages Deployment Pipeline Components

El job `release` ejecuta ocho pasos secuenciales para construir el artefacto y adjuntarlo al GitHub Release correspondiente:

| Orden | Etapa | Comando o acción | Propósito |
|---:|---|---|---|
| 1 | Checkout source code | `actions/checkout@v4` | Obtener el código asociado al tag |
| 2 | Setup .NET 10 | `actions/setup-dotnet@v4` | Configurar el SDK de .NET 10 |
| 3 | Restore dependencies | `dotnet restore AutoServiceAW.API/AutoServiceAW.API.csproj` | Restaurar paquetes NuGet del proyecto API |
| 4 | Build solution | `dotnet build AutoServiceAW.API/AutoServiceAW.API.csproj --configuration Release --no-restore` | Compilar en configuración Release |
| 5 | Publish application | `dotnet publish AutoServiceAW.API/AutoServiceAW.API.csproj --configuration Release --no-build --output publish` | Generar los binarios distribuibles en `publish` |
| 6 | Package artifact | `zip -r ../AutoServiceAW.zip .` | Comprimir los archivos publicados |
| 7 | Create GitHub Release | `softprops/action-gh-release` (`tag_name: ${{ github.ref_name }}`) | Crear el release con el nombre del tag |
| 8 | Upload artifact | `files: AutoServiceAW.zip` | Adjuntar el paquete comprimido al release |

```text
Commit en main -> Git Tag (v*.*.*) -> Checkout -> Setup .NET 10 -> Restore -> Build Release -> dotnet publish -> zip AutoServiceAW.zip -> GitHub Release
```

Este proceso automatiza la generación de entregables versionados; el despliegue directo hacia el entorno de producción se gestiona por separado mediante Render, descrito en `7.3`.

---

## 7.3. Continuous Deployment

El despliegue continuo del Backend se realiza mediante la integración de **GitHub**, **GitHub Actions** y **Render**. El Backend (`upc-shift-tech-solutions-team-1/autoservice-backend`) se ejecuta como un Web Service basado en Docker a partir de la rama `main` y el archivo `./AutoServiceAW.API/Dockerfile`.

### 7.3.1. Tools and Practices

| Herramienta o práctica | Aplicación en AutoService |
|---|---|
| **GitHub (`main`) + GitHub Actions** | Fuente de código de producción y ejecución previa de checks de CI |
| **Render (`After CI Checks Pass`)** | Plataforma PaaS que inicia el despliegue automático solo cuando los checks de CI aprueban |
| **Docker** | Contenerización multi-stage del entorno de compilación y ejecución ASP.NET Core 10 |
| **Railway (MySQL)** | Alojamiento de la base de datos relacional en producción |
| **Environment Variables** | Gestión segura de secretos y cadenas de conexión fuera del código fuente |

**Configuración de Auto-Deploy y variables de entorno en Render:**

Render tiene habilitado Auto-Deploy con la regla `After CI Checks Pass`, vinculando el despliegue a la aprobación de las **98 pruebas** del workflow de CI. La configuración sensible del entorno se administra mediante variables en Render:

- `ConnectionStrings__DefaultConnection`: cadena de conexión hacia MySQL en Railway.
- `Jwt__Secret`: clave privada para firma y validación de tokens JWT.
- `Database__ApplyMigrationsOnStartup`: control de migraciones automáticas al iniciar el contenedor.
- `ASPNETCORE_ENVIRONMENT`: definición del entorno de ejecución de ASP.NET Core.

![Configuración del servicio de producción en Render](../assets/images/chapter-7/chapter-7-continuous-deployment-render-configuration.png)

*Figura 7.6. Configuración del servicio de producción en Render utilizando la rama main y el Dockerfile del Backend.*

![Configuración de Auto-Deploy en Render](../assets/images/chapter-7/chapter-7-backend-render-auto-deploy.png)

*Figura 7.7. Configuración de Auto-Deploy en Render mediante la opción After CI Checks Pass.*

### 7.3.2. Production Deployment Pipeline Components

Render construye la imagen de producción utilizando `AutoServiceAW.API/Dockerfile` bajo un enfoque **multi-stage** que separa la compilación (`sdk:10.0`) de la imagen final de ejecución (`aspnet:10.0` con usuario sin privilegios):

```dockerfile
# Etapa 1: Construcción
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY AutoServiceAW.sln ./
COPY AutoServiceAW.API/AutoServiceAW.API.csproj ./AutoServiceAW.API/
RUN dotnet restore AutoServiceAW.API/AutoServiceAW.API.csproj
COPY . .
WORKDIR /src/AutoServiceAW.API
RUN dotnet publish AutoServiceAW.API.csproj -c Release -o /app/publish

# Etapa 2: Ejecución
FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS runtime
WORKDIR /app
COPY --from=build /app/publish .
ENV ASPNETCORE_URLS=http://+:10000
EXPOSE 10000
ENTRYPOINT ["dotnet", "AutoServiceAW.API.dll"]
```

**Flujo completo de despliegue en producción:**

```text
PR hacia develop -> Integración en main -> GitHub Actions CI (98 pruebas) -> CI Checks Pass -> Render Auto-Deploy -> Docker Build & Publish -> ASP.NET Core Runtime (:10000) -> Conexión Railway MySQL
```

**Endpoints verificados del servicio desplegado (commit `d621a48`, estado `Live`):**

| Recurso | URL verificada |
|---|---|
| **Servicio base** | `https://autoservice-backend-cnbd.onrender.com` |
| **API REST** | `https://autoservice-backend-cnbd.onrender.com/api/v1` |
| **Swagger / OpenAPI** | `https://autoservice-backend-cnbd.onrender.com/swagger/index.html` |
| **Health Check** | `https://autoservice-backend-cnbd.onrender.com/health` (respuesta: `Healthy`) |

---

## 7.4. Continuous Monitoring

El monitoreo del proyecto se apoya en las herramientas integradas de **Render**, **GitHub Actions**, **SonarQube Cloud** y el endpoint `/health` de la RESTful API para verificar disponibilidad, estado de despliegues, calidad de código y registros de ejecución.

### 7.4.1. Tools and Practices

| Herramienta o práctica | Función en AutoService |
|---|---|
| **Render Dashboard & Metrics** | Consulta del estado `Live` del servicio, historial de deployments y uso de recursos |
| **Render Logs** | Revisión de mensajes de inicio, solicitudes y errores en tiempo de ejecución |
| **Endpoint `/health`** | Comprobación directa de disponibilidad de la API (`Healthy`) sin ejecutar flujos de negocio |
| **GitHub Actions & Checks** | Supervisión del resultado (`Success` / `Failure`) de compilación y las 98 pruebas en `main` |
| **SonarQube Cloud** | Seguimiento del Quality Gate (`Passed`, cobertura del código nuevo de 91.07 %; detalle en `6.2.1.2`) |

![Comprobación del estado del Backend de AutoService](../assets/images/chapter-7/chapter-7-backend-health-check.png)

*Figura 7.8. Verificación del endpoint /health del Backend desplegado en Render, con respuesta Healthy.*

La respuesta `Healthy` confirma la disponibilidad del proceso web durante la comprobación realizada, aunque no sustituye las pruebas funcionales ni garantiza por sí sola el estado de dependencias externas.

### 7.4.2. Monitoring Pipeline Components

Las fuentes de supervisión se articulan desde el repositorio hasta el entorno en producción:

```text
Cambios en repositorio -> GitHub Actions (CI) -> SonarQube Cloud (Quality Gate) -> Render Auto-Deploy -> Backend Live
                                                                                                           |
                                                                                   +-----------------------+-----------------------+
                                                                                   v                                               v
                                                                              Render Logs                                  Endpoint /health
```

**Comprobación puntual del entorno de producción:**

1. Verificación del workflow `Backend Continuous Integration` en estado `Success` (98/98 pruebas en `main`).
2. Confirmación del deployment activo (`Live`) en Render para el commit `d621a48`.
3. Consulta del endpoint `/health` con respuesta `Healthy`.
4. Revisión de registros en Render Logs y comprobación de solicitudes `200 OK` desde el Frontend hacia autenticación, vehículos, clientes, tareas y órdenes.

Estas comprobaciones corresponden a verificaciones puntuales en las plataformas utilizadas; no se ha implementado un agente externo de monitoreo continuo periódico.

### 7.4.3. Alerting Pipeline Components

La detección de fallos se realiza a partir de los indicadores de estado nativos de cada plataforma:

| Evento observado | Plataforma | Indicador de fallo |
|---|---|---|
| Error de compilación o pruebas fallidas | GitHub Actions | Estado `Failure` en el job `build-and-test` y detalle en logs del commit/PR |
| Incumplimiento de reglas de calidad o cobertura | SonarQube Cloud | Quality Gate en estado `Failed` |
| Fallo en construcción o arranque del contenedor | Render | Evento de deployment fallido o errores en Render Logs |
| Caída o indisponibilidad de la API | Endpoint `/health` | Error de conexión o respuesta distinta de `Healthy` |

No se ha configurado un sistema independiente de alertas automáticas basado en umbrales, sondeos programados ni escalamiento de incidentes.

### 7.4.4. Notification Pipeline Components

La visibilidad sobre el estado de integración, calidad y despliegue se consulta directamente en los paneles de control de las herramientas utilizadas:

| Plataforma | Información consultada | Canal de acceso |
|---|---|---|
| **GitHub Actions y Checks** | Resultado `Success` / `Failure` y traza paso a paso de cada etapa | Pestaña Actions e interfaz de Pull Requests en GitHub |
| **SonarQube Cloud** | Estado del Quality Gate e indicadores de cobertura, confiabilidad y seguridad | Dashboard del proyecto en SonarQube Cloud |
| **Render** | Estado `Live` / error de deployment y mensajes de consola del contenedor | Dashboard y sección Logs de Render |

No se dispone de notificaciones automáticas externas hacia correo electrónico, Slack ni webhooks personalizados.
