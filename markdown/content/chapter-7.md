# 7. DevOps Practices

Las prácticas DevOps de AutoService automatizan la verificación, empaquetado, despliegue y supervisión de la plataforma. Para facilitar su consulta durante la evaluación, la siguiente tabla resume los procesos vigentes por producto y la sección donde se detallan:

| Producto | Continuous Integration (`7.1`) | Continuous Delivery (`7.2`) | Continuous Deployment (`7.3`) | Monitoring (`7.4`) |
|---|---|---|---|---|
| **Backend RESTful API** (`.NET 10`) | `.github/workflows/ci.yml` (**98 pruebas** aprobadas) | `.github/workflows/release.yml` (tags `v*.*.*`, `AutoServiceAW.zip` en `v1.0.0` y `v1.0.1`) | GitHub Actions → Render API → Docker (main) + Railway MySQL | Render Dashboard/Logs, `/health` (`Healthy`), GitHub Actions y SonarQube Cloud |
| **Frontend Web** (`Vue / Vite`) | `.github/workflows/vue-ci.yml` (compilación, pruebas y SonarQube Cloud) | Job `Publish`: compilación y artefacto de la ejecución | Job `Deploy to Vercel`: producción tras un `push` a `main` | Registros de GitHub Actions y resultados de SonarQube Cloud |
| **Native Mobile Android** (`Kotlin / Jetpack Compose`) | `.github/workflows/android-ci.yml` (Build, Automated Tests, SonarQube Quality Gate y Publish APK) | `.github/workflows/android-cd.yml` (generación y publicación de APK Release firmado) | Distribución manual del APK firmado; sin despliegue automático en Google Play | GitHub Actions, SonarQube Cloud, Android Lint y JaCoCo |
---

## 7.1. Continuous Integration

La integración continua de AutoService se implementó mediante **GitHub Actions** con workflows independientes para el Backend (`Backend Continuous Integration` en `.github/workflows/ci.yml`) y el Frontend (`AutoService Web CI/CD` en `.github/workflows/vue-ci.yml`). Cada workflow define sus propios eventos y ramas; la configuración web se detalla en el apartado de Frontend.

### 7.1.1. Tools and Practices

| Herramienta o práctica | Aplicación en AutoService |
|---|---|
| **GitHub Actions** | Ejecución automatizada de workflows en runners `ubuntu-latest` |
| **.NET 10 / Node.js 22** | Entornos de compilación y ejecución para Backend y Frontend (`Vue` + `Vite`) |
| **GitFlow y Pull Requests** | Desarrollo en ramas `feature/**`, integración a `develop` y publicación en `main` tras aprobar checks |
| **Automated Testing** | Ejecución automática de suites de pruebas antes de integrar cambios |
| **Least-Privilege Permissions** | Restricción explícita de permisos en CI (`permissions: contents: read`) |
| **Java 25 / Android SDK 37** | Entorno de compilación de la aplicación nativa Android. |
| **Gradle 9.7.1 / AGP 9.4.1** | Automatización de compilación, resolución de dependencias y ejecución de pruebas. |
| **JUnit y Mockito** | Ejecución de pruebas unitarias y validación de componentes mediante JVM. |
| **Android Lint** | Análisis estático de recursos, configuraciones y código Android. |
| **JaCoCo** | Generación de reportes XML y HTML de cobertura de código. |
| **SonarQube Cloud** | Evaluación automatizada de seguridad, fiabilidad, mantenibilidad, duplicación y cobertura. |
| **Gradle Dependency Verification** | Verificación de integridad de dependencias mediante 840 checksums SHA-256. |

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

El Backend de AutoService implementa un pipeline automatizado mediante GitHub Actions, definido en `.github/workflows/ci.yml`. El proceso integra cinco jobs secuenciales que verifican la compilación, las pruebas automatizadas, la calidad del código, la generación del artefacto y el despliegue de la aplicación.

La ejecución utiliza runners `ubuntu-latest` y el SDK de .NET 10. Las dependencias entre jobs se establecen mediante `needs`, de manera que una etapa requiere la finalización satisfactoria de la anterior.

