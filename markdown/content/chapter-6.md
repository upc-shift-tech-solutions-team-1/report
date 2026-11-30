# 6. Product Verification & Validation

## 6.1. Testing Suites & Validation

La estrategia de verificación y validación de AutoService comprende pruebas unitarias, de integración, Behavior-Driven Development (BDD), aceptación y sistema. Estas actividades permiten evaluar el comportamiento de los componentes implementados, verificar las reglas de negocio y comprobar los principales flujos de funcionamiento de la plataforma.

AutoService está conformado por tres productos técnicos principales: **Backend RESTful API**, **Frontend Web** y **Native Mobile Android**. Debido a que cada producto utiliza herramientas y entornos de ejecución distintos, las pruebas se organizan en cuatro niveles (`6.1.1` a `6.1.4`) y, dentro de cada nivel, se separan por producto para evitar duplicidades o mezclas en los conteos.

### Organización de las pruebas por producto

| Producto | Tecnologías y herramientas | Alcance general documentado |
|---|---|---|
| **Backend RESTful API** | C#, .NET 10, MSTest, Moq, ASP.NET Core TestServer y Reqnroll | **98 pruebas aprobadas** en la ejecución más reciente (unitarias, integración HTTP, BDD y aceptación). |
| **Frontend Web** | Vue.js, Vitest, Happy DOM y Selenium | **97 pruebas aprobadas** en Vitest (80 unitarias, 5 integración, 12 BDD) y **16 pruebas E2E** con Selenium en pipeline separado. |
| **Native Mobile Android** | Kotlin, JUnit, Mockito, Coroutines Test, Retrofit y MockWebServer | **124 pruebas aprobadas** (109 locales JVM entre unitarias e integración HTTP + 15 instrumentadas en emulador). |

Los resultados de cada producto se contabilizan por separado. Asimismo, los subtotales por categoría o por Bounded Context forman parte de la suite de su respectivo producto y no representan ejecuciones adicionales que deban sumarse al total.

#### Resumen histórico y vigente del Backend RESTful API

La solución Backend cuenta con evidencias de distintas etapas de desarrollo en las que se amplió progresivamente el alcance de la suite:

| Etapa documentada | Pruebas aprobadas | Interpretación |
|---|---:|---|
| Ejecución inicial | 31 | Resultado histórico de una versión anterior de la suite. |
| Ejecución ampliada | 92 | Resultado de una versión posterior tras incorporar más pruebas y escenarios BDD. |
| **Ejecución más reciente vigente** | **98** | **Resultado actual tras añadir verificaciones de seguridad y aislamiento entre talleres (0 fallidas).** |

Los resultados de 31 y 92 pruebas se conservan como antecedentes de evolución, pero no deben sumarse a las 98 pruebas vigentes. Las pruebas HTTP del Backend utilizan ASP.NET Core `TestServer` y dependencias simuladas mediante `Moq`, por lo que validan contratos y lógica seleccionada sin requerir una base de datos MySQL real.

![Resumen de una ejecución anterior de la suite de pruebas de AutoService](../assets/images/chapter-6/chapter-6-test-suite-execution-summary.png)

*Figura 6.1. Evidencia histórica de una ejecución satisfactoria de 31 pruebas automatizadas.*

![Resultado de ejecución de la suite ampliada del Backend](../assets/images/chapter-6/chapter-6-backend-suite-summary.png)

*Figura 6.2. Evidencia de una ejecución posterior con 92 pruebas automatizadas aprobadas.*

#### Resumen vigente del Frontend Web

La verificación del Frontend Web se orienta al comportamiento de stores, componentes e interacciones en navegador. En la ejecución local del 27 de noviembre de 2026 con Vitest y Happy DOM se registraron **97 pruebas aprobadas** distribuidas en 25 archivos (`npm test`): 80 unitarias (`npm run test:unit`), 5 de integración (`npm run test:integration`) y 12 BDD (`npm run test:bdd`).

| Tipo de prueba (Vitest) | Comando | Aprobadas |
|---|---|---:|
| Unitarias | `npm run test:unit` | 80 |
| Integración | `npm run test:integration` | 5 |
| BDD | `npm run test:bdd` | 12 |
| **Total Vitest** | **`npm test`** | **97** |

Por separado, las pruebas de extremo a extremo (E2E) se ejecutan con Selenium y Vitest mediante `npm run test:e2e` en GitHub Actions contra una API simulada, aprobando **16 pruebas E2E**. Estas ejecuciones deben distinguirse de las pruebas de integración HTTP del Backend.

![Comando de ejecución de las pruebas web](../assets/images/chapter-6/web-vitest-comando.png)

*Figura 6.3. Comando utilizado para ejecutar las pruebas automatizadas del Frontend Web.*

![Resultado de las pruebas web con Vitest](../assets/images/chapter-6/web-vitest-resultados.png)

*Figura 6.4. Resultado de la ejecución web: 25 archivos de pruebas y 97 pruebas aprobadas.*

![Resultados de las pruebas web y E2E en GitHub Actions](../assets/images/chapter-6/web-e2e-github-actions.png)

*Figura 6.5. Ejecución en GitHub Actions: 97 pruebas Vitest y 16 pruebas E2E aprobadas en suites separadas.*

#### Resumen vigente de Native Mobile Android

La aplicación móvil se verificó mediante pruebas locales JVM (`:app:testDebugUnitTest`) y pruebas instrumentadas en emulador Android (`:app:connectedDebugAndroidTest`), utilizando Kotlin, JUnit, Mockito, Coroutines Test, Retrofit y MockWebServer.

| Suite Mobile | Pruebas aprobadas | Fallidas | Omitidas |
|---|---:|---:|---:|
| Pruebas locales JVM (unitarias e integración HTTP) | 109 | 0 | 0 |
| Pruebas instrumentadas Android (BDD y ejemplo) | 15 | 0 | 0 |
| **Total documentado** | **124** | **0** | **0** |

![Resultado general de las pruebas instrumentadas de Mobile](../assets/images/chapter-6/mobile-instrumented-test-summary.png)

*Figura 6.6. Evidencia de las 15 pruebas instrumentadas aprobadas de AutoService Mobile.*

---

### 6.1.1. Core Entities Unit Tests

Las pruebas unitarias verifican de forma aislada las reglas de negocio en entidades, agregados, stores y servicios de aplicación, siguiendo el patrón Arrange, Act, Assert (AAA).

#### Backend RESTful API — Pruebas unitarias de entidades, agregados y servicios

Las pruebas unitarias del Backend se dividen en verificaciones de dominio (entidades y agregados) y verificaciones de servicios de aplicación con dependencias simuladas mediante `Moq`.

**Consolidación de pruebas de entidades y agregados (28 pruebas)**

| Clase de prueba | Bounded Context | Cantidad | Comportamientos verificados |
|---|---|---:|---|
| `CustomerTests` | Customer Management | 2 | Creación y actualización de clientes. |
| `VehicleTests` | Fleet Management | 2 | Inicialización y actualización de vehículos. |
| `UserTests` | IAM | 2 | Creación de usuarios y actualización de contraseñas. |
| `InventoryItemTests` | Inventory Management | 4 | Cálculo del precio de compra, ingreso y consumo de stock, y validación de existencias insuficientes. |
| `MechanicTests` | Staff Coordination | 2 | Inicialización y actualización de información del mecánico. |
| `WorkshopTests` | Tenant Management | 1 | Creación del taller y generación de su identificador. |
| `TaskPartTests` | Workshop Operations | 5 | Validación de cantidades, normalización de información y cálculo de costos de materiales. |
| `TaskTests` | Workshop Operations | 5 | Inicialización de tareas, actualización de datos técnicos y cálculo de costos y márgenes. |
| `WorkOrderTests` | Workshop Operations | 5 | Creación de órdenes, actualización del checklist y control de cambios de estado. |
| **Total** | | **28** | **Pruebas unitarias de entidades y agregados documentadas.** |

![Pruebas unitarias de dominio del Backend](../assets/images/chapter-6/chapter-6-backend-unit-tests.png)

*Figura 6.7. Evidencia de ejecución de 28 pruebas unitarias de entidades y agregados del Backend.*

En una etapa previa del proyecto se había documentado un conjunto inicial de 26 pruebas de `AutoServiceAW.Tests` (que evolucionó posteriormente a las 28 pruebas mostradas arriba y no debe sumarse al total vigente):

![Evidencia histórica de pruebas unitarias del Backend](../assets/images/chapter-6/chapter-6-core-entities-unit-tests-evidence.png)

*Figura 6.8. Evidencia histórica de una ejecución anterior de 26 pruebas de entidades y agregados.*

![Listado histórico de pruebas unitarias del Backend](../assets/images/chapter-6/chapter-6-core-entities-unit-tests-list.png)

*Figura 6.9. Listado histórico de pruebas de entidades y agregados de una etapa anterior.*

**Consolidación de pruebas de servicios de aplicación (23 pruebas)**

| Bounded Context | Clases de prueba | Cantidad | Comportamientos principales |
|---|---|---:|---|
| IAM | `AuthServiceTests` | 2 | Registro con hash BCrypt y generación de JWT al iniciar sesión. |
| Fleet Management | `VehicleServiceTests` | 4 | Operaciones de gestión de vehículos en servicios de aplicación. |
| Workshop Operations | `TaskServiceTests`, `WorkshopOperationsServiceTests` | 9 | Creación, actualización técnica de tareas y cierre de órdenes con repositorios simulados. |
| Public Tracking | `TrackingSummaryFactoryTests` | 8 | Cálculo de progreso, costos públicos e historial sin exponer datos internos del taller. |
| **Total** | | **23** | **Pruebas unitarias de servicios de aplicación (con Moq).** |

**Detalle por Bounded Context:**

- **IAM (`AuthServiceTests`):**

| Prueba unitaria | Componente | Comportamiento verificado |
|---|---|---|
| `SignUpAsync_WithValidData_ShouldCreateUserWithHashedPassword` | `AuthService.SignUpAsync()` | Normalización del correo y del rol, asociación con un taller, hash de contraseña mediante BCrypt y registro del usuario. |
| `SignInAsync_WithValidCredentials_ShouldReturnUserAndJwtToken` | `AuthService.SignInAsync()` | Validación de credenciales y generación de un JWT con identificador, rol y taller. |

- **Workshop Operations — Aggregates y Services:**

Para Workshop Operations se validaron tanto los agregados en solitario (`TaskPartTest`, `TaskTests`, `WorkOrderTests`) como los servicios (`TaskServiceTest`, `WorkshopOperationsServiceTests`).

![Pruebas unitarias de agregados de Workshop Operations](../assets/images/chapter-6/workshop-domain-unit-test.png)

*Figura 6.10. Pruebas unitarias de agregados del módulo de Workshop Operations.*

*`TaskPartTest`:*

- Verificar que el artículo conserve sus detalles de inventario y que los costos, el precio de venta y la ganancia se calculen a partir de la cantidad y los precios.

![Prueba unitaria 1 de TaskPartTest](../assets/images/chapter-6/task-part-test-1.png)

*Figura 6.11. Prueba unitaria 1 de TaskPart.*

- Verificar los valores predeterminados de los campos opcionales y los totales cuando no se proporciona un precio de compra.

![Prueba unitaria 2 de TaskPartTest](../assets/images/chapter-6/task-part-test-2.png)

*Figura 6.12. Prueba unitaria 2 de TaskPart.*

- Verificar que el constructor rechace cantidades cero o negativas, ya que no representan una asignación de piezas válida.

![Prueba unitaria 3 de TaskPartTest](../assets/images/chapter-6/task-part-test-3.png)

*Figura 6.13. Prueba unitaria 3 de TaskPart.*

- Verificar que una marca nula se normalice a una cadena vacía y un nivel de calidad en blanco se reemplace por el valor estándar.

![Prueba unitaria 4 de TaskPartTest](../assets/images/chapter-6/task-part-test-4.png)

*Figura 6.14. Prueba unitaria 4 de TaskPart.*

*`TaskTests`:*

- Verificar que una tarea se inicialice correctamente y que el costo de mano de obra se establezca por defecto en el 50 % del precio de mano de obra cuando no se proporciona un costo explícito.

![Prueba unitaria 1 de TaskTests](../assets/images/chapter-6/task-test-1.png)

*Figura 6.15. Prueba unitaria 1 de Task.*

- Verificar que se utilice un costo de mano de obra proporcionado explícitamente y que se pueda crear una tarea sin un mecánico asignado.

![Prueba unitaria 2 de TaskTests](../assets/images/chapter-6/task-test-2.png)

*Figura 6.16. Prueba unitaria 2 de Task.*

- Verificar que `Update` reemplace los detalles de la tarea y recalcule el costo de mano de obra cuando no se proporciona un costo explícito.

![Prueba unitaria 3 de TaskTests](../assets/images/chapter-6/task-test-3.png)

*Figura 6.17. Prueba unitaria 3 de Task.*

- Verificar que un estado vacío preserve el estado actual mientras se actualizan los campos técnicos con la información suministrada.

![Prueba unitaria 4 de TaskTests](../assets/images/chapter-6/task-test-4.png)

*Figura 6.18. Prueba unitaria 4 de Task.*

- Verificar que los costos de materiales y una pieza añadida se incluyan en los totales de la tarea, el beneficio bruto y el margen.

![Prueba unitaria 5 de TaskTests](../assets/images/chapter-6/task-test-5.png)

*Figura 6.19. Prueba unitaria 5 de Task.*

*`WorkOrderTests`:*

- Verificar que la orden de trabajo inicialice sus datos, genere un código de seguimiento válido y comience con la fecha de hoy y una lista de comprobación incompleta.

![Prueba unitaria 1 de WorkOrderTests](../assets/images/chapter-6/work-order-test-1.png)

*Figura 6.20. Prueba unitaria 1 de WorkOrder.*

- Verificar que `Update` modifique la descripción, la fecha estimada y el precio sin cambiar el código de seguimiento ni la fecha de inicio.

![Prueba unitaria 2 de WorkOrderTests](../assets/images/chapter-6/work-order-test-2.png)

*Figura 6.21. Prueba unitaria 2 de WorkOrder.*

