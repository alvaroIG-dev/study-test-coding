# Investigación exhaustiva: todos los tipos de test de software

> Documento de referencia completo, agnóstico al lenguaje, sobre testing de software. Sirve tanto para aprendizaje como para consulta profesional.

---

## Índice

1. [Fundamentos del testing](#1-fundamentos-del-testing)
2. [Taxonomía completa de tipos de test](#2-taxonomía-completa-de-tipos-de-test)
3. [Herramientas y frameworks por lenguaje](#3-herramientas-y-frameworks-por-lenguaje)
4. [Buenas prácticas y anti-patrones](#4-buenas-prácticas-y-anti-patrones)
5. [Tendencias y futuro](#5-tendencias-y-futuro)
6. [Tabla resumen final](#6-tabla-resumen-final)
7. [Glosario](#7-glosario)
8. [Fuentes y referencias](#8-fuentes-y-referencias)

---

## 1. Fundamentos del testing

### 1.1. Qué es el testing y por qué importa

El testing de software es el proceso de **verificar y validar** que un sistema cumple con los requisitos, funciona correctamente y está libre de defectos. Implica ejecutar un programa (o parte de él) con la intención de encontrar errores y aportar confianza en su calidad.

**¿Verificación vs. validación?**

| Concepto | Pregunta que responde | Enfoque |
|---|---|---|
| **Verificación** | "¿Estamos construyendo el producto correctamente?" | Cumple especificaciones, estándares y diseño |
| **Validación** | "¿Estamos construyendo el producto correcto?" | Satisface las necesidades reales del usuario |

**¿Por qué importa?**
- **Coste exponencial del defecto**: un bug cuesta mucho más arreglarlo en producción que en desarrollo. El testing temprano reduce ese coste de forma drástica.
- **Confianza y mantenibilidad**: una suite de tests permite refactorizar sin miedo y documenta el comportamiento esperado.
- **Seguridad y fiabilidad**: en sistemas críticos (salud, finanzas, transporte) el testing es una exigencia regulatoria y de responsabilidad.
- **Reputación y negocio**: los fallos en producción erosionan la confianza del cliente y generan pérdidas económicas.

### 1.2. Principios clave

#### Principios F.I.R.S.T. (para tests unitarios)

| Letra | Principio | Descripción |
|---|---|---|
| **F** | Fast | Deben ejecutarse rápido, en milisegundos. |
| **I** | Independent | No deben depender unos de otros ni de orden de ejecución. |
| **R** | Repeatable | Mismo resultado en cualquier entorno o máquina. |
| **S** | Self-validating | Pasan o fallan por sí solos, sin inspección manual. |
| **T** | Timely | Se escriben en el momento oportuno (idealmente antes, TDD). |

#### La pirámide de test (Mike Cohn)

```
        /\        E2E / UI  (pocos, lentos, caros)
       /  \
      /    \     Integración (medios)
     /------\
    /        \   Unitarios (muchos, rápidos, baratos)
   /----------\
```

La pirámide establece que debe haber **muchos tests unitarios**, **menos tests de integración** y **pocos tests end-to-end**. Su objetivo es optimizar el equilibrio entre velocidad, coste y confianza.

#### El trofeo de test (Kent C. Dodds)

Evolución de la pirámide centrada en el frontend moderno:

```
          E2E
       Integración
    Unitarios (pocos)
   Static (linting, tipos) — la base más amplia
```

El trofeo prioriza los **tests de integración** sobre los unitarios puros, y añade una base amplia de **análisis estático** (linting, chequeo de tipos) por ser lo más barato y rápido.

### 1.3. Conceptos básicos

| Concepto | Definición |
|---|---|
| **Caso de prueba (test case)** | Conjunto de condiciones y entradas que verifican un comportamiento concreto. |
| **Suite de test** | Colección de casos de prueba agrupados por funcionalidad o módulo. |
| **Fixture** | Estado o datos predefinidos que se preparan antes de ejecutar un test. |
| **Assertion (aserción)** | Comprobación explícita de que el resultado real coincide con el esperado. |
| **Cobertura (coverage)** | Porcentaje de código (líneas, ramas, funciones) ejercitado por los tests. |
| **Doble de prueba (test double)** | Objeto que sustituye a una dependencia real en un test. |
| **Mock** | Doble que registra las interacciones y permite verificar que se llamó con ciertos argumentos. |
| **Stub** | Doble que devuelve respuestas predefinidas sin lógica real. |
| **Spy** | Envoltorio de un objeto real que registra sus llamadas. |
| **Fake** | Implementación simplificada pero funcional (p. ej. BD en memoria). |
| **Dummy** | Objeto que solo rellena parámetros y nunca se usa realmente. |
| **SUT (System Under Test)** | Componente o sistema que se está probando. |
| **Happy path / edge case** | Caso ideal vs. caso límite o inusual. |
| **Regresión** | Defecto introducido al cambiar código que ya funcionaba. |

---

## 2. Taxonomía completa de tipos de test

Los tipos de test se pueden clasificar desde múltiples ejes. A continuación se desarrolla cada categoría y, al final de cada bloque, se incluye su tabla comparativa.

### 2.1. Por alcance / nivel

#### 2.1.1. Test unitario (unit test)
Verifica la unidad más pequeña de código (función, método, clase) de forma aislada. En la práctica moderna, las unidades simples colaboran con objetos reales, y **solo se aíslan con dobles las fronteras externas o lentas** (BD, red, sistema de archivos), no todas las dependencias.
- **Propósito**: validar lógica interna y detectar errores en el punto exacto.
- **Cuándo**: siempre; es la base de la pirámide.
- **Velocidad**: milisegundos. **Coste**: bajo.

#### 2.1.2. Test de integración (integration test)
Verifica que varias unidades o módulos funcionan correctamente juntos, incluyendo sus interacciones reales (BD, red, sistema de archivos).
- **Propósito**: detectar fallos en las interfaces y contratos entre componentes.
- **Cuándo**: cuando se conectan módulos, servicios, o accesos a infraestructura.
- **Velocidad**: segundos. **Coste**: medio.

#### 2.1.3. Test de sistema (system test)
Prueba el sistema completo integrado contra los requisitos, en un entorno lo más parecido a producción posible.
- **Propósito**: validar que el sistema global cumple especificaciones.
- **Cuándo**: al final de la integración de todos los componentes.
- **Velocidad**: minutos. **Coste**: alto.

#### 2.1.4. Test end-to-end (E2E)
Simula el recorrido completo del usuario a través de toda la aplicación (frontend + backend + BD), desde la interfaz.
- **Propósito**: validar flujos de negocio completos.
- **Cuándo**: para los flujos críticos de usuario.
- **Velocidad**: minutos. **Coste**: alto y frágil.

#### 2.1.5. Test de aceptación (UAT)
Valida que el sistema satisface los criterios de aceptación del negocio/cliente. Realizado por o con el usuario final.
- **Propósito**: confirmar que el producto cumple lo contratado.
- **Cuándo**: antes de la entrega o liberación.
- **Velocidad**: variable. **Coste**: alto (implica al negocio).

#### 2.1.6. Test de humo (smoke test)
Conjunto mínimo de tests que verifican que las funciones críticas básicas no están "en llamas".
- **Propósito**: decidir rápidamente si una build es estable para probar más.
- **Cuándo**: tras cada build/despliegue.
- **Velocidad**: segundos. **Coste**: bajo.

#### 2.1.7. Test de sanidad (sanity test)
Verificación rápida de que una corrección concreta funciona sin romper lo básico, antes de pasar a tests más profundos.
- **Propósito**: comprobar racionalidad de un cambio puntual.
- **Cuándo**: tras un fix o un cambio pequeño.
- **Velocidad**: segundos. **Coste**: bajo.

#### 2.1.8. Test de regresión (regression test)
Vuelve a ejecutar tests ya existentes para asegurar que un cambio no ha roto funcionalidad previa.
- **Propósito**: detectar regresiones.
- **Cuándo**: en cada cambio de código (idealmente automatizado en CI).
- **Velocidad**: según suite. **Coste**: medio.

#### 2.1.9. Test de componente / módulo (component / module test)
Prueba un componente o módulo lógico de forma aislada del resto del sistema, sustituyendo los módulos vecinos por dobles. Es el escalón entre el unitario y el de integración.
- **Propósito**: validar un agregado funcional (un servicio, un submódulo) sin arrastrar todo el sistema.
- **Cuándo**: cuando el componente tiene responsabilidad propia y dependencias internas.
- **Velocidad**: milisegundos-segundos. **Coste**: bajo-medio.

**Tabla comparativa — por alcance:**

| Tipo | Definición | Propósito | Cuándo | Pros | Contras | Coste | Velocidad |
|---|---|---|---|---|---|---|---|
| Unitario | Aísla la unidad mínima | Validar lógica interna | Siempre | Rápido, preciso, barato | No detecta fallos de integración | Bajo | ms |
| Integración | Une módulos/deps reales | Detectar fallos de contrato | Al conectar componentes | Detecta incompatibilidades | Más lento y complejo | Medio | s |
| Sistema | Sistema completo vs. requisitos | Validar el todo | Final de integración | Cobertura global | Caro, difícil de aislar fallos | Alto | min |
| E2E | Flujo de usuario completo | Validar negocio | Flujos críticos | Máxima confianza | Muy frágil y lento | Alto | min |
| Aceptación (UAT) | Criterios de negocio | Confirmar entrega | Pre-liberación | Alinea con el cliente | Implica usuarios, subjetivo | Alto | var |
| Humo | Mínimo de críticas | Estabilidad de build | Cada build | Muy rápido | Cobertura mínima | Bajo | s |
| Sanidad | Fix concreto | Racionalidad del cambio | Tras un fix | Rápido | Alcance limitado | Bajo | s |
| Regresión | Re-ejecutar suite | Detectar roturas | Cada cambio | Protege lo existente | Crece con el tiempo | Medio | var |
| Componente | Aísla un módulo lógico | Validar agregado funcional | Entre unitario e integración | Equilibra granularidad | Requiere modelar fronteras | Bajo-Medio | ms-s |

> **Nota — dónde termina cada nivel**: la frontera entre *Sistema*, *E2E* y *UAT* suele confundirse. *Sistema* valida el sistema integrado frente a las **especificaciones** (funcionales y no funcionales), sin exigir un recorrido real de usuario. *E2E* enfatiza el **recorrido real del usuario** a través de la UI/canales reales (de punta a punta). *UAT* añade el **juicio del negocio/cliente** sobre si el producto cumple sus criterios de aceptación. Son complementarios, no equivalentes.

### 2.2. Por enfoque de conocimiento

| Tipo | Definición | Ventajas | Limitaciones | Ejemplo |
|---|---|---|---|---|
| **Caja blanca (white-box)** | Se prueba conociendo la estructura interna y el código | Detecta caminos no cubiertos, ramas, bucles | Requiere conocimiento del código; no detecta requisitos faltantes | Test unitario con cobertura de ramas |
| **Caja negra (black-box)** | Se prueba solo a través de entradas/salidas, sin ver el interior | Validación desde la perspectiva del usuario | No garantiza cobertura interna | Test E2E, UAT |
| **Caja gris (gray-box)** | Combina ambas: se conocen detalles parciales del interior | Equilibra profundidad y realismo | Requiere cierto acceso al código | Test de integración, pruebas de APIs con logs |

### 2.3. Por propósito: funcionales vs. no funcionales

#### Test funcionales
Verifican **qué hace** el sistema (comportamiento, reglas de negocio). Ejemplos: validar que "al pulsar *Comprar* se crea un pedido".

#### Test no funcionales
Verifican **cómo lo hace** el sistema (calidades de servicio):

| Subtipo | Qué valida | Métricas típicas |
|---|---|---|
| **Rendimiento** | Velocidad y respuesta del sistema | Tiempo de respuesta, throughput |
| **Carga** | Comportamiento bajo carga esperada | Latencia con N usuarios |
| **Estrés** | Límite de ruptura y recuperación | Punto de quiebre, degradación |
| **Spike** | Picos repentinos de carga | Respuesta ante ráfagas bruscas |
| **Volumen/Flood** | Comportamiento con grandes volúmenes de datos | Gestión de millones de registros |
| **Escalabilidad** | Capacidad de crecer (up/out) sin degradarse | Rendimiento al añadir recursos |
| **Estabilidad/Soak** | Comportamiento sostenido en el tiempo | Fugas de memoria, degradación |
| **Recuperación** | Capacidad de recuperarse tras un fallo | Tiempo de recuperación (RTO) |
| **Failover** | Conmutación a respaldo en alta disponibilidad | Tiempo de conmutación, pérdida de datos |
| **Seguridad** | Vulnerabilidades y accesos no autorizados | OWASP Top 10, inyección, XSS, CSRF |
| **Penetración** | Explotación activa y controlada para hallar brechas | Vectores de ataque, severidad (CVSS) |
| **Usabilidad** | Facilidad de uso real por personas | Tiempo de tarea, tasa de error |
| **Accesibilidad** | Uso por personas con discapacidad | WCAG 2.x, lector de pantalla |
| **Compatibilidad** | Funcionamiento en distintos entornos | Navegadores, SO, dispositivos |
| **Interoperabilidad** | Intercambio correcto con otros sistemas | Protocolos, formatos, APIs externas |
| **Conformidad/Cumplimiento** | Apego a estándares y normativas | ISO, PCI-DSS, GDPR, HIPAA |
| **Internacionalización/Localización** | Adaptación a idiomas y regiones | i18n, l10n, formatos, RTL |

### 2.4. Por metodología

| Metodología | Definición | Cuándo usarla | Ejemplo de herramientas |
|---|---|---|---|
| **TDD (Test-Driven Development)** | Escribir el test antes del código, y refactorizar (rojo-verde-refactor) | Lógica de negocio, librerías | JUnit, pytest, Jest |
| **BDD (Behavior-Driven Development)** | Describir comportamiento en lenguaje natural (Given/When/Then) | Alinear negocio y desarrollo | Cucumber, SpecFlow, Behave |
| **ATDD (Acceptance TDD)** | Definir criterios de aceptación como tests antes de implementar | Definir "hecho" con el cliente | Cucumber, Fitnesse |
| **Testing exploratorio** | Aprendizaje + diseño + ejecución simultáneos, sin guion rígido | Descubrir bugs imprevistos | Sesiones con charters, mind maps |
| **Property-based testing** | Verificar propiedades invariantes sobre datos generados aleatoriamente | Algoritmos, serialización, parsers | QuickCheck, Hypothesis, fast-check |
| **Mutation testing** | Introducir mutaciones al código y comprobar si los tests las detectan | Medir calidad de la suite | PIT, Stryker, mutmut |
| **Snapshot testing** | Comparar la salida serializada con una instantánea guardada | UI, configs, respuestas estables | Jest snapshots |
| **Fuzz testing** | Enviar entradas aleatorias o malformadas para hallar crashes | Parsers, protocolos, seguridad | AFL, libFuzzer, go-fuzz |
| **Monkey testing** | Acciones pseudoaleatorias sobre la app sin casos definidos | Hallar estados inesperados en UI | Android Monkey, Chaos Monkey |
| **Metamorphic testing** | Verifica relaciones entre las salidas de varias ejecuciones (relaciones metamórficas), sin oráculo exacto | Sistemas sin oráculo fiable: IA/ML, cálculo científico, motores SQL | Chrysalis, GeMTest, SQLancer; Hypothesis/fast-check/proptest |

### 2.5. Por estado de ejecución

| Tipo | Definición | Ejemplos | Coste |
|---|---|---|---|
| **Estático** | Analiza el código **sin ejecutarlo** | Linting (ESLint, Pylint), análisis estático (SonarQube, Semgrep), chequeo de tipos (TypeScript, mypy), revisión de código (code review) | Muy bajo, inmediato |
| **Dinámico** | Ejecuta el código para observar su comportamiento | Unitarios, integración, E2E, fuzzing | Variable |

### 2.6. Casos especiales

| Tipo | Definición | Cuándo usarlo |
|---|---|---|
| **Contract testing** | Verifica los contratos entre consumidor y proveedor de una API | Microservicios, integraciones entre equipos (Pact) |
| **Visual/UI testing** | Detecta regresiones visuales comparando capturas de pantalla | Interfaces, sistemas de diseño (Percy, Chromatic) |
| **A/B testing** | Compara dos variantes con usuarios reales para decidir por datos | Experimentos de producto (no es "testing" clásico) |
| **Chaos engineering** | Provoca fallos controlados en producción para probar resiliencia | Sistemas distribuidos (Chaos Monkey, Litmus) |
| **Canary/Release testing** | Libera una versión a un subconjunto de usuarios y monitoriza | Despliegues progresivos (Argo Rollouts, Flagsmith) |
| **Golden master / Characterization** | Captura la salida del sistema actual como "verdad" y compara tras refactorizar | Sistemas heredados sin tests (Approval Tests) |

> **Nota — contract testing y contratos dirigidos por el consumidor**: en arquitecturas de microservicios, Pact (o herramientas equivalentes) implementa *consumer-driven contracts*: el **consumidor** define y publica el contrato que espera del proveedor, y el **proveedor** lo verifica contra su implementación en CI. Esto permite desplegar servicios de forma independiente detectando incompatibilidades de contrato **antes** de que lleguen a producción, sin necesidad de montar entornos de integración completos.

### 2.7. Otras categorías y tipos complementarios

#### 2.7.1. Fases de aceptación: Alpha y Beta
| Tipo | Definición | Quién | Entorno |
|---|---|---|---|
| **Alpha testing** | Aceptación interna del producto casi final, antes de salir al público | Equipo interno / QA | Laboratorio controlado |
| **Beta testing** | Aceptación con usuarios reales externos en un entorno semi-real | Usuarios beta | Campo / pre-producción |

#### 2.7.2. Específicos de dominio técnico
| Tipo | Definición | Cuándo usarlo |
|---|---|---|
| **API testing** | Prueba directa de los contratos de una API (REST, GraphQL, gRPC) verificando métodos, códigos, esquemas y autenticación | Backends, microservicios, integraciones (Postman, RestAssured, Supertest) |
| **Database testing** | Valida integridad de datos, esquema, restricciones, procedimientos y triggers | Migraciones, cambios de esquema, consistencia de datos |
| **Migration testing** | Verifica que la migración de datos/esquema se aplica y revierte correctamente sin pérdida | Actualizaciones, refactorización de BD (Flyway, Alembic) |

#### 2.7.3. Ciclo de despliegue y configuración
| Tipo | Definición | Cuándo usarlo |
|---|---|---|
| **Installation/Deployment testing** | Verifica instalación, desinstalación, actualización y rollback del producto | Antes de liberar, en el pipeline de release |
| **Configuration testing** | Valida el sistema bajo distintas configuraciones (SO, hardware, parámetros) | Software multi-entorno o multi-tenant |
| **Backward compatibility testing** | Asegura que una versión nueva funciona con datos, APIs o clientes antiguos | Actualizaciones con usuarios existentes |

#### 2.7.4. Enfoques transversales
| Tipo | Definición | Nota |
|---|---|---|
| **Positive testing** | Verifica el comportamiento con entradas válidas | El camino esperado |
| **Negative testing** | Verifica el manejo de errores con entradas inválidas o ausentes | Igual de importante que el positivo |
| **Ad-hoc testing** | Pruebas informales sin plan ni casos definidos | Complemento para hallar defectos imprevistos |

#### 2.7.5. Técnicas avanzadas de generación de tests
| Tipo | Definición | Cuándo usarlo |
|---|---|---|
| **Model-based testing** | Genera y ejecuta casos a partir de un modelo formal (máquinas de estados) del sistema | Sistemas con estados complejos, protocolos |
| **Differential / Back-to-back testing** | Compara la salida de dos implementaciones del mismo comportamiento para detectar discrepancias | Refactorizaciones, portabilidad, réplicas |

### 2.8. Metamorphic testing (tests metamórficos)

El **metamorphic testing** es una técnica que resuelve el **problema del oráculo**: ¿cómo comprobar que una salida es correcta cuando no conocemos —o es muy caro calcular— cuál es la salida esperada exacta? En lugar de comparar contra un resultado conocido, se definen **relaciones metamórficas (MR)**: propiedades que deben cumplirse entre las salidas de **dos o más ejecuciones** del sistema bajo prueba usando entradas relacionadas.

**Idea central.** Si `f` es la función a probar y `t` es una transformación de la entrada, la relación expresa cómo debe cambiar la salida:

| Relación metamórfica | Expresión |
|---|---|
| Periodicidad | `sin(x) == sin(x + 2π)` |
| Escala lineal | `f(2x) == 2·f(x)` (funciones lineales) |
| Inversa | `decode(encode(x)) == x` |
| Permutación | `sort(shuffle(x)) == sort(x)` |
| Idempotencia | `normalizar(normalizar(x)) == normalizar(x)` |

Al violarse la relación, se detecta un fallo **sin necesidad de conocer el resultado esperado**.

**Diferencia con el property-based testing.** Ambos generan entradas y verifican propiedades, pero el PBT comprueba normalmente **invariantes de una única ejecución**, mientras que el metamórfico comprueba **relaciones entre varias ejecuciones**. De hecho, cualquier framework PBT (Hypothesis, fast-check, proptest, jqwik, FsCheck) sirve para alojar relaciones metamórficas.

**Cuándo usarlo.** Sistemas sin oráculo fiable o barato: modelos de IA/ML, simulación y cálculo científico, motores de búsqueda, compiladores y optimizadores, procesamiento de imágenes y motores de bases de datos (SQLancer usa oráculos metamórficos para encontrar bugs en SQL).

**Herramientas.**
- **Chrysalis** (Python) — framework basado en transformaciones + invariantes.
- **GeMTest** (Python) — framework general que genera casos metamórficos y los ejecuta como suite pytest.
- **metamorphic_test** (Python) — decoradores `@transformation`, `@relation` y `@system`.
- **AutoMR** (Python) — testing metamórfico para modelos de IA/ML sin etiquetas.
- **SQLancer** — oráculos metamórficos (NoREC, TLP, PQS) para motores SQL.

**Referencias:** Chen et al. (1998; 2018, *ACM Computing Surveys*), Segura et al. (2017). Véase la [sección 8](#8-fuentes-y-referencias).

---

## 3. Herramientas y frameworks por lenguaje

> Mapa de las herramientas más usadas por lenguaje y tipo de test.
>
> Cada herramienta enlaza a su **guía básica** en [`herramientas-y-frameworks/`](herramientas-y-frameworks/README.md), organizada en las carpetas [`frameworks/`](herramientas-y-frameworks/frameworks/) y [`herramientas/`](herramientas-y-frameworks/herramientas/).

| Lenguaje | Unitario | Integración/E2E | BDD | Property-based | Mutation | Otros |
|---|---|---|---|---|---|---|
| **Java** | [JUnit 5](herramientas-y-frameworks/frameworks/junit-5/junit-5.md), [TestNG](herramientas-y-frameworks/frameworks/testng/testng.md), [Mockito](herramientas-y-frameworks/frameworks/mockito/mockito.md) | [Spring Test](herramientas-y-frameworks/frameworks/spring-test/spring-test.md), [Testcontainers](herramientas-y-frameworks/frameworks/testcontainers/testcontainers.md), [REST Assured](herramientas-y-frameworks/frameworks/rest-assured/rest-assured.md) | [Cucumber-JVM](herramientas-y-frameworks/frameworks/cucumber-jvm/cucumber-jvm.md) | [jqwik](herramientas-y-frameworks/frameworks/jqwik/jqwik.md) | [PIT](herramientas-y-frameworks/frameworks/pit/pit.md) | [ArchUnit](herramientas-y-frameworks/herramientas/archunit/archunit.md) |
| **JavaScript/TypeScript** | [Jest](herramientas-y-frameworks/frameworks/jest/jest.md), [Vitest](herramientas-y-frameworks/frameworks/vitest/vitest.md), [Mocha](herramientas-y-frameworks/frameworks/mocha/mocha.md) | [Supertest](herramientas-y-frameworks/frameworks/supertest/supertest.md), [Testing Library](herramientas-y-frameworks/frameworks/testing-library/testing-library.md), [Playwright](herramientas-y-frameworks/frameworks/playwright/playwright.md), [Cypress](herramientas-y-frameworks/frameworks/cypress/cypress.md) | [Cucumber.js](herramientas-y-frameworks/frameworks/cucumber-js/cucumber-js.md), [Jest-Cucumber](herramientas-y-frameworks/frameworks/jest-cucumber/jest-cucumber.md) | [fast-check](herramientas-y-frameworks/frameworks/fast-check/fast-check.md) | [Stryker](herramientas-y-frameworks/frameworks/stryker/stryker.md) | [ESLint](herramientas-y-frameworks/herramientas/eslint/eslint.md), [Storybook](herramientas-y-frameworks/herramientas/storybook/storybook.md) |
| **Python** | [pytest](herramientas-y-frameworks/frameworks/pytest/pytest.md), [unittest](herramientas-y-frameworks/frameworks/unittest/unittest.md) | [pytest](herramientas-y-frameworks/frameworks/pytest/pytest.md) + [requests](herramientas-y-frameworks/herramientas/requests/requests.md), [Playwright](herramientas-y-frameworks/frameworks/playwright/playwright.md), [Selenium](herramientas-y-frameworks/frameworks/selenium/selenium.md) | [Behave](herramientas-y-frameworks/frameworks/behave/behave.md), [pytest-bdd](herramientas-y-frameworks/frameworks/pytest-bdd/pytest-bdd.md) | [Hypothesis](herramientas-y-frameworks/frameworks/hypothesis/hypothesis.md) | [mutmut](herramientas-y-frameworks/frameworks/mutmut/mutmut.md) | [mypy](herramientas-y-frameworks/herramientas/mypy/mypy.md), [Ruff](herramientas-y-frameworks/herramientas/ruff/ruff.md) |
| **C#** | [xUnit](herramientas-y-frameworks/frameworks/xunit/xunit.md), [NUnit](herramientas-y-frameworks/frameworks/nunit/nunit.md), [MSTest](herramientas-y-frameworks/frameworks/mstest/mstest.md), [Moq](herramientas-y-frameworks/frameworks/moq/moq.md) | [ASP.NET Test](herramientas-y-frameworks/frameworks/aspnet-test/aspnet-test.md), [Testcontainers](herramientas-y-frameworks/frameworks/testcontainers/testcontainers.md), [Playwright](herramientas-y-frameworks/frameworks/playwright/playwright.md) | [SpecFlow](herramientas-y-frameworks/frameworks/specflow/specflow.md) | [FsCheck](herramientas-y-frameworks/frameworks/fscheck/fscheck.md) | [Stryker.NET](herramientas-y-frameworks/frameworks/stryker-net/stryker-net.md) | [Roslyn analyzers](herramientas-y-frameworks/herramientas/roslyn-analyzers/roslyn-analyzers.md) |
| **Go** | [testing (std)](herramientas-y-frameworks/frameworks/go-testing/go-testing.md), [testify](herramientas-y-frameworks/frameworks/testify/testify.md) | [httptest](herramientas-y-frameworks/frameworks/httptest/httptest.md), [testcontainers-go](herramientas-y-frameworks/frameworks/testcontainers/testcontainers.md) | [Godog](herramientas-y-frameworks/frameworks/godog/godog.md) | [Rapid](herramientas-y-frameworks/frameworks/rapid/rapid.md) | [go-mutesting](herramientas-y-frameworks/frameworks/go-mutesting/go-mutesting.md) | [go vet](herramientas-y-frameworks/herramientas/go-vet/go-vet.md), [staticcheck](herramientas-y-frameworks/herramientas/staticcheck/staticcheck.md) |
| **Rust** | [#[test]](herramientas-y-frameworks/frameworks/rust-test/rust-test.md), [rstest](herramientas-y-frameworks/frameworks/rstest/rstest.md) | [reqwest](herramientas-y-frameworks/herramientas/reqwest/reqwest.md) + [WireMock](herramientas-y-frameworks/herramientas/wiremock/wiremock.md), [testcontainers](herramientas-y-frameworks/frameworks/testcontainers/testcontainers.md) | [cucumber-rust](herramientas-y-frameworks/frameworks/cucumber-rust/cucumber-rust.md) | [proptest](herramientas-y-frameworks/frameworks/proptest/proptest.md) | [cargo-mutants](herramientas-y-frameworks/frameworks/cargo-mutants/cargo-mutants.md) | [Clippy](herramientas-y-frameworks/herramientas/clippy/clippy.md), [cargo-fuzz](herramientas-y-frameworks/herramientas/cargo-fuzz/cargo-fuzz.md) |
| **PHP** | [PHPUnit](herramientas-y-frameworks/frameworks/phpunit/phpunit.md), [Pest](herramientas-y-frameworks/frameworks/pest/pest.md) | [Laravel Test](herramientas-y-frameworks/frameworks/laravel-test/laravel-test.md), [Codeception](herramientas-y-frameworks/frameworks/codeception/codeception.md) | [Behat](herramientas-y-frameworks/frameworks/behat/behat.md) | [Eris](herramientas-y-frameworks/frameworks/eris/eris.md) | [Infection](herramientas-y-frameworks/frameworks/infection/infection.md) | [PHPStan](herramientas-y-frameworks/herramientas/phpstan/phpstan.md), [Psalm](herramientas-y-frameworks/herramientas/psalm/psalm.md) |
| **Ruby** | [RSpec](herramientas-y-frameworks/frameworks/rspec/rspec.md), [Minitest](herramientas-y-frameworks/frameworks/minitest/minitest.md) | [Capybara](herramientas-y-frameworks/frameworks/capybara/capybara.md), [Playwright](herramientas-y-frameworks/frameworks/playwright/playwright.md) | [RSpec](herramientas-y-frameworks/frameworks/rspec/rspec.md) + [Turnip](herramientas-y-frameworks/frameworks/turnip/turnip.md) | [Rantly](herramientas-y-frameworks/frameworks/rantly/rantly.md) | [Mutant](herramientas-y-frameworks/frameworks/mutant/mutant.md) | [RuboCop](herramientas-y-frameworks/herramientas/rubocop/rubocop.md) |
| **C/C++** | [GoogleTest](herramientas-y-frameworks/frameworks/googletest/googletest.md), [Catch2](herramientas-y-frameworks/frameworks/catch2/catch2.md), [CppUTest](herramientas-y-frameworks/frameworks/cpputest/cpputest.md) | [CTest](herramientas-y-frameworks/frameworks/ctest/ctest.md), [Selenium](herramientas-y-frameworks/frameworks/selenium/selenium.md) | [Cucumber-cpp](herramientas-y-frameworks/frameworks/cucumber-cpp/cucumber-cpp.md) | [RapidCheck](herramientas-y-frameworks/frameworks/rapidcheck/rapidcheck.md) | [Mull](herramientas-y-frameworks/frameworks/mull/mull.md) | [clang-tidy](herramientas-y-frameworks/herramientas/clang-tidy/clang-tidy.md), [AFL](herramientas-y-frameworks/herramientas/afl/afl.md) |
| **Kotlin** | [kotlin.test](herramientas-y-frameworks/frameworks/kotlin-test/kotlin-test.md), [JUnit 5](herramientas-y-frameworks/frameworks/junit-5/junit-5.md), [MockK](herramientas-y-frameworks/frameworks/mockk/mockk.md) | [Testcontainers](herramientas-y-frameworks/frameworks/testcontainers/testcontainers.md), [Ktor test](herramientas-y-frameworks/frameworks/ktor-test/ktor-test.md), [Compose UI Test](herramientas-y-frameworks/frameworks/compose-ui-test/compose-ui-test.md) | [Cucumber](herramientas-y-frameworks/frameworks/cucumber-jvm/cucumber-jvm.md) | [Kotest](herramientas-y-frameworks/frameworks/kotest/kotest.md) | [PIT](herramientas-y-frameworks/frameworks/pit/pit.md) | [detekt](herramientas-y-frameworks/herramientas/detekt/detekt.md) |
| **Swift** | [XCTest](herramientas-y-frameworks/frameworks/xctest/xctest.md), [Swift Testing](herramientas-y-frameworks/frameworks/swift-testing/swift-testing.md) | [XCUITest](herramientas-y-frameworks/frameworks/xcuitest/xcuitest.md), [Playwright (web)](herramientas-y-frameworks/frameworks/playwright/playwright.md) | [Quick](herramientas-y-frameworks/frameworks/quick/quick.md) | [SwiftCheck](herramientas-y-frameworks/frameworks/swiftcheck/swiftcheck.md) | — | [SwiftLint](herramientas-y-frameworks/herramientas/swiftlint/swiftlint.md) |

---

## 4. Buenas prácticas y anti-patrones

### 4.1. Cómo escribir tests mantenibles

- **Un test, un comportamiento**: cada test verifica una única cosa clara.
- **Nombres descriptivos**: `deberia_rechazar_email_invalido` en lugar de `test1`.
- **Arrange-Act-Assert (AAA)**: estructura clara en tres fases.
- **Given-When-Then**: equivalente legible para BDD.
- **Evita lógica condicional en tests**: un test con `if` suele ser dos tests disfrazados.
- **Tests deterministas**: sin dependencias de tiempo real, red, orden o estado global.
- **Limpia el estado**: usa `setup`/`teardown` o fixtures para aislar cada test.
- **Prueba comportamiento, no implementación**: refactorizar no debería romper los tests.

### 4.2. Naming

Convención recomendada: `[método]_[escenario]_[resultado_esperado]`.
Ejemplo: `calcular_precio_con_descuento_valido_retorna_total_correcto`.

### 4.3. Aislamiento

- Sustituye dependencias externas por dobles en tests unitarios.
- Usa contenedores desechables (Testcontainers) para integración real sin contaminar entornos.
- Evita el estado global y los singletons compartidos entre tests.

### 4.4. Determinismo y velocidad

- Evita `sleep()`, fechas relativas y operaciones de red reales.
- Inyecta el reloj y los datos (inyección de dependencias).
- Mantén la suite rápida: prioriza unitarios, paraleliza, y separa tests lentos.

### 4.5. CI/CD

- Ejecuta los tests en cada push y pull request.
- Bloquea el merge si la suite falla.
- Usa *flaky test detection* y arregla o cuarentena los tests inestables.
- Publica cobertura y métricas, pero no persigas el 100% ciegamente.

### 4.6. Anti-patrones comunes

| Anti-patrón | Problema | Solución |
|---|---|---|
| **Test frágil (brittle)** | Depende de detalles de implementación | Probar comportamiento |
| **Flaky test** | Pasa y falla sin cambios de código | Eliminar timing/estado compartido |
| **Test que no verifica nada** | Sin assertions reales | Añadir assertion significativa |
| **Exceso de mocks** | Falso verde: prueba mocks, no el sistema | Usar fakes o integración |
| **Duplicación excesiva** | Mantenimiento costoso | Factories y helpers compartidos |
| **Suite demasiado lenta** | Desincentiva ejecutarla | Estratificar y paralelizar |
| **Cobertura como meta** | Métrica inflada sin valor | Priorizar casos críticos |
| **Ignorar tests rotos** | Normaliza el fallo | Arreglar o eliminar de inmediato |

### 4.7. Gestión de datos de prueba

Los tests dependen tanto del código como de los **datos** con los que se ejecutan. Una mala gestión de datos genera tests frágiles, lentos y, en el peor caso, fugas de datos reales.

- **Aislamiento de entornos**: nunca apuntes los tests a bases de datos de producción; usa instancias desechables (Testcontainers) o esquemas aislados por suite.
- **Datos sintéticos y factories**: genera datos realistas pero ficticios (factories, builders, *fakers*) en lugar de copiar registros reales.
- **Anonimización**: si necesitas datos parecidos a los reales (volumen, distribución), aplica *masking*/pseudonimización para eliminar información personal (PII) y cumplir con GDPR/HIPAA.
- **Determinismo**: los datos de entrada deben ser reproducibles; evita depender de estado residual de ejecuciones anteriores.
- **Ciclo de vida**: prepara (setup), usa y limpia (teardown) los datos de cada test para evitar acoplamiento entre casos.

---

## 5. Tendencias y futuro

- **IA en testing**: generación automática de casos de prueba, auto-sanación de selectores de UI, priorización de tests y detección de regresiones asistida por modelos de lenguaje.
- **Testing autogenerado**: herramientas que crean tests a partir del código o de especificaciones (property-based y fuzzing como base).
- **Observabilidad como testing**: usar métricas, trazas y logs de producción para validar comportamiento real (testing in production, chaos engineering).
- **Shift-left y shift-right**: probar más temprano (en desarrollo) y también en producción (canary, feature flags).
- **Contratos y microservicios**: auge del contract testing como garantía de compatibilidad entre equipos.
- **Testing continuo**: integración total en el flujo de desarrollo con feedback en segundos.
- **Testing de modelos de IA/ML**: validación de datos, evaluación de modelos, detección de sesgos y monitorización de *drift*, como nueva categoría de test en auge.

---

## 6. Tabla resumen final

| Tipo | Nivel | Conocimiento | Propósito | Velocidad | Coste | Automatizable |
|---|---|---|---|---|---|---|
| Unitario | Bajo | Caja blanca | Lógica interna | ms | Bajo | Sí |
| Integración | Medio | Caja gris | Contratos entre módulos | s | Medio | Sí |
| Sistema | Alto | Caja negra | Sistema completo | min | Alto | Parcial |
| E2E | Alto | Caja negra | Flujo de usuario | min | Alto | Sí |
| Aceptación (UAT) | Alto | Caja negra | Criterios de negocio | var | Alto | Parcial |
| Humo | Alto | Caja negra | Estabilidad de build | s | Bajo | Sí |
| Sanidad | Medio | Caja negra | Fix concreto | s | Bajo | Sí |
| Regresión | Todos | Mixto | Evitar roturas | var | Medio | Sí |
| Componente | Bajo-Medio | Caja blanca | Agregado funcional | ms-s | Bajo-Medio | Sí |
| Alpha/Beta | Alto | Caja negra | Aceptación real | var | Alto | Parcial |
| API | Integración | Caja negra | Contratos de API | s | Medio | Sí |
| Base de datos | Integración | Mixto | Integridad de datos | s | Medio | Sí |
| Migración | Integración | Mixto | Migraciones de datos | min | Medio | Sí |
| Instalación/Despliegue | Sistema | Caja negra | Instalar/actualizar/rollback | min | Medio | Sí |
| Configuración | Sistema | Caja negra | Variaciones de entorno | var | Medio | Parcial |
| Backward compatibility | Sistema | Caja negra | Compatibilidad con versiones previas | var | Medio | Parcial |
| Rendimiento/Carga/Estrés/Spike/Volumen | Sistema | Caja negra | Calidades no funcionales | min-h | Medio | Sí |
| Seguridad/Penetración | Sistema | Mixto | Vulnerabilidades | min-h | Alto | Parcial |
| Recuperación/Failover | Sistema | Caja negra | Resiliencia y alta disponibilidad | min-h | Alto | Parcial |
| Usabilidad/Accesibilidad | Sistema | Caja negra | Experiencia real | var | Alto | Parcial |
| Interoperabilidad/Conformidad | Sistema | Caja negra | Estándares e integración | var | Alto | Parcial |
| Estático (lint/SAST) | Código | Caja blanca | Calidad sin ejecutar | s | Bajo | Sí |
| Contract | Integración | Caja negra | Contratos de API | s | Medio | Sí |
| Visual/UI | Sistema | Caja negra | Regresión visual | min | Medio | Sí |
| Property-based | Bajo | Caja blanca | Invariantes con datos generados | s | Bajo | Sí |
| Mutation | Bajo | Caja blanca | Calidad de la suite | min-h | Alto | Sí |
| Fuzz | Sistema | Caja negra | Crashes con entradas malformadas | min-h | Medio | Sí |
| Chaos | Producción | Caja negra | Resiliencia | var | Alto | Parcial |
| Model-based | Medio | Caja blanca | Casos desde modelo formal | s | Medio | Sí |
| Differential | Medio | Caja negra | Comparar implementaciones | s | Medio | Sí |
| Metamorphic | Medio | Caja negra | Relaciones entre ejecuciones | s | Medio | Sí |

---

## 7. Glosario

- **Assertion**: comprobación de que un resultado coincide con lo esperado.
- **Alpha/Beta testing**: fases de aceptación interna (alpha) y con usuarios reales (beta).
- **BDD**: desarrollo guiado por comportamiento descrito en lenguaje natural.
- **Cobertura**: porcentaje de código ejercitado por los tests.
- **Contrato**: acuerdo formal sobre la interfaz de interacción entre componentes.
- **Doble de prueba**: sustituto de una dependencia real (mock, stub, spy, fake, dummy).
- **E2E**: test de extremo a extremo que simula el recorrido completo del usuario.
- **Fixture**: datos o estado preparado antes de un test.
- **Flaky test**: test que da resultados no deterministas (pasa y falla sin cambios).
- **Metamorphic testing**: verificación de relaciones entre las salidas de varias ejecuciones (relaciones metamórficas) sin necesidad de un oráculo exacto.
- **Model-based testing**: generación de casos de prueba a partir de un modelo formal.
- **Negative testing**: verificación del manejo de errores con entradas inválidas.
- **Regresión**: defecto introducido por un cambio que rompe funcionalidad previa.
- **SUT**: sistema o componente bajo prueba.
- **TDD**: desarrollo guiado por tests (escribir el test primero).
- **Test double**: término genérico en inglés para los dobles de prueba.
- **UAT**: pruebas de aceptación del usuario.

---

## 8. Fuentes y referencias

> Enlaces funcionales a los conceptos, estándares y herramientas citados en la guía. Los enlaces a la **guía de cada herramienta/framework por lenguaje** están en la [sección 3](#3-herramientas-y-frameworks-por-lenguaje) y en la carpeta [`herramientas-y-frameworks/`](herramientas-y-frameworks/README.md).

### 8.1. Conceptos y metodologías
- **Pirámide de test** (Mike Cohn) — [TestPyramid (Martin Fowler)](https://martinfowler.com/bliki/TestPyramid.html)
- **Trofeo de test** (Kent C. Dodds) — [Write tests. Not too many. Mostly integration.](https://kentcdodds.com/blog/write-tests)
- **Metamorphic testing** — [Wikipedia](https://en.wikipedia.org/wiki/Metamorphic_testing)
- **Metamorphic Testing: A Review of Challenges and Opportunities** (Chen et al., 2018, *ACM Computing Surveys*) — [DOI](https://doi.org/10.1145/3143561)
- **GeMTest: A General Metamorphic Testing Framework** (ICSE 2025) — [DOI](https://doi.org/10.1109/ICSE-Companion66252.2025.00020)

### 8.2. Estándares y normativas
- **OWASP Top 10** — https://owasp.org/www-project-top-ten/
- **WCAG 2.2** — https://www.w3.org/TR/WCAG22/
- **ISO/IEC 25010 (SQuaRE)** — https://iso25000.com/index.php/en/iso-25000-standards/iso-25010
- **PCI-DSS** — https://www.pcisecuritystandards.org/
- **GDPR** — https://gdpr.eu/
- **HIPAA** — https://www.hhs.gov/hipaa/
- **CVSS** — https://www.first.org/cvss/
- **ISTQB** — https://www.istqb.org/
- **SWEBOK** — https://www.computer.org/education/bodies-of-knowledge/software-engineering

### 8.3. BDD y ATDD
- **Cucumber** — https://cucumber.io/
- **SpecFlow** — https://specflow.org/ *(retirado por Tricentis, ene. 2025)*
- **Behave** — https://behave.readthedocs.io/
- **Behat** — https://docs.behat.org/
- **FitNesse** — http://fitnesse.org/

> ⚠️ **SpecFlow fue retirado** por Tricentis en enero de 2025: sus repositorios de GitHub fueron archivados o privatizados y la documentación original (`docs.specflow.org`) ya no está disponible. Se mantiene aquí como referencia histórica; véase su [guía](herramientas-y-frameworks/frameworks/specflow/specflow.md).

### 8.4. Property-based y metamorphic testing
- **QuickCheck** (Haskell) — https://hackage.haskell.org/package/QuickCheck
- **Hypothesis** — https://hypothesis.readthedocs.io/
- **fast-check** — https://fast-check.dev/
- **FsCheck** — https://fscheck.github.io/FsCheck/
- **jqwik** — https://jqwik.net/
- **proptest** — https://proptest-rs.github.io/proptest/
- **Chrysalis** — https://github.com/Chrysalis-Test/Chrysalis
- **GeMTest** — https://github.com/tum-i4/gemtest
- **metamorphic_test** — https://github.com/pacellie/metamorphic_testing
- **AutoMR** — https://pypi.org/project/automr/
- **SQLancer** — https://github.com/sqlancer/sqlancer

### 8.5. Mutation testing
- **PIT** — https://pitest.org/
- **Stryker** — https://stryker-mutator.io/
- **mutmut** — https://github.com/boxed/mutmut
- **Infection** — https://infection.github.io/
- **Mutant** — https://github.com/mbj/mutant
- **Mull** — https://mull.readthedocs.io/
- **cargo-mutants** — https://github.com/sourcefrog/cargo-mutants
- **go-mutesting** — https://github.com/zimmski/go-mutesting

### 8.6. Fuzzing y monkey testing
- **AFL** — https://github.com/google/AFL
- **libFuzzer** — https://llvm.org/docs/LibFuzzer.html
- **go-fuzz** — https://github.com/dvyukov/go-fuzz
- **cargo-fuzz** — https://github.com/rust-fuzz/cargo-fuzz
- **Android Monkey** — https://developer.android.com/studio/test/other-testing-tools/monkey
- **Chaos Monkey** — https://netflix.github.io/chaosmonkey/

### 8.7. Análisis estático, linters y chequeo de tipos
- **ESLint** — https://eslint.org/
- **Pylint** — https://pylint.readthedocs.io/
- **Ruff** — https://docs.astral.sh/ruff/
- **mypy** — https://mypy-lang.org/
- **TypeScript** — https://www.typescriptlang.org/
- **SonarQube** — https://www.sonarsource.com/products/sonarqube/
- **Semgrep** — https://semgrep.dev/
- **Clippy** — https://github.com/rust-lang/rust-clippy
- **go vet** — https://pkg.go.dev/cmd/vet
- **staticcheck** — https://staticcheck.dev/
- **detekt** — https://detekt.dev/
- **SwiftLint** — https://github.com/realm/SwiftLint
- **RuboCop** — https://rubocop.org/
- **PHPStan** — https://phpstan.org/
- **Psalm** — https://psalm.dev/
- **clang-tidy** — https://clang.llvm.org/extra/clang-tidy/
- **Roslyn analyzers** — https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/overview
- **ArchUnit** — https://www.archunit.org/

### 8.8. Contract testing
- **Pact** — https://pact.io/

### 8.9. Visual/UI testing
- **Percy** — https://percy.io/
- **Chromatic** — https://www.chromatic.com/
- **Storybook** — https://storybook.js.org/

### 8.10. Chaos engineering y despliegues progresivos
- **Chaos Monkey** — https://netflix.github.io/chaosmonkey/
- **Litmus** — https://litmuschaos.io/
- **Argo Rollouts** — https://argoproj.github.io/rollouts/
- **Flagsmith** — https://www.flagsmith.com/

### 8.11. API testing
- **Postman** — https://www.postman.com/
- **REST Assured** — https://rest-assured.io/
- **Supertest** — https://github.com/ladjs/supertest

### 8.12. Bases de datos y migraciones
- **Flyway** — https://flywaydb.org/
- **Alembic** — https://alembic.sqlalchemy.org/

### 8.13. Golden master / Approval testing
- **Approval Tests** — https://approvaltests.com/