| Orden | Job | Implementación | Resultado esperado |
|---:|---|---|---|
| 1 | `Build` | Validaciones de seguridad, `dotnet restore` y `dotnet build` | Solución compilada satisfactoriamente |
| 2 | `Automated Tests` | `dotnet test AutoServiceAW.sln --configuration Release` | Pruebas automatizadas aprobadas |
| 3 | `SonarQube Quality Gate` | SonarScanner, análisis estático y cobertura mediante `dotnet-coverage` | Análisis y Quality Gate aprobados |
| 4 | `Publish` | `dotnet publish` y `actions/upload-artifact@v4` | Artefacto distribuible generado |
| 5 | `Deploy to Render` | Render API, verificación del commit y comprobación HTTP | Versión desplegada y operativa |

Las etapas de compilación y pruebas se ejecutan ante los eventos configurados de `push` y `pull_request`. El análisis de SonarQube se ejecuta en las ramas de integración y en los Pull Requests internos. El despliegue a producción se restringe a los eventos `push` sobre `main`.

La ejecución #124 de GitHub Actions, correspondiente al commit `8967ba4` de `main`, registró el estado `Success`, con los cinco jobs aprobados, un artefacto publicado y una duración total de 3 minutos y 47 segundos.

La suite de pruebas automatizadas del Backend registró 98 pruebas aprobadas, sin fallos ni omisiones, incluyendo verificaciones unitarias, de integración, BDD y aceptación.

![Resultados de las pruebas automatizadas del Backend en GitHub Actions](../assets/images/chapter-7/chapter-7-backend-ci-automated-tests.png)

*Figura 7.1. Resultados de la ejecución de las pruebas automatizadas del Backend en GitHub Actions.*


![Pipeline completo de integración, calidad y despliegue del Backend](../assets/images/chapter-7/07-09-backend-cicd-complete.png)

*Figura 7.2. Pipeline automatizado del Backend de AutoService con cinco jobs ejecutados satisfactoriamente mediante GitHub Actions.*

La evidencia de pruebas unitarias, de integración y de aceptación del Backend se desarrolla en el Capítulo VI, mientras que la publicación y el despliegue se detallan en las secciones 7.2 y 7.3.


#### Pipeline del Frontend

El workflow **AutoService Web CI/CD** (`.github/workflows/vue-ci.yml`) organiza tres jobs dependientes: `Continuous Integration`, `Publish` y `Deploy to Vercel`. Se activa con `push` a `main`, `master`, `develop`, `feature/**` y `fix/**`; con `pull_request` dirigido a `main`, `master` o `develop`; y mediante ejecución manual con las opciones `preview` y `production-build-only`.

| Orden | Actividad de Continuous Integration | Implementación |
|---:|---|---|
| 1 | Preparación y seguridad | Checkout con historial, Node.js 22 y comprobación de archivos y scripts de inicio |
| 2 | Dependencias y pruebas | `npm ci` y `npm test` para las suites unitarias, de integración y BDD |
| 3 | Compilación | `npm run build` genera la aplicación con Vite |
| 4 | Pruebas E2E | `npm run test:e2e` ejecuta los recorridos del navegador contra una API simulada local |
| 5 | Análisis de calidad | SonarQube Cloud analiza los Pull Requests y los `push` a `main`; el scanner espera el Quality Gate |

Si una actividad de integración falla, los jobs dependientes no continúan. La ejecución del Pull Request #34 aprobó el Quality Gate y la ejecución #250 en `main` completó los tres jobs. En las evidencias se registraron 97 pruebas Vitest y 16 E2E aprobadas. Las pruebas E2E utilizan una API simulada y no verifican por sí solas la persistencia del Backend de producción.

![Ejecución de los tres jobs del pipeline web en main](../assets/images/chapter-7/web-ci-cd-main-250.png)

*Figura 7.3. Ejecución #250 del pipeline web en `main`, con integración, publicación y despliegue a Vercel completados.*

![Quality Gate aprobado para el Pull Request web 34](../assets/images/chapter-7/web-ci-cd-sonar-pr34.png)

*Figura 7.3a. Resultado del Quality Gate de SonarQube Cloud y comprobaciones del Pull Request web #34.*

---

#### Pipeline de la aplicación Native Mobile

La integración continua de AutoService Mobile se implementó mediante GitHub Actions, utilizando el workflow `AutoService Mobile CI`, ubicado en `.github/workflows/android-ci.yml`.

El pipeline se ejecuta automáticamente ante eventos `push` y `pull_request` sobre las ramas `develop` y `main`, permitiendo verificar la calidad del código antes y después de integrar cambios.

La aplicación utiliza Kotlin, Jetpack Compose, Java 25, Android SDK 37 y Gradle como herramienta de automatización.

**Componentes del pipeline:**