- Verificar que `UpdateChecklist` actualice cada indicador de la lista de comprobación de la orden de trabajo.

![Prueba unitaria 3 de WorkOrderTests](../assets/images/chapter-6/work-order-test-3.png)

*Figura 6.22. Prueba unitaria 3 de WorkOrder.*

- Verificar que los estados nulos y vacíos se ignoren y no reemplacen el último estado válido de la orden de trabajo.

![Prueba unitaria 4 de WorkOrderTests](../assets/images/chapter-6/work-order-test-4.png)

*Figura 6.23. Prueba unitaria 4 de WorkOrder.*

- Verificar que un estado no vacío reemplace el estado actual de la orden de trabajo.

![Prueba unitaria 5 de WorkOrderTests](../assets/images/chapter-6/work-order-test-5.png)

*Figura 6.24. Prueba unitaria 5 de WorkOrder.*

*`TaskServiceTest` y `WorkshopOperationsServiceTests`:*

![Evidencia de pruebas de TaskService](../assets/images/chapter-6/task-service-test.png)

*Figura 6.25. Evidencia de ejecución exitosa de TaskService.*

- Verificar que la creación de una tarea la persista a través del repositorio, complete la unidad de trabajo y devuelva la instancia creada.

![Prueba unitaria 1 de TaskService](../assets/images/chapter-6/task-service-test-1.png)

*Figura 6.26. Prueba unitaria 1 de TaskService.*

- Verificar que la aplicación de parches a los datos técnicos de una tarea la actualice, persista los cambios y complete la unidad de trabajo.

![Prueba unitaria 2 de TaskService](../assets/images/chapter-6/task-service-test-2.png)

*Figura 6.27. Prueba unitaria 2 de TaskService.*

En `WorkshopOperationsServiceTests` (`AutoServiceAW.API.Tests/WorkshopOperations/Application/Internal/WorkshopOperationsServiceTests.cs`) se incorporaron dos pruebas con `Moq`:

| Prueba | Comportamiento verificado |
|---|---|
| `PatchTaskStatus_WithDiagnosisAndEvidence_ShouldPersistTechnicalProgress` | Actualización del estado, diagnóstico técnico, evidencia y aprobación de una tarea, junto con las llamadas al repositorio y unidad de trabajo. |
| `UpdateWorkOrder_WithValidatedChecklist_ShouldPersistClosedOrder` | Actualización de una orden con estado `COMPLETED`, precio y cinco indicadores del checklist. |

![Resultados de las pruebas de Work Orders y Tasks](../assets/images/chapter-6/work-orders-tasks-tests-passed.png)

*Figura 6.28. Evidencia de ejecución: pruebas de WorkshopOperationsServiceTests, WorkOrdersIntegrationTests y WorkOrderTaskFlowAcceptanceTests aprobadas.*

- **Public Tracking (`TrackingSummaryFactoryTests`):**

Ubicadas en `AutoServiceAW.API.Tests/PublicTracking/Application/Internal/TrackingSummaryFactoryTests.cs`, verifican el cálculo de progreso, costos públicos, historial de estados y selección de datos para el cliente:

| Prueba Unitaria | Comportamiento verificado |
|---|---|
| `CalculateProgress_ShouldUseCompletedTasksAndHandleEmptyOrders` | Calcula el progreso según la proporción de tareas completadas y contempla órdenes sin tareas. |
| `Create_ShouldCalculateCustomerCostsWithoutInternalCosts` | Calcula los subtotales de mano de obra y materiales, y el total del cliente, sin incorporar los costos internos de compra. |
| `UpdateStatus_ShouldRecordOnlyActualStatusChangesWithUtcTimestamps` | Registra los cambios reales de estado con marcas de tiempo UTC y evita registrar como cambio la repetición del mismo estado. |
| `Create_ShouldExposeCustomerTaskDetailsAndOmitInternalFields` | Incluye diagnóstico, explicación, evidencia y piezas para el cliente y excluye campos internos del taller. |

![Prueba unitaria 1 de Public Tracking](../assets/images/chapter-6/tracking-test-1.png)

*Figura 6.29. Prueba unitaria 1 de Public Tracking.*

![Prueba unitaria 2 de Public Tracking](../assets/images/chapter-6/tracking-test-2.png)

*Figura 6.30. Prueba unitaria 2 de Public Tracking.*

![Prueba unitaria 3 de Public Tracking](../assets/images/chapter-6/tracking-test-3.png)

*Figura 6.31. Prueba unitaria 3 de Public Tracking.*

![Prueba unitaria 4 de Public Tracking](../assets/images/chapter-6/tracking-test-4.png)

*Figura 6.32. Prueba unitaria 4 de Public Tracking.*

#### Frontend Web — Pruebas unitarias

Las pruebas unitarias de la aplicación web verifican entidades, stores y componentes de interfaz. Entre ellas, `work-order.store.spec.js` comprueba la carga de órdenes y la preparación de los datos enviados al crear una orden (conversión de identificadores y formato de fecha) simulando las respuestas de los servicios.

La suite ejecutada con Vitest registró **80 pruebas unitarias aprobadas**, las cuales no equivalen a una prueba de navegación completa en navegador.

#### Native Mobile Android — Pruebas locales JVM

Las pruebas locales de la aplicación móvil se desarrollaron con Kotlin, JUnit, Mockito y Kotlin Coroutines Test bajo el patrón AAA. Evaluaron reglas de negocio como la prevención de placas duplicadas (Fleet Management), el rechazo de salidas con stock insuficiente (Inventory Management), el tratamiento de códigos inexistentes (Customer Tracking) y la disponibilidad de mecánicos según tareas activas (Staff Management), además de los estados de los ViewModels.

La tarea `:app:testDebugUnitTest` ejecutó **109 pruebas locales** (incluyendo unitarias y de integración HTTP en JVM) con 0 fallidas y 0 omitidas.

![Resultados de las pruebas locales de AutoService Mobile](../assets/images/chapter-6/mobile-unit-test-summary.png)

*Figura 6.33. Ejecución de 109 pruebas locales de AutoService Mobile, con 0 fallidas y 0 omitidas.*

---

### 6.1.2. Core Integration Tests

Las pruebas de integración verifican la comunicación entre controladores REST, repositorios, stores y servicios de aplicación en un entorno controlado.

#### Backend RESTful API — Pruebas de integración HTTP

Para estas verificaciones se utilizó ASP.NET Core `TestServer` procesando solicitudes HTTP en memoria, sustituyendo cuando corresponde la persistencia real con `Moq`. La ejecución filtrada por `IntegrationTests` registró **15 pruebas de integración aprobadas, 0 fallidas y 0 omitidas** (incluidas dentro de las 98 pruebas totales del Backend).

| Bounded Context | Funcionalidades verificadas |
|---|---|
| IAM | Autenticación mediante solicitudes HTTP y devolución de los datos de acceso y JWT. |
| Fleet Management | Operaciones de gestión de vehículos mediante la API REST. |
| Workshop Operations | Registro y actualización de tareas, operaciones sobre órdenes de trabajo y consumo de inventario. |
| Inventory Management | Recepción de materiales (`10` a `15` unidades) y restricción `403 Forbidden` para mecánicos. |
| Public Tracking | Consulta de seguimiento mediante código público y respuesta `404 Not Found` ante códigos inexistentes. |

![Ejecución de las pruebas de integración HTTP del Backend](../assets/images/chapter-6/chapter-6-backend-integration-tests.png)

*Figura 6.34. Ejecución satisfactoria de 15 pruebas de integración HTTP del Backend de AutoService.*

**Detalle por Bounded Context:**

- **IAM (`AuthIntegrationTests`):**

| Prueba de integración | Endpoint | Resultado esperado | Verificación principal |
|---|---|---|---|
| `SignIn_WithValidCredentials_ShouldReturnOkAndAuthenticationData` | `POST /api/v1/auth/sign-in` | `200 OK` | Retorno del correo, rol, identificador del taller y un JWT no vacío. |

```csharp
var response = await client.PostAsJsonAsync(
    "/api/v1/auth/sign-in",
    request
);
```

```text
HTTP Request -> AuthController -> AuthService -> Authentication & JWT -> HTTP 200 response
```

![Pruebas de integración y aceptación de la API IAM](../assets/images/chapter-6/chapter-6-api-integration-acceptance-tests-list.png)

*Figura 6.35. Pruebas unitarias, de integración y de aceptación del módulo IAM ejecutadas satisfactoriamente.*

- **Workshop Operations (`TaskApiIntegrationTests` y `WorkOrdersIntegrationTests`):**

`TaskApiIntegrationTests` verifica la creación de tareas vía API (`HTTP 201`) y el consumo de existencias mediante el servicio de inventario al iniciar una tarea aprobada.

![Evidencia de pruebas de integración de Task API](../assets/images/chapter-6/task-api-integration-test.png)

*Figura 6.36. Evidencia de pruebas de integración exitosas de Task API.*

- Publicación de tarea válida (`HTTP 201`, persistencia y confirmación de unidad de trabajo):

![Prueba de integración 1a de TaskApiIntegrationTests](../assets/images/chapter-6/task-api-test-1a.png)

*Figura 6.37. Prueba de integración 1a de TaskApiIntegrationTests.*

![Prueba de integración 1b de TaskApiIntegrationTests](../assets/images/chapter-6/task-api-test-1b.png)

*Figura 6.38. Prueba de integración 1b de TaskApiIntegrationTests.*

![Prueba de integración 1c de TaskApiIntegrationTests](../assets/images/chapter-6/task-api-test-1c.png)

*Figura 6.39. Prueba de integración 1c de TaskApiIntegrationTests.*

- Inicio de tarea aprobada y consumo de inventario:

![Prueba de integración 2a de TaskApiIntegrationTests](../assets/images/chapter-6/task-api-test-2a.png)

*Figura 6.40. Prueba de integración 2a de TaskApiIntegrationTests.*

![Prueba de integración 2b de TaskApiIntegrationTests](../assets/images/chapter-6/task-api-test-2b.png)

*Figura 6.41. Prueba de integración 2b de TaskApiIntegrationTests.*

![Prueba de integración 2c de TaskApiIntegrationTests](../assets/images/chapter-6/task-api-test-2c.png)

*Figura 6.42. Prueba de integración 2c de TaskApiIntegrationTests.*

![Prueba de integración 2d de TaskApiIntegrationTests](../assets/images/chapter-6/task-api-test-2d.png)

*Figura 6.43. Prueba de integración 2d de TaskApiIntegrationTests.*

Por su parte, `WorkOrdersIntegrationTests` (`AutoServiceAW.API.Tests/WorkshopOperations/Interfaces/REST/WorkOrdersIntegrationTests.cs`) ejecuta `CreateThenListWorkOrder_ShouldKeepAuthenticatedWorkshopBoundary`, comprobando las respuestas `201 Created` y `200 OK` al crear y listar órdenes asociadas al taller autenticado `WS-01` (evidencia mostrada en la Figura 6.28).

- **Public Tracking (`TrackingIntegrationTests`):**

Ubicada en `AutoServiceAW.API.Tests/PublicTracking/Interfaces/REST/TrackingIntegrationTests.cs`, valida el endpoint público de seguimiento con `TestServer` y mocks:

| Prueba de Integración | Comportamiento verificado |
|---|---|
| `GetSummaryByTrackingCodeShouldReturnSafeOrderDataAndRejectIdOnlyTaskAccess` | Comprueba que un código válido retorne el resumen seguro (sin costos internos ni IDs internos), un código desconocido retorne `404 Not Found` y no se puedan consultar tareas solo con el identificador interno de la orden. |

![Prueba de integración de Public Tracking parte 1](../assets/images/chapter-6/tracking-test-integration-1.1.png)

*Figura 6.44. Prueba de integración de Public Tracking (parte 1).*

![Prueba de integración de Public Tracking parte 2](../assets/images/chapter-6/tracking-test-integration-1.2.png)

*Figura 6.45. Prueba de integración de Public Tracking (parte 2).*

#### Frontend Web — Pruebas de integración

Las pruebas de integración del Frontend Web revisan la colaboración entre componentes y stores de distintos dominios (relación entre vehículo, órdenes activas y tareas; interacción entre el espacio del mecánico y las tareas; y uso de precios de inventario en cálculos). La ejecución local con Vitest registró **5 pruebas de integración aprobadas** utilizando datos controlados y respuestas simuladas.

#### Native Mobile Android — Pruebas de integración HTTP

Para las pruebas de integración HTTP de la aplicación móvil se utilizaron Retrofit, Gson y `MockWebServer`, ejecutando los repositorios reales contra respuestas HTTP simuladas (estas **12 pruebas** forman parte del total de 109 pruebas locales JVM).

| Bounded Context | Pruebas | Comportamientos verificados |
|---|---:|---|
| Fleet Management | 3 | Consulta de vehículos, normalización de datos durante el registro y propagación de errores del servidor. |
| Inventory Management | 3 | Consulta del catálogo, registro de recepciones de materiales y manejo de respuestas HTTP de error. |
| Customer Tracking | 3 | Consulta completa de órdenes, tratamiento de códigos inexistentes y recuperación ante fallas complementarias. |
| Staff Management | 3 | Consulta de tareas y disponibilidad de mecánicos, identificación de capacidad máxima y registro de mecánicos. |
| **Total** | **12** | **Pruebas de integración HTTP con API simulada.** |

![Resultados de integración HTTP de Fleet Management en Mobile](../assets/images/chapter-6/mobile-fleet-integration.png)

*Figura 6.46. Ejecución satisfactoria de tres pruebas de integración HTTP de Fleet Management.*

![Resultados de integración HTTP de Inventory Management en Mobile](../assets/images/chapter-6/mobile-inventory-integration.png)

*Figura 6.47. Ejecución satisfactoria de tres pruebas de integración HTTP de Inventory Management.*

![Resultados de integración HTTP de Customer Tracking en Mobile](../assets/images/chapter-6/mobile-tracking-integration.png)

*Figura 6.48. Ejecución satisfactoria de tres pruebas de integración HTTP de Customer Tracking.*

![Resultados de integración HTTP de Staff Management en Mobile](../assets/images/chapter-6/mobile-staff-integration.png)