| Orden | Etapa | Comando o acción | Propósito |
|---:|---|---|---|
| 1 | Build | `./gradlew :app:assembleDebug` | Compilar la aplicación y verificar la generación del APK Debug. |
| 2 | Automated Tests | `./gradlew :app:testDebugUnitTest` | Ejecutar las pruebas automatizadas JVM y generar reportes de resultados. |
| 3 | SonarQube Quality Gate | Android Lint, JaCoCo y Gradle Sonar Scanner | Evaluar la calidad del código y comprobar el cumplimiento del Quality Gate. |
| 4 | Publish APK | `actions/upload-artifact@v4` | Publicar el APK Debug como artefacto descargable. |

**Flujo de integración continua:**

    Push / Pull Request
           |
         Build
           |
    Automated Tests
           |
    SonarQube Quality Gate
           |
       Publish APK

Como mecanismos adicionales de seguridad, se incorporó la verificación de dependencias mediante SHA-256, la restricción de comunicaciones HTTP sin cifrar y la ofuscación del código Release mediante R8.

**Resultados del pipeline en la rama feature:**

La ejecución #30 del workflow obtuvo la aprobación de las cuatro etapas del pipeline, con una duración de reejecución de 5 minutos y 25 segundos.

![Pipeline Mobile CI aprobado](../assets/images/chapter-7/Mobile_CI_30_Pipeline_Success_SonarQube.png)

*Figura. Ejecución exitosa del pipeline de integración continua de AutoService Mobile con SonarQube Cloud.*

**Validación del Pull Request:**

El Pull Request #24, correspondiente a la rama `feature/mobile-complete-ci`, obtuvo seis comprobaciones exitosas, un Quality Gate aprobado y ausencia de conflictos con la rama `develop`.

![Validación del Pull Request Mobile](../assets/images/chapter-7/Mobile_PR_24_QualityGate_AllChecks_Passed.png)

*Figura. Validación de calidad y aprobación de checks del Pull Request #24 mediante GitHub Actions y SonarQube Cloud.*

**Resultados finales en la rama main:**

Después de integrar el Pull Request #25, la ejecución #34 del pipeline confirmó el funcionamiento de las cuatro etapas sobre la rama principal, con una duración de 10 minutos y 35 segundos y tres artefactos generados.

![Pipeline Mobile CI en main](../assets/images/chapter-7/Mobile_CI_34_Main_Pipeline_Success.png)

*Figura. Ejecución exitosa del pipeline Mobile CI en la rama main, commit a861169.*

**Alcance de la cobertura de código:**

JaCoCo permite medir la cobertura obtenida mediante las pruebas JVM. Se incorporaron siete pruebas unitarias para la clase `StockAvailability`, alcanzando el 100 % de cobertura de líneas y ramas en dicha clase.

La medición excluye temporalmente los archivos `TaskPartsAvailabilityPanel.kt` y `ManagementScreen.kt`, correspondientes a interfaces Jetpack Compose. Estos archivos permanecen sujetos al análisis estático de SonarQube, quedando pendiente ampliar su cobertura mediante pruebas de interfaz.

## 7.2. Continuous Delivery

La entrega continua del Backend se automatiza mediante el workflow `Build and Release ASP.NET Core` (`.github/workflows/release.yml`), encargado de compilar, publicar y empaquetar versiones distribuibles del Backend cada vez que se crea un Git Tag bajo el esquema de Semantic Versioning (`v*.*.*`).

### 7.2.1. Tools and Practices

| Herramienta o práctica | Aplicación en AutoService |
|---|---|
| **GitHub Actions** | Automatización del empaquetado y generación de releases en `ubuntu-latest` |
| **Git Tags + Semantic Versioning** | Activación del workflow mediante etiquetas `vMAJOR.MINOR.PATCH` (`v*.*.*`) |
| **`.NET 10` y `dotnet publish`** | Compilación en modo `Release` y generación de archivos distribuibles |
| **GitHub Releases (`softprops/action-gh-release`)** | Publicación del artefacto comprimido `AutoServiceAW.zip` (con referencia fija por SHA y permiso `contents: write`) |
| **Gradle Assemble Release** | Generación automatizada del APK Release de AutoService Mobile. |
| **R8** | Optimización, reducción y ofuscación del código de la aplicación Android. |
| **GitHub Actions Secrets** | Almacenamiento seguro de las credenciales utilizadas para firmar el APK. |
| **Android Keystore** | Firma digital de los artefactos distribuibles de la aplicación. |
| **APK Signer** | Verificación de la firma digital del APK generado. |
| **GitHub Actions Artifacts** | Publicación del APK Release firmado para su descarga y distribución. |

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

*Figura 7.4. Ejecución satisfactoria del workflow Build and Release ASP.NET Core para la versión v1.0.0.*

![GitHub Release v1.0.0 generado por el pipeline](../assets/images/chapter-7/chapter-7-continuous-delivery-github-release.png)

*Figura 7.5. Publicación del GitHub Release v1.0.0 con el artefacto AutoServiceAW.zip.*


![GitHub Release v1.0.1 del Backend de AutoService](../assets/images/chapter-7/chapter-7-backend-github-release-v1.0.1.png)

*Figura 7.6. GitHub Release v1.0.1 con el archivo AutoServiceAW.zip generado mediante GitHub Actions.*

Además de la publicación versionada mediante GitHub Releases, el workflow principal incorpora el job `Publish`, ejecutado después de la aprobación del Quality Gate. Este job utiliza `dotnet publish` para generar los archivos distribuibles de la RESTful API y `actions/upload-artifact@v4` para almacenarlos como artefactos de la ejecución.

![Artefacto generado por el job Publish de GitHub Actions](../assets/images/chapter-7/07-11-backend-publish-artifact.png)

*Figura 7.7. Artefacto distribuible del Backend generado automáticamente durante la ejecución del pipeline de GitHub Actions.*


### 7.2.2. Stages Deployment Pipeline Components

#### Continuous Delivery del Frontend Web

El job `Publish` del workflow web requiere que `Continuous Integration` termine satisfactoriamente. Para ejecuciones de verificación genera la aplicación y conserva `dist` como artefacto. Para un `push` a `main` y las ejecuciones manuales seleccionadas, obtiene la configuración del proyecto, construye el artefacto de Vercel y verifica que incluya la URL de la API. El artefacto de la ejecución se conserva durante un día y se entrega al job de despliegue cuando corresponde.

| Orden | Actividad de Continuous Delivery | Implementación |
|---:|---|---|
| 1 | Preparación | Descarga el código, configura Node.js 22 e instala dependencias con `npm ci`. |
| 2 | Compilación de verificación | En `push` a ramas de trabajo y Pull Requests, ejecuta `npm run build` y guarda `dist` como artefacto. |
| 3 | Configuración para Vercel | En `push` a `main` o ejecución manual, instala Vercel CLI y obtiene la configuración del entorno correspondiente. |
| 4 | Construcción y validación | Verifica la URL de la API, ejecuta `vercel build` para el entorno seleccionado y comprueba que la URL esté incluida en el resultado. |
| 5 | Publicación del artefacto | Conserva el resultado de Vercel como artefacto de GitHub Actions durante un día. |

Las actividades de verificación y de construcción para Vercel se ejecutan según el evento; no todos los pasos de la tabla se ejecutan en una misma ejecución.

#### Continuous Delivery del Backend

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

El proceso de entrega cuenta con dos mecanismos complementarios. El workflow `release.yml` genera paquetes ZIP versionados a partir de Git Tags y los distribuye mediante GitHub Releases. Por su parte, el job `Publish` de `ci.yml` produce un artefacto asociado directamente al commit verificado por las etapas anteriores del pipeline. Este último artefacto permite conservar una salida reproducible de la compilación y vincularla con la ejecución automatizada.

---

#### Continuous Delivery de la aplicación Native Mobile

La entrega continua de AutoService Mobile se implementó mediante el workflow `AutoService Mobile CD`, ubicado en `.github/workflows/android-cd.yml`.

El pipeline se activa mediante el evento `workflow_dispatch` y restringe su ejecución a la rama `main`. Su propósito es generar una versión Release optimizada, firmada digitalmente y disponible para su distribución.

**Componentes del pipeline de entrega continua:**

| Orden | Etapa | Propósito |
|---:|---|---|
| 1 | Checkout repository | Obtener el código fuente de la rama main. |
| 2 | Set up Java and Android SDK | Configurar Java 25 y Android SDK 37. |
| 3 | Run unit tests | Verificar las pruebas automatizadas antes de generar la entrega. |
| 4 | Restore signing keystore | Recuperar temporalmente el certificado de firma desde GitHub Secrets. |
| 5 | Build signed Release APK | Compilar, optimizar, ofuscar y firmar digitalmente la aplicación. |
| 6 | Verify APK signature | Validar la firma digital mediante la herramienta APK Signer. |
| 7 | Upload signed Release APK | Publicar el APK firmado como artefacto descargable. |
| 8 | Remove temporary keystore | Eliminar el archivo temporal de firma del entorno de ejecución. |