*Figura 6.49. Ejecución satisfactoria de tres pruebas de integración HTTP de Staff Management.*

---

### 6.1.3. Core Behavior-Driven Development

El enfoque Behavior-Driven Development (BDD) describe comportamientos esperados desde la perspectiva del usuario mediante escenarios en lenguaje Gherkin (`Given-When-Then`).

#### Backend RESTful API — Escenarios BDD automatizados (Reqnroll + MSTest)

Los escenarios del Backend se implementaron en archivos `.feature` junto con sus clases de *Step Definitions* utilizando **Reqnroll** y **MSTest** dentro de `AutoServiceAW.API.Tests`. Se automatizaron **9 escenarios BDD aprobados, 0 fallidos y 0 omitidos** (incluidos en el total de 98 pruebas del Backend):

| Bounded Context | Escenarios BDD | Funcionalidades verificadas |
|---|---:|---|
| Workshop Operations | 4 | Registro y actualización de tareas, avance de órdenes y validación de tareas no aprobadas. |
| Fleet Management | 3 | Registro, actualización y consulta de vehículos. |
| IAM | 2 | Inicio de sesión con credenciales válidas e inválidas. |
| **Total** | **9** | **Escenarios automatizados mediante Reqnroll.** |

![Estructura BDD de Fleet Management e IAM](../assets/images/chapter-6/chapter-6-backend-bdd-structure-fleet-iam.png)

*Figura 6.50. Organización de los archivos Gherkin y Step Definitions de Fleet Management e IAM.*

![Estructura BDD de Workshop Operations](../assets/images/chapter-6/chapter-6-backend-bdd-structure-workshop.png)

*Figura 6.51. Organización de los archivos Gherkin y Step Definitions de Workshop Operations.*

![Resultados de los escenarios BDD automatizados](../assets/images/chapter-6/chapter-6-backend-bdd-results.png)

*Figura 6.52. Ejecución satisfactoria de los nueve escenarios BDD automatizados del Backend de AutoService.*

**Escenarios Gherkin documentados en el Backend:**

- **IAM (`AutoServiceAW.API.Tests/IAM/BDD/Features/Authentication.feature`):**

| Scenario | Propósito |
|---|---|
| `Administrator signs in with valid credentials` | Validar la autenticación satisfactoria de un administrador, su rol, la generación del JWT y su acceso al área administrativa. |
| `User signs in with invalid credentials` | Validar el rechazo de credenciales incorrectas y comprobar que no se genere un JWT. |

```gherkin
Feature: Authentication and role-based access

  As an AutoService user
  I want to authenticate with my registered credentials
  So that I can access the application according to my assigned role

  Scenario: Administrator signs in with valid credentials
    Given an administrator with email "admin@autoservice.com" is registered
    And the administrator has password "SecurePassword123"
    When the administrator signs in with valid credentials
    Then the authentication request should be successful
    And the response should contain the role "admin"
    And the response should contain a JWT access token
    And the administrator should have access to the administration area

  Scenario: User signs in with invalid credentials
    Given a user with email "admin@autoservice.com" is registered
    When the user signs in with an incorrect password
    Then the authentication request should be rejected
    And the response should not contain a JWT access token
```

- **Workshop Operations (`WorkshopOperations.feature` y `WorkOrderTaskLifecycle.feature`):**

En `AutoServiceAW.API.Tests/WorkshopOperations/BDD/Features/WorkshopOperations.feature`:

```gherkin
Scenario: Register a maintenance task for an active work order
  Given an active work order exists
  When an administrator registers a task with its description, mechanic, status, and estimated time
  Then the task is associated with the work order
  And the task is saved with its assigned mechanic and estimated time

Scenario: Update a task's status and estimated time
  Given a maintenance task belongs to an active work order
  When an administrator or mechanic updates the task status and estimated time
  Then the task reflects the new status and estimated time
  And the task remains associated with the same work order
```

Y en `AutoServiceAW.API.Tests/WorkshopOperations/BDD/Features/WorkOrderTaskLifecycle.feature`:

```gherkin
Feature: Work order and task lifecycle

  As a workshop administrator or mechanic
  I want to coordinate work orders and their assigned tasks
  So that the customer can see reliable repair progress

  Scenario: Approved task advances the work order progress
    Given a work order exists for a customer reported vehicle problem
    And an approved task is assigned to a mechanic
    When the mechanic starts and completes the assigned task
    Then the task status should be "COMPLETED"
    And the work order progress should show 100 percent

  Scenario: Unapproved task cannot be started
    Given a work order exists for a customer reported vehicle problem
    And a pending task has not been approved by an administrator
    When the mechanic attempts to start the task
    Then the request should be rejected
    And no inventory material should be consumed
```

#### Frontend Web — Escenarios BDD y especificaciones Gherkin

Los escenarios BDD automatizados del Frontend Web se ejecutan mediante Vitest, registrando **12 pruebas aprobadas** (incluidas en el total de 97 pruebas de Vitest) sobre flujos como el registro de tareas de mantenimiento, la consulta de progreso de una orden y la validación previa a la entrega.

Adicionalmente, se conserva como especificación Gherkin de referencia el archivo `tests/bdd/features/customer-tracking.feature` para **Public Tracking** (no contabilizado dentro de los 9 escenarios automatizados con Reqnroll del Backend):

| Escenario | Propósito |
|---|---|
| `Customer views the public tracking summary for a valid code` | Especificar que un código válido muestre el estado, progreso calculado por el backend, fecha estimada, historial, detalles de tareas y desglose de costos, sin acciones de pago ni datos de otras órdenes. |
| `Customer receives clear feedback for an unknown code` | Especificar que un código inexistente genere un mensaje claro y no muestre datos de ninguna orden. |

```gherkin
Feature: Customer tracks a work order using its public tracking code
  As a customer
  I want to search for my service using its tracking code
  So that I can see its progress without seeing another customer's order

  Scenario: Customer views the public tracking summary for a valid code
    Given the customer opens the public tracking page
    When the customer submits a valid tracking code
    Then the associated order status and backend-calculated service progress are displayed
    And the estimated delivery date and service history are displayed
    And the task details and customer-facing cost breakdown are displayed
    And no payment action or payment receipt is offered
    And details from unrelated orders are not displayed

  Scenario: Customer receives clear feedback for an unknown code
    Given the customer opens the public tracking page
    When the customer submits a code that does not exist
    Then the page displays the tracking code not found message
    And no order details are displayed
```

#### Native Mobile Android — Escenarios BDD

En la aplicación móvil, los archivos `.feature` documentan los escenarios y su ejecución automatizada se realiza mediante JUnit y clases `Steps` en Kotlin dentro de las pruebas instrumentadas en emulador (`:app:connectedDebugAndroidTest`). Se aprobaron **14 escenarios BDD** (más una prueba instrumentada de ejemplo, sumando las 15 pruebas instrumentadas aprobadas):

| Bounded Context | Escenarios | Funcionalidades verificadas |
|---|---:|---|
| Fleet Management | 2 | Registro de vehículos válidos y rechazo de placas duplicadas. |
| Inventory Management | 2 | Recepción de materiales y rechazo de consumos con stock insuficiente. |
| Customer Tracking | 2 | Consulta exitosa del seguimiento y tratamiento de códigos inexistentes. |
| Staff Management | 2 | Disponibilidad de mecánicos con capacidad libre o completa. |
| Mechanic | 3 | Escenarios de ejecución de órdenes desarrollados para el módulo de mecánicos. |
| Workshop | 3 | Escenarios de operaciones del taller desarrollados para el módulo Workshop. |
| **Total** | **14** | **Escenarios de comportamiento automatizados.** |

![Resultados de los escenarios BDD de AutoService Mobile](../assets/images/chapter-6/mobile-bdd-scenarios.png)

*Figura 6.53. Ejecución satisfactoria de los escenarios BDD automatizados de AutoService Mobile.*

---

### 6.1.4. Core System Tests

Las pruebas de sistema y aceptación validan recorridos completos de negocio: en el Backend mediante flujos HTTP compuestos con `TestServer` y en el Frontend Web mediante recorridos de interfaz en navegador con Selenium.

#### Backend RESTful API — Pruebas de aceptación de la API

Se implementaron **5 pruebas de aceptación automatizadas** (0 fallidas, 0 omitidas; incluidas en el total de 98 pruebas del Backend), distribuidas entre tres Bounded Contexts:

| Bounded Context | Pruebas de aceptación | Funcionalidades verificadas |
|---|---:|---|
| IAM | 2 | Registro de taller, autenticación JWT y restricciones de acceso según rol (`403 Forbidden`). |
| Fleet Management | 2 | Flujos funcionales de registro y gestión de vehículos mediante solicitudes HTTP. |
| Workshop Operations | 1 | Creación de orden, asignación de tarea y avance al 100 % al completarla. |
| **Total** | **5** | **Pruebas de aceptación automatizadas del Backend.** |

![Resultados de las pruebas de aceptación del Backend](../assets/images/chapter-6/chapter-6-backend-acceptance-tests.png)

*Figura 6.54. Ejecución satisfactoria de cinco pruebas de aceptación del Backend de AutoService.*

**Detalle de flujos validados:**

- **IAM:**

| Acceptance Test | Flujo validado | Resultado esperado |
|---|---|---|
| `RegisterWorkshop_Login_AndAccessAdminEndpoint_ShouldSucceed` | Registro de taller (`POST /api/v1/auth/register-workshop`) → Inicio de sesión (`POST /api/v1/auth/sign-in`) → JWT → Creación de usuario ignorando `WS-INVALID` en favor del `workshopId` del JWT | `201 Created` → `200 OK` → JWT generado → `201 Created` |
| `Mechanic_WithValidToken_ShouldNotAccessAdminSignUpEndpoint` | Inicio de sesión de mecánico → Obtención de JWT → Intento de acceso a operación exclusiva de administrador (sin ejecutar `AddAsync()`) | `200 OK` → JWT generado → `403 Forbidden` |

- **Workshop Operations (`AutoServiceAW.API.Tests/WorkshopOperations/Acceptance/WorkOrderTaskFlowAcceptanceTests.cs`):**

La prueba `CreateOrder_AssignAndCompleteTask_ShouldExposeFullProgress` ejecuta cinco pasos HTTP consecutivos (crear orden, crear tarea aprobada asignada, actualizar a `IN_PROGRESS`, actualizar a `COMPLETED` y consultar tareas) comprobando un avance del 100 % con persistencia simulada mediante `Moq` (evidencia mostrada en la Figura 6.28).

#### Frontend Web — Pruebas de sistema con Selenium y E2E

Las pruebas de sistema del Frontend Web verifican la navegación real en el navegador (a diferencia de las pruebas de `TestServer` del Backend) para Workshop Operations, Mechanic y Public Tracking.

**Configuración base de automatización (Selenium, WebDriver y Vitest):**

![Instalación de dependencias de Selenium](../assets/images/chapter-6/selenium-dependencies.png)

*Figura 6.55. Instalación de dependencias de Selenium.*

![Instalación de configuraciones de WebDriver](../assets/images/chapter-6/web-driver.png)

*Figura 6.56. Instalación de configuración de WebDriver.*

![Instalación de Vitest](../assets/images/chapter-6/vitest.png)

*Figura 6.57. Instalación de Vitest.*

**Workshop Operations y Mechanic (Selenium + Vitest):**

Verifican el inicio de sesión del administrador, acceso al listado de órdenes, interacción con el formulario de creación, ingreso al panel del mecánico y propuesta de tareas. La captura corresponde a una ejecución previa con 5 pruebas aprobadas (3 de Workshop Operations y 2 de Mechanic), complementada por la ejecución de 16 pruebas E2E en GitHub Actions mostrada en la Figura 6.5.

![Prueba de Selenium para Workshop Operations y Mechanic](../assets/images/chapter-6/workshop-mechanic-selenium.png)

*Figura 6.58. Prueba de Selenium para Workshop Operations y Mechanic.*

**Public Tracking (`tests/system/src/test/java/system/CustomerTrackingSystemTest.java`):**

Implementa dos pruebas de sistema con Selenium y TestNG sobre la ruta `/tracking`:

- `customerCanViewProgressForTheirTrackingCode`: verifica que un código válido muestre estado, progreso calculado por el backend, fecha estimada, historial, tareas y desglose de costos, sin acciones de pago ni el formulario de búsqueda junto al resumen.

![Prueba Selenium para código de seguimiento válido](../assets/images/chapter-6/tracking-sysyem-test-1.png)

*Figura 6.59. Prueba Selenium para consultar una orden con un código válido.*

- `customerReceivesNotFoundMessageForUnknownTrackingCode`: verifica que un código inexistente muestre el mensaje de no encontrado, conserve el formulario de búsqueda y no muestre detalles de ninguna orden.

![Prueba Selenium para código de seguimiento inexistente](../assets/images/chapter-6/tracking-sysyem-test-2.png)

*Figura 6.60. Prueba Selenium para un código de seguimiento inexistente.*


## 6.2. Static Testing & Verification

Las pruebas estáticas y la verificación de software permiten evaluar la calidad del código fuente sin necesidad de ejecutar la aplicación. Su propósito es identificar posibles errores de programación, problemas de seguridad, incumplimientos de convenciones y dificultades de mantenimiento durante el desarrollo.

En AutoService, este proceso se relaciona con la revisión del código fuente, la aplicación de estándares de programación y el análisis estático mediante SonarQube Cloud.

A diferencia de las pruebas dinámicas, que comprueban el comportamiento del sistema durante su ejecución, la verificación estática examina aspectos relacionados con la estructura, organización y calidad del código.

El análisis estático complementa las pruebas unitarias, de integración y de aceptación, ya que permite detectar problemas que no necesariamente producen fallos visibles durante la ejecución de los casos de prueba.

### 6.2.1. Static Code Analysis

El análisis estático de código consiste en examinar el código fuente para detectar posibles defectos, vulnerabilidades, duplicaciones y problemas de mantenibilidad sin ejecutar la aplicación.

En el Backend de AutoService, desarrollado con C# y ASP.NET Core 10, este análisis se realiza mediante SonarQube Cloud, integrado con GitHub para evaluar los cambios incorporados al repositorio.