**Flujo de entrega continua:**

    Rama main
        |
    Manual workflow dispatch
        |
    Automated Unit Tests
        |
    Restore Signing Keystore
        |
    Build Release APK + R8
        |
    Digital Signature Verification
        |
    Publish Signed Release APK

**Seguridad del proceso de firma:**

Las credenciales de firma se administran mediante GitHub Actions Secrets, dentro del entorno `mobile-release`:

- `AUTOSERVICE_KEYSTORE_BASE64`
- `AUTOSERVICE_STORE_PASSWORD`
- `AUTOSERVICE_KEY_ALIAS`
- `AUTOSERVICE_KEY_PASSWORD`

Este mecanismo evita almacenar las credenciales de firma directamente en el repositorio. El keystore temporal se elimina al finalizar la ejecución.

**Evidencia de ejecución del pipeline:**

La ejecución #2 del workflow AutoService Mobile CD completó satisfactoriamente las etapas de preparación del entorno, pruebas, compilación Release, firma digital, verificación y publicación del APK.

![Etapas aprobadas de Mobile CD](../assets/images/chapter-7/Mobile_CD_02_All_Steps_Passed.png)

*Figura. Etapas del pipeline de entrega continua de AutoService Mobile ejecutadas satisfactoriamente mediante GitHub Actions.*

**Resultados de la entrega:**

| Indicador | Resultado |
|---|---|
| Workflow | AutoService Mobile CD |
| Ejecución | #2 |
| Rama | main |
| Commit | a861169 |
| Estado | Success |
| Duración | 4 minutos y 45 segundos |
| Artefacto | autoservice-mobile-release-signed |
| Tamaño del artefacto | 1.57 MB |
| Retención | 14 días |
| Firma digital | Verificada |

![Publicación del APK Release firmado](../assets/images/chapter-7/Mobile_CD_02_Signed_Release_APK_Success.png)

*Figura. Ejecución exitosa del pipeline Mobile CD y publicación del artefacto que contiene el APK Release firmado.*

La implementación permite obtener versiones distribuibles de la aplicación Android de manera automatizada y reproducible, manteniendo los mecanismos de seguridad y calidad establecidos en el pipeline de integración continua.

## 7.3. Continuous Deployment

El despliegue continuo del Backend se realiza mediante la integración de **GitHub**, **GitHub Actions** y **Render**. El Backend (`upc-shift-tech-solutions-team-1/autoservice-backend`) se ejecuta como un Web Service basado en Docker a partir de la rama `main` y el archivo `./AutoServiceAW.API/Dockerfile`.


### 7.3.1. Tools and Practices

El despliegue continuo del Backend se realiza mediante GitHub Actions y Render. El proceso de producción se activa sobre la rama `main`, después de completar satisfactoriamente las etapas de compilación, pruebas, análisis de calidad y publicación.

| Herramienta o práctica | Aplicación en AutoService |
|---|---|
| **GitHub Actions** | Orquestación secuencial del pipeline CI/CD |
| **SonarQube Cloud** | Validación del Quality Gate antes de la publicación y el despliegue |
| **Render API** | Inicio y seguimiento automatizado del despliegue |
| **Docker** | Construcción y ejecución del contenedor ASP.NET Core 10 |
| **Railway MySQL** | Persistencia de datos del Backend |
| **GitHub Secrets** | Almacenamiento seguro de `RENDER_API_KEY` |
| **GitHub Variables** | Identificación del servicio mediante `RENDER_SERVICE_ID` |
| **Render Environment Variables** | Configuración de la aplicación y de su conexión a la base de datos |

La opción Auto-Deploy de Render se encuentra desactivada (`Off`), de modo que el inicio de los despliegues de producción se administra desde GitHub Actions.

El job `Deploy to Render` utiliza la API de Render para solicitar el despliegue del commit aprobado. Posteriormente, consulta el estado del proceso, verifica que alcance `live`, comprueba la correspondencia del identificador del commit y realiza una petición HTTP al servicio desplegado.

Las credenciales de acceso y las cadenas de conexión se administran mediante variables de entorno y secretos, sin incorporarlas al código fuente.

![Configuración del servicio del Backend en Render](../assets/images/chapter-7/chapter-7-continuous-deployment-render-configuration.png)

*Figura 7.8. Configuración del servicio Docker de AutoService en Render, vinculado a la rama main.*

![Despliegue exitoso del Backend mediante la API de Render](../assets/images/chapter-7/07-10-backend-render-deployment.png)

*Figura 7.9. Despliegue automatizado del commit 8967ba4 en Render, iniciado mediante API y registrado en estado Live.*


La configuración del entorno de ejecución del Backend contempla las siguientes variables:

- `ConnectionStrings__DefaultConnection`: configuración de conexión a MySQL en Railway.
- `Jwt__Secret`: clave de firma y validación de tokens JWT.
- `Database__ApplyMigrationsOnStartup`: control de migraciones automáticas al iniciar la aplicación.
- `ASPNETCORE_ENVIRONMENT`: identificación del entorno de ejecución de ASP.NET Core.

Los valores sensibles se administran fuera del código fuente mediante los mecanismos de configuración de Render.

### 7.3.2. Production Deployment Pipeline Components

#### Continuous Deployment del Frontend Web

Tras un `push` a `main`, el job `Deploy to Vercel` descarga el artefacto generado por `Publish` y lo despliega en producción mediante Vercel CLI. Los Pull Requests y los `push` a ramas de trabajo no ejecutan este job de producción. La ejecución manual con destino `preview` permite un despliegue de vista previa; `production-build-only` prepara el artefacto sin desplegarlo. El despliegue de `main` se observó en la ejecución #250 y la aplicación publicada se comprobó mediante el inicio de sesión en el dominio de producción.

| Orden | Actividad de Continuous Deployment | Implementación |
|---:|---|---|
| 1 | Comprobación de condiciones | El job requiere que `Publish` finalice correctamente y se ejecuta para `push` a `main` o una ejecución manual `preview`. |
| 2 | Preparación del entorno | Configura Node.js 22 e instala Vercel CLI. |
| 3 | Recuperación del artefacto | Descarga el artefacto `web-vercel-deployment` generado en `Publish`. |
| 4 | Despliegue | Ejecuta `vercel deploy --prebuilt --prod` para producción o `vercel deploy --prebuilt` para la vista previa manual. |
| 5 | Consulta del resultado | GitHub Actions registra el resultado del job y Vercel permite consultar el despliegue generado. |

Un `push` directo a `main` actualiza la rama antes de que se ejecuten las verificaciones. Si alguna falla, las etapas dependientes se detienen, pero el commit permanece en la rama.

#### Continuous Deployment del Backend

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
Integración en main
       |
       v
GitHub Actions
       |
       v
Build -> Automated Tests -> SonarQube Quality Gate
       |
       v
Publish -> Artefacto del Backend
       |
       v
Deploy to Render -> Render API
       |
       v
Docker Build -> ASP.NET Core 10
       |
       v
Backend Live -> Railway MySQL
```

La ejecución #124 corresponde al commit `8967ba4`, integrado en `main`. El mismo identificador fue registrado por Render durante el despliegue iniciado mediante API, confirmando la correspondencia entre la versión validada por GitHub Actions y la versión puesta en ejecución.


**Endpoints del servicio desplegado (commit `8967ba4`, estado `Live`):**


| Recurso | URL verificada |
|---|---|
| **Servicio base** | `https://autoservice-backend-cnbd.onrender.com` |
| **API REST** | `https://autoservice-backend-cnbd.onrender.com/api/v1` |
| **Swagger / OpenAPI** | `https://autoservice-backend-cnbd.onrender.com/swagger/index.html` |
| **Health Check** | `https://autoservice-backend-cnbd.onrender.com/health` (respuesta: `Healthy`) |

---

#### Distribución de la aplicación Native Mobile

A diferencia del Backend, la aplicación Native Mobile no requiere un servicio de alojamiento permanente para su ejecución. El pipeline de Continuous Delivery genera y publica un APK Release firmado, disponible mediante GitHub Actions Artifacts.

La distribución e instalación en dispositivos Android se realiza de manera manual. Actualmente no se ha implementado un despliegue automático mediante Google Play, por lo que el alcance implementado corresponde a Continuous Delivery.

## 7.4. Continuous Monitoring