Los principales aspectos considerados son:

- **Code Quality:** evaluación de posibles errores y problemas que afectan la calidad del código.
- **Code Security:** identificación de vulnerabilidades y prácticas de programación inseguras.
- **Maintainability:** detección de estructuras complejas, duplicaciones y otros elementos que dificultan el mantenimiento.
- **Reliability:** identificación de defectos que podrían provocar un comportamiento incorrecto de la aplicación.
- **Code Coverage:** medición del código ejecutado durante las pruebas automatizadas.
- **Code Duplication:** identificación de fragmentos de código repetidos que pueden dificultar futuras modificaciones.

Los resultados del análisis permiten evaluar el estado del código y comprobar el cumplimiento de los criterios establecidos en el Quality Gate.

#### 6.2.1.1. Coding Standard & Code Conventions

Los estándares y convenciones de programación establecen criterios para escribir, organizar y mantener el código fuente de manera consistente. Su aplicación facilita la lectura, revisión y modificación de los componentes de software, especialmente cuando participan varios desarrolladores en un mismo proyecto.

En AutoService se consideran las convenciones propias del lenguaje C# y las prácticas habituales de desarrollo con ASP.NET Core, junto con principios de organización del código que favorecen la separación de responsabilidades.

##### Convenciones de nomenclatura

En C#, los nombres de los elementos del programa siguen convenciones que permiten identificar su propósito y distinguir los diferentes tipos de componentes.

| Elemento | Convención | Ejemplo |
|---|---|---|
| Clases | PascalCase | `VehicleService` |
| Interfaces | Prefijo `I` y PascalCase | `IVehicleRepository` |
| Métodos | PascalCase | `GetVehicleById()` |
| Propiedades públicas | PascalCase | `CustomerId` |
| Variables locales | camelCase | `vehicleId` |
| Parámetros | camelCase | `customerId` |
| Métodos asíncronos | Sufijo `Async` | `GetVehiclesAsync()` |
| Constantes | PascalCase | `MaximumAttempts` |

El uso de nombres descriptivos permite reconocer la función de cada componente sin necesidad de revisar toda su implementación.

Asimismo, se recomienda evitar abreviaturas ambiguas y mantener una nomenclatura uniforme para conceptos utilizados en diferentes capas de la aplicación.

##### Organización del código

El Backend de AutoService utiliza una arquitectura basada en componentes que separan la recepción de solicitudes HTTP, la implementación de reglas de negocio y el acceso a los datos.

Esta separación permite organizar las responsabilidades y reducir el acoplamiento entre los componentes de la aplicación.

Entre las prácticas consideradas se encuentran:

- **Separación de responsabilidades:** cada componente debe concentrarse en una función definida.
- **Encapsulamiento:** los detalles internos de implementación deben mantenerse separados de las interfaces públicas.
- **Reutilización de código:** las operaciones comunes deben centralizarse cuando corresponda, evitando implementaciones duplicadas.
- **Control de dependencias:** los componentes deben utilizar interfaces o abstracciones cuando resulte adecuado.
- **Validación de entradas:** los datos recibidos desde solicitudes externas deben comprobarse antes de procesarse.