**Frontend Web.** GitHub Actions permite consultar los estados y registros de integración, publicación y despliegue de cada ejecución. SonarQube Cloud presenta los hallazgos de calidad y el resultado del Quality Gate de los análisis ejecutados en Pull Requests y en `main`. La configuración documentada no incorpora un informe de cobertura de pruebas web en SonarQube; los resultados de las pruebas no deben confundirse con un porcentaje de cobertura. Estas herramientas permiten revisar los resultados, sin afirmar que exista una alerta automática de disponibilidad del frontend.

El monitoreo de AutoService se realiza mediante la integración de GitHub Actions, SonarQube Cloud, Render y los mecanismos de comprobación de disponibilidad de la RESTful API. Estas herramientas permiten supervisar el proceso de integración y despliegue, consultar el estado de los servicios y analizar los registros de ejecución.

La estrategia de monitoreo considera tanto las verificaciones automatizadas realizadas durante el pipeline CI/CD como las herramientas de observabilidad disponibles en el entorno de producción.

### 7.4.1. Tools and Practices

Las herramientas de monitoreo permiten identificar errores durante la compilación, ejecución de pruebas, análisis de calidad, publicación y despliegue, así como consultar el funcionamiento del Backend desplegado.

| Herramienta o práctica | Función en AutoService |
|---|---|
| **GitHub Actions** | Supervisión del estado de los cinco jobs del pipeline: Build, Automated Tests, SonarQube Quality Gate, Publish y Deploy to Render. |
| **GitHub Checks** | Visualización de resultados `Success`, `Failure` y `Skipped` asociados a commits y Pull Requests. |
| **SonarQube Cloud** | Seguimiento del Quality Gate, cobertura, confiabilidad, mantenibilidad y seguridad del código fuente. |
| **Render Dashboard & Metrics** | Consulta del estado `Live`, historial de despliegues, duración de las ejecuciones y métricas disponibles del servicio. |
| **Render Logs** | Inspección de registros de inicio del contenedor, solicitudes HTTP y errores durante la ejecución. |
| **Endpoint `/health`** | Comprobación de disponibilidad de la API mediante una respuesta de estado de salud. |
| **GitHub Actions Artifacts** | Consulta de los artefactos generados por el job Publish y asociados a una ejecución del pipeline. |

El workflow `Backend Continuous Integration` utiliza dependencias entre jobs mediante `needs`, de manera que una etapa posterior solo se ejecuta cuando la anterior finaliza satisfactoriamente.

La ejecución #124 de GitHub Actions, correspondiente al commit `8967ba4` de la rama `main`, registró el estado `Success` en los cinco jobs y una duración total de 3 minutos y 47 segundos.

El despliegue del mismo commit fue registrado en Render con el estado `Live`, mediante una solicitud iniciada desde GitHub Actions a través de la API de Render.

![Comprobación del estado del Backend de AutoService](../assets/images/chapter-7/chapter-7-backend-health-check.png)

*Figura 7.10. Verificación del endpoint /health del Backend desplegado en Render, con respuesta Healthy.*

La respuesta `Healthy` permite comprobar la disponibilidad del proceso web durante la consulta realizada. Sin embargo, esta verificación no sustituye las pruebas funcionales ni garantiza por sí sola la disponibilidad de todas las dependencias externas.

### 7.4.2. Monitoring Pipeline Components

La supervisión del Backend comprende el seguimiento de la integración continua, la evaluación de calidad, la generación de artefactos y la ejecución del despliegue en producción.

El pipeline utiliza los estados reportados por GitHub Actions para verificar el resultado de cada job. Por su parte, Render proporciona información sobre la construcción y ejecución del contenedor, mientras que los endpoints de salud y los registros de aplicación permiten comprobar la disponibilidad del servicio.

**Flujo de integración, despliegue y monitoreo:**

```text
Repositorio GitHub (main)
          |
          v
    GitHub Actions
          |
          v
        Build
          |
          v
   Automated Tests
          |
          v
 SonarQube Quality Gate
          |
          v
        Publish
          |
          v
    Deploy to Render
          |
          v
       Render API
          |
          v
   Docker Build & Deploy
          |
          v
      Backend Live
          |
          +-----------------------+
          |                       |
          v                       v
      Render Logs           Endpoint /health
          |                       |
          v                       v
   Registros y errores      Disponibilidad HTTP
```

El pipeline ejecuta controles de compilación, pruebas y calidad antes de permitir el despliegue. El job `Deploy to Render` solicita la publicación del commit aprobado, consulta el estado del despliegue y realiza una comprobación HTTP del Backend.