Estas prácticas se relacionan con principios como **SOLID** y **DRY (Don't Repeat Yourself)**, utilizados como referencias para mejorar la organización y mantenibilidad del software.

##### Formato y legibilidad

La legibilidad del código constituye un aspecto importante de la revisión estática. En C#, las convenciones habituales incluyen el uso consistente de indentación, llaves, espacios y separación de bloques.

Por ejemplo, una estructura condicional puede expresarse de la siguiente manera:

```csharp
if (customerId <= 0)
{
    throw new ArgumentException("Invalid customer identifier.");
}
```

La organización visual del código facilita la identificación de condiciones, operaciones y bloques de ejecución.

También se consideran las siguientes prácticas:

- Mantener una indentación uniforme.
- Utilizar llaves para delimitar claramente los bloques de código.
- Evitar métodos excesivamente extensos.
- Reducir la complejidad de las estructuras condicionales.
- Eliminar código innecesario y comentarios obsoletos.
- Utilizar nombres que describan el propósito de las variables y operaciones.

##### Manejo de errores y validaciones

El manejo de errores debe permitir identificar condiciones inválidas y generar respuestas apropiadas sin exponer información sensible.

En AutoService, las validaciones del Backend incluyen la comprobación de identificadores y la verificación del acceso a recursos asociados a un taller.

Por ejemplo, el campo `CustomerId` debe contener un identificador válido, mientras que las operaciones sobre vehículos deben respetar las restricciones relacionadas con el `WorkshopId` del usuario autenticado.

Estas comprobaciones permiten controlar las solicitudes recibidas y evitar operaciones sobre recursos que no corresponden al contexto autorizado.

El uso adecuado de respuestas HTTP también facilita la interpretación de los resultados de las operaciones de la RESTful API.

##### Convenciones de seguridad

Las prácticas de programación segura consideran tanto el tratamiento de los datos recibidos como la protección de la configuración utilizada por la aplicación.

Entre los criterios relevantes se encuentran:

- Evitar incorporar contraseñas, tokens o claves secretas directamente en el código fuente.
- Utilizar Environment Variables para las configuraciones sensibles.
- Validar los datos recibidos desde solicitudes HTTP.
- Aplicar controles de autenticación y autorización.
- Restringir el acceso a recursos según el usuario o taller correspondiente.
- Mantener actualizadas las dependencias utilizadas por la aplicación.

Estas prácticas permiten reducir riesgos asociados al acceso no autorizado, la exposición de información y el uso de configuraciones inseguras.

##### Revisión del código fuente

La revisión mediante Pull Requests permite examinar los cambios propuestos antes de integrarlos en las ramas `develop` y `main`.

Durante esta revisión pueden evaluarse aspectos como la organización de los métodos, la claridad de los nombres, la reutilización de componentes y el cumplimiento de las validaciones necesarias.

El análisis automático de SonarQube Cloud complementa esta revisión mediante reglas que permiten identificar problemas potenciales de calidad, seguridad y mantenibilidad.

La aplicación de convenciones de programación y herramientas de análisis estático proporciona criterios para evaluar la estructura del código del Backend. Los resultados específicos obtenidos mediante SonarQube Cloud se presentan en el apartado **6.2.1.2. Code Quality & Code Security**.

##### Convenciones de la aplicación web

La aplicación web organiza su código por dominios funcionales y separa la presentación, el estado de aplicación, el dominio y la infraestructura. Los componentes de interfaz utilizan Vue con `<script setup>`, mientras que las acciones de estado se agrupan en stores de Pinia y el acceso a los servicios se mantiene en la capa de infraestructura.

En JavaScript se emplean nombres descriptivos en `camelCase` para variables y funciones, como `vehicleId` y `handleVehicleChange`. Los componentes de PrimeVue se importan con nombres en `PascalCase`, como `DatePicker` e `InputText`. Los textos de interfaz se mantienen en los archivos de traducción de español e inglés para permitir su presentación según el idioma seleccionado.

En el formulario de creación de órdenes, las etiquetas se asocian con sus controles y los mensajes de validación identifican los datos que requieren atención. Estas prácticas facilitan el uso de la interfaz y la revisión de sus cambios.

#### 6.2.1.2. Code Quality & Code Security

La calidad y seguridad del código del Backend de AutoService se evaluaron mediante **SonarQube Cloud**, una herramienta de análisis estático que permite identificar errores potenciales, vulnerabilidades de seguridad, problemas de mantenibilidad, duplicación de código y cobertura insuficiente de pruebas.

La herramienta se integró con GitHub Actions para ejecutar análisis automáticos sobre los cambios realizados en el repositorio. De esta forma, los Pull Requests pueden ser evaluados antes de su integración en las ramas principales, considerando los criterios definidos en el Quality Gate.

##### Análisis del código nuevo

Para el análisis del código nuevo se estableció un requisito mínimo de cobertura del **80 %**, utilizado como uno de los criterios de aceptación del Quality Gate.

Después de incorporar las modificaciones de seguridad en la rama `main`, SonarQube Cloud presentó los siguientes resultados:

| Indicador | Resultado |
|---|---|
| Quality Gate | Passed |
| Cobertura del código nuevo | 91.07 % |
| Cobertura mínima requerida | 80 % |
| Problemas nuevos | 0 |
| Nuevos Security Hotspots | 0 |
| Nuevos riesgos de dependencias | 0 |
| Duplicación del código nuevo | 0.0 % |

La cobertura obtenida fue de **91.07 %**, superando en 11.07 puntos porcentuales el mínimo establecido. Asimismo, el análisis no registró problemas nuevos, Security Hotspots ni riesgos de dependencias asociados al código incorporado.

El resultado del Quality Gate fue **Passed**, indicando que los cambios evaluados cumplieron con las condiciones de calidad configuradas para el proyecto.

![Resultados del Quality Gate del Backend de AutoService](../assets/images/chapter-6/chapter-6-sonarcloud-quality-gate-main.png)

*Figura: Resultados del análisis de código nuevo y estado del Quality Gate del Backend de AutoService en SonarQube Cloud.*

##### Análisis general del código

También se revisó la sección **Overall Code**, que presenta los indicadores correspondientes al código completo del Backend, incluyendo los componentes desarrollados previamente.

Los resultados fueron los siguientes:

| Indicador | Resultado |
|---|---|
| Quality Gate | Passed |
| Security | 0 problemas abiertos — Calificación A |
| Reliability | 24 problemas abiertos — Calificación C |
| Maintainability | 85 problemas abiertos — Calificación A |
| Cobertura general del código | 47.7 % |
| Duplicación general del código | 2.0 % |
| Riesgos de dependencias | 0 |

![Análisis general de calidad del Backend de AutoService](../assets/images/chapter-6/chapter-6-sonarcloud-overall-code-main.png)

*Figura: Indicadores generales de seguridad, confiabilidad, mantenibilidad, cobertura y duplicación del Backend de AutoService.*

En cuanto a seguridad, el análisis reportó **0 problemas abiertos**, con una calificación A. Sin embargo, se identificaron 24 problemas de Reliability y 85 de Maintainability. Estos hallazgos corresponden principalmente a aspectos de confiabilidad y estructura del código que requieren revisión.

La cobertura general fue de **47.7 %**, mientras que la duplicación alcanzó el 2.0 %.

La diferencia entre la cobertura del código nuevo y la cobertura general se debe al alcance de cada indicador:

- **Cobertura del código nuevo (91.07 %):** corresponde al porcentaje de código reciente ejecutado durante las pruebas automatizadas. Este valor cumple con el requisito mínimo del 80 %.
- **Cobertura general (47.7 %):** considera el código del Backend en su conjunto, incluyendo componentes implementados en etapas anteriores que presentan una menor cobertura de pruebas.

Por lo tanto, la aprobación del Quality Gate corresponde al cumplimiento de los criterios configurados y no implica que todo el código del proyecto alcance una cobertura del 80 %.

##### Seguridad del código

Durante la revisión del Backend se realizaron modificaciones relacionadas con la validación de datos, el control de acceso, la configuración de seguridad y las dependencias utilizadas por la aplicación.

Las principales modificaciones fueron las siguientes:

- **Validación de identificadores:** se incorporó la validación del campo `CustomerId` en las operaciones de creación y actualización de vehículos, rechazando valores menores o iguales a cero y solicitudes donde no se proporciona el identificador requerido.
- **Aislamiento entre talleres:** se añadieron verificaciones del `WorkshopId` asociado al usuario autenticado para restringir el acceso a vehículos de otros talleres.
- **Control de operaciones:** los endpoints de creación, consulta, actualización y eliminación de vehículos verifican la relación entre el cliente y el taller antes de realizar la operación solicitada.
- **Configuración de autenticación:** se revisó el manejo de la clave JWT para utilizar valores de configuración externos en lugar de incorporar credenciales directamente en el código fuente.
- **Configuración de CORS:** se restringieron los orígenes autorizados mediante la propiedad `Cors:AllowedOrigins`, evitando una política de acceso abierta a cualquier origen.
- **Actualización de dependencias:** se actualizó `MySqlConnector` a la versión 2.6.1 para corregir vulnerabilidades conocidas en la versión utilizada anteriormente.
- **Seguridad del contenedor:** se configuró la ejecución de la aplicación dentro de Docker mediante un usuario sin privilegios de administrador.

En el módulo de vehículos, las verificaciones de pertenencia al taller permiten rechazar solicitudes realizadas sobre recursos asociados a otro `WorkshopId`. En estos casos, se utiliza la respuesta HTTP `404 Not Found` para evitar revelar la existencia de recursos ajenos al usuario autenticado.

Estas modificaciones se complementaron con pruebas de integración, BDD y aceptación. Entre los escenarios evaluados se incluyó el intento de acceso de un usuario del taller `WS-02` a un vehículo asociado al taller `WS-01`, comprobando el rechazo de las solicitudes de creación, consulta, actualización y eliminación.

La ejecución del conjunto de pruebas del Backend registró **98 pruebas aprobadas y 0 fallidas**.

##### Resultados del análisis

Los resultados de SonarQube Cloud muestran un Quality Gate aprobado, una cobertura del código nuevo superior al mínimo establecido y ausencia de problemas nuevos en el análisis presentado.

En el código general se mantienen 24 problemas de Reliability, 85 de Maintainability y una cobertura del 47.7 %. Estos valores permiten identificar las principales limitaciones de calidad presentes en los componentes existentes.

El análisis estático y las pruebas automatizadas proporcionan evidencias complementarias sobre el estado del código. No obstante, sus resultados se encuentran limitados a las reglas configuradas en SonarQube Cloud y a los escenarios contemplados por las pruebas ejecutadas.


### 6.2.2. Reviews

Las revisiones de software son actividades de verificación estática que permiten examinar el código fuente y otros elementos del desarrollo para identificar errores, inconsistencias y posibles problemas antes de su integración. A diferencia de las pruebas dinámicas, estas actividades pueden realizarse sin ejecutar directamente las funcionalidades de la aplicación.

En AutoService, las revisiones del Backend se relacionan con el uso de Pull Requests en GitHub, el análisis de los cambios incorporados al repositorio y las verificaciones automáticas mediante GitHub Actions y SonarQube Cloud.

#### Tipos de revisión de software

Las revisiones pueden clasificarse según el nivel de formalidad y la participación de los desarrolladores.

| Tipo de revisión | Descripción |
|---|---|
| Code Review | Evaluación del código fuente para identificar errores, problemas de seguridad y dificultades de mantenimiento |
| Peer Review | Revisión realizada por otro desarrollador para evaluar los cambios propuestos |
| Walkthrough | Explicación del funcionamiento de un componente o solución para facilitar su comprensión y detectar posibles problemas |
| Inspection | Revisión formal basada en criterios previamente establecidos y en el registro de los defectos encontrados |
| Automated Code Review | Análisis mediante herramientas que detectan problemas de calidad, seguridad y cumplimiento de reglas de programación |

Estos mecanismos pueden complementarse entre sí. Las revisiones manuales permiten evaluar aspectos relacionados con la lógica y la organización del software, mientras que las herramientas automáticas facilitan la detección de problemas recurrentes y la verificación de criterios técnicos.

#### Revisión de cambios mediante Pull Requests

El control de versiones de AutoService se realiza mediante GitHub, utilizando ramas de desarrollo para organizar las modificaciones antes de integrarlas en `develop` y `main`.

Los Pull Requests permiten comparar los archivos modificados con la rama de destino, consultar el historial de commits y revisar los resultados de las verificaciones asociadas a cada cambio.

Durante este proceso pueden evaluarse los siguientes aspectos:

- **Correctitud:** correspondencia entre las modificaciones y el comportamiento esperado de la funcionalidad.
- **Legibilidad:** claridad de los nombres, métodos y estructuras utilizadas.
- **Mantenibilidad:** organización del código y reducción de duplicaciones innecesarias.
- **Seguridad:** validación de entradas, controles de acceso y protección de información sensible.
- **Integración:** compatibilidad de las modificaciones con los componentes existentes.
- **Pruebas:** resultados de las verificaciones automatizadas relacionadas con los cambios.

En el Backend se utilizaron Pull Requests para integrar modificaciones relacionadas con las pruebas automatizadas y la seguridad de las operaciones sobre vehículos.

Entre los cambios documentados se encuentran:

| Pull Request | Modificaciones principales |
|---|---|
| PR #25 | Incorporación de verificaciones relacionadas con el aislamiento de datos entre talleres y ampliación de pruebas automatizadas en `develop` |
| PR #27 | Integración en `main` de las validaciones de seguridad para restringir operaciones sobre vehículos pertenecientes a otros talleres |

Los cambios incorporados mediante estos Pull Requests permiten identificar las modificaciones realizadas y relacionarlas con las verificaciones ejecutadas durante la integración.

#### Revisión automatizada del código

Las revisiones del Backend también incluyen verificaciones automáticas mediante GitHub Actions y SonarQube Cloud.

GitHub Actions ejecuta el proceso de Continuous Integration, que comprende la restauración de dependencias, compilación de la solución y ejecución de pruebas automatizadas.

En la ejecución correspondiente a las modificaciones recientes del Backend se registraron los siguientes resultados:

| Indicador | Resultado |
|---|---|
| Pruebas automatizadas | 98 |
| Pruebas aprobadas | 98 |
| Pruebas fallidas | 0 |
| Estado del workflow | Success |

Estos resultados permiten comprobar que la solución compiló correctamente y que los escenarios incluidos en la suite de pruebas finalizaron sin errores.

Por su parte, SonarQube Cloud analiza el código fuente mediante reglas orientadas a identificar problemas de confiabilidad, mantenibilidad y seguridad.

El análisis del código nuevo de la rama `main` presentó un Quality Gate aprobado, con una cobertura del 91.07 % y sin problemas nuevos reportados.

Los indicadores específicos de SonarQube Cloud se presentan en el apartado 6.2.1.2. Code Quality & Code Security.

#### Revisión de validaciones y seguridad

Las modificaciones de seguridad del Backend incluyeron la revisión de las operaciones relacionadas con el registro y la administración de vehículos.

Uno de los aspectos evaluados fue la validación del identificador `CustomerId`, utilizado para establecer la relación entre un vehículo y su cliente.

También se revisaron las restricciones de acceso basadas en el `WorkshopId`, con el propósito de impedir operaciones sobre recursos pertenecientes a otros talleres.

Las comprobaciones incluyeron los siguientes escenarios:

- Rechazo de solicitudes con identificadores de cliente inválidos.
- Restricción del registro de vehículos asociados a clientes de otro taller.
- Restricción de consultas sobre vehículos que no pertenecen al taller autenticado.
- Rechazo de operaciones de actualización y eliminación sobre vehículos de otros talleres.
- Verificación de la conservación de los datos después de solicitudes rechazadas.

Estas condiciones fueron incorporadas en los escenarios automatizados del Backend. Entre ellos se evaluó el acceso de un usuario del taller `WS-02` a recursos asociados al taller `WS-01`.

Las pruebas permitieron comprobar el cumplimiento de las restricciones implementadas para los escenarios evaluados.

#### Registro de resultados

GitHub conserva el historial de los Pull Requests y los commits utilizados para integrar las modificaciones. Además, GitHub Actions registra los resultados de los workflows, mientras que SonarQube Cloud presenta los indicadores obtenidos durante el análisis estático.

Estas herramientas proporcionan información para consultar los cambios realizados, identificar ejecuciones fallidas y comprobar el estado de las verificaciones asociadas al código.

Las evidencias disponibles corresponden principalmente a revisiones de cambios mediante Pull Requests y verificaciones técnicas automatizadas. No se cuenta con registros específicos de sesiones formales de Inspection o Walkthrough, ni con actas individuales de revisión por pares.


## 6.3. Validation Interviews.

### 6.3.1. Diseño de Entrevistas.

<strong>SEGMENTO 1: Mecánicoos Independientes</strong>
<ol>
  <li>Después de ver la página de AutoService, ¿cuál seria tu comemtatio principal sobre el problema que resolvemos para talleres como el tuyo? ¿Qué elemento o frase de la página te llamó más la atención y por qué? 
</li>
  <li>Para crear una tarea de trabajo asignado por tu administrador, ¿Cómo empezarías, que necesitarías añadir o modificar de la plataforma?
</li>
  <li>Al añadir una tarea y elegir materiales del inventario, ¿es fácil? ¿Qué información del material necesitas ver sí o sí?</li>
  <li>Qué 3 indicadores del dashboard revisarías cada mañana? ¿Falta alguno?</li>
  <li>Si te falta una pieza en medio de una reparación, ¿qué funcionalidad del inventario te ayudaría más?</li>
  <li>¿Estarias dispuesto a pagar por un plan que ofrece el sistema? ¿Qué plan de precios (Gratis, Pro, Business) elegirías para tu taller?</li>
  <li>¿Qué fue lo más confuso y lo más útil? Si cambiaras una cosa, ¿qué sería?</li>

</ol>


<p><strong>SEGMENTO 2: Dueños de Talleres</strong></p>
<p><em>Este segmento evalúa el contexto del negocio, la percepción del Landing Page, la usabilidad de los flujos principales y la retroalimentación general sobre la solución propuesta.</em></p>
<ol>
  <li><strong>¿Podrías contarme brevemente cómo está organizado tu taller o empresa y qué tamaño tiene el equipo?</strong>
    <br><em>Evalúa:</em> Contexto organizacional y tamaño del negocio para validar los segmentos de mercado objetivo.</li>
  <li><strong>¿Qué herramienta(s) usan actualmente para gestionar clientes, vehículos y órdenes de trabajo?</strong>
    <br><em>Evalúa:</em> Competencia actual y hábitos de trabajo para identificar oportunidades de diferenciación.</li>
  <li><strong>¿Qué problema principal enfrentan al coordinar trabajos y comunicar el avance a los clientes?</strong>
    <br><em>Evalúa:</em> Validación del problema central que AutoService busca resolver.</li>
  <li><strong>¿Cuál crees que es el propósito principal del Landing Page de AutoService?</strong>
    <br><em>Evalúa:</em> Claridad del mensaje y propuesta de valor transmitida en el Landing Page.</li>
  <li><strong>¿Qué entendiste que ofrece AutoService?</strong>
    <br><em>Evalúa:</em> Comprensión de las funcionalidades y beneficios clave de la plataforma.</li>
  <li><strong>¿Te pareció claro cuál es el siguiente paso después de ver el Landing Page?</strong>
    <br><em>Evalúa:</em> Efectividad del Call to Action y claridad del funnel de conversión.</li>
  <li><strong>¿Qué parte del Landing Page te resultó más útil?</strong>
    <br><em>Evalúa:</em> Identificación de los elementos más valiosos para el usuario.</li>
  <li><strong>¿Qué parte del Landing Page te pareció confusa o difícil de entender?</strong>
    <br><em>Evalúa:</em> Detección de áreas de mejora en la comunicación y diseño del Landing Page.</li>
  <li><strong>¿Cómo describirías el proceso de registro o acceso a la aplicación?</strong>
    <br><em>Evalúa:</em> Intuición y facilidad del flujo de onboarding.</li>
  <li><strong>¿Te parece claro qué datos debes ingresar para iniciar sesión o registrarte?</strong>
    <br><em>Evalúa:</em> Claridad de los campos requeridos en el formulario de autenticación.</li>
  <li><strong>Si quisieras crear una orden de trabajo, ¿sabes qué información debes ingresar?</strong>
    <br><em>Evalúa:</em> Comprensión de los datos mínimos necesarios para crear una orden de trabajo.</li>
  <li><strong>¿Te resulta fácil identificar dónde agregar cliente, vehículo y servicio?</strong>
    <br><em>Evalúa:</em> Usabilidad de la navegación y jerarquía de información en la interfaz.</li>
  <li><strong>¿Puedes ver con claridad el estado actual de una orden de trabajo?</strong>
    <br><em>Evalúa:</em> Visibilidad y claridad del seguimiento de estados de las órdenes.</li>
  <li><strong>¿Quedó claro cómo se actualiza el progreso de un trabajo?</strong>
    <br><em>Evalúa:</em> Comprensión del flujo de actualización de tareas y su reflejo en el progreso.</li>
  <li><strong>¿Entendiste cómo se notifica al cliente sobre el avance del servicio?</strong>
    <br><em>Evalúa:</em> Claridad del sistema de notificaciones y comunicación con el cliente.</li>
  <li><strong>¿Qué aspecto cambiarías primero para que la aplicación sea más útil?</strong>
    <br><em>Evalúa:</em> Identificación de prioridades de mejora desde la perspectiva del dueño de taller.</li>
  <li><strong>¿Usarías AutoService si estuviera disponible hoy? ¿Por qué?</strong>
    <br><em>Evalúa:</em> Intención de uso y percepción general de valor de la solución.</li>
</ol>

### 6.3.2. Registro de Entrevistas.

#### EV01: Entrevista 1: Técnico Independiente

- **Nombre:** David Klisman Paredes
- **Edad:** 24
- **Residencia:** Lima, Surco 
- **Ocupación:** Técnico Mecánico Automotriz  
- **Fecha:** 2 de Noviembre de 2026  
- **Inicio:** 0:01
- **Duración:** 

**Link:**  
[Video EV01](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202217678_upc_edu_pe/IQA7Z4MwyJCQT5U_-UuRw-qFAdzxxU4kuwUxGcH8PyyYGmQ?e=GvBrhr&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

**Resumen:**
<p style="text-align: justify;">
El entrevistado, David, identificó que AutoService responde a la necesidad real de reducir el desorden operativo y la pérdida de tiempo en el taller mediante la gestión centralizada de tareas, órdenes de trabajo e inventario. Valoró positivamente el control y confianza que transmite la Landing Page, así como la estructura visual de la plataforma, y señaló como indicadores clave la cantidad de vehículos en el taller, las entradas programadas y los ingresos generados. Para responder mejor a la agilidad operativa diaria, propuso accesos directos o favoritos para crear órdenes, autocompletado en tareas repetitivas y consulta rápida del stock de repuestos, además de sugerir un modo oscuro y mejoras en inventario y compras; respecto a los planes, optaría primero por el gratuito para evaluar la herramienta según sus necesidades.
</p>

**Sugerencias del participante:**
<p style="text-align: justify;">
 Implementar modo oscuro y reforzar funcionalidades de gestión de inventario y compras.
</p>

**Evidencia:**

![Entrevista Tencnico Taller](../assets/images/chapter-6/validation-inter-m1.png)

---
#### EV02: Entrevista 2: Técnico Independiente

- **Nombre:** Antenor Ayala
- **Edad:** 32
- **Residencia:** Ayacucho, Huamanga
- **Ocupación:** Técnico Mecánico Automotriz  
- **Fecha:** 3 de noviembre de 2026  
- **Inicio:** 0:24 
- **Duración:** 8:40

**Link:**  
[Video EV02](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202217678_upc_edu_pe/IQBdFgL87OsURr3S0HD4V5dfAX_VfvxvHK8-jDIs5s20rhI?e=hY636B&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

**Resumen:**
<p style="text-align: justify;">
El participante Antenor mostró una percepción muy positiva de AutoService para responder a la necesidad real de organizar las tareas diarias, el inventario y el control de repuestos como complemento al trabajo manual, haciendo énfasis en que debe ser accesible para usuarios con poca experiencia digital. Destacó la utilidad de consultar inventarios y la interfaz atractiva, organizada e innovadora, pero planteó facilitar la ubicación exacta de piezas en el taller, el acceso rápido a proveedores ante falta de stock, una mayor difusión y simplificación para usuarios menos familiarizados con la tecnología, y ampliar el plan básico. En cuanto a planes, probaría primero una versión gratuita y migraría al plan Pro si percibe beneficios claros y confianza.
</p>

**Sugerencias del participante:**
<p style="text-align: justify;">
Mayor facilidad de acceso/difusión para usuarios con baja experiencia digital, ubicación exacta de piezas en el taller, acceso rápido a proveedores cuando no haya stock y ampliar funcionalidades del plan básico.
</p>


**Evidencia:**

![Entrevista Tencnico Taller](../assets/images/chapter-6/validation-inter-m2.png)

#### EV03: Entrevista 3: Técnico Independiente

- **Nombre:** Robinson Quispe
- **Edad:** 34
- **Residencia:** Ayacucho, Huamanga
- **Ocupación:** Técnico Mecánico Automotriz
- **Fecha:** 2 de noviembre de 2026  
- **Inicio:** 0:27
- **Duración:** 7:10

**Link:**  
[Video EV03](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202217678_upc_edu_pe/IQB_DlrBnlW_QKJTvMc4jaClAQOsXn6-eOK5YW0-fzrZx8A?e=hTHBg9&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

**Resumen:**
<p style="text-align: justify;">
Robinson señaló que AutoService atiende la necesidad real de organizar tareas, controlar el inventario, optimizar tiempos y asignar o supervisar el trabajo de los mecánicos dentro del taller. Consideró la plataforma intuitiva y amigable para gestionar mecánicos, revisar stock disponible, comprobar compatibilidad de repuestos con vehículos, seguir el avance de órdenes y recibir alertas automáticas de stock para prevenir faltantes, mencionando como indicadores principales el estado de vehículos en reparación, el inventario y las tareas pendientes. Elegiría el plan Pro por su volumen de trabajo, aunque sugirió sumar métricas de ingresos y facturación, aclarar el valor diferencial del plan Business y precisar el flujo operativo cuando se maneja un alto volumen de órdenes y vehículos.</p>

**Sugerencias del participante:**
<p style="text-align: justify;">
Incorporar métricas de ingresos y facturación, aclarar el valor diferencial del plan Business y detallar/optimizar el flujo ante alto volumen de órdenes.</p>

**Evidencia:**

![Entrevista Tencnico Taller](../assets/images/chapter-6/validation-inter-m3.png)

---
#### EV04: Entrevista 4: Administrador

- **Nombre y Apellido:** Juan Calisaya
- **Edad:** 30 años
- **Distrito de Residencia:** Santa Anita, Lima
- **Ocupación:** Propietario y Administrador de Taller Automotriz
- **Fecha:** 1 de noviembre de 2026
- **Inicio de la Entrevista:** 00:01
- **Duración:** 12:49

**URL del Video (Microsoft Stream):**  
[Video EV04](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241e299_upc_edu_pe/IQAKH0LwbS9hR6iCQO9yvjKpAQVicbqjpS3d1hd_KQnQm9o?e=3eALzP&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)



<p style="text-align: justify;">
Juan Calisaya es propietario y administrador de un taller automotriz que cuenta con cuatro colaboradores y atiende entre 15 y 20 vehículos por semana. Actualmente gestiona la información mediante registros manuales, hojas de cálculo en Excel y comunicación con clientes a través de WhatsApp.

Durante la validación, comprendió correctamente que AutoService es una solución orientada a la gestión digital de talleres automotrices, permitiendo centralizar la información de clientes, vehículos y órdenes de trabajo. Consideró que el Landing Page comunica adecuadamente la propuesta de valor y facilita la comprensión de los beneficios ofrecidos por la plataforma.

Respecto a la aplicación, destacó la facilidad del proceso de registro y la organización intuitiva de los módulos. Logró identificar sin dificultad los procesos de registro de clientes, vehículos y órdenes de trabajo, así como los mecanismos de asignación de tareas y seguimiento de servicios Asimismo, comprendió claramente los estados de avance de las órdenes de trabajo y el funcionamiento del sistema de notificaciones para mantener informados a los clientes.

Como sugerencia de mejora, propuso incorporar reportes de productividad y estadísticas operativas para apoyar la toma de decisiones dentro del taller. Finalmente, manifestó que
utilizaría AutoService debido a los beneficios relacionados con la centralización de la información, la mejora de la comunicación con los clientes y la optimización de los procesos
administrativos.
</p>

**Sugerencias del participante:**
<p style="text-align: justify;">
Incorporar reportes de productividad y estadísticas operativas para apoyar la toma de decisiones. Manifestó que
utilizaría AutoService debido a los beneficios relacionados con la centralización de la información, la mejora de la comunicación con los clientes y la optimización de los procesos
administrativos
</p>

**Evidencia:** 
![Entrevista Administrador](../assets/images/chapter-6/validation-inter-admin1.png)

---
#### EV05: Entrevista 5: Administrador

- **Nombre y Apellido:** Sebastián Rojas
- **Edad:** 24 años
- **Distrito de Residencia:** Villa El Salvador, Lima
- **Ocupación:** Administrador y Encargado de Logística de Taller Automotriz
- **Fecha:** 2 de noviembre de 2026
- **Inicio de la Entrevista:** 00:04
- **Duración:** 10:55

**URL del Video (Microsoft Stream):** 
[Video EV05](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241e299_upc_edu_pe/IQDAeIojk9-qRp0t-QPDNmzpAb58CmafSrSigXD0jIsM48U?e=nucE9d&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)


<p style="text-align: justify;">
Sebastián Rojas se desempeña como administrador y encargado de logística de un taller automotriz que atiende aproximadamente entre 15 y 20 vehículos por semana. Actualmente la gestión de información se realiza principalmente mediante hojas de cálculo en Excel, registros en WhatsApp y documentación física para respaldar procesos administrativos y operativos.

Durante la evaluación del Landing Page, identificó correctamente que AutoService busca digitalizar y optimizar la gestión de talleres automotrices mediante herramientas que permiten organizar clientes, vehículos, órdenes de trabajo y procesos internos. Consideró que la propuesta de valor es clara y que la plataforma puede contribuir a reducir errores relacionados con el manejo de información y la coordinación de actividades.

En la validación de la aplicación, destacó la simplicidad del proceso de registro y la facilidad para comprender el flujo de trabajo propuesto por el sistema. Logró identificar correctamente las etapas necesarias para registrar clientes, asociar vehículos y crear órdenes de trabajo. Asimismo, valoró positivamente la posibilidad de asignar tareas a los mecánicos, realizar seguimiento al avance de los servicios y mantener una visión centralizada de la operación del taller.

Respecto al monitoreo de servicios, comprendió cómo se actualizan los estados de las órdenes de trabajo y cómo los avances registrados por los colaboradores pueden utilizarse para informar a los clientes sobre el progreso de sus vehículos. Consideró que esta funcionalidad mejora la transparencia y facilita la comunicación entre el taller y sus clientes.

Como principal sugerencia de mejora, recomendó incorporar reportes avanzados relacionados con ingresos, productividad de colaboradores, rendimiento operativo y estadísticas para la toma de decisiones estratégicas. Finalmente, indicó que utilizaría AutoService debido a que ofrece una gestión más colaborativa, organizada y eficiente que las herramientas que emplea actualmente.
</p>

**Sugerencias del participante:**
<p style="text-align: justify;">
Incorporar reportes avanzados de ingresos, productividad de colaboradores, rendimiento operativo y estadísticas para decisiones estratégicas.
</p>

**Evidencia:** 
![Entrevista Administrador](../assets/images/chapter-6/validation-inter-admin2.png)


---
#### EV06: Entrevista 6: Administrador

- **Nombre y Apellido:** Jaime Ruiz
- **Edad:** 30 años
- **Distrito de Residencia:** Puno, Puno
- **Ocupación:** Dueño y Administrador de Taller Automotriz
- **Fecha:** 3 de noviembre de 2026
- **Inicio de la Entrevista:** 00:14
- **Duración:** 15:18

**URL del Video (Microsoft Stream):** 
[Video EV06](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241e299_upc_edu_pe/IQASv_VScko6S7Lj2qfoNu1NASDn0X3oJZCkGj95LjlQ0j8?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=FNLJy0)


<p style="text-align: justify;">
Jaime Ruiz es dueño y administrador de un taller automotriz ubicado en la ciudad de Puno. Su negocio atiende aproximadamente entre 15 y 20 vehículos por semana y cuenta con personal encargado de atención al cliente y actividades operativas relacionadas con el mantenimiento y reparación de vehículos. Actualmente, la gestión de la información se realiza principalmente mediante hojas de cálculo en Excel, comunicación por WhatsApp y registros manuales para el seguimiento de clientes y servicios.

Durante la validación del Landing Page, el entrevistado identificó correctamente que AutoService es una plataforma orientada a mejorar la gestión y organización de talleres automotrices. Comprendió que la solución permite realizar un seguimiento más eficiente de los vehículos, mejorar la comunicación con los clientes y optimizar el control de los procesos internos del negocio. Asimismo, destacó especialmente la funcionalidad relacionada con el seguimiento de órdenes de trabajo y el monitoreo del estado de los vehículos, ya que considera que los clientes valoran conocer el progreso de los servicios realizados.

Respecto a la aplicación web, indicó que el proceso de registro e inicio de sesión es sencillo, intuitivo y accesible para usuarios con conocimientos tecnológicos básicos. Señaló que los formularios presentan claramente la información requerida y permiten comprender fácilmente el flujo general de la plataforma.

Durante la evaluación de los módulos principales, Jaime logró identificar correctamente el proceso para registrar clientes, asociar vehículos y generar órdenes de trabajo. Comprendió que la plataforma permite almacenar información relevante del cliente, incluyendo datos de contacto, información del vehículo y detalles relacionados con las fallas o servicios solicitados. Asimismo, destacó la posibilidad de asignar mecánicos responsables y realizar un seguimiento detallado de cada trabajo realizado.

El entrevistado también valoró positivamente la organización de la información dentro de la plataforma, indicando que facilita el acceso a los datos de clientes recurrentes y contribuye a fortalecer la relación con ellos mediante un mejor control de los servicios realizados. Consideró que esta funcionalidad puede favorecer la fidelización de clientes y mejorar la calidad del servicio brindado por el taller.

En relación con el monitoreo de órdenes de trabajo, manifestó que los estados de avance son claros y permiten identificar rápidamente si un servicio se encuentra pendiente, en proceso o finalizado. Además, destacó que esta información facilita la supervisión del trabajo realizado por los colaboradores y mejora la coordinación interna del taller.

Respecto al flujo general de la aplicación, indicó que la estructura basada en clientes, vehículos y órdenes de trabajo resulta lógica y fácil de comprender. Consideró que la secuencia de operaciones refleja adecuadamente el proceso real que se sigue dentro de un taller automotriz y permite mantener un mejor control sobre cada servicio realizado.

Como sugerencia de mejora, propuso incorporar reportes de productividad y estadísticas relacionadas con los servicios ejecutados, con el objetivo de apoyar la toma de decisiones y proporcionar una visión más completa del desempeño del negocio. Consideró que este tipo de información sería valiosa para optimizar la gestión operativa y administrativa del taller.

Finalmente, Jaime Ruiz manifestó que utilizaría AutoService si estuviera disponible comercialmente, ya que considera que la plataforma le permitiría centralizar la información de clientes, colaboradores, vehículos y repuestos en un único sistema. Asimismo, destacó que la solución contribuiría a mejorar la comunicación con los clientes, reducir el tiempo destinado a tareas administrativas y aumentar la eficiencia de las operaciones diarias del taller.
</p>

**Evidencia:** 
![Entrevista Adminsitrador](../assets/images/chapter-6/validation-inter-admin3.png)

### 6.3.3. Evaluación según heurísticas.

## SITE o APP A EVALUAR
 
**AutoService** — Aplicación Web SaaS  
Plataforma de gestión operativa para talleres automotrices: administración de clientes, vehículos, órdenes de trabajo, tareas, inventario y seguimiento de ganancias, desarrollada por Inovatech.
 
---
 
## TAREAS A EVALUAR
 
El alcance de esta evaluación incluye la revisión de la usabilidad de las siguientes tareas:
 
**Landing Page - Aplicación Web**
1. Navegación entre secciones mediante la barra superior (Inicio, Funciones, Cómo funciona, Precios, Contacto)
2. Cambio de idioma de la landing page (español ↔ inglés)
3. Envío del formulario de contacto ("Comencemos con tu taller")
4. Acceso: Registro de un nuevo taller (pantalla "Registrar Taller")
5. Acceso: Inicio de sesión con cuenta existente
6. Dashborad: Consulta del resumen operativo (vehículos activos, pedidos, ingresos proyectados, ganancias semanales)
7. Gestión de Clientes: Registro de un nuevo cliente
8. Gestión de Clientes: Edición de un cliente existente
9. Gestión de Clientes: Eliminación de un cliente existente
10. Gestion de vehículso: Registro de un vehículo nuevo con asignación de propietario
 
**No están incluidas en esta versión de la evaluación las siguientes tareas:**
1. Gestión de órdenes de trabajo y asignación a mecánicos
2. Administración de inventario y piezas
3. Gestión de tareas internas del taller
4. Consulta y exportación de reportes de rendimiento
5. Configuración de perfil de taller y datos de facturación
---
 
## ESCALA DE SEVERIDAD
 
Los errores serán puntuados tomando en cuenta la siguiente escala de severidad:
 
| Nivel | Descripción |
|---|---|
| **1** | Problema superficial: puede ser fácilmente superado por el usuario o ocurre con muy poca frecuencia. No necesita ser arreglado a no ser que exista disponibilidad de tiempo. |
| **2** | Problema menor: puede ocurrir un poco más frecuentemente o es un poco más difícil de superar para el usuario. Se le debería asignar una prioridad baja resolverlo de cara al siguiente release. |
| **3** | Problema mayor: ocurre frecuentemente o los usuarios no son capaces de resolverlos. Es importante que sean corregidos y se les debe asignar una prioridad alta. |
| **4** | Problema muy grave: un error de gran impacto que impide al usuario continuar con el uso de la herramienta. Es imperativo que sea corregido antes del lanzamiento. |
 
---
 
## TABLA RESUMEN
 
| # | Problema | Escala de Severidad | Heurística / Principio Violado |
|---|---|---|---|
| 1 | Los modales de edición y eliminación de clientes muestran claves i18n sin traducir como texto visible, y los errores del sistema se exponen en inglés mediante alertas nativas del navegador | 4 | Usability: Ayuda a reconocer, diagnosticar y recuperarse de errores |
| 2 | La función de cambio de idioma (ES/EN) en la aplicación web está completamente no operativa: al seleccionar inglés, toda la interfaz permanece en español | 4 | Usability: Consistencia y estándares |
| 3 | El formulario de contacto de la landing page no valida el formato del correo electrónico y permite el envío exitoso con datos inválidos | 3 | Usability: Prevención de errores |
| 4 | El formulario de registro de clientes no valida campos obligatorios y permite crear registros completamente vacíos en el sistema | 3 | Usability: Prevención de errores |
| 5 | El campo "Propietario Cliente" en el formulario de vehículo nuevo no refleja visualmente el cliente seleccionado, permaneciendo en su estado placeholder | 3 | Usability: Visibilidad del estado del sistema |
| 6 | La pantalla de acceso a la plataforma no ofrece la función "Olvidé mi contraseña", bloqueando al usuario que pierde sus credenciales | 2 | Usability: Control y libertad del usuario |
| 7 | Las imágenes de producto embebidas en la landing page no se traducen al cambiar el idioma a inglés, mostrando contenido en español dentro de una interfaz en inglés | 2 | Usability: Consistencia y estándares |
| 8 | El dashboard mezcla formatos de moneda ($ y S/.) para el mismo contexto y muestra los días del eje X del gráfico de ganancias en inglés cuando la interfaz está en español | 2 | Usability: Coincidencia entre el sistema y el mundo real |
| 9 | El texto del panel izquierdo de la pantalla de registro se superpone sobre la imagen de fondo del vehículo, generando ilegibilidad en el contenido principal | 2 | Usability: Diseño estético y minimalista |
| 10 | La barra de navegación de la landing page no actualiza el ítem activo al hacer scroll entre secciones, solo "Inicio" mantiene el indicador de sección activa | 1 | Usability: Visibilidad del estado del sistema |
 
---
 
## DESCRIPCIÓN DE PROBLEMAS
 
---
 
### PROBLEMA #1: Modales con claves i18n sin traducir y errores técnicos expuestos al usuario
 
**Severidad:** 4
 
**Heurística violada:** Usabilidad — Ayuda a reconocer, diagnosticar y recuperarse de errores
 
**Problema:**
 
Al intentar **editar un cliente** desde la vista "Clientes registrados", el sistema despliega un modal cuyo título muestra la cadena sin traducir **`clientes.formulario.editarTítulo`** en lugar del texto legible correspondiente. El botón de confirmación también muestra la clave cruda **`clientes.formulario.actualizar`**. Simultáneamente, una alerta nativa del navegador proveniente de la URL interna de Azure (`witty-meadow-063b9d310.7.azurestaticapps.net dice: Error creating customer`) expone tanto la infraestructura técnica del sistema como un mensaje de error en inglés cuando la interfaz opera en español.
 
El mismo patrón se reproduce al intentar **eliminar un cliente**: el modal de confirmación muestra `clientes.eliminar.título`, `clientes.eliminar.descripción`, `clientes.eliminar.cancelar` y `clientes.eliminar.confirma` como texto literal, y la alerta del navegador muestra `Error deleting customer`. Ante este escenario, el usuario no puede comprender qué acción está a punto de confirmar, no sabe si la operación falló o tuvo éxito, y recibe información técnica irrelevante e incomprensible. La combinación de claves de traducción sin resolver y errores en idioma incorrecto impide completamente que el usuario lleve a cabo las operaciones de edición y eliminación.

<p align="center">
  <img src="../assets/images/chapter-6/heuristicas/1.png" alt="Problema 1" width="500"/>
  <br/><i>Evidencia de heurística 1 </i>
</p>
 
**Recomendación:**
 
Resolver de forma inmediata las claves de i18n faltantes en los archivos de traducción para todos los modales de la sección de clientes. Los mensajes de error deben reemplazarse por mensajes orientados al usuario en el idioma activo de la interfaz: por ejemplo, *"No se pudo actualizar el cliente. Intenta nuevamente."* Las alertas nativas del navegador (`window.alert`) deben eliminarse y reemplazarse por notificaciones visuales integradas en la interfaz (toasts o banners de error). La URL de Azure y cualquier detalle de infraestructura nunca deben ser visibles al usuario final.
 
---
 
### PROBLEMA #2: Función de cambio de idioma no operativa en la aplicación web
 
**Severidad:** 4
 
**Heurística violada:** Usabilidad — Consistencia y estándares
 
**Problema:**
 
La aplicación web ofrece un selector de idioma en la barra superior con las opciones **"ES ES"** y **"US EN"**. Al seleccionar la opción en inglés, el indicador visual cambia ("US EN" queda activo), generando en el usuario la expectativa de que la interfaz cambiará de idioma. Sin embargo, **toda la interfaz permanece completamente en español**: el sidebar muestra "Panel de control principal", "Clientes", "Vehículos", "Órdenes de trabajo", "Tareas", "Mecánica", "Inventario y piezas"; el panel principal muestra "Panel de control del taller", "Vehículos activos", "Pedidos activos", "Completado", "Ingresos proyectados". La función está presente en la interfaz pero no ejecuta ningún cambio real, lo que constituye una promesa rota al usuario. Un usuario angloparlante que acceda al sistema quedará sin ninguna opción funcional para comprender la plataforma. Adicionalmente, la etiqueta del selector en español aparece como "ES ES" en lugar de simplemente "ES", lo que sugiere un error de configuración en el propio componente.

 <p align="center">
  <img src="../assets/images/chapter-6/heuristicas/2.png" alt="Problema 2" width="500"/>
  <br/><i>Evidencia de heurística 2 </i>
</p>
 
**Recomendación:**
 
Implementar correctamente la integración del servicio de i18n en la aplicación web, asegurando que el cambio de idioma en el selector actualice reactivamente todos los textos de la interfaz. Mientras la función no esté operativa, retirar temporalmente el selector de idioma del panel de la aplicación para no generar expectativas falsas. Corregir la etiqueta duplicada "ES ES" a simplemente "ES". Validar que los archivos de traducción para inglés estén completos para todas las vistas del panel.
 
---
 
### PROBLEMA #3: El formulario de contacto de la landing page no valida el correo electrónico ni los campos requeridos
 
**Severidad:** 3
 
**Heurística violada:** Usabilidad — Prevención de errores
 
**Problema:**
 
El formulario de contacto de la landing page ("Comencemos con tu taller") presenta dos fallos críticos de validación que permiten el envío de datos inútiles para el equipo comercial. Primero, el campo **"Correo de trabajo"** acepta valores que no constituyen una dirección de correo válida: se comprobó que el valor `juanitoperez` (sin símbolo @ ni dominio) es aceptado sin ningún mensaje de error. Segundo, el formulario acepta el envío aunque existan campos marcados como requeridos sin completar, desplegando el mensaje **"¡Mensaje enviado! Nos pondremos en contacto pronto."** ante datos incompletos. El resultado es que el equipo de ventas puede recibir solicitudes sin correo de contacto válido, haciendo imposible el seguimiento del prospecto, que es el objetivo principal del formulario.

  <p align="center">
  <img src="../assets/images/chapter-6/heuristicas/3.1.png" alt="Problema 3.1" width="500"/>
</p>

<p align="center">
  <img src="../assets/images/chapter-6/heuristicas/3.2.png" alt="Problema 3.2" width="500"/>
  <br/><i>Evidencia de heurística 3 </i>
</p>
 
**Recomendación:**
 
Implementar validación de formato de correo electrónico con expresión regular estándar en el campo "Correo de trabajo", mostrando un mensaje inline claro antes del envío: *"Ingresa una dirección de correo válida (ej: nombre@empresa.com)."* Agregar validación de campos requeridos que bloquee el envío y resalte visualmente los campos faltantes con borde rojo y etiqueta de error. La validación debe ejecutarse tanto al salir de cada campo (on blur) como al hacer clic en "Enviar Mensaje".
 
---
 
### PROBLEMA #4: El formulario de registro de clientes permite crear entradas completamente vacías
 
**Severidad:** 3
 
**Heurística violada:** Usabilidad — Prevención de errores
 
**Problema:**
 
En la vista "Clientes registrados" de la aplicación web, el flujo de registro de un nuevo cliente no implementa validación de campos obligatorios. Al omitir todos los datos del formulario y confirmar el registro, el sistema crea un registro visible en la tabla con todas las columnas vacías (Nombre completo, ID/DNI, Correo electrónico, Teléfono) pero con los íconos de acción (editar y eliminar) activos. Esto genera entradas fantasma en la base de datos del taller que contaminan el listado de clientes, dificultan la búsqueda y pueden provocar errores en flujos subsecuentes como la asignación de vehículos o la creación de órdenes de trabajo vinculadas a ese cliente vacío.


 <p align="center">
  <img src="../assets/images/chapter-6/heuristicas/4.png" alt="Problema 4" width="500"/>
  <br/><i>Evidencia de heurística 4 </i>
</p>
 
**Recomendación:**
 
Marcar como obligatorios al menos los campos "Nombre completo" e "ID / DNI" en el formulario de nuevo cliente, e implementar validación que bloquee el envío si están vacíos, indicando visualmente los campos faltantes. Complementariamente, agregar validación de formato para el DNI (solo numérico, longitud específica según país) y para el correo electrónico si se ingresa. En el backend, agregar restricciones de integridad que rechacen registros sin nombre e identificación.
 
---
 
### PROBLEMA #5: El campo "Propietario Cliente" no refleja la selección realizada en el formulario de vehículo nuevo
 
**Severidad:** 3
 
**Heurística violada:** Usabilidad — Visibilidad del estado del sistema
 
**Problema:**
 
En el modal "Vehículo nuevo", el campo obligatorio **"Propietario Cliente \*"** se presenta como un dropdown con el placeholder "Seleccione un cliente". Tras seleccionar un cliente del listado, el campo debería actualizar su texto para mostrar el nombre del cliente seleccionado, confirmando visualmente al usuario que la asignación fue realizada. Sin embargo, el campo continúa mostrando el texto placeholder **"Seleccione un cliente"** incluso después de haber realizado la selección, sin ninguna retroalimentación visual que indique qué propietario quedó asignado. El usuario queda en un estado de incertidumbre sobre si la selección fue registrada, lo que puede llevar a intentar seleccionar nuevamente o a guardar el vehículo creyendo que el propietario está asignado cuando en realidad puede no estarlo.

  <p align="center">
  <img src="../assets/images/chapter-6/heuristicas/5.png" alt="Problema 5" width="500"/>
  <br/><i>Evidencia de heurística 5 </i>
</p>
 
**Recomendación:**
 
Corregir el binding reactivo del componente dropdown para que actualice el valor mostrado inmediatamente tras la selección del usuario. El campo debe reflejar el nombre completo del cliente elegido (ej.: "Carlos Ruiz") de forma instantánea. Adicionalmente, considerar agregar un ícono de verificación (✓) o resaltado visual al campo para confirmar que el valor fue capturado correctamente, dado que es un campo marcado como requerido.
 
---
 
### PROBLEMA #6: Ausencia de la función "Olvidé mi contraseña" en la pantalla de acceso
 
**Severidad:** 2
 
**Heurística violada:** Usabilidad — Control y libertad del usuario
 
**Problema:**
 
La pantalla de acceso a la plataforma ("Registrar Taller" / inicio de sesión) no ofrece ninguna opción de recuperación de contraseña. Un usuario que haya olvidado sus credenciales no tiene ningún camino disponible dentro de la aplicación para recuperar el acceso a su cuenta, quedando completamente bloqueado sin una salida de emergencia. En aplicaciones SaaS de gestión empresarial, donde el acceso puede ser crítico para la operación diaria de un taller, la ausencia de este mecanismo puede resultar en pérdida permanente de acceso a datos y en la necesidad de contactar soporte técnico para una acción que debería ser autoservicio.

   <p align="center">
  <img src="../assets/images/chapter-6/heuristicas/6.png" alt="Problema 6" width="500"/>
  <br/><i>Evidencia de heurística 6 </i>
</p>

**Recomendación:**
 
Implementar un flujo estándar de recuperación de contraseña: agregar un enlace "¿Olvidaste tu contraseña?" debajo del campo de contraseña en la pantalla de inicio de sesión, que redirija a una vista donde el usuario ingrese su correo registrado y reciba un enlace de restablecimiento por correo electrónico. La implementación debe incluir validación del correo ingresado y un mensaje de confirmación genérico por seguridad: *"Si ese correo está registrado, recibirás un enlace de recuperación en los próximos minutos."*
 
---
 
### PROBLEMA #7: Las imágenes de producto en la landing page no se traducen al cambiar el idioma
 
**Severidad:** 2
 
**Heurística violada:** Usabilidad — Consistencia y estándares
 
**Problema:**
 
Al cambiar el idioma de la landing page a inglés, los textos del navbar y secciones de la página se traducen correctamente ("Home", "Features", "How it Works", "Pricing", "Contact", "Start Free Trial"). Sin embargo, las **capturas de pantalla del producto** embebidas en la sección "Designed for simplicity and real workshop needs" siguen mostrando la interfaz en español: se puede leer claramente **"Gestión de Tareas"** en el screenshot del panel de administración de la aplicación. Esto rompe la coherencia de la experiencia en inglés y genera una disonancia visual que puede hacer dudar al visitante angloparlante sobre si el producto realmente soporta su idioma, afectando directamente la credibilidad de la propuesta de valor internacional del producto.

<p align="center">
  <img src="../assets/images/chapter-6/heuristicas/7.png" alt="Problema 7" width="500"/>
  <br/><i>Evidencia de heurística 7 </i>
</p>

 
**Recomendación:**
 
Preparar versiones alternativas de las capturas de pantalla del producto con la interfaz en inglés y cargarlas condicionalmente según el idioma activo de la landing. Dado que mantener múltiples sets de imágenes puede ser costoso, una alternativa es usar capturas con la interfaz ya en inglés (una vez que el Problema #2 sea resuelto) como versión única, ya que el producto debería operar correctamente en ambos idiomas.
 
---
 
### PROBLEMA #8: El dashboard mezcla formatos de moneda y muestra días del gráfico en inglés
 
**Severidad:** 2
 
**Heurística violada:** Usabilidad — Coincidencia entre el sistema y el mundo real
 
**Problema:**
 
El panel de control del taller presenta dos inconsistencias relacionadas con la localización de datos monetarios y temporales. Primero, la tarjeta de **"Ingresos proyectados"** muestra el valor en formato `$ 0,00` (usando el símbolo de dólar), mientras que la sección de **"Ganancias semanales"** muestra `S/. 0` (usando el símbolo de sol peruano). Al tratarse del mismo contexto financiero de un solo taller, la mezcla de dos monedas distintas genera confusión sobre en qué divisa opera el sistema. Segundo, el eje X del gráfico de ganancias semanales muestra los días de la semana en inglés: **FRI, SAT, SUN, MON, TUE, WED**, cuando toda la interfaz del dashboard está en español. Esta inconsistencia de idioma en un componente de datos afecta la credibilidad y profesionalidad de la herramienta ante el usuario final.

 <p align="center">
  <img src="../assets/images/chapter-6/heuristicas/8.png" alt="Problema 8" width="500"/>
  <br/><i>Evidencia de heurística 8 </i>
</p>
 
**Recomendación:**
 
Definir un único formato de moneda a nivel de configuración global de la aplicación, idealmente configurable por cada taller según su país (PEN para Perú, por defecto). Aplicar ese formato de manera consistente en todas las vistas monetarias. Para el gráfico de ganancias, configurar el componente de charting con la localización en español (o en el idioma activo de la app), de modo que los días se muestren como "VIE, SÁB, DOM, LUN, MAR, MIÉ" cuando el sistema opera en español.
 
---
 
### PROBLEMA #9: El texto del panel izquierdo de la pantalla de registro se superpone sobre la imagen de fondo
 
**Severidad:** 2
 
**Heurística violada:** Usabilidad — Diseño estético y minimalista
 
**Problema:**
 
La pantalla de acceso a la plataforma está dividida en dos paneles: el izquierdo contiene una imagen de fondo de vehículos con texto superpuesto ("Comience a gestionar su Taller" y el subtítulo explicativo), y el derecho contiene el formulario de registro o inicio de sesión. El texto del panel izquierdo se superpone visualmente con las partes más detalladas de la imagen de vehículos (capós, ventanas, carrocería de colores), generando bajo contraste y haciendo que el mensaje principal sea difícil de leer. La tipografía blanca sobre un fondo con múltiples tonos claros y oscuros no garantiza legibilidad consistente en todo el ancho del panel. Además, los bloques de texto parecen desalineados respecto al centro visual del panel, creando una composición desequilibrada.

  <p align="center">
  <img src="../assets/images/chapter-6/heuristicas/9.png" alt="Problema 9" width="500"/>
  <br/><i>Evidencia de heurística 9 </i>
</p>

 
**Recomendación:**
 
Aplicar una capa de superposición semitransparente oscura (`overlay`) sobre la imagen de fondo del panel izquierdo para garantizar contraste suficiente con el texto blanco (ratio mínimo WCAG 2.1 AA: 4.5:1). Alternativamente, añadir una sombra de texto (`text-shadow`) robusta sobre los títulos. Revisar también el alineamiento vertical y horizontal del texto para que quede centrado en el panel y no compita visualmente con los elementos más complejos de la fotografía de fondo.
 
---
 
### PROBLEMA #10: La barra de navegación de la landing page no actualiza el ítem activo al hacer scroll
 
**Severidad:** 1
 
**Heurística violada:** Usabilidad — Visibilidad del estado del sistema
 
**Problema:**
 
La barra de navegación superior de la landing page ("Inicio", "Funciones", "Cómo funciona", "Precios", "Contacto") mantiene el indicador de sección activa (subrayado azul) únicamente sobre el ítem **"Inicio"** independientemente de la sección de la página en la que se encuentre el usuario. Al hacer scroll hacia las secciones "Funciones", "Cómo funciona", "Precios" o "Contacto", el indicador no se desplaza para reflejar la posición actual de lectura del usuario. Esto priva al visitante de retroalimentación visual sobre su posición dentro de la página, lo cual es especialmente relevante en una landing page de una sola página (one-page) donde la navegación interna por anclas es el mecanismo principal de orientación.

<p align="center">
  <img src="../assets/images/chapter-6/heuristicas/10.png" alt="Problema 10" width="500"/>
  <br/><i>Evidencia de heurística 10 </i>
</p>
 
**Recomendación:**
 
Implementar detección de sección activa basada en la posición del scroll usando la API `IntersectionObserver`, que aplica la clase CSS activa al ítem del navbar cuya sección ancla esté actualmente en el viewport del usuario. Esta es la técnica estándar para este tipo de navegación y no requiere librerías externas. El indicador visual (subrayado o color) debe actualizarse de forma fluida conforme el usuario hace scroll entre secciones.


## 6.4. Auditoría de Experiencias de Usuario.

Como parte de la evaluación de experiencia de usuario, ShiftTech Solutions revisó los productos digitales de EnergyCore y recibió una auditoría de AutoService realizada por el equipo de Teralume.

### 6.4.1. Auditoría realizada.

Se realizó una evaluación exploratoria de EnergyCore, producto desarrollado por Teralume. La revisión comprendió la Landing Page, la aplicación web y la aplicación móvil Android. El objetivo fue identificar dificultades de navegación, claridad de la información y respuesta de la interfaz ante las acciones del usuario.

#### 6.4.1.1. Información del grupo auditado.

| Dato | Información |
|---|---|
| Startup | Teralume |
| Producto | EnergyCore |
| Grupo auditor | ShiftTech Solutions |
| Tipo de evaluación | Evaluación exploratoria de experiencia de usuario |
| Productos evaluados | Landing Page, aplicación web y aplicación móvil Android |
| Fecha de evaluación | 08/11/2026 |
| Entorno móvil | Emulador Android Pixel 6 |
| Recursos facilitados | Enlaces de la Landing Page y aplicación web, APK y reporte del proyecto |

#### 6.4.1.2. Cronograma de auditoría realizada.

La auditoría comprendió la revisión del material proporcionado y la exploración de los productos digitales de EnergyCore.

| Actividad | Fecha | Estado |
|---|---|---|
| Revisión del reporte y de los recursos proporcionados por Teralume | 08/11/2026 | Realizada |
| Evaluación de la Landing Page | 08/11/2026 | Realizada |
| Evaluación de la aplicación web | 08/11/2026 | Realizada |
| Evaluación de la aplicación móvil Android | 08/11/2026 | Realizada |
| Consolidación de hallazgos y recomendaciones | 08/11/2026 | Realizada |

#### 6.4.1.3. Contenido de auditoría realizada.

La evaluación se centró en la navegación, la claridad de los mensajes y la correspondencia entre las acciones disponibles y la información presentada. Durante la revisión web se creó una sede, una habitación y un dispositivo con datos de prueba. Posteriormente, se comprobó que estos registros también fueran visibles en la aplicación móvil con la misma cuenta.

| ID | Producto | Hallazgo | Prioridad | Recomendación |
|---|---|---|---|---|
| L-01 | Landing Page | No se identificó un enlace visible al acuerdo de servicio o a los términos y condiciones. | Media | Incorporar un enlace visible a las condiciones del servicio. |
| L-02 | Landing Page | Los botones de los planes conducen al inicio de sesión sin mostrar cuál fue el plan seleccionado. | Baja | Comprobar si la selección se conserva después del acceso y comunicar al usuario el siguiente paso. |
| W-01 | Aplicación web | Al intentar crear una sede sin nombre, se muestra un mensaje genérico que no indica qué campo debe corregirse. | Media | Identificar el campo obligatorio y mostrar un mensaje de validación claro dentro del formulario. |
| W-02 | Aplicación web | La vista de consumo sugiere asignar dispositivos a habitaciones aunque ya existe una asignación y no hay lecturas. | Baja | Diferenciar la ausencia de dispositivos asignados de la ausencia de lecturas de consumo. |
| M-01 | Aplicación móvil | La pestaña de habitaciones aparece truncada y su nombre sugiere una consulta de consumo, aunque permite administrar habitaciones. | Media | Utilizar una etiqueta breve y descriptiva, como «Habitaciones», y comprobar su presentación en diferentes tamaños de pantalla. |
| M-02 | Aplicación móvil | El botón flotante «Nueva alerta» se superpone a parte del contenido de una tarjeta de notificación. | Baja | Ajustar la ubicación del botón o reservar espacio para evitar que cubra el contenido. |

La Landing Page presenta la propuesta de valor y respondió al cambio de idioma. En la aplicación web se registraron la sede, habitación y dispositivo de prueba, que también se visualizaron en la aplicación móvil.

![Superposición del botón Nueva alerta en EnergyCore móvil](../assets/images/chapter-6/movil-alertas.png)

*Figura: Superposición del botón «Nueva alerta» sobre una notificación.*

![Etiqueta truncada de la pestaña de habitaciones en EnergyCore móvil](../assets/images/chapter-6/movil-etiqueta-habitaciones.png)

*Figura: Etiqueta truncada en la sección de habitaciones.*


### 6.4.2. Auditoría recibida.

Teralume realizó una evaluación heurística de la experiencia pública de AutoService. La revisión examinó la navegación de la Landing Page, el acceso a la aplicación web y la claridad de los elementos de la interfaz.

#### 6.4.2.1. Información del grupo auditor.

| Dato | Información |
|---|---|
| Startup auditora | Teralume |
| Producto del grupo auditor | EnergyCore |
| Producto evaluado | AutoService |
| Tipo de evaluación | Inspección heurística de usabilidad, diseño inclusivo y arquitectura de información |
| Productos evaluados | Landing Page y acceso público a la aplicación web |
| Fecha de evaluación | 08/11/2026 |
| Entorno de evaluación | Microsoft Edge 157 en escritorio y vista móvil emulada |

La revisión abarcó la selección de planes, el acceso a la demostración, la navegación móvil, el cambio de idioma y las opciones públicas de inicio de sesión y seguimiento.

#### 6.4.2.2. Cronograma de auditoría recibida.

El equipo auditor registró la inspección el 8 de noviembre de 2026. Durante la sesión se recorrieron las interfaces públicas, se repitieron las interacciones observadas y se revisaron el foco de teclado y los nombres accesibles de los controles.

| Actividad | Fecha | Estado |
|---|---|---|
| Inspección de la Landing Page y del acceso público | 08/11/2026 | Realizada |
| Registro de hallazgos y recomendaciones | 08/11/2026 | Realizada |
| Recepción del informe de auditoría | 08/11/2026 | Recibido |

#### 6.4.2.3. Contenido de auditoría recibida.

Teralume identificó cinco hallazgos relacionados con la correspondencia entre los botones y sus destinos, la accesibilidad de los controles y la facilidad para localizar información. La severidad corresponde a la valoración asignada por el equipo auditor.

| ID | Hallazgo | Severidad | Principio asociado | Recomendación |
|---|---|---|---|---|
| AS-01 | Los botones de los planes Free y Business devuelven al visitante al inicio de la Landing Page. | 3 | Correspondencia entre la acción y el resultado. | Enlazar cada botón con la acción que anuncia: registro o contacto de ventas. |
| AS-02 | El campo de contraseña se identifica mediante puntos en el árbol de accesibilidad y su etiqueta visible no enfoca la entrada. | 3 | Diseño inclusivo y experiencia comparable. | Asociar la etiqueta con el campo de entrada en ambos idiomas. |
| AS-03 | El menú móvil de la Landing Page no ofrece un enlace explícito de inicio de sesión. | 2 | Facilidad para encontrar una ruta. | Incorporar un acceso de inicio de sesión en el menú móvil. |
| AS-04 | La sección que anuncia una demostración muestra contenido pendiente. | 2 | Utilidad del contenido anunciado. | Publicar una demostración accesible o presentar materiales disponibles. |
| AS-05 | Al seleccionar español en el acceso web, el idioma principal declarado por el documento permanece en inglés. | 2 | Diseño inclusivo y comunicación del idioma. | Actualizar el idioma declarado según la selección del usuario. |

La inspección también confirmó que el enlace para clientes del taller conduce al portal de seguimiento y que la búsqueda sin código muestra una indicación sobre el dato faltante. La apertura de las pantallas de registro y recuperación verificó su navegación, pero no el resultado de sus procesos.

![Botones de planes en la Landing Page de AutoService](../assets/images/chapter-6/auditoria-teralume/figura-01.png)

*Figura: Planes revisados durante la auditoría de Teralume. Fuente: informe de auditoría recibido.*

![Nombre accesible del campo de contraseña](../assets/images/chapter-6/auditoria-teralume/figura-04.png)

*Figura: Inspección del nombre accesible del campo de contraseña. Fuente: informe de auditoría recibido.*

![Menú móvil de la Landing Page](../assets/images/chapter-6/auditoria-teralume/figura-05.png)

*Figura: Menú de navegación en la vista móvil. Fuente: informe de auditoría recibido.*

![Sección de demostración de AutoService](../assets/images/chapter-6/auditoria-teralume/figura-06.png)

*Figura: Contenido de la sección de demostración durante la evaluación. Fuente: informe de auditoría recibido.*

![Acceso web de AutoService en español](../assets/images/chapter-6/auditoria-teralume/figura-07.png)

*Figura: Pantalla de acceso con español seleccionado. La observación sobre el idioma declarado se obtuvo mediante inspección del navegador. Fuente: informe de auditoría recibido.*

#### 6.4.2.4. Resumen de modificaciones para subsanar hallazgos.

El equipo identificó las siguientes acciones a partir de las recomendaciones recibidas. El estado de su implementación requiere comprobación.

| Hallazgo | Modificación propuesta | Estado |
|---|---|---|
| AS-01 | Configurar los destinos de los botones de planes de acuerdo con la acción ofrecida. | Completado / Fuera del alcance TB2 |
| AS-02 | Asociar correctamente la etiqueta de contraseña con su campo en español e inglés. | Completado / Fuera del alcance TB2 |
| AS-03 | Agregar un enlace explícito de inicio de sesión al menú móvil de la Landing Page. | Pendiente de comprobación. |
| AS-04 | Incorporar una demostración funcional o ajustar la sección para mostrar contenido disponible. | Pendiente de comprobación. |
| AS-05 | Sincronizar el idioma principal declarado por la página de acceso con el idioma seleccionado. | Pendiente de comprobación. |