**Verificación del entorno de producción:**

| Componente | Evidencia registrada | Resultado |
|---|---|---|
| GitHub Actions | Ejecución #124 del workflow Backend Continuous Integration | `Success` |
| Build | Compilación de la solución .NET 10 | Aprobado |
| Automated Tests | Ejecución automatizada de la suite de pruebas | Aprobado |
| SonarQube Quality Gate | Análisis estático y control de calidad | Aprobado |
| Publish | Generación de un artefacto distribuible | 1 artefacto |
| Deploy to Render | Despliegue solicitado mediante Render API | Aprobado |
| Render | Commit `8967ba4`, rama `main` | `Live` |
| RESTful API | Comprobación HTTP del servicio desplegado mediante el pipeline | Satisfactoria |

La coincidencia del commit `8967ba4` entre GitHub Actions y Render permite identificar la correspondencia entre la versión validada por el pipeline y la versión puesta en producción.

El monitoreo también contempla la revisión de registros de Render para identificar problemas de arranque, errores HTTP y comportamientos inesperados de la aplicación.

Estas verificaciones se apoyan en las herramientas nativas de las plataformas utilizadas y en las comprobaciones automatizadas del pipeline.

### 7.4.3. Alerting Pipeline Components

La detección de fallos se realiza mediante los estados de ejecución de GitHub Actions, los resultados de SonarQube Cloud y los eventos registrados por Render.

| Evento observado | Plataforma | Indicador de fallo |
|---|---|---|
| Error durante la compilación | GitHub Actions | Estado `Failure` en el job Build. |
| Pruebas automatizadas fallidas | GitHub Actions | Estado `Failure` en Automated Tests. |
| Incumplimiento de criterios de calidad | SonarQube Cloud / GitHub Actions | Quality Gate no aprobado o fallo del job correspondiente. |
| Error en la generación del artefacto | GitHub Actions | Estado `Failure` en Publish. |
| Fallo en la construcción o publicación del contenedor | Render / GitHub Actions | Estado fallido del despliegue o error en Deploy to Render. |
| Diferencia entre el commit aprobado y el desplegado | GitHub Actions | Fallo de la validación del identificador del commit. |
| Indisponibilidad durante la comprobación HTTP posterior al despliegue | GitHub Actions | Fallo en la verificación HTTP del Backend. |
| Problemas en tiempo de ejecución | Render Logs | Registros de errores o excepciones de la aplicación. |

Las dependencias entre jobs impiden que se continúe con las etapas posteriores cuando alguna de las verificaciones previas falla.

Asimismo, el job `Deploy to Render` comprueba el estado del proceso de despliegue y el identificador del commit, lo que permite detectar problemas de publicación antes de considerar satisfactoria la ejecución.

La supervisión operativa se complementa con los registros y las métricas disponibles en Render. No se dispone de un sistema independiente de alertas por umbrales ni de escalamiento automático de incidentes.

### 7.4.4. Notification Pipeline Components

Los resultados de integración, calidad y despliegue se encuentran disponibles mediante los mecanismos de notificación y consulta proporcionados por las plataformas utilizadas.

| Plataforma | Información disponible | Canal de acceso |
|---|---|---|
| **GitHub Actions** | Resultado de los jobs, duración, advertencias y registros de ejecución. | Pestaña Actions del repositorio. |
| **GitHub Pull Requests** | Estado de las verificaciones obligatorias y aprobación de la integración. | Sección Checks del Pull Request. |
| **SonarQube Cloud** | Estado del Quality Gate e indicadores de calidad, seguridad y cobertura. | Dashboard del proyecto. |
| **Render** | Estado de despliegues, historial de ejecución y eventos del servicio. | Render Dashboard, Deploys y Logs. |
| **GitHub Actions Artifacts** | Artefactos generados por el job Publish. | Sección Artifacts de cada ejecución. |

GitHub Actions proporciona trazabilidad entre los commits y las verificaciones ejecutadas. La utilización de estados de los jobs permite identificar en qué etapa se produjo un fallo.

Render complementa esta información mediante el historial de despliegues y los registros del contenedor, mientras que SonarQube Cloud centraliza los resultados de calidad del código.

La combinación de estas herramientas permite consultar el estado del proceso completo, desde la integración de código hasta la ejecución del servicio en producción.

Los canales documentados corresponden a los mecanismos nativos de las plataformas. No se incluye una integración adicional con servicios externos de mensajería o notificaciones personalizadas.
