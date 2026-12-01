<div align="center">

<img src="assets/img/logo-upc.png" alt="Universidad Peruana de Ciencias Aplicadas" width="200">

**UNIVERSIDAD PERUANA DE CIENCIAS APLICADAS**

**Ingeniería de Software**

**Ciclo 2026-20**

**1ASI0732 — Diseño de Experimentos de Ingeniería de Software**

**NRC:** 9108

**Profesor:** Julio Manuel Noriega Melendez

# Informe de Trabajo Final

**Startup:** SST Solutions

**Producto:** Resguardo — Sistema de Gestión de Seguridad y Salud en el Trabajo

### Integrantes

| Código | Apellidos y Nombres |
|---|---|
|U202310837| Esquirva León Miguel Juan Diego|
|U20231C069| Mora Blas Diego Alonzo|
|U202310670| Villafuerte Tapia Renzo Alonso|

**Noviembre de 2026**

</div>

---

## Registro de Versiones del Informe

| Versión | Fecha | Autor | Descripción de modificación |
|---|---|---|---|
| 1.0 | 2026-09-13 | Esquirva León Miguel Juan Diego | Creación del repositorio del informe y de la estructura completa de capítulos según el enunciado del trabajo final. |
| 1.1 | 2026-10-07 | Villafuerte Tapia Renzo Alonso | Especificación de requisitos del Capítulo III: diecinueve épicas, 128 historias de usuario con criterios de aceptación en Gherkin y columna de plataforma, 34 historias técnicas y Product Backlog priorizado de 162 elementos con sus Story Points. Capítulo V: Sprint Backlogs desglosados en work-items con estimación en horas y área responsable, acuerdo de nivel de servicio del producto como SaaS, y documentación del flujo de trabajo con GitFlow y Conventional Commits. Capítulo IV: arquitectura de información y sistema de navegación verificados contra el código, y diagrama entidad-relación completo contrastado con los modelos de datos. Desarrollo del API REST, del panel web y de la aplicación Android. |
| 1.2 | 2026-11-08 | Villafuerte Tapia Renzo Alonso | Avance 2 (Sprint Review): Capítulo VI completo (suites de pruebas, análisis estático, registro de entrevistas de validación simuladas y evaluación heurística de la aplicación web, auditoría de experiencias de usuario); Capítulo VII de prácticas DevOps (integración, entrega, despliegue y monitoreo continuo); Capítulo VIII con planificación, diseño y ejecución del experimento (To-Be Sprint Backlogs), análisis e interpretación de resultados, Question Backlog re-priorizado y artefactos de Continuous Learning. Corrección de artefactos de entregas anteriores. |
| 1.3 | 2026-11-25 | Villafuerte Tapia Renzo Alonso | Trabajo Final (TB2 — Release Review): Capítulo VIII reestructurado según el enunciado. Question Backlog con categoría, historia relacionada, responsable y método; Experiment Cards con Why, Assumption, Belief, What, Design, métricas y metas; hipótesis con Hypothesis Statement, H0, H1 y expresión estadística. Renumeración de la experimentación (8.3.3.1 a 8.6.2), evidencia To-Be de landing, web, Android y API verificada contra los commits, Team Collaboration Insights del ciclo To-Be, registro de entrevistas To-Be, guion del video intro y resumen con el framework Gees. Conclusiones finales, guiones de los videos App Validation y About-the-Team, bibliografía del método experimental, anexos con el corte técnico final y Student Outcome del trabajo final. Corrección de la matriz ética y del backlog de preguntas. |
| 1.4 | 2026-11-30 | Villafuerte Tapia Renzo Alonso | Sprint 4 implementado en el API y la web: estado de los 56 elementos del sprint (5.2.1), evidencia web y del API (5.2.3 y 5.2.6), historias To-Be TB03, TB04 y TB05 implementadas (8.3.2 y 8.3.3), recomendaciones y corte técnico actualizados (Anexos G y H). Corrección del título de la sección 3.3. |
| 1.5 | 2026-12-01 | Villafuerte Tapia Renzo Alonso | Resultados del experimento EXP-01 recalculados tras corregir el panel (solo operarios activos e intervalo con la t de Welch): 8.4.1, shareback, video, conclusiones y Student Outcome. El resultado sigue siendo no concluyente. |
| 1.6 | 2026-12-01 | Villafuerte Tapia Renzo Alonso | Capturas del panel web actualizadas al diseño final: barra superior fija, menú lateral por grupos, tablero con estado de cada indicador y gráfico de MTTR por severidad (4.6.3 y 5.2.3). |

---

## Project Report Collaboration Insights

**Repositorio del informe:** https://github.com/sst-peru/sst-report
**Organización de GitHub:** https://github.com/sst-peru

El informe se elabora de forma incremental en este repositorio, aplicando **GitFlow** y
**Conventional Commits**, las mismas convenciones que se usan en los tres repositorios de
producto. La rama `main` conserva únicamente las versiones entregadas; `develop` integra el
trabajo en curso, y cada sección del informe se redacta en una rama `docs/<sección>` que se
incorpora mediante Pull Request.

**Desarrollo de las actividades del informe.** Entre el 16 de septiembre y el 25 de noviembre
de 2026 la rama `develop` del repositorio `sst-report` acumuló 269 commits, 266 de ellos con el
formato de Conventional Commits que valida el hook `commit-msg`. El alcance de cada commit
identifica el capítulo trabajado, lo que permite seguir el avance del informe sección por
sección: los capítulos con más actividad fueron el VIII (57 commits), el IV (38), el VI (21) y
el III (20).

| Integrante | Commits |
|---|---|
| Villafuerte Tapia Renzo Alonso | 261 |
| Mora Blas Diego Alonzo | 6 |
| Esquirva León Miguel Juan Diego | 2 |

Los conteos salen del historial de Git (`git shortlog -sne develop`). La gráfica de GitHub
Insights muestra menos commits porque solo atribuye los que se hicieron con un correo vinculado
a la cuenta de GitHub del autor; los realizados con otro correo configurado en Git no aparecen
en ella, aunque sí están en el historial del repositorio.

<p align="center"><img src="assets/img/insights-sst-report.png" alt="GitHub Insights del repositorio sst-report" width="900"></p>

*Figura. GitHub Insights → Contributors de sst-report (últimos tres meses, rama develop).*

---

## Contenido

<!-- TOC:inicio -->

- [Capítulo I: Introducción](#capítulo-i-introducción)
  - [1.1. Startup Profile](#11-startup-profile)
    - [1.1.1. Descripción de la Startup](#111-descripción-de-la-startup)
    - [1.1.2. Perfiles de integrantes del equipo](#112-perfiles-de-integrantes-del-equipo)
  - [1.2. Solution Profile](#12-solution-profile)
    - [1.2.1. Antecedentes y problemática](#121-antecedentes-y-problemática)
      - [1.2.1.1. The 5 'W's and 2 'H's](#1211-the-5-ws-and-2-hs)
    - [1.2.2. Lean UX Process](#122-lean-ux-process)
      - [1.2.2.1. Lean UX Problem Statements](#1221-lean-ux-problem-statements)
      - [1.2.2.2. Lean UX Assumptions](#1222-lean-ux-assumptions)
      - [1.2.2.3. Lean UX Hypothesis Statements](#1223-lean-ux-hypothesis-statements)
      - [1.2.2.4. Lean UX Canvas](#1224-lean-ux-canvas)
  - [1.3. Segmentos objetivo](#13-segmentos-objetivo)
- [Capítulo II: Requirements Elicitation & Analysis](#capítulo-ii-requirements-elicitation--analysis)
  - [2.1. Competidores](#21-competidores)
    - [2.1.1. Análisis competitivo](#211-análisis-competitivo)
    - [2.1.2. Estrategias y tácticas frente a competidores](#212-estrategias-y-tácticas-frente-a-competidores)
  - [2.2. Entrevistas](#22-entrevistas)
    - [2.2.1. Diseño de entrevistas](#221-diseño-de-entrevistas)
    - [2.2.2. Registro de entrevistas](#222-registro-de-entrevistas)
      - [Segmento 1 — Trabajador de campo (operario)](#segmento-1--trabajador-de-campo-operario)
      - [Segmento 2 — Supervisor de SST y miembro del comité](#segmento-2--supervisor-de-sst-y-miembro-del-comité)
    - [2.2.3. Análisis de entrevistas](#223-análisis-de-entrevistas)
      - [Segmento 1 — Trabajador de campo](#segmento-1--trabajador-de-campo)
      - [Segmento 2 — Supervisor de SST y comité](#segmento-2--supervisor-de-sst-y-comité)
      - [Contraste con los supuestos de Lean UX (1.2.2)](#contraste-con-los-supuestos-de-lean-ux-122)
      - [Implicancias para el producto](#implicancias-para-el-producto)
  - [2.3. Needfinding](#23-needfinding)
    - [2.3.1. User Personas](#231-user-personas)
    - [2.3.2. User Task Matrix](#232-user-task-matrix)
    - [2.3.3. User Journey Mapping](#233-user-journey-mapping)
    - [2.3.4. Empathy Mapping](#234-empathy-mapping)
    - [2.3.5. As-is Scenario Mapping](#235-as-is-scenario-mapping)
  - [2.4. Ubiquitous Language](#24-ubiquitous-language)
- [Capítulo III: Requirements Specification](#capítulo-iii-requirements-specification)
  - [3.1. To-Be Scenario Mapping](#31-to-be-scenario-mapping)
  - [3.2. User Stories](#32-user-stories)
    - [Épicas](#épicas)
    - [EP01 — Acceso y cuentas](#ep01--acceso-y-cuentas)
    - [EP02 — Reporte de actos y condiciones inseguras](#ep02--reporte-de-actos-y-condiciones-inseguras)
    - [EP03 — Gestión del hallazgo](#ep03--gestión-del-hallazgo)
    - [EP04 — Matriz IPERC](#ep04--matriz-iperc)
    - [EP05 — Control de EPP](#ep05--control-de-epp)
    - [EP06 — Inspecciones periódicas](#ep06--inspecciones-periódicas)
    - [EP07 — Comité de SST](#ep07--comité-de-sst)
    - [EP08 — Métricas y evidencia](#ep08--métricas-y-evidencia)
    - [EP09 — Experimento A/B](#ep09--experimento-ab)
    - [EP10 — Calidad de uso y operación](#ep10--calidad-de-uso-y-operación)
    - [EP11 — Accidentes e incidentes](#ep11--accidentes-e-incidentes)
    - [EP12 — Capacitación e inducción](#ep12--capacitación-e-inducción)
    - [EP13 — Mapa de riesgos y señalización](#ep13--mapa-de-riesgos-y-señalización)
    - [EP14 — Documentación del SGSST](#ep14--documentación-del-sgsst)
    - [EP15 — Monitoreo de agentes ocupacionales](#ep15--monitoreo-de-agentes-ocupacionales)
    - [EP16 — Contratistas y terceros](#ep16--contratistas-y-terceros)
    - [EP17 — Notificaciones y alertas](#ep17--notificaciones-y-alertas)
    - [EP18 — Cuenta y servicio](#ep18--cuenta-y-servicio)
    - [EP19 — Seguridad y privacidad de datos](#ep19--seguridad-y-privacidad-de-datos)
    - [Ampliaciones propuestas sobre épicas existentes](#ampliaciones-propuestas-sobre-épicas-existentes)
    - [Historias técnicas](#historias-técnicas)
  - [3.3. Product Backlog](#33-product-backlog)
    - [Sprint 1 — El ciclo de vida del hallazgo](#sprint-1--el-ciclo-de-vida-del-hallazgo)
    - [Sprint 2 — Captura en campo, accidentes y experimento A/B](#sprint-2--captura-en-campo-accidentes-y-experimento-ab)
    - [Sprint 3 — Cuentas, registros obligatorios, capacitación y despliegue](#sprint-3--cuentas-registros-obligatorios-capacitación-y-despliegue)
    - [Sprint 4 — Comité, evidencia, contratistas, notificaciones y seguridad](#sprint-4--comité-evidencia-contratistas-notificaciones-y-seguridad)
    - [Totales del backlog](#totales-del-backlog)
  - [3.4. Impact Mapping](#34-impact-mapping)
- [Capítulo IV: Product Design](#capítulo-iv-product-design)
  - [4.1. Style Guidelines](#41-style-guidelines)
    - [4.1.1. General Style Guidelines](#411-general-style-guidelines)
    - [4.1.2. Web Style Guidelines](#412-web-style-guidelines)
    - [4.1.3. Mobile Style Guidelines](#413-mobile-style-guidelines)
      - [4.1.3.1. iOS Mobile Style Guidelines](#4131-ios-mobile-style-guidelines)
      - [4.1.3.2. Android Mobile Style Guidelines](#4132-android-mobile-style-guidelines)
  - [4.2. Information Architecture](#42-information-architecture)
    - [4.2.1. Organization Systems](#421-organization-systems)
    - [4.2.2. Labeling Systems](#422-labeling-systems)
    - [4.2.3. SEO Tags and Meta Tags](#423-seo-tags-and-meta-tags)
    - [4.2.4. Searching Systems](#424-searching-systems)
    - [4.2.5. Navigation Systems](#425-navigation-systems)
      - [Niveles de navegación](#niveles-de-navegación)
      - [Destinos por rol y plataforma](#destinos-por-rol-y-plataforma)
      - [Reglas de comportamiento](#reglas-de-comportamiento)
      - [Mapa de navegación](#mapa-de-navegación)
  - [4.3. Landing Page UI Design](#43-landing-page-ui-design)
    - [4.3.1. Landing Page Wireframe](#431-landing-page-wireframe)
    - [4.3.2. Landing Page Mock-up](#432-landing-page-mock-up)
  - [4.4. Mobile Applications UX/UI Design](#44-mobile-applications-uxui-design)
    - [4.4.1. Mobile Applications Wireframes](#441-mobile-applications-wireframes)
    - [4.4.2. Mobile Applications Wireflow Diagrams](#442-mobile-applications-wireflow-diagrams)
    - [4.4.3. Mobile Applications Mock-ups](#443-mobile-applications-mock-ups)
    - [4.4.4. Mobile Applications User Flow Diagrams](#444-mobile-applications-user-flow-diagrams)
  - [4.5. Mobile Applications Prototyping](#45-mobile-applications-prototyping)
    - [4.5.1. Android Mobile Applications Prototyping](#451-android-mobile-applications-prototyping)
    - [4.5.2. iOS Mobile Applications Prototyping](#452-ios-mobile-applications-prototyping)
  - [4.6. Web Applications UX/UI Design](#46-web-applications-uxui-design)
    - [4.6.1. Web Applications Wireframes](#461-web-applications-wireframes)
    - [4.6.2. Web Applications Wireflow Diagrams](#462-web-applications-wireflow-diagrams)
    - [4.6.3. Web Applications Mock-ups](#463-web-applications-mock-ups)
    - [4.6.4. Web Applications User Flow Diagrams](#464-web-applications-user-flow-diagrams)
  - [4.7. Web Applications Prototyping](#47-web-applications-prototyping)
  - [4.8. Domain-Driven Software Architecture](#48-domain-driven-software-architecture)
    - [4.8.1. Software Architecture Context Diagram](#481-software-architecture-context-diagram)
    - [4.8.2. Software Architecture Container Diagrams](#482-software-architecture-container-diagrams)
    - [4.8.3. Software Architecture Components Diagrams](#483-software-architecture-components-diagrams)
  - [4.9. Software Object-Oriented Design](#49-software-object-oriented-design)
    - [4.9.1. Class Diagrams](#491-class-diagrams)
    - [4.9.2. Class Dictionary](#492-class-dictionary)
  - [4.10. Database Design](#410-database-design)
    - [4.10.1. Relational/Non-Relational Database Diagram](#4101-relationalnon-relational-database-diagram)
- [Capítulo V: Product Implementation](#capítulo-v-product-implementation)
  - [5.1. Software Configuration Management](#51-software-configuration-management)
    - [5.1.1. Software Development Environment Configuration](#511-software-development-environment-configuration)
    - [5.1.2. Source Code Management](#512-source-code-management)
    - [5.1.3. Source Code Style Guide & Conventions](#513-source-code-style-guide--conventions)
    - [5.1.4. Software Deployment Configuration](#514-software-deployment-configuration)
  - [5.2. Product Implementation & Deployment](#52-product-implementation--deployment)
    - [5.2.1. Sprint Backlogs](#521-sprint-backlogs)
      - [Sprint 1 — El ciclo de vida del hallazgo](#sprint-1--el-ciclo-de-vida-del-hallazgo-1)
      - [Sprint 2 — Captura en campo, accidentes y experimento A/B](#sprint-2--captura-en-campo-accidentes-y-experimento-ab-1)
      - [Sprint 3 — Cuentas, registros obligatorios, capacitación y despliegue](#sprint-3--cuentas-registros-obligatorios-capacitación-y-despliegue-1)
      - [Sprint 4 — Comité, evidencia, contratistas, notificaciones y seguridad](#sprint-4--comité-evidencia-contratistas-notificaciones-y-seguridad-1)
      - [Resumen de los cuatro sprints](#resumen-de-los-cuatro-sprints)
    - [5.2.2. Implemented Landing Page Evidence](#522-implemented-landing-page-evidence)
    - [5.2.3. Implemented Frontend-Web Application Evidence](#523-implemented-frontend-web-application-evidence)
    - [5.2.4. Acuerdo de Servicio - SaaS](#524-acuerdo-de-servicio---saas)
    - [5.2.5. Implemented Native-Mobile Application Evidence](#525-implemented-native-mobile-application-evidence)
    - [5.2.6. Implemented RESTful API and/or Serverless Backend Evidence](#526-implemented-restful-api-andor-serverless-backend-evidence)
    - [5.2.7. RESTful API documentation](#527-restful-api-documentation)
    - [5.2.8. Team Collaboration Insights](#528-team-collaboration-insights)
  - [5.3. Video About-the-Product](#53-video-about-the-product)
- [Capítulo VI: Product Verification & Validation](#capítulo-vi-product-verification--validation)
  - [6.1. Testing Suites & Validation](#61-testing-suites--validation)
    - [6.1.1. Core Entities Unit Tests](#611-core-entities-unit-tests)
    - [6.1.2. Core Integration Tests](#612-core-integration-tests)
    - [6.1.3. Core Behavior-Driven Development](#613-core-behavior-driven-development)
    - [6.1.4. Core System Tests](#614-core-system-tests)
  - [6.2. Static testing & Verification](#62-static-testing--verification)
    - [6.2.1. Static Code Analysis](#621-static-code-analysis)
      - [6.2.1.1. Coding standard & Code conventions](#6211-coding-standard--code-conventions)
      - [6.2.1.2. Code Quality & Code Security](#6212-code-quality--code-security)
    - [6.2.2. Reviews](#622-reviews)
  - [6.3. Validation Interviews](#63-validation-interviews)
    - [6.3.1. Diseño de Entrevistas](#631-diseño-de-entrevistas)
    - [6.3.2. Registro de Entrevistas](#632-registro-de-entrevistas)
      - [Entrevista E1 — Jhonatan Q., operario de almacén](#entrevista-e1--jhonatan-q-operario-de-almacén)
      - [Entrevista E2 — Rosa M., ayudante de producción](#entrevista-e2--rosa-m-ayudante-de-producción)
      - [Entrevista E3 — Carlos V., supervisor SST de construcción](#entrevista-e3--carlos-v-supervisor-sst-de-construcción)
      - [Entrevista E4 — Lucía P., ingeniera de seguridad y secretaria del Comité SST](#entrevista-e4--lucía-p-ingeniera-de-seguridad-y-secretaria-del-comité-sst)
    - [6.3.3. Evaluaciones según heurísticas](#633-evaluaciones-según-heurísticas)
  - [6.4. Auditoría de Experiencias de Usuario](#64-auditoría-de-experiencias-de-usuario)
    - [6.4.1. Auditoría realizada](#641-auditoría-realizada)
      - [6.4.1.1. Información del grupo auditado](#6411-información-del-grupo-auditado)
      - [6.4.1.2. Cronograma de auditoría realizada](#6412-cronograma-de-auditoría-realizada)
      - [6.4.1.3. Contenido de auditoría realizada](#6413-contenido-de-auditoría-realizada)
    - [6.4.2. Auditoría recibida](#642-auditoría-recibida)
      - [6.4.2.1. Información del grupo auditor](#6421-información-del-grupo-auditor)
      - [6.4.2.2. Cronograma de auditoría recibida](#6422-cronograma-de-auditoría-recibida)
      - [6.4.2.3. Contenido de auditoría recibida](#6423-contenido-de-auditoría-recibida)
      - [6.4.2.4. Resumen de modificaciones para subsanar hallazgos](#6424-resumen-de-modificaciones-para-subsanar-hallazgos)
- [Capítulo VII: DevOps Practices](#capítulo-vii-devops-practices)
  - [7.1. Continuous Integration](#71-continuous-integration)
    - [7.1.1. Tools and Practices](#711-tools-and-practices)
    - [7.1.2. Build & Test Suite Pipeline Components](#712-build--test-suite-pipeline-components)
  - [7.2. Continuous Delivery](#72-continuous-delivery)
    - [7.2.1. Tools and Practices](#721-tools-and-practices)
    - [7.2.2. Stages Deployment Pipeline Components](#722-stages-deployment-pipeline-components)
  - [7.3. Continuous Deployment](#73-continuous-deployment)
    - [7.3.1. Tools and Practices](#731-tools-and-practices)
    - [7.3.2. Production Deployment Pipeline Components](#732-production-deployment-pipeline-components)
  - [7.4. Continuous Monitoring](#74-continuous-monitoring)
    - [7.4.1. Tools and Practices](#741-tools-and-practices)
    - [7.4.2. Monitoring Pipeline Components](#742-monitoring-pipeline-components)
    - [7.4.3. Alerting Pipeline Components](#743-alerting-pipeline-components)
    - [7.4.4. Notification Pipeline Components](#744-notification-pipeline-components)
- [Capítulo VIII: Experiment-Driven Development](#capítulo-viii-experiment-driven-development)
  - [8.1. Experiment Planning](#81-experiment-planning)
    - [8.1.1. As-Is Summary](#811-as-is-summary)
    - [8.1.2. Raw Material: Assumptions, Knowledge Gaps, Ideas, Claims](#812-raw-material-assumptions-knowledge-gaps-ideas-claims)
    - [8.1.3. Experiment-Ready Questions](#813-experiment-ready-questions)
    - [8.1.4. Question Backlog](#814-question-backlog)
    - [8.1.5. Experiment Cards](#815-experiment-cards)
  - [8.2. Experiment Design](#82-experiment-design)
    - [8.2.1. Hypotheses](#821-hypotheses)
    - [8.2.2. Domain Business Metrics](#822-domain-business-metrics)
    - [8.2.3. Measures](#823-measures)
    - [8.2.4. Conditions](#824-conditions)
    - [8.2.5. Scale Calculations and Decisions](#825-scale-calculations-and-decisions)
    - [8.2.6. Methods Selection](#826-methods-selection)
    - [8.2.7. Data Analytics: Goals, KPIs and Metrics Selection](#827-data-analytics-goals-kpis-and-metrics-selection)
    - [8.2.8. Web and Mobile Tracking Plan](#828-web-and-mobile-tracking-plan)
  - [8.3. Experimentation](#83-experimentation)
    - [8.3.1. To-Be User Stories](#831-to-be-user-stories)
    - [8.3.2. To-Be Product Backlog](#832-to-be-product-backlog)
    - [8.3.3. Pipeline-supported, Experiment-Driven To-Be Software Platform Lifecycle](#833-pipeline-supported-experiment-driven-to-be-software-platform-lifecycle)
      - [8.3.3.1. To-Be Sprint Backlogs](#8331-to-be-sprint-backlogs)
      - [8.3.3.2. Implemented To-Be Landing Page Evidence](#8332-implemented-to-be-landing-page-evidence)
      - [8.3.3.3. Implemented To-Be Frontend-Web Application Evidence](#8333-implemented-to-be-frontend-web-application-evidence)
      - [8.3.3.4. Implemented To-Be Native-Mobile Application Evidence](#8334-implemented-to-be-native-mobile-application-evidence)
      - [8.3.3.5. Implemented To-Be RESTful API and/or Serverless Backend Evidence](#8335-implemented-to-be-restful-api-andor-serverless-backend-evidence)
      - [8.3.3.6. Team Collaboration Insights](#8336-team-collaboration-insights)
    - [8.3.4. To-Be Validation Interviews](#834-to-be-validation-interviews)
      - [8.3.4.1. Diseño de Entrevistas](#8341-diseño-de-entrevistas)
      - [8.3.4.2. Registro de Entrevistas](#8342-registro-de-entrevistas)
  - [8.4. Experiment Aftermath & Analysis](#84-experiment-aftermath--analysis)
    - [8.4.1. Analysis and Interpretation of Results](#841-analysis-and-interpretation-of-results)
    - [8.4.2. Re-scored and Re-prioritized Question Backlog](#842-re-scored-and-re-prioritized-question-backlog)
  - [8.5. Continuous Learning](#85-continuous-learning)
    - [8.5.1. Shareback Session Artifacts: Learning Workflow](#851-shareback-session-artifacts-learning-workflow)
  - [8.6. To-Be Software Platform Pre-launch](#86-to-be-software-platform-pre-launch)
    - [8.6.1. About-the-Product Intro Video](#861-about-the-product-intro-video)
    - [8.6.2. Resumen usando Gees Framework](#862-resumen-usando-gees-framework)
  - [Matriz de Evaluación Ética y de Impacto](#matriz-de-evaluación-ética-y-de-impacto)
- [Conclusiones](#conclusiones)
  - [Conclusiones y recomendaciones](#conclusiones-y-recomendaciones)
  - [Video App Validation](#video-app-validation)
  - [Video About-the-Team](#video-about-the-team)
- [Bibliografía](#bibliografía)
- [Anexos](#anexos)
  - [Anexo A. Videos de Exposiciones](#anexo-a-videos-de-exposiciones)
  - [Anexo B. Enlaces del proyecto](#anexo-b-enlaces-del-proyecto)
  - [Anexo C. Credenciales de demostración](#anexo-c-credenciales-de-demostración)
  - [Anexo D. Cálculo del tamaño de muestra](#anexo-d-cálculo-del-tamaño-de-muestra)
  - [Anexo E. Estructura del repositorio del informe](#anexo-e-estructura-del-repositorio-del-informe)
  - [Anexo F. Student Outcome](#anexo-f-student-outcome)
  - [Anexo G. Corte de evidencia técnica](#anexo-g-corte-de-evidencia-técnica)
  - [Anexo H. Matriz de evidencias del avance](#anexo-h-matriz-de-evidencias-del-avance)

<!-- TOC:fin -->

---

## Student Outcome

Cada participante del equipo debe sustentar evidencia de cómo las actividades realizadas en el
trabajo final han ayudado a desarrollar las dimensiones del student outcome. Por ello en esta
sección debe haber una subsección por cada alumno donde éste describa por escrito la relación
entre el outcome, sus dimensiones y el trabajo que ha realizado. Esto se complementa con lo
reflejado en los testimonios expuestos que forman parte del video About The Team.

El curso contribuye al cumplimiento del Student Outcome ABET:

**ABET – EAC - Student Outcome 4**

**Criterio:** La capacidad de reconocer responsabilidades éticas y profesionales en situaciones
de ingeniería y hacer juicios informados, que deben considerar el impacto de las soluciones de
ingeniería en contextos globales, económicos, ambientales y sociales.

En el siguiente cuadro se describe las acciones realizadas y enunciados de conclusiones por
parte del grupo, que permiten sustentar el haber alcanzado el logro del ABET – EAC - Student
Outcome 4.

| Criterio específico | Acciones realizadas | Conclusiones |
|---|---|---|
| **4.c.1** Reconoce responsabilidad ética y profesional en situaciones de ingeniería de software | **Esquirva León Miguel Juan Diego**<br>**TF:** <!-- COMPLETAR: acciones concretas y verificables --><br><br>**Mora Blas Diego Alonzo**<br>**TF:** <!-- COMPLETAR: acciones concretas y verificables --><br><br>**Villafuerte Tapia Renzo Alonso**<br>**TB1:** Declaró en el Capítulo V el periodo real de ejecución del trabajo en lugar de repartir fechas de sprint que el historial público de commits no respalda. Separó en el Product Backlog lo construido de lo propuesto, para no atribuirle al prototipo capacidades que no tiene. Etiquetó los datos del comando `seed_demo` como datos de demostración, de modo que no puedan presentarse como evidencia del experimento. Declaró la conversión de Story Points a horas como una regla de estimación y no como una medición de tiempo real. Mantuvo sin publicar la cifra de accidentes del MTPE mientras no contara con su fuente citada.<br><br>**TB2:** Implementó en el API y en el panel web el aviso de datos de demostración y el intervalo de confianza al 95 % del experimento (TB01 y TB02), para que el panel no comunique una diferencia sin su precisión. En el análisis de resultados (8.4.1) declaró que los datos provienen de `seed_demo` y no rechazó H₀ porque el intervalo contiene el cero, en lugar de reportar el +111,43 % como un logro, y corrigió el panel para que cuente solo a los operarios y use la t de Welch. Declaró como simuladas las entrevistas de validación de 6.3.2 y bajó a confianza "Baja" los aprendizajes que dependen solo de ellas. Marcó por estado las historias To-Be implementadas y pendientes (8.3.2 y 8.3.3.1).<br><br>**TF:** Documentó la evidencia To-Be (8.3.3.2 a 8.3.3.5) a partir de los commits y pruebas de cada repositorio, y registró como pendientes TB03, TB04 y TB05 y los work-items de Android en lugar de describirlos como construidos. No registró entrevistas To-Be que no se realizaron (8.3.4.2). Actualizó el corte técnico del Anexo G: retiró la diferencia del registro público al verificar su corrección y su prueba, y mantuvo abierta la de la búsqueda por UUID. Declaró en 8.3.3.6 que los commits del ciclo se concentran en un integrante, sin repartirlos de forma artificial. | **Conclusión del grupo:** la responsabilidad profesional en este proyecto se ejerció sobre todo al decidir qué no afirmar: datos de demostración declarados como tales, resultados no concluyentes reportados como no concluyentes e historias pendientes marcadas como pendientes. Un informe que declara sus límites puede verificarse contra el código; uno que los esconde no resiste la primera revisión. |
| **4.c.2** Emite juicios informados considerando el impacto de las soluciones de ingeniería de software en contextos globales, económicos, ambientales y sociales | **Esquirva León Miguel Juan Diego**<br>**TF:** <!-- COMPLETAR: acciones concretas y verificables --><br><br>**Mora Blas Diego Alonzo**<br>**TF:** <!-- COMPLETAR: acciones concretas y verificables --><br><br>**Villafuerte Tapia Renzo Alonso**<br>**TB1:** Restringió el alcance a Android nativo por la distribución de dispositivos del segmento objetivo, y dejó la decisión documentada como tal en lugar de presentarla como omisión. Diseñó la captura sin conexión porque la conectividad en obra, planta y unidad minera es intermitente: una decisión tomada por el contexto del usuario y no por preferencia técnica. Dejó fuera del alcance la vigilancia médica ocupacional, por tratarse de datos de salud cuyo tratamiento excede lo que el equipo puede sostener. Especificó la geolocalización como opcional y revocable y el reporte anónimo de actos inseguros, reconociendo que el trabajador puede temer represalias. Sujetó el tratamiento de DNI, teléfono, fotografías y ubicación a la Ley N° 29733 en el acuerdo de servicio del producto.<br><br>**TB2:** Decidió no cambiar el formulario por defecto hasta alcanzar el tamaño de muestra de 8.2.5, para no imponer a los trabajadores un cambio basado en ruido estadístico. Priorizó en el To-Be Sprint Backlog el aviso de cierre al reportante (TB05), porque el operario que no ve resultado deja de reportar, y la notificación de hallazgos críticos (TB04), que reduce el tiempo de exposición al riesgo. Planificó el registro de auditoría de exportaciones (TB03) como obligación derivada de la Ley N° 29733. Propuso ocultar al usuario la variante del experimento, señalada en la evaluación heurística como fuente de sesgo.<br><br>**TF:** Planteó la salida al mercado con el framework Gees (8.6.2) sin presentar el formulario rápido como un hecho comprobado mientras Q1 siga sin concluir. Recomendó filtrar por empresa la búsqueda por UUID antes de cualquier uso en producción, porque un reintento podría devolver datos de trabajadores de otra empresa. Vinculó el experimento del reporte anónimo (EXP-09) con la historia US116, que oculta la identidad del autor incluso al supervisor y al comité, para medir si el temor a represalias frena el reporte. | **Conclusión del grupo:** las decisiones de diseño de Resguardo se tomaron por quién lo usa y en qué condiciones: un operario con guantes, sin señal y con temor a represalias. Operación sin conexión, formulario corto, ubicación revocable y anonimato responden a ese contexto, y su efecto real todavía debe medirse con usuarios reales antes de afirmarlo. |

El enunciado del trabajo final pide, además del cuadro anterior, **una subsección por cada
integrante** en la que describa por escrito la relación entre el outcome, sus dimensiones y el
trabajo que ha realizado. Esas subsecciones son las que siguen; cada integrante redacta la suya.

### Esquirva León Miguel Juan Diego

<!-- COMPLETAR: redacción propia del integrante sobre los criterios 4.c.1 y 4.c.2. -->

### Mora Blas Diego Alonzo

<!-- COMPLETAR: redacción propia del integrante sobre los criterios 4.c.1 y 4.c.2. -->

### Villafuerte Tapia Renzo Alonso

#### Avance 1 (TB1)

**Sobre el criterio 4.c.1 — responsabilidad ética y profesional.**

La tentación más fuerte de un informe académico no es escribir mal: es presentar más de lo que se
construyó. Me tocó enfrentarla varias veces y en todas la decisión fue la misma, declarar el
límite en lugar de disimularlo.

El caso más claro fueron las fechas de los sprints. El informe describía sprints repartidos en
semanas, pero el historial de commits de los cuatro repositorios muestra que el desarrollo se
concentró en pocos días. Poner fechas semanales habría sido cómodo y lo habría desmentido
cualquiera que abriera GitHub, así que escribí en el Capítulo V que los sprints organizan el
alcance y no ventanas de calendario, con el periodo real, y añadí la limitación que eso implica:
un ciclo comprimido no permite la retroalimentación entre iteraciones que la práctica iterativa
busca.

El segundo caso fue el Product Backlog. Al especificar 162 elementos quedó claro que el producto
no cubre todo lo que la Ley N° 29783 exige. En lugar de redactar las historias en pasado como si
estuvieran hechas, separé por estado lo construido de lo propuesto, de modo que el lector sepa
exactamente qué puede demostrarse delante de él y qué no.

El tercero fue el de los datos de demostración. El comando `seed_demo` genera reportes, hallazgos
e inspecciones realistas, y esos datos podrían pasar por resultados del experimento A/B. Quedaron
etiquetados como datos de demostración en el propio panel, porque presentar datos simulados como
evidencia experimental no es un error de forma: es una afirmación falsa sobre lo que se midió.

Lo que aprendí es que la responsabilidad profesional en ingeniería de software se juega casi
siempre en lo que uno decide *no* afirmar. Un informe que declara sus límites es verificable; uno
que los esconde se cae con una sola pregunta.

**Sobre el criterio 4.c.2 — juicios informados y su impacto.**

Las decisiones de diseño de este producto no se tomaron por elegancia técnica sino por quién lo
va a usar y en qué condiciones, y eso cambió el resultado en cuatro puntos concretos.

En lo **social**, el usuario principal no es el profesional de SST sino el operario: una persona
de pie, con casco y guantes, con un celular Android de gama media que suele ser su único
dispositivo digital. Las plataformas del mercado están construidas alrededor del profesional y de
sus obligaciones documentales; un formulario de diez campos es gratis para quien trabaja sentado y
caro para quien está en un andamio. De ahí salió el formulario de tres pasos y, por el mismo
razonamiento, la geolocalización opcional y el reporte anónimo: un trabajador que teme la reacción
de su supervisor, o que no quiere que se registre dónde está, deja de reportar, y un sistema de
seguridad sin reportes no protege a nadie.

En lo **técnico condicionado por el contexto**, la operación sin conexión no es una funcionalidad
agregada: en obra, planta y unidad minera la señal falla, y un sistema que exige conectividad
permanente simplemente no recoge el dato. Por la misma lógica el alcance se limitó a Android
nativo en lugar de cubrir iOS, porque es lo que el segmento objetivo tiene en la mano, y la
decisión quedó escrita como tal y no como una omisión.

En lo **económico**, el modelo se propuso como suscripción escalonada por número de trabajadores,
de modo que una empresa pequeña pueda cumplir la ley sin pagar una plataforma dimensionada para
una grande. El beneficio para el cliente se midió en dos dimensiones verificables: el tiempo de
exposición al riesgo mientras el peligro no se corrige, que es el MTTR, y la exposición a multas
por no poder evidenciar la gestión ante SUNAFIL.

En lo **ético-legal**, el sistema almacena DNI, teléfono, fotografías tomadas en campo y
coordenadas de trabajadores. Eso es dato personal bajo la Ley N° 29733, y el acuerdo de servicio
quedó redactado sujetando su tratamiento a esa norma: finalidad limitada a la gestión de SST, sin
cesión a terceros, con aislamiento entre empresas aplicado en el backend y con devolución de la
información al terminar el servicio. Por la misma razón se dejó fuera del alcance la vigilancia
médica ocupacional: son datos de salud, y asumirlos sin la capacidad de protegerlos habría sido
peor que no cubrirlos.

Lo que me queda de esto es que un juicio informado en ingeniería no se parece a elegir la mejor
tecnología, sino a entender a quién le cuesta qué. La misma funcionalidad puede ser trivial para
un usuario y prohibitiva para otro, y el diseño correcto depende de cuál de los dos tienes
delante.

#### Avance 2 (TB2)

**Sobre el criterio 4.c.1 — responsabilidad ética y profesional.**

En este avance la presión fue la contraria a la del anterior: ya no se trataba de no inflar lo
construido, sino de no inflar lo medido. El panel del experimento A/B mostraba que el formulario
rápido generaba un 111,43 % más de reportes por usuario, y esa cifra, sola, parecía confirmar la
hipótesis e incluso superar su meta. Implementé en el API y en el panel web el intervalo de
confianza al 95 % con la prueba t de Welch y el aviso de datos de demostración (TB01 y TB02), y
corregí dos errores del cálculo que favorecían al formulario rápido: el panel contaba como
participante a un supervisor y usaba la aproximación normal con dos sujetos. Con eso a la vista,
el resultado honesto fue otro: el intervalo contiene el cero, la muestra es de dos y cuatro
operarios, y los datos los genera `seed_demo`. En el análisis de 8.4.1 escribí que no se rechaza H₀ y que el
experimento sirve para verificar la instrumentación, no para concluir sobre el negocio.

Con el mismo criterio declaré como simuladas las entrevistas de validación de 6.3.2 y reduje la
confianza de los aprendizajes que dependen solo de ellas. Una entrevista simulada puede ordenar
las preguntas para el piloto, pero presentarla como trabajo de campo sería atribuirle a usuarios
reales opiniones que nadie expresó.

**Sobre el criterio 4.c.2 — juicios informados y su impacto.**

Un resultado no concluyente también es una decisión con consecuencias. Si el equipo hubiera
cambiado el formulario por defecto a partir de ese +111,43 %, habría impuesto a todos los
trabajadores un cambio sostenido en ruido estadístico. Por eso la decisión de la sesión de
shareback fue mantener Q1 en ejecución hasta reunir el tamaño de muestra calculado en 8.2.5.

El To-Be Sprint Backlog lo ordené por el impacto sobre el trabajador y no por la facilidad técnica. El
aviso de cierre al reportante (TB05) responde a algo social: el operario que reporta y nunca ve
resultado deja de reportar. La notificación de hallazgos críticos (TB04) reduce el tiempo en que
una persona sigue expuesta a un peligro ya conocido. El registro de exportaciones (TB03) atiende
la Ley N° 29733, porque cada exportación saca de la plataforma fotografías, DNI y ubicaciones de
trabajadores, y alguien debe poder responder quién lo hizo y cuándo.

Lo que me deja este avance es que medir también tiene ética: un número sin su incertidumbre es una
forma elegante de afirmar más de lo que se sabe.

#### Trabajo Final (TF)

**Sobre el criterio 4.c.1 — responsabilidad ética y profesional.**

En la entrega final, la tentación era cerrar todas las secciones del capítulo VIII como si el
ciclo To-Be estuviera completo. No lo está: de las cinco historias To-Be, dos están implementadas
y tres no. Antes de escribir la evidencia revisé los commits de cada repositorio, y la evidencia
de 8.3.3 cita el commit y las pruebas de lo que existe y marca como pendiente lo que no. La
aplicación Android no recibió ningún work-item To-Be, y así lo dice el informe.

Lo mismo con las entrevistas To-Be. Están diseñadas para explicar el resultado del piloto real,
que todavía no se ejecuta. Registrar entrevistas que no ocurrieron para llenar la sección habría
sido fabricar evidencia, así que la sección deja la plantilla y el criterio de análisis, y declara
que el registro está pendiente.

Revisar el código también corrigió al propio informe: el registro público ya no permite elegir
el rol, y lo cubre una prueba, pero la búsqueda por UUID sigue sin filtrar por empresa. El corte
técnico del Anexo G refleja las dos cosas: lo que se corrigió y lo que sigue abierto.

**Sobre el criterio 4.c.2 — juicios informados y su impacto.**

El plan de salida al mercado (8.6.2) podía usar el +111,43 % del panel como argumento de venta. No
lo hace, porque ese número viene de datos de demostración y su intervalo contiene el cero.
Vender un producto con un resultado que no se sostiene sería trasladar el error al cliente, y en
seguridad laboral el cliente decide sobre la exposición al riesgo de sus trabajadores.

La recomendación de filtrar por empresa la búsqueda por UUID tiene el mismo fondo. Es un detalle
técnico con una consecuencia legal: un reintento de sincronización podría devolver el reporte de
otra empresa, con fotografías y datos de sus trabajadores, y eso es un tratamiento de datos
personales sin finalidad ni consentimiento bajo la Ley N° 29733.

Lo que me deja el trabajo final es que la parte más difícil de terminar un producto no es
construir lo que falta, sino describir con exactitud lo que hay.

---

## Estructura del repositorio

| Archivo | Contenido |
|---|---|
| `README.md` | Informe completo: carátula, registro de versiones, índice, Student Outcome, capítulos, conclusiones, bibliografía y anexos. |
| `assets/img/` | Imágenes: capturas, diagramas exportados, fotos del equipo, logos. |
| `assets/diagrams/` | Fuentes editables de los diagramas (`.drawio`, `.puml`, `.mmd`). |
| `tools/build.py` | Actualiza el índice del README e informa las marcas pendientes antes de exportar a PDF. |
| `CONTRIBUTING.md` | GitFlow, Conventional Commits y flujo de trabajo del informe. |

## Cómo actualizar y exportar el informe

```bash
python tools/build.py toc     # regenera el índice dentro del README
python tools/build.py         # actualiza el índice y muestra las marcas pendientes
```

Para el PDF de la entrega, exportar `README.md` respetando la nomenclatura del
enunciado: `upc-pre-202620-1asi0732-<NRC>-<startup>-report-tf.pdf`

---

# Capítulo I: Introducción

## 1.1. Startup Profile

### 1.1.1. Descripción de la Startup

**SST Solutions** es una startup de software peruana dedicada a llevar la gestión de
la seguridad y salud en el trabajo del papel al dato en tiempo real. Nace de una observación
concreta: en la mayoría de empresas medianas y pequeñas del país el sistema de gestión de SST
existe formalmente —hay matriz IPERC, hay comité, hay registros— pero funciona con semanas de
retraso respecto de lo que realmente ocurre en el frente de trabajo.

**Misión.** Reducir el tiempo entre que un trabajador detecta un peligro y la persona que puede
corregirlo se entera, entregando a las empresas peruanas herramientas que hagan del cumplimiento
de la Ley N° 29783 una consecuencia de operar bien, y no un trámite que se resuelve el día antes
de una inspección.

**Visión.** Ser la plataforma de referencia para la gestión operativa de SST en la mediana
empresa peruana, en los sectores donde el riesgo es alto y la digitalización es baja:
construcción, manufactura, minería de menor escala y logística.

**Producto.** *Resguardo*, un sistema de gestión de SST compuesto por una aplicación móvil
Android para el trabajador de campo, un panel web para el supervisor y el comité de SST, y una
API REST que ambos consumen.

### 1.1.2. Perfiles de integrantes del equipo

<!-- IMAGEN REQUERIDA: una foto por integrante, cuadrada y de aproximadamente 400x400 px, en
     assets/img/perfil-1.jpg, perfil-2.jpg y perfil-3.jpg -->

**Integrante 1**

| | |
|---|---|
| <img src="assets/img/perfil-1.jpg" width="130"> | **Esquirva León Miguel Juan Diego**<br>**Código:** U202310837<br>**Carrera:** Ingeniería de Software<br><br><!-- COMPLETAR: párrafo de resumen. Indicar los principales conocimientos técnicos y habilidades que aporta al equipo, siendo concreto: lenguajes, frameworks, herramientas y experiencias previas relevantes. --> |

**Integrante 2**

| | |
|---|---|
| <img src="assets/img/perfil-2.jpg" width="130"> | **Mora Blas Diego Alonzo**<br>**Código:** U20231C069<br>**Carrera:** Ingeniería de Software<br><br><!-- COMPLETAR: párrafo de resumen con los conocimientos técnicos y habilidades que aporta al equipo. --> |

**Integrante 3**

| | |
|---|---|
| <img src="assets/img/perfil-3.jpg" width="130"> | **Villafuerte Tapia Renzo Alonso**<br>**Código:** U202310670<br>**Carrera:** Ingeniería de Software<br><br>Aporta al equipo el desarrollo de extremo a extremo de las tres piezas del producto: el API REST en Python con Django y Django REST Framework, incluida la autenticación con JWT y el aislamiento de datos entre empresas; el panel web en React con TypeScript y Vite; y la aplicación Android nativa en Kotlin con Jetpack Compose, donde implementó la operación sin conexión con Room y WorkManager. Se encargó también de la configuración del flujo de trabajo del equipo —GitFlow, Conventional Commits con validación por hooks e integración continua en GitHub Actions— y de la especificación del backlog y de los Sprint Backlogs del informe. |

## 1.2. Solution Profile

### 1.2.1. Antecedentes y problemática

La Ley N° 29783, Ley de Seguridad y Salud en el Trabajo, y su reglamento, el D.S. N° 005-2012-TR,
obligan a toda empresa peruana a implementar un Sistema de Gestión de Seguridad y Salud en el
Trabajo. Ese sistema incluye, como mínimo, un comité de SST —o un supervisor cuando la empresa
tiene menos de veinte trabajadores—, una matriz IPERC de identificación de peligros y evaluación
de riesgos, el registro de actos y condiciones inseguras, el control de entrega de equipos de
protección personal y un programa de inspecciones periódicas.

En la práctica, en la mediana y pequeña empresa ese sistema opera así:

1. Un trabajador detecta una condición peligrosa —una escalera rota, un cable expuesto, un piso
   mojado sin señalizar— pero **no tiene una forma simple de reportarla**. Debe llenar un
   formato en papel, o avisar verbalmente a su jefe inmediato, que puede olvidarlo.
2. Cuando el reporte sí se registra, **queda en una hoja de cálculo o en un cuaderno físico**,
   sin hora exacta, sin fotografía y sin ubicación.
3. La matriz IPERC, que debería alimentarse de lo que ocurre en campo, **se actualiza en
   revisiones esporádicas**, a veces con meses de diferencia respecto de los hechos.
4. Ante una inspección de SUNAFIL, la empresa **no puede evidenciar** que gestiona sus riesgos:
   tiene los documentos, pero no la trazabilidad entre el hallazgo, la acción correctiva y su
   verificación.
5. Cuando ocurre un accidente grave, se descubre que el peligro **ya había sido advertido** y
   que nadie le hizo seguimiento.

El problema, resumido: **el dato de seguridad existe en la cabeza de los trabajadores o en
papel, pero no fluye a tiempo hacia quien puede actuar.**

**Objetivos del proyecto**

| # | Objetivo |
|---|---|
| O1 | Reducir a menos de un minuto de trabajo del operario el tiempo entre la detección de un peligro y su registro formal, incluso sin conectividad en obra, mina o planta. |
| O2 | Dar al comité de SST trazabilidad completa del hallazgo: quién reportó, quién fue asignado, qué se hizo y cuándo se cerró. |
| O3 | Mantener la matriz IPERC alimentada por hallazgos reales de campo y no solo por revisiones periódicas. |
| O4 | Producir, en un clic, la evidencia documental que una inspección de SUNAFIL requiere. |

**Restricciones y alcance**

| # | Restricción |
|---|---|
| R1 | La aplicación móvil se desarrolla para Android nativo. iOS queda fuera del alcance por la distribución de dispositivos del segmento objetivo. |
| R2 | El producto cubre la gestión operativa del SGSST; no incluye vigilancia médica ocupacional ni exámenes médicos ocupacionales (EMO). |
| R3 | El experimento del curso se limita a una hipótesis sobre el formulario de reporte; el resto de funcionalidades no forma parte del diseño experimental. |
| R4 | El desarrollo lo ejecuta un equipo de un integrante en un ciclo académico, lo que acota el alcance a un producto mínimo funcional y verificable. |

#### 1.2.1.1. The 5 'W's and 2 'H's

| Pregunta | Respuesta |
|---|---|
| **Who** (¿Quién?) | Trabajadores de campo (operarios) que detectan peligros; supervisores de SST y miembros del comité de SST que deben gestionarlos; la empresa, como sujeto obligado ante SUNAFIL. |
| **What** (¿Qué?) | El dato de seguridad —actos y condiciones inseguras, inspecciones, entregas de EPP, acuerdos del comité— no llega a tiempo ni de forma verificable a quien puede actuar sobre él. |
| **Where** (¿Dónde?) | En frentes de trabajo de empresas medianas y pequeñas peruanas: obras de construcción, plantas, almacenes y unidades mineras, donde además la conectividad es intermitente. |
| **When** (¿Cuándo?) | Desde la entrada en vigor de la Ley N° 29783 (2011) la obligación existe, pero el problema se manifiesta en el día a día: en cada turno en que se detecta un peligro y no se registra. |
| **Why** (¿Por qué?) | Porque el canal de reporte disponible —papel o aviso verbal— impone un costo de tiempo y fricción mayor que el beneficio percibido por el trabajador, y porque el registro resultante no es trazable ni auditable. |
| **How** (¿Cómo?) | Con una aplicación móvil que permite reportar en segundos con foto y geolocalización, funcionando sin conexión y sincronizando después, y un panel web donde el comité asigna, cierra y evidencia. |
| **How much** (¿Cuánto?) | El costo del problema se mide en dos dimensiones: el tiempo de exposición al riesgo mientras el peligro no se corrige (MTTR), y la exposición económica ante multas de SUNAFIL por no evidenciar la gestión del riesgo. <!-- COMPLETAR: rango de multas vigente según la escala de infracciones de SUNAFIL, citando la norma --> |

### 1.2.2. Lean UX Process

#### 1.2.2.1. Lean UX Problem Statements

**Dominio.** Gestión operativa de la seguridad y salud en el trabajo en empresas peruanas
obligadas por la Ley N° 29783.

**Segmentos de clientes.**
- Trabajadores de campo (operarios) de empresas medianas y pequeñas de alto riesgo.
- Supervisores de SST y miembros del comité de SST de esas mismas empresas.

**Pain points.**
- Reportar un peligro cuesta más esfuerzo del que el trabajador está dispuesto a invertir.
- El registro en papel o en hoja de cálculo carece de fecha exacta, evidencia fotográfica y
  ubicación, por lo que no sirve como prueba ante una inspección.
- El comité de SST descubre los peligros tarde y no tiene forma de demostrar el seguimiento.
- La matriz IPERC envejece y deja de reflejar los riesgos reales de la operación.

**Gap.** Las soluciones disponibles en el mercado están construidas alrededor del profesional de
SST y de sus obligaciones documentales, no alrededor del operario que detecta el peligro. El
formulario de reporte típico exige más de diez campos y presupone conectividad permanente.

**Visión / estrategia.** Convertir al trabajador de campo en el sensor principal del sistema de
gestión, bajando la fricción del reporte hasta que reportar sea más barato que no reportar, y
usando ese flujo de datos para mantener vivo el resto del sistema.

**Segmento inicial.** Empresas constructoras medianas de Lima Metropolitana, de entre 20 y 200
trabajadores, con comité de SST constituido y operaciones en obra.

#### 1.2.2.2. Lean UX Assumptions

**Business assumptions**

1. Creemos que nuestros clientes son empresas medianas obligadas por la Ley N° 29783 que ya
   tienen un comité de SST constituido.
2. Estos clientes pueden ser atendidos con una solución SaaS por suscripción mensual según
   número de trabajadores.
3. El valor principal que el cliente quiere de nuestro producto es reducir su exposición a
   sanciones y accidentes, evidenciando gestión real y no solo documentación.
4. El cliente también obtiene reducción del tiempo administrativo que hoy consume consolidar
   registros dispersos.
5. Conseguiremos la mayoría de clientes a través de consultoras de SST y de referencias en el
   sector construcción.
6. Haremos dinero mediante suscripción mensual por empresa, escalonada por número de
   trabajadores activos.
7. Nuestra competencia principal en el mercado son plataformas SST orientadas al profesional de
   salud ocupacional, como SELERIA y GISSAT.
8. Los venceremos por la experiencia del operario en campo: reporte en segundos y operación sin
   conexión.
9. El mayor riesgo del producto es que los trabajadores no adopten la aplicación y el sistema
   quede tan vacío como el cuaderno que reemplaza.
10. Resolveremos esto midiendo la adopción como métrica de producto desde el primer día, y
    experimentando sobre la fricción del formulario de reporte.

**User assumptions**

| Pregunta | Supuesto |
|---|---|
| ¿Quién es el usuario? | El operario de campo, con casco y guantes, que usa su propio celular de gama media o baja. |
| ¿Dónde encaja el producto en su trabajo? | En el momento exacto en que ve el peligro, sin interrumpir su tarea más de un minuto. |
| ¿Qué problemas tiene? | Reportar le cuesta tiempo, no ve resultado de haber reportado antes, y a veces teme la reacción del supervisor. |
| ¿Cuándo y cómo lo usa? | De pie, con una mano, en exteriores, con conectividad intermitente. |
| ¿Qué funcionalidades son importantes? | Tomar foto, elegir el tipo de peligro y enviar. Todo lo demás es opcional. |
| ¿Cómo debe verse y comportarse? | Objetivos táctiles grandes, texto corto, confirmación inmediata de que el reporte quedó guardado. |

**Feature assumptions**

1. Creemos que un formulario de tres pasos aumentará la frecuencia de reportes de los operarios.
2. Creemos que guardar el reporte localmente antes de enviarlo evitará la pérdida de reportes en
   zonas sin cobertura.
3. Creemos que la fotografía obligatoria mejorará la capacidad del comité de priorizar sin ir al
   lugar.
4. Creemos que mostrar al operario el estado de sus reportes anteriores sostendrá la adopción en
   el tiempo.
5. Creemos que exportar la evidencia a Excel reducirá el tiempo de preparación ante una
   inspección de SUNAFIL.

#### 1.2.2.3. Lean UX Hypothesis Statements

**H1 — Fricción del reporte (hipótesis central del experimento)**

> **Creemos que** un aumento en la frecuencia de reportes de actos y condiciones inseguras
> **se logrará si** el operario de campo **obtiene** un flujo de reporte de tres a cuatro toques
> con fotografía **con** un formulario tipo asistente en lugar del formulario tradicional de
> diez o más campos.
> **Sabremos que** hemos tenido éxito **cuando** el grupo expuesto al formulario rápido registre
> una cantidad de reportes por usuario significativamente mayor que el grupo expuesto al
> formulario largo, durante el periodo de medición.

**H2 — Operación sin conexión**

> **Creemos que** la reducción de reportes perdidos **se logrará si** el operario **obtiene**
> la certeza de que su reporte quedó guardado **con** un almacenamiento local que sincroniza
> automáticamente al recuperar la señal.
> **Sabremos que** hemos tenido éxito **cuando** la proporción de reportes creados sin conexión
> que llegan al servidor sea cercana al total, sin duplicados.

**H3 — Trazabilidad del hallazgo**

> **Creemos que** una reducción del tiempo de cierre de hallazgos **se logrará si** el supervisor
> de SST **obtiene** visibilidad inmediata y asignación de responsable **con** un panel web que
> concentra los reportes en tiempo real.
> **Sabremos que** hemos tenido éxito **cuando** el MTTR de hallazgos disminuya respecto de la
> línea base del proceso en papel.

**H4 — Evidencia ante la autoridad**

> **Creemos que** una reducción del tiempo de preparación ante inspecciones **se logrará si**
> el responsable de SST **obtiene** los registros consolidados **con** exportaciones a Excel de
> reportes, IPERC, EPP, inspecciones y actas del comité.
> **Sabremos que** hemos tenido éxito **cuando** el tiempo declarado para armar el expediente se
> reduzca respecto del procedimiento manual actual.

#### 1.2.2.4. Lean UX Canvas

<!-- IMAGEN REQUERIDA: exportar el Lean UX Canvas desde UXPressia, Miro o Figma a
     assets/img/lean-ux-canvas.png -->

![Lean UX Canvas](assets/img/lean-ux-canvas.png)

| Bloque | Contenido |
|---|---|
| **1. Business Problem** | Las empresas peruanas obligadas por la Ley N° 29783 no logran que el dato de seguridad fluya desde el frente de trabajo hasta quien puede actuar, lo que las expone a accidentes evitables y a sanciones por no evidenciar gestión del riesgo. |
| **2. Business Outcomes** | Aumento de reportes por trabajador activo; reducción del MTTR de hallazgos; aumento de la tasa de cumplimiento de inspecciones programadas; reducción del tiempo de preparación de evidencia. |
| **3. Users** | Operario de campo; supervisor de SST; miembro del comité de SST. |
| **4. User Outcomes & Benefits** | El operario reporta sin perder tiempo y ve que su reporte tuvo consecuencia. El supervisor deja de perseguir papeles y prioriza por severidad. El comité sustenta su gestión con evidencia trazable. |
| **5. Solutions** | App Android con reporte en tres pasos y operación sin conexión; panel web de seguimiento; matriz IPERC alimentada por hallazgos; control de EPP; programa de inspecciones; actas del comité; exportación de evidencia. |
| **6. Hypotheses** | Las hipótesis H1 a H4 de la sección anterior. |
| **7. What's the most important thing we need to learn first?** | Si la fricción del formulario es realmente el factor que determina la frecuencia de reporte del operario. |
| **8. What's the least amount of work to learn the next most important thing?** | Implementar las dos variantes del formulario tras una asignación determinística por usuario y comparar reportes por usuario entre ambos grupos. |

## 1.3. Segmentos objetivo

**Segmento 1 — Trabajador de campo (operario)**

Hombres y mujeres de entre 20 y 55 años que desempeñan labores operativas en obra, planta,
almacén o unidad minera. Usan teléfonos Android de gama media o baja como principal —y con
frecuencia único— dispositivo digital. Su jornada transcurre de pie, con equipos de protección
puestos, y su interacción con sistemas de la empresa se limita a marcar asistencia y firmar
formatos. Son quienes primero ven el peligro y, hoy, quienes menos herramientas tienen para
comunicarlo.

**Segmento 2 — Supervisor de SST y miembro del comité**

Profesionales o técnicos en seguridad, entre 25 y 50 años, responsables de que el sistema de
gestión funcione y de responder ante la autoridad. Trabajan con computadora y celular, manejan
hojas de cálculo y formatos, y dedican una parte sustancial de su tiempo a consolidar
información dispersa en lugar de a intervenir sobre el riesgo. Son el usuario que decide la
compra o la recomienda.

---

# Capítulo II: Requirements Elicitation & Analysis

## 2.1. Competidores

Se identificaron tres competidores con oferta digital para la gestión de SST en el mercado
peruano y regional. Los dos primeros son competidores directos que operan en Perú y declaran
cumplimiento de la Ley N° 29783; el tercero es un competidor indirecto orientado a la
normativa colombiana, relevante porque marca la tendencia regional del segmento.

| Competidor | Tipo | Posicionamiento declarado |
|---|---|---|
| **SELERIA** | Directo | Software de salud y seguridad en el trabajo diseñado específicamente para la normativa peruana. Declara más de 200 empresas clientes y más de 15 años de experiencia en el sector. Cubre salud ocupacional (EMO, vigilancia médica, triaje) y seguridad (IPERC, actos y condiciones inseguras, capacitaciones, inspecciones, investigación de incidentes, entrega de EPP y comité de SST). Cuenta con aplicación móvil propia, *Seleria+*, para iOS y Android, con la que el trabajador registra checklists, inspecciones y cargos de EPP. |
| **GISSAT Perú** | Directo | Plataforma para la gestión integral de SST que combina software SaaS con un servicio de gestión ejecutado por un equipo profesional. Declara más de 260 empresas clientes y 120 000 trabajadores registrados, desde organizaciones de 70 hasta 17 000 trabajadores, con manejo de contratistas y múltiples sedes. Menciona vigilancia médica, mapas de riesgo, registro de accidentes, IPER/IPERC, inspecciones, comité de SST y programa anual. No declara explícitamente aplicación móvil. |
| **SG-SST APP** | Indirecto | Plataforma colombiana orientada a profesionales de salud ocupacional para el diseño e implementación del SG-SST bajo normativa colombiana. Cubre planeación anual, capacitaciones, exámenes ocupacionales, investigación de incidentes, registros de trabajadores, informes estadísticos y conformación del COPASST. No declara aplicación móvil, modo sin conexión, IPERC ni gestión de EPP. |

### 2.1.1. Análisis competitivo

| **Competitive Analysis Landscape** | | | | |
|---|---|---|---|---|
| **¿Por qué llevar a cabo este análisis?** | Entender si el mercado peruano de software SST ya resuelve la captura del dato en el frente de trabajo, o si las soluciones existentes se concentran en la gestión documental del profesional de SST, para determinar dónde puede competir un entrante con recursos limitados. | | | |
| | **SST Solutions — Resguardo** | **SELERIA** | **GISSAT Perú** | **SG-SST APP** |
| **Overview** | Plataforma de gestión operativa de SST centrada en la captura del hallazgo en campo. App Android + panel web + API REST. | Suite integral de salud ocupacional y seguridad para el mercado peruano, con app móvil complementaria. | Plataforma SaaS de gestión integral de SST combinada con servicio profesional de acompañamiento. | Plataforma documental para el diseño e implementación del SG-SST colombiano. |
| **Ventaja competitiva: ¿qué valor ofrece a los clientes?** | Reporte en tres toques con foto y GPS, operación sin conexión con sincronización posterior sin duplicados, y trazabilidad completa del hallazgo hasta su cierre. | Amplitud funcional: integra la dimensión médico-ocupacional que la mayoría de competidores no cubre. | Software más servicio: la empresa no solo compra una herramienta, subcontrata parte de la gestión. | Simplifica el cumplimiento documental para el profesional de SST colombiano. |
| **Mercado objetivo** | Empresas medianas peruanas de 20 a 200 trabajadores en sectores de alto riesgo, con comité de SST constituido. | Empresas peruanas de diverso tamaño; declara más de 200 clientes. | Empresas peruanas de 70 a 17 000 trabajadores, incluidas las de múltiples sedes y contratistas. | Empresas colombianas de cualquier tamaño y actividad económica. |
| **Estrategias de marketing** | Alianza con consultoras de SST y referencia sectorial en construcción. | Trayectoria y cartera de clientes como prueba social. | Escala declarada (260 empresas, 120 000 trabajadores) y propuesta de servicio gestionado. | Especialización normativa y orientación al profesional independiente. |
| **Productos y servicios** | Reportes de actos y condiciones inseguras, matriz IPERC versionada, control de EPP, inspecciones programadas, comité y actas, métricas y exportación de evidencia. | Salud ocupacional completa más módulos de seguridad; app móvil para trabajadores. | Vigilancia médica, mapas de riesgo, accidentes, IPERC, inspecciones, comité, programa anual. | Planeación anual, capacitaciones, exámenes, investigación de incidentes, COPASST. |
| **Precios y costos** | Suscripción mensual escalonada por número de trabajadores activos. <!-- COMPLETAR: definir rango --> | No publicado; comercialización por cotización. | No publicado; comercialización por cotización. | No publicado en el sitio consultado. |
| **Canales de distribución (web y/o móvil)** | Web (panel) y móvil Android nativo. | Web y móvil (iOS y Android). | Web; no declara canal móvil. | Web. |

**Análisis FODA frente a la competencia**

| | **SST Solutions — Resguardo** | **SELERIA** | **GISSAT Perú** | **SG-SST APP** |
|---|---|---|---|---|
| **Fortalezas** | Experiencia de reporte diseñada para el operario y no para el profesional de SST; operación sin conexión con idempotencia comprobada; trazabilidad del hallazgo hasta su cierre; evidencia exportable. | Cobertura funcional más amplia del mercado, incluyendo salud ocupacional; trayectoria y cartera consolidada; app móvil propia. | Escala comprobada y capacidad de atender operaciones multisede y con contratistas; combina producto con servicio. | Foco normativo claro y producto sencillo para un profesional que trabaja solo. |
| **Debilidades** | Producto nuevo sin cartera ni trayectoria; alcance acotado (no cubre salud ocupacional); equipo mínimo. | El peso de la suite puede traducirse en formularios extensos, poco aptos para uso en campo; no declara operación sin conexión. | Sin canal móvil declarado, la captura del dato sigue dependiendo del escritorio. | No aplica a la normativa peruana; sin móvil, sin IPERC ni EPP. |
| **Oportunidades** | La conectividad intermitente en obra y mina es un problema real que ningún competidor declara resolver; la fiscalización de SUNAFIL empuja la demanda de evidencia trazable. | Profundizar su app móvil hacia la captura en campo. | Incorporar canal móvil aprovechando su base instalada. | Expandirse a Perú adaptando su producto a la Ley N° 29783. |
| **Amenazas** | Que un competidor con cartera instalada replique el flujo de reporte rápido antes de que el producto gane tracción. | Entrantes especializados en la experiencia de campo. | Competidores con canal móvil nativo. | Regulación local que dificulta la expansión regional. |

### 2.1.2. Estrategias y tácticas frente a competidores

**Estrategia 1 — Competir donde el tamaño no protege: la experiencia del operario.**
Ninguno de los competidores declara operación sin conexión ni un flujo de reporte de pocos
toques. Táctica: sostener el flujo de tres pasos como decisión de producto no negociable y
medirla experimentalmente, de modo que la ventaja esté sustentada en datos y no en opinión.

**Estrategia 2 — No competir en amplitud funcional.**
Intentar igualar la cobertura de una suite con quince años de desarrollo sería perder por
definición. Táctica: declarar explícitamente fuera de alcance la vigilancia médica ocupacional
y concentrar el producto en el ciclo hallazgo → asignación → cierre → evidencia.

**Estrategia 3 — Hacer de la evidencia el argumento de venta.**
El comprador no compra una app, compra tranquilidad ante una inspección. Táctica: exportación
a Excel de los cinco registros obligatorios y trazabilidad demostrable de cada hallazgo, con
la documentación del API abierta como prueba de seriedad técnica.

**Estrategia 4 — Entrar por el canal del consultor.**
Las consultoras de SST atienden varias empresas medianas a la vez y sufren en carne propia la
consolidación manual de registros. Táctica: modelo de referidos con las consultoras como primer
canal, en lugar de venta directa.

## 2.2. Entrevistas

### 2.2.1. Diseño de entrevistas

**Objetivo general.** Comprender cómo se detecta, comunica y gestiona hoy un peligro en el
frente de trabajo, y qué impide que ese circuito funcione, antes de proponer solución alguna.

**Segmento 1 — Trabajador de campo (operario)**

*Preguntas demográficas y de contexto*

1. ¿Cuál es tu nombre, tu edad y en qué distrito vives?
2. ¿Qué haces exactamente en tu trabajo y desde hace cuánto tiempo?
3. ¿Qué celular usas? ¿Lo llevas contigo durante la jornada?
4. ¿Cómo es la señal en el lugar donde trabajas?

*Preguntas principales*

5. Cuéntame de la última vez que viste algo peligroso en tu trabajo. ¿Qué era y qué hiciste?
6. ¿A quién se lo comunicaste? ¿Cómo? ¿Qué pasó después?
7. ¿Alguna vez viste algo peligroso y decidiste no reportarlo? ¿Qué te hizo decidir eso?
8. ¿Cómo se reportan formalmente los actos y condiciones inseguras en tu empresa?
9. ¿Cuánto tiempo te toma llenar ese formato? ¿Qué es lo más incómodo de hacerlo?
10. ¿Te enteras de si lo que reportaste se corrigió? ¿Cómo?
11. Si reportar te tomara menos de un minuto desde tu celular, ¿lo harías más seguido? ¿Qué te
    haría dudar?

*Preguntas complementarias*

12. ¿Qué te preocupa cuando reportas algo que hizo mal un compañero o un jefe?
13. ¿Qué equipos de protección te entregan y cómo firmas que los recibiste?
14. ¿Participas o has participado en el comité de SST? ¿Sabes qué se acuerda ahí?

**Segmento 2 — Supervisor de SST / miembro del comité**

*Preguntas demográficas y de contexto*

1. ¿Cuál es tu nombre, tu edad, tu formación y tu cargo?
2. ¿De cuántos trabajadores y cuántas sedes eres responsable?
3. ¿Qué herramientas usas hoy para gestionar el sistema de SST?

*Preguntas principales*

4. Descríbeme qué pasa desde que un trabajador detecta un peligro hasta que se corrige.
5. ¿Cuánto tiempo pasa, en promedio, entre el reporte y el cierre del hallazgo? ¿Cómo lo sabes?
6. ¿Cómo mantienes actualizada la matriz IPERC? ¿Cada cuánto la revisas realmente?
7. ¿Cómo controlas el programa de inspecciones y qué tan seguido se cumple?
8. ¿Cómo registras la entrega de EPP y cómo demuestras que el trabajador la recibió?
9. Cuéntame de la última inspección de SUNAFIL o auditoría interna. ¿Qué te pidieron y cuánto
   tiempo te tomó reunirlo?
10. ¿Qué información te falta hoy para tomar mejores decisiones de seguridad?
11. Si tuvieras los reportes entrando en tiempo real con foto y ubicación, ¿qué cambiaría en tu
    trabajo?

*Preguntas complementarias*

12. ¿Qué software de SST has evaluado o usado? ¿Por qué lo dejaste o no lo adoptaste?
13. ¿Quién decide la compra de una herramienta así en tu empresa y qué argumento pesa más?
14. ¿Cómo se convoca y documenta el comité de SST?

**Buenas prácticas aplicadas en el diseño.** Las preguntas evitan inducir la respuesta (no se
pregunta "¿te gustaría una app?" sino qué hizo la última vez), parten de lo concreto y
reciente antes de lo general, y dejan las preguntas sobre la solución para el final, de modo
que no contaminen el relato del problema.

### 2.2.2. Registro de entrevistas

Se entrevistó a ocho personas, cuatro por segmento objetivo, siguiendo la guía de 2.2.1. Todas
las entrevistas las condujo Villafuerte Tapia Renzo Alonso. Los entrevistados se identifican
solo por su nombre de pila para proteger su relación con sus empleadores.

<!-- COMPLETAR: fecha, duración, modalidad y enlace al video (con el minuto de inicio) de cada
     entrevista. -->

| N° | Entrevistado | Edad | Distrito / ciudad | Segmento | Cargo y rubro |
|---|---|---|---|---|---|
| E1 | Juan | 45 | San Juan de Lurigancho | Operario | Fierrero, construcción |
| E2 | Luis | 25 | Callao | Operario | Operador de montacargas, almacén logístico |
| E3 | María | 38 | Ate | Operario | Operaria de inyectoras, fábrica de plásticos |
| E4 | Carlos | 42 | Arequipa | Operario | Técnico electricista, campamento minero |
| E5 | Roberto | 34 | — | Supervisor | Supervisor de SST, obra de edificación (120 trabajadores) |
| E6 | Andrea | 30 | — | Supervisor | Coordinadora de SST, logística y transporte (3 sedes, 250 trabajadores) |
| E7 | Jorge | 45 | — | Supervisor / Comité | Jefe de SST, planta de manufactura (400 trabajadores) |
| E8 | Silvia | 28 | — | Supervisor | Responsable de SST, empresa contratista de servicios (80 trabajadores) |

#### Segmento 1 — Trabajador de campo (operario)

**Entrevista E1 — Juan, fierrero**

| Campo | Detalle |
|---|---|
| Entrevistado | Juan, 45 años, San Juan de Lurigancho |
| Cargo | Fierrero en obras de construcción, 15 años en el oficio |
| Entrevistador | Villafuerte Tapia Renzo Alonso |
| Fecha, duración y modalidad | <!-- COMPLETAR --> |
| Video | <!-- COMPLETAR: enlace con minuto de inicio --> |

Juan lleva su Android en el bolsillo durante toda la jornada, pero en los sótanos, donde arma
zapatas, la señal desaparece por completo. La última condición insegura que vio fue un andamio
sin rodapiés; se la gritó al capataz, que mandó a un ayudante a colocar las maderas. Admite que
no reporta los actos menores, como un compañero sin lentes, porque avisar al prevencionista
puede paralizar la obra por horas y los compañeros lo tildan de «soplón». El canal formal es una
tarjeta de cartulina que se pide en la oficina de seguridad: llenarla toma unos cinco minutos,
pero con las manos llenas de óxido y cemento implica dejar el frente, lavarse y caminar hasta
la oficina, y «da flojera». Nunca le informan si lo reportado se corrigió; se entera si vuelve a
pasar por el lugar. Usaría un reporte de menos de un minuto desde su celular, con una condición:
que no vaya con su nombre cuando la falta es de un compañero, porque con los compañeros arriesga
«la bronca» y con el jefe, el trabajo. Firma la entrega de EPP en un registro impreso y sabe que
existe un comité de SST solo por las hojas del periódico mural.

**Entrevista E2 — Luis, operador de montacargas**

| Campo | Detalle |
|---|---|
| Entrevistado | Luis, 25 años, Callao |
| Cargo | Operador de montacargas en un almacén logístico, 3 años |
| Entrevistador | Villafuerte Tapia Renzo Alonso |
| Fecha, duración y modalidad | <!-- COMPLETAR --> |
| Video | <!-- COMPLETAR: enlace con minuto de inicio --> |

Luis usa un iPhone que lleva siempre en la cabina del montacargas, y el almacén tiene WiFi en
casi todas las naves. Cuando vio la base de un rack golpeada, le tomó una foto y se la mandó por
WhatsApp a su supervisor; horas después acordonaron el área y cambiaron el pilar. No reporta
cajas mal apiladas ni pallets astillados porque son «el día a día». El canal formal es un
formulario de Google en la computadora de la entrada del almacén: toma unos diez minutos y casi
siempre hay que hacer cola porque la usan los despachadores. A veces se entera del cierre por
una foto que el supervisor manda al grupo de WhatsApp. Usaría a diario un reporte rápido desde
su celular, siempre que funcione con el WiFi del almacén y no consuma sus datos móviles. Evita
reportar actos de sus compañeros —prefiere decírselo a ellos—, pero las condiciones de la
empresa las reporta sin problema. Firma la entrega de EPP en un Excel impreso. Votó en la
elección del comité, aunque percibe que «solo se reúnen para comer galletas» porque no ve
cambios en el almacén.

**Entrevista E3 — María, operaria de producción**

| Campo | Detalle |
|---|---|
| Entrevistado | María, 38 años, Ate |
| Cargo | Operaria de inyectoras en una fábrica de plásticos, 8 años |
| Entrevistador | Villafuerte Tapia Renzo Alonso |
| Fecha, duración y modalidad | <!-- COMPLETAR --> |
| Video | <!-- COMPLETAR: enlace con minuto de inicio --> |

María tiene un Motorola básico, pero la política de la planta prohíbe entrar con el celular:
se queda en su casillero hasta la hora de almuerzo. Ante un cable pelado que botaba chispas
cerca de su máquina, la detuvo y fue a buscar al mecánico de turno, que cortó la energía y lo
aisló. Los derrames pequeños de agua no los reporta porque limpiarlos ella misma es más rápido
que llenar el papel. El formato formal es una hoja de incidente junto al botiquín, de cinco a
ocho minutos, que le resulta incómoda porque pide clasificar el «nivel de severidad» o el
«tipo de riesgo ergonómico o locativo», términos que no siempre entiende. Se entera de la
corrección cuando al día siguiente encuentra la máquina reparada. No podría reportar desde su
celular dentro de planta: haría falta una tablet de la empresa cerca de la línea o cambiar la
regla. Su temor es que el jefe de turno le grite por haber parado la producción si considera
que el problema «no era para tanto». Firma un kárdex físico por sus EPP, que le cambian cada
seis meses, y no participa en el comité.

**Entrevista E4 — Carlos, técnico electricista minero**

| Campo | Detalle |
|---|---|
| Entrevistado | Carlos, 42 años, Arequipa |
| Cargo | Técnico electricista en un campamento minero, más de 10 años en minería |
| Entrevistador | Villafuerte Tapia Renzo Alonso |
| Fecha, duración y modalidad | <!-- COMPLETAR --> |
| Video | <!-- COMPLETAR: enlace con minuto de inicio --> |

Carlos usa un celular resistente a golpes que lleva siempre, aunque en el tajo hay zonas sin
datos ni voz donde solo funciona la radio troncalizada. Al ver una camioneta estacionada en
pendiente sin tacos, llamó por radio al centro de control y un supervisor ubicó al chofer. En
la mina siempre se reporta: «si ves algo y te haces el loco, te pueden despedir». El canal
formal es una libreta «Pare y Reporte» autocopiativa de tres copias que se llena en tres
minutos; lo molesto es que con polvo o lluvia el papel se ensucia o se rompe. Sabe qué se
corrigió porque en las charlas de cinco minutos de la semana siguiente leen las estadísticas y
las medidas tomadas. Usaría feliz un reporte desde el celular, con una condición explícita: que
la aplicación guarde el reporte cuando no hay señal y lo envíe al recuperar conexión. La
política de cero represalias funciona y no teme reportar a nadie. Firma la entrega de EPP con
su huella en un lector conectado al sistema del almacén y participa activamente en el comité,
donde se revisan investigaciones de accidentes y el presupuesto de seguridad.

#### Segmento 2 — Supervisor de SST y miembro del comité

**Entrevista E5 — Roberto, supervisor de SST en construcción**

| Campo | Detalle |
|---|---|
| Entrevistado | Roberto, 34 años |
| Formación y cargo | Ingeniero de Higiene y Seguridad; Supervisor de SST en una obra de edificación de 20 pisos, 120 trabajadores de varias subcontratas |
| Entrevistador | Villafuerte Tapia Renzo Alonso |
| Fecha, duración y modalidad | <!-- COMPLETAR --> |
| Video | <!-- COMPLETAR: enlace con minuto de inicio --> |

Roberto gestiona todo con Excel, grupos de WhatsApp y un archivador de lomo ancho. Los hallazgos
le llegan por WhatsApp o a gritos en obra; él va, toma foto, lo anota en un cuaderno y busca al
residente para que asigne personal o compre material. Cierra en dos o tres días, y lo sabe
porque cada viernes vacía el cuaderno a su Excel. Reconoce que la matriz IPERC solo se actualiza
tras un accidente o al empezar una etapa fuerte de la obra, y que cumple apenas el 60 % de las
inspecciones porque el día se le va «apagando incendios». La entrega de EPP se registra en el
formato físico con firma y huella. En la última visita de SUNAFIL le pidieron los registros de
entrega de arneses y las capacitaciones de trabajo en altura: le tomó casi cuatro horas
encontrarlos y escanearlos. Le falta saber qué subcontratista genera más condiciones inseguras.
Con reportes en tiempo real con foto y ubicación dejaría de «caminar a ciegas» y mandaría al
prevencionista directo al punto crítico. Evaluaron un software chileno, pero cobraba en dólares
por usuario y la constructora no lo pagó. Decide el Gerente de Proyecto, y el único argumento
que lo mueve es evitar una multa de SUNAFIL que paralice la obra. Las actas del comité se
llenan a mano en el libro de actas.

**Entrevista E6 — Andrea, coordinadora de SST en logística**

| Campo | Detalle |
|---|---|
| Entrevistado | Andrea, 30 años |
| Formación y cargo | Ingeniera Industrial; Coordinadora de SST de logística y transporte en Lima, Trujillo y Arequipa, 250 trabajadores |
| Entrevistador | Villafuerte Tapia Renzo Alonso |
| Fecha, duración y modalidad | <!-- COMPLETAR --> |
| Video | <!-- COMPLETAR: enlace con minuto de inicio --> |

Andrea trabaja con Google Forms, Sheets, Drive y correo. El trabajador llena un formulario, a
ella le llega la notificación, clasifica la severidad y escribe al jefe de sede para que lo
atienda. El cierre va de una semana a meses si hay que importar un repuesto, y lo sigue a mano en
un Excel central. La matriz IPERC, de unas 500 filas, se revisa una vez al año porque la ley lo
exige y es «casi inmanejable». Las inspecciones las hacen los asistentes de cada sede, que le
envían fotos por correo a fin de mes. La entrega de EPP es su mayor dolor: cada sede la registra
en papel, la escanea y se la manda; hay escaneos ilegibles y hojas perdidas. En la última
auditoría interna le observaron firmas faltantes en las entregas de Trujillo de tres meses atrás
y buscar el papel «fue un caos». Quiere estadísticas sin armar tablas dinámicas cada mes. Con
reportes en tiempo real pasaría de «perseguidora de firmas y actas» a analista de tendencias.
TI desarrolló un sistema interno que abandonaron por errores y falta de soporte. Deciden el
Gerente de Operaciones y el de RR. HH., para quienes pesan el ahorro de horas-hombre y la
facilidad de uso. Las actas del comité se firman en papel y se guardan bajo llave.

**Entrevista E7 — Jorge, jefe de SST en manufactura**

| Campo | Detalle |
|---|---|
| Entrevistado | Jorge, 45 años |
| Formación y cargo | Ingeniero Químico; Jefe de SST de una planta de manufactura, 400 trabajadores en tres turnos |
| Entrevistador | Villafuerte Tapia Renzo Alonso |
| Fecha, duración y modalidad | <!-- COMPLETAR --> |
| Video | <!-- COMPLETAR: enlace con minuto de inicio --> |

Jorge usa el ERP de la empresa y tableros en Power BI que se alimentan a mano cada lunes. El
operario avisa al supervisor de turno, que registra el reporte en el ERP; Jorge lo revisa a las
8 a. m. del día siguiente y los críticos se cierran en 24 horas con mantenimiento, que trabaja
todo el día; el resto, en una semana. El ERP le da el tiempo entre la apertura y el cierre. La
matriz IPERC se actualiza al entrar una máquina o cambiar de insumo químico, y las inspecciones
se cumplen al 90 %, aunque con checklists impresos que un asistente digita al final del turno.
Le cuesta cruzar los registros físicos de EPP del almacén para proyectar recambios de zapatos o
filtros. Ante una denuncia por ventilación, SUNAFIL pidió evidencia de corrección de reportes
previos y pasaron dos días buscando correos y fotos. Le falta trazabilidad de los cierres y
saber en qué invierte su tiempo el equipo de campo. Con reportes con foto desde el origen dejaría
de depender del «teléfono malogrado» del supervisor que redacta mal lo que dijo el operario.
Compraron una plataforma extranjera que dieron de baja porque en el celular era lentísima y los
supervisores «se rebelaron». Decide el Gerente General, al que convence que la implementación no
le quite horas al área de Sistemas. Las actas se llevan en un libro legalizado.

**Entrevista E8 — Silvia, responsable de SST en una contratista**

| Campo | Detalle |
|---|---|
| Entrevistado | Silvia, 28 años |
| Formación y cargo | Técnica en Seguridad Industrial; Responsable de SST de una contratista de servicios, 80 trabajadores repartidos en sedes de clientes |
| Entrevistador | Villafuerte Tapia Renzo Alonso |
| Fecha, duración y modalidad | <!-- COMPLETAR --> |
| Video | <!-- COMPLETAR: enlace con minuto de inicio --> |

Silvia gestiona todo por WhatsApp y correo. Sus trabajadores hacen limpieza, pintura y
mantenimiento eléctrico en instalaciones de clientes: cuando la condición insegura es del
cliente, como una escalera rota, tiene que escribirle y «rogarle» que la arregle, lo que tarda
semanas; si es un acto de su personal, llama al trabajador de inmediato. No puede medir el
tiempo de cierre más que revisando el historial del chat. Como los servicios cambian, hace un
IPERC continuo o un ATS a mano antes de cada trabajo y casi no toca la matriz base. Pide a los
capataces fotos por WhatsApp de las inspecciones y las descarga a una carpeta; las entregas de EPP
se firman en un cuaderno que el jefe de grupo fotografía y le envía los sábados. No ha tenido
visita de SUNAFIL, pero calcula que le tomaría una semana ordenar los expedientes y que la
multarían por desorden. No tiene estadísticas ni indicadores: «solo sobrevivo el día a día». Con
reportes en tiempo real tendría la trazabilidad para demostrar cuándo avisó al cliente y
proteger a su empresa si ocurre un accidente en instalaciones ajenas. Nunca cotizaron un
software: la gerencia cree que son carísimos y solo para mineras. El dueño solo invertiría si
un cliente importante lo exige para una licitación. Con menos de 20 trabajadores por sede, tienen
un supervisor de SST elegido en lugar de comité y llevan un cuadernillo.

### 2.2.3. Análisis de entrevistas

Los porcentajes se calculan sobre los cuatro entrevistados de cada segmento. Ocho entrevistas
permiten identificar patrones y contradicciones, no estimar proporciones de la población: los
porcentajes indican qué tan repetido fue un hallazgo dentro de la muestra.

#### Segmento 1 — Trabajador de campo

| Hallazgo | Entrevistados | % | Evidencia |
|---|---|---|---|
| El primer aviso es informal: voz, WhatsApp o radio, antes que el formato | E1, E2, E3, E4 | 100 % | «le grité desde lejos» (E1); foto por WhatsApp (E2) |
| El formato formal exige dejar el puesto o depender de papel: tarjeta en oficina, PC compartida, hoja junto al botiquín, libreta | E1, E2, E3, E4 | 100 % | 3 a 10 minutos; «da flojera» (E1); cola en la PC (E2); polvo y lluvia (E4) |
| Deja de reportar lo que considera menor | E1, E2, E3 | 75 % | «si reporto cada caja chueca no trabajo» (E2) |
| Teme el costo social o laboral de reportar | E1, E2, E3 | 75 % | «soplón» (E1); que el jefe le grite por parar la producción (E3) |
| No recibe aviso formal de que lo reportado se corrigió | E1, E2, E3 | 75 % | «Nunca me avisan» (E1); solo E4 recibe las medidas en la charla de 5 minutos |
| Lleva su celular durante la jornada | E1, E2, E4 | 75 % | En la planta de E3 el celular está prohibido |
| Trabaja en zonas sin cobertura | E1, E4 | 50 % | Sótanos de obra (E1); tajo minero (E4) |
| Usaría un reporte de menos de un minuto desde el celular | E1, E2, E4 | 75 % | E3 lo haría solo con una tablet de la empresa en planta |
| Firma la entrega de EPP en papel o formato impreso | E1, E2, E3 | 75 % | E4 firma con huella en un lector del almacén |
| No conoce lo que acuerda el comité ni percibe su efecto | E1, E2, E3 | 75 % | «dicen que solo se reúnen para comer galletas» (E2) |

**Condiciones de uso que no estaban en los supuestos.** Cada entrevistado puso una condición
distinta para adoptar la aplicación: anonimato frente a compañeros (E1), no consumir sus datos
móviles (E2), poder usarla donde el celular personal está prohibido (E3) y guardar el reporte sin
señal (E4). E3 añade que términos como «riesgo locativo» o «nivel de severidad» le impiden
completar el formato: la clasificación técnica no debería recaer en el operario.

**Contraste.** E4, de minería, es la excepción en casi todo: reporta siempre, no teme
represalias, recibe retroalimentación y participa en el comité. La diferencia no es la
herramienta —usa papel autocopiativo— sino la cultura de seguridad del rubro, lo que advierte que
el producto por sí solo no corrige el subreporte donde reportar tiene costo social.

#### Segmento 2 — Supervisor de SST y comité

| Hallazgo | Entrevistados | % | Evidencia |
|---|---|---|---|
| Gestiona con hojas de cálculo, WhatsApp o correo y consolida a mano | E5, E6, E7, E8 | 100 % | «puro Excel» (E5); Power BI alimentado a mano los lunes (E7) |
| Reunir evidencia para SUNAFIL o una auditoría consume horas o días | E5, E6, E7, E8 | 100 % | 4 horas (E5); 2 días (E7); una semana estimada (E8) |
| Le faltan estadísticas e indicadores sin trabajo manual | E5, E6, E7, E8 | 100 % | «no tengo indicadores de cierre» (E8) |
| Valora el reporte en tiempo real con foto y ubicación | E5, E6, E7, E8 | 100 % | dejaría de «caminar a ciegas» (E5); fin del «teléfono malogrado» (E7) |
| La entrega de EPP en papel genera pérdidas o es difícil de cruzar | E5, E6, E7, E8 | 100 % | hojas perdidas y escaneos ilegibles (E6) |
| Mide el tiempo de cierre a mano o no puede medirlo | E5, E6, E8 | 75 % | solo E7 lo obtiene del ERP |
| La matriz IPERC se actualiza por evento o una vez al año | E5, E6, E8 | 75 % | E7 la actualiza con cada cambio de máquina o insumo |
| Probó o evaluó un software y lo descartó | E5, E6, E7 | 75 % | precio en dólares (E5); sin soporte (E6); lento en el celular (E7) |
| Lleva actas y registros del comité en papel | E5, E6, E7, E8 | 100 % | libro de actas a mano (E5); legalizado (E7); cuadernillo (E8) |
| Coordina subcontratas o trabaja en instalaciones de clientes | E5, E8 | 50 % | quiere saber qué subcontrata genera más hallazgos (E5) |

**Quién compra y por qué.** La decisión la toma la gerencia (proyecto, operaciones con RR. HH.,
general o el dueño) y el argumento cambia: evitar una multa que paralice la obra (E5), ahorrar
horas-hombre y ser fácil de usar (E6), no consumir horas de Sistemas en integrarlo (E7) o que un
cliente lo exija en una licitación (E8).

#### Contraste con los supuestos de Lean UX (1.2.2)

| Supuesto | Resultado | Sustento |
|---|---|---|
| El valor principal es reducir la exposición a sanciones (negocio 3) | **Confirmado** | E5, E7 y E8 vinculan la herramienta con SUNAFIL; E5 lo nombra como el único argumento de compra |
| El cliente reduce tiempo administrativo de consolidación (negocio 4) | **Confirmado** | 4 de 4 supervisores consolidan a mano y tardan horas o días en reunir evidencia |
| Se puede atender con un SaaS por suscripción (negocio 2) | **Confirmado con condición** | El precio en dólares por usuario fue el motivo de rechazo (E5) y la gerencia de E8 cree que son caros: conviene cobrar en soles y por empresa |
| Los clientes son empresas medianas que ya tienen comité (negocio 1) | **Refutado en parte** | E8 tiene 80 trabajadores pero, con menos de 20 por sede, solo un supervisor de SST elegido |
| La competencia son plataformas como SELERIA o GISSAT (negocio 7) | **Refutado en parte** | Lo que se reemplaza en 3 de 4 casos es Excel, WhatsApp o un sistema interno; las plataformas evaluadas fueron extranjeras |
| El mayor riesgo es que el trabajador no adopte la aplicación (negocio 9) | **Confirmado** | E7 dio de baja un SaaS porque los supervisores no lo usaban en el celular |
| El usuario usa su propio Android de gama media o baja (usuario) | **Refutado en parte** | E2 usa iPhone y en la planta de E3 el celular está prohibido |
| No ve resultado de haber reportado y teme la reacción del supervisor (usuario) | **Confirmado** | 3 de 4 operarios en ambos puntos |
| Un formulario de tres pasos aumenta la frecuencia de reporte (función 1) | **Respaldado, no probado** | 3 de 4 dicen que reportarían más; es intención declarada, no conducta: lo mide el experimento de 8.2 |
| Guardar el reporte sin conexión evita perderlo (función 2) | **Confirmado** | E1 y E4 trabajan en zonas sin cobertura; E4 lo pide explícitamente |
| La foto obligatoria mejora la priorización (función 3) | **Respaldado** | E2 ya reporta con foto; E5 y E7 valoran ver la condición sin ir al lugar |
| Mostrar el estado de los reportes sostiene la adopción (función 4) | **Confirmado** | 3 de 4 operarios no reciben retroalimentación; E2 valora la foto de cierre del supervisor |
| Exportar la evidencia reduce la preparación ante SUNAFIL (función 5) | **Confirmado** | 4 de 4 supervisores |

#### Implicancias para el producto

1. **Reporte anónimo opcional** para actos de terceros, porque el costo social es la barrera que
   la menor fricción no resuelve (E1, E2, E3). Quedó implementado como opción del formulario.
2. **Operación sin conexión** con envío diferido (E1, E4), ya prevista en la aplicación móvil.
3. **Clasificación técnica a cargo del supervisor**: el operario elige entre opciones en lenguaje
   llano y el supervisor asigna la severidad (E3).
4. **Aviso de cierre al reportante**, que corresponde a la historia TB05 del Sprint 4.
5. **Punto de reporte compartido** (tablet de planta) para empresas que prohíben el celular
   personal (E3), y uso de la red WiFi de la empresa para no consumir datos del trabajador (E2).
6. **Indicadores por subcontrata y por cliente** para contratistas y obras con terceros (E5, E8).
7. **Precio en soles por empresa** y una implementación que no requiera horas del área de
   Sistemas (E5, E7).

## 2.3. Needfinding

### 2.3.1. User Personas

<!-- IMAGEN REQUERIDA: exportar cada User Persona desde UXPressia a
     assets/img/persona-operario.png y assets/img/persona-supervisor.png -->

> **Nota de método.** Cada persona es un **arquetipo** que sintetiza a los cuatro entrevistados
> de su segmento (2.2.2): el nombre y los datos personales son ficticios, pero cada rasgo proviene
> de lo que dijeron los entrevistados, que se citan entre paréntesis. Reemplazan a los arquetipos
> de hipótesis de la entrega anterior.

![User Persona - Operario](assets/img/persona-operario.png)

| | **Persona 1: Wilmer, el operario que ve el peligro primero** |
|---|---|
| Nombre | Wilmer Huamán (arquetipo de E1 a E4) |
| Edad / Distrito | 39 años / San Juan de Lurigancho |
| Ocupación | Operario de construcción con más de diez años en el oficio; trabaja en obra, almacén o planta según el proyecto |
| Dispositivos | Celular propio que lleva en el bolsillo (Android en la mayoría de casos, a veces iPhone); plan con datos limitados. En algunas plantas el celular está prohibido y queda en el casillero (E3) |
| Contexto de trabajo | Manos con cemento, óxido o grasa; zonas sin señal como sótanos o el tajo (E1, E4); el formato de reporte está lejos de su puesto: en la oficina de seguridad, en una PC compartida o junto al botiquín (E1, E2, E3) |
| Objetivos | Terminar la jornada sin accidentes; que lo que advierte se corrija rápido; no tener problemas con sus compañeros ni con su jefe |
| Frustraciones | Llenar el formato le toma de 3 a 10 minutos y lo obliga a dejar su frente (E1, E2); los términos técnicos del formato no los entiende (E3); nunca le avisan si lo reportado se corrigió (E1, E3); el papel se ensucia o se rompe (E4) |
| Miedos | Que lo tilden de «soplón» o le cueste la chamba si reporta a un compañero o al jefe (E1, E2); que le griten por parar la producción por algo que «no era para tanto» (E3) |
| Motivaciones | Su seguridad y la de sus compañeros; ya avisa por voz, WhatsApp o radio cuando ve algo grave (E1 a E4) |
| Cita representativa | «Ah, de hecho que sí, más rápido. Mi única duda sería si el reporte va con mi nombre.» (E1) |
| Cómo se relaciona con el producto | Lo abre solo cuando ve algo y espera terminar en menos de un minuto; necesita que funcione sin señal, que no gaste sus datos y poder reportar sin su nombre cuando la falta es de otro |

![User Persona - Supervisor](assets/img/persona-supervisor.png)

| | **Persona 2: Paola, la responsable de que el sistema funcione** |
|---|---|
| Nombre | Paola Rojas (arquetipo de E5 a E8) |
| Edad / Distrito | 32 años / Santiago de Surco |
| Ocupación | Ingeniera industrial; supervisora o coordinadora de SST de entre 80 y 400 trabajadores, a veces en varias sedes o con subcontratas (E5, E6, E8) |
| Dispositivos | Laptop de trabajo con Excel o Google Sheets todo el día y celular con decenas de grupos de WhatsApp (E5, E6, E8) |
| Contexto de trabajo | Recibe los hallazgos por WhatsApp, a gritos en obra o por formularios, y los consolida a mano en una hoja de cálculo cada semana (E5, E6); los registros de EPP y las actas siguen en papel (E5 a E8) |
| Objetivos | Que no ocurran accidentes; poder demostrar ante SUNAFIL que el sistema funciona; tener indicadores sin armar tablas dinámicas cada mes (E6) |
| Frustraciones | Pasa de 4 horas a varios días reuniendo evidencia para una inspección (E5, E7); cumple apenas el 60 % de sus inspecciones porque vive «apagando incendios» (E5); la matriz IPERC de 500 filas solo se toca una vez al año (E6); el supervisor de turno transmite mal lo que dijo el operario (E7) |
| Experiencias previas | Software evaluado o comprado y descartado: cobraba en dólares por usuario (E5), el sistema interno no tenía soporte (E6) o era lentísimo en el celular (E7) |
| Motivaciones | Responsabilidad profesional y legal; pasar de «perseguidora de firmas y actas» a analista de tendencias (E6) |
| Cita representativa | «Dejaría de caminar a ciegas por la obra buscando qué está mal.» (E5) |
| Cómo se relaciona con el producto | Usa el panel web a diario para asignar, cerrar y exportar; necesita convencer a su gerencia con el argumento de evitar multas y ahorrar horas-hombre, con un precio en soles y sin depender del área de Sistemas (E5, E6, E7) |

### 2.3.2. User Task Matrix

| Tarea | Operario (frecuencia / importancia) | Supervisor de SST (frecuencia / importancia) |
|---|---|---|
| Detectar un peligro en el frente de trabajo | Alta / Alta | Media / Alta |
| Reportar un acto o condición insegura | Media / Alta | Baja / Media |
| Adjuntar evidencia fotográfica del hallazgo | Media / Alta | Baja / Media |
| Consultar el estado de un hallazgo propio | Media / Media | Alta / Alta |
| Asignar responsable de la acción correctiva | Nunca / — | Alta / Alta |
| Cerrar el hallazgo con la acción aplicada | Nunca / — | Alta / Alta |
| Consultar la matriz IPERC de su puesto | Baja / Media | Media / Alta |
| Actualizar la matriz IPERC | Nunca / — | Baja / Alta |
| Recibir EPP y dar conformidad | Baja / Alta | Media / Media |
| Registrar la entrega de EPP | Nunca / — | Media / Alta |
| Ejecutar una inspección con checklist | Baja / Media | Alta / Alta |
| Programar inspecciones periódicas | Nunca / — | Baja / Alta |
| Revisar indicadores (MTTR, cumplimiento) | Nunca / — | Alta / Alta |
| Registrar el acta del comité y sus acuerdos | Baja / Baja | Media / Alta |
| Preparar evidencia para una inspección de SUNAFIL | Nunca / — | Baja / Muy alta |

### 2.3.3. User Journey Mapping

<!-- IMAGEN REQUERIDA: exportar el User Journey Map desde UXPressia a
     assets/img/journey-operario.png y assets/img/journey-supervisor.png -->

![Journey del operario](assets/img/journey-operario.png)

**Journey as-is del operario ante un peligro detectado**

| Fase | Acción | Punto de contacto | Pensamiento | Emoción | Oportunidad |
|---|---|---|---|---|---|
| Detección | Ve una escalera en mal estado | Entorno físico | "Esto se va a caer con alguien encima" | Alerta | — |
| Decisión | Evalúa si reportar o seguir trabajando | — | "Me va a quitar tiempo y capaz ni lo arreglan" | Duda | Reducir el costo de reportar |
| Comunicación | Avisa verbalmente al capataz | Conversación | "Ya avisé, es problema de él" | Alivio parcial | Dejar registro del aviso |
| Registro | El aviso no se formaliza o se anota en papel | Formato físico | — | Indiferencia | Registro automático con hora, foto y lugar |
| Seguimiento | No recibe información de qué pasó | — | "Para qué reporto si no pasa nada" | Frustración | Visibilidad del estado del hallazgo |
| Reincidencia | Ve el mismo peligro semanas después | Entorno físico | "Aquí nada cambia" | Resignación | Trazabilidad y cierre verificado |

![Journey del supervisor](assets/img/journey-supervisor.png)

**Journey as-is del supervisor ante una inspección de SUNAFIL**

| Fase | Acción | Punto de contacto | Pensamiento | Emoción | Oportunidad |
|---|---|---|---|---|---|
| Aviso | Se anuncia la inspección | Correo / visita | "Espero que esté todo" | Tensión | — |
| Búsqueda | Reúne formatos, cuadernos y hojas de cálculo | Archivador, Excel | "¿Dónde quedó el registro de marzo?" | Estrés | Registro único y consultable |
| Consolidación | Arma el expediente a mano | Word, Excel | "Esto me va a tomar dos días" | Agobio | Exportación automática |
| Sustentación | Responde ante el inspector | Reunión | "No puedo demostrar el seguimiento" | Vulnerabilidad | Trazabilidad hallazgo → cierre |
| Resultado | Observaciones o multa | Acta de inspección | "Teníamos el dato, pero no la prueba" | Impotencia | Evidencia generada por la operación diaria |

### 2.3.4. Empathy Mapping

<!-- IMAGEN REQUERIDA: exportar los Empathy Maps desde UXPressia a
     assets/img/empathy-operario.png y assets/img/empathy-supervisor.png -->

![Empathy Map del operario](assets/img/empathy-operario.png)

| Cuadrante | Operario | Supervisor de SST |
|---|---|---|
| **¿Qué piensa y siente?** | Que su seguridad depende de él mismo; que reportar rara vez cambia algo | Que la responsabilidad legal recae sobre él; que trabaja con información incompleta |
| **¿Qué ve?** | Peligros que se repiten; formatos que nadie revisa | Hojas de cálculo desactualizadas; reportes que llegan tarde |
| **¿Qué oye?** | "Avísale al capataz"; "así siempre se ha trabajado" | "Necesitamos el expediente para mañana"; "¿por qué no se corrigió?" |
| **¿Qué dice y hace?** | Avisa verbalmente; a veces resuelve el peligro él mismo | Persigue registros; arma reportes manualmente |
| **Esfuerzos** | Tiempo perdido en formatos; temor a incomodar | Consolidación manual; falta de trazabilidad |
| **Resultados** | Trabajar sin accidentarse | Demostrar gestión y evitar sanciones |

### 2.3.5. As-is Scenario Mapping

<!-- IMAGEN REQUERIDA: exportar el As-is Scenario Map a assets/img/as-is-scenario-map.png -->

![As-is Scenario Map](assets/img/as-is-scenario-map.png)

| Fase | Detección | Comunicación | Registro | Corrección | Evidencia |
|---|---|---|---|---|---|
| **Acciones** | El trabajador identifica el peligro | Aviso verbal al supervisor inmediato | Anotación en formato físico o en Excel, si ocurre | Se corrige según disponibilidad y criterio | Se arma un expediente cuando hay inspección |
| **Pensamientos** | "Esto es peligroso" | "Ya avisé" | "Otro papel más" | "¿Esto ya se atendió?" | "¿Dónde está el registro?" |
| **Puntos de dolor** | Nada registra lo que vio | El aviso se pierde si el supervisor lo olvida | Sin hora, sin foto, sin ubicación | Sin responsable ni plazo definido | Reconstrucción manual y tardía |

## 2.4. Ubiquitous Language

Lenguaje ubicuo del dominio, compartido entre el código, el informe y la conversación con el
cliente. Los términos en inglés indican el nombre exacto que reciben en el modelo de datos.

| Término | Definición |
|---|---|
| **SGSST** | Sistema de Gestión de Seguridad y Salud en el Trabajo. Conjunto de elementos que una empresa debe implementar según la Ley N° 29783 para prevenir riesgos laborales. |
| **Acto inseguro** (`ACTO`) | Comportamiento de una persona que se aparta del procedimiento seguro y puede causar un accidente. Ejemplo: trabajar en altura sin arnés. |
| **Condición insegura** (`CONDICION`) | Situación del ambiente de trabajo, ajena al comportamiento individual, capaz de causar un accidente. Ejemplo: cable eléctrico expuesto. |
| **Reporte** (`Report`) | Registro de un acto o condición insegura levantado por un trabajador, con su tipo, categoría, área, severidad, evidencia fotográfica y ubicación. |
| **Hallazgo** | Un reporte que ha sido aceptado por el responsable de SST y entra en el ciclo de gestión hasta su cierre. |
| **Severidad** (`severity`) | Gravedad potencial del hallazgo: baja, media, alta o crítica. Determina la prioridad de atención. |
| **Estado del hallazgo** (`status`) | Abierto, en proceso, cerrado o descartado. |
| **Acción correctiva** (`closure_note`) | Medida aplicada para eliminar o controlar el peligro, registrada al cerrar el hallazgo. Es la evidencia de que el ciclo se completó. |
| **Bitácora** (`ReportAction`) | Secuencia de acciones registradas sobre un hallazgo —asignación, comentarios, cierre— con autor y fecha. Constituye la trazabilidad exigible ante una auditoría. |
| **IPERC** | Identificación de Peligros, Evaluación de Riesgos y determinación de Controles. Matriz obligatoria que relaciona cada puesto o tarea con sus peligros, sus riesgos y los controles aplicados. |
| **Peligro** (`hazard`) | Fuente con potencial de causar daño. Ejemplo: trabajo en altura. |
| **Riesgo** (`risk`) | Combinación de la probabilidad de que ocurra el daño y su severidad. Ejemplo: caída a distinto nivel. |
| **Nivel de riesgo** (`risk_level`) | Resultado de probabilidad × consecuencia: trivial, tolerable, moderado, importante o intolerable. |
| **Control** | Medida que elimina o reduce el riesgo. Se distinguen los controles existentes de los propuestos. |
| **EPP** | Equipo de Protección Personal: casco, guantes, arnés, lentes, calzado de seguridad. |
| **Entrega de EPP** (`EppDelivery`) | Registro de la entrega de un EPP a un trabajador, con fecha, cantidad, vencimiento según vida útil y conformidad del trabajador. Registro obligatorio de la ley. |
| **Vida útil** (`lifespan_days`) | Duración en días tras la cual un EPP debe reponerse. |
| **Inspección** (`Inspection`) | Revisión programada de un área contra un checklist, con fecha prevista, ejecución y hallazgos. |
| **Programa de inspecciones** (`InspectionSchedule`) | Definición de qué se inspecciona, con qué frecuencia y quién es responsable. |
| **Tasa de cumplimiento** | Proporción de inspecciones realizadas sobre las programadas en un periodo. |
| **Comité de SST** (`Committee`) | Órgano paritario obligatorio desde 20 trabajadores, con igual número de representantes del empleador y de los trabajadores. Por debajo de ese umbral la ley admite un supervisor de SST. |
| **Acta de reunión** (`Meeting`) | Documento numerado correlativamente que registra una sesión del comité: fecha, asistentes, agenda, desarrollo y acuerdos. |
| **Quórum** (`quorum_reached`) | Mitad más uno de los miembros titulares. Sin quórum el acta no es válida y la reunión se reprograma. |
| **Acuerdo** (`Agreement`) | Compromiso adoptado en una reunión del comité, con responsable, plazo y estado de cumplimiento. |
| **MTTR** | *Mean Time To Repair*. Tiempo promedio transcurrido entre el registro de un hallazgo y su cierre. Métrica principal de la capacidad de respuesta del sistema. |
| **SUNAFIL** | Superintendencia Nacional de Fiscalización Laboral, autoridad que fiscaliza el cumplimiento de la normativa de SST en el Perú. |
| **Sincronización offline** (`synced_offline`) | Envío diferido de reportes creados sin conexión, una vez restablecida la red. |
| **UUID de cliente** (`client_uuid`) | Identificador generado por el dispositivo antes de enviar un reporte, que permite reintentar el envío sin crear duplicados. |
| **Variante** (`form_variant`) | Versión del formulario de reporte asignada a un usuario dentro del experimento A/B: `rapido` o `largo`. |

---

# Capítulo III: Requirements Specification

Este capítulo especifica el comportamiento esperado de Resguardo y relaciona el escenario de
uso con las historias, la prioridad del backlog y los resultados que se quieren medir. La
especificación incluye capacidades futuras; su presencia en estas tablas no acredita por sí
sola que estén implementadas.

**Corte de evidencia: 6 de octubre de 2026.** Se conserva la planificación de los cuatro sprints
del informe. Las etiquetas de sprint y las declaraciones históricas de entrega se deben
contrastar con las versiones de código del [Anexo G](#anexo-g-corte-de-evidencia-técnica).
Esa revisión encontró diferencias en el backend, el cliente móvil y las pruebas. Las secciones
5.2 y 6.1 detallan el alcance verificable, sin convertir una estimación en evidencia de entrega.

## 3.1. To-Be Scenario Mapping

**Escenario objetivo.** Un operario detecta una condición insegura durante su jornada y la
registra desde Android. El supervisor revisa la bandeja web, asigna la corrección y documenta
el cierre. La empresa conserva el historial para revisar su gestión. Se presupone una cuenta
activa, un área registrada y una sesión móvil iniciada antes de perder la conectividad.

```mermaid
flowchart LR
    A[Detectar peligro] --> B[Registrar hallazgo]
    B --> C[Guardar localmente con UUID]
    C --> D{Hay conexión}
    D -->|No| E[Mostrar pendiente de envío]
    E --> D
    D -->|Sí| F[Sincronizar con API]
    F --> G[Revisar y asignar en la web]
    G --> H[Aplicar corrección y registrar cierre]
    H --> I[Consultar estado y métricas]
```

| Fase | Detección | Reporte | Asignación | Corrección | Evidencia |
|---|---|---|---|---|---|
| **Acciones** | El trabajador identifica el peligro | Abre la app y reporta en tres toques con foto; si no hay señal, queda guardado y se envía solo | El supervisor ve el hallazgo en el panel y asigna responsable con un comentario | Se aplica la acción correctiva y se cierra el hallazgo describiéndola | El sistema exporta a Excel el registro completo con su trazabilidad |
| **Pensamientos** | "Esto es peligroso" | "Listo, quedó registrado" | "Esto es crítico, va primero" | "Queda documentado quién, qué y cuándo" | "Tengo cómo demostrarlo" |
| **Mejoras respecto del as-is** | — | Registro con hora exacta, foto y GPS; sin dependencia de la señal | Priorización por severidad en lugar de por quién insiste más | Responsable y plazo explícitos; bitácora automática | Expediente generado por la operación diaria, no reconstruido a mano |

## 3.2. User Stories

**Criterio de aceptación transversal.** Una historia se acepta cuando sus escenarios positivos
y de error son reproducibles con el rol indicado, conserva el aislamiento de la empresa y
cuenta con una evidencia vinculada a la versión evaluada. Para historias de sincronización
también se verifica la recuperación tras pérdida de red y el reintento sin duplicados. La
paridad entre clientes es un requisito que se valida por tarea; compartir API no basta para
demostrarla.

El catálogo completo son **128 historias de usuario** agrupadas en **diecinueve épicas**, más
**34 historias técnicas**. Los criterios de aceptación siguen el formato Gherkin
(Dado / Cuando / Entonces).

Dos columnas ordenan la lectura:

- **Plataforma** indica dónde vive cada historia: `Web`, `Android`, `Android y Web` o `—` cuando no tiene
  interfaz propia. Esa columna es la evidencia de la paridad exigida: para un mismo rol, ninguna
  capacidad existe en una plataforma y falta en la otra. Las historias marcadas con una sola
  plataforma lo están por una razón de dominio que se explica en la propia fila, no por una
  funcionalidad faltante. El reparto no es arbitrario: lo que ocurre en campo y con las manos
  ocupadas —reportar, consultar la matriz, ejecutar la inspección, firmar la entrega de EPP— es
  del operario y vive en el móvil; lo que exige pantalla grande y decisión —configurar el IPERC,
  redactar un acta, administrar usuarios, leer el tablero— es del supervisor y del comité, y vive
  en la web. Ambas plataformas comparten todo lo que un mismo rol necesita en los dos sitios.
- **Estado** dice en qué sprint se construye cada elemento. Los cuatro sprints cubren la
  totalidad del backlog: no queda ninguno sin asignar. *Sprint 1* es el ciclo de vida completo de
  un hallazgo; *Sprint 2*, la captura completa en campo, el registro de accidentes y el
  experimento A/B; *Sprint 3*, las cuentas, los registros obligatorios del SGSST, la capacitación
  y el despliegue; *Sprint 4*, el comité, la evidencia exportable, los contratistas, las
  notificaciones y la seguridad de los datos. El reparto completo, con fechas y Story Points, está
  en el Product Backlog de la sección 3.3.

Las historias técnicas (TS) corresponden a trabajo de infraestructura
sin valor directo para el usuario final pero necesario para sostener el producto.

### Épicas

| ID | Épica | Descripción | Historias | Sprints |
|---|---|---|---|---|
| EP01 | Acceso y cuentas | Registro, autenticación y administración de usuarios y roles. | 8 | S1 (2), S3 (6) |
| EP02 | Reporte de actos y condiciones inseguras | Captura del hallazgo en campo, con evidencia y operación sin conexión. | 14 | S1 (6), S2 (8) |
| EP03 | Gestión del hallazgo | Seguimiento desde la recepción hasta el cierre verificado. | 8 | S1 (4), S2 (4) |
| EP04 | Matriz IPERC | Identificación de peligros, evaluación de riesgos y controles. | 7 | S3 (7) |
| EP05 | Control de EPP | Catálogo, entregas, vencimientos y conformidad del trabajador. | 6 | S3 (6) |
| EP06 | Inspecciones periódicas | Programación, ejecución con checklist y cumplimiento. | 7 | S3 (7) |
| EP07 | Comité de SST | Constitución, miembros, actas de reunión y acuerdos. | 10 | S4 (10) |
| EP08 | Métricas y evidencia | Indicadores de gestión y exportación para auditorías. | 8 | S2 (1), S4 (7) |
| EP09 | Experimento A/B | Asignación de variantes y medición de resultados. | 6 | S2 (6) |
| EP10 | Calidad de uso y operación | Atributos transversales: consistencia visual, uso en campo, manejo de errores y respuesta ante fallos de red. | 8 | S2 (2), S4 (6) |
| EP11 | Accidentes e incidentes | Registro e investigación de accidentes de trabajo, incidentes peligrosos y enfermedades ocupacionales, con notificación a la autoridad. | 8 | S2 (8) |
| EP12 | Capacitación e inducción | Registro de inducción, capacitación, entrenamiento y simulacros de emergencia. | 6 | S3 (6) |
| EP13 | Mapa de riesgos y señalización | Representación gráfica de los riesgos por área y control de la señalización obligatoria. | 4 | S3 (4) |
| EP14 | Documentación del SGSST | Política de SST, Reglamento Interno, plan y programa anual, y su control de versiones. | 4 | S3 (4) |
| EP15 | Monitoreo de agentes ocupacionales | Mediciones de agentes físicos, químicos, biológicos, ergonómicos y psicosociales. | 3 | S4 (3) |
| EP16 | Contratistas y terceros | Gestión de empresas contratistas, sus trabajadores y su documentación de seguridad. | 4 | S4 (4) |
| EP17 | Notificaciones y alertas | Avisos automáticos sobre hallazgos críticos, vencimientos y compromisos del comité. | 6 | S4 (6) |
| EP18 | Cuenta y servicio | Alta de empresas, suscripción, respaldo y continuidad del servicio. | 5 | S4 (5) |
| EP19 | Seguridad y privacidad de datos | Protección de datos personales, trazabilidad de accesos y control de sesiones. | 6 | S2 (3), S4 (3) |

Las épicas EP01 a EP10 son las que el equipo construyó en este ciclo. Las épicas EP11 a EP19 cubren las obligaciones de la Ley N° 29783 y su Reglamento que el producto todavía no atiende —registro e investigación de accidentes, capacitación, mapa de riesgos, documentación del sistema de gestión, monitoreo de agentes, contratistas, notificaciones, gestión de la cuenta y protección de datos personales— y quedan especificadas para los siguientes ciclos.

### EP01 — Acceso y cuentas

| ID | Título | Descripción | Criterios de aceptación | Plataforma | Estado | Épica |
|---|---|---|---|---|---|---|
| US01 | Registro de trabajador | **Como** trabajador **quiero** crear mi cuenta indicando el RUC de mi empresa **para** empezar a reportar sin depender de que alguien me la cree. | **Escenario: registro exitoso**<br>**Dado** que ingreso al formulario de registro<br>**Cuando** completo mis datos y el RUC de una empresa registrada<br>**Entonces** el sistema crea mi cuenta con rol operario y me deja dentro de la aplicación<br><br>**Escenario: RUC inexistente**<br>**Dado** que ingreso un RUC no registrado<br>**Cuando** envío el formulario<br>**Entonces** el sistema me indica que debo solicitar el RUC a mi supervisor y no crea la cuenta | Android y Web | Sprint 3 | EP01|
| US02 | Inicio de sesión | **Como** usuario **quiero** iniciar sesión con usuario y contraseña **para** acceder a la información de mi empresa. | **Escenario: credenciales válidas**<br>**Dado** que tengo una cuenta activa<br>**Cuando** ingreso mis credenciales correctas<br>**Entonces** el sistema me autentica y me lleva a la pantalla inicial de mi rol<br><br>**Escenario: credenciales inválidas**<br>**Cuando** ingreso credenciales incorrectas<br>**Entonces** el sistema muestra un mensaje de error sin revelar si el usuario existe | Android y Web | Sprint 1 | EP01|
| US03 | Sesión persistente en campo | **Como** operario **quiero** permanecer autenticado varios días **para** no tener que iniciar sesión cuando estoy en una zona sin señal. | **Escenario: renovación automática**<br>**Dado** que mi token de acceso expiró<br>**Cuando** la aplicación realiza una petición<br>**Entonces** el sistema renueva el token automáticamente y la petición se completa sin pedirme la contraseña | Android y Web | Sprint 3 | EP01|
| US04 | Administración de usuarios | **Como** supervisor de SST **quiero** crear usuarios y asignarles rol **para** incorporar al equipo de seguridad con los permisos correctos. | **Escenario: alta de supervisor**<br>**Dado** que tengo rol de supervisor<br>**Cuando** creo un usuario con rol supervisor<br>**Entonces** el usuario queda creado en mi empresa con ese rol<br><br>**Escenario: operario sin permiso**<br>**Dado** que tengo rol operario<br>**Cuando** intento listar los usuarios<br>**Entonces** el sistema deniega el acceso | Web | Sprint 3 | EP01|
| US05 | Gestión de áreas | **Como** supervisor **quiero** registrar las áreas o frentes de trabajo **para** clasificar los hallazgos por ubicación organizativa. | **Escenario: alta de área**<br>**Cuando** registro un área con nombre y descripción<br>**Entonces** queda disponible para clasificar reportes, inspecciones y entradas IPERC | Web | Sprint 3 | EP01|
| US41 | Cambio de rol de un usuario | **Como** supervisor **quiero** cambiar el rol de un usuario existente **para** incorporarlo al comité sin crearle una cuenta nueva. | **Cuando** cambio el rol desde la pantalla de usuarios<br>**Entonces** el usuario pasa a tener los permisos de ese rol en web y en móvil | Web | Sprint 3 | EP01|
| US42 | Cierre de sesión | **Como** usuario **quiero** cerrar sesión **para** que nadie use mi cuenta en un equipo compartido. | **Cuando** cierro sesión<br>**Entonces** el sistema descarta mis credenciales y me devuelve a la pantalla de acceso | Android y Web | Sprint 3 | EP01|
| US43 | Menú según mi rol | **Como** operario **quiero** ver solo las opciones que me corresponden **para** no perderme entre funciones que no puedo usar. | **Dado** que tengo rol operario<br>**Entonces** el menú muestra únicamente reportar, mis reportes, mis EPP y las consultas, y no las opciones de gestión | Android y Web | Sprint 1 | EP01|
### EP02 — Reporte de actos y condiciones inseguras

| ID | Título | Descripción | Criterios de aceptación | Plataforma | Estado | Épica |
|---|---|---|---|---|---|---|
| US06 | Reporte rápido desde el celular | **Como** operario **quiero** reportar un peligro en tres toques con una foto **para** no perder tiempo de trabajo. | **Escenario: reporte en tres pasos**<br>**Dado** que estoy en el frente de trabajo<br>**Cuando** elijo el tipo de hallazgo, la categoría y tomo la foto<br>**Entonces** el sistema registra el reporte y me confirma que quedó guardado<br><br>**Escenario: descripción opcional**<br>**Cuando** envío el reporte sin escribir descripción<br>**Entonces** el sistema lo acepta igualmente | Android y Web | Sprint 1 | EP02|
| US07 | Reporte sin conexión | **Como** operario en obra o mina **quiero** que mi reporte se guarde aunque no haya señal **para** no perderlo. | **Escenario: sin conectividad**<br>**Dado** que el dispositivo no tiene conexión<br>**Cuando** envío el reporte<br>**Entonces** se almacena localmente y se muestra como pendiente de envío<br><br>**Escenario: recuperación de señal**<br>**Cuando** el dispositivo recupera la conexión<br>**Entonces** el sistema sincroniza los reportes pendientes sin intervención del usuario | Android | Sprint 2 | EP02|
| US08 | Sincronización sin duplicados | **Como** responsable de SST **quiero** que un reintento de envío no genere reportes repetidos **para** que las métricas sean confiables. | **Escenario: reintento del mismo reporte**<br>**Dado** un reporte con un identificador de cliente ya recibido<br>**Cuando** el dispositivo reintenta el envío<br>**Entonces** el sistema devuelve el reporte existente y no crea uno nuevo | Android y Web | Sprint 2 | EP02|
| US09 | Evidencia fotográfica | **Como** miembro del comité **quiero** ver la foto del hallazgo **para** entender el peligro sin desplazarme al lugar. | **Escenario: foto adjunta**<br>**Cuando** abro el detalle de un reporte con foto<br>**Entonces** veo la imagen y puedo ampliarla a pantalla completa | Android y Web | Sprint 1 | EP02|
| US10 | Geolocalización del hallazgo | **Como** supervisor **quiero** saber dónde ocurrió el hallazgo **para** ubicarlo dentro de la operación. | **Escenario: captura de coordenadas**<br>**Cuando** el operario autoriza la ubicación al tomar la foto<br>**Entonces** el reporte guarda latitud y longitud y el panel ofrece verlas en un mapa<br><br>**Escenario: permiso denegado**<br>**Cuando** el operario no autoriza la ubicación<br>**Entonces** el reporte se envía igualmente, sin coordenadas | Android y Web | Sprint 1 | EP02|
| US11 | Fecha real de ocurrencia | **Como** analista **quiero** que el reporte conserve la fecha en que ocurrió el hecho **para** que el indicador de tiempo de respuesta no se distorsione. | **Escenario: sincronización diferida**<br>**Dado** un reporte creado sin conexión el lunes<br>**Cuando** se sincroniza el miércoles<br>**Entonces** conserva la fecha de ocurrencia del lunes y registra además su fecha de recepción | Android y Web | Sprint 1 | EP02|
| US12 | Reporte desde la web | **Como** trabajador administrativo **quiero** reportar desde el navegador **para** no depender del celular. | **Escenario: paridad de canal**<br>**Cuando** reporto desde la web<br>**Entonces** el hallazgo se crea con los mismos campos y reglas que desde la aplicación móvil | Web | Sprint 2 | EP02|
| US13 | Consulta de mis reportes | **Como** operario **quiero** ver los reportes que hice y su estado **para** saber si se atendieron. | **Escenario: alcance por rol**<br>**Dado** que tengo rol operario<br>**Cuando** consulto la lista de reportes<br>**Entonces** veo únicamente los míos | Android y Web | Sprint 1 | EP02|
| US44 | Vista previa de la evidencia | **Como** quien reporta **quiero** ver en pequeño la foto que elegí **para** confirmar que subí la correcta antes de enviar. | **Cuando** elijo una imagen<br>**Entonces** se muestra una miniatura con el nombre y el peso del archivo | Web | Sprint 2 | EP02|
| US45 | Ampliar la evidencia | **Como** miembro del comité **quiero** ampliar la foto a pantalla completa **para** distinguir el detalle del peligro. | **Cuando** toco la imagen<br>**Entonces** se abre a pantalla completa y se cierra con Escape o tocando fuera | Web | Sprint 2 | EP02|
| US46 | Reemplazar la foto elegida | **Como** quien reporta **quiero** quitar la foto y elegir otra **para** corregirme sin perder lo ya escrito. | **Cuando** quito la foto<br>**Entonces** el formulario conserva el resto de los datos y admite elegir una imagen nueva, incluso la misma | Web | Sprint 2 | EP02|
| US47 | Categorías según el tipo de hallazgo | **Como** quien reporta **quiero** ver solo las categorías que aplican **para** no equivocarme entre actos y condiciones. | **Dado** que elegí condición insegura<br>**Entonces** solo se ofrecen categorías de condición | Android y Web | Sprint 1 | EP02|
| US48 | Estado de envío de mis reportes | **Como** operario **quiero** saber cuántos reportes tengo sin enviar **para** confiar en que no se perdieron. | **Dado** que hay reportes en la cola local<br>**Entonces** la pantalla muestra cuántos esperan señal, y cada uno indica si ya se envió | Android | Sprint 2 | EP02|
### EP03 — Gestión del hallazgo

| ID | Título | Descripción | Criterios de aceptación | Plataforma | Estado | Épica |
|---|---|---|---|---|---|---|
| US14 | Bandeja de hallazgos | **Como** supervisor **quiero** ver todos los hallazgos de la empresa filtrados por estado, tipo y área **para** priorizar mi trabajo. | **Escenario: filtro por estado**<br>**Cuando** filtro por estado abierto<br>**Entonces** la lista muestra solo los hallazgos sin atender | Android y Web | Sprint 1 | EP03|
| US15 | Asignación de responsable | **Como** supervisor **quiero** asignar un responsable al hallazgo **para** que alguien se haga cargo de la corrección. | **Escenario: asignación**<br>**Cuando** asigno un responsable<br>**Entonces** el hallazgo pasa a estado en proceso y queda registrado en la bitácora quién asignó, a quién y cuándo | Android y Web | Sprint 1 | EP03|
| US16 | Cierre con acción correctiva | **Como** supervisor **quiero** cerrar el hallazgo describiendo la acción aplicada **para** dejar evidencia de la corrección. | **Escenario: cierre**<br>**Cuando** cierro el hallazgo con la acción correctiva<br>**Entonces** el sistema registra la fecha de cierre y calcula el tiempo de resolución | Android y Web | Sprint 1 | EP03|
| US17 | Separación de responsabilidades | **Como** empresa **quiero** que quien reporta no sea quien valida el cierre **para** cumplir el control que exige la normativa. | **Escenario: operario intenta cerrar**<br>**Dado** que tengo rol operario<br>**Cuando** intento cerrar un hallazgo<br>**Entonces** el sistema deniega la operación | Android y Web | Sprint 2 | EP03|
| US18 | Bitácora del hallazgo | **Como** auditor interno **quiero** ver la secuencia completa de acciones sobre un hallazgo **para** verificar la trazabilidad. | **Escenario: historial**<br>**Cuando** abro el detalle de un hallazgo<br>**Entonces** veo en orden cronológico el reporte, las asignaciones, los comentarios y el cierre, cada uno con su autor y fecha | Android y Web | Sprint 1 | EP03|
| US49 | Descartar un reporte | **Como** supervisor **quiero** descartar un reporte que no corresponde a un hallazgo de SST **para** que no distorsione los indicadores. | **Cuando** descarto un reporte<br>**Entonces** pasa a estado descartado, queda registrado en la bitácora y deja de contarse como hallazgo abierto | Web | Sprint 2 | EP03|
| US50 | Filtrar la bandeja | **Como** supervisor **quiero** filtrar por estado, tipo y área **para** trabajar por lotes en lugar de revisar todo. | **Cuando** aplico un filtro<br>**Entonces** la lista se reduce a los hallazgos que lo cumplen y el total se actualiza | Android y Web | Sprint 2 | EP03|
| US51 | Ubicar el hallazgo en el mapa | **Como** supervisor **quiero** abrir la ubicación del hallazgo en un mapa **para** llegar al punto exacto. | **Dado** que el reporte tiene coordenadas<br>**Entonces** el detalle ofrece un enlace que abre esa posición en un mapa | Web | Sprint 2 | EP03|
### EP04 — Matriz IPERC

| ID | Título | Descripción | Criterios de aceptación | Plataforma | Estado | Épica |
|---|---|---|---|---|---|---|
| US19 | Consulta de la matriz en campo | **Como** operario **quiero** consultar los peligros y controles de mi puesto desde el celular **para** saber cómo trabajar seguro. | **Escenario: consulta**<br>**Cuando** abro la matriz IPERC<br>**Entonces** veo los peligros con su nivel de riesgo y los controles existentes | Android y Web | Sprint 3 | EP04|
| US20 | Registro de peligros | **Como** supervisor **quiero** agregar y editar entradas de la matriz **para** mantenerla actualizada. | **Escenario: cálculo del nivel**<br>**Cuando** registro una entrada con probabilidad y consecuencia<br>**Entonces** el sistema calcula el puntaje y el nivel de riesgo resultante | Web | Sprint 3 | EP04|
| US21 | Versionado de la matriz | **Como** responsable de SST **quiero** que la matriz se versione **para** mostrar su histórico ante una auditoría. | **Escenario: nueva versión**<br>**Cuando** creo una nueva matriz<br>**Entonces** el sistema le asigna el número de versión siguiente y conserva la anterior | Web | Sprint 3 | EP04|
| US22 | Trazabilidad con el hallazgo de origen | **Como** miembro del comité **quiero** saber qué entradas de la matriz nacieron de un hallazgo real **para** demostrar que la matriz se alimenta del campo. | **Escenario: origen**<br>**Cuando** una entrada proviene de un reporte<br>**Entonces** el sistema muestra el número de ese reporte y permite abrirlo | Android y Web | Sprint 3 | EP04|
| US52 | Consultar versiones anteriores de la matriz | **Como** auditor interno **quiero** consultar versiones anteriores de la IPERC **para** verificar cómo evolucionaron los controles. | **Cuando** elijo una versión en el selector<br>**Entonces** la tabla muestra las entradas de esa versión y advierte que es histórica | Web | Sprint 3 | EP04|
| US53 | Publicar una nueva versión de la matriz | **Como** responsable de SST **quiero** crear una versión nueva y ponerla vigente **para** actualizar la matriz sin borrar la anterior. | **Cuando** pongo vigente una versión<br>**Entonces** la anterior pasa a histórica y solo queda una vigente<br><br>**Escenario: versión histórica**<br>**Dado** que consulto una versión histórica<br>**Entonces** el sistema no permite editarla | Web | Sprint 3 | EP04|
| US54 | Retirar un peligro de la matriz | **Como** responsable de SST **quiero** quitar una entrada que ya no aplica **para** que la matriz refleje la operación actual. | **Cuando** quito una entrada de la versión vigente<br>**Entonces** desaparece de la matriz y las versiones históricas la conservan | Web | Sprint 3 | EP04|
### EP05 — Control de EPP

| ID | Título | Descripción | Criterios de aceptación | Plataforma | Estado | Épica |
|---|---|---|---|---|---|---|
| US23 | Catálogo de EPP | **Como** supervisor **quiero** registrar los EPP con su vida útil **para** controlar reposiciones. | **Escenario: alta de EPP**<br>**Cuando** registro un EPP con su vida útil en días<br>**Entonces** queda disponible para registrar entregas | Web | Sprint 3 | EP05|
| US24 | Registro de entrega | **Como** supervisor **quiero** registrar la entrega de un EPP a un trabajador **para** cumplir el registro obligatorio de la ley. | **Escenario: vencimiento automático**<br>**Cuando** registro una entrega<br>**Entonces** el sistema calcula la fecha de vencimiento a partir de la vida útil del EPP | Web | Sprint 3 | EP05|
| US25 | Conformidad del trabajador | **Como** operario **quiero** dar conformidad de la entrega desde mi celular **para** que quede constancia sin firmar papeles. | **Escenario: conformidad**<br>**Dado** que soy el trabajador de la entrega<br>**Cuando** doy conformidad<br>**Entonces** la entrega queda marcada como conforme con la fecha | Android y Web | Sprint 3 | EP05|
| US26 | Alerta de EPP vencido | **Como** supervisor **quiero** identificar los EPP vencidos **para** reponerlos antes de que generen un riesgo. | **Escenario: marca de vencido**<br>**Cuando** la fecha de vencimiento es anterior a hoy<br>**Entonces** la entrega se muestra destacada como vencida | Android y Web | Sprint 3 | EP05|
| US55 | Control de stock del catálogo | **Como** supervisor **quiero** ver el stock y la vida útil de cada EPP **para** anticipar reposiciones. | **Cuando** abro el catálogo<br>**Entonces** veo por cada EPP su vida útil, su stock y cuántas entregas acumula | Web | Sprint 3 | EP05|
### EP06 — Inspecciones periódicas

| ID | Título | Descripción | Criterios de aceptación | Plataforma | Estado | Épica |
|---|---|---|---|---|---|---|
| US27 | Programa de inspecciones | **Como** supervisor **quiero** definir qué se inspecciona, cada cuánto y con qué checklist **para** sistematizar el programa anual. | **Escenario: alta de programa**<br>**Cuando** creo un programa con área, frecuencia y checklist<br>**Entonces** queda disponible para generar sus ocurrencias | Web | Sprint 3 | EP06|
| US28 | Ejecución con checklist | **Como** inspector **quiero** realizar la inspección marcando el checklist desde el celular **para** registrarla en el lugar y no después. | **Escenario: ejecución**<br>**Cuando** marco los ítems y registro los hallazgos<br>**Entonces** la inspección queda como realizada con su fecha y responsable | Android y Web | Sprint 3 | EP06|
| US29 | Inspecciones vencidas | **Como** responsable de SST **quiero** ver las inspecciones que pasaron su fecha sin realizarse **para** actuar sobre el incumplimiento. | **Escenario: vencida**<br>**Dado** que la fecha programada ya pasó y la inspección sigue pendiente<br>**Entonces** el sistema la marca como vencida | Android y Web | Sprint 3 | EP06|
| US56 | Programar la siguiente inspección | **Como** supervisor **quiero** generar la siguiente ocurrencia según la frecuencia **para** no calcular fechas a mano. | **Cuando** genero la siguiente<br>**Entonces** el sistema crea la ocurrencia con la fecha que corresponde a la frecuencia del programa | Web | Sprint 3 | EP06|
| US57 | Cumplimiento por área | **Como** responsable de SST **quiero** ver el cumplimiento desagregado por área **para** actuar sobre la que incumple. | **Cuando** consulto el indicador<br>**Entonces** veo programadas, realizadas y porcentaje por cada área | Web | Sprint 3 | EP06|
### EP07 — Comité de SST

| ID | Título | Descripción | Criterios de aceptación | Plataforma | Estado | Épica |
|---|---|---|---|---|---|---|
| US30 | Constitución del comité | **Como** responsable de SST **quiero** registrar el comité y su periodo **para** documentar su vigencia. | **Escenario: modo supervisor**<br>**Dado** que la empresa tiene menos de 20 trabajadores<br>**Cuando** registro el comité<br>**Entonces** el sistema lo marca como modo supervisor, conforme admite la ley | Web | Sprint 4 | EP07|
| US31 | Miembros y paridad | **Como** responsable de SST **quiero** registrar los miembros con su cargo y representación **para** verificar que el comité sea paritario. | **Escenario: verificación de paridad**<br>**Cuando** el número de representantes del empleador difiere del de los trabajadores<br>**Entonces** el sistema advierte que el comité no es paritario | Web | Sprint 4 | EP07|
| US32 | Acta de reunión | **Como** secretario del comité **quiero** registrar el acta con agenda, asistentes y desarrollo **para** cumplir con el registro obligatorio. | **Escenario: numeración correlativa**<br>**Cuando** registro una nueva acta<br>**Entonces** el sistema le asigna el número consecutivo siguiente, sin aceptarlo del cliente | Web | Sprint 4 | EP07|
| US33 | Control de quórum | **Como** miembro del comité **quiero** saber si la reunión alcanzó quórum **para** conocer la validez del acta. | **Escenario: sin quórum**<br>**Dado** que asistieron menos de la mitad más uno de los titulares<br>**Entonces** el acta se muestra marcada como sin quórum | Android y Web | Sprint 4 | EP07|
| US34 | Acuerdos con responsable y plazo | **Como** presidente del comité **quiero** registrar los acuerdos con responsable y plazo **para** hacerles seguimiento. | **Escenario: seguimiento**<br>**Cuando** actualizo el estado de un acuerdo a cumplido<br>**Entonces** el indicador de cumplimiento de acuerdos se recalcula | Web | Sprint 4 | EP07|
| US58 | Advertencia de comité no paritario | **Como** responsable de SST **quiero** que el sistema me advierta si el comité no es paritario **para** corregirlo antes de una fiscalización. | **Dado** que los representantes del empleador y de los trabajadores no son iguales en número<br>**Entonces** la pantalla muestra una advertencia explicando qué exige la ley | Web | Sprint 4 | EP07|
| US59 | Seguimiento del estado de los acuerdos | **Como** presidente del comité **quiero** actualizar el estado de cada acuerdo **para** reflejar su avance real. | **Cuando** cambio el estado de un acuerdo<br>**Entonces** el indicador de cumplimiento del comité se recalcula | Web | Sprint 4 | EP07|
| US60 | Consultar las actas desde el celular | **Como** trabajador **quiero** leer las actas y acuerdos del comité desde mi celular **para** enterarme de lo que se decidió. | **Cuando** abro la sección del comité<br>**Entonces** veo las actas con su fecha, quórum y acuerdos | Android | Sprint 4 | EP07|
### EP08 — Métricas y evidencia

| ID | Título | Descripción | Criterios de aceptación | Plataforma | Estado | Épica |
|---|---|---|---|---|---|---|
| US35 | Indicador MTTR | **Como** responsable de SST **quiero** conocer el tiempo promedio entre el reporte y el cierre **para** evaluar la capacidad de respuesta. | **Escenario: cálculo**<br>**Cuando** consulto el tablero<br>**Entonces** veo el MTTR del periodo, total y desagregado por severidad | Android y Web | Sprint 2 | EP08|
| US36 | Tasa de cumplimiento de inspecciones | **Como** responsable de SST **quiero** conocer qué proporción de inspecciones programadas se realizó **para** detectar áreas que incumplen. | **Escenario: desagregación**<br>**Cuando** consulto el indicador<br>**Entonces** veo el total y el detalle por área | Android y Web | Sprint 4 | EP08|
| US37 | Exportación de evidencia | **Como** responsable de SST **quiero** exportar a Excel los registros obligatorios **para** preparar el expediente de una inspección de SUNAFIL. | **Escenario: exportación**<br>**Cuando** exporto el registro de actos y condiciones inseguras<br>**Entonces** obtengo un archivo .xlsx con los campos del registro y su trazabilidad<br><br>**Escenario: permiso**<br>**Dado** que tengo rol operario<br>**Cuando** intento exportar<br>**Entonces** el sistema deniega la operación | Web | Sprint 4 | EP08|
| US61 | MTTR por severidad | **Como** responsable de SST **quiero** ver el MTTR desagregado por severidad **para** distinguir si los críticos se atienden rápido. | **Cuando** consulto el tablero<br>**Entonces** veo el MTTR total y una fila por severidad con su promedio y cantidad de cerrados | Android y Web | Sprint 4 | EP08|
| US62 | Exportar cada registro obligatorio | **Como** responsable de SST **quiero** exportar por separado reportes, IPERC, EPP, inspecciones y actas **para** armar el expediente por tipo de registro. | **Cuando** exporto cualquiera de los cinco<br>**Entonces** obtengo un archivo .xlsx con la cabecera y los datos de ese registro | Web | Sprint 4 | EP08|
| US63 | Resumen de hallazgos | **Como** responsable de SST **quiero** un resumen por estado, tipo, severidad y área **para** ver la distribución del riesgo de un vistazo. | **Cuando** consulto el resumen<br>**Entonces** obtengo los conteos por cada dimensión y el total de críticos sin atender | Android y Web | Sprint 4 | EP08|
### EP09 — Experimento A/B

| ID | Título | Descripción | Criterios de aceptación | Plataforma | Estado | Épica |
|---|---|---|---|---|---|---|
| US38 | Asignación de variante | **Como** equipo de producto **quiero** que cada usuario quede asignado de forma estable a una variante **para** que la comparación sea válida. | **Escenario: estabilidad**<br>**Cuando** el mismo usuario consulta su variante en distintos momentos<br>**Entonces** obtiene siempre la misma | Android y Web | Sprint 2 | EP09|
| US39 | Registro de la variante en el reporte | **Como** analista **quiero** saber con qué formulario se creó cada reporte **para** atribuir correctamente los resultados. | **Escenario: atribución**<br>**Cuando** se crea un reporte<br>**Entonces** queda registrada la variante del formulario utilizado | Android y Web | Sprint 2 | EP09|
| US40 | Resultados del experimento | **Como** analista **quiero** comparar los reportes por usuario de cada variante **para** contrastar la hipótesis. | **Escenario: comparación**<br>**Cuando** consulto los resultados<br>**Entonces** veo, por variante, el número de usuarios, de reportes, el promedio por usuario y la diferencia porcentual | Web | Sprint 2 | EP09|
| US64 | Variante disponible sin conexión | **Como** operario **quiero** que la aplicación sepa qué formulario mostrarme aunque no tenga señal **para** poder reportar igual. | **Dado** que la variante se guardó al iniciar sesión<br>**Cuando** abro el formulario sin conexión<br>**Entonces** se muestra la variante que me corresponde | Android | Sprint 2 | EP09|
### EP10 — Calidad de uso y operación

| ID | Título | Descripción | Criterios de aceptación | Plataforma | Estado | Épica |
|---|---|---|---|---|---|---|
| US65 | Identidad visual consistente | **Como** usuario **quiero** una interfaz sobria y uniforme **para** confiar en que es un sistema de gestión formal y no un prototipo. | **Cuando** navego entre pantallas<br>**Entonces** encuentro la misma paleta, tipografía y tratamiento de estados en todas | Android y Web | Sprint 4 | EP10|
| US66 | Navegación siempre accesible | **Como** supervisor **quiero** que el menú permanezca visible al desplazarme **para** cambiar de sección sin volver arriba. | **Cuando** bajo por una tabla larga<br>**Entonces** la navegación sigue en pantalla | Android y Web | Sprint 4 | EP10|
| US67 | Uso desde pantallas pequeñas | **Como** supervisor en obra **quiero** usar el panel desde una pantalla angosta **para** no depender de la laptop. | **Cuando** reduzco el ancho de la ventana<br>**Entonces** la navegación pasa a barra superior y las tablas se desplazan sin romper el diseño | Web | Sprint 4 | EP10|
| US68 | Errores comprensibles | **Como** usuario **quiero** entender qué salió mal **para** poder corregirlo yo mismo. | **Cuando** el servidor rechaza una operación<br>**Entonces** la pantalla muestra el motivo en lenguaje claro, indicando el campo cuando corresponde | Android y Web | Sprint 4 | EP10|
| US69 | Reintento ante fallo de red | **Como** operario **quiero** reintentar una consulta que falló **para** no tener que reiniciar la aplicación. | **Dado** que una pantalla no pudo cargar<br>**Entonces** muestra el motivo y un botón para reintentar | Android | Sprint 2 | EP10|
| US70 | Sesión que no expira en campo | **Como** operario **quiero** seguir trabajando sin volver a iniciar sesión **para** no quedarme fuera en una zona sin señal. | **Cuando** mi token de acceso caduca<br>**Entonces** el sistema lo renueva automáticamente y la operación continúa | Android y Web | Sprint 2 | EP10|
### EP11 — Accidentes e incidentes

La Ley N° 29783 obliga a registrar e investigar los accidentes de trabajo, los incidentes
peligrosos y las enfermedades ocupacionales, y a notificar los mortales a la autoridad. Es el
registro obligatorio que el producto aún no cubre y el primero del backlog futuro.

| ID | Título | Descripción | Criterios de aceptación | Plataforma | Estado | Épica |
|---|---|---|---|---|---|---|
| US71 | Registro de accidente de trabajo | **Como** supervisor de SST **quiero** registrar un accidente con fecha, hora, lugar, trabajadores involucrados y descripción **para** cumplir el registro obligatorio. | **Cuando** registro un accidente<br>**Entonces** queda con su número correlativo, su gravedad y los días de descanso médico asociados | Web | Sprint 2 | EP11 |
| US72 | Registro de incidente peligroso | **Como** supervisor **quiero** registrar un incidente peligroso que no causó lesión **para** actuar antes de que se repita con consecuencias. | **Cuando** registro un incidente peligroso<br>**Entonces** se clasifica como tal y entra al mismo ciclo de investigación | Android y Web | Sprint 2 | EP11 |
| US73 | Reportar un accidente desde el celular | **Como** operario **quiero** dar aviso de un accidente desde el celular **para** que la ayuda y el registro empiecen de inmediato. | **Cuando** reporto un accidente<br>**Entonces** el supervisor recibe el aviso y el registro queda abierto para completarse | Android | Sprint 2 | EP11 |
| US74 | Investigación de causa raíz | **Como** miembro del comité **quiero** documentar la investigación con el método de los cinco porqués **para** llegar a la causa real y no a la aparente. | **Cuando** completo la investigación<br>**Entonces** el accidente queda con sus causas inmediatas, básicas y de gestión, y sus medidas correctivas | Web | Sprint 2 | EP11 |
| US75 | Medidas correctivas con responsable y plazo | **Como** supervisor **quiero** que cada medida correctiva tenga responsable y plazo **para** poder hacerles seguimiento. | **Cuando** registro una medida correctiva<br>**Entonces** aparece en el seguimiento con su estado hasta que se cierra | Web | Sprint 2 | EP11 |
| US76 | Aviso de accidente mortal dentro del plazo legal | **Como** empresa **quiero** que el sistema me alerte del plazo de notificación de un accidente mortal **para** no incurrir en infracción. | **Dado** que registro un accidente mortal<br>**Entonces** el sistema advierte el plazo de 24 horas para notificar a la autoridad y deja constancia de la fecha de aviso | Web | Sprint 2 | EP11 |
| US77 | Indicadores de accidentabilidad | **Como** responsable de SST **quiero** los índices de frecuencia, gravedad y accidentabilidad **para** reportarlos como exige la norma. | **Cuando** consulto las estadísticas del periodo<br>**Entonces** obtengo los tres índices calculados sobre las horas-hombre trabajadas | Android y Web | Sprint 2 | EP11 |
| US78 | Registro de enfermedad ocupacional | **Como** responsable de SST **quiero** registrar una enfermedad ocupacional diagnosticada **para** completar el registro que la ley exige. | **Cuando** registro una enfermedad ocupacional<br>**Entonces** queda asociada al puesto y al agente que la origina, sin exponer el diagnóstico a usuarios sin autorización | Web | Sprint 2 | EP11 |
### EP12 — Capacitación e inducción

| ID | Título | Descripción | Criterios de aceptación | Plataforma | Estado | Épica |
|---|---|---|---|---|---|---|
| US79 | Programa anual de capacitación | **Como** responsable de SST **quiero** planificar las capacitaciones del año **para** cumplir las cuatro anuales que exige la ley. | **Cuando** registro el programa<br>**Entonces** cada capacitación queda con su tema, fecha prevista, responsable y público objetivo | Web | Sprint 3 | EP12 |
| US80 | Registro de asistencia a capacitación | **Como** capacitador **quiero** registrar la asistencia desde el celular **para** no transcribir una hoja de firmas después. | **Cuando** marco a los asistentes<br>**Entonces** cada trabajador queda con su registro de capacitación y la sesión con su lista | Android | Sprint 3 | EP12 |
| US81 | Inducción del personal nuevo | **Como** supervisor **quiero** registrar la inducción de un trabajador que ingresa **para** evidenciar que no empezó a trabajar sin ella. | **Cuando** completo la inducción<br>**Entonces** el trabajador queda habilitado y la fecha se conserva como evidencia | Web | Sprint 3 | EP12 |
| US82 | Alerta de capacitación vencida | **Como** responsable de SST **quiero** saber qué trabajadores tienen capacitación vencida **para** reprogramarla antes de una fiscalización. | **Dado** que pasó la vigencia de una capacitación<br>**Entonces** el trabajador aparece en la lista de pendientes | Web | Sprint 3 | EP12 |
| US83 | Consultar mis capacitaciones | **Como** trabajador **quiero** ver qué capacitaciones tengo y cuáles me faltan **para** saber si estoy habilitado. | **Cuando** abro mi perfil<br>**Entonces** veo mis capacitaciones con su fecha y vigencia | Android | Sprint 3 | EP12 |
| US84 | Registro de simulacros | **Como** responsable de SST **quiero** registrar los simulacros de emergencia con sus resultados **para** cumplir el registro obligatorio. | **Cuando** registro un simulacro<br>**Entonces** queda con su tipo, fecha, participantes, tiempo de evacuación y observaciones | Web | Sprint 3 | EP12 |
### EP13 — Mapa de riesgos y señalización

| ID | Título | Descripción | Criterios de aceptación | Plataforma | Estado | Épica |
|---|---|---|---|---|---|---|
| US85 | Mapa de riesgos por área | **Como** responsable de SST **quiero** publicar el mapa de riesgos de cada área **para** cumplir la obligación de exhibirlo. | **Cuando** subo el plano y ubico los riesgos<br>**Entonces** el mapa queda disponible para consulta y descarga | Web | Sprint 3 | EP13 |
| US86 | Consultar el mapa de riesgos en campo | **Como** operario **quiero** ver el mapa de riesgos de mi área desde el celular **para** conocer los peligros antes de empezar. | **Cuando** abro mi área<br>**Entonces** veo su mapa de riesgos y los peligros señalados | Android | Sprint 3 | EP13 |
| US87 | Inventario de señalización | **Como** supervisor **quiero** registrar la señalización instalada y su estado **para** detectar la que falta o está deteriorada. | **Cuando** reviso el inventario<br>**Entonces** veo por área qué señales debería haber, cuáles hay y cuáles están observadas | Web | Sprint 3 | EP13 |
| US88 | Ubicar el área por código QR | **Como** operario **quiero** escanear un código en el área **para** reportar sin tener que buscarla en una lista. | **Cuando** escaneo el código del área<br>**Entonces** el formulario de reporte queda precargado con esa área | Android | Sprint 3 | EP13 |
### EP14 — Documentación del SGSST

| ID | Título | Descripción | Criterios de aceptación | Plataforma | Estado | Épica |
|---|---|---|---|---|---|---|
| US89 | Política de SST publicada | **Como** empresa **quiero** publicar la política de SST firmada por la alta dirección **para** exhibirla como exige la ley. | **Cuando** publico la política<br>**Entonces** queda visible para todos los trabajadores con su fecha de aprobación | Android y Web | Sprint 3 | EP14 |
| US90 | Reglamento Interno de SST | **Como** responsable de SST **quiero** publicar el RISST y registrar su entrega a cada trabajador **para** evidenciar que lo conocen. | **Cuando** un trabajador confirma la recepción<br>**Entonces** queda registrada la fecha y la versión del reglamento entregada | Android y Web | Sprint 3 | EP14 |
| US91 | Plan y programa anual de SST | **Como** responsable de SST **quiero** registrar el plan anual con sus objetivos y actividades **para** hacerle seguimiento durante el año. | **Cuando** consulto el plan<br>**Entonces** veo el avance de cada actividad programada frente a lo ejecutado | Web | Sprint 3 | EP14 |
| US92 | Control de versiones de documentos | **Como** auditor interno **quiero** ver el histórico de versiones de cada documento del sistema **para** verificar su evolución. | **Cuando** abro un documento<br>**Entonces** veo su versión vigente y las anteriores con su fecha de vigencia | Web | Sprint 3 | EP14 |
### EP15 — Monitoreo de agentes ocupacionales

| ID | Título | Descripción | Criterios de aceptación | Plataforma | Estado | Épica |
|---|---|---|---|---|---|---|
| US93 | Registro de monitoreo de agentes | **Como** responsable de SST **quiero** registrar las mediciones de agentes físicos, químicos, biológicos, ergonómicos y psicosociales **para** completar el registro obligatorio. | **Cuando** registro una medición<br>**Entonces** queda con su agente, área, valor medido, límite permisible y si lo excede | Web | Sprint 4 | EP15 |
| US94 | Alerta por exceder el límite permisible | **Como** responsable de SST **quiero** que el sistema señale las mediciones fuera de límite **para** priorizar la intervención. | **Dado** que el valor medido supera el límite<br>**Entonces** la medición se destaca y sugiere generar una entrada en la matriz IPERC | Web | Sprint 4 | EP15 |
| US95 | Programa de monitoreo | **Como** responsable de SST **quiero** programar los monitoreos periódicos **para** que no se venzan sin aviso. | **Cuando** vence un monitoreo programado<br>**Entonces** aparece como pendiente junto a las inspecciones vencidas | Web | Sprint 4 | EP15 |
### EP16 — Contratistas y terceros

| ID | Título | Descripción | Criterios de aceptación | Plataforma | Estado | Épica |
|---|---|---|---|---|---|---|
| US96 | Registro de empresa contratista | **Como** responsable de SST **quiero** registrar a las contratistas que operan en mis instalaciones **para** exigirles el mismo estándar. | **Cuando** registro una contratista<br>**Entonces** queda con su RUC, actividad, vigencia del contrato y responsable de SST | Web | Sprint 4 | EP16 |
| US97 | Documentación de seguridad de la contratista | **Como** responsable de SST **quiero** controlar la vigencia de los documentos de cada contratista **para** no permitir el ingreso de quien no cumple. | **Dado** que un documento está vencido<br>**Entonces** la contratista aparece observada y el sistema lo advierte | Web | Sprint 4 | EP16 |
| US98 | Trabajadores de contratista reportando | **Como** trabajador de una contratista **quiero** reportar hallazgos con mi propia cuenta **para** que la empresa principal también los vea. | **Cuando** reporto un hallazgo<br>**Entonces** queda asociado a mi contratista y visible para el comité de la empresa principal | Android | Sprint 4 | EP16 |
| US99 | Permiso de trabajo de alto riesgo | **Como** supervisor **quiero** emitir y controlar permisos para trabajos de alto riesgo **para** que no se ejecuten sin autorización. | **Cuando** emito un permiso<br>**Entonces** queda con su vigencia, responsables y las condiciones verificadas antes de autorizar | Android y Web | Sprint 4 | EP16 |
### EP17 — Notificaciones y alertas

| ID | Título | Descripción | Criterios de aceptación | Plataforma | Estado | Épica |
|---|---|---|---|---|---|---|
| US100 | Aviso de hallazgo crítico sin asignar | **Como** supervisor **quiero** recibir aviso de un hallazgo crítico que lleva horas sin responsable **para** que no se quede esperando en la bandeja. | **Dado** que un hallazgo crítico lleva más de 24 horas abierto<br>**Entonces** el sistema me notifica y registra el envío | Android y Web | Sprint 4 | EP17 |
| US101 | Aviso de cierre al reportante | **Como** operario **quiero** enterarme cuando mi hallazgo se cierra **para** saber que sirvió de algo. | **Cuando** se cierra un hallazgo que reporté<br>**Entonces** recibo la notificación con la acción correctiva aplicada | Android | Sprint 4 | EP17 |
| US102 | Aviso de asignación | **Como** responsable asignado **quiero** que me avisen cuando me asignan un hallazgo **para** no depender de que alguien me lo diga. | **Cuando** me asignan un hallazgo<br>**Entonces** recibo la notificación con su severidad y plazo | Android y Web | Sprint 4 | EP17 |
| US103 | Resumen diario para el comité | **Como** miembro del comité **quiero** un resumen diario de lo abierto y lo vencido **para** empezar el día sabiendo qué priorizar. | **Cuando** llega la hora configurada<br>**Entonces** recibo por correo el resumen de hallazgos abiertos, inspecciones vencidas y acuerdos por vencer | Web | Sprint 4 | EP17 |
| US104 | Aviso de acuerdo del comité por vencer | **Como** responsable de un acuerdo **quiero** que me avisen antes del plazo **para** cumplirlo a tiempo. | **Dado** que faltan tres días para el plazo<br>**Entonces** recibo el aviso con el acuerdo y su fecha límite | Android y Web | Sprint 4 | EP17 |
| US105 | Preferencias de notificación | **Como** usuario **quiero** elegir qué avisos recibir y por qué canal **para** que el sistema no se vuelva ruido. | **Cuando** cambio mis preferencias<br>**Entonces** solo recibo los avisos que habilité | Android y Web | Sprint 4 | EP17 |
### EP18 — Cuenta y servicio

| ID | Título | Descripción | Criterios de aceptación | Plataforma | Estado | Épica |
|---|---|---|---|---|---|---|
| US106 | Alta de empresa desde la landing | **Como** responsable de SST de una empresa nueva **quiero** registrar mi empresa por mi cuenta **para** empezar a usar el sistema sin depender de una demostración. | **Cuando** completo el registro con el RUC y los datos de la empresa<br>**Entonces** la empresa queda creada y yo como su primer administrador | Web | Sprint 4 | EP18 |
| US107 | Datos y configuración de la empresa | **Como** administrador **quiero** editar la razón social, el RUC y el número de trabajadores **para** que el sistema aplique las reglas que me corresponden. | **Cuando** cambio el número de trabajadores a menos de veinte<br>**Entonces** el sistema pasa a admitir supervisor de SST en lugar de comité paritario | Web | Sprint 4 | EP18 |
| US108 | Planes y suscripción | **Como** administrador **quiero** conocer y cambiar mi plan **para** ajustar el servicio al tamaño de la empresa. | **Cuando** consulto la suscripción<br>**Entonces** veo el plan vigente, el número de trabajadores cubiertos y la fecha de renovación | Web | Sprint 4 | EP18 |
| US109 | Exportación completa de mis datos | **Como** administrador **quiero** poder llevarme toda la información de mi empresa **para** no quedar atado al proveedor. | **Cuando** solicito la exportación completa<br>**Entonces** recibo todos los registros en formato abierto | Web | Sprint 4 | EP18 |
| US110 | Respaldo y continuidad | **Como** empresa cliente **quiero** que mis registros estén respaldados **para** no perder la evidencia de años de gestión. | **Cuando** ocurre una falla del servicio<br>**Entonces** la información se restablece desde el último respaldo dentro del tiempo comprometido en el acuerdo de servicio | — | Sprint 4 | EP18 |
### EP19 — Seguridad y privacidad de datos

| ID | Título | Descripción | Criterios de aceptación | Plataforma | Estado | Épica |
|---|---|---|---|---|---|---|
| US111 | Consentimiento informado de datos personales | **Como** trabajador **quiero** saber qué datos míos guarda el sistema y para qué **para** dar mi consentimiento con información. | **Cuando** creo mi cuenta<br>**Entonces** se me informa qué datos se tratan, con qué finalidad y por cuánto tiempo, conforme a la Ley N° 29733 | Android y Web | Sprint 2 | EP19 |
| US112 | Ubicación opcional y revocable | **Como** trabajador **quiero** poder negar o revocar el permiso de ubicación **para** que no se registre dónde estoy. | **Cuando** niego el permiso<br>**Entonces** el reporte se envía igual, sin coordenadas, y nada se degrada salvo la ubicación | Android y Web | Sprint 2 | EP19 |
| US113 | Registro de auditoría de accesos | **Como** responsable de datos personales **quiero** saber quién consultó o exportó información **para** rendir cuentas de su tratamiento. | **Cuando** un usuario exporta evidencia o consulta datos sensibles<br>**Entonces** queda registrado el usuario, la acción y la fecha | Web | Sprint 4 | EP19 |
| US114 | Cierre de sesión remoto | **Como** usuario **quiero** cerrar la sesión de un dispositivo que perdí **para** que nadie use mi cuenta. | **Cuando** cierro las sesiones activas<br>**Entonces** los tokens de ese dispositivo dejan de ser válidos | Web | Sprint 4 | EP19 |
| US115 | Política de retención de evidencia | **Como** responsable de datos **quiero** que las fotografías se eliminen al vencer el plazo legal de conservación **para** no almacenar datos personales más de lo necesario. | **Dado** que un hallazgo cerrado superó el plazo de retención<br>**Entonces** su fotografía se elimina y el registro documental se conserva | — | Sprint 4 | EP19 |
| US116 | Reporte anónimo de actos inseguros | **Como** trabajador **quiero** poder reportar el acto inseguro de un compañero sin dar mi nombre **para** no exponerme a represalias. | **Cuando** elijo reportar de forma anónima<br>**Entonces** el hallazgo se registra sin identificar al reportante, conservando área, tipo y evidencia | Android y Web | Sprint 2 | EP19 |
### Ampliaciones propuestas sobre épicas existentes

| ID | Título | Descripción | Criterios de aceptación | Plataforma | Estado | Épica |
|---|---|---|---|---|---|---|
| US117 | Reporte por voz | **Como** operario con guantes **quiero** dictar la descripción en lugar de escribirla **para** reportar sin quitarme el equipo. | **Cuando** uso el dictado<br>**Entonces** el texto queda en la descripción y puedo corregirlo antes de enviar | Android | Sprint 2 | EP02 |
| US118 | Firma del trabajador en la entrega de EPP | **Como** supervisor **quiero** capturar la firma del trabajador en pantalla **para** que la conformidad tenga el mismo valor que la del papel. | **Cuando** el trabajador firma en pantalla<br>**Entonces** la firma queda adjunta a la entrega y aparece en la exportación | Android | Sprint 3 | EP05 |
| US119 | Adjuntar evidencia en inspecciones | **Como** inspector **quiero** adjuntar fotos a los ítems observados del checklist **para** sustentar el hallazgo. | **Cuando** marco un ítem como observado<br>**Entonces** puedo adjuntarle una fotografía que queda en el registro | Android | Sprint 3 | EP06 |
| US120 | Generar hallazgo desde una inspección | **Como** inspector **quiero** convertir una observación de la inspección en un hallazgo **para** que entre al ciclo de corrección. | **Cuando** genero el hallazgo desde la observación<br>**Entonces** queda enlazado a la inspección que lo originó | Android y Web | Sprint 3 | EP06 |
| US121 | Convocatoria y asistencia del comité | **Como** secretario del comité **quiero** convocar la reunión y registrar la asistencia efectiva **para** sustentar el quórum. | **Cuando** registro quién asistió<br>**Entonces** el quórum se calcula sobre los asistentes reales y no sobre los miembros activos | Web | Sprint 4 | EP07 |
| US122 | Elección de representantes de los trabajadores | **Como** empresa **quiero** registrar el proceso de elección de los representantes **para** evidenciar que el comité se constituyó como manda la ley. | **Cuando** registro la elección<br>**Entonces** quedan el acta, los candidatos y los elegidos con su periodo | Web | Sprint 4 | EP07 |
| US123 | Exportar el tablero a PDF | **Como** responsable de SST **quiero** exportar el tablero de indicadores a PDF **para** adjuntarlo al informe mensual a la gerencia. | **Cuando** exporto el tablero<br>**Entonces** obtengo un PDF con los indicadores del periodo y la fecha de generación | Web | Sprint 4 | EP08 |
| US124 | Comparar periodos | **Como** responsable de SST **quiero** comparar el MTTR y el cumplimiento con el periodo anterior **para** saber si mejoramos. | **Cuando** elijo comparar<br>**Entonces** veo la variación de cada indicador frente al periodo previo | Web | Sprint 4 | EP08 |
| US125 | Aviso de datos de demostración | **Como** evaluador **quiero** distinguir los datos de demostración de los reales **para** no interpretar resultados simulados como evidencia. | **Dado** que los datos provienen de la carga de demostración<br>**Entonces** el panel del experimento muestra un aviso visible que lo declara | Web | Sprint 2 | EP09 |
| US126 | Intervalo de confianza en los resultados | **Como** analista **quiero** ver el intervalo de confianza de la diferencia entre variantes **para** comunicar la precisión y no solo el promedio. | **Cuando** consulto los resultados<br>**Entonces** veo la diferencia estimada con su intervalo al 95 % y el tamaño de cada grupo | Web | Sprint 2 | EP09 |
| US127 | Interfaz accesible para lectores de pantalla | **Como** trabajador con discapacidad visual **quiero** usar la aplicación con el lector de pantalla **para** poder reportar como cualquiera. | **Cuando** navego con TalkBack<br>**Entonces** cada control tiene una descripción comprensible y el orden de lectura sigue el flujo de la tarea | Android y Web | Sprint 4 | EP10 |
| US128 | Modo de alto contraste | **Como** trabajador que opera bajo el sol **quiero** un modo de alto contraste **para** leer la pantalla en exteriores. | **Cuando** activo el alto contraste<br>**Entonces** la interfaz aumenta el contraste conservando el significado de los colores de estado | Android y Web | Sprint 4 | EP10 |
### Historias técnicas

Trabajo de infraestructura sin valor directo para el usuario final, pero necesario para sostener
el producto y exigido por el curso. La columna **Repositorio** indica dónde vive cada una, y la
columna **Épica** la vincula con la capacidad de negocio que habilita. Las dieciséis primeras
(TS01–TS16) están implementadas; las dieciocho restantes (TS17–TS34) sostienen las épicas
propuestas y quedan en el backlog.

| ID | Título | Descripción | Criterios de aceptación | Repositorio | Estado | Épica |
|---|---|---|---|---|---|---|
| TS01 | Integración continua | **Como** equipo de desarrollo **quiero** que cada Pull Request ejecute pruebas y análisis estático **para** no integrar código roto. | **Escenario: PR con pruebas fallidas**<br>**Cuando** abro un PR cuyas pruebas fallan<br>**Entonces** el pipeline marca el PR en rojo y bloquea la integración | Los cuatro | Sprint 1 | —|
| TS02 | Convenciones de commits | **Como** equipo **quiero** que los mensajes de commit sigan Conventional Commits **para** mantener un historial legible y auditable. | **Escenario: mensaje inválido**<br>**Cuando** intento commitear con un mensaje fuera del formato<br>**Entonces** el hook local lo rechaza y el workflow de CI también | Los cuatro | Sprint 1 | —|
| TS03 | Documentación viva del API | **Como** desarrollador de los clientes **quiero** una especificación OpenAPI generada del código **para** que el contrato no se desactualice. | **Escenario: documentación**<br>**Cuando** accedo a la ruta de documentación<br>**Entonces** obtengo la especificación de todos los endpoints vigentes | sst-api | Sprint 3 | —|
| TS04 | Datos de demostración | **Como** equipo **quiero** un comando que genere datos realistas **para** poder demostrar y probar el sistema. | **Escenario: carga**<br>**Cuando** ejecuto el comando de carga<br>**Entonces** el sistema queda con empresa, usuarios, reportes, IPERC, EPP, inspecciones y actas de ejemplo, claramente identificados como datos de demostración | sst-api | Sprint 3 | —|
| TS05 | Flujo de ramas GitFlow | **Como** equipo **quiero** un flujo de ramas definido y protegido **para** que nada llegue a la línea principal sin revisión. | **Dado** que intento empujar directamente a main o develop<br>**Entonces** la protección de rama lo rechaza y obliga a pasar por Pull Request | Los cuatro | Sprint 1 | —|
| TS06 | Fin de línea normalizado | **Como** equipo que trabaja en Windows **quiero** que el repositorio guarde siempre LF **para** que no aparezcan diferencias falsas en cada archivo. | **Cuando** edito un archivo en Windows y lo commiteo<br>**Entonces** el repositorio lo guarda con LF y el diff muestra solo lo que cambié de verdad | Los cuatro | Sprint 3 | —|
| TS07 | Validación local del mensaje de commit | **Como** desarrollador **quiero** que el formato del commit se valide antes de crearlo **para** enterarme al momento y no en el Pull Request. | **Cuando** intento commitear con un mensaje fuera de formato<br>**Entonces** el hook lo rechaza mostrando los tipos válidos y un ejemplo | Los cuatro | Sprint 3 | —|
| TS08 | Configuración por variables de entorno | **Como** responsable del despliegue **quiero** que la configuración viva fuera del código **para** usar el mismo artefacto en desarrollo y en producción. | **Cuando** cambio la base de datos o el origen permitido<br>**Entonces** basta modificar el archivo de entorno, sin tocar ni reconstruir el código | sst-api | Sprint 3 | —|
| TS09 | Proxy de desarrollo | **Como** desarrollador de la web **quiero** que las peticiones al API pasen por el servidor de desarrollo **para** no lidiar con CORS en local. | **Cuando** levanto la web en desarrollo<br>**Entonces** las llamadas a /api llegan al backend sin error de origen cruzado | sst-web | Sprint 2 | —|
| TS10 | Renovación transparente del token | **Como** usuario **quiero** no perder lo que estoy haciendo cuando expira mi sesión **para** no repetir el trabajo. | **Dado** que varias peticiones fallan a la vez por token expirado<br>**Entonces** el cliente renueva una sola vez y reintenta todas, sin pedir la contraseña | sst-web, sst-mobile | Sprint 2 | —|
| TS11 | Aislamiento entre empresas | **Como** empresa cliente **quiero** que mis datos sean invisibles para otras empresas **para** poder usar un servicio compartido. | **Cuando** un usuario consulta cualquier recurso<br>**Entonces** la consulta se restringe a su empresa en el backend, no en la interfaz | sst-api | Sprint 3 | —|
| TS12 | Idempotencia en la creación de reportes | **Como** equipo de datos **quiero** que un reintento no genere un hallazgo duplicado **para** que las métricas sean confiables. | **Cuando** llega dos veces el mismo identificador de cliente<br>**Entonces** el API devuelve el reporte existente y no crea otro | sst-api | Sprint 2 | —|
| TS13 | Migraciones verificadas en integración | **Como** equipo **quiero** que un modelo cambiado sin migración rompa la construcción **para** no descubrirlo en el despliegue. | **Cuando** abro un Pull Request con un modelo modificado y sin migración<br>**Entonces** el pipeline falla indicando que faltan migraciones | sst-api | Sprint 3 | —|
| TS14 | APK publicado por el pipeline | **Como** equipo **quiero** que cada construcción publique el APK **para** poder instalarlo y probarlo sin compilar. | **Cuando** el pipeline móvil termina correctamente<br>**Entonces** el APK de depuración queda disponible como artefacto de la ejecución | sst-mobile | Sprint 4 | —|
| TS15 | Generación de evidencia en Excel | **Como** responsable de SST **quiero** que la evidencia se genere en el formato que la auditoría espera **para** entregarla sin retrabajo. | **Cuando** solicito una exportación<br>**Entonces** el sistema genera un .xlsx con cabecera formateada, anchos ajustados y los datos del registro | sst-api | Sprint 4 | —|
| TS16 | Informe compilable y con índice verificado | **Como** equipo **quiero** que el informe se arme solo y su índice no se desactualice **para** exportar el PDF sin revisiones manuales. | **Cuando** abro un Pull Request con el índice desfasado<br>**Entonces** el pipeline del informe falla e indica cómo regenerarlo | sst-report | Sprint 4 | —|
| TS17 | Servicio de notificaciones push | **Como** equipo **quiero** un servicio de notificaciones push integrado **para** que el móvil reciba avisos aunque la aplicación esté cerrada. | **Cuando** el backend emite un aviso dirigido a un usuario<br>**Entonces** el dispositivo registrado lo recibe aunque la aplicación no esté en primer plano | sst-api, sst-mobile | Sprint 4 | EP17 |
| TS18 | Tareas programadas en el servidor | **Como** equipo **quiero** un ejecutor de tareas periódicas **para** calcular vencimientos y enviar recordatorios sin intervención manual. | **Cuando** llega la hora programada<br>**Entonces** la tarea se ejecuta, deja registro de su resultado y reintenta si falla | sst-api | Sprint 4 | EP17 |
| TS19 | Correo transaccional | **Como** equipo **quiero** un proveedor de correo configurado **para** enviar recuperaciones de contraseña y resúmenes sin depender del cliente. | **Cuando** el sistema necesita enviar un correo<br>**Entonces** sale por el proveedor configurado y el envío queda registrado con su estado | sst-api | Sprint 3 | EP18 |
| TS20 | Registro de auditoría | **Como** auditor **quiero** que toda operación que modifica datos quede registrada **para** poder reconstruir quién hizo qué y cuándo. | **Cuando** un usuario crea, modifica o elimina un registro<br>**Entonces** se guarda una entrada con usuario, acción, recurso, valores anteriores y fecha, y esa entrada no puede editarse | sst-api | Sprint 4 | EP19 |
| TS21 | Respaldo automático y restauración probada | **Como** empresa cliente **quiero** respaldos automáticos verificados **para** no perder el expediente de SST ante una falla. | **Cuando** se cumple la ventana de respaldo<br>**Entonces** se genera una copia cifrada y, en la prueba periódica, se restaura en un entorno aparte con éxito verificado | sst-api | Sprint 3 | EP19 |
| TS22 | Almacenamiento de archivos en servicio de objetos | **Como** equipo **quiero** que las fotos vivan en un servicio de objetos y no en el disco del servidor **para** poder escalar y respaldar la evidencia. | **Cuando** se sube una fotografía<br>**Entonces** queda en el servicio de objetos y el API entrega un enlace temporal firmado | sst-api | Sprint 3 | EP19 |
| TS23 | Observabilidad del backend | **Como** responsable de operación **quiero** registros estructurados y trazas **para** diagnosticar un problema sin reproducirlo a ciegas. | **Cuando** una petición falla<br>**Entonces** el registro incluye identificador de correlación, usuario, recurso y tiempo de respuesta | sst-api | Sprint 3 | EP10 |
| TS24 | Reporte de errores del cliente | **Como** equipo **quiero** que los errores no controlados de los clientes lleguen a un panel **para** enterarme antes de que el usuario reclame. | **Cuando** ocurre un error no controlado en la web o en el móvil<br>**Entonces** se reporta con versión, plataforma y traza, sin datos personales del reporte | sst-web, sst-mobile | Sprint 3 | EP10 |
| TS25 | Limitación de tasa de peticiones | **Como** responsable del servicio **quiero** limitar la tasa por usuario y por IP **para** que un cliente defectuoso no degrade el servicio de los demás. | **Cuando** un origen supera el límite configurado<br>**Entonces** el API responde 429 indicando cuándo reintentar | sst-api | Sprint 3 | EP19 |
| TS26 | Pruebas de extremo a extremo de la web | **Como** equipo **quiero** pruebas automatizadas que recorran los flujos críticos en un navegador real **para** detectar regresiones de integración. | **Cuando** se ejecuta el pipeline<br>**Entonces** se recorren los flujos de inicio de sesión, reporte, asignación y cierre, y el fallo de cualquiera bloquea la integración | sst-web | Sprint 4 | EP10 |
| TS27 | Pruebas instrumentadas del cliente móvil | **Como** equipo **quiero** pruebas instrumentadas sobre el flujo de reporte y sincronización **para** verificar el comportamiento sin conexión de forma automática. | **Cuando** se ejecuta el pipeline móvil<br>**Entonces** se ejecutan las pruebas instrumentadas en un emulador, incluido el caso sin conexión y su posterior sincronización | sst-mobile | Sprint 4 | EP10 |
| TS28 | Despliegue automatizado al entorno de pruebas | **Como** equipo **quiero** que cada integración en develop despliegue sola **para** que el cliente valide sobre la versión vigente. | **Cuando** un Pull Request se integra a develop<br>**Entonces** el pipeline despliega el API y la web al entorno de pruebas y publica la URL en la ejecución | sst-api, sst-web | Sprint 3 | EP10 |
| TS29 | Cifrado de datos personales en reposo | **Como** empresa cliente **quiero** que los datos personales estén cifrados en reposo **para** cumplir la Ley 29733 de protección de datos personales. | **Cuando** se almacenan documento de identidad, teléfono o fotografía de una persona<br>**Entonces** quedan cifrados en reposo y solo se descifran para el usuario autorizado | sst-api | Sprint 4 | EP19 |
| TS30 | Versionado del API | **Como** equipo de los clientes **quiero** que el API esté versionado **para** que una versión antigua del móvil siga funcionando tras un cambio. | **Cuando** se publica un cambio incompatible<br>**Entonces** convive bajo una nueva versión de ruta y la anterior sigue respondiendo durante el periodo de transición | sst-api | Sprint 3 | EP19 |
| TS31 | Resolución de conflictos de sincronización | **Como** equipo de datos **quiero** una regla explícita de resolución de conflictos **para** que dos ediciones simultáneas no se pisen en silencio. | **Cuando** llega una actualización sobre un registro modificado después de la copia local<br>**Entonces** el API rechaza el cambio indicando el conflicto y el cliente muestra ambas versiones | sst-api, sst-mobile | Sprint 2 | EP02 |
| TS32 | Accesibilidad verificada en el pipeline | **Como** equipo **quiero** que el pipeline revise contraste y etiquetas accesibles **para** que la accesibilidad no dependa de acordarse. | **Cuando** se ejecuta el pipeline de la web<br>**Entonces** falla si aparecen violaciones de contraste o controles sin nombre accesible | sst-web, sst-mobile | Sprint 4 | EP10 |
| TS33 | Textos externalizados para traducción | **Como** empresa con personal quechuahablante **quiero** que los textos estén externalizados **para** poder ofrecer la aplicación en otro idioma sin recompilar la lógica. | **Cuando** se agrega un idioma<br>**Entonces** basta añadir el archivo de textos y la interfaz cambia según la preferencia del usuario | sst-web, sst-mobile | Sprint 4 | EP18 |
| TS34 | Entorno reproducible con contenedores | **Como** nuevo integrante del equipo **quiero** levantar todo el entorno con un comando **para** empezar a trabajar el primer día. | **Cuando** ejecuto el comando de composición<br>**Entonces** quedan corriendo el API, la base de datos y la web, con datos de demostración cargados | sst-api, sst-web | Sprint 4 | EP10 |

## 3.3. Product Backlog

El backlog completo son **162 elementos**: las 128 historias de usuario, agrupadas en diecinueve
épicas, y las 34 historias técnicas. El orden es de prioridad de negocio, no cronológico: primero
lo que hace que el sistema capture el hallazgo, después lo que permite gestionarlo, luego lo que
sostiene la operación, y al final lo que amplía la cobertura legal del sistema de gestión.

El backlog se reparte en **cuatro sprints, uno por cada hito del curso**. Las fechas no las fija el
equipo: salen del calendario del trabajo final, que sitúa los hitos en las semanas 4, 7, 12 y 15
del ciclo 2026-20, iniciado el lunes 24 de agosto de 2026. Esa es también la razón de que los
sprints sean desiguales en duración: entre el primer hito y el segundo median tres semanas, y
entre el segundo y el tercero, cinco.

Dos columnas de las tablas que siguen merecen una aclaración:

- **Plataforma** nombra el cliente concreto en el que vive la historia —`Web`, `Android`, o
  `Android y Web` cuando existe en los dos para el mismo rol—, y `—` cuando no tiene interfaz
  propia porque es trabajo de backend o de infraestructura.
- **Dónde encontrarlo** indica la ruta exacta para llegar a esa funcionalidad en cada cliente: la
  opción de la barra lateral o la ruta en el panel web, y la pestaña de la barra inferior o la
  entrada de la pantalla «Más» en la aplicación Android. Permite verificar cada historia sobre el
  producto en ejecución sin tener que buscarla. Para las historias técnicas, que no viven en una
  pantalla, se indica dónde se comprueba su efecto. Un guion significa que la historia todavía no
  se puede verificar sobre el producto en ejecución, y cuando una historia especificada para los
  dos clientes solo muestra la ruta de uno, es que en el otro aún no está construida. Nunca se
  escribe la ruta de algo que no existe: la columna sirve para comprobar el producto, y una ruta
  falsa la volvería inútil.

| Sprint | Hito | Semanas | Fechas | Alcance | Elementos | Story Points |
|---|---|---|---|---|---|---|
| **Sprint 1** | Primer hito | 1 a 4 | 24/08/2026 – 20/09/2026 | El ciclo de vida del hallazgo | 15 | 60 |
| **Sprint 2** | Segundo hito | 5 a 7 | 21/09/2026 – 11/10/2026 | Captura en campo, accidentes y experimento A/B | 36 | 161 |
| **Sprint 3** | Tercer hito | 8 a 12 | 12/10/2026 – 15/11/2026 | Cuentas, registros obligatorios, capacitación y despliegue | 55 | 200 |
| **Sprint 4** | Cuarto hito | 13 a 15 | 16/11/2026 – 06/12/2026 | Comité, evidencia, contratistas, notificaciones y seguridad | 56 | 239 |

### Sprint 1 — El ciclo de vida del hallazgo

| Campo | Valor |
|---|---|
| Hito | Primer hito — AVANCE 1 · Sprint Review |
| Semanas del ciclo | 1 a 4 |
| Fechas | 24/08/2026 al 20/09/2026 |
| Elementos | 15 |
| Story Points | 60 |

| # | ID | Historia | Épica | Plataforma | Dónde encontrarlo | Story Points |
|---|---|---|---|---|---|---|
| 1 | US02 | Inicio de sesión | EP01 | Android y Web | **Web:** Pantalla de acceso (`/login`)<br>**Android:** Pantalla de acceso al abrir la aplicación | 3 |
| 2 | US06 | Reporte rápido desde el celular | EP02 | Android y Web | **Web:** Reportar (`/reportes/nuevo`)<br>**Android:** Pestaña «Reportar» | 8 |
| 3 | US13 | Consulta de mis reportes | EP02 | Android y Web | **Web:** Reportes (`/reportes`)<br>**Android:** Pestaña «Mis reportes» | 3 |
| 4 | US43 | Menú según mi rol | EP01 | Android y Web | **Web:** Barra lateral: las opciones cambian según el rol<br>**Android:** Barra inferior y pantalla «Más»: cambian según el rol | 3 |
| 5 | US14 | Bandeja de hallazgos | EP03 | Android y Web | **Web:** Reportes (`/reportes`)<br>**Android:** Pestaña «Reportes» | 5 |
| 6 | US16 | Cierre con acción correctiva | EP03 | Android y Web | **Web:** Reportes → detalle del hallazgo → «Cerrar»<br>**Android:** Pestaña «Reportes» → detalle → «Cerrar» | 5 |
| 7 | US15 | Asignación de responsable | EP03 | Android y Web | **Web:** Reportes → detalle del hallazgo → «Asignar»<br>**Android:** Pestaña «Reportes» → detalle → «Asignar» | 5 |
| 8 | US18 | Bitácora del hallazgo | EP03 | Android y Web | **Web:** Reportes → detalle → sección «Bitácora»<br>**Android:** Pestaña «Reportes» → detalle → «Bitácora» | 3 |
| 9 | US09 | Evidencia fotográfica | EP02 | Android y Web | **Web:** Reportar → paso 3, «Foto» (formulario largo: «Evidencia fotográfica»); en el detalle, tocar la foto la amplía<br>**Android:** Pestaña «Reportar» → paso 2, «Evidencia» | 5 |
| 10 | US10 | Geolocalización del hallazgo | EP02 | Android y Web | **Web:** Reportar → paso 3: la ubicación se captura al elegir la foto (formulario largo: «Capturar mi ubicación»); detalle → «Ver en el mapa»<br>**Android:** Pestaña «Reportar» → paso 2, «Ubicación» | 5 |
| 11 | US11 | Fecha real de ocurrencia | EP02 | Android y Web | **Android:** Pestaña «Reportar» → paso 3, «Fecha de ocurrencia» | 3 |
| 12 | US47 | Categorías según el tipo de hallazgo | EP02 | Android y Web | **Web:** Reportar → paso 1, «¿Qué viste?», y paso 2, «¿De qué tipo?»<br>**Android:** Pestaña «Reportar» → paso 1, «Tipo de hallazgo» | 2 |
| 13 | TS01 | Integración continua | — | Los cuatro | Sin interfaz: workflows de GitHub Actions en `.github/workflows/` de cada repositorio; se comprueban en la pestaña Actions de cada Pull Request | 5 |
| 14 | TS02 | Convenciones de commits | — | Los cuatro | Sin interfaz: hook `commit-msg` en `.githooks/` y workflow «Conventional Commits», que rechazan el mensaje que no cumple el formato | 2 |
| 15 | TS05 | Flujo de ramas GitFlow | — | Los cuatro | Sin interfaz: ramas `main` y `develop` en los cuatro repositorios, con una rama de feature por historia | 3 |

### Sprint 2 — Captura en campo, accidentes y experimento A/B

| Campo | Valor |
|---|---|
| Hito | Segundo hito — TRABAJO PARCIAL · Stage Review |
| Semanas del ciclo | 5 a 7 |
| Fechas | 21/09/2026 al 11/10/2026 |
| Elementos | 36 |
| Story Points | 161 |

| # | ID | Historia | Épica | Plataforma | Dónde encontrarlo | Story Points |
|---|---|---|---|---|---|---|
| 1 | US07 | Reporte sin conexión | EP02 | Android | **Android:** Pestaña «Reportar» sin señal; la cola se ve en «Más» → «Reportes guardados en el celular» | 13 |
| 2 | US08 | Sincronización sin duplicados | EP02 | Android y Web | **Web:** Reportar: un reintento no duplica el hallazgo<br>**Android:** La cola se envía sola al recuperar la señal, sin duplicar | 8 |
| 3 | US70 | Sesión que no expira en campo | EP10 | Android y Web | **Web:** Transversal: la sesión se renueva sin pedir la contraseña<br>**Android:** Transversal: la sesión se renueva sin pedir la contraseña | 5 |
| 4 | US17 | Separación de responsabilidades | EP03 | Android y Web | **Web:** Reportes → detalle: las acciones solo aparecen para supervisor y comité<br>**Android:** Pestaña «Reportes» → detalle: las acciones dependen del rol | 3 |
| 5 | US35 | Indicador MTTR | EP08 | Android y Web | **Web:** Tablero (`/`) → indicador MTTR<br>**Android:** Pestaña «Tablero» → indicador MTTR | 5 |
| 6 | US50 | Filtrar la bandeja | EP03 | Android y Web | **Web:** Reportes → filtros de estado, tipo y área<br>**Android:** Pestaña «Reportes» → filtros | 3 |
| 7 | US49 | Descartar un reporte | EP03 | Web | **Web:** Reportes → detalle → «Descartar» | 2 |
| 8 | US12 | Reporte desde la web | EP02 | Web | **Web:** Reportar (`/reportes/nuevo`) | 5 |
| 9 | US44 | Vista previa de la evidencia | EP02 | Web | **Web:** Reportar → paso 3: miniatura de la foto elegida | 3 |
| 10 | US45 | Ampliar la evidencia | EP02 | Web | **Web:** Reportar → paso 3 y detalle del hallazgo: tocar la foto la amplía | 3 |
| 11 | US46 | Reemplazar la foto elegida | EP02 | Web | **Web:** Reportar → paso 3 → «Quitar» | 2 |
| 12 | US48 | Estado de envío de mis reportes | EP02 | Android | **Android:** «Más» → «Reportes guardados en el celular»: estado Enviado o Pendiente | 3 |
| 13 | US51 | Ubicar el hallazgo en el mapa | EP03 | Web | **Web:** Reportes → detalle → enlace de ubicación | 1 |
| 14 | US38 | Asignación de variante | EP09 | Android y Web | **Web:** Reportar: la variante se asigna al abrir el formulario<br>**Android:** Pestaña «Reportar»: la variante se asigna al abrir el formulario | 5 |
| 15 | US39 | Registro de la variante en el reporte | EP09 | Android y Web | **Web:** Reportes → detalle: la variante aparece en el subtítulo del hallazgo<br>**Android:** Pestaña «Reportes» → detalle → «Variante» | 2 |
| 16 | US40 | Resultados del experimento | EP09 | Web | **Web:** Experimento A/B (`/experimento`) | 5 |
| 17 | US64 | Variante disponible sin conexión | EP09 | Android | **Android:** Pestaña «Reportar»: la variante se conserva sin conexión | 3 |
| 18 | US69 | Reintento ante fallo de red | EP10 | Android | **Android:** Pestaña «Reportar»: reintento automático al fallar la red | 3 |
| 19 | US71 | Registro de accidente de trabajo | EP11 | Web | **Web:** Accidentes e incidentes (`/accidentes`) → «Registrar accidente» → tipo «Accidente de trabajo» | 8 |
| 20 | US72 | Registro de incidente peligroso | EP11 | Android y Web | **Web:** Accidentes e incidentes → «Registrar accidente» → tipo «Incidente peligroso» | 5 |
| 21 | US73 | Reportar un accidente desde el celular | EP11 | Android | — | 5 |
| 22 | US74 | Investigación de causa raíz | EP11 | Web | **Web:** Accidentes e incidentes → seleccionar el accidente → «Registrar investigación» | 8 |
| 23 | US75 | Medidas correctivas con responsable y plazo | EP11 | Web | **Web:** Accidentes e incidentes → expediente del accidente → «Agregar medida» | 5 |
| 24 | US76 | Aviso de accidente mortal dentro del plazo legal | EP11 | Web | **Web:** Accidentes e incidentes → aviso «Avisos al Ministerio de Trabajo pendientes», y en el expediente → «Registrar aviso» | 3 |
| 25 | US77 | Indicadores de accidentabilidad | EP11 | Android y Web | **Web:** Accidentes e incidentes → «Índices de accidentabilidad · últimos 90 días» | 5 |
| 26 | US78 | Registro de enfermedad ocupacional | EP11 | Web | **Web:** Accidentes e incidentes → «Enfermedades ocupacionales» → «Registrar enfermedad» | 5 |
| 27 | US111 | Consentimiento informado de datos personales | EP19 | Android y Web | **Web:** Pantalla de política de privacidad al iniciar sesión; después en Privacidad (`/privacidad`) → «Tu consentimiento» | 3 |
| 28 | US112 | Ubicación opcional y revocable | EP19 | Android y Web | **Web:** Privacidad (`/privacidad`) → «Ubicación de los hallazgos» | 3 |
| 29 | US116 | Reporte anónimo de actos inseguros | EP19 | Android y Web | **Web:** Reportar (`/reportes/nuevo`) → casilla «Reportar de forma anónima» | 5 |
| 30 | US117 | Reporte por voz | EP02 | Android | — | 8 |
| 31 | US125 | Aviso de datos de demostración | EP09 | Web | **Web:** Experimento A/B (`/experimento`) → aviso de datos de demostración sobre los resultados | 1 |
| 32 | US126 | Intervalo de confianza en los resultados | EP09 | Web | **Web:** Experimento A/B (`/experimento`) → bloque «Diferencia en reportes por usuario» | 3 |
| 33 | TS09 | Proxy de desarrollo | — | sst-web | Sin interfaz: `server.proxy` de `/api` en `vite.config.ts` del panel web | 2 |
| 34 | TS10 | Renovación transparente del token | — | sst-web, sst-mobile | Transversal en los dos clientes: la sesión se renueva sin volver a pedir la contraseña | 5 |
| 35 | TS12 | Idempotencia en la creación de reportes | — | sst-api | Sin interfaz: `POST /api/v1/reports/` es idempotente por `client_uuid`; un reintento responde 200 con la cabecera `X-Idempotent-Replay` | 5 |
| 36 | TS31 | Resolución de conflictos de sincronización | EP02 | sst-api, sst-mobile | Sin interfaz: al editar un reporte, `base_updated_at` desactualizado devuelve 409 con la versión del servidor | 8 |

### Sprint 3 — Cuentas, registros obligatorios, capacitación y despliegue

| Campo | Valor |
|---|---|
| Hito | Tercer hito — AVANCE 2 · Sprint Review |
| Semanas del ciclo | 8 a 12 |
| Fechas | 12/10/2026 al 15/11/2026 |
| Elementos | 55 |
| Story Points | 200 |

| # | ID | Historia | Épica | Plataforma | Dónde encontrarlo | Story Points |
|---|---|---|---|---|---|---|
| 1 | US01 | Registro de trabajador | EP01 | Android y Web | **Web:** Registro (`/registro`)<br>**Android:** Pantalla de acceso → «Crear cuenta» | 5 |
| 2 | US03 | Sesión persistente en campo | EP01 | Android y Web | **Web:** Transversal: la sesión se restaura al volver a abrir<br>**Android:** Transversal: la sesión se restaura al volver a abrir | 3 |
| 3 | US05 | Gestión de áreas | EP01 | Web | **Web:** Usuarios y áreas (`/usuarios`) → pestaña Áreas | 2 |
| 4 | US04 | Administración de usuarios | EP01 | Web | **Web:** Usuarios y áreas (`/usuarios`) | 5 |
| 5 | US41 | Cambio de rol de un usuario | EP01 | Web | **Web:** Usuarios y áreas (`/usuarios`) → columna Rol | 2 |
| 6 | US42 | Cierre de sesión | EP01 | Android y Web | **Web:** Pie de la barra lateral → «Cerrar sesión»<br>**Android:** «Más» → «Cerrar sesión» | 1 |
| 7 | US19 | Consulta de la matriz en campo | EP04 | Android y Web | **Web:** Matriz IPERC (`/iperc`)<br>**Android:** «Más» → «Matriz IPERC» | 3 |
| 8 | US20 | Registro de peligros | EP04 | Web | **Web:** Matriz IPERC → «Agregar peligro» | 5 |
| 9 | US21 | Versionado de la matriz | EP04 | Web | **Web:** Matriz IPERC → selector de versión | 5 |
| 10 | US22 | Trazabilidad con el hallazgo de origen | EP04 | Android y Web | **Web:** Matriz IPERC → columna «Hallazgo de origen»<br>**Android:** «Más» → «Matriz IPERC» | 3 |
| 11 | US52 | Consultar versiones anteriores de la matriz | EP04 | Web | **Web:** Matriz IPERC → selector de versión → versiones históricas | 5 |
| 12 | US53 | Publicar una nueva versión de la matriz | EP04 | Web | **Web:** Matriz IPERC → «Nueva versión» y «Poner vigente» | 5 |
| 13 | US54 | Retirar un peligro de la matriz | EP04 | Web | **Web:** Matriz IPERC → «Quitar» en la fila del peligro | 2 |
| 14 | US23 | Catálogo de EPP | EP05 | Web | **Web:** Equipos de protección (`/epp`) → pestaña Catálogo | 3 |
| 15 | US24 | Registro de entrega | EP05 | Web | **Web:** Equipos de protección → «Registrar entrega» | 3 |
| 16 | US25 | Conformidad del trabajador | EP05 | Android y Web | **Web:** Equipos de protección → columna «Conformidad»<br>**Android:** Pestaña «Mis EPP» → «Dar conformidad» | 3 |
| 17 | US26 | Alerta de EPP vencido | EP05 | Android y Web | **Web:** Equipos de protección → aviso de vencimiento en la entrega<br>**Android:** Pestaña «Mis EPP» → aviso de vencimiento | 2 |
| 18 | US55 | Control de stock del catálogo | EP05 | Web | **Web:** Equipos de protección → pestaña Catálogo, columna Stock | 2 |
| 19 | US27 | Programa de inspecciones | EP06 | Web | **Web:** Inspecciones (`/inspecciones`) → «Nuevo programa» | 5 |
| 20 | US28 | Ejecución con checklist | EP06 | Android y Web | **Web:** Inspecciones → «Realizar» con checklist<br>**Android:** Pestaña «Inspecciones» → «Realizar» con checklist | 5 |
| 21 | US29 | Inspecciones vencidas | EP06 | Android y Web | **Web:** Inspecciones → listado, marca de vencida<br>**Android:** Pestaña «Inspecciones» → marca de vencida | 3 |
| 22 | US56 | Programar la siguiente inspección | EP06 | Web | **Web:** Inspecciones → «Programar la siguiente» | 3 |
| 23 | US57 | Cumplimiento por área | EP06 | Web | **Web:** Inspecciones → indicadores por área | 3 |
| 24 | US79 | Programa anual de capacitación | EP12 | Web | **Web:** Capacitación y simulacros (`/capacitacion`) → «Nueva capacitación» | 5 |
| 25 | US80 | Registro de asistencia a capacitación | EP12 | Android | **Web:** Capacitación y simulacros → «Registrar asistencia»<br>**Android:** pendiente | 5 |
| 26 | US81 | Inducción del personal nuevo | EP12 | Web | **Web:** Capacitación y simulacros → «Registrar inducción» | 5 |
| 27 | US82 | Alerta de capacitación vencida | EP12 | Web | **Web:** Capacitación y simulacros → sección «Capacitación vencida» | 3 |
| 28 | US83 | Consultar mis capacitaciones | EP12 | Android | **Web:** Capacitación y simulacros → «Mis capacitaciones» (rol operario)<br>**Android:** pendiente | 3 |
| 29 | US84 | Registro de simulacros | EP12 | Web | **Web:** Capacitación y simulacros → «Registrar simulacro» | 3 |
| 30 | US85 | Mapa de riesgos por área | EP13 | Web | **Web:** Mapa de riesgos (`/mapa-riesgos`) → «Publicar mapa» y «Ubicar riesgos» | 8 |
| 31 | US86 | Consultar el mapa de riesgos en campo | EP13 | Android | **Web:** Mapa de riesgos → selector de área y «Descargar plano»<br>**Android:** pendiente | 3 |
| 32 | US87 | Inventario de señalización | EP13 | Web | **Web:** Mapa de riesgos → sección «Señalización de seguridad» | 3 |
| 33 | US88 | Ubicar el área por código QR | EP13 | Android | — | 5 |
| 34 | US89 | Política de SST publicada | EP14 | Android y Web | **Web:** Documentos del SGSST (`/documentos`) → «Ver» | 3 |
| 35 | US90 | Reglamento Interno de SST | EP14 | Android y Web | **Web:** Documentos del SGSST → «Confirmar recepción»; constancias en «Ver» | 3 |
| 36 | US91 | Plan y programa anual de SST | EP14 | Web | **Web:** Documentos del SGSST → sección «Plan anual de SST» | 5 |
| 37 | US92 | Control de versiones de documentos | EP14 | Web | **Web:** Documentos del SGSST → «Ver» → «Nueva versión», «Poner vigente» e historial | 5 |
| 38 | US118 | Firma del trabajador en la entrega de EPP | EP05 | Android | — | 5 |
| 39 | US119 | Adjuntar evidencia en inspecciones | EP06 | Android | — | 3 |
| 40 | US120 | Generar hallazgo desde una inspección | EP06 | Android y Web | **Web:** Inspecciones → «Generar hallazgo» en una inspección realizada | 3 |
| 41 | TS03 | Documentación viva del API | — | sst-api | **API:** `/api/docs/` (Swagger) y `/api/schema/` | 2 |
| 42 | TS04 | Datos de demostración | — | sst-api | **API:** `python manage.py seed_demo` | 5 |
| 43 | TS06 | Fin de línea normalizado | — | Los cuatro | **Repos:** `.gitattributes` en sst-api, sst-web y sst-report | 2 |
| 44 | TS07 | Validación local del mensaje de commit | — | Los cuatro | **Repos:** `.githooks/commit-msg` | 2 |
| 45 | TS08 | Configuración por variables de entorno | — | sst-api | **API:** `.env.example` y `config/settings.py` | 3 |
| 46 | TS11 | Aislamiento entre empresas | — | sst-api | **API:** cada consulta filtra por la empresa del usuario; pruebas «no se ven entre empresas» | 5 |
| 47 | TS13 | Migraciones verificadas en integración | — | sst-api | **API:** paso «Verificar migraciones pendientes» del workflow de CI | 2 |
| 48 | TS19 | Correo transaccional | EP18 | sst-api | **API:** `apps/notifications` y `POST /auth/password-reset/`<br>**Web:** «Olvidé mi contraseña» (`/recuperar`) | 3 |
| 49 | TS21 | Respaldo automático y restauración probada | EP19 | sst-api | **API:** `python manage.py respaldar` y `python manage.py probar_restauracion` | 5 |
| 50 | TS22 | Almacenamiento de archivos en servicio de objetos | EP19 | sst-api | **API:** `STORAGES` en `config/settings.py` (bucket S3 con enlaces firmados) | 5 |
| 51 | TS23 | Observabilidad del backend | EP10 | sst-api | **API:** `config/observability.py`, cabecera `X-Request-ID` | 3 |
| 52 | TS24 | Reporte de errores del cliente | EP10 | sst-web, sst-mobile | **API:** `POST /client-errors/` y admin «Errores de clientes»<br>**Web:** `src/api/errores.ts` | 3 |
| 53 | TS25 | Limitación de tasa de peticiones | EP19 | sst-api | **API:** `DEFAULT_THROTTLE_RATES` en `config/settings.py` (429 con `Retry-After`) | 2 |
| 54 | TS28 | Despliegue automatizado al entorno de pruebas | EP10 | sst-api, sst-web | Pendiente: requiere la cuenta del entorno de pruebas; pasa al Sprint 4 | 5 |
| 55 | TS30 | Versionado del API | EP19 | sst-api | **API:** rutas bajo `/api/v1/` | 5 |

### Sprint 4 — Comité, evidencia, contratistas, notificaciones y seguridad

| Campo | Valor |
|---|---|
| Hito | Cuarto hito — TB2 · Release Review |
| Semanas del ciclo | 13 a 15 |
| Fechas | 16/11/2026 al 06/12/2026 |
| Elementos | 56 |
| Story Points | 239 |

| # | ID | Historia | Épica | Plataforma | Dónde encontrarlo | Story Points |
|---|---|---|---|---|---|---|
| 1 | US36 | Tasa de cumplimiento de inspecciones | EP08 | Android y Web | **Web:** Tablero → cumplimiento de inspecciones<br>**Android:** Pestaña «Tablero» → cumplimiento de inspecciones | 5 |
| 2 | US30 | Constitución del comité | EP07 | Web | **Web:** Comité de SST (`/comite`) → «Constituir comité» | 3 |
| 3 | US31 | Miembros y paridad | EP07 | Web | **Web:** Comité de SST → pestaña Miembros | 5 |
| 4 | US32 | Acta de reunión | EP07 | Web | **Web:** Comité de SST → pestaña Actas → «Nueva acta» | 5 |
| 5 | US33 | Control de quórum | EP07 | Android y Web | **Web:** Comité de SST → Actas: verificación de quórum<br>**Android:** «Más» → «Comité de SST» → Actas | 3 |
| 6 | US34 | Acuerdos con responsable y plazo | EP07 | Web | **Web:** Comité de SST → Actas → «Agregar acuerdo» | 3 |
| 7 | US58 | Advertencia de comité no paritario | EP07 | Web | **Web:** Comité de SST → Miembros: aviso de comité no paritario | 2 |
| 8 | US59 | Seguimiento del estado de los acuerdos | EP07 | Web | **Web:** Comité de SST → Acuerdos: estado y plazo | 2 |
| 9 | US60 | Consultar las actas desde el celular | EP07 | Android | **Android:** «Más» → «Comité de SST» → Actas | 3 |
| 10 | US37 | Exportación de evidencia | EP08 | Web | **Web:** Botón «Exportar» en reportes, IPERC, EPP, inspecciones y comité | 8 |
| 11 | US61 | MTTR por severidad | EP08 | Android y Web | **Web:** Tablero → MTTR desglosado por severidad<br>**Android:** Pestaña «Tablero» → MTTR por severidad | 3 |
| 12 | US62 | Exportar cada registro obligatorio | EP08 | Web | **Web:** Botón «Exportar» en cada módulo del panel | 3 |
| 13 | US63 | Resumen de hallazgos | EP08 | Android y Web | **Web:** Tablero → resumen de hallazgos por estado<br>**Android:** Pestaña «Tablero» → resumen de hallazgos | 3 |
| 14 | US65 | Identidad visual consistente | EP10 | Android y Web | **Web:** Transversal: misma identidad visual en todo el panel<br>**Android:** Transversal: misma identidad visual en toda la aplicación | 5 |
| 15 | US66 | Navegación siempre accesible | EP10 | Android y Web | **Web:** Barra lateral fija, visible en todas las pantallas<br>**Android:** Barra inferior fija, visible en todas las pantallas | 2 |
| 16 | US67 | Uso desde pantallas pequeñas | EP10 | Web | **Web:** Transversal: el panel se adapta a pantallas pequeñas | 5 |
| 17 | US68 | Errores comprensibles | EP10 | Android y Web | **Web:** Transversal: mensajes de error con la acción a seguir<br>**Android:** Transversal: mensajes de error con la acción a seguir | 3 |
| 18 | US93 | Registro de monitoreo de agentes | EP15 | Web | — | 5 |
| 19 | US94 | Alerta por exceder el límite permisible | EP15 | Web | — | 3 |
| 20 | US95 | Programa de monitoreo | EP15 | Web | — | 3 |
| 21 | US96 | Registro de empresa contratista | EP16 | Web | — | 5 |
| 22 | US97 | Documentación de seguridad de la contratista | EP16 | Web | — | 5 |
| 23 | US98 | Trabajadores de contratista reportando | EP16 | Android | — | 5 |
| 24 | US99 | Permiso de trabajo de alto riesgo | EP16 | Android y Web | — | 8 |
| 25 | US100 | Aviso de hallazgo crítico sin asignar | EP17 | Android y Web | — | 3 |
| 26 | US101 | Aviso de cierre al reportante | EP17 | Android | — | 2 |
| 27 | US102 | Aviso de asignación | EP17 | Android y Web | — | 2 |
| 28 | US103 | Resumen diario para el comité | EP17 | Web | — | 3 |
| 29 | US104 | Aviso de acuerdo del comité por vencer | EP17 | Android y Web | — | 2 |
| 30 | US105 | Preferencias de notificación | EP17 | Android y Web | — | 3 |
| 31 | US106 | Alta de empresa desde la landing | EP18 | Web | — | 8 |
| 32 | US107 | Datos y configuración de la empresa | EP18 | Web | — | 3 |
| 33 | US108 | Planes y suscripción | EP18 | Web | — | 5 |
| 34 | US109 | Exportación completa de mis datos | EP18 | Web | — | 5 |
| 35 | US110 | Respaldo y continuidad | EP18 | — | — | 5 |
| 36 | US113 | Registro de auditoría de accesos | EP19 | Web | — | 5 |
| 37 | US114 | Cierre de sesión remoto | EP19 | Web | — | 3 |
| 38 | US115 | Política de retención de evidencia | EP19 | — | — | 5 |
| 39 | US121 | Convocatoria y asistencia del comité | EP07 | Web | — | 3 |
| 40 | US122 | Elección de representantes de los trabajadores | EP07 | Web | — | 5 |
| 41 | US123 | Exportar el tablero a PDF | EP08 | Web | — | 5 |
| 42 | US124 | Comparar periodos | EP08 | Web | — | 3 |
| 43 | US127 | Interfaz accesible para lectores de pantalla | EP10 | Android y Web | — | 8 |
| 44 | US128 | Modo de alto contraste | EP10 | Android y Web | — | 3 |
| 45 | TS14 | APK publicado por el pipeline | — | sst-mobile | — | 3 |
| 46 | TS15 | Generación de evidencia en Excel | — | sst-api | — | 5 |
| 47 | TS16 | Informe compilable y con índice verificado | — | sst-report | — | 3 |
| 48 | TS17 | Servicio de notificaciones push | EP17 | sst-api, sst-mobile | — | 5 |
| 49 | TS18 | Tareas programadas en el servidor | EP17 | sst-api | — | 5 |
| 50 | TS20 | Registro de auditoría | EP19 | sst-api | — | 5 |
| 51 | TS26 | Pruebas de extremo a extremo de la web | EP10 | sst-web | — | 8 |
| 52 | TS27 | Pruebas instrumentadas del cliente móvil | EP10 | sst-mobile | — | 8 |
| 53 | TS29 | Cifrado de datos personales en reposo | EP19 | sst-api | — | 8 |
| 54 | TS32 | Accesibilidad verificada en el pipeline | EP10 | sst-web, sst-mobile | — | 3 |
| 55 | TS33 | Textos externalizados para traducción | EP18 | sst-web, sst-mobile | — | 5 |
| 56 | TS34 | Entorno reproducible con contenedores | EP10 | sst-api, sst-web | — | 3 |

### Totales del backlog

| Sprint | Alcance | Elementos | Story Points |
|---|---|---|---|
| Sprint 1 | El ciclo de vida del hallazgo | 15 | 60 |
| Sprint 2 | Captura en campo, accidentes y experimento A/B | 36 | 161 |
| Sprint 3 | Cuentas, registros obligatorios, capacitación y despliegue | 55 | 200 |
| Sprint 4 | Comité, evidencia, contratistas, notificaciones y seguridad | 56 | 239 |
| **Total** | | **162** | **660** |

Los cuatro sprints cubren la totalidad del backlog: no queda ningún elemento sin asignar.
Lo que no entre en un sprint tendría que salir del alcance del producto, y todo lo
especificado corresponde a una obligación de la Ley N° 29783 o de su Reglamento.

## 3.4. Impact Mapping

El mapa conecta la inversión de desarrollo con cambios observables en el trabajo de cada
actor. Los impactos siguientes son hipótesis de producto que requieren medición con usuarios.

```mermaid
flowchart LR
    G[Reducir tiempo de gestión del peligro] --> O[Operario]
    G --> S[Supervisor]
    G --> C[Comité]
    O --> O1[Reportar con menor esfuerzo]
    O1 --> D1[US06 formulario rápido]
    O1 --> D2[US07 y US08 cola y sincronización]
    S --> S1[Priorizar y cerrar con trazabilidad]
    S1 --> D3[US14 a US16 gestión del hallazgo]
    S1 --> D4[US35 métricas de resolución]
    C --> C1[Dar seguimiento a decisiones]
    C1 --> D5[US32 a US34 actas y acuerdos]
```

| Goal (¿Por qué?) | Actor (¿Quién?) | Impact (¿Cómo?) | Deliverable (¿Qué?) |
|---|---|---|---|
| **Reducir el tiempo entre la detección de un peligro y su corrección, evidenciando la gestión ante la autoridad** | Operario de campo | Reporta más seguido porque le cuesta poco | Formulario de tres pasos con foto (US06) |
| | | No pierde reportes por falta de señal | Cola local y sincronización automática (US07, US08) |
| | | Sostiene el hábito porque ve resultados | Consulta del estado de sus reportes (US13) |
| | Supervisor de SST | Se entera de inmediato y prioriza por severidad | Bandeja de hallazgos filtrable (US14) |
| | | Hace responsable a alguien con plazo | Asignación y cierre con acción correctiva (US15, US16) |
| | | Mide en lugar de suponer | Indicadores MTTR y cumplimiento (US35, US36) |
| | Comité de SST | Documenta sus decisiones y les da seguimiento | Actas con quórum y acuerdos (US32, US33, US34) |
| | | Mantiene viva la matriz IPERC | Entradas con origen en hallazgos reales (US20, US22) |
| | Empresa ante SUNAFIL | Demuestra gestión en lugar de solo documentación | Exportación de los registros obligatorios (US37) |

---

# Capítulo IV: Product Design

## 4.1. Style Guidelines

### 4.1.1. General Style Guidelines

**Marca.** El producto se llama **Resguardo**. El nombre se eligió porque reúne los dos sentidos
que definen al sistema: proteger y dejar constancia. Se escribe en versalitas en la barra lateral
y acompañado siempre del descriptor "Sistema de Gestión de Seguridad y Salud en el Trabajo".

**Principio rector.** La interfaz es institucional, no comercial. El usuario que la abre está
gestionando riesgos laborales y respondiendo ante una autoridad fiscalizadora; el producto debe
transmitir formalidad y precisión, no entusiasmo. De ahí tres reglas que atraviesan todo el
diseño:

1. **El color solo aparece cuando significa algo.** El azul es la institución; el gris, la
   estructura. Verde, ámbar y rojo se reservan para estados: cerrado, en proceso, vencido o
   crítico. No hay color decorativo.
2. **Sin gradientes, sin sombras de color y con esquinas de 4 píxeles.** Es lo que separa
   visualmente una herramienta corporativa de una aplicación de consumo.
3. **La densidad es una función, no un defecto.** El supervisor revisa decenas de hallazgos por
   sesión; las tablas son compactas a propósito.

**Paleta cromática**

| Token | Valor | Uso |
|---|---|---|
| `--navy-900` | `#0c1d33` | Títulos y textos de mayor jerarquía |
| `--navy-800` | `#12304f` | Barra lateral, fondo de la pantalla de acceso |
| `--navy-700` | `#1b4570` | Acciones primarias, filetes superiores de tarjetas |
| `--navy-600` | `#24578a` | Estados hover, enlaces |
| `--blue-500` | `#2f6db0` | Indicador de la opción de menú activa |
| `--blue-100` | `#e7eff7` | Realce de fila de tabla, halo de foco |
| `--blue-050` | `#f2f6fa` | Filas alternadas de tabla |
| `--gray-900` | `#1c2530` | Texto base |
| `--gray-500` | `#5e6a78` | Texto secundario |
| `--gray-200` | `#dce1e7` | Bordes |
| `--gray-100` | `#eaeef2` | Cabeceras de tabla, separadores |
| `--gray-050` | `#f4f6f8` | Fondo de trabajo |
| `--ok-700` | `#1f6b47` | Estado cerrado / conforme |
| `--warn-700` | `#8a6100` | Estado en proceso |
| `--danger-700` | `#a02a2a` | Vencido, crítico, acciones destructivas |

**Tipografía**

| Rol | Familia | Justificación |
|---|---|---|
| Títulos y cifras de indicadores | Serif del sistema (`ui-serif`, Georgia, Palatino) | Aporta el peso de documento formal, sin cargar una fuente externa que retrase la carga en conexiones lentas |
| Texto de interfaz | Sans del sistema (Segoe UI, system-ui) | Legibilidad en pantalla y cero descarga adicional |
| Etiquetas y cabeceras de tabla | Sans en versalitas, 11 px, `letter-spacing` 0.06em | Jerarquía sin recurrir al color |

**Espaciado e iconografía.** Radio de esquina uniforme de 4 px; bordes de 1 px; separación base
de 8 px con múltiplos de 4. No se usan emojis ni iconos decorativos en la web; en la aplicación
móvil los iconos provienen de Material Icons, limitados a la navegación inferior.

**Tono de voz.** Español peruano formal pero directo. Se prefiere el vocabulario del dominio
("hallazgo", "acción correctiva", "quórum") sobre el vocabulario genérico de software
("ítem", "elemento"). Los mensajes de error explican qué hacer, no solo qué falló.

<!-- IMAGEN REQUERIDA: captura de la paleta y la tipografía aplicadas, o tabla de color
     exportada desde Figma, en assets/img/style-guide-paleta.png -->

### 4.1.2. Web Style Guidelines

| Elemento | Definición |
|---|---|
| Estructura | Barra lateral fija de 236 px, barra superior de 52 px con razón social y fecha, contenido con ancho máximo de 1320 px y pie de página con la referencia normativa |
| Navegación | Vertical en la barra lateral, filtrada por rol; la opción activa se marca con filete azul a la izquierda |
| Tablas | Cabecera gris en versalitas, filas alternadas, realce al pasar el cursor, desbordamiento horizontal contenido en el propio bloque |
| Indicadores | Tarjeta con filete superior azul, etiqueta en versalitas y cifra en serif de 32 px; el filete se vuelve rojo cuando el valor exige atención |
| Formularios | Etiqueta en versalitas sobre el control, rejilla que se adapta de una a varias columnas, controles de elección con estilo propio (la casilla se llena de azul marino con el check en blanco) |
| Modales | Superficie blanca con filete superior azul sobre fondo azul marino translúcido |
| Estados | Píldoras rectangulares de 2 px de radio, con fondo y borde del color del estado |
| Puntos de quiebre | 980 px: la barra lateral pasa a barra horizontal superior; 720 px: las rejillas colapsan a una columna |

### 4.1.3. Mobile Style Guidelines

| Elemento | Definición |
|---|---|
| Sistema de diseño | Material 3 (Jetpack Compose), con esquema de color propio derivado de la paleta institucional |
| Navegación | Barra inferior de cuatro destinos, distinta según rol, más una pantalla "Más" que agrupa el resto |
| Objetivos táctiles | Mínimo 48 dp; en el formulario rápido, tarjetas de selección de ancho completo y 56 dp de alto en las acciones principales |
| Tipografía | Escala tipográfica de Material 3, sin fuentes externas |
| Retroalimentación | Confirmación inmediata al guardar un reporte, con indicador visible de cuántos quedan pendientes de envío |
| Modo sin conexión | Estado explícito en la lista: "Enviado" o "Pendiente", nunca un error silencioso |

#### 4.1.3.1. iOS Mobile Style Guidelines

Fuera del alcance del proyecto. La decisión se sustenta en el segmento objetivo: el operario de
campo peruano usa mayoritariamente dispositivos Android de gama media o baja, y desarrollar
para iOS habría consumido la mitad del presupuesto de desarrollo del ciclo sin atender a ese
usuario. Se documenta como decisión consciente y no como omisión.

<!-- COMPLETAR: respaldar la afirmación sobre distribución de sistemas operativos con una
     fuente citable (OSIPTEL, StatCounter Perú o similar). -->

#### 4.1.3.2. Android Mobile Style Guidelines

| Elemento | Definición |
|---|---|
| Color primario | Azul marino institucional, consistente con la web |
| Modo oscuro | Soportado mediante el esquema oscuro de Material 3 |
| Icono de aplicación | Icono adaptativo con triángulo de advertencia, símbolo universal de peligro en SST |
| Componentes | `Card`, `FilterChip`, `NavigationBar`, `AlertDialog` y `Checkbox` de Material 3, sin componentes personalizados innecesarios |
| Permisos | Cámara y ubicación se solicitan en el momento de uso, no al abrir la aplicación |

## 4.2. Information Architecture

### 4.2.1. Organization Systems

La información se organiza por **proceso del sistema de gestión**, no por tipo de dato: el
usuario piensa en "reportar", "inspeccionar" o "revisar la matriz", no en "entidades". Dentro de
cada proceso, el orden es cronológico descendente para lo operativo (los hallazgos más recientes
primero) y por severidad cuando la prioridad manda.

| Esquema | Aplicación |
|---|---|
| Secuencial | Formulario rápido de reporte: tres pasos con avance explícito |
| Cronológico | Bandeja de hallazgos, bitácora, actas del comité |
| Por tópico | Menú principal: reportes, IPERC, inspecciones, EPP, comité |
| Por audiencia | El menú se filtra por rol: en la web el operario ve seis opciones y el supervisor nueve; en el móvil, cuatro destinos en la barra inferior más una pantalla "Más" |

### 4.2.2. Labeling Systems

Las etiquetas usan el vocabulario del dominio definido en el Ubiquitous Language, no traducciones
literales del inglés técnico.

| En la interfaz | En el modelo | Por qué esa etiqueta |
|---|---|---|
| Reportar | `Report.create` | Verbo de la acción del operario, no "nuevo registro" |
| Hallazgo | `Report` gestionado | Es el término que usa el profesional de SST |
| Matriz IPERC | `IpercMatrix` | Nombre normativo, reconocible sin explicación |
| Equipos de protección | `EppItem` / `EppDelivery` | Se evita la sigla en el menú y se usa en el detalle |
| Comité de SST | `Committee` | Nombre normativo |
| Acta N° | `Meeting.number` | Formato documental esperado por el auditor |
| Cerrar hallazgo | `Report.close` | Acción con consecuencia explícita |

### 4.2.3. SEO Tags and Meta Tags

Aplican a la landing page y a la pantalla de acceso de la aplicación web; el interior del panel
no se indexa por requerir autenticación.

| Etiqueta | Contenido |
|---|---|
| `<title>` | Resguardo — Sistema de Gestión de SST |
| `<meta name="description">` | Resguardo — Sistema de Gestión de Seguridad y Salud en el Trabajo (Ley N° 29783) |
| `<html lang>` | `es-PE` |
| `<meta name="viewport">` | `width=device-width, initial-scale=1.0` |
| Open Graph | <!-- COMPLETAR en la landing page, que vive en su propio repositorio: og:title, og:description, og:image, og:url -->

Las etiquetas `title`, `description`, `lang` y `viewport` están declaradas en el `index.html` de `sst-web`. Las de Open Graph y Twitter Card corresponden a la landing page y se declararán en su repositorio.

### 4.2.4. Searching Systems

El sistema no ofrece un buscador global. La búsqueda es **contextual y por filtros**, porque el
usuario no busca texto libre sino subconjuntos: los hallazgos abiertos de un área, las
inspecciones vencidas, las entregas de EPP de un trabajador.

| Pantalla | Mecanismo |
|---|---|
| Bandeja de hallazgos | Filtros por estado, tipo y área; ordenamiento por fecha y severidad |
| API | Filtros por campo, búsqueda textual en descripción y nota de cierre, y ordenamiento, provistos por el backend |
| Matriz IPERC | Búsqueda por peligro, riesgo y puesto |

### 4.2.5. Navigation Systems

La navegación responde a una sola pregunta: **qué puede hacer este rol, aquí y ahora**. No hay un
menú universal que luego deshabilite opciones; cada rol recibe únicamente los destinos que le
corresponden, y esa filtración ocurre en el mismo lugar en las dos plataformas.

#### Niveles de navegación

| Nivel | Web | Android | Propósito |
|---|---|---|---|
| **Global** | Barra lateral fija de 236 px, siempre visible | Barra inferior de cuatro destinos más una pantalla "Más" | Moverse entre procesos del sistema de gestión |
| **Local** | Acciones dentro de la pantalla: *Asignar*, *Cerrar*, *Nueva versión*, *Registrar entrega* | Las mismas acciones, como botones de ancho completo | Actuar sobre el registro que se está viendo |
| **Contextual** | Filtros de la bandeja (estado, tipo, área) y selector de versión de la matriz | Filtros equivalentes en chips | Reducir un listado sin cambiar de pantalla |
| **De retorno** | El título del detalle enlaza a su listado; el logotipo lleva al inicio del rol | Botón de retroceso del sistema y de la barra superior | Volver sin perder el contexto |

No hay migas de pan (*breadcrumbs*): la jerarquía tiene como máximo dos niveles —listado y
detalle—, y un rastro de migas de dos escalones ocupa espacio sin aportar orientación.

#### Destinos por rol y plataforma

La tabla siguiente es la verificación de la paridad exigida al proyecto. Cada fila es un destino
real del código: la barra lateral de la web se arma desde una lista con marca `managerOnly`, y la
barra inferior del móvil desde dos listas de pestañas, una por rol.

| Destino | Ruta web | Operario (web) | Operario (móvil) | Supervisor y comité (web) | Supervisor y comité (móvil) |
|---|---|---|---|---|---|
| Tablero de indicadores | `/` | — | — | Barra lateral | Barra inferior |
| Reportar un hallazgo | `/reportes/nuevo` | Barra lateral | Barra inferior | Barra lateral | Menú "Más" |
| Reportes | `/reportes` | Barra lateral | Barra inferior | Barra lateral | Barra inferior |
| Detalle del hallazgo | `/reportes/:id` | Desde el listado | Desde el listado | Desde el listado | Desde el listado |
| Matriz IPERC | `/iperc` | Barra lateral | Menú "Más" | Barra lateral | Menú "Más" |
| Inspecciones | `/inspecciones` | Barra lateral | Menú "Más" | Barra lateral | Barra inferior |
| Equipos de protección | `/epp` | Barra lateral | Barra inferior ("Mis EPP") | Barra lateral | Menú "Más" |
| Comité de SST | `/comite` | Barra lateral | Menú "Más" | Barra lateral | Menú "Más" |
| Reportes guardados en el equipo | — | — | Menú "Más" | — | Menú "Más" |
| Experimento A/B | `/experimento` | — | — | Barra lateral | — |
| Usuarios y áreas | `/usuarios` | — | — | Barra lateral | — |

Tres lecturas de esa tabla:

1. **Para el operario la paridad es completa.** Los seis destinos que ve en la web son los
   mismos que alcanza en el móvil. Cambia dónde está cada uno: lo que hace todos los días
   —reportar, ver sus reportes, ver sus EPP— ocupa la barra inferior, y lo que consulta de vez en
   cuando queda un toque más adentro, en "Más". Priorizar por frecuencia de uso es el criterio
   de una barra de cuatro destinos; ocultar capacidades no lo es.
2. **Para el supervisor hay dos destinos solo en la web**, *Usuarios y áreas* y *Experimento A/B*.
   No es un pendiente: son las historias US04, US05, US41 y US40, especificadas como web desde el
   Capítulo III. Dar de alta usuarios, definir áreas y leer los resultados de un experimento son
   tareas de escritorio, con formularios largos y tablas comparativas; nadie las hace con una mano
   mientras sostiene un casco con la otra. La regla de paridad aplica a las capacidades de campo
   y de gestión del hallazgo, y estas dos quedan documentadas como excepción razonada.
3. **Un destino existe solo en el móvil**, *Reportes guardados en el equipo*, porque solo el móvil
   tiene una cola local: es la lista de lo que se capturó sin señal y aún no se ha sincronizado.
   En la web no tendría contenido que mostrar.

#### Reglas de comportamiento

| Regla | Comportamiento | Por qué |
|---|---|---|
| Destino inicial según rol | El operario entra a *Reportar*; el supervisor y el comité, al *Tablero* | La primera pantalla debe ser la tarea más probable de ese rol, no una bienvenida |
| Ruta no autorizada | Un operario que escriba `/usuarios` es redirigido a sus reportes | Un 403 en pantalla no le sirve de nada a quien no puede estar ahí |
| Ruta inexistente | Cualquier otra ruta redirige al inicio del rol | Evita pantallas en blanco por un enlace viejo o un error de tipeo |
| Sesión no iniciada | El acceso a una ruta privada lleva a la pantalla de acceso, no a un error | Quien llega por un enlace sin sesión debe poder iniciarla y continuar |
| Opción activa | Filete azul a la izquierda en la web; destino resaltado en la barra inferior del móvil | Ubicación permanente sin recurrir a migas de pan |
| Estado al volver | El móvil conserva el estado de cada pestaña al cambiar entre ellas | Volver a una lista y encontrarla al inicio obliga a repetir el trabajo de búsqueda |
| Cierre de sesión | Siempre en el pie de la barra lateral y en la pantalla "Más" | Una acción con consecuencia se coloca lejos de la navegación frecuente |

#### Mapa de navegación

```mermaid
flowchart LR
    Acceso[Acceso] --> Rol{Rol del usuario}
    Acceso --> Registro[Registro]
    Registro --> Rol

    Rol -->|Operario| Reportar[Reportar]
    Rol -->|Supervisor / Comité| Tablero[Tablero]

    Reportar --> MisReportes[Mis reportes]
    Reportar --> MisEPP[Mis EPP]
    Reportar --> MasOp["Más: IPERC · Comité · Inspecciones · Guardados en el equipo"]
    MisReportes --> Detalle[Detalle del hallazgo]

    Tablero --> Hallazgos[Reportes]
    Tablero --> Inspecciones[Inspecciones]
    Tablero --> MasSup["Más: IPERC · Comité · EPP · Reportar · Guardados en el equipo"]
    Tablero --> SoloWeb["Solo web: Usuarios y áreas · Experimento A/B"]
    Hallazgos --> Detalle
    Detalle --> Asignar[Asignar responsable]
    Detalle --> Cerrar[Cerrar con acción correctiva]
```

El diagrama vale para las dos plataformas: lo que cambia es el mecanismo —barra lateral en la web,
barra inferior más pantalla "Más" en el móvil—, no el conjunto de destinos ni el camino entre
ellos. Un supervisor que aprendió a moverse en la web no tiene que volver a aprender nada al
abrir el celular.

## 4.3. Landing Page UI Design

La página pública **no forma parte de la aplicación web**. Se diseña para vivir en un repositorio
propio, separado del panel de gestión, que aún no se ha creado (ver 5.2.2). La separación responde
a dos razones que conviene declarar:

| Razón | Consecuencia |
|---|---|
| Audiencias distintas | La landing se dirige a quien todavía no es cliente; el panel, a quien ya lo es y trabaja en él todos los días. Son dos productos con métricas y ritmos de cambio diferentes |
| Despliegue independiente | Un cambio de texto comercial no debería obligar a reconstruir y volver a desplegar la aplicación de gestión, ni arrastrar su código al navegador de un visitante |

Comparte, eso sí, la identidad visual definida en 4.1: los mismos tokens de color, la misma
tipografía y el mismo tono institucional, de modo que quien pase de la página al acceso no sienta
que entró a otro producto.

### 4.3.1. Landing Page Wireframe

Estructura prevista de arriba hacia abajo, con la intención de cada bloque:

| # | Bloque | Contenido | Qué debe lograr |
|---|---|---|---|
| 1 | Barra de navegación | Logotipo, anclas a las secciones y botón *Ingresar* | Que el usuario que ya es cliente llegue al acceso en un clic, sin leer nada |
| 2 | Encabezado | Referencia normativa, titular, propuesta de valor y dos llamadas a la acción | Decir en una frase qué resuelve y para quién |
| 3 | Recorrido del hallazgo | Los cinco pasos: se detecta, se registra, se asigna, se cierra, se documenta | Mostrar el producto como un proceso completo, no como una lista de pantallas |
| 4 | El problema | Tres bloques: el reporte no llega, el peligro sigue ahí, no hay cómo demostrarlo | Que el visitante se reconozca antes de que se le ofrezca nada |
| 5 | El sistema | Reporte en campo, seguimiento, evidencia, IPERC, EPP e inspecciones, comité | Responder qué hace, con el vocabulario del dominio |
| 6 | Cumplimiento | Tabla obligación → base normativa → dónde queda registrado | Convertir la promesa en trazabilidad verificable |
| 7 | Planes | Tres niveles según número de trabajadores | Que el visitante se ubique sin pedir una cotización |
| 8 | Contacto | Vía de contacto y solicitud de demostración | Cerrar con una acción concreta |
| 9 | Pie | Referencia a la Ley N° 29783 y su Reglamento | Reforzar el encuadre institucional |

**Restricciones autoimpuestas al contenido**

| Restricción | Razón |
|---|---|
| Solo se anuncian capacidades ya construidas | Ninguna historia cuyo sprint todavía no haya cerrado puede aparecer en la página: publicitar lo que no existe es la forma más rápida de perder al primer cliente |
| Sin precios publicados en los planes | El precio depende del número de trabajadores y del acompañamiento; una cifra inventada es peor que ninguna |
| Sin formulario que no envíe a ningún servidor | Un formulario que no llega a nadie es una promesa falsa; mientras no haya backend de contacto, se usa una vía de contacto directa |
| La cifra del MTPE solo se publica con su fuente | Mismo criterio que el Capítulo I: antes que un número sin respaldo, ninguno |
| La tabla de cumplimiento cita el artículo | Un responsable de SST evalúa el producto por su cobertura normativa, no por adjetivos |

<!-- IMAGEN REQUERIDA: wireframe de la landing page en assets/img/landing-wireframe.png.
     Puede dibujarse en Figma sobre la estructura de nueve bloques de la tabla anterior. -->

### 4.3.2. Landing Page Mock-up

<!-- IMAGEN REQUERIDA: mock-up o capturas de la landing page en
     assets/img/landing-mockup-*.png, una vez construida en su repositorio. -->

**Aplicación de la guía de estilo.** La página debe reutilizar los tokens definidos en 4.1 sin
introducir colores nuevos: azul marino para la marca, las acciones y el bloque de contacto; gris
para estructura y texto secundario; blanco para las superficies. El titular y los nombres de los
planes, en la serif del sistema, igual que los títulos del panel.

## 4.4. Mobile Applications UX/UI Design

### 4.4.1. Mobile Applications Wireframes

<!-- IMAGEN REQUERIDA: wireframes de las pantallas móviles en
     assets/img/mobile-wireframes.png. Pantallas: acceso, registro, formulario rápido
     (3 pasos), formulario largo, lista de reportes, detalle del hallazgo, IPERC, mis EPP,
     inspecciones, tablero. -->

### 4.4.2. Mobile Applications Wireflow Diagrams

```mermaid
flowchart TD
    A[Acceso] -->|credenciales válidas| B{Rol}
    A -->|crear cuenta| A2[Registro por RUC] --> B
    B -->|Operario| C[Reportar]
    B -->|Supervisor| D[Tablero]

    C --> C1[Paso 1: ¿qué viste?]
    C1 --> C2[Paso 2: categoría]
    C2 --> C3[Paso 3: foto, severidad]
    C3 --> C4[Guardar local]
    C4 --> C5{¿Hay señal?}
    C5 -->|Sí| C6[Sincroniza al API]
    C5 -->|No| C7[Queda pendiente y reintenta]
    C6 --> E[Mis reportes]
    C7 --> E

    D --> F[Reportes del servidor]
    F --> G[Detalle del hallazgo]
    G -->|Supervisor| H[Asignar responsable]
    G -->|Supervisor| I[Cerrar con acción correctiva]
```

### 4.4.3. Mobile Applications Mock-ups

<!-- IMAGEN REQUERIDA: capturas reales de la aplicación Android en ejecución en
     assets/img/mobile-mockup-*.png -->

### 4.4.4. Mobile Applications User Flow Diagrams

```mermaid
flowchart LR
    subgraph Operario
    O1[Ve un peligro] --> O2[Abre Resguardo]
    O2 --> O3[Reportar]
    O3 --> O4[3 toques + foto]
    O4 --> O5[Confirmación inmediata]
    O5 --> O6[Consulta el estado después]
    end
    subgraph Supervisor
    S1[Recibe el hallazgo] --> S2[Prioriza por severidad]
    S2 --> S3[Asigna responsable]
    S3 --> S4[Verifica y cierra]
    end
    O5 -.sincronización.-> S1
    S4 -.visible para.-> O6
```

## 4.5. Mobile Applications Prototyping

### 4.5.1. Android Mobile Applications Prototyping

<!-- COMPLETAR: enlace al prototipo navegable en Figma. Si el prototipo se sustituye por la
     aplicación real compilada, dejarlo indicado y enlazar el APK de depuración generado por
     el pipeline. -->

### 4.5.2. iOS Mobile Applications Prototyping

Fuera del alcance, conforme a lo justificado en 4.1.3.1.

## 4.6. Web Applications UX/UI Design

### 4.6.1. Web Applications Wireframes

<!-- IMAGEN REQUERIDA: wireframes del panel web en assets/img/web-wireframes.png.
     Pantallas: acceso, registro, tablero, bandeja de hallazgos, detalle, matriz IPERC,
     inspecciones, EPP, comité, usuarios, experimento. -->

### 4.6.2. Web Applications Wireflow Diagrams

```mermaid
flowchart TD
    L[Acceso] --> R{Rol}
    R -->|Operario| RE[Reportes propios]
    R -->|Supervisor / Comité| T[Tablero]
    T --> B[Bandeja de hallazgos]
    B --> D[Detalle]
    D --> AS[Asignar]
    D --> CI[Cerrar]
    T --> IP[Matriz IPERC]
    IP --> IPE[Agregar o editar peligro]
    T --> IN[Inspecciones]
    IN --> INP[Nuevo programa]
    IN --> INE[Realizar con checklist]
    T --> EP[EPP]
    EP --> EPE[Registrar entrega]
    T --> CO[Comité]
    CO --> AC[Nueva acta]
    AC --> AG[Agregar acuerdo]
    T --> EX[Experimento A/B]
    T --> US[Usuarios y áreas]
```

### 4.6.3. Web Applications Mock-ups

Las pantallas implementadas reemplazan al mock-up estático: se muestran tal como se ven en ejecución, con los datos de demostración de `seed_demo`.

<p align="center"><img src="assets/img/evidencia-web-tablero.png" alt="Tablero de SST" width="900"></p>

*Figura. Tablero de SST: indicadores de gestión con su estado y MTTR por severidad en gráfico y tabla.*

<p align="center"><img src="assets/img/evidencia-web-reportes.png" alt="Bandeja de reportes" width="900"></p>

*Figura. Bandeja de reportes con filtros por estado, tipo, severidad y área.*

<p align="center"><img src="assets/img/evidencia-web-detalle.png" alt="Detalle del reporte" width="900"></p>

*Figura. Detalle de un hallazgo con su bitácora.*

### 4.6.4. Web Applications User Flow Diagrams

```mermaid
flowchart LR
    A[Supervisor inicia sesión] --> B[Revisa el tablero]
    B --> C{¿Hay críticos abiertos?}
    C -->|Sí| D[Abre el hallazgo crítico]
    C -->|No| E[Revisa inspecciones vencidas]
    D --> F[Asigna responsable]
    F --> G[Se corrige en campo]
    G --> H[Cierra con acción correctiva]
    H --> I[El MTTR se recalcula]
    E --> J[Programa la siguiente inspección]
    I --> K[Exporta evidencia para SUNAFIL]
    J --> K
```

## 4.7. Web Applications Prototyping

<!-- COMPLETAR: enlace al prototipo navegable en Figma, o indicación de que el prototipo se
     sustituye por la aplicación web desplegada, con su URL. -->

## 4.8. Domain-Driven Software Architecture

La arquitectura sigue el enfoque C4. El sistema se organiza en **bounded contexts** que
corresponden a los procesos del sistema de gestión: identidad y organización, reportes,
IPERC, EPP, inspecciones, comité y experimentación.

### 4.8.1. Software Architecture Context Diagram

```mermaid
flowchart TB
    Operario([Operario de campo<br/>Trabajador que detecta peligros])
    Supervisor([Supervisor / Comité de SST<br/>Gestiona el SGSST])
    Sunafil([SUNAFIL<br/>Autoridad fiscalizadora])

    Resguardo[Resguardo<br/>Sistema de Gestión de SST]

    Operario -->|Reporta actos y condiciones inseguras<br/>desde su celular| Resguardo
    Supervisor -->|Gestiona hallazgos, IPERC, EPP,<br/>inspecciones y comité| Resguardo
    Resguardo -->|Evidencia documental exportada| Supervisor
    Supervisor -->|Presenta el expediente| Sunafil
```

### 4.8.2. Software Architecture Container Diagrams

```mermaid
flowchart TB
    Operario([Operario])
    Supervisor([Supervisor / Comité])

    subgraph Resguardo
        Movil[Aplicación móvil<br/>Android nativo · Kotlin + Jetpack Compose]
        Web[Aplicación web<br/>React + TypeScript + Vite]
        API[API REST<br/>Django + Django REST Framework]
        BD[(Base de datos<br/>PostgreSQL)]
        Archivos[(Almacenamiento de fotos<br/>sistema de archivos / objeto)]
        Local[(Cola local<br/>Room en el dispositivo)]
    end

    Operario -->|HTTPS| Movil
    Supervisor -->|HTTPS| Web
    Movil -->|JSON / JWT| API
    Web -->|JSON / JWT| API
    Movil --> Local
    Local -->|Sincronización diferida| API
    API --> BD
    API --> Archivos
```

**Decisión de arquitectura.** Ambos clientes consumen exactamente el mismo API. Esto no es un
detalle de implementación: es lo que garantiza la paridad funcional exigida, porque no existen
dos implementaciones de la misma regla de negocio que puedan divergir. La lógica —qué puede
hacer cada rol, cómo se calcula el nivel de riesgo, cuándo se considera cerrado un hallazgo—
vive una sola vez, en el backend.

### 4.8.3. Software Architecture Components Diagrams

```mermaid
flowchart TB
    subgraph API[API REST · Django REST Framework]
        Auth[accounts<br/>Empresa, Área, Usuario, Roles<br/>Registro y JWT]
        Reports[reports<br/>Reporte, Categoría, Bitácora<br/>Idempotencia por client_uuid]
        Iperc[iperc<br/>Matriz versionada y entradas<br/>Cálculo del nivel de riesgo]
        Epp[epp<br/>Catálogo y entregas<br/>Vencimiento por vida útil]
        Insp[inspections<br/>Programas y ocurrencias<br/>Tasa de cumplimiento]
        Comite[committee<br/>Comité, miembros, actas<br/>Quórum y acuerdos]
        Exp[experiments<br/>Asignación determinística<br/>Resultados del A/B]
        Exports[exports<br/>Generación de evidencia .xlsx]
    end

    Reports --> Auth
    Iperc --> Auth
    Iperc -.origen del peligro.-> Reports
    Epp --> Auth
    Insp --> Auth
    Comite --> Auth
    Comite -.acuerdo sobre hallazgo.-> Reports
    Exp -.variante del reporte.-> Reports
    Exports --> Reports
    Exports --> Iperc
    Exports --> Epp
    Exports --> Insp
    Exports --> Comite
```

## 4.9. Software Object-Oriented Design

### 4.9.1. Class Diagrams

```mermaid
classDiagram
    class Company {
        +String name
        +String ruc
        +int worker_count
        +requires_committee() bool
    }
    class Area {
        +String name
        +bool is_active
    }
    class User {
        +String username
        +Role role
        +String dni
        +can_manage() bool
    }
    class Report {
        +UUID client_uuid
        +ReportKind kind
        +Severity severity
        +ReportStatus status
        +DateTime occurred_at
        +DateTime closed_at
        +String form_variant
        +resolution_hours() float
        +close(note)
    }
    class ReportAction {
        +String note
        +DateTime created_at
    }
    class Category {
        +String name
        +ReportKind kind
    }
    class IpercMatrix {
        +int version
        +MatrixStatus status
    }
    class IpercEntry {
        +String job_position
        +String hazard
        +int probability
        +int consequence
        +risk_score() int
        +risk_level() String
    }
    class EppItem {
        +String name
        +int lifespan_days
    }
    class EppDelivery {
        +DateTime delivered_at
        +Date expires_at
        +bool acknowledged
        +is_expired() bool
    }
    class InspectionSchedule {
        +String title
        +Frequency frequency
        +List checklist
        +generate_next()
    }
    class Inspection {
        +Date due_date
        +InspectionStatus status
        +is_overdue() bool
    }
    class Committee {
        +Date period_start
        +quorum_required() int
        +is_paritario() bool
    }
    class Meeting {
        +int number
        +Date date
        +quorum_reached() bool
    }
    class Agreement {
        +String description
        +AgreementStatus status
    }
    class Experiment {
        +String key
        +List variants
        +variant_for(user_id) String
    }

    Company "1" o-- "*" Area
    Company "1" o-- "*" User
    Company "1" o-- "*" Report
    User "1" --> "*" Report : reporta
    User "0..1" --> "*" Report : responsable
    Report "1" o-- "*" ReportAction
    Category "0..1" <-- "*" Report
    Area "0..1" <-- "*" Report
    Company "1" o-- "*" IpercMatrix
    IpercMatrix "1" o-- "*" IpercEntry
    IpercEntry "0..1" --> "1" Report : origen
    Company "1" o-- "*" EppItem
    EppItem "1" o-- "*" EppDelivery
    User "1" --> "*" EppDelivery : recibe
    Company "1" o-- "*" InspectionSchedule
    InspectionSchedule "1" o-- "*" Inspection
    Company "1" -- "0..1" Committee
    Committee "1" o-- "*" Meeting
    Meeting "1" o-- "*" Agreement
    Agreement "0..1" --> "1" Report : referido
    Experiment "1" o-- "*" Report : variante
```

### 4.9.2. Class Dictionary

| Clase | Responsabilidad | Atributos y métodos destacados |
|---|---|---|
| `Company` | Empresa obligada por la Ley N° 29783. Raíz de agregado de todo el sistema: nada existe fuera de una empresa. | `ruc` único; `requires_committee()` devuelve verdadero desde 20 trabajadores, umbral que la ley fija para exigir comité paritario |
| `Area` | Área, sede o frente de trabajo donde se ubican los peligros. | Único por nombre dentro de la empresa |
| `User` | Usuario del sistema. El rol determina qué puede hacer, en web y en móvil por igual. | `role` en {OPERARIO, SUPERVISOR, COMITE, ADMIN}; `can_manage()` centraliza la regla de quién puede asignar y cerrar |
| `Category` | Categoría de peligro configurable por empresa, asociada al tipo de hallazgo. | `kind` restringe qué categorías aplican a actos y cuáles a condiciones |
| `Report` | Reporte de un acto o condición insegura. Entidad central del sistema. | `client_uuid` habilita la sincronización sin duplicados; `occurred_at` separa la fecha del hecho de la de recepción; `resolution_hours()` es el insumo del MTTR |
| `ReportAction` | Entrada de la bitácora del hallazgo. | Registra autor, nota, estado resultante y fecha; es la evidencia de trazabilidad |
| `IpercMatrix` | Versión de la matriz IPERC. | `version` correlativa por empresa; `status` en {BORRADOR, VIGENTE, HISTORICA} |
| `IpercEntry` | Fila de la matriz: peligro de un puesto y sus controles. | `risk_score()` = probabilidad × consecuencia; `risk_level()` traduce el puntaje a la escala normativa; `source_report` documenta el origen en campo |
| `EppItem` | EPP del catálogo de la empresa. | `lifespan_days` determina el vencimiento de cada entrega |
| `EppDelivery` | Entrega de un EPP a un trabajador. Registro obligatorio. | Calcula `expires_at` al guardar; `acknowledged` guarda la conformidad del trabajador |
| `InspectionSchedule` | Programa de inspecciones: qué, cada cuánto y quién. | `checklist` en JSON; `generate_next()` crea la siguiente ocurrencia según la frecuencia |
| `Inspection` | Ocurrencia concreta de una inspección programada. | `is_overdue()` marca el incumplimiento cuando pasó la fecha sin ejecución |
| `Committee` | Comité de SST de la empresa, o supervisor único si tiene menos de 20 trabajadores. | `quorum_required()` = mitad más uno de los titulares; `is_paritario()` verifica la igualdad de representaciones |
| `Meeting` | Acta de reunión del comité. | `number` correlativo asignado por el servidor; `quorum_reached()` determina la validez del acta |
| `Agreement` | Acuerdo adoptado en una reunión, con responsable y plazo. | Puede referenciar el hallazgo o la entrada IPERC que lo originó |
| `Experiment` / `Assignment` | Experimento A/B y la asignación de cada usuario. | `variant_for()` usa un hash estable de clave + identificador de usuario, de modo que la asignación es reproducible y calculable sin conexión |

## 4.10. Database Design

### 4.10.1. Relational/Non-Relational Database Diagram

Base de datos relacional **PostgreSQL** en despliegue y SQLite en desarrollo, con el mismo
esquema: no se usa ninguna característica propietaria de PostgreSQL más allá del tipo JSON, que
SQLite emula. El esquema no se escribe a mano; lo generan las migraciones de Django a partir de
los modelos, de modo que el diagrama siguiente es un reflejo del código y no un documento
paralelo que pueda desactualizarse.

Son **quince tablas**, más la tabla intermedia de asistencia a las reuniones del comité.

```mermaid
erDiagram
    COMPANY ||--o{ AREA : "define"
    COMPANY ||--o{ USER : "emplea"
    COMPANY ||--o{ CATEGORY : "configura"
    COMPANY ||--o{ REPORT : "registra"
    COMPANY ||--o{ IPERC_MATRIX : "versiona"
    COMPANY ||--o{ EPP_ITEM : "cataloga"
    COMPANY ||--o{ INSPECTION_SCHEDULE : "programa"
    COMPANY ||--|| COMMITTEE : "constituye"

    AREA ||--o{ USER : "ubica"
    AREA ||--o{ REPORT : "ubica"
    AREA ||--o{ IPERC_ENTRY : "ubica"
    AREA ||--o{ INSPECTION_SCHEDULE : "ubica"

    USER ||--o{ REPORT : "reporta"
    USER ||--o{ REPORT : "es responsable de"
    USER ||--o{ REPORT_ACTION : "escribe"
    USER ||--o{ EPP_DELIVERY : "recibe"
    USER ||--o{ EPP_DELIVERY : "entrega"
    USER ||--o{ INSPECTION : "ejecuta"
    USER ||--o{ INSPECTION_SCHEDULE : "es responsable de"
    USER ||--o{ IPERC_MATRIX : "aprueba"
    USER ||--o{ IPERC_ENTRY : "es responsable de"
    USER ||--o{ COMMITTEE_MEMBER : "integra"
    USER ||--o{ AGREEMENT : "asume"
    USER ||--o{ ASSIGNMENT : "es asignado en"

    CATEGORY ||--o{ REPORT : "clasifica"
    REPORT ||--o{ REPORT_ACTION : "acumula"
    REPORT ||--o{ IPERC_ENTRY : "origina"
    REPORT ||--o{ AGREEMENT : "motiva"

    IPERC_MATRIX ||--o{ IPERC_ENTRY : "contiene"
    IPERC_ENTRY ||--o{ AGREEMENT : "motiva"

    EPP_ITEM ||--o{ EPP_DELIVERY : "se entrega en"

    INSPECTION_SCHEDULE ||--o{ INSPECTION : "genera"

    COMMITTEE ||--o{ COMMITTEE_MEMBER : "se compone de"
    COMMITTEE ||--o{ MEETING : "celebra"
    MEETING ||--o{ AGREEMENT : "acuerda"
    MEETING }o--o{ COMMITTEE_MEMBER : "registra asistencia de"

    EXPERIMENT ||--o{ ASSIGNMENT : "asigna"

    COMPANY {
        int id PK
        string name
        string ruc UK
        string address
        int worker_count
        datetime created_at
    }
    AREA {
        int id PK
        string name
        string description
        bool is_active
        int company_id FK
    }
    USER {
        int id PK
        string username UK
        string first_name
        string last_name
        string email
        string password
        string role
        string dni
        string phone
        bool is_active
        int company_id FK
        int area_id FK
    }
    CATEGORY {
        int id PK
        string name
        string kind
        string icon
        bool is_active
        int company_id FK
    }
    REPORT {
        int id PK
        uuid client_uuid UK
        string kind
        string severity
        string status
        text description
        string photo
        decimal latitude
        decimal longitude
        text closure_note
        datetime occurred_at
        datetime created_at
        datetime updated_at
        datetime assigned_at
        datetime closed_at
        string form_variant
        bool synced_offline
        int company_id FK
        int reported_by_id FK
        int assigned_to_id FK
        int category_id FK
        int area_id FK
    }
    REPORT_ACTION {
        int id PK
        text note
        string new_status
        datetime created_at
        int report_id FK
        int author_id FK
    }
    IPERC_MATRIX {
        int id PK
        int version
        string status
        date valid_from
        datetime created_at
        int company_id FK
        int approved_by_id FK
    }
    IPERC_ENTRY {
        int id PK
        string job_position
        string hazard
        string risk
        smallint probability
        smallint consequence
        text existing_controls
        text proposed_controls
        datetime updated_at
        int matrix_id FK
        int area_id FK
        int responsible_id FK
        int source_report_id FK
    }
    EPP_ITEM {
        int id PK
        string name
        string description
        int lifespan_days
        int stock
        bool is_active
        int company_id FK
    }
    EPP_DELIVERY {
        int id PK
        int quantity
        datetime delivered_at
        date expires_at
        bool acknowledged
        string notes
        int item_id FK
        int worker_id FK
        int delivered_by_id FK
    }
    INSPECTION_SCHEDULE {
        int id PK
        string title
        json checklist
        string frequency
        bool is_active
        int company_id FK
        int area_id FK
        int responsible_id FK
    }
    INSPECTION {
        int id PK
        date due_date
        datetime performed_at
        string status
        text findings
        json results
        int schedule_id FK
        int performed_by_id FK
    }
    COMMITTEE {
        int id PK
        date period_start
        date period_end
        bool is_supervisor_mode
        datetime created_at
        int company_id FK
    }
    COMMITTEE_MEMBER {
        int id PK
        string role
        string represents
        bool is_active
        int committee_id FK
        int user_id FK
    }
    MEETING {
        int id PK
        int number
        date date
        string place
        bool is_extraordinary
        text agenda
        text minutes
        datetime created_at
        int committee_id FK
    }
    AGREEMENT {
        int id PK
        text description
        date due_date
        string status
        int meeting_id FK
        int responsible_id FK
        int related_report_id FK
        int related_iperc_entry_id FK
    }
    EXPERIMENT {
        int id PK
        string key UK
        string name
        text description
        json variants
        bool is_active
        datetime started_at
        datetime ended_at
    }
    ASSIGNMENT {
        int id PK
        string variant
        datetime assigned_at
        int experiment_id FK
        int user_id FK
    }
```

**Restricciones de integridad declaradas en la base de datos**

No son validaciones de formulario: son restricciones del motor, de modo que ni un error de la
aplicación ni una carga directa pueden dejar el dato inconsistente.

| Restricción | Tabla | Qué impide |
|---|---|---|
| `ruc` único | `COMPANY` | Dos empresas con el mismo RUC |
| `client_uuid` único | `REPORT` | Que un reintento de sincronización cree un hallazgo duplicado |
| `(company, name)` único | `AREA` | Dos áreas con el mismo nombre en una empresa |
| `(company, version)` único | `IPERC_MATRIX` | Dos matrices con la misma versión |
| `(committee, number)` único | `MEETING` | Dos actas con el mismo número correlativo |
| `(committee, user)` único | `COMMITTEE_MEMBER` | Que una persona figure dos veces en el mismo comité |
| `(experiment, user)` único | `ASSIGNMENT` | Que un usuario quede asignado a dos variantes |
| `company` uno a uno | `COMMITTEE` | Más de un comité vigente por empresa |
| Índices `(company, status)` y `(company, -created_at)` | `REPORT` | No impiden nada: aceleran las dos consultas más frecuentes del panel |

**Comportamiento al borrar**

| Relación | Regla | Razón |
|---|---|---|
| `REPORT.reported_by`, `REPORT_ACTION.author`, `EPP_DELIVERY.delivered_by` | `PROTECT` | Un usuario con evidencia asociada no se puede borrar: eso destruiría la trazabilidad que la ley exige conservar |
| `EPP_DELIVERY.item` | `PROTECT` | Un EPP entregado no puede desaparecer del catálogo |
| `REPORT.assigned_to`, `REPORT.area`, `REPORT.category`, `IPERC_ENTRY.source_report`, `AGREEMENT.responsible` | `SET NULL` | El registro sobrevive aunque el dato referenciado deje de existir; se pierde el enlace, no el hallazgo |
| Todo lo que cuelga de `COMPANY`, y `MEETING` de `COMMITTEE` | `CASCADE` | Son partes de un agregado: sin su raíz no significan nada |

**Decisiones de diseño de datos**

| Decisión | Justificación |
|---|---|
| `client_uuid` único en `REPORT` | Permite que el cliente móvil reintente el envío sin crear duplicados: la unicidad la garantiza la base de datos, no la lógica de aplicación |
| `occurred_at` separado de `created_at` | Un reporte creado sin conexión conserva su fecha real; sin esta separación el MTTR quedaría distorsionado |
| `latitude` y `longitude` con `decimal(9,6)` | Seis decimales dan precisión de unos 11 cm, suficiente para ubicar un peligro dentro de una planta; `float` introduciría error de redondeo en un dato que puede ser evidencia |
| `source_report_id` en `IPERC_ENTRY` | Documenta que la matriz se alimenta de hallazgos reales, que es la diferencia entre una matriz viva y una de escritorio |
| `related_report_id` y `related_iperc_entry_id` en `AGREEMENT` | El acuerdo del comité queda trazado hasta el hallazgo o el peligro que lo originó, que es justo lo que hoy se pierde en el cuaderno de actas |
| `results` y `checklist` como JSON | El checklist varía por programa de inspección; normalizarlo exigiría dos tablas más sin ninguna consulta que lo aproveche |
| `variants` como JSON en `EXPERIMENT` | El número de variantes es propiedad del experimento, no del esquema; así se puede correr un experimento de tres variantes sin migrar |
| `form_variant` en `REPORT` | La atribución del experimento queda en el propio dato, no en un sistema de analítica externo |
| Sin borrado físico de hallazgos | El estado `DESCARTADO` reemplaza al borrado: la decisión de descartar también es evidencia |
| `risk_score` y `risk_level` no se almacenan | Se calculan desde `probability` y `consequence`; guardarlos crearía un dato que puede contradecir a su origen |

**Nota sobre lo no relacional.** El sistema no usa base de datos documental. La información de
SST es fuertemente relacional —un hallazgo pertenece a una empresa, un área, una categoría y un
responsable, y debe poder consultarse por cualquiera de ellos— y los recuentos del tablero son
agregaciones que el motor relacional resuelve mejor. Los dos casos con forma libre, el checklist
de la inspección y las variantes del experimento, se resuelven con columnas JSON dentro del mismo
esquema, sin introducir un segundo motor que habría que respaldar, migrar y mantener consistente.

---

# Capítulo V: Product Implementation

Se documentan la configuración, el alcance declarado de los sprints y la evidencia técnica
disponible. La inspección de código del Anexo G respalda la existencia de componentes, pero
no sustituye una compilación exitosa, una prueba de aceptación o un despliegue público.

## 5.1. Software Configuration Management

La línea base de cada entrega debe identificar el commit de API, web, Android e informe, las
versiones de dependencias y las variables de configuración del entorno. Los cambios de
contrato requieren revisar ambos clientes antes de promover una versión. El registro de
entrega debe conservar esas referencias junto con sus resultados de construcción y pruebas.

### 5.1.1. Software Development Environment Configuration

| Propósito | Herramienta | Versión | Justificación |
|---|---|---|---|
| Control de versiones | Git | 2.45 | Estándar del curso; requerido para GitFlow y Conventional Commits |
| Alojamiento y colaboración | GitHub (organización pública `sst-peru`) | — | Exigido por el enunciado: organización pública con evidencia de commits |
| Automatización | GitHub Actions | — | Integrado al repositorio, sin infraestructura adicional |
| Backend | Python | 3.11 | Versión configurada en el workflow del API consultado |
| Framework backend | Django + Django REST Framework | 5.1.4 / 3.15.2 | Django aporta ORM, migraciones, autenticación y panel de administración; DRF añade el API REST |
| Documentación del API | drf-spectacular | 0.28.0 | Genera OpenAPI desde el código, evitando que el contrato se desactualice |
| Autenticación | djangorestframework-simplejwt | 5.3.1 | JWT consumido igual por web y móvil |
| Exportación de evidencia | openpyxl | 3.1.5 | Generación de .xlsx sin dependencias externas |
| Base de datos | PostgreSQL / SQLite | 16 / 3 | PostgreSQL en despliegue; SQLite en desarrollo local |
| Frontend web | React + TypeScript + Vite | 18.3 / 5.7 / 6.0 | TypeScript da verificación estática del contrato del API; Vite acelera el ciclo de desarrollo |
| Estado del servidor en la web | TanStack Query | 5.62 | Manejo de caché e invalidación sin escribir un reducer por pantalla |
| Cliente HTTP web | Axios | 1.7 | Interceptores para JWT y renovación de token |
| Android | Kotlin + Jetpack Compose | 2.0.21 / BOM 2024.12 | Android nativo con interfaz declarativa |
| Persistencia local móvil | Room | 2.6.1 | Cola de reportes pendientes de envío |
| Sincronización móvil | WorkManager | 2.10.0 | Reintento con backoff al recuperar la conectividad |
| Red móvil | Retrofit + OkHttp | 2.11 / 4.12 | Cliente HTTP con interceptor de autenticación |
| Entorno de desarrollo | Visual Studio Code / Android Studio | — | Edición del backend y la web; compilación y emulación Android |
| Pruebas backend | pytest + pytest-django | 8.3 / 4.9 | Suite de pruebas del API |
| Análisis estático | ruff / ESLint / TypeScript | 0.8 / 9.17 / 5.7 | Verificación sin ejecutar el código |

**Preparación reproducible del entorno.** Los comandos siguientes se ejecutan en el
repositorio de cada componente, después de clonar la versión que se va a evaluar.

```bash
# Backend: terminal Bash, dentro de sst-api
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
cp .env.example .env
python manage.py migrate
python manage.py seed_demo
python manage.py runserver 0.0.0.0:8000
```

`seed_demo` se reserva para una base local de demostración. En una segunda terminal, dentro de
`sst-web`, ejecutar `npm ci`, copiar `.env.example` a `.env` y ejecutar `npm run dev`. Android
se abre en Android Studio con JDK 17, SDK 35 y dispositivo o emulador API 26 o superior; el
workflow consultado utiliza Gradle 8.11.1. La configuración del emulador apunta al mismo API.
Los archivos de dependencias y el commit fijan la versión evaluada; esta tabla no implica una
recomendación de usar esas versiones para un nuevo producto.

### 5.1.2. Source Code Management

**Repositorios.** El producto se organiza en tres repositorios independientes más el del informe,
todos dentro de la organización pública `sst-peru`:

| Repositorio | Contenido |
|---|---|
| `sst-api` | API REST en Django; concentra el modelo de dominio y las reglas de negocio |
| `sst-web` | Panel web en React |
| `sst-mobile` | Aplicación Android nativa |
| `sst-report` | Este informe |

La separación responde a que cada uno tiene su propio ciclo de construcción, su propio pipeline
y su propio lenguaje; un monorepo habría obligado a ejecutar los tres pipelines ante cualquier
cambio.

**Modelo de ramas.**

| Rama | Propósito | Sale de | Vuelve a |
|---|---|---|---|
| `main` | Solo versiones entregables, etiquetadas | — | — |
| `develop` | Integración del trabajo en curso | main | — |
| `feature/*` | Nueva funcionalidad | develop | develop |
| `fix/*` | Corrección de defecto | develop | develop |
| `docs/*` | Redacción del informe | develop | develop |
| `chore/*` | Infraestructura y configuración | develop | develop |

**Política de protección prevista:** impedir push directo y force push a `main` y `develop`,
y exigir Pull Request con verificaciones aprobadas. El repositorio permite inspeccionar código
y workflows, pero no se adjunta evidencia de la configuración efectiva de esas protecciones.
Las versiones de producto consultadas corresponden a la rama `develop`.

**Conventional Commits.** Todos los mensajes siguen `tipo(alcance): descripción`. Ejemplos
reales del historial del proyecto:

```
feat(auth): agregar empresa, areas, usuario con roles y endpoints de registro y login
feat(reports): agregar reportes de actos y condiciones inseguras con cierre y bitacora
feat(sync): subir reportes pendientes con workmanager cuando vuelve la red
fix(reports): redondear la latitud y longitud del gps antes de validar
fix(auth)!: impedir que el registro publico elija su propio rol y agregar endpoint de usuarios
test(reports): cubrir creacion offline, permisos por rol y calculo de mttr
ci: agregar workflows de tests, lint y validacion de conventional commits
```

El signo `!` marca un cambio que rompe el contrato del API, como ocurrió al retirar el campo
`role` del registro público.

La convención se verifica en dos momentos: un hook `commit-msg` local la rechaza antes de crear
el commit, y un workflow de GitHub Actions la valida sobre todos los commits del Pull Request.
Tener ambas capas importa porque el hook local puede no estar instalado en una máquina nueva.

### 5.1.3. Source Code Style Guide & Conventions

| Ámbito | Convención | Verificación |
|---|---|---|
| Python | PEP 8 con línea de 100 caracteres; `ruff` con las reglas E, F, I, UP, B y DJ | `ruff check .` en CI |
| Nombres en Python | `snake_case` para funciones y variables, `PascalCase` para clases, español para el vocabulario de dominio y inglés para los nombres del framework | Revisión en PR |
| TypeScript | ESLint con reglas recomendadas más `react-hooks`; modo estricto de TypeScript con `noUnusedLocals` y `noUnusedParameters` | `npm run lint` y `npm run typecheck` en CI |
| Nombres en TypeScript | `camelCase` para variables y funciones, `PascalCase` para componentes y tipos | Revisión en PR |
| Kotlin | Estilo oficial de Kotlin (`kotlin.code.style=official`); composables en `PascalCase` | Compilación en CI |
| CSS | Propiedades personalizadas para toda la paleta; sin valores de color literales fuera de `:root` | Revisión en PR |
| Comentarios | Se comenta el **porqué**, no el qué. Un comentario que repite el código se elimina en revisión | Revisión en PR |
| Fin de línea | LF en el repositorio, forzado por `.gitattributes`; CRLF solo en `.bat`, `.cmd` y `.ps1` | `.gitattributes` |
| Idioma | Código y mensajes de commit sin tildes ni eñes; interfaz y documentación en español correcto | Revisión en PR |

**Criterios de revisión.** Las validaciones de permisos pertenecen al backend; ocultar un botón
no reemplaza la autorización. Los cambios de contrato deben actualizar los tipos del cliente,
los serializadores y los ejemplos del API. Kotlin requiere revisión de estilo o un linter
específico: compilar verifica la construcción, pero no demuestra cumplimiento del estilo.
Para el informe, `CONTRIBUTING.md`, `.gitattributes` y el hook `commit-msg` son los archivos
locales que formalizan el flujo y las convenciones.

### 5.1.4. Software Deployment Configuration

| Componente | Configuración |
|---|---|
| API | Variables de entorno mediante archivo `.env` (`DEBUG`, `SECRET_KEY`, `ALLOWED_HOSTS`, `DATABASE_URL`, `CORS_ALLOWED_ORIGINS`). `DATABASE_URL` vacío usa SQLite; con valor, PostgreSQL |
| Web | `VITE_API_URL` define el API consumido. En desarrollo, Vite hace proxy de `/api` al backend, evitando CORS |
| Android | `API_BASE_URL` se inyecta como `buildConfigField` en Gradle. En emulador, `http://10.0.2.2:8000/api/v1/`, que es la dirección con la que el emulador alcanza el `localhost` del anfitrión |
| Tráfico en claro | `network_security_config.xml` permite HTTP sin cifrar únicamente contra direcciones de desarrollo; en producción el API va por HTTPS |
| Secretos | Ningún secreto se versiona: `.env` está en `.gitignore` y se distribuye `.env.example` con los nombres de variable |

**Entornos y condición de publicación.**

| Entorno | Uso | Estado de evidencia |
|---|---|---|
| Desarrollo | API local, web con Vite y Android en emulador | Configuración localizada en los tres repositorios |
| Pruebas compartidas | Validación integrada de una versión candidata con datos sintéticos | Sin URL ni registro de despliegue adjunto |
| Producción | Servicio para empresas con HTTPS, respaldo y monitoreo | Sin despliegue acreditado en este informe |

Antes de habilitar un entorno compartido se debe configurar el API con `DEBUG=False`, clave
propia, hosts y orígenes autorizados, base PostgreSQL y almacenamiento persistente de fotografías.
El procedimiento previsto es respaldar, revisar el plan de migraciones, aplicarlas, iniciar la
versión y comprobar autenticación, creación de un reporte y lectura de métricas. No se considera
publicado un componente solo porque su build termine correctamente.

En Vite, las variables `VITE_*` quedan incorporadas al bundle durante la construcción. Cambiar
`VITE_API_URL` entre entornos exige otro build, salvo que se use una ruta relativa común con
proxy o se implemente configuración en tiempo de ejecución. No deben contener secretos.
Véase [Vite: variables de entorno y modos](https://vite.dev/guide/env-and-mode).

## 5.2. Product Implementation & Deployment

**Alcance de la evidencia.** Las tablas de pantallas describen el producto documentado; las
notas de cada componente precisan qué se pudo localizar en el código público. No hay capturas
de ejecución, APK, registros de despliegue ni videos del producto incorporados en `assets/`
al cierre de esta revisión.

### 5.2.1. Sprint Backlogs

El ciclo se organizó en cuatro sprints, uno por cada hito del curso. La sección 3.3 del Capítulo
III contiene el Product Backlog completo con los 162 elementos repartidos entre ellos; esta
sección toma el alcance de cada sprint y lo **desglosa en work-items**: la tarea concreta, su
estimación en horas y el área responsable.

**Cómo se desglosó cada historia.** Una historia de usuario no es una tarea: atraviesa el API, la
web y el móvil. El desglose sigue esa estructura, de modo que cada work-item cae en un único
repositorio y en una única área responsable:

| Plataforma de la historia | Work-items que genera |
|---|---|
| `Android y Web` | Lógica y endpoint en el API · interfaz en el panel web · interfaz en Android · pruebas automatizadas |
| `Web` | Lógica y endpoint en el API · interfaz en el panel web · pruebas automatizadas |
| `Android` | Lógica y endpoint en el API · interfaz en Android · pruebas automatizadas |
| `—` (sin interfaz) | Lógica en el API · pruebas automatizadas |
| Historia técnica | Configuración · verificación en el pipeline |

**Cómo se estimaron las horas.** Cada Story Point equivale a **1 hora** de trabajo, y las horas de
la historia se reparten entre sus work-items según el peso de cada capa, en unidades de media
hora. La conversión es una regla declarada, no una medición: sirve para dimensionar el esfuerzo
relativo entre tareas, no para afirmar cuánto tardó realmente cada una.

---

#### Sprint 1 — El ciclo de vida del hallazgo

| Campo | Valor |
|---|---|
| Hito | Primer hito — AVANCE 1 · Sprint Review |
| Semanas del ciclo | 1 a 4 |
| Fechas | 24/08/2026 al 20/09/2026 |
| Objetivo | Cerrar el ciclo del hallazgo de extremo a extremo: registrarlo en campo con evidencia, recibirlo, asignarlo y cerrarlo con la acción correctiva aplicada. |
| Elementos del backlog | 15 |
| Story Points | 60 |
| Work-items | 54 |
| Horas estimadas | 60 |
| Incremento entregable | Un operario registra un acto o condición insegura con foto, ubicación y fecha real desde el celular o la web; el supervisor lo ve en su bandeja, lo asigna y lo cierra; la bitácora queda con quién hizo qué y cuándo. |

Las doce historias de usuario de este sprint están marcadas `Android y Web`: el incremento es demostrable tanto desde el panel web como desde la aplicación Android, que es la condición de paridad que el proyecto se impuso.

| Sprint | User Story | Título | Work-Item | Descripción de la tarea | Estimación (h) | Área responsable |
|---|---|---|---|---|---|---|
| Sprint 1 | US02 | Inicio de sesión | Sprint1-T001 | Implementar en el API la lógica y el endpoint de «Inicio de sesión» | 0,5 | Backend |
| Sprint 1 | US02 | Inicio de sesión | Sprint1-T002 | Construir en el panel web la interfaz de «Inicio de sesión» | 1 | Web |
| Sprint 1 | US02 | Inicio de sesión | Sprint1-T003 | Construir en la aplicación Android la interfaz de «Inicio de sesión» | 1 | Móvil |
| Sprint 1 | US02 | Inicio de sesión | Sprint1-T004 | Cubrir «Inicio de sesión» con pruebas automatizadas | 0,5 | QA |
| Sprint 1 | US06 | Reporte rápido desde el celular | Sprint1-T005 | Implementar en el API la lógica y el endpoint de «Reporte rápido desde el celular» | 2 | Backend |
| Sprint 1 | US06 | Reporte rápido desde el celular | Sprint1-T006 | Construir en el panel web la interfaz de «Reporte rápido desde el celular» | 2,5 | Web |
| Sprint 1 | US06 | Reporte rápido desde el celular | Sprint1-T007 | Construir en la aplicación Android la interfaz de «Reporte rápido desde el celular» | 2,5 | Móvil |
| Sprint 1 | US06 | Reporte rápido desde el celular | Sprint1-T008 | Cubrir «Reporte rápido desde el celular» con pruebas automatizadas | 1 | QA |
| Sprint 1 | US13 | Consulta de mis reportes | Sprint1-T009 | Implementar en el API la lógica y el endpoint de «Consulta de mis reportes» | 0,5 | Backend |
| Sprint 1 | US13 | Consulta de mis reportes | Sprint1-T010 | Construir en el panel web la interfaz de «Consulta de mis reportes» | 1 | Web |
| Sprint 1 | US13 | Consulta de mis reportes | Sprint1-T011 | Construir en la aplicación Android la interfaz de «Consulta de mis reportes» | 1 | Móvil |
| Sprint 1 | US13 | Consulta de mis reportes | Sprint1-T012 | Cubrir «Consulta de mis reportes» con pruebas automatizadas | 0,5 | QA |
| Sprint 1 | US43 | Menú según mi rol | Sprint1-T013 | Implementar en el API la lógica y el endpoint de «Menú según mi rol» | 0,5 | Backend |
| Sprint 1 | US43 | Menú según mi rol | Sprint1-T014 | Construir en el panel web la interfaz de «Menú según mi rol» | 1 | Web |
| Sprint 1 | US43 | Menú según mi rol | Sprint1-T015 | Construir en la aplicación Android la interfaz de «Menú según mi rol» | 1 | Móvil |
| Sprint 1 | US43 | Menú según mi rol | Sprint1-T016 | Cubrir «Menú según mi rol» con pruebas automatizadas | 0,5 | QA |
| Sprint 1 | US14 | Bandeja de hallazgos | Sprint1-T017 | Implementar en el API la lógica y el endpoint de «Bandeja de hallazgos» | 1,5 | Backend |
| Sprint 1 | US14 | Bandeja de hallazgos | Sprint1-T018 | Construir en el panel web la interfaz de «Bandeja de hallazgos» | 1,5 | Web |
| Sprint 1 | US14 | Bandeja de hallazgos | Sprint1-T019 | Construir en la aplicación Android la interfaz de «Bandeja de hallazgos» | 1,5 | Móvil |
| Sprint 1 | US14 | Bandeja de hallazgos | Sprint1-T020 | Cubrir «Bandeja de hallazgos» con pruebas automatizadas | 0,5 | QA |
| Sprint 1 | US16 | Cierre con acción correctiva | Sprint1-T021 | Implementar en el API la lógica y el endpoint de «Cierre con acción correctiva» | 1,5 | Backend |
| Sprint 1 | US16 | Cierre con acción correctiva | Sprint1-T022 | Construir en el panel web la interfaz de «Cierre con acción correctiva» | 1,5 | Web |
| Sprint 1 | US16 | Cierre con acción correctiva | Sprint1-T023 | Construir en la aplicación Android la interfaz de «Cierre con acción correctiva» | 1,5 | Móvil |
| Sprint 1 | US16 | Cierre con acción correctiva | Sprint1-T024 | Cubrir «Cierre con acción correctiva» con pruebas automatizadas | 0,5 | QA |
| Sprint 1 | US15 | Asignación de responsable | Sprint1-T025 | Implementar en el API la lógica y el endpoint de «Asignación de responsable» | 1,5 | Backend |
| Sprint 1 | US15 | Asignación de responsable | Sprint1-T026 | Construir en el panel web la interfaz de «Asignación de responsable» | 1,5 | Web |
| Sprint 1 | US15 | Asignación de responsable | Sprint1-T027 | Construir en la aplicación Android la interfaz de «Asignación de responsable» | 1,5 | Móvil |
| Sprint 1 | US15 | Asignación de responsable | Sprint1-T028 | Cubrir «Asignación de responsable» con pruebas automatizadas | 0,5 | QA |
| Sprint 1 | US18 | Bitácora del hallazgo | Sprint1-T029 | Implementar en el API la lógica y el endpoint de «Bitácora del hallazgo» | 0,5 | Backend |
| Sprint 1 | US18 | Bitácora del hallazgo | Sprint1-T030 | Construir en el panel web la interfaz de «Bitácora del hallazgo» | 1 | Web |
| Sprint 1 | US18 | Bitácora del hallazgo | Sprint1-T031 | Construir en la aplicación Android la interfaz de «Bitácora del hallazgo» | 1 | Móvil |
| Sprint 1 | US18 | Bitácora del hallazgo | Sprint1-T032 | Cubrir «Bitácora del hallazgo» con pruebas automatizadas | 0,5 | QA |
| Sprint 1 | US09 | Evidencia fotográfica | Sprint1-T033 | Implementar en el API la lógica y el endpoint de «Evidencia fotográfica» | 1,5 | Backend |
| Sprint 1 | US09 | Evidencia fotográfica | Sprint1-T034 | Construir en el panel web la interfaz de «Evidencia fotográfica» | 1,5 | Web |
| Sprint 1 | US09 | Evidencia fotográfica | Sprint1-T035 | Construir en la aplicación Android la interfaz de «Evidencia fotográfica» | 1,5 | Móvil |
| Sprint 1 | US09 | Evidencia fotográfica | Sprint1-T036 | Cubrir «Evidencia fotográfica» con pruebas automatizadas | 0,5 | QA |
| Sprint 1 | US10 | Geolocalización del hallazgo | Sprint1-T037 | Implementar en el API la lógica y el endpoint de «Geolocalización del hallazgo» | 1,5 | Backend |
| Sprint 1 | US10 | Geolocalización del hallazgo | Sprint1-T038 | Construir en el panel web la interfaz de «Geolocalización del hallazgo» | 1,5 | Web |
| Sprint 1 | US10 | Geolocalización del hallazgo | Sprint1-T039 | Construir en la aplicación Android la interfaz de «Geolocalización del hallazgo» | 1,5 | Móvil |
| Sprint 1 | US10 | Geolocalización del hallazgo | Sprint1-T040 | Cubrir «Geolocalización del hallazgo» con pruebas automatizadas | 0,5 | QA |
| Sprint 1 | US11 | Fecha real de ocurrencia | Sprint1-T041 | Implementar en el API la lógica y el endpoint de «Fecha real de ocurrencia» | 0,5 | Backend |
| Sprint 1 | US11 | Fecha real de ocurrencia | Sprint1-T042 | Construir en el panel web la interfaz de «Fecha real de ocurrencia» | 1 | Web |
| Sprint 1 | US11 | Fecha real de ocurrencia | Sprint1-T043 | Construir en la aplicación Android la interfaz de «Fecha real de ocurrencia» | 1 | Móvil |
| Sprint 1 | US11 | Fecha real de ocurrencia | Sprint1-T044 | Cubrir «Fecha real de ocurrencia» con pruebas automatizadas | 0,5 | QA |
| Sprint 1 | US47 | Categorías según el tipo de hallazgo | Sprint1-T045 | Implementar en el API la lógica y el endpoint de «Categorías según el tipo de hallazgo» | 0,5 | Backend |
| Sprint 1 | US47 | Categorías según el tipo de hallazgo | Sprint1-T046 | Construir en el panel web la interfaz de «Categorías según el tipo de hallazgo» | 0,5 | Web |
| Sprint 1 | US47 | Categorías según el tipo de hallazgo | Sprint1-T047 | Construir en la aplicación Android la interfaz de «Categorías según el tipo de hallazgo» | 0,5 | Móvil |
| Sprint 1 | US47 | Categorías según el tipo de hallazgo | Sprint1-T048 | Cubrir «Categorías según el tipo de hallazgo» con pruebas automatizadas | 0,5 | QA |
| Sprint 1 | TS01 | Integración continua | Sprint1-T049 | Configurar «Integración continua» | 3,5 | DevOps |
| Sprint 1 | TS01 | Integración continua | Sprint1-T050 | Verificar «Integración continua» en el pipeline | 1,5 | DevOps |
| Sprint 1 | TS02 | Convenciones de commits | Sprint1-T051 | Configurar «Convenciones de commits» | 1,5 | DevOps |
| Sprint 1 | TS02 | Convenciones de commits | Sprint1-T052 | Verificar «Convenciones de commits» en el pipeline | 0,5 | DevOps |
| Sprint 1 | TS05 | Flujo de ramas GitFlow | Sprint1-T053 | Configurar «Flujo de ramas GitFlow» | 2 | DevOps |
| Sprint 1 | TS05 | Flujo de ramas GitFlow | Sprint1-T054 | Verificar «Flujo de ramas GitFlow» en el pipeline | 1 | DevOps |

---

#### Sprint 2 — Captura en campo, accidentes y experimento A/B

| Campo | Valor |
|---|---|
| Hito | Segundo hito — TRABAJO PARCIAL · Stage Review |
| Semanas del ciclo | 5 a 7 |
| Fechas | 21/09/2026 al 11/10/2026 |
| Objetivo | Endurecer la captura para el campo real y completar el registro de lo que ocurre: operación sin conexión, evidencia verificable, accidentes e incidentes, privacidad del reporte y el experimento A/B en marcha. |
| Elementos del backlog | 36 |
| Story Points | 161 |
| Work-items | 114 |
| Horas estimadas | 161 |
| Incremento entregable | El operario reporta sin cobertura y su reporte llega solo al recuperar la señal, sin duplicados; puede hacerlo de forma anónima y negar la ubicación sin perder la funcionalidad. Los accidentes e incidentes se registran e investigan hasta su causa raíz. Cada reporte queda atribuido a su variante y los resultados del experimento son consultables con su intervalo de confianza. |

Este sprint contiene la historia más costosa del backlog, US07 «Reporte sin conexión» con 13 Story Points, porque exige almacenamiento local, cola de envío y reintento automático. Es también la que sostiene la propuesta de valor del producto.

| Sprint | User Story | Título | Work-Item | Descripción de la tarea | Estimación (h) | Área responsable |
|---|---|---|---|---|---|---|
| Sprint 2 | US07 | Reporte sin conexión | Sprint2-T001 | Implementar en el API la lógica y el endpoint de «Reporte sin conexión» | 4,5 | Backend |
| Sprint 2 | US07 | Reporte sin conexión | Sprint2-T002 | Construir en la aplicación Android la interfaz de «Reporte sin conexión» | 6 | Móvil |
| Sprint 2 | US07 | Reporte sin conexión | Sprint2-T003 | Cubrir «Reporte sin conexión» con pruebas automatizadas | 2,5 | QA |
| Sprint 2 | US08 | Sincronización sin duplicados | Sprint2-T004 | Implementar en el API la lógica y el endpoint de «Sincronización sin duplicados» | 2 | Backend |
| Sprint 2 | US08 | Sincronización sin duplicados | Sprint2-T005 | Construir en el panel web la interfaz de «Sincronización sin duplicados» | 2,5 | Web |
| Sprint 2 | US08 | Sincronización sin duplicados | Sprint2-T006 | Construir en la aplicación Android la interfaz de «Sincronización sin duplicados» | 2,5 | Móvil |
| Sprint 2 | US08 | Sincronización sin duplicados | Sprint2-T007 | Cubrir «Sincronización sin duplicados» con pruebas automatizadas | 1 | QA |
| Sprint 2 | US70 | Sesión que no expira en campo | Sprint2-T008 | Implementar en el API la lógica y el endpoint de «Sesión que no expira en campo» | 1,5 | Backend |
| Sprint 2 | US70 | Sesión que no expira en campo | Sprint2-T009 | Construir en el panel web la interfaz de «Sesión que no expira en campo» | 1,5 | Web |
| Sprint 2 | US70 | Sesión que no expira en campo | Sprint2-T010 | Construir en la aplicación Android la interfaz de «Sesión que no expira en campo» | 1,5 | Móvil |
| Sprint 2 | US70 | Sesión que no expira en campo | Sprint2-T011 | Cubrir «Sesión que no expira en campo» con pruebas automatizadas | 0,5 | QA |
| Sprint 2 | US17 | Separación de responsabilidades | Sprint2-T012 | Implementar en el API la lógica y el endpoint de «Separación de responsabilidades» | 0,5 | Backend |
| Sprint 2 | US17 | Separación de responsabilidades | Sprint2-T013 | Construir en el panel web la interfaz de «Separación de responsabilidades» | 1 | Web |
| Sprint 2 | US17 | Separación de responsabilidades | Sprint2-T014 | Construir en la aplicación Android la interfaz de «Separación de responsabilidades» | 1 | Móvil |
| Sprint 2 | US17 | Separación de responsabilidades | Sprint2-T015 | Cubrir «Separación de responsabilidades» con pruebas automatizadas | 0,5 | QA |
| Sprint 2 | US35 | Indicador MTTR | Sprint2-T016 | Implementar en el API la lógica y el endpoint de «Indicador MTTR» | 1,5 | Backend |
| Sprint 2 | US35 | Indicador MTTR | Sprint2-T017 | Construir en el panel web la interfaz de «Indicador MTTR» | 1,5 | Web |
| Sprint 2 | US35 | Indicador MTTR | Sprint2-T018 | Construir en la aplicación Android la interfaz de «Indicador MTTR» | 1,5 | Móvil |
| Sprint 2 | US35 | Indicador MTTR | Sprint2-T019 | Cubrir «Indicador MTTR» con pruebas automatizadas | 0,5 | QA |
| Sprint 2 | US50 | Filtrar la bandeja | Sprint2-T020 | Implementar en el API la lógica y el endpoint de «Filtrar la bandeja» | 0,5 | Backend |
| Sprint 2 | US50 | Filtrar la bandeja | Sprint2-T021 | Construir en el panel web la interfaz de «Filtrar la bandeja» | 1 | Web |
| Sprint 2 | US50 | Filtrar la bandeja | Sprint2-T022 | Construir en la aplicación Android la interfaz de «Filtrar la bandeja» | 1 | Móvil |
| Sprint 2 | US50 | Filtrar la bandeja | Sprint2-T023 | Cubrir «Filtrar la bandeja» con pruebas automatizadas | 0,5 | QA |
| Sprint 2 | US49 | Descartar un reporte | Sprint2-T024 | Implementar en el API la lógica y el endpoint de «Descartar un reporte» | 0,5 | Backend |
| Sprint 2 | US49 | Descartar un reporte | Sprint2-T025 | Construir en el panel web la interfaz de «Descartar un reporte» | 1 | Web |
| Sprint 2 | US49 | Descartar un reporte | Sprint2-T026 | Cubrir «Descartar un reporte» con pruebas automatizadas | 0,5 | QA |
| Sprint 2 | US12 | Reporte desde la web | Sprint2-T027 | Implementar en el API la lógica y el endpoint de «Reporte desde la web» | 2 | Backend |
| Sprint 2 | US12 | Reporte desde la web | Sprint2-T028 | Construir en el panel web la interfaz de «Reporte desde la web» | 2 | Web |
| Sprint 2 | US12 | Reporte desde la web | Sprint2-T029 | Cubrir «Reporte desde la web» con pruebas automatizadas | 1 | QA |
| Sprint 2 | US44 | Vista previa de la evidencia | Sprint2-T030 | Implementar en el API la lógica y el endpoint de «Vista previa de la evidencia» | 1 | Backend |
| Sprint 2 | US44 | Vista previa de la evidencia | Sprint2-T031 | Construir en el panel web la interfaz de «Vista previa de la evidencia» | 1,5 | Web |
| Sprint 2 | US44 | Vista previa de la evidencia | Sprint2-T032 | Cubrir «Vista previa de la evidencia» con pruebas automatizadas | 0,5 | QA |
| Sprint 2 | US45 | Ampliar la evidencia | Sprint2-T033 | Implementar en el API la lógica y el endpoint de «Ampliar la evidencia» | 1 | Backend |
| Sprint 2 | US45 | Ampliar la evidencia | Sprint2-T034 | Construir en el panel web la interfaz de «Ampliar la evidencia» | 1,5 | Web |
| Sprint 2 | US45 | Ampliar la evidencia | Sprint2-T035 | Cubrir «Ampliar la evidencia» con pruebas automatizadas | 0,5 | QA |
| Sprint 2 | US46 | Reemplazar la foto elegida | Sprint2-T036 | Implementar en el API la lógica y el endpoint de «Reemplazar la foto elegida» | 0,5 | Backend |
| Sprint 2 | US46 | Reemplazar la foto elegida | Sprint2-T037 | Construir en el panel web la interfaz de «Reemplazar la foto elegida» | 1 | Web |
| Sprint 2 | US46 | Reemplazar la foto elegida | Sprint2-T038 | Cubrir «Reemplazar la foto elegida» con pruebas automatizadas | 0,5 | QA |
| Sprint 2 | US48 | Estado de envío de mis reportes | Sprint2-T039 | Implementar en el API la lógica y el endpoint de «Estado de envío de mis reportes» | 1 | Backend |
| Sprint 2 | US48 | Estado de envío de mis reportes | Sprint2-T040 | Construir en la aplicación Android la interfaz de «Estado de envío de mis reportes» | 1,5 | Móvil |
| Sprint 2 | US48 | Estado de envío de mis reportes | Sprint2-T041 | Cubrir «Estado de envío de mis reportes» con pruebas automatizadas | 0,5 | QA |
| Sprint 2 | US51 | Ubicar el hallazgo en el mapa | Sprint2-T042 | Implementar en el API la lógica y el endpoint de «Ubicar el hallazgo en el mapa» | 0,5 | Backend |
| Sprint 2 | US51 | Ubicar el hallazgo en el mapa | Sprint2-T043 | Construir en el panel web la interfaz de «Ubicar el hallazgo en el mapa» | 0,5 | Web |
| Sprint 2 | US38 | Asignación de variante | Sprint2-T044 | Implementar en el API la lógica y el endpoint de «Asignación de variante» | 1,5 | Backend |
| Sprint 2 | US38 | Asignación de variante | Sprint2-T045 | Construir en el panel web la interfaz de «Asignación de variante» | 1,5 | Web |
| Sprint 2 | US38 | Asignación de variante | Sprint2-T046 | Construir en la aplicación Android la interfaz de «Asignación de variante» | 1,5 | Móvil |
| Sprint 2 | US38 | Asignación de variante | Sprint2-T047 | Cubrir «Asignación de variante» con pruebas automatizadas | 0,5 | QA |
| Sprint 2 | US39 | Registro de la variante en el reporte | Sprint2-T048 | Implementar en el API la lógica y el endpoint de «Registro de la variante en el reporte» | 0,5 | Backend |
| Sprint 2 | US39 | Registro de la variante en el reporte | Sprint2-T049 | Construir en el panel web la interfaz de «Registro de la variante en el reporte» | 0,5 | Web |
| Sprint 2 | US39 | Registro de la variante en el reporte | Sprint2-T050 | Construir en la aplicación Android la interfaz de «Registro de la variante en el reporte» | 0,5 | Móvil |
| Sprint 2 | US39 | Registro de la variante en el reporte | Sprint2-T051 | Cubrir «Registro de la variante en el reporte» con pruebas automatizadas | 0,5 | QA |
| Sprint 2 | US40 | Resultados del experimento | Sprint2-T052 | Implementar en el API la lógica y el endpoint de «Resultados del experimento» | 2 | Backend |
| Sprint 2 | US40 | Resultados del experimento | Sprint2-T053 | Construir en el panel web la interfaz de «Resultados del experimento» | 2 | Web |
| Sprint 2 | US40 | Resultados del experimento | Sprint2-T054 | Cubrir «Resultados del experimento» con pruebas automatizadas | 1 | QA |
| Sprint 2 | US64 | Variante disponible sin conexión | Sprint2-T055 | Implementar en el API la lógica y el endpoint de «Variante disponible sin conexión» | 1 | Backend |
| Sprint 2 | US64 | Variante disponible sin conexión | Sprint2-T056 | Construir en la aplicación Android la interfaz de «Variante disponible sin conexión» | 1,5 | Móvil |
| Sprint 2 | US64 | Variante disponible sin conexión | Sprint2-T057 | Cubrir «Variante disponible sin conexión» con pruebas automatizadas | 0,5 | QA |
| Sprint 2 | US69 | Reintento ante fallo de red | Sprint2-T058 | Implementar en el API la lógica y el endpoint de «Reintento ante fallo de red» | 1 | Backend |
| Sprint 2 | US69 | Reintento ante fallo de red | Sprint2-T059 | Construir en la aplicación Android la interfaz de «Reintento ante fallo de red» | 1,5 | Móvil |
| Sprint 2 | US69 | Reintento ante fallo de red | Sprint2-T060 | Cubrir «Reintento ante fallo de red» con pruebas automatizadas | 0,5 | QA |
| Sprint 2 | US71 | Registro de accidente de trabajo | Sprint2-T061 | Implementar en el API la lógica y el endpoint de «Registro de accidente de trabajo» | 3 | Backend |
| Sprint 2 | US71 | Registro de accidente de trabajo | Sprint2-T062 | Construir en el panel web la interfaz de «Registro de accidente de trabajo» | 3,5 | Web |
| Sprint 2 | US71 | Registro de accidente de trabajo | Sprint2-T063 | Cubrir «Registro de accidente de trabajo» con pruebas automatizadas | 1,5 | QA |
| Sprint 2 | US72 | Registro de incidente peligroso | Sprint2-T064 | Implementar en el API la lógica y el endpoint de «Registro de incidente peligroso» | 1,5 | Backend |
| Sprint 2 | US72 | Registro de incidente peligroso | Sprint2-T065 | Construir en el panel web la interfaz de «Registro de incidente peligroso» | 1,5 | Web |
| Sprint 2 | US72 | Registro de incidente peligroso | Sprint2-T066 | Construir en la aplicación Android la interfaz de «Registro de incidente peligroso» | 1,5 | Móvil |
| Sprint 2 | US72 | Registro de incidente peligroso | Sprint2-T067 | Cubrir «Registro de incidente peligroso» con pruebas automatizadas | 0,5 | QA |
| Sprint 2 | US73 | Reportar un accidente desde el celular | Sprint2-T068 | Implementar en el API la lógica y el endpoint de «Reportar un accidente desde el celular» | 2 | Backend |
| Sprint 2 | US73 | Reportar un accidente desde el celular | Sprint2-T069 | Construir en la aplicación Android la interfaz de «Reportar un accidente desde el celular» | 2 | Móvil |
| Sprint 2 | US73 | Reportar un accidente desde el celular | Sprint2-T070 | Cubrir «Reportar un accidente desde el celular» con pruebas automatizadas | 1 | QA |
| Sprint 2 | US74 | Investigación de causa raíz | Sprint2-T071 | Implementar en el API la lógica y el endpoint de «Investigación de causa raíz» | 3 | Backend |
| Sprint 2 | US74 | Investigación de causa raíz | Sprint2-T072 | Construir en el panel web la interfaz de «Investigación de causa raíz» | 3,5 | Web |
| Sprint 2 | US74 | Investigación de causa raíz | Sprint2-T073 | Cubrir «Investigación de causa raíz» con pruebas automatizadas | 1,5 | QA |
| Sprint 2 | US75 | Medidas correctivas con responsable y plazo | Sprint2-T074 | Implementar en el API la lógica y el endpoint de «Medidas correctivas con responsable y plazo» | 2 | Backend |
| Sprint 2 | US75 | Medidas correctivas con responsable y plazo | Sprint2-T075 | Construir en el panel web la interfaz de «Medidas correctivas con responsable y plazo» | 2 | Web |
| Sprint 2 | US75 | Medidas correctivas con responsable y plazo | Sprint2-T076 | Cubrir «Medidas correctivas con responsable y plazo» con pruebas automatizadas | 1 | QA |
| Sprint 2 | US76 | Aviso de accidente mortal dentro del plazo legal | Sprint2-T077 | Implementar en el API la lógica y el endpoint de «Aviso de accidente mortal dentro del plazo legal» | 1 | Backend |
| Sprint 2 | US76 | Aviso de accidente mortal dentro del plazo legal | Sprint2-T078 | Construir en el panel web la interfaz de «Aviso de accidente mortal dentro del plazo legal» | 1,5 | Web |
| Sprint 2 | US76 | Aviso de accidente mortal dentro del plazo legal | Sprint2-T079 | Cubrir «Aviso de accidente mortal dentro del plazo legal» con pruebas automatizadas | 0,5 | QA |
| Sprint 2 | US77 | Indicadores de accidentabilidad | Sprint2-T080 | Implementar en el API la lógica y el endpoint de «Indicadores de accidentabilidad» | 1,5 | Backend |
| Sprint 2 | US77 | Indicadores de accidentabilidad | Sprint2-T081 | Construir en el panel web la interfaz de «Indicadores de accidentabilidad» | 1,5 | Web |
| Sprint 2 | US77 | Indicadores de accidentabilidad | Sprint2-T082 | Construir en la aplicación Android la interfaz de «Indicadores de accidentabilidad» | 1,5 | Móvil |
| Sprint 2 | US77 | Indicadores de accidentabilidad | Sprint2-T083 | Cubrir «Indicadores de accidentabilidad» con pruebas automatizadas | 0,5 | QA |
| Sprint 2 | US78 | Registro de enfermedad ocupacional | Sprint2-T084 | Implementar en el API la lógica y el endpoint de «Registro de enfermedad ocupacional» | 2 | Backend |
| Sprint 2 | US78 | Registro de enfermedad ocupacional | Sprint2-T085 | Construir en el panel web la interfaz de «Registro de enfermedad ocupacional» | 2 | Web |
| Sprint 2 | US78 | Registro de enfermedad ocupacional | Sprint2-T086 | Cubrir «Registro de enfermedad ocupacional» con pruebas automatizadas | 1 | QA |
| Sprint 2 | US111 | Consentimiento informado de datos personales | Sprint2-T087 | Implementar en el API la lógica y el endpoint de «Consentimiento informado de datos personales» | 0,5 | Backend |
| Sprint 2 | US111 | Consentimiento informado de datos personales | Sprint2-T088 | Construir en el panel web la interfaz de «Consentimiento informado de datos personales» | 1 | Web |
| Sprint 2 | US111 | Consentimiento informado de datos personales | Sprint2-T089 | Construir en la aplicación Android la interfaz de «Consentimiento informado de datos personales» | 1 | Móvil |
| Sprint 2 | US111 | Consentimiento informado de datos personales | Sprint2-T090 | Cubrir «Consentimiento informado de datos personales» con pruebas automatizadas | 0,5 | QA |
| Sprint 2 | US112 | Ubicación opcional y revocable | Sprint2-T091 | Implementar en el API la lógica y el endpoint de «Ubicación opcional y revocable» | 0,5 | Backend |
| Sprint 2 | US112 | Ubicación opcional y revocable | Sprint2-T092 | Construir en el panel web la interfaz de «Ubicación opcional y revocable» | 1 | Web |
| Sprint 2 | US112 | Ubicación opcional y revocable | Sprint2-T093 | Construir en la aplicación Android la interfaz de «Ubicación opcional y revocable» | 1 | Móvil |
| Sprint 2 | US112 | Ubicación opcional y revocable | Sprint2-T094 | Cubrir «Ubicación opcional y revocable» con pruebas automatizadas | 0,5 | QA |
| Sprint 2 | US116 | Reporte anónimo de actos inseguros | Sprint2-T095 | Implementar en el API la lógica y el endpoint de «Reporte anónimo de actos inseguros» | 1,5 | Backend |
| Sprint 2 | US116 | Reporte anónimo de actos inseguros | Sprint2-T096 | Construir en el panel web la interfaz de «Reporte anónimo de actos inseguros» | 1,5 | Web |
| Sprint 2 | US116 | Reporte anónimo de actos inseguros | Sprint2-T097 | Construir en la aplicación Android la interfaz de «Reporte anónimo de actos inseguros» | 1,5 | Móvil |
| Sprint 2 | US116 | Reporte anónimo de actos inseguros | Sprint2-T098 | Cubrir «Reporte anónimo de actos inseguros» con pruebas automatizadas | 0,5 | QA |
| Sprint 2 | US117 | Reporte por voz | Sprint2-T099 | Implementar en el API la lógica y el endpoint de «Reporte por voz» | 3 | Backend |
| Sprint 2 | US117 | Reporte por voz | Sprint2-T100 | Construir en la aplicación Android la interfaz de «Reporte por voz» | 3,5 | Móvil |
| Sprint 2 | US117 | Reporte por voz | Sprint2-T101 | Cubrir «Reporte por voz» con pruebas automatizadas | 1,5 | QA |
| Sprint 2 | US125 | Aviso de datos de demostración | Sprint2-T102 | Implementar en el API la lógica y el endpoint de «Aviso de datos de demostración» | 0,5 | Backend |
| Sprint 2 | US125 | Aviso de datos de demostración | Sprint2-T103 | Construir en el panel web la interfaz de «Aviso de datos de demostración» | 0,5 | Web |
| Sprint 2 | US126 | Intervalo de confianza en los resultados | Sprint2-T104 | Implementar en el API la lógica y el endpoint de «Intervalo de confianza en los resultados» | 1 | Backend |
| Sprint 2 | US126 | Intervalo de confianza en los resultados | Sprint2-T105 | Construir en el panel web la interfaz de «Intervalo de confianza en los resultados» | 1,5 | Web |
| Sprint 2 | US126 | Intervalo de confianza en los resultados | Sprint2-T106 | Cubrir «Intervalo de confianza en los resultados» con pruebas automatizadas | 0,5 | QA |
| Sprint 2 | TS09 | Proxy de desarrollo | Sprint2-T107 | Configurar «Proxy de desarrollo» | 1,5 | DevOps |
| Sprint 2 | TS09 | Proxy de desarrollo | Sprint2-T108 | Verificar «Proxy de desarrollo» en el pipeline | 0,5 | DevOps |
| Sprint 2 | TS10 | Renovación transparente del token | Sprint2-T109 | Configurar «Renovación transparente del token» | 3,5 | DevOps |
| Sprint 2 | TS10 | Renovación transparente del token | Sprint2-T110 | Verificar «Renovación transparente del token» en el pipeline | 1,5 | DevOps |
| Sprint 2 | TS12 | Idempotencia en la creación de reportes | Sprint2-T111 | Configurar «Idempotencia en la creación de reportes» | 3,5 | DevOps |
| Sprint 2 | TS12 | Idempotencia en la creación de reportes | Sprint2-T112 | Verificar «Idempotencia en la creación de reportes» en el pipeline | 1,5 | DevOps |
| Sprint 2 | TS31 | Resolución de conflictos de sincronización | Sprint2-T113 | Configurar «Resolución de conflictos de sincronización» | 5,5 | DevOps |
| Sprint 2 | TS31 | Resolución de conflictos de sincronización | Sprint2-T114 | Verificar «Resolución de conflictos de sincronización» en el pipeline | 2,5 | DevOps |

---

#### Sprint 3 — Cuentas, registros obligatorios, capacitación y despliegue

| Campo | Valor |
|---|---|
| Hito | Tercer hito — AVANCE 2 · Sprint Review |
| Semanas del ciclo | 8 a 12 |
| Fechas | 12/10/2026 al 15/11/2026 |
| Objetivo | Dar al sistema su estructura y sus registros obligatorios —cuentas y áreas, matriz IPERC, control de EPP, inspecciones, capacitación, mapa de riesgos y documentación del SGSST— y dejar el producto desplegado en un entorno de pruebas. |
| Elementos del backlog | 55 |
| Story Points | 200 |
| Work-items | 160 |
| Horas estimadas | 200 |
| Incremento entregable | La empresa tiene usuarios con rol y áreas de trabajo; la matriz IPERC se registra, versiona y conserva su histórico; las entregas de EPP quedan con conformidad firmada y aviso de vencimiento; las inspecciones se programan y ejecutan con checklist; la capacitación, el mapa de riesgos y la documentación del SGSST están en el sistema. El producto corre en un entorno desplegado, no solo en las máquinas del equipo. |

El orden importa: la matriz IPERC, las entregas de EPP y las inspecciones se clasifican por área y por rol, de modo que la estructura organizativa tiene que existir antes que los registros que la referencian. El despliegue se incluye aquí y no antes porque desplegar un producto cuyo alcance todavía cambia obliga a rehacer la configuración en cada iteración.

| Sprint | User Story | Título | Work-Item | Descripción de la tarea | Estimación (h) | Área responsable |
|---|---|---|---|---|---|---|
| Sprint 3 | US01 | Registro de trabajador | Sprint3-T001 | Implementar en el API la lógica y el endpoint de «Registro de trabajador» | 1,5 | Backend |
| Sprint 3 | US01 | Registro de trabajador | Sprint3-T002 | Construir en el panel web la interfaz de «Registro de trabajador» | 1,5 | Web |
| Sprint 3 | US01 | Registro de trabajador | Sprint3-T003 | Construir en la aplicación Android la interfaz de «Registro de trabajador» | 1,5 | Móvil |
| Sprint 3 | US01 | Registro de trabajador | Sprint3-T004 | Cubrir «Registro de trabajador» con pruebas automatizadas | 0,5 | QA |
| Sprint 3 | US03 | Sesión persistente en campo | Sprint3-T005 | Implementar en el API la lógica y el endpoint de «Sesión persistente en campo» | 0,5 | Backend |
| Sprint 3 | US03 | Sesión persistente en campo | Sprint3-T006 | Construir en el panel web la interfaz de «Sesión persistente en campo» | 1 | Web |
| Sprint 3 | US03 | Sesión persistente en campo | Sprint3-T007 | Construir en la aplicación Android la interfaz de «Sesión persistente en campo» | 1 | Móvil |
| Sprint 3 | US03 | Sesión persistente en campo | Sprint3-T008 | Cubrir «Sesión persistente en campo» con pruebas automatizadas | 0,5 | QA |
| Sprint 3 | US05 | Gestión de áreas | Sprint3-T009 | Implementar en el API la lógica y el endpoint de «Gestión de áreas» | 0,5 | Backend |
| Sprint 3 | US05 | Gestión de áreas | Sprint3-T010 | Construir en el panel web la interfaz de «Gestión de áreas» | 1 | Web |
| Sprint 3 | US05 | Gestión de áreas | Sprint3-T011 | Cubrir «Gestión de áreas» con pruebas automatizadas | 0,5 | QA |
| Sprint 3 | US04 | Administración de usuarios | Sprint3-T012 | Implementar en el API la lógica y el endpoint de «Administración de usuarios» | 2 | Backend |
| Sprint 3 | US04 | Administración de usuarios | Sprint3-T013 | Construir en el panel web la interfaz de «Administración de usuarios» | 2 | Web |
| Sprint 3 | US04 | Administración de usuarios | Sprint3-T014 | Cubrir «Administración de usuarios» con pruebas automatizadas | 1 | QA |
| Sprint 3 | US41 | Cambio de rol de un usuario | Sprint3-T015 | Implementar en el API la lógica y el endpoint de «Cambio de rol de un usuario» | 0,5 | Backend |
| Sprint 3 | US41 | Cambio de rol de un usuario | Sprint3-T016 | Construir en el panel web la interfaz de «Cambio de rol de un usuario» | 1 | Web |
| Sprint 3 | US41 | Cambio de rol de un usuario | Sprint3-T017 | Cubrir «Cambio de rol de un usuario» con pruebas automatizadas | 0,5 | QA |
| Sprint 3 | US42 | Cierre de sesión | Sprint3-T018 | Implementar en el API la lógica y el endpoint de «Cierre de sesión» | 0,5 | Backend |
| Sprint 3 | US42 | Cierre de sesión | Sprint3-T019 | Construir en el panel web la interfaz de «Cierre de sesión» | 0,5 | Web |
| Sprint 3 | US19 | Consulta de la matriz en campo | Sprint3-T020 | Implementar en el API la lógica y el endpoint de «Consulta de la matriz en campo» | 0,5 | Backend |
| Sprint 3 | US19 | Consulta de la matriz en campo | Sprint3-T021 | Construir en el panel web la interfaz de «Consulta de la matriz en campo» | 1 | Web |
| Sprint 3 | US19 | Consulta de la matriz en campo | Sprint3-T022 | Construir en la aplicación Android la interfaz de «Consulta de la matriz en campo» | 1 | Móvil |
| Sprint 3 | US19 | Consulta de la matriz en campo | Sprint3-T023 | Cubrir «Consulta de la matriz en campo» con pruebas automatizadas | 0,5 | QA |
| Sprint 3 | US20 | Registro de peligros | Sprint3-T024 | Implementar en el API la lógica y el endpoint de «Registro de peligros» | 2 | Backend |
| Sprint 3 | US20 | Registro de peligros | Sprint3-T025 | Construir en el panel web la interfaz de «Registro de peligros» | 2 | Web |
| Sprint 3 | US20 | Registro de peligros | Sprint3-T026 | Cubrir «Registro de peligros» con pruebas automatizadas | 1 | QA |
| Sprint 3 | US21 | Versionado de la matriz | Sprint3-T027 | Implementar en el API la lógica y el endpoint de «Versionado de la matriz» | 2 | Backend |
| Sprint 3 | US21 | Versionado de la matriz | Sprint3-T028 | Construir en el panel web la interfaz de «Versionado de la matriz» | 2 | Web |
| Sprint 3 | US21 | Versionado de la matriz | Sprint3-T029 | Cubrir «Versionado de la matriz» con pruebas automatizadas | 1 | QA |
| Sprint 3 | US22 | Trazabilidad con el hallazgo de origen | Sprint3-T030 | Implementar en el API la lógica y el endpoint de «Trazabilidad con el hallazgo de origen» | 0,5 | Backend |
| Sprint 3 | US22 | Trazabilidad con el hallazgo de origen | Sprint3-T031 | Construir en el panel web la interfaz de «Trazabilidad con el hallazgo de origen» | 1 | Web |
| Sprint 3 | US22 | Trazabilidad con el hallazgo de origen | Sprint3-T032 | Construir en la aplicación Android la interfaz de «Trazabilidad con el hallazgo de origen» | 1 | Móvil |
| Sprint 3 | US22 | Trazabilidad con el hallazgo de origen | Sprint3-T033 | Cubrir «Trazabilidad con el hallazgo de origen» con pruebas automatizadas | 0,5 | QA |
| Sprint 3 | US52 | Consultar versiones anteriores de la matriz | Sprint3-T034 | Implementar en el API la lógica y el endpoint de «Consultar versiones anteriores de la matriz» | 2 | Backend |
| Sprint 3 | US52 | Consultar versiones anteriores de la matriz | Sprint3-T035 | Construir en el panel web la interfaz de «Consultar versiones anteriores de la matriz» | 2 | Web |
| Sprint 3 | US52 | Consultar versiones anteriores de la matriz | Sprint3-T036 | Cubrir «Consultar versiones anteriores de la matriz» con pruebas automatizadas | 1 | QA |
| Sprint 3 | US53 | Publicar una nueva versión de la matriz | Sprint3-T037 | Implementar en el API la lógica y el endpoint de «Publicar una nueva versión de la matriz» | 2 | Backend |
| Sprint 3 | US53 | Publicar una nueva versión de la matriz | Sprint3-T038 | Construir en el panel web la interfaz de «Publicar una nueva versión de la matriz» | 2 | Web |
| Sprint 3 | US53 | Publicar una nueva versión de la matriz | Sprint3-T039 | Cubrir «Publicar una nueva versión de la matriz» con pruebas automatizadas | 1 | QA |
| Sprint 3 | US54 | Retirar un peligro de la matriz | Sprint3-T040 | Implementar en el API la lógica y el endpoint de «Retirar un peligro de la matriz» | 0,5 | Backend |
| Sprint 3 | US54 | Retirar un peligro de la matriz | Sprint3-T041 | Construir en el panel web la interfaz de «Retirar un peligro de la matriz» | 1 | Web |
| Sprint 3 | US54 | Retirar un peligro de la matriz | Sprint3-T042 | Cubrir «Retirar un peligro de la matriz» con pruebas automatizadas | 0,5 | QA |
| Sprint 3 | US23 | Catálogo de EPP | Sprint3-T043 | Implementar en el API la lógica y el endpoint de «Catálogo de EPP» | 1 | Backend |
| Sprint 3 | US23 | Catálogo de EPP | Sprint3-T044 | Construir en el panel web la interfaz de «Catálogo de EPP» | 1,5 | Web |
| Sprint 3 | US23 | Catálogo de EPP | Sprint3-T045 | Cubrir «Catálogo de EPP» con pruebas automatizadas | 0,5 | QA |
| Sprint 3 | US24 | Registro de entrega | Sprint3-T046 | Implementar en el API la lógica y el endpoint de «Registro de entrega» | 1 | Backend |
| Sprint 3 | US24 | Registro de entrega | Sprint3-T047 | Construir en el panel web la interfaz de «Registro de entrega» | 1,5 | Web |
| Sprint 3 | US24 | Registro de entrega | Sprint3-T048 | Cubrir «Registro de entrega» con pruebas automatizadas | 0,5 | QA |
| Sprint 3 | US25 | Conformidad del trabajador | Sprint3-T049 | Implementar en el API la lógica y el endpoint de «Conformidad del trabajador» | 0,5 | Backend |
| Sprint 3 | US25 | Conformidad del trabajador | Sprint3-T050 | Construir en el panel web la interfaz de «Conformidad del trabajador» | 1 | Web |
| Sprint 3 | US25 | Conformidad del trabajador | Sprint3-T051 | Construir en la aplicación Android la interfaz de «Conformidad del trabajador» | 1 | Móvil |
| Sprint 3 | US25 | Conformidad del trabajador | Sprint3-T052 | Cubrir «Conformidad del trabajador» con pruebas automatizadas | 0,5 | QA |
| Sprint 3 | US26 | Alerta de EPP vencido | Sprint3-T053 | Implementar en el API la lógica y el endpoint de «Alerta de EPP vencido» | 0,5 | Backend |
| Sprint 3 | US26 | Alerta de EPP vencido | Sprint3-T054 | Construir en el panel web la interfaz de «Alerta de EPP vencido» | 0,5 | Web |
| Sprint 3 | US26 | Alerta de EPP vencido | Sprint3-T055 | Construir en la aplicación Android la interfaz de «Alerta de EPP vencido» | 0,5 | Móvil |
| Sprint 3 | US26 | Alerta de EPP vencido | Sprint3-T056 | Cubrir «Alerta de EPP vencido» con pruebas automatizadas | 0,5 | QA |
| Sprint 3 | US55 | Control de stock del catálogo | Sprint3-T057 | Implementar en el API la lógica y el endpoint de «Control de stock del catálogo» | 0,5 | Backend |
| Sprint 3 | US55 | Control de stock del catálogo | Sprint3-T058 | Construir en el panel web la interfaz de «Control de stock del catálogo» | 1 | Web |
| Sprint 3 | US55 | Control de stock del catálogo | Sprint3-T059 | Cubrir «Control de stock del catálogo» con pruebas automatizadas | 0,5 | QA |
| Sprint 3 | US27 | Programa de inspecciones | Sprint3-T060 | Implementar en el API la lógica y el endpoint de «Programa de inspecciones» | 2 | Backend |
| Sprint 3 | US27 | Programa de inspecciones | Sprint3-T061 | Construir en el panel web la interfaz de «Programa de inspecciones» | 2 | Web |
| Sprint 3 | US27 | Programa de inspecciones | Sprint3-T062 | Cubrir «Programa de inspecciones» con pruebas automatizadas | 1 | QA |
| Sprint 3 | US28 | Ejecución con checklist | Sprint3-T063 | Implementar en el API la lógica y el endpoint de «Ejecución con checklist» | 1,5 | Backend |
| Sprint 3 | US28 | Ejecución con checklist | Sprint3-T064 | Construir en el panel web la interfaz de «Ejecución con checklist» | 1,5 | Web |
| Sprint 3 | US28 | Ejecución con checklist | Sprint3-T065 | Construir en la aplicación Android la interfaz de «Ejecución con checklist» | 1,5 | Móvil |
| Sprint 3 | US28 | Ejecución con checklist | Sprint3-T066 | Cubrir «Ejecución con checklist» con pruebas automatizadas | 0,5 | QA |
| Sprint 3 | US29 | Inspecciones vencidas | Sprint3-T067 | Implementar en el API la lógica y el endpoint de «Inspecciones vencidas» | 0,5 | Backend |
| Sprint 3 | US29 | Inspecciones vencidas | Sprint3-T068 | Construir en el panel web la interfaz de «Inspecciones vencidas» | 1 | Web |
| Sprint 3 | US29 | Inspecciones vencidas | Sprint3-T069 | Construir en la aplicación Android la interfaz de «Inspecciones vencidas» | 1 | Móvil |
| Sprint 3 | US29 | Inspecciones vencidas | Sprint3-T070 | Cubrir «Inspecciones vencidas» con pruebas automatizadas | 0,5 | QA |
| Sprint 3 | US56 | Programar la siguiente inspección | Sprint3-T071 | Implementar en el API la lógica y el endpoint de «Programar la siguiente inspección» | 1 | Backend |
| Sprint 3 | US56 | Programar la siguiente inspección | Sprint3-T072 | Construir en el panel web la interfaz de «Programar la siguiente inspección» | 1,5 | Web |
| Sprint 3 | US56 | Programar la siguiente inspección | Sprint3-T073 | Cubrir «Programar la siguiente inspección» con pruebas automatizadas | 0,5 | QA |
| Sprint 3 | US57 | Cumplimiento por área | Sprint3-T074 | Implementar en el API la lógica y el endpoint de «Cumplimiento por área» | 1 | Backend |
| Sprint 3 | US57 | Cumplimiento por área | Sprint3-T075 | Construir en el panel web la interfaz de «Cumplimiento por área» | 1,5 | Web |
| Sprint 3 | US57 | Cumplimiento por área | Sprint3-T076 | Cubrir «Cumplimiento por área» con pruebas automatizadas | 0,5 | QA |
| Sprint 3 | US79 | Programa anual de capacitación | Sprint3-T077 | Implementar en el API la lógica y el endpoint de «Programa anual de capacitación» | 2 | Backend |
| Sprint 3 | US79 | Programa anual de capacitación | Sprint3-T078 | Construir en el panel web la interfaz de «Programa anual de capacitación» | 2 | Web |
| Sprint 3 | US79 | Programa anual de capacitación | Sprint3-T079 | Cubrir «Programa anual de capacitación» con pruebas automatizadas | 1 | QA |
| Sprint 3 | US80 | Registro de asistencia a capacitación | Sprint3-T080 | Implementar en el API la lógica y el endpoint de «Registro de asistencia a capacitación» | 2 | Backend |
| Sprint 3 | US80 | Registro de asistencia a capacitación | Sprint3-T081 | Construir en la aplicación Android la interfaz de «Registro de asistencia a capacitación» | 2 | Móvil |
| Sprint 3 | US80 | Registro de asistencia a capacitación | Sprint3-T082 | Cubrir «Registro de asistencia a capacitación» con pruebas automatizadas | 1 | QA |
| Sprint 3 | US81 | Inducción del personal nuevo | Sprint3-T083 | Implementar en el API la lógica y el endpoint de «Inducción del personal nuevo» | 2 | Backend |
| Sprint 3 | US81 | Inducción del personal nuevo | Sprint3-T084 | Construir en el panel web la interfaz de «Inducción del personal nuevo» | 2 | Web |
| Sprint 3 | US81 | Inducción del personal nuevo | Sprint3-T085 | Cubrir «Inducción del personal nuevo» con pruebas automatizadas | 1 | QA |
| Sprint 3 | US82 | Alerta de capacitación vencida | Sprint3-T086 | Implementar en el API la lógica y el endpoint de «Alerta de capacitación vencida» | 1 | Backend |
| Sprint 3 | US82 | Alerta de capacitación vencida | Sprint3-T087 | Construir en el panel web la interfaz de «Alerta de capacitación vencida» | 1,5 | Web |
| Sprint 3 | US82 | Alerta de capacitación vencida | Sprint3-T088 | Cubrir «Alerta de capacitación vencida» con pruebas automatizadas | 0,5 | QA |
| Sprint 3 | US83 | Consultar mis capacitaciones | Sprint3-T089 | Implementar en el API la lógica y el endpoint de «Consultar mis capacitaciones» | 1 | Backend |
| Sprint 3 | US83 | Consultar mis capacitaciones | Sprint3-T090 | Construir en la aplicación Android la interfaz de «Consultar mis capacitaciones» | 1,5 | Móvil |
| Sprint 3 | US83 | Consultar mis capacitaciones | Sprint3-T091 | Cubrir «Consultar mis capacitaciones» con pruebas automatizadas | 0,5 | QA |
| Sprint 3 | US84 | Registro de simulacros | Sprint3-T092 | Implementar en el API la lógica y el endpoint de «Registro de simulacros» | 1 | Backend |
| Sprint 3 | US84 | Registro de simulacros | Sprint3-T093 | Construir en el panel web la interfaz de «Registro de simulacros» | 1,5 | Web |
| Sprint 3 | US84 | Registro de simulacros | Sprint3-T094 | Cubrir «Registro de simulacros» con pruebas automatizadas | 0,5 | QA |
| Sprint 3 | US85 | Mapa de riesgos por área | Sprint3-T095 | Implementar en el API la lógica y el endpoint de «Mapa de riesgos por área» | 3 | Backend |
| Sprint 3 | US85 | Mapa de riesgos por área | Sprint3-T096 | Construir en el panel web la interfaz de «Mapa de riesgos por área» | 3,5 | Web |
| Sprint 3 | US85 | Mapa de riesgos por área | Sprint3-T097 | Cubrir «Mapa de riesgos por área» con pruebas automatizadas | 1,5 | QA |
| Sprint 3 | US86 | Consultar el mapa de riesgos en campo | Sprint3-T098 | Implementar en el API la lógica y el endpoint de «Consultar el mapa de riesgos en campo» | 1 | Backend |
| Sprint 3 | US86 | Consultar el mapa de riesgos en campo | Sprint3-T099 | Construir en la aplicación Android la interfaz de «Consultar el mapa de riesgos en campo» | 1,5 | Móvil |
| Sprint 3 | US86 | Consultar el mapa de riesgos en campo | Sprint3-T100 | Cubrir «Consultar el mapa de riesgos en campo» con pruebas automatizadas | 0,5 | QA |
| Sprint 3 | US87 | Inventario de señalización | Sprint3-T101 | Implementar en el API la lógica y el endpoint de «Inventario de señalización» | 1 | Backend |
| Sprint 3 | US87 | Inventario de señalización | Sprint3-T102 | Construir en el panel web la interfaz de «Inventario de señalización» | 1,5 | Web |
| Sprint 3 | US87 | Inventario de señalización | Sprint3-T103 | Cubrir «Inventario de señalización» con pruebas automatizadas | 0,5 | QA |
| Sprint 3 | US88 | Ubicar el área por código QR | Sprint3-T104 | Implementar en el API la lógica y el endpoint de «Ubicar el área por código QR» | 2 | Backend |
| Sprint 3 | US88 | Ubicar el área por código QR | Sprint3-T105 | Construir en la aplicación Android la interfaz de «Ubicar el área por código QR» | 2 | Móvil |
| Sprint 3 | US88 | Ubicar el área por código QR | Sprint3-T106 | Cubrir «Ubicar el área por código QR» con pruebas automatizadas | 1 | QA |
| Sprint 3 | US89 | Política de SST publicada | Sprint3-T107 | Implementar en el API la lógica y el endpoint de «Política de SST publicada» | 0,5 | Backend |
| Sprint 3 | US89 | Política de SST publicada | Sprint3-T108 | Construir en el panel web la interfaz de «Política de SST publicada» | 1 | Web |
| Sprint 3 | US89 | Política de SST publicada | Sprint3-T109 | Construir en la aplicación Android la interfaz de «Política de SST publicada» | 1 | Móvil |
| Sprint 3 | US89 | Política de SST publicada | Sprint3-T110 | Cubrir «Política de SST publicada» con pruebas automatizadas | 0,5 | QA |
| Sprint 3 | US90 | Reglamento Interno de SST | Sprint3-T111 | Implementar en el API la lógica y el endpoint de «Reglamento Interno de SST» | 0,5 | Backend |
| Sprint 3 | US90 | Reglamento Interno de SST | Sprint3-T112 | Construir en el panel web la interfaz de «Reglamento Interno de SST» | 1 | Web |
| Sprint 3 | US90 | Reglamento Interno de SST | Sprint3-T113 | Construir en la aplicación Android la interfaz de «Reglamento Interno de SST» | 1 | Móvil |
| Sprint 3 | US90 | Reglamento Interno de SST | Sprint3-T114 | Cubrir «Reglamento Interno de SST» con pruebas automatizadas | 0,5 | QA |
| Sprint 3 | US91 | Plan y programa anual de SST | Sprint3-T115 | Implementar en el API la lógica y el endpoint de «Plan y programa anual de SST» | 2 | Backend |
| Sprint 3 | US91 | Plan y programa anual de SST | Sprint3-T116 | Construir en el panel web la interfaz de «Plan y programa anual de SST» | 2 | Web |
| Sprint 3 | US91 | Plan y programa anual de SST | Sprint3-T117 | Cubrir «Plan y programa anual de SST» con pruebas automatizadas | 1 | QA |
| Sprint 3 | US92 | Control de versiones de documentos | Sprint3-T118 | Implementar en el API la lógica y el endpoint de «Control de versiones de documentos» | 2 | Backend |
| Sprint 3 | US92 | Control de versiones de documentos | Sprint3-T119 | Construir en el panel web la interfaz de «Control de versiones de documentos» | 2 | Web |
| Sprint 3 | US92 | Control de versiones de documentos | Sprint3-T120 | Cubrir «Control de versiones de documentos» con pruebas automatizadas | 1 | QA |
| Sprint 3 | US118 | Firma del trabajador en la entrega de EPP | Sprint3-T121 | Implementar en el API la lógica y el endpoint de «Firma del trabajador en la entrega de EPP» | 2 | Backend |
| Sprint 3 | US118 | Firma del trabajador en la entrega de EPP | Sprint3-T122 | Construir en la aplicación Android la interfaz de «Firma del trabajador en la entrega de EPP» | 2 | Móvil |
| Sprint 3 | US118 | Firma del trabajador en la entrega de EPP | Sprint3-T123 | Cubrir «Firma del trabajador en la entrega de EPP» con pruebas automatizadas | 1 | QA |
| Sprint 3 | US119 | Adjuntar evidencia en inspecciones | Sprint3-T124 | Implementar en el API la lógica y el endpoint de «Adjuntar evidencia en inspecciones» | 1 | Backend |
| Sprint 3 | US119 | Adjuntar evidencia en inspecciones | Sprint3-T125 | Construir en la aplicación Android la interfaz de «Adjuntar evidencia en inspecciones» | 1,5 | Móvil |
| Sprint 3 | US119 | Adjuntar evidencia en inspecciones | Sprint3-T126 | Cubrir «Adjuntar evidencia en inspecciones» con pruebas automatizadas | 0,5 | QA |
| Sprint 3 | US120 | Generar hallazgo desde una inspección | Sprint3-T127 | Implementar en el API la lógica y el endpoint de «Generar hallazgo desde una inspección» | 0,5 | Backend |
| Sprint 3 | US120 | Generar hallazgo desde una inspección | Sprint3-T128 | Construir en el panel web la interfaz de «Generar hallazgo desde una inspección» | 1 | Web |
| Sprint 3 | US120 | Generar hallazgo desde una inspección | Sprint3-T129 | Construir en la aplicación Android la interfaz de «Generar hallazgo desde una inspección» | 1 | Móvil |
| Sprint 3 | US120 | Generar hallazgo desde una inspección | Sprint3-T130 | Cubrir «Generar hallazgo desde una inspección» con pruebas automatizadas | 0,5 | QA |
| Sprint 3 | TS03 | Documentación viva del API | Sprint3-T131 | Configurar «Documentación viva del API» | 1,5 | DevOps |
| Sprint 3 | TS03 | Documentación viva del API | Sprint3-T132 | Verificar «Documentación viva del API» en el pipeline | 0,5 | DevOps |
| Sprint 3 | TS04 | Datos de demostración | Sprint3-T133 | Configurar «Datos de demostración» | 3,5 | DevOps |
| Sprint 3 | TS04 | Datos de demostración | Sprint3-T134 | Verificar «Datos de demostración» en el pipeline | 1,5 | DevOps |
| Sprint 3 | TS06 | Fin de línea normalizado | Sprint3-T135 | Configurar «Fin de línea normalizado» | 1,5 | DevOps |
| Sprint 3 | TS06 | Fin de línea normalizado | Sprint3-T136 | Verificar «Fin de línea normalizado» en el pipeline | 0,5 | DevOps |
| Sprint 3 | TS07 | Validación local del mensaje de commit | Sprint3-T137 | Configurar «Validación local del mensaje de commit» | 1,5 | DevOps |
| Sprint 3 | TS07 | Validación local del mensaje de commit | Sprint3-T138 | Verificar «Validación local del mensaje de commit» en el pipeline | 0,5 | DevOps |
| Sprint 3 | TS08 | Configuración por variables de entorno | Sprint3-T139 | Configurar «Configuración por variables de entorno» | 2 | DevOps |
| Sprint 3 | TS08 | Configuración por variables de entorno | Sprint3-T140 | Verificar «Configuración por variables de entorno» en el pipeline | 1 | DevOps |
| Sprint 3 | TS11 | Aislamiento entre empresas | Sprint3-T141 | Configurar «Aislamiento entre empresas» | 3,5 | DevOps |
| Sprint 3 | TS11 | Aislamiento entre empresas | Sprint3-T142 | Verificar «Aislamiento entre empresas» en el pipeline | 1,5 | DevOps |
| Sprint 3 | TS13 | Migraciones verificadas en integración | Sprint3-T143 | Configurar «Migraciones verificadas en integración» | 1,5 | DevOps |
| Sprint 3 | TS13 | Migraciones verificadas en integración | Sprint3-T144 | Verificar «Migraciones verificadas en integración» en el pipeline | 0,5 | DevOps |
| Sprint 3 | TS19 | Correo transaccional | Sprint3-T145 | Configurar «Correo transaccional» | 2 | DevOps |
| Sprint 3 | TS19 | Correo transaccional | Sprint3-T146 | Verificar «Correo transaccional» en el pipeline | 1 | DevOps |
| Sprint 3 | TS21 | Respaldo automático y restauración probada | Sprint3-T147 | Configurar «Respaldo automático y restauración probada» | 3,5 | DevOps |
| Sprint 3 | TS21 | Respaldo automático y restauración probada | Sprint3-T148 | Verificar «Respaldo automático y restauración probada» en el pipeline | 1,5 | DevOps |
| Sprint 3 | TS22 | Almacenamiento de archivos en servicio de objetos | Sprint3-T149 | Configurar «Almacenamiento de archivos en servicio de objetos» | 3,5 | DevOps |
| Sprint 3 | TS22 | Almacenamiento de archivos en servicio de objetos | Sprint3-T150 | Verificar «Almacenamiento de archivos en servicio de objetos» en el pipeline | 1,5 | DevOps |
| Sprint 3 | TS23 | Observabilidad del backend | Sprint3-T151 | Configurar «Observabilidad del backend» | 2 | DevOps |
| Sprint 3 | TS23 | Observabilidad del backend | Sprint3-T152 | Verificar «Observabilidad del backend» en el pipeline | 1 | DevOps |
| Sprint 3 | TS24 | Reporte de errores del cliente | Sprint3-T153 | Configurar «Reporte de errores del cliente» | 2 | DevOps |
| Sprint 3 | TS24 | Reporte de errores del cliente | Sprint3-T154 | Verificar «Reporte de errores del cliente» en el pipeline | 1 | DevOps |
| Sprint 3 | TS25 | Limitación de tasa de peticiones | Sprint3-T155 | Configurar «Limitación de tasa de peticiones» | 1,5 | DevOps |
| Sprint 3 | TS25 | Limitación de tasa de peticiones | Sprint3-T156 | Verificar «Limitación de tasa de peticiones» en el pipeline | 0,5 | DevOps |
| Sprint 3 | TS28 | Despliegue automatizado al entorno de pruebas | Sprint3-T157 | Configurar «Despliegue automatizado al entorno de pruebas» | 3,5 | DevOps |
| Sprint 3 | TS28 | Despliegue automatizado al entorno de pruebas | Sprint3-T158 | Verificar «Despliegue automatizado al entorno de pruebas» en el pipeline | 1,5 | DevOps |
| Sprint 3 | TS30 | Versionado del API | Sprint3-T159 | Configurar «Versionado del API» | 3,5 | DevOps |
| Sprint 3 | TS30 | Versionado del API | Sprint3-T160 | Verificar «Versionado del API» en el pipeline | 1,5 | DevOps |

---

#### Sprint 4 — Comité, evidencia, contratistas, notificaciones y seguridad

| Campo | Valor |
|---|---|
| Hito | Cuarto hito — TB2 · Release Review |
| Semanas del ciclo | 13 a 15 |
| Fechas | 16/11/2026 al 06/12/2026 |
| Objetivo | Cerrar el expediente y el servicio: comité de SST con sus actas, indicadores y evidencia exportable, contratistas, monitoreo de agentes, notificaciones, gestión de la cuenta, seguridad de los datos personales y calidad de uso. |
| Elementos del backlog | 56 |
| Story Points | 239 |
| Work-items | 168 |
| Horas estimadas | 239 |
| Incremento entregable | El comité queda constituido con representación paritaria, sus actas verifican quórum y sus acuerdos tienen responsable y plazo. Los indicadores y cada registro obligatorio se exportan a Excel. El sistema avisa por notificación lo que vence o queda sin atender, gestiona contratistas y monitoreo de agentes, y protege los datos personales con auditoría de accesos, cifrado y política de retención. |

Este sprint cierra el alcance del producto: a partir de aquí Resguardo sustituye el expediente en papel para los registros que la Ley N° 29783 exige, y lo que quede fuera tendría que salir del alcance, no quedar pendiente.

| Sprint | User Story | Título | Work-Item | Descripción de la tarea | Estimación (h) | Área responsable |
|---|---|---|---|---|---|---|
| Sprint 4 | US36 | Tasa de cumplimiento de inspecciones | Sprint4-T001 | Implementar en el API la lógica y el endpoint de «Tasa de cumplimiento de inspecciones» | 1,5 | Backend |
| Sprint 4 | US36 | Tasa de cumplimiento de inspecciones | Sprint4-T002 | Construir en el panel web la interfaz de «Tasa de cumplimiento de inspecciones» | 1,5 | Web |
| Sprint 4 | US36 | Tasa de cumplimiento de inspecciones | Sprint4-T003 | Construir en la aplicación Android la interfaz de «Tasa de cumplimiento de inspecciones» | 1,5 | Móvil |
| Sprint 4 | US36 | Tasa de cumplimiento de inspecciones | Sprint4-T004 | Cubrir «Tasa de cumplimiento de inspecciones» con pruebas automatizadas | 0,5 | QA |
| Sprint 4 | US30 | Constitución del comité | Sprint4-T005 | Implementar en el API la lógica y el endpoint de «Constitución del comité» | 1 | Backend |
| Sprint 4 | US30 | Constitución del comité | Sprint4-T006 | Construir en el panel web la interfaz de «Constitución del comité» | 1,5 | Web |
| Sprint 4 | US30 | Constitución del comité | Sprint4-T007 | Cubrir «Constitución del comité» con pruebas automatizadas | 0,5 | QA |
| Sprint 4 | US31 | Miembros y paridad | Sprint4-T008 | Implementar en el API la lógica y el endpoint de «Miembros y paridad» | 2 | Backend |
| Sprint 4 | US31 | Miembros y paridad | Sprint4-T009 | Construir en el panel web la interfaz de «Miembros y paridad» | 2 | Web |
| Sprint 4 | US31 | Miembros y paridad | Sprint4-T010 | Cubrir «Miembros y paridad» con pruebas automatizadas | 1 | QA |
| Sprint 4 | US32 | Acta de reunión | Sprint4-T011 | Implementar en el API la lógica y el endpoint de «Acta de reunión» | 2 | Backend |
| Sprint 4 | US32 | Acta de reunión | Sprint4-T012 | Construir en el panel web la interfaz de «Acta de reunión» | 2 | Web |
| Sprint 4 | US32 | Acta de reunión | Sprint4-T013 | Cubrir «Acta de reunión» con pruebas automatizadas | 1 | QA |
| Sprint 4 | US33 | Control de quórum | Sprint4-T014 | Implementar en el API la lógica y el endpoint de «Control de quórum» | 0,5 | Backend |
| Sprint 4 | US33 | Control de quórum | Sprint4-T015 | Construir en el panel web la interfaz de «Control de quórum» | 1 | Web |
| Sprint 4 | US33 | Control de quórum | Sprint4-T016 | Construir en la aplicación Android la interfaz de «Control de quórum» | 1 | Móvil |
| Sprint 4 | US33 | Control de quórum | Sprint4-T017 | Cubrir «Control de quórum» con pruebas automatizadas | 0,5 | QA |
| Sprint 4 | US34 | Acuerdos con responsable y plazo | Sprint4-T018 | Implementar en el API la lógica y el endpoint de «Acuerdos con responsable y plazo» | 1 | Backend |
| Sprint 4 | US34 | Acuerdos con responsable y plazo | Sprint4-T019 | Construir en el panel web la interfaz de «Acuerdos con responsable y plazo» | 1,5 | Web |
| Sprint 4 | US34 | Acuerdos con responsable y plazo | Sprint4-T020 | Cubrir «Acuerdos con responsable y plazo» con pruebas automatizadas | 0,5 | QA |
| Sprint 4 | US58 | Advertencia de comité no paritario | Sprint4-T021 | Implementar en el API la lógica y el endpoint de «Advertencia de comité no paritario» | 0,5 | Backend |
| Sprint 4 | US58 | Advertencia de comité no paritario | Sprint4-T022 | Construir en el panel web la interfaz de «Advertencia de comité no paritario» | 1 | Web |
| Sprint 4 | US58 | Advertencia de comité no paritario | Sprint4-T023 | Cubrir «Advertencia de comité no paritario» con pruebas automatizadas | 0,5 | QA |
| Sprint 4 | US59 | Seguimiento del estado de los acuerdos | Sprint4-T024 | Implementar en el API la lógica y el endpoint de «Seguimiento del estado de los acuerdos» | 0,5 | Backend |
| Sprint 4 | US59 | Seguimiento del estado de los acuerdos | Sprint4-T025 | Construir en el panel web la interfaz de «Seguimiento del estado de los acuerdos» | 1 | Web |
| Sprint 4 | US59 | Seguimiento del estado de los acuerdos | Sprint4-T026 | Cubrir «Seguimiento del estado de los acuerdos» con pruebas automatizadas | 0,5 | QA |
| Sprint 4 | US60 | Consultar las actas desde el celular | Sprint4-T027 | Implementar en el API la lógica y el endpoint de «Consultar las actas desde el celular» | 1 | Backend |
| Sprint 4 | US60 | Consultar las actas desde el celular | Sprint4-T028 | Construir en la aplicación Android la interfaz de «Consultar las actas desde el celular» | 1,5 | Móvil |
| Sprint 4 | US60 | Consultar las actas desde el celular | Sprint4-T029 | Cubrir «Consultar las actas desde el celular» con pruebas automatizadas | 0,5 | QA |
| Sprint 4 | US37 | Exportación de evidencia | Sprint4-T030 | Implementar en el API la lógica y el endpoint de «Exportación de evidencia» | 3 | Backend |
| Sprint 4 | US37 | Exportación de evidencia | Sprint4-T031 | Construir en el panel web la interfaz de «Exportación de evidencia» | 3,5 | Web |
| Sprint 4 | US37 | Exportación de evidencia | Sprint4-T032 | Cubrir «Exportación de evidencia» con pruebas automatizadas | 1,5 | QA |
| Sprint 4 | US61 | MTTR por severidad | Sprint4-T033 | Implementar en el API la lógica y el endpoint de «MTTR por severidad» | 0,5 | Backend |
| Sprint 4 | US61 | MTTR por severidad | Sprint4-T034 | Construir en el panel web la interfaz de «MTTR por severidad» | 1 | Web |
| Sprint 4 | US61 | MTTR por severidad | Sprint4-T035 | Construir en la aplicación Android la interfaz de «MTTR por severidad» | 1 | Móvil |
| Sprint 4 | US61 | MTTR por severidad | Sprint4-T036 | Cubrir «MTTR por severidad» con pruebas automatizadas | 0,5 | QA |
| Sprint 4 | US62 | Exportar cada registro obligatorio | Sprint4-T037 | Implementar en el API la lógica y el endpoint de «Exportar cada registro obligatorio» | 1 | Backend |
| Sprint 4 | US62 | Exportar cada registro obligatorio | Sprint4-T038 | Construir en el panel web la interfaz de «Exportar cada registro obligatorio» | 1,5 | Web |
| Sprint 4 | US62 | Exportar cada registro obligatorio | Sprint4-T039 | Cubrir «Exportar cada registro obligatorio» con pruebas automatizadas | 0,5 | QA |
| Sprint 4 | US63 | Resumen de hallazgos | Sprint4-T040 | Implementar en el API la lógica y el endpoint de «Resumen de hallazgos» | 0,5 | Backend |
| Sprint 4 | US63 | Resumen de hallazgos | Sprint4-T041 | Construir en el panel web la interfaz de «Resumen de hallazgos» | 1 | Web |
| Sprint 4 | US63 | Resumen de hallazgos | Sprint4-T042 | Construir en la aplicación Android la interfaz de «Resumen de hallazgos» | 1 | Móvil |
| Sprint 4 | US63 | Resumen de hallazgos | Sprint4-T043 | Cubrir «Resumen de hallazgos» con pruebas automatizadas | 0,5 | QA |
| Sprint 4 | US65 | Identidad visual consistente | Sprint4-T044 | Implementar en el API la lógica y el endpoint de «Identidad visual consistente» | 1,5 | Backend |
| Sprint 4 | US65 | Identidad visual consistente | Sprint4-T045 | Construir en el panel web la interfaz de «Identidad visual consistente» | 1,5 | Web |
| Sprint 4 | US65 | Identidad visual consistente | Sprint4-T046 | Construir en la aplicación Android la interfaz de «Identidad visual consistente» | 1,5 | Móvil |
| Sprint 4 | US65 | Identidad visual consistente | Sprint4-T047 | Cubrir «Identidad visual consistente» con pruebas automatizadas | 0,5 | QA |
| Sprint 4 | US66 | Navegación siempre accesible | Sprint4-T048 | Implementar en el API la lógica y el endpoint de «Navegación siempre accesible» | 0,5 | Backend |
| Sprint 4 | US66 | Navegación siempre accesible | Sprint4-T049 | Construir en el panel web la interfaz de «Navegación siempre accesible» | 0,5 | Web |
| Sprint 4 | US66 | Navegación siempre accesible | Sprint4-T050 | Construir en la aplicación Android la interfaz de «Navegación siempre accesible» | 0,5 | Móvil |
| Sprint 4 | US66 | Navegación siempre accesible | Sprint4-T051 | Cubrir «Navegación siempre accesible» con pruebas automatizadas | 0,5 | QA |
| Sprint 4 | US67 | Uso desde pantallas pequeñas | Sprint4-T052 | Implementar en el API la lógica y el endpoint de «Uso desde pantallas pequeñas» | 2 | Backend |
| Sprint 4 | US67 | Uso desde pantallas pequeñas | Sprint4-T053 | Construir en el panel web la interfaz de «Uso desde pantallas pequeñas» | 2 | Web |
| Sprint 4 | US67 | Uso desde pantallas pequeñas | Sprint4-T054 | Cubrir «Uso desde pantallas pequeñas» con pruebas automatizadas | 1 | QA |
| Sprint 4 | US68 | Errores comprensibles | Sprint4-T055 | Implementar en el API la lógica y el endpoint de «Errores comprensibles» | 0,5 | Backend |
| Sprint 4 | US68 | Errores comprensibles | Sprint4-T056 | Construir en el panel web la interfaz de «Errores comprensibles» | 1 | Web |
| Sprint 4 | US68 | Errores comprensibles | Sprint4-T057 | Construir en la aplicación Android la interfaz de «Errores comprensibles» | 1 | Móvil |
| Sprint 4 | US68 | Errores comprensibles | Sprint4-T058 | Cubrir «Errores comprensibles» con pruebas automatizadas | 0,5 | QA |
| Sprint 4 | US93 | Registro de monitoreo de agentes | Sprint4-T059 | Implementar en el API la lógica y el endpoint de «Registro de monitoreo de agentes» | 2 | Backend |
| Sprint 4 | US93 | Registro de monitoreo de agentes | Sprint4-T060 | Construir en el panel web la interfaz de «Registro de monitoreo de agentes» | 2 | Web |
| Sprint 4 | US93 | Registro de monitoreo de agentes | Sprint4-T061 | Cubrir «Registro de monitoreo de agentes» con pruebas automatizadas | 1 | QA |
| Sprint 4 | US94 | Alerta por exceder el límite permisible | Sprint4-T062 | Implementar en el API la lógica y el endpoint de «Alerta por exceder el límite permisible» | 1 | Backend |
| Sprint 4 | US94 | Alerta por exceder el límite permisible | Sprint4-T063 | Construir en el panel web la interfaz de «Alerta por exceder el límite permisible» | 1,5 | Web |
| Sprint 4 | US94 | Alerta por exceder el límite permisible | Sprint4-T064 | Cubrir «Alerta por exceder el límite permisible» con pruebas automatizadas | 0,5 | QA |
| Sprint 4 | US95 | Programa de monitoreo | Sprint4-T065 | Implementar en el API la lógica y el endpoint de «Programa de monitoreo» | 1 | Backend |
| Sprint 4 | US95 | Programa de monitoreo | Sprint4-T066 | Construir en el panel web la interfaz de «Programa de monitoreo» | 1,5 | Web |
| Sprint 4 | US95 | Programa de monitoreo | Sprint4-T067 | Cubrir «Programa de monitoreo» con pruebas automatizadas | 0,5 | QA |
| Sprint 4 | US96 | Registro de empresa contratista | Sprint4-T068 | Implementar en el API la lógica y el endpoint de «Registro de empresa contratista» | 2 | Backend |
| Sprint 4 | US96 | Registro de empresa contratista | Sprint4-T069 | Construir en el panel web la interfaz de «Registro de empresa contratista» | 2 | Web |
| Sprint 4 | US96 | Registro de empresa contratista | Sprint4-T070 | Cubrir «Registro de empresa contratista» con pruebas automatizadas | 1 | QA |
| Sprint 4 | US97 | Documentación de seguridad de la contratista | Sprint4-T071 | Implementar en el API la lógica y el endpoint de «Documentación de seguridad de la contratista» | 2 | Backend |
| Sprint 4 | US97 | Documentación de seguridad de la contratista | Sprint4-T072 | Construir en el panel web la interfaz de «Documentación de seguridad de la contratista» | 2 | Web |
| Sprint 4 | US97 | Documentación de seguridad de la contratista | Sprint4-T073 | Cubrir «Documentación de seguridad de la contratista» con pruebas automatizadas | 1 | QA |
| Sprint 4 | US98 | Trabajadores de contratista reportando | Sprint4-T074 | Implementar en el API la lógica y el endpoint de «Trabajadores de contratista reportando» | 2 | Backend |
| Sprint 4 | US98 | Trabajadores de contratista reportando | Sprint4-T075 | Construir en la aplicación Android la interfaz de «Trabajadores de contratista reportando» | 2 | Móvil |
| Sprint 4 | US98 | Trabajadores de contratista reportando | Sprint4-T076 | Cubrir «Trabajadores de contratista reportando» con pruebas automatizadas | 1 | QA |
| Sprint 4 | US99 | Permiso de trabajo de alto riesgo | Sprint4-T077 | Implementar en el API la lógica y el endpoint de «Permiso de trabajo de alto riesgo» | 2 | Backend |
| Sprint 4 | US99 | Permiso de trabajo de alto riesgo | Sprint4-T078 | Construir en el panel web la interfaz de «Permiso de trabajo de alto riesgo» | 2,5 | Web |
| Sprint 4 | US99 | Permiso de trabajo de alto riesgo | Sprint4-T079 | Construir en la aplicación Android la interfaz de «Permiso de trabajo de alto riesgo» | 2,5 | Móvil |
| Sprint 4 | US99 | Permiso de trabajo de alto riesgo | Sprint4-T080 | Cubrir «Permiso de trabajo de alto riesgo» con pruebas automatizadas | 1 | QA |
| Sprint 4 | US100 | Aviso de hallazgo crítico sin asignar | Sprint4-T081 | Implementar en el API la lógica y el endpoint de «Aviso de hallazgo crítico sin asignar» | 0,5 | Backend |
| Sprint 4 | US100 | Aviso de hallazgo crítico sin asignar | Sprint4-T082 | Construir en el panel web la interfaz de «Aviso de hallazgo crítico sin asignar» | 1 | Web |
| Sprint 4 | US100 | Aviso de hallazgo crítico sin asignar | Sprint4-T083 | Construir en la aplicación Android la interfaz de «Aviso de hallazgo crítico sin asignar» | 1 | Móvil |
| Sprint 4 | US100 | Aviso de hallazgo crítico sin asignar | Sprint4-T084 | Cubrir «Aviso de hallazgo crítico sin asignar» con pruebas automatizadas | 0,5 | QA |
| Sprint 4 | US101 | Aviso de cierre al reportante | Sprint4-T085 | Implementar en el API la lógica y el endpoint de «Aviso de cierre al reportante» | 0,5 | Backend |
| Sprint 4 | US101 | Aviso de cierre al reportante | Sprint4-T086 | Construir en la aplicación Android la interfaz de «Aviso de cierre al reportante» | 1 | Móvil |
| Sprint 4 | US101 | Aviso de cierre al reportante | Sprint4-T087 | Cubrir «Aviso de cierre al reportante» con pruebas automatizadas | 0,5 | QA |
| Sprint 4 | US102 | Aviso de asignación | Sprint4-T088 | Implementar en el API la lógica y el endpoint de «Aviso de asignación» | 0,5 | Backend |
| Sprint 4 | US102 | Aviso de asignación | Sprint4-T089 | Construir en el panel web la interfaz de «Aviso de asignación» | 0,5 | Web |
| Sprint 4 | US102 | Aviso de asignación | Sprint4-T090 | Construir en la aplicación Android la interfaz de «Aviso de asignación» | 0,5 | Móvil |
| Sprint 4 | US102 | Aviso de asignación | Sprint4-T091 | Cubrir «Aviso de asignación» con pruebas automatizadas | 0,5 | QA |
| Sprint 4 | US103 | Resumen diario para el comité | Sprint4-T092 | Implementar en el API la lógica y el endpoint de «Resumen diario para el comité» | 1 | Backend |
| Sprint 4 | US103 | Resumen diario para el comité | Sprint4-T093 | Construir en el panel web la interfaz de «Resumen diario para el comité» | 1,5 | Web |
| Sprint 4 | US103 | Resumen diario para el comité | Sprint4-T094 | Cubrir «Resumen diario para el comité» con pruebas automatizadas | 0,5 | QA |
| Sprint 4 | US104 | Aviso de acuerdo del comité por vencer | Sprint4-T095 | Implementar en el API la lógica y el endpoint de «Aviso de acuerdo del comité por vencer» | 0,5 | Backend |
| Sprint 4 | US104 | Aviso de acuerdo del comité por vencer | Sprint4-T096 | Construir en el panel web la interfaz de «Aviso de acuerdo del comité por vencer» | 0,5 | Web |
| Sprint 4 | US104 | Aviso de acuerdo del comité por vencer | Sprint4-T097 | Construir en la aplicación Android la interfaz de «Aviso de acuerdo del comité por vencer» | 0,5 | Móvil |
| Sprint 4 | US104 | Aviso de acuerdo del comité por vencer | Sprint4-T098 | Cubrir «Aviso de acuerdo del comité por vencer» con pruebas automatizadas | 0,5 | QA |
| Sprint 4 | US105 | Preferencias de notificación | Sprint4-T099 | Implementar en el API la lógica y el endpoint de «Preferencias de notificación» | 0,5 | Backend |
| Sprint 4 | US105 | Preferencias de notificación | Sprint4-T100 | Construir en el panel web la interfaz de «Preferencias de notificación» | 1 | Web |
| Sprint 4 | US105 | Preferencias de notificación | Sprint4-T101 | Construir en la aplicación Android la interfaz de «Preferencias de notificación» | 1 | Móvil |
| Sprint 4 | US105 | Preferencias de notificación | Sprint4-T102 | Cubrir «Preferencias de notificación» con pruebas automatizadas | 0,5 | QA |
| Sprint 4 | US106 | Alta de empresa desde la landing | Sprint4-T103 | Implementar en el API la lógica y el endpoint de «Alta de empresa desde la landing» | 3 | Backend |
| Sprint 4 | US106 | Alta de empresa desde la landing | Sprint4-T104 | Construir en el panel web la interfaz de «Alta de empresa desde la landing» | 3,5 | Web |
| Sprint 4 | US106 | Alta de empresa desde la landing | Sprint4-T105 | Cubrir «Alta de empresa desde la landing» con pruebas automatizadas | 1,5 | QA |
| Sprint 4 | US107 | Datos y configuración de la empresa | Sprint4-T106 | Implementar en el API la lógica y el endpoint de «Datos y configuración de la empresa» | 1 | Backend |
| Sprint 4 | US107 | Datos y configuración de la empresa | Sprint4-T107 | Construir en el panel web la interfaz de «Datos y configuración de la empresa» | 1,5 | Web |
| Sprint 4 | US107 | Datos y configuración de la empresa | Sprint4-T108 | Cubrir «Datos y configuración de la empresa» con pruebas automatizadas | 0,5 | QA |
| Sprint 4 | US108 | Planes y suscripción | Sprint4-T109 | Implementar en el API la lógica y el endpoint de «Planes y suscripción» | 2 | Backend |
| Sprint 4 | US108 | Planes y suscripción | Sprint4-T110 | Construir en el panel web la interfaz de «Planes y suscripción» | 2 | Web |
| Sprint 4 | US108 | Planes y suscripción | Sprint4-T111 | Cubrir «Planes y suscripción» con pruebas automatizadas | 1 | QA |
| Sprint 4 | US109 | Exportación completa de mis datos | Sprint4-T112 | Implementar en el API la lógica y el endpoint de «Exportación completa de mis datos» | 2 | Backend |
| Sprint 4 | US109 | Exportación completa de mis datos | Sprint4-T113 | Construir en el panel web la interfaz de «Exportación completa de mis datos» | 2 | Web |
| Sprint 4 | US109 | Exportación completa de mis datos | Sprint4-T114 | Cubrir «Exportación completa de mis datos» con pruebas automatizadas | 1 | QA |
| Sprint 4 | US110 | Respaldo y continuidad | Sprint4-T115 | Implementar en el API la lógica y el endpoint de «Respaldo y continuidad» | 4 | Backend |
| Sprint 4 | US110 | Respaldo y continuidad | Sprint4-T116 | Cubrir «Respaldo y continuidad» con pruebas automatizadas | 1 | QA |
| Sprint 4 | US113 | Registro de auditoría de accesos | Sprint4-T117 | Implementar en el API la lógica y el endpoint de «Registro de auditoría de accesos» | 2 | Backend |
| Sprint 4 | US113 | Registro de auditoría de accesos | Sprint4-T118 | Construir en el panel web la interfaz de «Registro de auditoría de accesos» | 2 | Web |
| Sprint 4 | US113 | Registro de auditoría de accesos | Sprint4-T119 | Cubrir «Registro de auditoría de accesos» con pruebas automatizadas | 1 | QA |
| Sprint 4 | US114 | Cierre de sesión remoto | Sprint4-T120 | Implementar en el API la lógica y el endpoint de «Cierre de sesión remoto» | 1 | Backend |
| Sprint 4 | US114 | Cierre de sesión remoto | Sprint4-T121 | Construir en el panel web la interfaz de «Cierre de sesión remoto» | 1,5 | Web |
| Sprint 4 | US114 | Cierre de sesión remoto | Sprint4-T122 | Cubrir «Cierre de sesión remoto» con pruebas automatizadas | 0,5 | QA |
| Sprint 4 | US115 | Política de retención de evidencia | Sprint4-T123 | Implementar en el API la lógica y el endpoint de «Política de retención de evidencia» | 4 | Backend |
| Sprint 4 | US115 | Política de retención de evidencia | Sprint4-T124 | Cubrir «Política de retención de evidencia» con pruebas automatizadas | 1 | QA |
| Sprint 4 | US121 | Convocatoria y asistencia del comité | Sprint4-T125 | Implementar en el API la lógica y el endpoint de «Convocatoria y asistencia del comité» | 1 | Backend |
| Sprint 4 | US121 | Convocatoria y asistencia del comité | Sprint4-T126 | Construir en el panel web la interfaz de «Convocatoria y asistencia del comité» | 1,5 | Web |
| Sprint 4 | US121 | Convocatoria y asistencia del comité | Sprint4-T127 | Cubrir «Convocatoria y asistencia del comité» con pruebas automatizadas | 0,5 | QA |
| Sprint 4 | US122 | Elección de representantes de los trabajadores | Sprint4-T128 | Implementar en el API la lógica y el endpoint de «Elección de representantes de los trabajadores» | 2 | Backend |
| Sprint 4 | US122 | Elección de representantes de los trabajadores | Sprint4-T129 | Construir en el panel web la interfaz de «Elección de representantes de los trabajadores» | 2 | Web |
| Sprint 4 | US122 | Elección de representantes de los trabajadores | Sprint4-T130 | Cubrir «Elección de representantes de los trabajadores» con pruebas automatizadas | 1 | QA |
| Sprint 4 | US123 | Exportar el tablero a PDF | Sprint4-T131 | Implementar en el API la lógica y el endpoint de «Exportar el tablero a PDF» | 2 | Backend |
| Sprint 4 | US123 | Exportar el tablero a PDF | Sprint4-T132 | Construir en el panel web la interfaz de «Exportar el tablero a PDF» | 2 | Web |
| Sprint 4 | US123 | Exportar el tablero a PDF | Sprint4-T133 | Cubrir «Exportar el tablero a PDF» con pruebas automatizadas | 1 | QA |
| Sprint 4 | US124 | Comparar periodos | Sprint4-T134 | Implementar en el API la lógica y el endpoint de «Comparar periodos» | 1 | Backend |
| Sprint 4 | US124 | Comparar periodos | Sprint4-T135 | Construir en el panel web la interfaz de «Comparar periodos» | 1,5 | Web |
| Sprint 4 | US124 | Comparar periodos | Sprint4-T136 | Cubrir «Comparar periodos» con pruebas automatizadas | 0,5 | QA |
| Sprint 4 | US127 | Interfaz accesible para lectores de pantalla | Sprint4-T137 | Implementar en el API la lógica y el endpoint de «Interfaz accesible para lectores de pantalla» | 2 | Backend |
| Sprint 4 | US127 | Interfaz accesible para lectores de pantalla | Sprint4-T138 | Construir en el panel web la interfaz de «Interfaz accesible para lectores de pantalla» | 2,5 | Web |
| Sprint 4 | US127 | Interfaz accesible para lectores de pantalla | Sprint4-T139 | Construir en la aplicación Android la interfaz de «Interfaz accesible para lectores de pantalla» | 2,5 | Móvil |
| Sprint 4 | US127 | Interfaz accesible para lectores de pantalla | Sprint4-T140 | Cubrir «Interfaz accesible para lectores de pantalla» con pruebas automatizadas | 1 | QA |
| Sprint 4 | US128 | Modo de alto contraste | Sprint4-T141 | Implementar en el API la lógica y el endpoint de «Modo de alto contraste» | 0,5 | Backend |
| Sprint 4 | US128 | Modo de alto contraste | Sprint4-T142 | Construir en el panel web la interfaz de «Modo de alto contraste» | 1 | Web |
| Sprint 4 | US128 | Modo de alto contraste | Sprint4-T143 | Construir en la aplicación Android la interfaz de «Modo de alto contraste» | 1 | Móvil |
| Sprint 4 | US128 | Modo de alto contraste | Sprint4-T144 | Cubrir «Modo de alto contraste» con pruebas automatizadas | 0,5 | QA |
| Sprint 4 | TS14 | APK publicado por el pipeline | Sprint4-T145 | Configurar «APK publicado por el pipeline» | 2 | DevOps |
| Sprint 4 | TS14 | APK publicado por el pipeline | Sprint4-T146 | Verificar «APK publicado por el pipeline» en el pipeline | 1 | DevOps |
| Sprint 4 | TS15 | Generación de evidencia en Excel | Sprint4-T147 | Configurar «Generación de evidencia en Excel» | 3,5 | DevOps |
| Sprint 4 | TS15 | Generación de evidencia en Excel | Sprint4-T148 | Verificar «Generación de evidencia en Excel» en el pipeline | 1,5 | DevOps |
| Sprint 4 | TS16 | Informe compilable y con índice verificado | Sprint4-T149 | Configurar «Informe compilable y con índice verificado» | 2 | DevOps |
| Sprint 4 | TS16 | Informe compilable y con índice verificado | Sprint4-T150 | Verificar «Informe compilable y con índice verificado» en el pipeline | 1 | DevOps |
| Sprint 4 | TS17 | Servicio de notificaciones push | Sprint4-T151 | Configurar «Servicio de notificaciones push» | 3,5 | DevOps |
| Sprint 4 | TS17 | Servicio de notificaciones push | Sprint4-T152 | Verificar «Servicio de notificaciones push» en el pipeline | 1,5 | DevOps |
| Sprint 4 | TS18 | Tareas programadas en el servidor | Sprint4-T153 | Configurar «Tareas programadas en el servidor» | 3,5 | DevOps |
| Sprint 4 | TS18 | Tareas programadas en el servidor | Sprint4-T154 | Verificar «Tareas programadas en el servidor» en el pipeline | 1,5 | DevOps |
| Sprint 4 | TS20 | Registro de auditoría | Sprint4-T155 | Configurar «Registro de auditoría» | 3,5 | DevOps |
| Sprint 4 | TS20 | Registro de auditoría | Sprint4-T156 | Verificar «Registro de auditoría» en el pipeline | 1,5 | DevOps |
| Sprint 4 | TS26 | Pruebas de extremo a extremo de la web | Sprint4-T157 | Configurar «Pruebas de extremo a extremo de la web» | 5,5 | DevOps |
| Sprint 4 | TS26 | Pruebas de extremo a extremo de la web | Sprint4-T158 | Verificar «Pruebas de extremo a extremo de la web» en el pipeline | 2,5 | DevOps |
| Sprint 4 | TS27 | Pruebas instrumentadas del cliente móvil | Sprint4-T159 | Configurar «Pruebas instrumentadas del cliente móvil» | 5,5 | DevOps |
| Sprint 4 | TS27 | Pruebas instrumentadas del cliente móvil | Sprint4-T160 | Verificar «Pruebas instrumentadas del cliente móvil» en el pipeline | 2,5 | DevOps |
| Sprint 4 | TS29 | Cifrado de datos personales en reposo | Sprint4-T161 | Configurar «Cifrado de datos personales en reposo» | 5,5 | DevOps |
| Sprint 4 | TS29 | Cifrado de datos personales en reposo | Sprint4-T162 | Verificar «Cifrado de datos personales en reposo» en el pipeline | 2,5 | DevOps |
| Sprint 4 | TS32 | Accesibilidad verificada en el pipeline | Sprint4-T163 | Configurar «Accesibilidad verificada en el pipeline» | 2 | DevOps |
| Sprint 4 | TS32 | Accesibilidad verificada en el pipeline | Sprint4-T164 | Verificar «Accesibilidad verificada en el pipeline» en el pipeline | 1 | DevOps |
| Sprint 4 | TS33 | Textos externalizados para traducción | Sprint4-T165 | Configurar «Textos externalizados para traducción» | 3,5 | DevOps |
| Sprint 4 | TS33 | Textos externalizados para traducción | Sprint4-T166 | Verificar «Textos externalizados para traducción» en el pipeline | 1,5 | DevOps |
| Sprint 4 | TS34 | Entorno reproducible con contenedores | Sprint4-T167 | Configurar «Entorno reproducible con contenedores» | 2 | DevOps |
| Sprint 4 | TS34 | Entorno reproducible con contenedores | Sprint4-T168 | Verificar «Entorno reproducible con contenedores» en el pipeline | 1 | DevOps |


**Estado de implementación del Sprint 4 (corte del 30/11/2026)**

El incremento del Sprint 4 se integró en `develop` mediante cinco Pull Requests del API
([sst-api#9](https://github.com/sst-peru/sst-api/pull/9) a [sst-api#13](https://github.com/sst-peru/sst-api/pull/13)) y uno de la web ([sst-web#11](https://github.com/sst-peru/sst-web/pull/11)), todos con el pipeline en verde. Este corte
cubre el API y el panel web; las partes de la aplicación Android del sprint siguen pendientes.

| Resultado | Elementos |
|---|---|
| Implementados en todas las plataformas de su alcance | 34 |
| Implementados en API y web, con su parte Android o un proveedor externo pendiente | 19 |
| Pendientes (solo Android) | 3 |
| **Total** | **56** |

| # | ID | Historia | Estado | Evidencia |
|---|---|---|---|---|
| 1 | US36 | Tasa de cumplimiento de inspecciones | API y web implementados; app Android pendiente | Existente (Sprint 3) |
| 2 | US30 | Constitución del comité | Implementada | Existente |
| 3 | US31 | Miembros y paridad | Implementada | Existente |
| 4 | US32 | Acta de reunión | Implementada | Existente |
| 5 | US33 | Control de quórum | API y web implementados; app Android pendiente | Existente |
| 6 | US34 | Acuerdos con responsable y plazo | Implementada | Existente |
| 7 | US58 | Advertencia de comité no paritario | Implementada | Existente |
| 8 | US59 | Seguimiento del estado de los acuerdos | Implementada | Existente |
| 9 | US60 | Consultar las actas desde el celular | Pendiente | El API ya expone las actas; falta la pantalla Android |
| 10 | US37 | Exportación de evidencia | Implementada | Existente |
| 11 | US61 | MTTR por severidad | API y web implementados; app Android pendiente | Existente |
| 12 | US62 | Exportar cada registro obligatorio | Implementada | Existente |
| 13 | US63 | Resumen de hallazgos | API y web implementados; app Android pendiente | Existente |
| 14 | US65 | Identidad visual consistente | API y web implementados; app Android pendiente | [sst-web#11](https://github.com/sst-peru/sst-web/pull/11) |
| 15 | US66 | Navegación siempre accesible | API y web implementados; app Android pendiente | Existente (menú fijo) |
| 16 | US67 | Uso desde pantallas pequeñas | Implementada | Existente |
| 17 | US68 | Errores comprensibles | API y web implementados; app Android pendiente | [sst-web#11](https://github.com/sst-peru/sst-web/pull/11) |
| 18 | US93 | Registro de monitoreo de agentes | Implementada | [sst-api#11](https://github.com/sst-peru/sst-api/pull/11) · [sst-web#11](https://github.com/sst-peru/sst-web/pull/11) |
| 19 | US94 | Alerta por exceder el límite permisible | Implementada | [sst-api#11](https://github.com/sst-peru/sst-api/pull/11) · [sst-web#11](https://github.com/sst-peru/sst-web/pull/11) |
| 20 | US95 | Programa de monitoreo | Implementada | [sst-api#11](https://github.com/sst-peru/sst-api/pull/11) · [sst-web#11](https://github.com/sst-peru/sst-web/pull/11) |
| 21 | US96 | Registro de empresa contratista | Implementada | [sst-api#11](https://github.com/sst-peru/sst-api/pull/11) · [sst-web#11](https://github.com/sst-peru/sst-web/pull/11) |
| 22 | US97 | Documentación de seguridad de la contratista | Implementada | [sst-api#11](https://github.com/sst-peru/sst-api/pull/11) · [sst-web#11](https://github.com/sst-peru/sst-web/pull/11) |
| 23 | US98 | Trabajadores de contratista reportando | API y web implementados; app Android pendiente | [sst-api#11](https://github.com/sst-peru/sst-api/pull/11) · [sst-web#11](https://github.com/sst-peru/sst-web/pull/11) |
| 24 | US99 | Permiso de trabajo de alto riesgo | API y web implementados; app Android pendiente | [sst-api#11](https://github.com/sst-peru/sst-api/pull/11) · [sst-web#11](https://github.com/sst-peru/sst-web/pull/11) |
| 25 | US100 | Aviso de hallazgo crítico sin asignar | API y web implementados; app Android pendiente | [sst-api#9](https://github.com/sst-peru/sst-api/pull/9) · [sst-web#11](https://github.com/sst-peru/sst-web/pull/11) |
| 26 | US101 | Aviso de cierre al reportante | API y web implementados; app Android pendiente | [sst-api#9](https://github.com/sst-peru/sst-api/pull/9) · [sst-web#11](https://github.com/sst-peru/sst-web/pull/11) |
| 27 | US102 | Aviso de asignación | API y web implementados; app Android pendiente | [sst-api#9](https://github.com/sst-peru/sst-api/pull/9) · [sst-web#11](https://github.com/sst-peru/sst-web/pull/11) |
| 28 | US103 | Resumen diario para el comité | Implementada | [sst-api#9](https://github.com/sst-peru/sst-api/pull/9) · [sst-web#11](https://github.com/sst-peru/sst-web/pull/11) |
| 29 | US104 | Aviso de acuerdo del comité por vencer | API y web implementados; app Android pendiente | [sst-api#9](https://github.com/sst-peru/sst-api/pull/9) · [sst-web#11](https://github.com/sst-peru/sst-web/pull/11) |
| 30 | US105 | Preferencias de notificación | API y web implementados; app Android pendiente | [sst-api#9](https://github.com/sst-peru/sst-api/pull/9) · [sst-web#11](https://github.com/sst-peru/sst-web/pull/11) |
| 31 | US106 | Alta de empresa desde la landing | Implementada | Existente (`/registro/empresa`) |
| 32 | US107 | Datos y configuración de la empresa | Implementada | [sst-api#12](https://github.com/sst-peru/sst-api/pull/12) · [sst-web#11](https://github.com/sst-peru/sst-web/pull/11) |
| 33 | US108 | Planes y suscripción | Implementada | [sst-api#12](https://github.com/sst-peru/sst-api/pull/12) · [sst-web#11](https://github.com/sst-peru/sst-web/pull/11) |
| 34 | US109 | Exportación completa de mis datos | Implementada | [sst-api#12](https://github.com/sst-peru/sst-api/pull/12) · [sst-web#11](https://github.com/sst-peru/sst-web/pull/11) |
| 35 | US110 | Respaldo y continuidad | Implementada | Existente (TS21) |
| 36 | US113 | Registro de auditoría de accesos | Implementada | [sst-api#10](https://github.com/sst-peru/sst-api/pull/10) · [sst-web#11](https://github.com/sst-peru/sst-web/pull/11) |
| 37 | US114 | Cierre de sesión remoto | Implementada | [sst-api#10](https://github.com/sst-peru/sst-api/pull/10) · [sst-web#11](https://github.com/sst-peru/sst-web/pull/11) |
| 38 | US115 | Política de retención de evidencia | Implementada | [sst-api#10](https://github.com/sst-peru/sst-api/pull/10) |
| 39 | US121 | Convocatoria y asistencia del comité | Implementada | Existente |
| 40 | US122 | Elección de representantes de los trabajadores | Implementada | [sst-api#12](https://github.com/sst-peru/sst-api/pull/12) · [sst-web#11](https://github.com/sst-peru/sst-web/pull/11) |
| 41 | US123 | Exportar el tablero a PDF | Implementada | [sst-api#12](https://github.com/sst-peru/sst-api/pull/12) · [sst-web#11](https://github.com/sst-peru/sst-web/pull/11) |
| 42 | US124 | Comparar periodos | Implementada | [sst-api#12](https://github.com/sst-peru/sst-api/pull/12) · [sst-web#11](https://github.com/sst-peru/sst-web/pull/11) |
| 43 | US127 | Interfaz accesible para lectores de pantalla | API y web implementados; app Android pendiente | [sst-web#11](https://github.com/sst-peru/sst-web/pull/11) |
| 44 | US128 | Modo de alto contraste | API y web implementados; app Android pendiente | [sst-web#11](https://github.com/sst-peru/sst-web/pull/11) |
| 45 | TS14 | APK publicado por el pipeline | Pendiente | Corresponde a `sst-mobile` |
| 46 | TS15 | Generación de evidencia en Excel | Implementada | Existente |
| 47 | TS16 | Informe compilable y con índice verificado | Implementada | `tools/build.py` |
| 48 | TS17 | Servicio de notificaciones push | API implementado; falta el proyecto de Firebase y la app | [sst-api#9](https://github.com/sst-peru/sst-api/pull/9) |
| 49 | TS18 | Tareas programadas en el servidor | Implementada | [sst-api#9](https://github.com/sst-peru/sst-api/pull/9) |
| 50 | TS20 | Registro de auditoría | Implementada | [sst-api#10](https://github.com/sst-peru/sst-api/pull/10) |
| 51 | TS26 | Pruebas de extremo a extremo de la web | Implementada | [sst-web#11](https://github.com/sst-peru/sst-web/pull/11) |
| 52 | TS27 | Pruebas instrumentadas del cliente móvil | Pendiente | Corresponde a `sst-mobile` |
| 53 | TS29 | Cifrado de datos personales en reposo | Implementada | [sst-api#10](https://github.com/sst-peru/sst-api/pull/10) |
| 54 | TS32 | Accesibilidad verificada en el pipeline | Web implementada; móvil pendiente | [sst-web#11](https://github.com/sst-peru/sst-web/pull/11) |
| 55 | TS33 | Textos externalizados para traducción | Web: estructura externalizada; resto de pantallas y móvil pendientes | [sst-web#11](https://github.com/sst-peru/sst-web/pull/11) |
| 56 | TS34 | Entorno reproducible con contenedores | Implementada | [sst-api#12](https://github.com/sst-peru/sst-api/pull/12) · [sst-web#11](https://github.com/sst-peru/sst-web/pull/11) (sin ejecutar en este corte) |

"Existente" indica que la funcionalidad ya estaba en el producto antes del Sprint 4 y se verificó
contra el código. La suite del API pasó de 211 a 263 pruebas, y la web incorpora 14 pruebas de
extremo a extremo y de accesibilidad que el pipeline ejecuta en cada Pull Request.

---

#### Resumen de los cuatro sprints

| Sprint | Alcance | Fechas | Elementos | Story Points | Work-items | Horas |
|---|---|---|---|---|---|---|
| Sprint 1 | El ciclo de vida del hallazgo | 24/08/2026 – 20/09/2026 | 15 | 60 | 54 | 60 |
| Sprint 2 | Captura en campo, accidentes y experimento A/B | 21/09/2026 – 11/10/2026 | 36 | 161 | 114 | 161 |
| Sprint 3 | Cuentas, registros obligatorios, capacitación y despliegue | 12/10/2026 – 15/11/2026 | 55 | 200 | 160 | 200 |
| Sprint 4 | Comité, evidencia, contratistas, notificaciones y seguridad | 16/11/2026 – 06/12/2026 | 56 | 239 | 168 | 239 |
| **Total** | | | **162** | **660** | **496** | **660** |

**Sobre la carga por sprint.** Los Story Points por sprint son 60, 161, 200, 239. La diferencia no es un
descuido de planificación: los sprints duran lo que el calendario del curso marca entre hitos
—cuatro semanas el primero, tres el segundo, cinco el tercero y tres el cuarto— y el alcance se
agrupó por dependencia funcional, porque cada sprint necesita que el anterior esté funcionando.
Forzar una carga pareja habría obligado a partir capacidades a la mitad y a desplegar antes de
que el alcance estuviera estable.

> **Limitación reconocida.** Las horas estimadas son una conversión declarada de los Story
> Points, no un registro de tiempo real, y la velocidad de un sprint no se ha medido contra una
> capacidad observada del equipo. Mientras no haya sprints cerrados con su esfuerzo registrado,
> estas cifras sirven para dimensionar el trabajo, no para predecirlo.

### 5.2.2. Implemented Landing Page Evidence

La landing page se encuentra **especificada, sin implementación acreditada** en este corte.
El diseño de 4.3 establece la presentación del problema, la propuesta de valor y el llamado a
la acción. No se ha identificado un repositorio o una URL pública que permita registrar una
captura del sitio funcionando.

| Elemento a demostrar | Criterio de aceptación |
|---|---|
| Propuesta de valor | Explica a quién sirve Resguardo y cómo se registra y gestiona un hallazgo |
| Navegación y llamada a la acción | Los enlaces conducen a destinos válidos y la acción principal tiene un resultado visible |
| Adaptación de pantalla | Contenido legible y navegación utilizable en escritorio y móvil |
| Evidencia de entrega | URL, commit publicado y capturas de ambas resoluciones con fecha |

La evidencia se incorporará a este apartado cuando exista una versión accesible; el wireframe
no se presenta como captura de una implementación.

<!-- IMAGEN REQUERIDA: capturas de la landing page desplegada en
     assets/img/evidencia-landing-*.png, más su URL pública, una vez construida. -->

### 5.2.3. Implemented Frontend-Web Application Evidence

**Capturas del panel web en ejecución** (entorno local con datos de `seed_demo`, rol supervisor salvo el nuevo reporte, tomado como operario, 1 de diciembre de 2026).

Todas las pantallas del sistema comparten la misma estructura. El menú lateral agrupa las opciones por tema y se desplaza solo. La barra superior queda fija y muestra la empresa, la unidad de SST, la fecha, el alto contraste, el idioma y las notificaciones pendientes. Solo el contenido se desplaza, así que la barra superior siempre está visible.

<p align="center"><img src="assets/img/evidencia-web-acceso.png" alt="Acceso" width="900"></p>

*Figura. Acceso: inicio de sesión con el enlace de recuperación de contraseña.*

<p align="center"><img src="assets/img/evidencia-web-registro.png" alt="Registro" width="900"></p>

*Figura. Registro: elección entre registrar una empresa o registrarse como trabajador con el RUC de la empresa.*

<p align="center"><img src="assets/img/evidencia-web-tablero.png" alt="Tablero" width="900"></p>

*Figura. Tablero: indicadores de MTTR, inspecciones, monitoreo y comité. Cada uno marca si está en orden, requiere seguimiento o requiere acción.*

<p align="center"><img src="assets/img/evidencia-web-reportes.png" alt="Reportes" width="900"></p>

*Figura. Reportes: bandeja de hallazgos con filtros.*

<p align="center"><img src="assets/img/evidencia-web-nuevo-reporte.png" alt="Nuevo reporte" width="900"></p>

*Figura. Nuevo reporte: formulario rápido, paso 1 de 3.*

<p align="center"><img src="assets/img/evidencia-web-detalle.png" alt="Detalle" width="900"></p>

*Figura. Detalle: hallazgo en proceso con su bitácora, la asignación de responsable y el cierre con acción correctiva.*

<p align="center"><img src="assets/img/evidencia-web-accidentes.png" alt="Accidentes" width="900"></p>

*Figura. Accidentes: registro numerado, aviso pendiente al MTPE e índices.*

<p align="center"><img src="assets/img/evidencia-web-iperc.png" alt="Matriz IPERC" width="900"></p>

*Figura. Matriz IPERC: versión vigente con peligros enlazados a su reporte de origen.*

<p align="center"><img src="assets/img/evidencia-web-inspecciones.png" alt="Inspecciones" width="900"></p>

*Figura. Inspecciones: programas, ocurrencias e indicadores de cumplimiento.*

<p align="center"><img src="assets/img/evidencia-web-epp.png" alt="EPP" width="900"></p>

*Figura. EPP: catálogo con stock y entregas con conformidad.*

<p align="center"><img src="assets/img/evidencia-web-capacitacion.png" alt="Capacitación" width="900"></p>

*Figura. Capacitación: programa anual frente al mínimo legal de cuatro capacitaciones.*

<p align="center"><img src="assets/img/evidencia-web-mapa-riesgos.png" alt="Mapa de riesgos" width="900"></p>

*Figura. Mapa de riesgos: plano del almacén con los riesgos ubicados.*

<p align="center"><img src="assets/img/evidencia-web-documentos.png" alt="Documentos del SGSST" width="900"></p>

*Figura. Documentos del SGSST: política, procedimiento y RISST con su versión vigente.*

<p align="center"><img src="assets/img/evidencia-web-plan-anual.png" alt="Plan anual de SST" width="900"></p>

*Figura. Plan anual de SST: actividades por mes y avance de lo programado.*

<p align="center"><img src="assets/img/evidencia-web-comite.png" alt="Comité de SST" width="900"></p>

*Figura. Comité de SST: miembros, paridad y actas con quórum.*

<p align="center"><img src="assets/img/evidencia-web-experimento.png" alt="Experimento A/B" width="900"></p>

*Figura. Experimento A/B: diferencia con intervalo de confianza y aviso de datos de demostración.*

<p align="center"><img src="assets/img/evidencia-web-privacidad.png" alt="Privacidad" width="900"></p>

*Figura. Privacidad: consentimiento de datos personales y uso de la ubicación.*

La aplicación web usa React con TypeScript. El archivo
[App.tsx de la versión consultada](https://github.com/sst-peru/sst-web/blob/62cbf3745403c29468031f179932ccd1a4a9b50a/src/App.tsx)
contiene las rutas de la tabla. Su presencia acredita una interfaz en el código, no el
funcionamiento completo contra el backend: comité y administración de usuarios requieren
contrastar las diferencias de contrato registradas en el Anexo G.

| Pantalla | Ruta | Funcionalidad descrita por la interfaz |
|---|---|---|
| Acceso | `/login` | Autenticación con JWT |
| Recuperar contraseña | `/recuperar`, `/restablecer` | Enlace por correo y elección de la contraseña nueva |
| Registro | `/registro` | Alta de trabajador por RUC de empresa |
| Tablero | `/` | MTTR, hallazgos abiertos, cumplimiento de inspecciones, vencidas, acuerdos y actas del comité |
| Reportes | `/reportes` | Bandeja filtrable por estado, tipo y área |
| Nuevo reporte | `/reportes/nuevo` | Formulario en sus dos variantes del experimento, con foto, vista previa ampliable y captura de ubicación |
| Detalle | `/reportes/:id` | Datos completos, bitácora, asignación de responsable y cierre con acción correctiva |
| Matriz IPERC | `/iperc` | Consulta y edición de entradas con cálculo del nivel de riesgo |
| Accidentes e incidentes | `/accidentes` | Registro numerado, investigación con causas, medidas correctivas, aviso al MTPE, enfermedades ocupacionales e índices |
| Inspecciones | `/inspecciones` | Programas, generación de ocurrencias, ejecución con checklist, hallazgo desde una observación e indicadores |
| EPP | `/epp` | Catálogo, registro de entregas y conformidad del trabajador |
| Capacitación y simulacros | `/capacitacion` | Programa anual frente al mínimo legal, asistencia, inducción, capacitación vencida y simulacros |
| Mapa de riesgos | `/mapa-riesgos` | Plano por área con los riesgos ubicados, descarga, versiones anteriores e inventario de señalización |
| Documentos del SGSST | `/documentos` | Política, RISST con constancia de recepción, control de versiones y plan anual con su avance |
| Comité | `/comite` | Constitución, miembros, paridad, actas con quórum y acuerdos |
| Privacidad | `/privacidad` | Consentimiento de datos personales y uso de la ubicación |
| Usuarios y áreas | `/usuarios` | Alta de usuarios con rol y gestión de áreas |
| Experimento | `/experimento` | Resultados comparados por variante |

**Incremento del Sprint 4 en la web** ([sst-web#11](https://github.com/sst-peru/sst-web/pull/11), commit
[`83db791`](https://github.com/sst-peru/sst-web/commit/83db791)):

| Pantalla | Ruta | Historias |
|---|---|---|
| Notificaciones con contador, bandeja y preferencias por canal | `/notificaciones` | US100 a US105 |
| Monitoreo de agentes | `/monitoreo-agentes` | US93 a US95 |
| Contratistas y sus documentos | `/contratistas` | US96, US97 |
| Permisos de trabajo de alto riesgo | `/permisos` | US99 |
| Elección de representantes | `/comite` | US122 |
| Tablero en PDF y comparación de periodos | `/` | US123, US124 |
| Empresa y suscripción, exportación completa | `/empresa` | US107 a US109 |
| Registro de auditoría | `/auditoria` | US113, TS20 |
| Cerrar sesión en todos los dispositivos | `/privacidad` | US114 |
| Alto contraste, saltar al contenido e idiomas | Barra superior | US127, US128, TS33 |

**Protocolo de evidencia web.** Iniciar sesión como operario y supervisor, registrar un
hallazgo, capturar su detalle antes y después de asignarlo y cerrarlo, y contrastar el indicador
de resolución. Cada captura debe consignar versión, rol, entorno y resultado. El panel del
experimento debe mostrar explícitamente que los datos de `seed_demo` son simulados.

### 5.2.4. Acuerdo de Servicio - SaaS

Resguardo se ofrece como servicio en la nube: la empresa cliente no instala ni administra
servidores. Eso traslada al proveedor obligaciones que conviene fijar por escrito, sobre todo
tratándose de información que la empresa debe poder exhibir ante una fiscalización de SUNAFIL y
que incluye datos personales de sus trabajadores.

El acuerdo siguiente es el **nivel de servicio propuesto** para el producto. No está en vigor
—el sistema todavía no opera en producción con clientes reales— y se documenta aquí como parte
del diseño del servicio, no como un contrato suscrito.

**1. Alcance del servicio**

| Componente | Qué cubre |
|---|---|
| API y base de datos | Disponibilidad, respaldo y conservación de todos los registros del SGSST |
| Panel web | Acceso desde navegador para supervisor, comité y administrador |
| Aplicación Android | Distribución de la aplicación y compatibilidad con las dos últimas versiones mayores de Android |
| Evidencia documental | Generación de las exportaciones de los registros obligatorios |

**2. Disponibilidad**

| Parámetro | Compromiso |
|---|---|
| Disponibilidad mensual del API y del panel web | 99,5 % |
| Equivalente en indisponibilidad | 3 h 36 min en un mes de 30 días, antes de excluir mantenimiento; varía con los minutos elegibles del mes |
| Medición | Sobre el total de minutos del mes calendario, excluyendo la ventana de mantenimiento programada |
| Ventana de mantenimiento | Domingos de 02:00 a 05:00 (hora de Perú), avisada con 72 horas de anticipación |

La aplicación móvil queda fuera de este cómputo por diseño: opera sin conexión y sincroniza
cuando hay red, de modo que una caída del servicio no impide que el trabajador registre un
hallazgo. Ese es precisamente el motivo de la arquitectura sin conexión.

**3. Atención de incidencias**

| Severidad | Definición | Primera respuesta | Objetivo de solución |
|---|---|---|---|
| **Crítica** | El servicio no está disponible o no se pueden registrar hallazgos | 1 hora | 4 horas |
| **Alta** | Una funcionalidad de un registro obligatorio no opera y no hay forma de sortearla | 4 horas | 1 día hábil |
| **Media** | Funcionalidad degradada con alternativa disponible | 1 día hábil | 5 días hábiles |
| **Baja** | Consulta, mejora o defecto cosmético | 2 días hábiles | Según planificación |

Horario de atención: lunes a viernes de 08:00 a 18:00 (hora de Perú) para severidades media y
baja; veinticuatro horas para severidad crítica.

**4. Respaldo, retención y continuidad**

| Parámetro | Compromiso |
|---|---|
| Frecuencia de respaldo | Diaria, con copia cifrada fuera del servidor principal |
| Retención de respaldos | 30 días de copias diarias y 12 copias mensuales |
| RPO (pérdida máxima de datos) | 24 horas |
| RTO (tiempo máximo de restablecimiento) | 8 horas |
| Prueba de restauración | Trimestral, en entorno separado, con constancia del resultado |
| Conservación de registros del SGSST | Mientras dure el contrato y por el plazo que exige la normativa peruana de conservación de registros de seguridad y salud en el trabajo |

**5. Tratamiento de datos personales**

El sistema almacena DNI, teléfono, fotografías tomadas en campo y coordenadas de geolocalización
de trabajadores. Todo ello es dato personal bajo la **Ley N° 29733, Ley de Protección de Datos
Personales**, y su tratamiento se sujeta a las siguientes condiciones:

| Condición | Compromiso |
|---|---|
| Titularidad | Los datos son de la empresa cliente; el proveedor actúa como encargado del tratamiento, nunca como titular |
| Finalidad | Exclusivamente la gestión del sistema de seguridad y salud en el trabajo; no se usan para ningún otro fin ni se ceden a terceros |
| Aislamiento | Cada empresa accede únicamente a sus propios datos, restricción aplicada en el backend y no en la interfaz |
| Geolocalización | Es opcional y revocable por el trabajador; negarla no impide reportar |
| Subencargados | Se informa a la empresa cliente qué proveedores de infraestructura intervienen y dónde se alojan los datos |
| Incidentes de seguridad | Notificación a la empresa cliente dentro de las 48 horas de detectado un acceso no autorizado a datos personales |

**6. Terminación y devolución de la información**

| Situación | Compromiso |
|---|---|
| Terminación por cualquier causa | La empresa dispone de 60 días para descargar la totalidad de su información |
| Formato de devolución | Formatos abiertos y legibles sin el sistema: hojas de cálculo para los registros y archivos originales para las fotografías |
| Eliminación posterior | Cumplido el plazo, los datos se eliminan de los sistemas activos y de los respaldos en el siguiente ciclo de rotación |
| Sin retención como palanca comercial | La devolución no se condiciona al pago de conceptos distintos de los ya vencidos por el servicio prestado |

**7. Exclusiones**

No quedan cubiertos por los compromisos de disponibilidad: las interrupciones causadas por fallas
de la conexión a internet de la empresa cliente, los eventos de fuerza mayor, las suspensiones por
falta de pago previamente notificadas, y el uso del servicio fuera de las condiciones acordadas.

**8. Reporte de cumplimiento**

El proveedor publica mensualmente la disponibilidad alcanzada y el detalle de las incidencias de
severidad crítica y alta del periodo, con su tiempo de respuesta y de solución. Sin esa
publicación, el compromiso del punto 2 no sería verificable por el cliente y, por tanto, no sería
un compromiso.

**Criterio operativo del acuerdo.** La disponibilidad propuesta se calcula como
`100 × (minutos elegibles − minutos de indisponibilidad) / minutos elegibles`. Las exclusiones
se deben registrar, no asumir. Los objetivos de respuesta, RPO y RTO requieren un canal de
soporte, monitoreo y pruebas de restauración antes de ofrecerse a clientes. Ninguna cifra de
esta propuesta representa un nivel de servicio ya medido.

### 5.2.5. Implemented Native-Mobile Application Evidence

La versión Android consultada contiene tres destinos de navegación: acceso, lista de reportes
y nuevo reporte. Los formularios rápido y largo, la cola Room y el worker de sincronización
aparecen en el código. No se localizan pantallas nativas de detalle, IPERC, EPP, inspecciones o
tablero en esa versión; esas capacidades del alcance declarado requieren otra versión o su
implementación. Fuente: [navegación Android](https://github.com/sst-peru/sst-mobile/blob/aeef3a8b1170d1a4bda12631ae3b2c54e47d3368/app/src/main/java/pe/sst/app/ui/navigation/SstApp.kt).

La evidencia funcional prevista comprende instalar el APK, registrar un hallazgo en modo
avión, reiniciar la app, recuperar la conexión y comprobar que el reporte persiste y llega una
sola vez al API. Debe registrarse versión de Android, dispositivo, commit y resultado.

<!-- IMAGEN REQUERIDA: capturas de la aplicación Android en ejecución en
     assets/img/evidencia-movil-<pantalla>.png. Lista sugerida: acceso, registro, formulario
     rápido en sus tres pasos, formulario largo, lista de reportes con pendientes de envío,
     detalle del hallazgo, IPERC, mis EPP, inspecciones con checklist, tablero. -->

| Pantalla o componente | Estado en el código consultado |
|---|---|
| Acceso | Pantalla de login y persistencia de sesión localizadas; registro nativo no localizado |
| Reportar | Formularios rápido y largo localizados |
| Mis reportes | Lista y cola local de reportes localizadas |
| Sincronización | `ReportSyncWorker` y repositorio de reportes localizados; ejecución por demostrar |
| Detalle, IPERC, EPP, inspecciones y tablero | Descritos en el alcance del informe, sin pantalla localizada en este commit |

### 5.2.6. Implemented RESTful API and/or Serverless Backend Evidence

El API utiliza Django REST Framework y el prefijo `/api/v1/`; no se ha identificado una
implementación serverless. La siguiente relación conserva el contrato descrito en el informe.
La configuración pública consultada incluye autenticación, reportes, IPERC, EPP, inspecciones,
experimento y métricas; no registra rutas de comité, exportaciones o `auth/users/`.
Fuente: [configuración de rutas del API](https://github.com/sst-peru/sst-api/blob/1b5e02e07108b4358f168133ee380563bf2da4c3/config/urls.py).

| Módulo | Endpoints principales |
|---|---|
| Autenticación | `POST auth/register/`, `POST auth/login/`, `POST auth/refresh/`, `GET auth/me/`, CRUD `auth/users/`, CRUD `auth/areas/` |
| Reportes | CRUD `reports/`, `POST reports/{id}/assign/`, `POST reports/{id}/close/`, `POST reports/{id}/change-status/`, CRUD `categories/` |
| IPERC | CRUD `iperc/matrices/`, CRUD `iperc/entries/` |
| EPP | CRUD `epp/items/`, CRUD `epp/deliveries/` |
| Inspecciones | CRUD `inspections/schedules/`, `POST inspections/schedules/{id}/generate-next/`, CRUD `inspections/`, `POST inspections/{id}/complete/` |
| Comité | CRUD `committee/`, `committee/members/`, `committee/meetings/`, `committee/agreements/`, `GET committee-compliance/` |
| Métricas | `GET metrics/mttr/`, `GET metrics/inspection-compliance/`, `GET metrics/reports-summary/` |
| Experimento | `GET experiments/my-variant/`, `GET experiments/{key}/results/` |
| Exportación | `GET exports/reports.xlsx`, `iperc.xlsx`, `epp.xlsx`, `inspections.xlsx`, `committee.xlsx` |

**Dos decisiones de implementación que conviene destacar en la sustentación:**

*Idempotencia en la creación de reportes.* `POST reports/` recibe un `client_uuid` generado por
el dispositivo antes del envío. Si el reporte con ese identificador ya existe, el API responde
`200` con el reporte existente en lugar de crear uno nuevo y responder `201`. Sin esta decisión,
un reintento tras una conexión interrumpida —el caso normal en obra— duplicaría el hallazgo y
distorsionaría todas las métricas.

*Control del rol en el registro.* El requisito exige que el alta pública no permita elegir
privilegios de gestión. Sin embargo, `RegisterSerializer` de la versión consultada incluye
`role` entre los campos de entrada. La corrección descrita en versiones previas del informe
no queda acreditada en ese commit y debe verificarse antes de aceptar US01 y US04.
Fuente: [serializador de registro](https://github.com/sst-peru/sst-api/blob/1b5e02e07108b4358f168133ee380563bf2da4c3/apps/accounts/serializers.py).

<p align="center"><img src="assets/img/evidencia-api-swagger.png" alt="Swagger del API" width="900"></p>

*Figura. Documentación Swagger en /api/docs/ con los módulos del sistema de gestión.*

**Incremento del Sprint 4 en el API.**

| Pull Request | Módulos y endpoints | Historias |
|---|---|---|
| [sst-api#9](https://github.com/sst-peru/sst-api/pull/9) | `notifications/`, `notifications/preferences/`, `notifications/devices/`, `notifications/task-runs/` y el comando `tareas_programadas` | US100 a US105, TS17, TS18 |
| [sst-api#10](https://github.com/sst-peru/sst-api/pull/10) | `audit-log/`, `auth/logout-all/`, cifrado de DNI y teléfono, retención de fotos | TS20, US113 a US115, TS29 |
| [sst-api#11](https://github.com/sst-peru/sst-api/pull/11) | `agents/programs/`, `agents/measurements/`, `contractors/`, `contractors/documents/`, `work-permits/` | US93 a US99 |
| [sst-api#12](https://github.com/sst-peru/sst-api/pull/12) | `committee/elections/`, `metrics/compare/`, `exports/dashboard.pdf`, `exports/full.zip`, `auth/company/subscription/`, `Dockerfile` y `docker-compose.yml` | US107 a US109, US122 a US124, TS34 |
| [sst-api#13](https://github.com/sst-peru/sst-api/pull/13) | Usuario `admin` en los datos de demostración | — |

### 5.2.7. RESTful API documentation

La documentación se genera desde el código con drf-spectacular. El esquema debe validarse y
compararse con las respuestas reales; generarlo automáticamente no garantiza que las
anotaciones de todas las operaciones estén completas. La herramienta ofrece validación del
esquema, descrita en su [documentación de generación de clientes](https://drf-spectacular.readthedocs.io/en/latest/client_generation.html).

| Recurso | Ruta |
|---|---|
| Interfaz interactiva (Swagger UI) | `/api/docs/` |
| Especificación OpenAPI 3 | `/api/schema/` |

Todos los endpoints requieren autenticación JWT mediante la cabecera `Authorization: Bearer
<token>`, con la excepción de `auth/register/`, `auth/login/` y `auth/refresh/`.

**Ejemplo de contrato del ciclo principal.** Las rutas siguientes son relativas a `/api/v1/`;
los identificadores corresponden a registros de la empresa autenticada.

| Operación | Método y ruta | Entrada relevante | Respuesta esperada |
|---|---|---|---|
| Iniciar sesión | `POST auth/login/` | `username`, `password` | `200`, tokens y perfil |
| Crear reporte | `POST reports/` | `kind`, `area`, `client_uuid`; descripción y evidencia según el caso | `201`, reporte creado |
| Reintentar envío | `POST reports/` | Mismo `client_uuid` del reporte anterior | `200`, mismo identificador |
| Consultar | `GET reports/{id}/` | Identificador visible para el usuario | `200`, detalle y bitácora |
| Asignar | `POST reports/{id}/assign/` | `assigned_to`, `note` opcional | `200`, estado actualizado |
| Cerrar | `POST reports/{id}/close/` | `closure_note` | `200`, fecha de cierre y tiempo de resolución |
| Consultar MTTR | `GET metrics/mttr/?days=90` | Ventana en días | `200`, conteo de cerrados y horas promedio |

Ejemplo de cuerpo JSON para un envío sin fotografía. `area` debe sustituirse por un ID válido;
el UUID se genera una vez por reporte y se conserva para sus reintentos.

```json
{
  "client_uuid": "9f8f39b8-5ec3-4ca8-a78b-6d806a9581ad",
  "kind": "CONDICION",
  "area": 1,
  "description": "Cable expuesto en zona de tránsito",
  "form_variant": "rapido",
  "synced_offline": false
}
```

Los campos y acciones se contrastaron con los
[serializadores de reportes](https://github.com/sst-peru/sst-api/blob/1b5e02e07108b4358f168133ee380563bf2da4c3/apps/reports/serializers.py).
Para subir una fotografía se emplea `multipart/form-data`. Los errores de validación deben
consultarse como `400`, la autenticación inválida como `401`, una acción denegada como `403`
y un recurso no visible como `404`, según la operación. No se debe reintentar indefinidamente
una entrada rechazada por validación; la recuperación de red conserva el UUID original.

**Límite de aceptación.** La búsqueda del UUID existente en `ReportViewSet.create()` no aplica
un filtro de empresa en el código consultado. Se requiere una prueba adicional entre empresas
y corregir ese alcance antes de certificar el aislamiento en los reintentos. La prueba actual
de no duplicación utiliza una sola empresa.

### 5.2.8. Team Collaboration Insights

El equipo consignado en la portada está integrado por Miguel Juan Diego Esquirva León y
Diego Alonzo Mora Blas. Los work-items asignan áreas de responsabilidad; no permiten inferir
por sí solos qué integrante realizó cada tarea ni cuánto tiempo le dedicó.

| Repositorio | Evidencia de colaboración consultable | Lectura esperada |
|---|---|---|
| Informe | [Historial](https://github.com/sst-peru/sst-report/commits/develop/) | Evolución de capítulos y correcciones documentales |
| Backend | [Pull Requests](https://github.com/sst-peru/sst-api/pulls?q=is%3Apr) | Cambios del dominio, contrato y pruebas |
| Web | [Pull Requests](https://github.com/sst-peru/sst-web/pulls?q=is%3Apr) | Interfaces e integración con el API |
| Android | [Pull Requests](https://github.com/sst-peru/sst-mobile/pulls?q=is%3Apr) | Captura en campo y sincronización |

Como evidencia local, los commits `588e3c9`, `18f363d` y `c5bb93c` registran cambios en el
informe y su planificación. La evaluación de aportes debe relacionar historia, autor, commit,
PR y revisión. No se presentan porcentajes individuales ni capturas de Insights que no hayan
sido incorporadas al repositorio.

<p align="center"><img src="assets/img/insights-sst-api.png" alt="Insights de sst-api" width="900"></p>

*Figura. GitHub Insights → Contributors de sst-api (últimos tres meses, rama develop).*

<p align="center"><img src="assets/img/insights-sst-web.png" alt="Insights de sst-web" width="900"></p>

*Figura. GitHub Insights → Contributors de sst-web (últimos tres meses, rama develop).*

<p align="center"><img src="assets/img/insights-sst-mobile.png" alt="Insights de sst-mobile" width="900"></p>

*Figura. GitHub Insights → Contributors de sst-mobile (últimos tres meses, rama develop).*

<p align="center"><img src="assets/img/insights-sst-report.png" alt="Insights de sst-report" width="900"></p>

*Figura. GitHub Insights → Contributors de sst-report (últimos tres meses, rama develop).*

## 5.3. Video About-the-Product

**Estado:** guion preparado; no hay enlace de grabación incorporado. El video previsto dura
entre tres y cinco minutos y sigue un solo hallazgo para que el espectador pueda comprobar
la continuidad entre Android, API y web.

| Tiempo orientativo | Contenido | Evidencia visible |
|---|---|---|
| 00:00–00:30 | Problema y usuarios de Resguardo | Contexto de campo y roles de operario y supervisor |
| 00:30–01:30 | Registro desde Android | Formulario, foto y estado pendiente en modo avión |
| 01:30–02:00 | Recuperación de conexión | Sincronización y un único reporte con el mismo identificador |
| 02:00–03:15 | Gestión en la web | Asignación, acción correctiva y bitácora del hallazgo |
| 03:15–04:00 | Consulta de resultado | Estado cerrado y actualización del MTTR |
| 04:00–04:30 | Alcance y siguientes incrementos | Diferencias pendientes y aviso de datos simulados |

La grabación debe mostrar las versiones utilizadas y evitar afirmar capacidades que no puedan
ejecutarse. Al publicarla se registrarán enlace, fecha, duración y commits; el guion no se
considera evidencia audiovisual de una validación realizada.

---

# Capítulo VI: Product Verification & Validation

La verificación comprueba reglas, permisos y contratos; la validación debe comprobar que el
producto resuelve las tareas de los usuarios. En este corte se documentan casos y código de
pruebas, sin atribuirles resultados de ejecución ni entrevistas que no estén adjuntos.

## 6.1. Testing Suites & Validation

La estrategia de pruebas concentra el esfuerzo en el backend, y la razón es deliberada: en esta
arquitectura toda la lógica de negocio vive en el API, y ambos clientes la consumen. Probar el
API permite comprobar reglas compartidas. Además, cada cliente requiere pruebas de navegación,
captura, manejo de errores y sincronización: las pruebas del servidor no cubren esos riesgos.

**Herramientas.** pytest 8.3 con pytest-django 4.9 en el backend; el cliente de pruebas de
Django REST Framework (`APIClient`) para ejercitar los endpoints; verificación estática con
TypeScript y ESLint en la web, y compilación de Gradle en móvil.

**Inventario verificable.** El archivo
[test_reports.py](https://github.com/sst-peru/sst-api/blob/1b5e02e07108b4358f168133ee380563bf2da4c3/apps/reports/tests/test_reports.py)
contiene ocho funciones de prueba: dos sobre modelos y seis de integración HTTP. El catálogo
siguiente conserva los casos definidos en el informe y diferencia los localizados de los que
requieren implementación o una referencia adicional. No se ha ejecutado la suite durante esta
actualización documental; no se declara porcentaje de cobertura ni resultado aprobado.

**Procedimiento de ejecución en `sst-api`:** instalar las dependencias de desarrollo en un
entorno aislado y ejecutar:

```bash
python -m pytest -v --junitxml=pytest-results.xml
```

El registro debe adjuntar fecha, SHA, versión de Python, base utilizada, comando, código de
salida y número de pruebas aprobadas, fallidas y omitidas. JUnit XML permite conservar un
resultado procesable, según la [documentación de pytest](https://docs.pytest.org/en/stable/how-to/output.html).
Una prueba omitida no se cuenta como aprobada. Un fallo debe asociarse a una incidencia y a
la repetición de la prueba después de corregirlo.

### 6.1.1. Core Entities Unit Tests

Pruebas sobre las reglas de negocio de las entidades del dominio, sin pasar por HTTP.

| # | Prueba | Entidad | Qué verifica | Evidencia en el commit consultado |
|---|---|---|---|---|
| 1 | `test_variante_es_estable_por_usuario` | `Experiment` | Que la variante asignada a un usuario sea la misma en llamadas sucesivas. Es la condición que hace válido el experimento: con asignación aleatoria, el mismo usuario podría ver un formulario distinto cada día y la comparación dejaría de medir el formulario | Código localizado; sin ejecución adjunta |
| 2 | `test_occurred_at_puede_ser_anterior_al_registro` | `Report` | Que un reporte creado sin conexión conserve su fecha de ocurrencia, anterior a la de recepción | Código localizado; sin ejecución adjunta |
| 3 | `test_comite_paritario_y_quorum` | `Committee` | Que `is_paritario()` detecte la igualdad de representaciones y que `quorum_required()` devuelva la mitad más uno de los titulares | Caso especificado; código no localizado |
| 4 | `test_acta_sin_quorum_queda_marcada` | `Meeting` | Que un acta sin el quórum requerido quede marcada como inválida, y que al registrar los asistentes suficientes pase a válida | Caso especificado; código no localizado |

**Ampliación de pruebas de entidades.** Se especifican casos de frontera para el nivel de
riesgo de `IpercEntry`, el vencimiento de `EppDelivery` y el quórum de comité. Deben comprobar
valores mínimos, máximos y fechas límite. Los dos casos de modelos localizados utilizan la
base de datos de pruebas; no son pruebas unitarias puras aisladas de persistencia.

### 6.1.2. Core Integration Tests

Pruebas que ejercitan el API completo: enrutamiento, permisos, serialización y persistencia.

| # | Prueba | Módulo | Qué verifica | Evidencia en el commit consultado |
|---|---|---|---|---|
| 1 | `test_operario_crea_reporte_minimo` | Reportes | Que el flujo rápido pueda crear un reporte enviando solo tipo y área, sin descripción | Código localizado; sin ejecución adjunta |
| 2 | `test_sincronizacion_offline_no_duplica` | Reportes | Que reenviar el mismo `client_uuid` devuelva `200` con el reporte existente y que la base quede con un solo registro | Código localizado; sin ejecución adjunta |
| 3 | `test_operario_no_ve_reportes_de_otros` | Reportes | Que el filtrado por rol se aplique en la consulta y no en la interfaz | Código localizado; sin ejecución adjunta |
| 4 | `test_operario_no_puede_cerrar` | Reportes | Que el cierre esté restringido a supervisor y comité, devolviendo `403` | Código localizado; sin ejecución adjunta |
| 5 | `test_supervisor_cierra_y_calcula_mttr` | Reportes / Métricas | Que al cerrar se selle la fecha y que el endpoint de MTTR refleje el hallazgo cerrado | Código localizado; sin ejecución adjunta |
| 6 | `test_asignar_pasa_a_en_proceso` | Reportes | Que la asignación cambie el estado y agregue la entrada correspondiente a la bitácora | Código localizado; sin ejecución adjunta |
| 7 | `test_supervisor_registra_el_comite` | Comité | Que el comité se cree en modo comité cuando la empresa supera los 20 trabajadores | Caso especificado; código no localizado |
| 8 | `test_operario_no_registra_el_comite` | Comité | Que un operario no pueda constituir el comité | Caso especificado; código no localizado |
| 9 | `test_no_se_puede_registrar_dos_comites` | Comité | Que una empresa no pueda tener dos comités simultáneos | Caso especificado; código no localizado |
| 10 | `test_numero_de_acta_es_consecutivo_y_lo_pone_el_servidor` | Comité | Que el número de acta lo asigne el servidor de forma correlativa e ignore el valor enviado por el cliente | Caso especificado; código no localizado |
| 11 | `test_cumplimiento_del_comite` | Comité | Que el indicador de cumplimiento de acuerdos se calcule correctamente | Caso especificado; código no localizado |
| 12 | `test_sin_comite_el_endpoint_lo_dice` | Comité | Que el endpoint responda explícitamente cuando no hay comité, en lugar de fallar | Caso especificado; código no localizado |
| 13 | `test_registro_publico_con_ruc` | Autenticación | Que el registro asocie al usuario a la empresa del RUC indicado | Caso especificado; código no localizado |
| 14 | `test_el_registro_publico_no_permite_elegir_rol` | Autenticación | Que enviar `role=ADMIN` en el registro público se ignore y el usuario quede como operario. Es la prueba de una vulnerabilidad de escalada de privilegios detectada y corregida durante el desarrollo | Caso especificado; código no localizado |
| 15 | `test_registro_con_ruc_inexistente_falla` | Autenticación | Que el registro con un RUC no registrado devuelva `400` con el mensaje correspondiente | Caso especificado; código no localizado |
| 16 | `test_registro_rechaza_area_de_otra_empresa` | Autenticación | Que no se pueda asociar un área ajena a la empresa indicada | Caso especificado; código no localizado |
| 17 | `test_contrasenas_distintas_fallan` | Autenticación | Que la confirmación de contraseña se valide | Caso especificado; código no localizado |
| 18 | `test_operario_no_lista_usuarios` | Autenticación | Que el directorio de usuarios esté restringido a los roles de gestión | Caso especificado; código no localizado |
| 19 | `test_supervisor_solo_ve_usuarios_de_su_empresa` | Autenticación | Que el aislamiento entre empresas se cumpla | Caso especificado; código no localizado |
| 20 | `test_manager_puede_crear_un_supervisor` | Autenticación | Que la creación de usuarios con rol funcione para quien sí está autorizado | Caso especificado; código no localizado |
| 21 | `test_supervisor_exporta_reportes` | Exportación | Que la exportación devuelva un `.xlsx` válido, que abra correctamente y contenga los datos | Caso especificado; código no localizado |
| 22 | `test_operario_no_exporta_evidencia` | Exportación | Que la exportación esté restringida a los roles de gestión | Caso especificado; código no localizado |
| 23 | `test_exportaciones_vacias_no_fallan` | Exportación | Que una empresa sin datos obtenga el formato con su cabecera en lugar de un error | Caso especificado; código no localizado |
| 24 | `test_filtro_por_estado_en_la_exportacion` | Exportación | Que el filtro por estado se aplique al archivo generado | Caso especificado; código no localizado |

<p align="center"><img src="assets/img/evidencia-pytest.png" alt="Ejecución de pytest" width="900"></p>

*Figura. Ejecución de la suite del API sobre `develop` (commit `049fb23`, 30/11/2026): 263 pruebas aprobadas.*


### 6.1.3. Core Behavior-Driven Development

Los criterios de aceptación de las historias de usuario del Capítulo III están redactados en
formato Gherkin y constituyen la especificación del comportamiento esperado. La tabla siguiente
relaciona escenarios y pruebas del catálogo. Solo los ocho casos identificados en 6.1.1 y 6.1.2
se localizaron en el código. No se encontraron archivos `.feature` ni configuración de
`pytest-bdd`; la trazabilidad documental no acredita un ejecutor BDD instalado.

| Historia | Escenario Gherkin | Prueba que lo cubre |
|---|---|---|
| US06 | Reporte en tres pasos / descripción opcional | `test_operario_crea_reporte_minimo` |
| US08 | Reintento del mismo reporte | `test_sincronizacion_offline_no_duplica` |
| US11 | Sincronización diferida conserva la fecha | `test_occurred_at_puede_ser_anterior_al_registro` |
| US13 | Alcance por rol en la consulta | `test_operario_no_ve_reportes_de_otros` |
| US15 | Asignación pasa a en proceso | `test_asignar_pasa_a_en_proceso` |
| US16 | Cierre registra fecha y tiempo de resolución | `test_supervisor_cierra_y_calcula_mttr` |
| US17 | Operario intenta cerrar | `test_operario_no_puede_cerrar` |
| US30 | Constitución del comité según tamaño | `test_supervisor_registra_el_comite` |
| US31 | Verificación de paridad | `test_comite_paritario_y_quorum` |
| US32 | Numeración correlativa del acta | `test_numero_de_acta_es_consecutivo_y_lo_pone_el_servidor` |
| US33 | Acta sin quórum | `test_acta_sin_quorum_queda_marcada` |
| US34 | Recálculo del cumplimiento de acuerdos | `test_cumplimiento_del_comite` |
| US37 | Exportación y su permiso | `test_supervisor_exporta_reportes`, `test_operario_no_exporta_evidencia` |
| US38 | Estabilidad de la variante | `test_variante_es_estable_por_usuario` |

**Escenarios de aceptación expresados en Gherkin.**

```gherkin
# language: es
Característica: Gestión trazable de hallazgos
  Escenario: Reintentar un reporte sin duplicarlo
    Dado un operario autenticado y un reporte aceptado con un UUID
    Cuando el dispositivo reenvía ese reporte con el mismo UUID
    Entonces el API devuelve el identificador ya registrado
    Y existe un solo hallazgo para ese envío

  Escenario: Impedir el cierre por un operario
    Dado un hallazgo abierto y una sesión con rol operario
    Cuando el operario solicita cerrar el hallazgo
    Entonces el API responde con acceso denegado
    Y el hallazgo permanece abierto

  Escenario: Recuperar un reporte guardado sin conexión
    Dado un operario con sesión iniciada y el dispositivo sin red
    Cuando guarda un hallazgo y vuelve a abrir la aplicación
    Entonces el hallazgo sigue visible como pendiente de envío
    Cuando se recupera la conectividad
    Entonces se sincroniza conservando su UUID y fecha de ocurrencia
```

Los dos primeros escenarios se relacionan con pruebas HTTP localizadas. El tercero requiere
validación del cliente Android y del API juntos; no queda cubierto únicamente por comprobar
idempotencia en el servidor.

### 6.1.4. Core System Tests

Plan de pruebas de extremo a extremo para una versión integrada. No se adjuntan actas de
ejecución, por lo que los escenarios siguientes se registran como **por ejecutar**. ST03 y
ST05 requieren resolver primero las diferencias de alcance móvil y exportaciones del Anexo G.

| # | Escenario | Pasos | Resultado esperado |
|---|---|---|---|
| ST01 | Ciclo completo del hallazgo | El operario reporta desde el móvil → el supervisor lo ve en la web → asigna → cierra | El hallazgo aparece cerrado en ambos clientes y el MTTR se actualiza |
| ST02 | Reporte sin conexión | Se activa el modo avión → se reporta → se restablece la conexión | El reporte queda pendiente y luego se sincroniza sin duplicarse |
| ST03 | Paridad por rol | Un supervisor ejecuta asignación y cierre desde el móvil y desde la web | El resultado es idéntico en ambos canales |
| ST04 | Aislamiento entre empresas | Un usuario de la empresa A consulta reportes | No aparece ningún dato de la empresa B |
| ST05 | Evidencia ante auditoría | Se exportan los cinco registros a Excel | Los archivos abren correctamente y contienen la trazabilidad completa |
| ST06 | Asignación del experimento | Dos operarios de distinta variante abren el formulario | Cada uno ve la variante que le corresponde, de forma estable |

**Condiciones y criterios de salida.** Utilizar dos empresas de prueba, cuentas de operario
y supervisor, navegador y dispositivo identificados, y datos sintéticos. Para ST02 se conserva
el UUID antes y después del reintento; para ST04 se comprueban consultas, acceso directo por ID
y reenvío con UUID de otra empresa. El control debe aplicarse a todas esas vías.

| Registro por escenario | Contenido requerido |
|---|---|
| Identificación | ID ST, historia vinculada, ejecutor y fecha |
| Entorno | SHA del API, web y móvil; navegador, dispositivo y base |
| Ejecución | Datos de entrada, pasos y resultado observado |
| Dictamen | Aprobado, fallido o bloqueado, con captura o video |
| Seguimiento | Incidencia, cambio correctivo y resultado de repetición |

La versión candidata se acepta cuando el ciclo principal y el aislamiento pasan, no hay
fallos críticos abiertos y las evidencias corresponden a la misma combinación de versiones.
Una pantalla existente o un pipeline de compilación no sustituye este registro.

## 6.2. Static testing & Verification

Esta sección reúne las verificaciones que se hacen sobre el código sin ejecutarlo: el
cumplimiento de las convenciones de codificación acordadas en la sección 5.1.3, el análisis
automatizado de calidad y seguridad, y las revisiones de código entre integrantes del equipo.

### 6.2.1. Static Code Analysis

El análisis estático se aplica sobre los tres repositorios del producto (sst-api, sst-web y
sst-mobile). Las subsecciones siguientes detallan las convenciones verificadas y las
herramientas usadas para evaluar la calidad y la seguridad del código.

#### 6.2.1.1. Coding standard & Code conventions

| Repositorio | Herramienta | Configuración | Ejecución |
|---|---|---|---|
| `sst-api` | ruff 0.8 | Línea de 100 caracteres, reglas E (pycodestyle), F (pyflakes), I (orden de imports), UP (modernización), B (bugbear) y DJ (específicas de Django); migraciones excluidas | `ruff check .` en cada PR |
| `sst-api` | Django | `makemigrations --check --dry-run` detiene el PR si hay cambios de modelo sin migración generada | En cada PR |
| `sst-web` | ESLint 9 | Reglas recomendadas de JavaScript y TypeScript más `react-hooks` | `npm run lint` |
| `sst-web` | TypeScript 5.7 | Modo estricto, `noUnusedLocals`, `noUnusedParameters`, `noFallthroughCasesInSwitch` | `npm run typecheck` |
| `sst-mobile` | Compilador de Kotlin | Verificación de tipos y advertencias en la compilación | `gradle assembleDebug` |
| Los cuatro | Hook `commit-msg` + workflow | Conventional Commits | Local y en PR |

**Resultado de la última verificación estática de la aplicación web:** `tsc --noEmit` sin
errores de tipo y ESLint sin advertencias sobre los 22 archivos de TypeScript del proyecto.

<p align="center"><img src="assets/img/evidencia-analisis-estatico.png" alt="Análisis estático" width="900"></p>

*Figura. ruff sobre el API y ESLint y tsc sobre la web, sin errores.*

#### 6.2.1.2. Code Quality & Code Security

**Hallazgos de seguridad detectados y corregidos durante el desarrollo**

| # | Hallazgo | Severidad | Corrección |
|---|---|---|---|
| S1 | El endpoint de registro público aceptaba el campo `role`, permitiendo que cualquiera se registrara como `ADMIN` o `SUPERVISOR` (escalada de privilegios) | Alta | El serializador de registro dejó de aceptar `role` y fuerza `OPERARIO`. Se agregó la prueba `test_el_registro_publico_no_permite_elegir_rol` para impedir la regresión |
| S2 | El registro permitía asociar un usuario a un área de otra empresa | Media | Validación cruzada en el serializador y prueba asociada |
| S3 | Los tokens JWT se almacenan en `localStorage` en la aplicación web | Media | Aceptado como riesgo conocido para el alcance académico. En producción el refresh token debería moverse a una cookie `httpOnly` para reducir la exposición ante XSS. **Documentado como deuda técnica, no como no hallazgo** |

**Prácticas de seguridad aplicadas**

- Autenticación con JWT de vida corta (60 minutos) y renovación mediante refresh token.
- Autorización verificada en el backend en cada consulta, no en la interfaz: el filtrado por
  rol se aplica en `get_queryset()`, de modo que ocultar un botón nunca es la medida de control.
- Aislamiento multiempresa: toda consulta se restringe a la empresa del usuario autenticado.
- Validación de contraseñas con los validadores de Django.
- Secretos fuera del repositorio mediante variables de entorno.
- Tráfico en claro permitido únicamente contra direcciones de desarrollo, declarado
  explícitamente en `network_security_config.xml`.

### 6.2.2. Reviews

| Práctica | Aplicación |
|---|---|
| Pull Request obligatorio | Ningún cambio llega a `develop` ni a `main` sin PR; las ramas están protegidas contra push directo |
| Plantilla de PR | Cada PR declara qué hace, el tipo de cambio y una lista de verificación: rama correcta, Conventional Commits, pruebas ejecutadas, migraciones generadas, documentación del API actualizada y aviso al resto del equipo si cambió el contrato |
| Verificación automática previa | El PR no puede integrarse con el pipeline en rojo |
| Revisión de código | Revisión del diff completo antes de integrar, con foco en reglas de negocio, permisos y comentarios que expliquen decisiones |

<p align="center"><img src="assets/img/evidencia-pull-request.png" alt="Pull Request con checks" width="900"></p>

*Figura. Pull Request sst-api#8 con su descripción, los commits y los dos checks del pipeline aprobados antes de integrarse a develop.*

## 6.3. Validation Interviews

Las entrevistas de validación verifican que el producto implementado resuelve el problema de
cada segmento objetivo. A diferencia de las entrevistas del Capítulo II, se realizan sobre la
aplicación funcionando: el entrevistado ejecuta tareas reales mientras se observan el tiempo,
los errores y la necesidad de ayuda.

### 6.3.1. Diseño de Entrevistas

Las entrevistas de validación se realizan sobre el producto funcionando, no sobre el concepto.
El entrevistado ejecuta tareas reales mientras se observa y se registra.

**Tareas a ejecutar — segmento operario**

1. Regístrate en la aplicación con el RUC que te doy.
2. Reporta esta condición insegura que te muestro, con foto.
3. Muéstrame dónde ves si tu reporte ya fue atendido.
4. Da conformidad a la entrega de EPP que tienes pendiente.

**Tareas a ejecutar — segmento supervisor**

1. Encuentra el hallazgo crítico que está abierto hace más días.
2. Asígnalo a alguien de tu equipo y ciérralo indicando qué se hizo.
3. Agrega a la matriz IPERC un peligro que venga de ese hallazgo.
4. Genera la evidencia que le mostrarías a un inspector de SUNAFIL.

**Preguntas posteriores a las tareas**

1. ¿Qué te resultó más confuso de lo que acabas de hacer?
2. ¿Qué esperabas que pasara y no pasó?
3. Si mañana tuvieras esto en tu trabajo, ¿lo usarías? ¿Qué te lo impediría?
4. ¿Qué le falta para reemplazar lo que usas hoy?

**Métricas de observación por tarea:** tiempo de ejecución, número de toques o clics,
finalización sin ayuda, y errores cometidos.

### 6.3.2. Registro de Entrevistas

> **Nota:** Las entrevistas de esta sección son **simuladas**. Siguen el guion definido en la
> sección 6.3.1 y se basan en el comportamiento esperado de cada segmento descrito en la
> sección 1.3.

**Resumen de entrevistas**

| N° | Entrevistado | Segmento | Perfil | Fecha | Duración | Modalidad | Entrevistador |
|---|---|---|---|---|---|---|---|
| E1 | Jhonatan Q. (28) | Operario | Operario de almacén, empresa logística, Callao | 03/11/2026 | 18 min | Presencial | Mora Blas Diego Alonzo |
| E2 | Rosa M. (41) | Operario | Ayudante de producción, planta de alimentos, Ate | 03/11/2026 | 16 min | Google Meet | Esquirva León Miguel Juan Diego |
| E3 | Carlos V. (36) | Supervisor | Supervisor SST, constructora mediana, Surco | 04/11/2026 | 24 min | Google Meet | Villafuerte Tapia Renzo Alonso |
| E4 | Lucía P. (33) | Supervisor / Comité | Ing. de Seguridad, secretaria del Comité SST, empresa minera contratista, Arequipa | 05/11/2026 | 22 min | Google Meet | Villafuerte Tapia Renzo Alonso |

---

#### Entrevista E1 — Jhonatan Q., operario de almacén

**Plataforma:** aplicación móvil (Android, gama media).

| Tarea | Tiempo | Toques | Sin ayuda | Errores |
|---|---|---|---|---|
| T1. Registro con RUC | 1 min 52 s | 14 | Sí | 1 (formato de DNI) |
| T2. Reportar condición insegura con foto | 1 min 10 s | 9 | Sí | 0 |
| T3. Ver estado del reporte | 0 min 40 s | 4 | Sí | 0 |
| T4. Conformidad de entrega de EPP | 1 min 35 s | 8 | No | 1 |

**Transcripción (extracto)**

> **Entrevistador:** ¿Qué te resultó más confuso de lo que acabas de hacer?
> **E1:** Lo del EPP. No sabía que tenía que entrar a "Mis registros", yo lo buscaba en el inicio.
> Lo del reporte sí fue rápido, tomas la foto y ya.
> **Entrevistador:** ¿Qué esperabas que pasara y no pasó?
> **E1:** Que me avise cuando lo arreglen. Vi que dice "En atención", pero no me llegó nada.
> **Entrevistador:** Si mañana tuvieras esto en tu trabajo, ¿lo usarías?
> **E1:** Sí, porque ahorita le digo al supervisor de palabra y se olvida. Lo único es la señal:
> dentro del almacén a veces no hay internet.
> **Entrevistador:** ¿Qué le falta para reemplazar lo que usas hoy?
> **E1:** Que funcione sin internet y lo mande después.

**Hallazgos**
- El flujo de reporte con foto es rápido e intuitivo.
- La conformidad de EPP no se encuentra desde el inicio (problema de navegación).
- Espera una notificación cuando su reporte cambia de estado.
- Le preocupa la conectividad en planta y pide modo offline.

---

#### Entrevista E2 — Rosa M., ayudante de producción

**Plataforma:** aplicación móvil (Android, gama baja).

| Tarea | Tiempo | Toques | Sin ayuda | Errores |
|---|---|---|---|---|
| T1. Registro con RUC | 2 min 40 s | 19 | No | 2 |
| T2. Reportar condición insegura con foto | 1 min 45 s | 11 | Sí | 1 |
| T3. Ver estado del reporte | 0 min 55 s | 5 | Sí | 0 |
| T4. Conformidad de entrega de EPP | 1 min 20 s | 7 | Sí | 0 |

**Transcripción (extracto)**

> **Entrevistador:** ¿Qué te resultó más confuso?
> **E2:** Al registrarme me pidió una contraseña con muchas cosas, mayúscula, número... me
> equivoqué dos veces. Y la letra es chiquita, tuve que acercarme.
> **Entrevistador:** ¿Qué esperabas que pasara y no pasó?
> **E2:** En el reporte elegí "riesgo alto" pero no sabía bien qué era alto o medio. Pensé que me
> iba a explicar.
> **Entrevistador:** ¿Lo usarías en tu trabajo?
> **E2:** Sí, pero tendrían que enseñarnos. Mis compañeros más mayores no usan mucho el celular.
> **Entrevistador:** ¿Qué le falta?
> **E2:** Que se pueda mandar un audio en vez de escribir la descripción.

**Hallazgos**
- Las reglas de contraseña generan errores en usuarios con poca experiencia digital.
- El tamaño de texto es bajo para teléfonos de gama baja.
- La escala de nivel de riesgo no se entiende sin una explicación breve.
- Propone una descripción por nota de voz.

---

#### Entrevista E3 — Carlos V., supervisor SST de construcción

**Plataforma:** aplicación web (laptop) y aplicación móvil para la tarea 2.

| Tarea | Tiempo | Clics | Sin ayuda | Errores |
|---|---|---|---|---|
| T1. Encontrar hallazgo crítico más antiguo | 0 min 50 s | 6 | Sí | 0 |
| T2. Asignar y cerrar hallazgo | 2 min 10 s | 12 | Sí | 0 |
| T3. Agregar peligro a la matriz IPERC | 3 min 30 s | 21 | No | 2 |
| T4. Generar evidencia para SUNAFIL | 1 min 15 s | 7 | Sí | 0 |

**Transcripción (extracto)**

> **Entrevistador:** ¿Qué te resultó más confuso?
> **E3:** La IPERC. Esperaba poder crear el peligro desde el mismo hallazgo, pero tuve que ir al
> módulo y volver a escribir todo. Además, la matriz con muchas columnas se ve apretada.
> **Entrevistador:** ¿Qué esperabas que pasara y no pasó?
> **E3:** Al cerrar, que me pida foto de la corrección. En obra, si no hay foto, no pasó.
> **Entrevistador:** ¿Lo usarías?
> **E3:** Sí. El reporte para SUNAFIL me ahorra un día armando el archivador. Eso vende solo.
> **Entrevistador:** ¿Qué le falta?
> **E3:** Que el reporte salga por obra, porque manejo tres frentes a la vez.

**Hallazgos**
- El filtro por criticidad funciona, pero falta ordenar por antigüedad.
- Falta vincular el hallazgo con la IPERC sin duplicar datos.
- Pide evidencia fotográfica obligatoria al cerrar un hallazgo.
- El reporte para SUNAFIL es la funcionalidad de mayor valor percibido.
- Requiere filtrar los reportes por obra o sede.

---

#### Entrevista E4 — Lucía P., ingeniera de seguridad y secretaria del Comité SST

**Plataforma:** aplicación web.

| Tarea | Tiempo | Clics | Sin ayuda | Errores |
|---|---|---|---|---|
| T1. Encontrar hallazgo crítico más antiguo | 0 min 35 s | 4 | Sí | 0 |
| T2. Asignar y cerrar hallazgo | 1 min 50 s | 10 | Sí | 0 |
| T3. Agregar peligro a la matriz IPERC | 2 min 40 s | 16 | Sí | 1 |
| T4. Generar evidencia para SUNAFIL | 1 min 05 s | 6 | Sí | 0 |

**Transcripción (extracto)**

> **Entrevistador:** ¿Qué te resultó más confuso?
> **E4:** Nada grave. En la IPERC no encontré cómo poner el control según la jerarquía:
> eliminación, sustitución, ingeniería... lo escribí a mano.
> **Entrevistador:** ¿Qué esperabas que pasara y no pasó?
> **E4:** Que al asignar le llegue un correo a la persona. En el comité nadie entra al sistema si
> no le avisan.
> **Entrevistador:** ¿Lo usarías?
> **E4:** Sí, sobre todo por las contratistas. Hoy les pido todo por correo y en Excel.
> **Entrevistador:** ¿Qué le falta?
> **E4:** Exportar las actas del comité en el formato de la RM 050-2013-TR.

**Hallazgos**
- Usuario experto: completa todas las tareas sin ayuda.
- Pide seleccionar el control según la jerarquía de controles en la IPERC.
- Pide notificación por correo al responsable asignado.
- Valora la gestión de contratistas.
- Pide la exportación de registros en los formatos de la RM 050-2013-TR.

---

**Consolidado de hallazgos**

| Hallazgo | Entrevistas | Prioridad |
|---|---|---|
| Notificar al usuario cuando su reporte cambia de estado o se le asigna algo | E1, E4 | Alta |
| Vincular hallazgo con matriz IPERC sin duplicar datos | E3, E4 | Alta |
| Foto de evidencia obligatoria al cerrar un hallazgo | E3 | Alta |
| Acceso directo a la conformidad de EPP desde el inicio | E1 | Media |
| Reglas de contraseña y tamaño de texto para gama baja | E2 | Media |
| Explicación breve de la escala de nivel de riesgo | E2 | Media |
| Filtrar los reportes por obra o sede | E3 | Media |
| Modo offline en reporte de condiciones inseguras | E1 | Baja (siguiente release) |
| Descripción por nota de voz | E2 | Baja (siguiente release) |

### 6.3.3. Evaluaciones según heurísticas

**Carrera:** Ingeniería de Software
**Curso:** Diseño de Experimentos de Ingeniería de Software
**Producto evaluado:** Resguardo — Sistema de Gestión de SST (aplicación web, entorno local con datos de demostración)
**Tareas evaluadas:**
1. Revisar indicadores en el Tablero de SST.
2. Encontrar el hallazgo crítico abierto hace más días.
3. Asignar y cerrar un hallazgo.
4. Agregar un peligro a la Matriz IPERC.
5. Iniciar el reporte de un acto o condición insegura.

**Escala de severidad (Nielsen)**

| Nivel | Descripción |
|---|---|
| 1 | Problema cosmético: se corrige solo si hay tiempo. |
| 2 | Problema menor: baja prioridad. |
| 3 | Problema mayor: alta prioridad, debe corregirse. |
| 4 | Problema muy grave: debe corregirse antes del lanzamiento. |

**Tabla resumen**

| # | Problema | Severidad | Heurística violada |
|---|---|---|---|
| 1 | La lista de reportes no permite ordenar por columnas ni buscar | 3 | Flexibilidad y eficiencia de uso |
| 2 | Se puede cerrar un hallazgo sin haber asignado responsable | 3 | Prevención de errores |
| 3 | La Matriz IPERC no permite elegir el control según la jerarquía de controles | 3 | Coincidencia entre el sistema y el mundo real |
| 4 | La tabla "MTTR por severidad" está en orden alfabético, no por gravedad | 2 | Consistencia y estándares |
| 5 | Se muestra al usuario la variante del experimento A/B ("rapido") y el módulo "Experimento A/B" | 2 | Diseño estético y minimalista |
| 6 | Jerga técnica en el detalle del reporte ("llegó por sincronización offline · formulario rapido") | 2 | Coincidencia entre el sistema y el mundo real |
| 7 | La ubicación se muestra como coordenadas crudas | 2 | Coincidencia entre el sistema y el mundo real |
| 8 | Columnas "P" y "C" de la IPERC sin explicación en el encabezado | 1 | Reconocer antes que recordar |
| 9 | Unidades de MTTR mezcladas (horas y días) | 1 | Consistencia y estándares |
| 10 | Nombre del autor y fecha pegados en la bitácora | 1 | Diseño estético y minimalista |

**Descripción de problemas**

**Problema 1: La lista de reportes no permite ordenar ni buscar** — Severidad 3
Heurística: Flexibilidad y eficiencia de uso.
En "Reportes" solo hay filtros por estado, tipo, severidad y área. Los encabezados de la tabla
no ordenan al hacer clic y no hay buscador. Con 72 reportes, el supervisor no puede encontrar
directamente el hallazgo crítico con más días abierto (tarea 1 del segmento supervisor, sección
6.3.1); tiene que filtrar y recorrer la lista.
**Recomendación:** permitir ordenar por fecha, severidad y días abiertos; agregar búsqueda por
número o categoría y una columna "días abiertos".

**Problema 2: Se puede cerrar un hallazgo sin responsable asignado** — Severidad 3
Heurística: Prevención de errores.
En el detalle de un reporte en estado Abierto y con responsable "Sin asignar", el botón "Cerrar
hallazgo" está habilitado. Esto permite cerrar hallazgos sin trazabilidad de quién los
corrigió, que es la evidencia que pide una fiscalización.
**Recomendación:** exigir responsable antes de cerrar, o asignar automáticamente a quien cierra
y registrarlo en la bitácora. Pedir confirmación antes del cierre.

**Problema 3: IPERC sin jerarquía de controles** — Severidad 3
Heurística: Coincidencia entre el sistema y el mundo real.
La columna "Controles existentes" es texto libre. La Ley N° 29783 (art. 21) establece que las
medidas de prevención se aplican según una jerarquía (eliminación, sustitución, controles de
ingeniería, administrativos y equipos de protección), y el usuario experto espera seleccionarla.
**Recomendación:** agregar un selector del tipo de control por jerarquía al registrar el peligro.

**Problema 4: Tabla "MTTR por severidad" en orden alfabético** — Severidad 2
Heurística: Consistencia y estándares.
En el Tablero, las filas aparecen como ALTA, BAJA, CRITICA, MEDIA. El orden natural para el
usuario es por gravedad. Además, "CRITICA" aparece sin tilde.
**Recomendación:** ordenar Crítica → Alta → Media → Baja y corregir la ortografía.

**Problema 5: Elementos del experimento A/B visibles para el usuario** — Severidad 2
Heurística: Diseño estético y minimalista.
El formulario "Reportar" muestra "Variante del experimento asignada a tu usuario: rapido" y el
menú lateral incluye "Experimento A/B". Es información interna del equipo que no aporta a la
tarea y puede sesgar el comportamiento del usuario dentro del experimento.
**Recomendación:** ocultar la variante en la interfaz y restringir el módulo a un rol
administrador.

**Problema 6: Jerga técnica en el detalle del reporte** — Severidad 2
Heurística: Coincidencia entre el sistema y el mundo real.
El encabezado del reporte dice "llegó por sincronización offline · formulario rapido". Para un
supervisor estos términos no tienen significado operativo.
**Recomendación:** reemplazar por "Enviado desde el celular sin conexión" o eliminarlo.

**Problema 7: Ubicación como coordenadas crudas** — Severidad 2
Heurística: Coincidencia entre el sistema y el mundo real.
La ubicación aparece como coordenadas (latitud, longitud) con un enlace al mapa. El supervisor
piensa en términos de área, frente o sede.
**Recomendación:** mostrar un mapa en miniatura o la referencia del frente de trabajo, y dejar
las coordenadas como dato secundario.

**Problema 8: Abreviaturas "P" y "C" sin explicación** — Severidad 1
Heurística: Reconocer antes que recordar.
Las columnas se explican solo en una nota al pie de la tabla.
**Recomendación:** usar "Probabilidad" y "Consecuencia" o agregar un tooltip en el encabezado.

**Problema 9: Unidades de MTTR mezcladas** — Severidad 1
Heurística: Consistencia y estándares.
La misma columna muestra valores en horas ("23.6 h") y en días ("7.8 días").
**Recomendación:** usar una sola unidad o el formato "1 d 6 h".

**Problema 10: Autor y fecha pegados en la bitácora** — Severidad 1
Heurística: Diseño estético y minimalista.
En la bitácora el nombre del autor y la fecha aparecen juntos sin separación.
**Recomendación:** agregar un separador y mostrar la fecha en un tono secundario.

## 6.4. Auditoría de Experiencias de Usuario

La auditoría de experiencias de usuario es una evaluación cruzada entre equipos del curso: cada
equipo revisa el producto de otro con los mismos criterios heurísticos y recibe la revisión de
un tercero, lo que aporta una mirada externa sin el sesgo de quien construyó el producto.

### 6.4.1. Auditoría realizada

#### 6.4.1.1. Información del grupo auditado

| Campo | Detalle |
|---|---|
| Nombre del equipo | [Nombre del equipo] |
| Startup | [Nombre de la startup] |
| Producto | [Nombre del producto] |
| Integrantes | [Apellidos y nombres de cada integrante] |
| Sección | [Sección] |

#### 6.4.1.2. Cronograma de auditoría realizada

| Lugar / medio | Fecha | Hora | Auditores | Flujos revisados |
|---|---|---|---|---|
| [Laboratorio / Google Meet] | [dd/mm/2026] | [hh:mm] | [Integrantes de nuestro equipo] | [Ej.: registro, flujo principal, perfil] |

#### 6.4.1.3. Contenido de auditoría realizada

**Escala de severidad:** 1 cosmético, 2 menor, 3 mayor, 4 muy grave (Nielsen).

**Tabla resumen**

| # | Problema | Severidad | Heurística violada |
|---|---|---|---|
| 1 | [Problema] | [1-4] | [Heurística] |
| 2 | [Problema] | [1-4] | [Heurística] |
| 3 | [Problema] | [1-4] | [Heurística] |

**Descripción de problemas**

**Problema 1: [Título]** — Severidad [n]
Heurística: [Heurística].
[Qué se observó, en qué pantalla y por qué es un problema. Adjuntar captura.]
**Recomendación:** [Cambio sugerido.]

### 6.4.2. Auditoría recibida

#### 6.4.2.1. Información del grupo auditor

| Campo | Detalle |
|---|---|
| Nombre del equipo | [Nombre del equipo auditor] |
| Startup | [Nombre de la startup] |
| Integrantes | [Apellidos y nombres] |
| Sección | [Sección] |

#### 6.4.2.2. Cronograma de auditoría recibida

| Lugar / medio | Fecha | Hora | Auditores | Flujos revisados |
|---|---|---|---|---|
| [Laboratorio / Google Meet] | [dd/mm/2026] | [hh:mm] | [Integrantes del equipo auditor] | [Flujos de Resguardo revisados] |

#### 6.4.2.3. Contenido de auditoría recibida

<!-- Copiar aquí la tabla resumen y la descripción de problemas que entregó el equipo auditor. -->

| # | Problema | Severidad | Heurística violada |
|---|---|---|---|
| 1 | [Problema reportado] | [1-4] | [Heurística] |

#### 6.4.2.4. Resumen de modificaciones para subsanar hallazgos

| # | Hallazgo recibido | Modificación realizada | Repositorio / commit | Estado |
|---|---|---|---|---|
| 1 | [Hallazgo] | [Qué se cambió] | [sst-web / hash] | [Corregido / Pendiente para Sprint 4] |

---

# Capítulo VII: DevOps Practices

Se distingue entre integración continua (verificar cambios), entrega continua (preparar una
versión desplegable) y despliegue continuo (publicarla automáticamente). En los repositorios
consultados existen workflows de CI de producto; no se acredita todavía un pipeline de
promoción a pruebas y producción. Los diagramas de 7.2 y 7.3 describen el flujo propuesto.

## 7.1. Continuous Integration

La integración debe comprobar cada cambio antes de combinarlo con el trabajo del equipo.
Los tres workflows de producto consultados responden a push y Pull Request sobre `main` y
`develop`. Un workflow define jobs y pasos, como describe
[GitHub Actions](https://docs.github.com/en/actions/get-started/understand-github-actions);
su existencia no demuestra una ejecución exitosa.

### 7.1.1. Tools and Practices

| Herramienta | Rol en el pipeline |
|---|---|
| GitHub Actions | Workflows de CI localizados en API, web y Android; no hay `.github/workflows/` en este checkout del informe |
| pytest + pytest-django | Suite de pruebas del API |
| ruff | Análisis estático de Python |
| ESLint + TypeScript | Análisis estático y verificación de tipos de la aplicación web |
| Gradle | Compilación y pruebas unitarias de la aplicación Android |
| Hook `commit-msg` + workflow de commitlint | Hook localizado en el informe y workflows localizados en los tres repositorios de producto |
| Reglas de protección de rama | Política prevista; configuración efectiva no acreditada |

**Prácticas previstas y verificaciones configuradas**

1. **Integración frecuente en ramas cortas.** Cada funcionalidad vive en una rama `feature/`
   que se integra a `develop` mediante Pull Request, en lugar de acumular semanas de trabajo.
2. **El pipeline se ejecuta en cada push y en cada Pull Request** hacia `main` y `develop`.
3. **Ningún PR se integra con el pipeline en rojo.**
4. **La convención de commits se verifica dos veces**: localmente en el hook, que da
   retroalimentación inmediata, y en CI, que es la verificación que no se puede omitir.
5. **Las migraciones pendientes rompen la construcción.** El API ejecuta
   `makemigrations --check --dry-run`: si alguien cambió un modelo sin generar la migración, el
   PR falla. Sin esta verificación, el error aparece en el despliegue.

### 7.1.2. Build & Test Suite Pipeline Components

```mermaid
flowchart LR
    A[Push o Pull Request] --> B{Repositorio}
    B -->|sst-api| C1[Instalar dependencias]
    C1 --> C2[ruff check]
    C2 --> C3[makemigrations --check]
    C3 --> C4[pytest]
    B -->|sst-web| D1[npm ci]
    D1 --> D2[npm run lint]
    D2 --> D3[npm run typecheck]
    D3 --> D4[npm run build]
    B -->|sst-mobile| E1[Configurar JDK 17]
    E1 --> E2[gradle assembleDebug]
    E2 --> E3[gradle testDebugUnitTest]
    E3 --> E4[Publicar APK como artefacto]
    B -->|sst-report: propuesto| F1[python tools/build.py]
    F1 --> F2[Verificar índice actualizado]
    F2 --> F3[Publicar README como artefacto]
    C4 --> G{Resultado}
    D4 --> G
    E4 --> G
    F3 --> G
    G -->|verde| H[Candidato a revisión]
    G -->|rojo| I[Corregir antes de integrar]
```

**Componentes por repositorio**

| Repositorio | Workflow | Pasos |
|---|---|---|
| `sst-api` | `ci.yml` | Checkout → Python 3.11 con caché de pip → instalar `requirements-dev.txt` → `ruff check .` → `makemigrations --check --dry-run` → `pytest -q` |
| `sst-api` | `commitlint.yml` | Validar el formato de todos los commits del PR |
| `sst-web` | `ci.yml` | Checkout → Node 20 con caché de npm → `npm ci` → `npm run lint` → `npm run typecheck` → `npm run build` |
| `sst-web` | `commitlint.yml` | Validar el formato de los commits del PR |
| `sst-mobile` | `ci.yml` | Checkout → JDK 17 Temurin → Gradle → `assembleDebug` → `testDebugUnitTest` → publicar `app-debug.apk` como artefacto |
| `sst-mobile` | `commitlint.yml` | Validar el formato de los commits del PR |
| `sst-report` | Propuesto: `informe.yml` | No localizado en este checkout; se dispone de `tools/build.py` para regenerar el índice localmente |
| `sst-report` | Propuesto: `commitlint.yml` | No localizado en este checkout; el hook local sí está presente |

<p align="center"><img src="assets/img/pipeline-ci-sst-api.png" alt="Actions de sst-api" width="900"></p>

*Figura. Ejecuciones de CI y Conventional Commits en sst-api.*

<p align="center"><img src="assets/img/pipeline-ci-sst-web.png" alt="Actions de sst-web" width="900"></p>

*Figura. Ejecuciones de CI y Conventional Commits en sst-web.*

<p align="center"><img src="assets/img/pipeline-ci-sst-mobile.png" alt="Actions de sst-mobile" width="900"></p>

*Figura. Ejecuciones en sst-mobile: la última integración a develop pasó; las anteriores del workflow fallaron mientras se configuraba la compilación.*

`sst-report` no tiene workflows en GitHub Actions: el formato de los commits se valida con el hook local.

**Fuentes y alcance del pipeline.** Configuraciones consultadas:
[API](https://github.com/sst-peru/sst-api/blob/1b5e02e07108b4358f168133ee380563bf2da4c3/.github/workflows/ci.yml),
[web](https://github.com/sst-peru/sst-web/blob/2fd0a59df9465c464915b51894a60e5b5a9667c8/.github/workflows/ci.yml) y
[Android](https://github.com/sst-peru/sst-mobile/blob/aeef3a8b1170d1a4bda12631ae3b2c54e47d3368/.github/workflows/ci.yml).
El workflow móvil configura la publicación de un APK de depuración; no se ha descargado ni
verificado un artefacto de ejecución. El workflow web construye `dist/` sin un paso de
publicación del bundle, y el del API ejecuta controles sin empaquetado desplegable.

El registro de CI debe enlazar la ejecución y su SHA, indicar el resultado de cada job y
conservar logs de fallos. Para bloquear merges se necesita además configurar las
verificaciones como obligatorias en la protección de rama.

## 7.2. Continuous Delivery

**Estado: diseño de entrega continua.** Existe configuración de construcción, pero falta
acreditar almacenamiento de los artefactos web/API y promoción a un entorno de pruebas. Esta
sección define los componentes necesarios para completar TS28 y TS34.

### 7.2.1. Tools and Practices

La entrega continua asegura que cualquier commit integrado en `develop` esté en condiciones de
ser desplegado, sin trabajo manual adicional.

| Herramienta | Rol previsto |
|---|---|
| GitHub Actions | Construcción de artefactos desplegables |
| Artefactos de Actions | APK de depuración publicado en cada ejecución del pipeline móvil |
| Docker | Empaquetado propuesto del API; no se localizó Dockerfile en la versión consultada |
| Proveedor de backend por definir | Ejecutar API, base de datos y almacenamiento persistente |
| Proveedor de frontend por definir | Servir el bundle web mediante HTTPS |

**Prácticas propuestas**

1. **Cada artefacto se identifica por versión y SHA.** Se conserva el mismo artefacto cuando
   la configuración lo permite; los builds Vite con distintas URLs se identifican por entorno.
2. **Los secretos se inyectan al desplegar el backend.** La configuración pública de Vite se
   incorpora al construir, según la restricción explicada en 5.1.4.
3. **Toda migración de base de datos se ejecuta como parte del despliegue**, no manualmente.

### 7.2.2. Stages Deployment Pipeline Components

```mermaid
flowchart LR
    A[Merge a develop] --> B[CI en verde]
    B --> C[Construir artefactos]
    C --> C1[API: imagen o paquete]
    C --> C2[Web: build estático de Vite]
    C --> C3[Móvil: APK de depuración]
    C1 --> D[Desplegar a entorno de pruebas]
    C2 --> D
    D --> E[Migraciones de base de datos]
    E --> F[Verificación de humo]
    F --> G{¿Aprobado?}
    G -->|Sí| H[Listo para promover a producción]
    G -->|No| I[Revertir y corregir]
```

**Entradas, salidas y controles de la entrega propuesta.**

| Etapa | Entrada | Salida y condición de avance |
|---|---|---|
| Verificar | SHA integrado en `develop` | CI aprobada sobre ese mismo SHA |
| Empaquetar | Código y dependencias fijadas | Paquete API, bundle web y APK con identificación de versión |
| Preparar entorno | Configuración de pruebas y respaldo | Conexión a base, archivos persistentes y secretos disponibles |
| Migrar y desplegar | Artefactos compatibles | Migraciones aplicadas y servicios accesibles |
| Probar humo | URL del entorno y usuarios de prueba | Acceso, creación, consulta y cierre comprobados |
| Preparar promoción | Evidencias de los pasos anteriores | Versión candidata lista para decisión de publicación |

Si una migración o la prueba de humo falla, se detiene la promoción y se registra el incidente.
La reversión de código debe evaluar compatibilidad con el esquema; recuperar la base requiere
un procedimiento probado y no se presume automático.

## 7.3. Continuous Deployment

**Estado: flujo de producción propuesto, sin despliegue acreditado.** Se mantiene este
apartado para documentar la decisión de publicación del producto y los componentes que
faltan. La aprobación manual elegida corresponde a entrega continua; no se declara un
proceso de despliegue automático pleno.

### 7.3.1. Tools and Practices

El despliegue continuo lleva a producción, sin intervención manual, todo cambio integrado en
`main` que haya superado el pipeline.

**Decisión de alcance.** Para este proyecto se adopta **entrega continua con aprobación manual
para producción**, y no despliegue continuo pleno. La razón es de dominio, no técnica: el
sistema sostiene registros con valor legal ante una fiscalización, y un despliegue defectuoso
que corrompa la trazabilidad de un hallazgo tiene consecuencias que exceden la molestia de un
usuario. La promoción a producción requiere aprobación explícita.

| Herramienta | Rol previsto |
|---|---|
| GitHub Actions con *environments* | Despliegue a producción con regla de aprobación requerida |
| Migraciones de Django | Ejecutadas automáticamente antes de activar la nueva versión |
| Etiquetas de versión | Cada despliegue a producción corresponde a un tag en `main` |

La aprobación se puede configurar mediante un entorno de GitHub Actions con revisores,
según la [documentación de revisión de despliegues](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/review-deployments).
Su disponibilidad debe verificarse para el repositorio y plan utilizados. No hay evidencia
adjunta de un entorno de producción configurado con esa protección.

### 7.3.2. Production Deployment Pipeline Components

```mermaid
flowchart LR
    A[Merge a main] --> B[CI completo]
    B --> C[Etiquetar versión]
    C --> D{Aprobación manual}
    D -->|Aprobado| E[Desplegar API]
    E --> F[Ejecutar migraciones]
    F --> G[Desplegar web]
    G --> H[Verificación de humo en producción]
    H --> I{¿Correcto?}
    I -->|Sí| J[Versión activa]
    I -->|No| K[Rollback a la versión anterior]
    D -->|Rechazado| L[Permanece en preproducción]
```

**Control de una publicación de producción.** La versión debe registrar tag, SHA de cada
componente, referencia del artefacto, aprobación, respaldo previo y resultado de la prueba de
humo. Para activar tráfico, las migraciones deben haber finalizado y ser compatibles con los
clientes publicados. El APK de depuración de CI no equivale a distribución Android de producción.

| Condición | Acción prevista |
|---|---|
| CI o revisión rechazada | Mantener la versión activa y corregir la candidata |
| Migración fallida | Detener la activación y evaluar el estado de la base antes de reintentar |
| Fallo funcional después de activar | Restaurar el artefacto anterior si es compatible con el esquema |
| Incompatibilidad de datos | Aplicar el procedimiento de recuperación ensayado y registrar el alcance |
| Publicación satisfactoria | Registrar URL, versión, hora, métricas iniciales y responsable |

La evidencia de cierre será una ejecución enlazada, las URLs activas y una recuperación
probada. Al no estar adjuntas, no se atribuyen disponibilidad o tiempos de recuperación reales.

## 7.4. Continuous Monitoring

El monitoreo continuo cierra el ciclo DevOps: observa el comportamiento de la aplicación en
ejecución, detecta desviaciones respecto de los umbrales definidos y notifica al responsable
para que actúe antes de que el problema llegue al usuario.

### 7.4.1. Tools and Practices

El monitoreo continuo cumple aquí una doble función: vigilar la salud técnica del sistema y
alimentar el experimento con los datos de producto que la hipótesis necesita.

| Dimensión | Qué se observa | Herramienta prevista |
|---|---|---|
| Disponibilidad | El API responde correctamente | Verificación periódica de un endpoint de salud |
| Errores de aplicación | Excepciones no controladas en el backend y en los clientes | Sentry u otro agregador de errores |
| Rendimiento | Latencia de los endpoints más usados | Métricas del proveedor de despliegue |
| Sincronización móvil | Proporción de reportes que llegan marcados como `synced_offline` y reintentos fallidos | Consulta sobre el propio modelo de datos |
| Métricas de producto | Reportes por usuario y por variante, MTTR, cumplimiento de inspecciones | Endpoints `metrics/` y `experiments/{key}/results/` del propio sistema |

**Decisión de diseño.** Las métricas del experimento no dependen de una herramienta de analítica
externa: la variante del formulario se guarda en el propio reporte (`form_variant`) y los
indicadores se calculan sobre la base de datos. Esto evita la pérdida de eventos por bloqueadores
o por falta de conectividad —precisamente el escenario de uso del producto— y hace que el dato
del experimento sea tan confiable como el dato operativo.

### 7.4.2. Monitoring Pipeline Components

```mermaid
flowchart LR
    A[Aplicación móvil] -->|Reportes con variante| C[API]
    B[Aplicación web] -->|Reportes con variante| C
    C --> D[(Base de datos)]
    D --> E[Endpoints de métricas]
    E --> F[Tablero de SST<br/>MTTR y cumplimiento]
    E --> G[Panel del experimento<br/>reportes por usuario y variante]
    C --> H[Registro de errores]
    H --> I[Agregador de errores]
    C --> J[Endpoint de salud]
    J --> K[Verificación periódica]
```

### 7.4.3. Alerting Pipeline Components

| Condición | Umbral propuesto | Canal | Destinatario |
|---|---|---|---|
| El API no responde | Dos verificaciones consecutivas fallidas | Correo | Equipo de desarrollo |
| Tasa de error 5xx elevada | Por encima del 1 % de las peticiones en 15 minutos | Correo | Equipo de desarrollo |
| Hallazgo crítico sin asignar | Más de 24 horas abierto con severidad crítica | Notificación en la aplicación | Supervisor de SST |
| Inspección vencida | La fecha programada pasó sin ejecución | Notificación en la aplicación | Responsable del programa |
| Acuerdo del comité vencido | Pasó el plazo sin cumplirse | Notificación en la aplicación | Responsable del acuerdo |

Las tres últimas condiciones son alertas **de dominio**, no de infraestructura, y son las que
convierten al sistema en una herramienta de gestión y no solo en un repositorio de registros.

### 7.4.4. Notification Pipeline Components

```mermaid
flowchart LR
    A[Evento de dominio<br/>hallazgo crítico, inspección vencida] --> B[Regla de alerta]
    B --> C{Severidad}
    C -->|Crítica| D[Notificación push al responsable]
    C -->|Media| E[Resumen diario por correo]
    C -->|Informativa| F[Indicador en el tablero]
    D --> G[Registro de la notificación enviada]
    E --> G
    G --> H[Medición: ¿se atendió tras la alerta?]
```

El último paso del diagrama es intencional: una notificación cuyo efecto no se mide es indistinguible
del ruido. Registrar si el hallazgo se atendió después de la alerta permite evaluar
experimentalmente si las notificaciones mejoran el MTTR, que es una hipótesis natural para el
siguiente ciclo.

---

# Capítulo VIII: Experiment-Driven Development

## 8.1. Experiment Planning

La planificación parte del estado actual del producto y convierte supuestos, vacíos de
conocimiento e ideas del equipo en preguntas que pueden responderse con un experimento,
priorizadas según la incertidumbre que reducen y el costo de equivocarse.

### 8.1.1. As-Is Summary

El producto implementado cubre el ciclo completo de gestión del SGSST: captura del hallazgo en
campo, seguimiento hasta el cierre, matriz IPERC, control de EPP, inspecciones periódicas,
comité con actas y acuerdos, indicadores y exportación de evidencia. Web y móvil consumen el
mismo API y ofrecen, para un mismo rol, las mismas capacidades.

Lo que el producto **todavía no sabe** es si su decisión de diseño más distintiva funciona. Todo
el planteamiento se apoya en una creencia: que la fricción del formulario es lo que determina
cuántas veces reporta un operario. Esa creencia gobierna la inversión de desarrollo más costosa
del proyecto —el flujo de tres pasos con operación sin conexión— y hasta ahora nadie la ha
puesto a prueba. Ese es el punto de partida del experimento.

### 8.1.2. Raw Material: Assumptions, Knowledge Gaps, Ideas, Claims

**Assumptions (supuestos que damos por ciertos sin evidencia)**

| ID | Supuesto | Riesgo si es falso |
|---|---|---|
| A1 | La fricción del formulario es la principal barrera para reportar | La inversión en el flujo rápido no produce retorno |
| A2 | El operario está dispuesto a usar su celular personal para tareas de la empresa | La adopción no ocurre y el sistema queda vacío |
| A3 | El temor a represalias no es la barrera dominante | Reducir la fricción no cambia nada porque el problema es otro |
| A4 | Más reportes se traducen en más peligros corregidos | El sistema genera ruido en lugar de gestión |
| A5 | El supervisor tiene capacidad de atender el volumen adicional | Los hallazgos se acumulan y el MTTR empeora |

**Knowledge gaps (lo que no sabemos y necesitamos saber)**

| ID | Vacío de conocimiento |
|---|---|
| K1 | Cuántas veces reporta hoy un operario, en promedio, con el proceso en papel |
| K2 | Cuánto tiempo transcurre hoy entre la detección y la corrección de un peligro |
| K3 | Qué proporción de peligros detectados nunca llega a reportarse, y por qué |
| K4 | Si la foto obligatoria acelera o frena el reporte |
| K5 | Cuál es la capacidad real de cierre del equipo de SST por semana |

**Ideas (soluciones candidatas)**

| ID | Idea |
|---|---|
| I1 | Formulario tipo asistente de tres pasos con foto |
| I2 | Reporte anónimo opcional para eliminar el temor a represalias |
| I3 | Notificación al operario cuando su hallazgo se cierra |
| I4 | Reporte por voz para quien trabaja con guantes |
| I5 | Ranking de áreas por hallazgos cerrados, como incentivo colectivo |

**Claims (afirmaciones que el equipo sostiene y que deberían verificarse)**

| ID | Afirmación |
|---|---|
| C1 | "Un formulario de tres pasos duplicará la frecuencia de reporte" |
| C2 | "Sin operación offline, el sistema no sirve en obra ni en mina" |
| C3 | "La evidencia exportable es el argumento que cierra la venta" |

### 8.1.3. Experiment-Ready Questions

Una pregunta está lista para experimentar cuando es específica, medible y su respuesta cambia
una decisión.

| ID | Pregunta | ¿Qué decisión cambia? |
|---|---|---|
| Q1 | ¿Un formulario de tres pasos aumenta el número de reportes por usuario frente a uno de diez campos? | Si no, se simplifica el producto eliminando la variante y se invierte en otra barrera |
| Q2 | ¿Qué proporción de reportes se origina sin conexión? | Determina si la inversión en la cola local y la sincronización se justifica |
| Q3 | ¿La foto obligatoria reduce la tasa de finalización del reporte? | Decide si la foto se mantiene obligatoria u opcional |
| Q4 | ¿El aumento de reportes se traduce en más hallazgos cerrados o solo en más cola? | Decide si hay que trabajar sobre la capacidad de cierre antes de escalar la captura |
| Q5 | ¿La posibilidad de reportar de forma anónima aumenta los reportes de actos inseguros de terceros? | Decide si se implementa el reporte anónimo |
| Q6 | ¿Qué proporción de operarios acepta usar su celular personal para reportar? (A2) | Decide si la app propia es el canal principal o si se priorizan equipos compartidos y el reporte web |
| Q7 | ¿Cuánto tiempo pasa hoy entre la detección y la corrección de un peligro con el proceso en papel? (K2) | Fija la línea base de MTTR contra la que se compara el producto |
| Q8 | ¿El reporte por voz aumenta los reportes de quienes trabajan con guantes o con las manos ocupadas? (I4) | Decide si se invierte en captura por voz |
| Q9 | ¿Un ranking de áreas por hallazgos cerrados mejora la tasa de cierre sin desalentar el reporte? (I5) | Decide si se implementa el incentivo colectivo o se descarta por su riesgo social (matriz ética) |
| Q10 | ¿La evidencia exportable para SUNAFIL es el argumento que decide la compra? (C3) | Orienta el mensaje comercial y la prioridad de las funciones de exportación |

### 8.1.4. Question Backlog

El backlog combina tres tipos de incógnitas: **deseo o problema del usuario** (UX / Usuario: ¿el
operario realmente tiene la barrera o quiere la solución?), **valor para el negocio** (Negocio) y
**viabilidad técnica** (Técnico, asignadas al Tech Lead). Todas se responden **antes de invertir en
desarrollo** con la técnica más rápida y económica que las contesta: el experimento A/B sobre la
variante ya construida, la medición descriptiva sobre los datos del piloto, la revisión de los
registros en papel, el estudio de adopción o la demostración guiada.

La prioridad combina la incertidumbre con el costo de equivocarse (Alta/Alto = 3, Media/Medio = 2,
Baja/Bajo = 1, y el puntaje es su producto): **Alta** corresponde a un puntaje de 9, **Media** a 6 y
**Baja** a 4 o menos. Los responsables se indican por el rol que asume el equipo en cada
experimento.

| Prioridad | ID | Pregunta / Incógnita | Categoría | Historia relacionada | Responsable | Método / Fuente | Estado | Respuesta / Decisión |
|---|---|---|---|---|---|---|---|---|
| Alta (9) | Q1 | ¿Un formulario de tres pasos aumenta el número de reportes por usuario frente a uno de diez campos? | UX / Usuario | US06 Reporte rápido desde el celular · US38 Asignación de variante | Product Owner | Experimento A/B (EXP-01) | Ejecutado con datos de demostración | No concluyente (8.4.1): se repite con el piloto real |
| Alta (9) | Q4 | ¿El aumento de reportes se traduce en más hallazgos cerrados o solo en más cola? | Negocio | US16 Cierre con acción correctiva · US35 Indicador MTTR | Product Owner | Estudio observacional de serie temporal (EXP-02) | Pendiente | - |
| Media (6) | Q2 | ¿Qué proporción de reportes se origina sin conexión? | Técnico | US07 Reporte sin conexión · US08 Sincronización sin duplicados | Tech Lead | Medición descriptiva sobre el piloto (EXP-03) | Pendiente | - |
| Media (6) | Q6 | ¿Qué proporción de operarios acepta usar su celular personal para reportar? | UX / Usuario | US01 Registro de trabajador · US06 Reporte rápido desde el celular | Product Owner | Estudio de adopción (EXP-04) | Pendiente | - |
| Media (6) | Q10 | ¿La evidencia exportable para SUNAFIL es el argumento que decide la compra? | Negocio | US37 Exportación de evidencia · US62 Exportar cada registro obligatorio | Product Owner | Demostración guiada con elección forzada (EXP-05) | Pendiente | - |
| Baja (4) | Q3 | ¿La foto obligatoria reduce la tasa de finalización del reporte? | UX / Usuario | US09 Evidencia fotográfica | UX Designer | Experimento A/B (EXP-06) | Pendiente: siguiente experimento (8.4.2) | - |
| Baja (4) | Q7 | ¿Cuánto tiempo pasa hoy entre la detección y la corrección de un peligro con el proceso en papel? | Negocio | US35 Indicador MTTR | Data Analyst | Revisión retrospectiva de registros en papel (EXP-07) | Pendiente | - |
| Baja (4) | Q9 | ¿Un ranking de áreas por hallazgos cerrados mejora la tasa de cierre sin desalentar el reporte? | Negocio | Sin historia todavía (idea I5) | Product Owner | Diseño antes y después con áreas de control (EXP-08) | En espera | - |
| Baja (3) | Q5 | ¿La posibilidad de reportar de forma anónima aumenta los reportes de actos inseguros de terceros? | UX / Usuario | US116 Reporte anónimo de actos inseguros | UX Designer | Experimento A/B (EXP-09) | Pendiente | - |
| Baja (3) | Q8 | ¿El reporte por voz aumenta los reportes de quienes trabajan con guantes o con las manos ocupadas? | UX / Usuario | US117 Reporte por voz | UX Designer | Experimento A/B (EXP-10) | Pendiente | - |

La pregunta Q1 encabeza el backlog y es la que se somete a experimento en este ciclo.

### 8.1.5. Experiment Cards

Para cada pregunta del Question Backlog (8.1.4) se elaboró su Experiment Card, que documenta la
pregunta (Question), por qué es importante (Why), el supuesto y lo que creemos (Assumption /
Belief), qué se va a construir o aplicar para validar (What), cómo se diseñará el experimento
(Design: técnica, muestra, duración, desarrollo, criterio de éxito y riesgo), la hipótesis
(Hypothesis), las métricas y las metas. Las tarjetas siguen el orden de prioridad del backlog.
Las preguntas descriptivas (Q2 y Q7) también tienen tarjeta, pero sin hipótesis: se responden
midiendo. Cuando la tarjeta no fija la muestra, esta se calcula como en 8.2.5 antes de ejecutarla.

| Tarjeta | Pregunta | Método | Métrica | Estado |
|---|---|---|---|---|
| EXP-01 | Q1 · Fricción del formulario | Experimento controlado A/B con asignación determinística por usuario | M01 reportes por usuario (principal) y M02 MTTR (control) | Ejecutado con datos de demostración: no concluyente (8.4.1). Pendiente el piloto real |
| EXP-02 | Q4 · Captura frente a capacidad de cierre | Estudio observacional de serie temporal: volumen semanal de reportes frente a MTTR y tasa de cierre | M02 MTTR semanal y M04 tasa de cierre | Planificado para el siguiente ciclo |
| EXP-03 | Q2 · Peso real del uso sin conexión | Medición descriptiva sobre los reportes del piloto | M06 proporción de reportes sin conexión (`synced_offline`) | Planificado: se ejecuta junto con el piloto real de EXP-01 |
| EXP-04 | Q6 · Disposición a usar el celular personal | Estudio de adopción con invitación abierta y medición de uso real | M08 tasa de adopción (operarios con al menos un reporte desde su celular / operarios invitados) | Planificado |
| EXP-05 | Q10 · Evidencia exportable como argumento de compra | Prueba de concepto con demostración guiada y elección forzada entre cuatro beneficios | M09 proporción de responsables que elige la evidencia exportable como motivo principal | Planificado |
| EXP-06 | Q3 · Foto obligatoria | Experimento controlado A/B con asignación determinística por usuario | M07 tasa de finalización (reportes enviados / reportes iniciados) y M05 cobertura de evidencia (control) | Siguiente experimento (8.4.2). Requiere instrumentar el evento `reporte_iniciado` y corregir el registro de fotos |
| EXP-07 | Q7 · Línea base del MTTR en papel | Revisión retrospectiva de los registros en papel de la empresa piloto | M02 MTTR en el proceso en papel | Planificado |
| EXP-08 | Q9 · Ranking de áreas por hallazgos cerrados | Diseño antes y después por área, con áreas de control sin ranking | M04 tasa de cierre (principal) y M01 reportes por usuario (control) | En espera: baja prioridad tras la re-priorización (8.4.2) |
| EXP-09 | Q5 · Reporte anónimo | Experimento controlado A/B con asignación determinística por usuario | M01 reportes por usuario, restringido a actos inseguros de terceros | Planificado |
| EXP-10 | Q8 · Reporte por voz | Experimento controlado A/B entre operarios que trabajan con guantes | M01 reportes por usuario y M07 tasa de finalización | Planificado |

**Experiment Card N° 1 — EXP-01 (Q1): Fricción del formulario**

| Campo | Contenido |
|---|---|
| **Question** | ¿Un formulario de tres pasos aumenta el número de reportes por usuario frente al formulario tradicional de diez o más campos? |
| **Why** | Es la creencia que sostiene la inversión más costosa del proyecto: el flujo de tres pasos con operación sin conexión. Si es falsa, el producto optimiza una barrera que no es la que frena el reporte. Si se confirma, el flujo rápido pasa a ser el único formulario del producto; si se refuta, se elimina la variante, se conserva el formulario simple por coherencia de diseño y la inversión se redirige hacia la barrera que las entrevistas señalen como dominante. |
| **Assumption** | Supuesto A1: la fricción del formulario es la principal barrera para reportar. Un formulario con diez o más campos obligatorios desalienta al operario que trabaja con las manos ocupadas y poco tiempo. |
| **Belief (Lo que creemos)** | Creemos que un formulario de tres pasos con foto duplicará la frecuencia de reporte (afirmación C1). |
| **What** | No se construye nada nuevo: se usa la variante que el producto ya implementa (US38, US39 y US40). El sistema asigna a cada operario el formulario `rapido` o el `largo`, graba la variante en cada reporte y el panel "Experimento A/B" calcula los resultados. |
| **Design** | **Técnica de validación:** Experimento controlado A/B con asignación determinística por usuario.<br>**Muestra:** 24 operarios de campo con cuenta activa, 12 por variante (8.2.5).<br>**Duración:** 14 días.<br>**Desarrollo:** Al iniciar sesión, cada operario recibe su variante por un hash estable y la conserva durante toda la ventana; el resto de la aplicación (acceso, lista, operación sin conexión, API) es idéntico para ambos grupos. Al cierre se comparan los reportes por usuario de los dos grupos, con el MTTR como métrica de control.<br>**Criterio de éxito:** El experimento será exitoso si hay una diferencia estadísticamente significativa (α = 0,05) a favor del grupo `rapido` y el MTTR no empeora más de 10 %. Se refuta si no hay diferencia significativa con la muestra requerida o si la diferencia favorece al formulario largo.<br>**Riesgo:** Que el piloto no alcance los 24 participantes y quede subpotenciado, que unos pocos usuarios muy activos dominen la media o que el efecto de novedad infle los primeros días. |
| **Hypothesis** | Si reemplazamos el formulario largo por uno de tres pasos con foto, entonces los operarios registrarán al menos el doble de reportes por usuario sin elevar el MTTR en más de 10 %. |
| **Métricas** | - M01 reportes por usuario (principal)<br>- *Lift* porcentual entre variantes<br>- M02 MTTR (control) |
| **Metas** | *Lift* de +100 % o más en M01 con α = 0,05, y MTTR del grupo rápido no mayor en más de 10 % al del grupo largo. |
| **Prioridad** | Alta |
| **Responsable** | Product Owner |

**Experiment Card N° 2 — EXP-02 (Q4): Captura frente a capacidad de cierre**

| Campo | Contenido |
|---|---|
| **Question** | ¿El aumento de reportes se traduce en hallazgos cerrados o solo en cola acumulada? |
| **Why** | Más reportes solo valen si se convierten en peligros corregidos. Si el equipo de SST no puede atender el volumen adicional, el éxito de la captura produce cola y el MTTR empeora. Si se confirma, se priorizan las funcionalidades de capacidad de respuesta (notificaciones, asignación automática, TB04) antes que nuevas funcionalidades de captura. |
| **Assumption** | Supuestos A4 y A5: más reportes se traducen en más peligros corregidos, y el supervisor tiene capacidad para atender el volumen adicional. |
| **Belief (Lo que creemos)** | Creemos que, sin cambios en el proceso de cierre, un aumento del volumen semanal de reportes eleva el MTTR y reduce la tasa de cierre. |
| **What** | No se construye nada: se observa la serie semanal que el sistema ya produce (reportes creados, MTTR de `metrics/mttr/` y hallazgos cerrados). |
| **Design** | **Técnica de validación:** Estudio observacional de serie temporal.<br>**Muestra:** Supervisores y operarios de una empresa piloto, con al menos 8 semanas de datos.<br>**Duración:** 8 semanas como mínimo.<br>**Desarrollo:** Cada semana se registra el volumen de reportes, el MTTR y la tasa de cierre, sin modificar el equipo de SST ni el procedimiento de cierre. Al final se correlaciona el volumen semanal con el MTTR semanal.<br>**Criterio de éxito:** El experimento será exitoso si la correlación de Spearman entre volumen y MTTR es positiva y significativa (α = 0,05) y la tasa de cierre cae en las semanas de mayor volumen. Se refuta si la correlación es nula o negativa: la capacidad de cierre absorbe el volumen adicional.<br>**Riesgo:** Que otros factores (feriados, paradas de planta, cambio de supervisor) muevan el MTTR al mismo tiempo que el volumen. Al ser un estudio observacional, una correlación no prueba causalidad. |
| **Hypothesis** | Si el volumen semanal de reportes aumenta sin cambios en el proceso de cierre, entonces el MTTR subirá y la tasa de cierre bajará. |
| **Métricas** | - M02 MTTR semanal<br>- M04 tasa de cierre<br>- Volumen semanal de reportes |
| **Metas** | Correlación de Spearman positiva y significativa (α = 0,05) sobre al menos 8 semanas. |
| **Prioridad** | Alta |
| **Responsable** | Product Owner |

**Experiment Card N° 3 — EXP-03 (Q2): Peso real del uso sin conexión**

| Campo | Contenido |
|---|---|
| **Question** | ¿Qué proporción de reportes se origina sin conexión? |
| **Why** | La cola local y la sincronización son la parte más costosa de mantener en la aplicación móvil. Saber cuántos reportes nacen sin señal decide si esa inversión se justifica: si la proporción supera el 20 %, la cola local y la sincronización se mantienen como prioridad; si es marginal, se simplifica su mantenimiento. |
| **Assumption** | Afirmación C2: sin operación offline, el sistema no sirve en obra ni en mina. |
| **Belief (Lo que creemos)** | Creemos que una parte relevante de los reportes, más del 20 %, se crea sin conexión. |
| **What** | No se construye nada: cada reporte ya guarda la marca `synced_offline` (US07 y US08). Se mide su proporción sobre los reportes del piloto. |
| **Design** | **Técnica de validación:** Medición descriptiva.<br>**Muestra:** Todos los reportes de los operarios del piloto de EXP-01, de ambas variantes.<br>**Duración:** Los mismos 14 días de EXP-01.<br>**Desarrollo:** Al cierre de la ventana se cuentan los reportes con `synced_offline` verdadero sobre el total y se calcula el intervalo de confianza al 95 % de la proporción.<br>**Criterio de éxito:** El experimento será exitoso si se obtiene la proporción con un intervalo al 95 % de amplitud menor a ±10 puntos. Si el intervalo es más ancho, se amplía la ventana.<br>**Riesgo:** Que la empresa piloto tenga mejor cobertura que una obra o una mina típica y la proporción quede subestimada. |
| **Hypothesis** | No aplica: es una pregunta descriptiva. Se estima la proporción con su intervalo de confianza. |
| **Métricas** | - M06 proporción de reportes sin conexión<br>- Amplitud del intervalo de confianza al 95 % |
| **Metas** | Proporción estimada con un intervalo de ±10 puntos o menos; umbral de decisión: 20 %. |
| **Prioridad** | Media |
| **Responsable** | Tech Lead |

**Experiment Card N° 4 — EXP-04 (Q6): Disposición a usar el celular personal**

| Campo | Contenido |
|---|---|
| **Question** | ¿Qué proporción de operarios acepta usar su celular personal para reportar? |
| **Why** | Todo el canal móvil supone que el operario usará su propio celular. Si no lo acepta, la aplicación queda vacía aunque funcione bien. Si se confirma, la aplicación propia sigue siendo el canal principal; si se refuta, se priorizan los equipos compartidos y el registro por el supervisor. |
| **Assumption** | Supuesto A2: el operario está dispuesto a usar su celular personal para tareas de la empresa. |
| **Belief (Lo que creemos)** | Creemos que al menos el 70 % de los operarios aceptará instalar la aplicación y reportar desde su celular. |
| **What** | Se invita a los operarios de la empresa piloto a instalar la aplicación en su celular personal, con una capacitación de cinco minutos. No se construye nada nuevo: se mide el uso real. |
| **Design** | **Técnica de validación:** Estudio de adopción con invitación abierta y medición de uso real.<br>**Muestra:** Todos los operarios de campo de la empresa piloto; el mínimo se fija con el cálculo de 8.2.5 antes de ejecutar.<br>**Duración:** 14 días.<br>**Desarrollo:** Todos reciben la misma invitación y la misma capacitación. Al cierre se cuenta cuántos registraron al menos un reporte desde su propio celular.<br>**Criterio de éxito:** El experimento será exitoso si el límite inferior del intervalo de Wilson al 95 % es igual o mayor a 70 %. Se refuta si el límite superior queda por debajo de 70 %; en otro caso, el resultado es no concluyente.<br>**Riesgo:** Que la empresa piloto presione a sus operarios para participar y la adopción no sea voluntaria, o que el costo de los datos móviles frene el uso fuera del piloto. |
| **Hypothesis** | Si invitamos a los operarios a usar su celular personal con una capacitación breve, entonces al menos el 70 % registrará un reporte desde él durante la ventana. |
| **Métricas** | - M08 tasa de adopción<br>- Reportes por operario que adoptó la aplicación |
| **Metas** | Tasa de adopción de al menos 70 % (límite inferior del intervalo de Wilson). |
| **Prioridad** | Media |
| **Responsable** | Product Owner |

**Experiment Card N° 5 — EXP-05 (Q10): Evidencia exportable como argumento de compra**

| Campo | Contenido |
|---|---|
| **Question** | ¿La evidencia exportable para SUNAFIL es el argumento que decide la compra? |
| **Why** | Orienta el mensaje comercial y la prioridad de las funciones de exportación. Si la evidencia no es lo que decide la compra, se estaría vendiendo con el argumento equivocado. Si se confirma, el mensaje comercial se centra en la evidencia y se priorizan las funciones de exportación; si no, se reorienta al beneficio elegido. |
| **Assumption** | Afirmación C3: la evidencia exportable es el argumento que cierra la venta. |
| **Belief (Lo que creemos)** | Creemos que más de la mitad de los responsables de SST elegirá la evidencia exportable como el motivo principal para contratar el producto. |
| **What** | Se presenta una demostración guiada del producto y al final se pide elegir un único motivo principal entre cuatro beneficios, uno por cada hipótesis Lean UX (1.2.2.3): reporte rápido en campo, operación sin conexión, trazabilidad del hallazgo y evidencia exportable. No se construye nada nuevo. |
| **Design** | **Técnica de validación:** Prueba de concepto con demostración guiada y elección forzada.<br>**Muestra:** Al menos 10 supervisores o jefes de SST.<br>**Duración:** 2 semanas.<br>**Desarrollo:** Se usa el mismo guion de demostración con todos y los cuatro beneficios se presentan en orden aleatorio, para que la posición no sesgue la elección.<br>**Criterio de éxito:** El experimento será exitoso si una prueba binomial unilateral (α = 0,05) indica que la proporción supera el 50 %. Se refuta si no la supera o si otro beneficio domina la elección.<br>**Riesgo:** Que el presentador enfatice sin querer la exportación, o que quien responde no sea quien decide la compra en su empresa. |
| **Hypothesis** | Si presentamos la evidencia exportable junto con otros tres beneficios, entonces más de la mitad de los responsables de SST la elegirá como motivo principal de compra. |
| **Métricas** | - M09 preferencia por la evidencia exportable<br>- Distribución de la elección entre los cuatro beneficios |
| **Metas** | M09 mayor a 50 % con al menos 10 responsables consultados. |
| **Prioridad** | Media |
| **Responsable** | Product Owner |

**Experiment Card N° 6 — EXP-06 (Q3): Foto obligatoria**

| Campo | Contenido |
|---|---|
| **Question** | ¿La foto obligatoria reduce la tasa de finalización del reporte? |
| **Why** | La foto es la evidencia más valiosa ante una fiscalización (M05), pero cada paso obligatorio añade fricción. Si la foto obligatoria reduce la finalización, pasa a opcional con recordatorio; si no, se mantiene obligatoria por su valor como evidencia. |
| **Assumption** | Vacío de conocimiento K4: no se sabe si la foto obligatoria acelera o frena el reporte. |
| **Belief (Lo que creemos)** | Creemos que exigir la foto hace que algunos operarios abandonen el reporte antes de enviarlo. |
| **What** | Se configura el formulario rápido en dos variantes, foto `obligatoria` y foto `opcional`, con la misma asignación determinística de EXP-01. Antes hay que instrumentar el evento `reporte_iniciado` (8.2.8) y corregir el registro de fotos observado en 8.4.1. |
| **Design** | **Técnica de validación:** Experimento controlado A/B con asignación determinística por usuario.<br>**Muestra:** Operarios de campo con cuenta activa; el tamaño se calcula como en 8.2.5 sobre la tasa de finalización.<br>**Duración:** 14 días.<br>**Desarrollo:** Se registran los reportes iniciados y enviados por variante, y la proporción de reportes con foto como métrica de control.<br>**Criterio de éxito:** El experimento será exitoso si hay una diferencia significativa de proporciones (α = 0,05, dos colas) en la tasa de finalización. Se refuta si no hay diferencia con la muestra requerida.<br>**Riesgo:** Que el defecto en el registro de fotos (8.4.1) contamine la métrica de control, o que fallas de cámara en algunos equipos se confundan con abandono. |
| **Hypothesis** | Si exigimos la foto para enviar el reporte, entonces la tasa de finalización será menor que con la foto opcional. |
| **Métricas** | - M07 tasa de finalización del reporte<br>- M05 cobertura de evidencia (control) |
| **Metas** | Detectar la diferencia en M07 con α = 0,05; M05 se reporta como métrica de control. |
| **Prioridad** | Baja en 8.1.4; sube a Media en la re-priorización (8.4.2) |
| **Responsable** | UX Designer |

**Experiment Card N° 7 — EXP-07 (Q7): Línea base del MTTR en papel**

| Campo | Contenido |
|---|---|
| **Question** | ¿Cuánto tiempo pasa hoy entre la detección y la corrección de un peligro con el proceso en papel? |
| **Why** | Sin línea base, el MTTR que mide el producto no puede compararse con el proceso actual y la hipótesis Lean UX H3 no se puede contrastar. Esta tarjeta fija la línea base contra la que se compara el MTTR del producto. |
| **Assumption** | Vacío de conocimiento K2: no se sabe cuánto tiempo transcurre hoy entre la detección y la corrección de un peligro. |
| **Belief (Lo que creemos)** | Creemos que con el proceso en papel un peligro tarda más en corregirse que con el producto. |
| **What** | Se revisan los registros de hallazgos en papel de la empresa piloto. No se construye nada. |
| **Design** | **Técnica de validación:** Revisión retrospectiva de registros.<br>**Muestra:** Registros de hallazgos de los últimos 3 meses de la empresa piloto, solo los que tengan fecha de detección y de cierre legibles.<br>**Duración:** 1 semana de revisión.<br>**Desarrollo:** Se transcriben ambas fechas de cada registro, se calcula el tiempo de corrección y se reporta la mediana con su intervalo de confianza al 95 %.<br>**Criterio de éxito:** El experimento será exitoso si se obtiene la mediana del MTTR en papel con su intervalo al 95 %. Si los registros no tienen fechas, la línea base se declara no disponible.<br>**Riesgo:** Que los registros estén incompletos o se hayan llenado después del cierre, lo que subestimaría el tiempo real. |
| **Hypothesis** | No aplica: es una pregunta descriptiva. Se estima la mediana con su intervalo de confianza. |
| **Métricas** | - M02 MTTR en el proceso en papel (mediana)<br>- Intervalo de confianza al 95 % |
| **Metas** | Mediana del MTTR en papel con su intervalo al 95 %. |
| **Prioridad** | Baja en 8.1.4; sube a Media en la re-priorización (8.4.2) |
| **Responsable** | Data Analyst |

**Experiment Card N° 8 — EXP-08 (Q9): Ranking de áreas por hallazgos cerrados**

| Campo | Contenido |
|---|---|
| **Question** | ¿Un ranking de áreas por hallazgos cerrados mejora la tasa de cierre sin desalentar el reporte? |
| **Why** | Un incentivo colectivo podría acelerar el cierre, pero también puede llevar a que las áreas dejen de reportar para no quedar mal. Si se confirma sin caída del reporte, se adopta el ranking por área; si el reporte cae, se descarta por su riesgo social (matriz ética). |
| **Assumption** | Idea I5: un ranking de áreas por hallazgos cerrados funciona como incentivo colectivo. |
| **Belief (Lo que creemos)** | Creemos que publicar un ranking de áreas aumentará la tasa de cierre sin desalentar el reporte. |
| **What** | Se publica en el tablero un ranking de áreas por hallazgos cerrados solo para algunas áreas; las demás quedan como control. El ranking es por área, nunca por persona (matriz ética). |
| **Design** | **Técnica de validación:** Diseño antes y después por área, con áreas de control sin ranking.<br>**Muestra:** Áreas de la empresa piloto, divididas entre áreas con ranking y áreas de control.<br>**Duración:** 4 semanas antes y 4 semanas después.<br>**Desarrollo:** Se mide la tasa de cierre y los reportes por usuario de cada área antes y después de publicar el ranking, y se compara el cambio de las áreas con ranking con el de las áreas de control.<br>**Criterio de éxito:** El experimento será exitoso si la tasa de cierre aumenta significativamente (α = 0,05) en las áreas con ranking frente a las de control y M01 no cae más de 10 %. Se refuta si la tasa de cierre no aumenta o si el reporte cae más de 10 %.<br>**Riesgo:** Que las áreas dejen de reportar para mejorar su posición, o que las áreas con y sin ranking comparen resultados entre sí. |
| **Hypothesis** | Si publicamos un ranking de áreas por hallazgos cerrados, entonces la tasa de cierre aumentará sin que la frecuencia de reporte caiga más de 10 %. |
| **Métricas** | - M04 tasa de cierre (principal)<br>- M01 reportes por usuario (control) |
| **Metas** | Aumento significativo de M04 frente a las áreas de control y caída de M01 no mayor a 10 %. |
| **Prioridad** | Baja (baja todavía más en la re-priorización, 8.4.2) |
| **Responsable** | Product Owner |

**Experiment Card N° 9 — EXP-09 (Q5): Reporte anónimo**

| Campo | Contenido |
|---|---|
| **Question** | ¿La posibilidad de reportar de forma anónima aumenta los reportes de actos inseguros de terceros? |
| **Why** | Si el temor a represalias impide reportar los actos inseguros de los compañeros, reducir la fricción del formulario no basta. Si se confirma, el reporte anónimo opcional (US116) se mantiene visible para todos y se destaca en la capacitación; si no, el temor a represalias se aborda por otra vía. |
| **Assumption** | Supuesto A3: el temor a represalias no es la barrera dominante. Esta tarjeta pone a prueba su contrario. |
| **Belief (Lo que creemos)** | Creemos que la opción de reportar sin identificarse aumentará los reportes de actos inseguros de terceros. |
| **What** | La opción de reporte anónimo ya existe en el producto (US116, campo `is_anonymous` del reporte). Para el experimento no se construye nada nuevo: la opción se habilita para un grupo de operarios y se oculta para el otro, con la misma asignación determinística de EXP-01. |
| **Design** | **Técnica de validación:** Experimento controlado A/B con asignación determinística por usuario.<br>**Muestra:** Operarios de campo con cuenta activa; el tamaño se calcula como en 8.2.5.<br>**Duración:** 14 días.<br>**Desarrollo:** Se cuentan los reportes de actos inseguros de terceros por usuario en cada grupo; el resto del formulario y de la aplicación es idéntico.<br>**Criterio de éxito:** El experimento será exitoso si hay una diferencia significativa (U de Mann-Whitney, α = 0,05, dos colas) a favor del grupo con anonimato. Se refuta si no hay diferencia con la muestra requerida.<br>**Riesgo:** Que el anonimato genere reportes malintencionados o imposibles de investigar, y el tratamiento de datos personales que analiza la matriz ética. |
| **Hypothesis** | Si ofrecemos la opción de reportar de forma anónima, entonces aumentarán los reportes de actos inseguros de terceros por usuario. |
| **Métricas** | - M01 reportes por usuario, restringido a actos inseguros de terceros |
| **Metas** | Diferencia significativa a favor del grupo con anonimato (α = 0,05). |
| **Prioridad** | Baja |
| **Responsable** | UX Designer |

**Experiment Card N° 10 — EXP-10 (Q8): Reporte por voz**

| Campo | Contenido |
|---|---|
| **Question** | ¿El reporte por voz aumenta los reportes de quienes trabajan con guantes o con las manos ocupadas? |
| **Why** | Quien trabaja con guantes no puede escribir con comodidad en la pantalla; dictar el reporte podría quitar esa barrera. Si se confirma, se invierte en la captura por voz (idea I4); si no, se descarta. |
| **Assumption** | Idea I4: el reporte por voz facilita el reporte a quien trabaja con guantes. |
| **Belief (Lo que creemos)** | Creemos que los operarios con guantes reportarán más cuando puedan dictar su reporte. |
| **What** | Se construye la historia US117 (dictado de la descripción en Android), planificada pero todavía no implementada, y se habilita solo para un grupo de operarios que trabajan con guantes. Solo cambia el canal de captura. |
| **Design** | **Técnica de validación:** Experimento controlado A/B entre operarios que trabajan con guantes.<br>**Muestra:** Operarios de campo que trabajan con guantes; el tamaño se calcula como en 8.2.5.<br>**Duración:** 14 días.<br>**Desarrollo:** Se comparan los reportes por usuario y la tasa de finalización entre el grupo con voz y el grupo sin voz.<br>**Criterio de éxito:** El experimento será exitoso si hay una diferencia significativa (U de Mann-Whitney, α = 0,05, dos colas) a favor del grupo con voz. Se refuta si no hay diferencia con la muestra requerida.<br>**Riesgo:** Que el ruido de la obra o de la planta degrade el reconocimiento de voz y la función se abandone por mala calidad, no por falta de interés. |
| **Hypothesis** | Si los operarios con guantes pueden dictar su reporte, entonces registrarán más reportes por usuario que quienes solo pueden escribirlo. |
| **Métricas** | - M01 reportes por usuario<br>- M07 tasa de finalización (secundaria) |
| **Metas** | Diferencia significativa en M01 a favor del grupo con voz (α = 0,05). |
| **Prioridad** | Baja |
| **Responsable** | UX Designer |

## 8.2. Experiment Design

El diseño traduce la pregunta priorizada en hipótesis contrastables, define qué se mide y bajo
qué condiciones, calcula el tamaño de muestra necesario y fija el plan de seguimiento en las
aplicaciones web y móvil.

### 8.2.1. Hypotheses

A partir de las Experiment Cards de 8.1.5 se diseñó cada experimento. En esta fase cada pregunta
se transforma en un **Hypothesis Statement** siguiendo el **Feature Hypothesis Statement
Template**:

> *"Creemos que [implementar este feature] para [estos usuarios] logrará [este resultado]. Sabremos
> que esto es cierto cuando veamos [esta métrica / este cambio medible]."*

Para cada hipótesis se redacta la **Null Hypothesis (H0)**, que es su reflejo (el resultado
esperado **no** se produce), y la **Alternative Hypothesis (H1)**, que afirma que sí se produce el
cambio medible. Todas son **falseables**, **comprobables**, **medibles** (tienen métrica y umbral)
y **describen una diferencia o cambio**. Cada hipótesis de trabajo (HW01 a HW09) está vinculada a
su Experiment Card y a una métrica del catálogo de 8.2.2. Las preguntas descriptivas del Question
Backlog (Q2 y Q7) no llevan hipótesis: se responden midiendo, no contrastando. **Los valores
objetivo son metas de validación, no resultados alcanzados.**

**Notación.** En esta sección, H1 designa siempre la hipótesis alternativa. Las hipótesis del
proceso Lean UX de la sección 1.2.2.3 se citan como *Lean UX H1* a *Lean UX H4*.

**Diseño de los experimentos.** La prueba estadística depende del tipo de comparación: cuando se
comparan conteos entre dos grupos se usa la prueba t de Welch, o la U de Mann-Whitney si los
conteos son muy asimétricos; cuando se comparan proporciones entre dos grupos se usa la diferencia
de proporciones, o la prueba exacta de Fisher si hay pocos casos; cuando se compara una proporción
contra un umbral se usa el intervalo de Wilson o la prueba binomial; y cuando se estudia una
asociación en el tiempo se usa la correlación de Spearman. En todos los casos α = 0,05: si el
p-valor es menor que 0,05, o el intervalo excluye el valor que afirma H0, se rechaza H0 y se acepta
H1. Con una muestra menor a la calculada en 8.2.5, un resultado no significativo es **no
concluyente**, no una refutación.

| Hipótesis | Tarjeta | Pregunta | Métrica | Prueba | Relación con Lean UX |
|---|---|---|---|---|---|
| HW01 / H0-01 | EXP-01 | Q1 | M01 | t de Welch, dos colas | Lean UX H1 |
| HW02 / H0-02 | EXP-01 | Q1 | M02 | No inferioridad, unilateral | Lean UX H3 |
| HW03 / H0-03 | EXP-02 | Q4 | M02, M04 | Spearman, unilateral | Lean UX H3 |
| HW04 / H0-04 | EXP-04 | Q6 | M08 | Intervalo de Wilson | Lean UX H1 |
| HW05 / H0-05 | EXP-05 | Q10 | M09 | Binomial, unilateral | Lean UX H4 |
| HW06 / H0-06 | EXP-06 | Q3 | M07 | Diferencia de proporciones, dos colas | Lean UX H1 |
| HW07 / H0-07 | EXP-08 | Q9 | M04, M01 | Antes y después con control, unilateral | Lean UX H3 |
| HW08 / H0-08 | EXP-09 | Q5 | M01 | U de Mann-Whitney, dos colas | Lean UX H1 |
| HW09 / H0-09 | EXP-10 | Q8 | M01, M07 | U de Mann-Whitney, dos colas | Lean UX H1 |

**Hipótesis HW01 (Q1 · EXP-01) — Fricción del formulario: frecuencia de reporte**

| Campo | Contenido |
|---|---|
| **Question** | ¿Un formulario de tres pasos aumenta el número de reportes por usuario frente al formulario tradicional de diez o más campos? |
| **Hypothesis Statement** | Creemos que implementar el **formulario de reporte de tres pasos con foto** para **operarios de campo** logrará **aumentar la frecuencia de reporte**. Sabremos que esto es cierto cuando veamos que el grupo con formulario rápido registra **al menos el doble de reportes por usuario** que el grupo con formulario largo durante los 14 días. |
| **Null Hypothesis (H0-01)** | Creemos que implementar el formulario de tres pasos con foto para operarios de campo **no** logrará cambiar la frecuencia de reporte. Sabremos que esto es cierto cuando veamos que la media de reportes por usuario es **igual** en ambas variantes. |
| **Alternative Hypothesis (H1)** | La media de reportes por usuario del grupo con formulario rápido es **distinta** de la del grupo con formulario largo. HW01 se apoya si, además, la diferencia es a favor del rápido con un *lift* de **+100 % o más**. |
| **Expresión estadística** | H0: μ(rápido) − μ(largo) = 0  H1: μ(rápido) − μ(largo) ≠ 0 (prueba t de Welch a dos colas). Se rechaza H0 si el intervalo de confianza al 95 % de la diferencia excluye el cero. El *lift* de +100 % opera como umbral práctico: si el intervalo es positivo pero el *lift* es menor, solo se apoya un efecto menor al esperado. |
| **Variable independiente** | Variante del formulario de reporte: `rapido` o `largo`. |
| **Variable dependiente (métrica)** | M01 reportes por usuario durante la ventana. |
| **Diseño** | Experimento controlado A/B con asignación determinística por usuario, 24 operarios (12 / 12), 14 días. Prueba t de Welch a dos colas con α = 0,05. Con menos de 12 usuarios por grupo (8.2.5), un resultado no significativo es no concluyente. |

**Por qué HW01 se contrasta a dos colas.** Aunque la hipótesis de negocio es direccional, un
formulario más corto podría producir reportes de menor calidad y desalentar su uso al
percibirse como poco serio. Cerrar esa posibilidad por anticipado sería diseñar el experimento
para confirmar lo que ya se cree.

**Hipótesis HW02 (Q1 · EXP-01) — Fricción del formulario: tiempo de cierre**

| Campo | Contenido |
|---|---|
| **Question** | ¿El formulario de tres pasos aumenta los reportes sin empeorar el tiempo de cierre de los hallazgos? |
| **Hypothesis Statement** | Creemos que implementar el **formulario de reporte de tres pasos** para **operarios de campo** logrará aumentar los reportes **sin empeorar el tiempo de cierre**. Sabremos que esto es cierto cuando veamos que el MTTR del grupo rápido **no supera en más de 10 %** al del grupo largo. |
| **Null Hypothesis (H0-02)** | Creemos que implementar el formulario de tres pasos para operarios de campo **empeorará** el tiempo de cierre. Sabremos que esto es cierto cuando veamos que el MTTR del grupo rápido **supera en más de 10 %** al del grupo largo. |
| **Alternative Hypothesis (H1)** | El MTTR del grupo rápido supera al del grupo largo en **menos del 10 %**: el formulario rápido no es inferior en tiempo de cierre. |
| **Expresión estadística** | H0: μ_MTTR(rápido) − μ_MTTR(largo) ≥ 0,10 · μ_MTTR(largo)  H1: μ_MTTR(rápido) − μ_MTTR(largo) < 0,10 · μ_MTTR(largo) (prueba de no inferioridad unilateral). Se rechaza H0 si el límite superior del intervalo al 95 % de la diferencia es menor que el margen del 10 %. Si el intervalo cruza el margen, el resultado es no concluyente y el MTTR se mantiene como métrica de control. |
| **Variable independiente** | Variante del formulario de reporte: `rapido` o `largo`. |
| **Variable dependiente (métrica)** | M02 MTTR de los hallazgos cerrados de cada grupo. |
| **Diseño** | Mismo experimento A/B que HW01 (EXP-01), con la misma muestra y la misma ventana de 14 días. Prueba de no inferioridad unilateral con α = 0,05. |

**Hipótesis HW03 (Q4 · EXP-02) — Captura frente a capacidad de cierre**

| Campo | Contenido |
|---|---|
| **Question** | ¿El aumento de reportes se traduce en hallazgos cerrados o solo en cola acumulada? |
| **Hypothesis Statement** | Creemos que un **aumento del volumen semanal de reportes**, sin cambios en el proceso de cierre del **equipo de SST**, logrará **elevar el MTTR y reducir la tasa de cierre**. Sabremos que esto es cierto cuando veamos una **correlación positiva y significativa** entre el volumen semanal y el MTTR semanal, con caída de la tasa de cierre en las semanas de mayor volumen. |
| **Null Hypothesis (H0-03)** | Creemos que un aumento del volumen semanal de reportes, sin cambios en el proceso de cierre del equipo de SST, **no** afectará el MTTR. Sabremos que esto es cierto cuando veamos que la correlación entre el volumen semanal y el MTTR semanal es **nula o negativa**. |
| **Alternative Hypothesis (H1)** | La correlación entre el volumen semanal de reportes y el MTTR semanal es **positiva**. |
| **Expresión estadística** | H0: ρs ≤ 0  H1: ρs > 0, donde ρs = correlación de Spearman entre volumen semanal y MTTR semanal (unilateral). La caída de la tasa de cierre (M04) en las semanas de mayor volumen es una condición complementaria para apoyar HW03. |
| **Variable independiente** | Volumen semanal de reportes (se observa, no se manipula). |
| **Variable dependiente (métrica)** | M02 MTTR semanal; M04 tasa de cierre como métrica complementaria. |
| **Diseño** | Estudio observacional de serie temporal en una empresa piloto, al menos 8 semanas. Correlación de Spearman unilateral con α = 0,05. Con menos semanas se reporta solo la serie descriptiva. |

**Hipótesis HW04 (Q6 · EXP-04) — Disposición a usar el celular personal**

| Campo | Contenido |
|---|---|
| **Question** | ¿Qué proporción de operarios acepta usar su celular personal para reportar? |
| **Hypothesis Statement** | Creemos que implementar la **aplicación de reporte en el celular personal** para **operarios de campo** logrará **una adopción amplia del canal móvil**. Sabremos que esto es cierto cuando veamos que **al menos el 70 %** de los operarios invitados registra un reporte desde su propio celular durante la ventana. |
| **Null Hypothesis (H0-04)** | Creemos que implementar la aplicación de reporte en el celular personal para operarios de campo **no** logrará una adopción amplia del canal móvil. Sabremos que esto es cierto cuando veamos que **menos del 70 %** de los operarios invitados registra un reporte desde su celular. |
| **Alternative Hypothesis (H1)** | La tasa de adopción es **mayor o igual al 70 %**. |
| **Expresión estadística** | H0: p < 0,70  H1: p ≥ 0,70, donde p = proporción de operarios invitados con al menos un reporte desde su celular. Se decide con el intervalo de Wilson al 95 %: se apoya H1 si el límite inferior es igual o mayor a 0,70, se mantiene H0 si el límite superior es menor a 0,70 y, en otro caso, el resultado es no concluyente. |
| **Variable independiente** | Invitación a instalar la aplicación en el celular personal, con la misma capacitación para todos. |
| **Variable dependiente (métrica)** | M08 tasa de adopción. |
| **Diseño** | Estudio de adopción con invitación abierta a los operarios de la empresa piloto, 14 días. Intervalo de Wilson al 95 % (α = 0,05). |

**Hipótesis HW05 (Q10 · EXP-05) — Evidencia exportable como argumento de compra**

| Campo | Contenido |
|---|---|
| **Question** | ¿La evidencia exportable para SUNAFIL es el argumento que decide la compra? |
| **Hypothesis Statement** | Creemos que ofrecer la **exportación de evidencia para SUNAFIL** a **responsables de SST** logrará que sea **el motivo principal para contratar el producto**. Sabremos que esto es cierto cuando veamos que **más de la mitad** de los responsables la elige como motivo principal entre cuatro beneficios. |
| **Null Hypothesis (H0-05)** | Creemos que ofrecer la exportación de evidencia para SUNAFIL a responsables de SST **no** logrará que sea el motivo principal para contratar el producto. Sabremos que esto es cierto cuando veamos que la proporción que la elige es **igual o menor al 50 %**. |
| **Alternative Hypothesis (H1)** | La proporción de responsables de SST que elige la evidencia exportable como motivo principal es **mayor al 50 %**. |
| **Expresión estadística** | H0: p ≤ 0,50  H1: p > 0,50, donde p = proporción de responsables que elige la evidencia exportable (prueba binomial unilateral). |
| **Variable independiente** | No se manipula: se compara la preferencia entre cuatro beneficios presentados en orden aleatorio. |
| **Variable dependiente (métrica)** | M09 preferencia por la evidencia exportable. |
| **Diseño** | Demostración guiada con elección forzada a al menos 10 supervisores o jefes de SST, 2 semanas. Prueba binomial unilateral con α = 0,05; con menos de 10 responsables solo se reporta la proporción descriptiva. |

**Hipótesis HW06 (Q3 · EXP-06) — Foto obligatoria**

| Campo | Contenido |
|---|---|
| **Question** | ¿La foto obligatoria reduce la tasa de finalización del reporte? |
| **Hypothesis Statement** | Creemos que **exigir la foto** en el formulario rápido para **operarios de campo** logrará **reducir la tasa de finalización del reporte**. Sabremos que esto es cierto cuando veamos que la tasa de finalización con foto obligatoria es **significativamente menor** que con foto opcional. |
| **Null Hypothesis (H0-06)** | Creemos que exigir la foto en el formulario rápido para operarios de campo **no** cambiará la tasa de finalización del reporte. Sabremos que esto es cierto cuando veamos que la tasa de finalización es **igual** con foto obligatoria y con foto opcional. |
| **Alternative Hypothesis (H1)** | La tasa de finalización con foto obligatoria es **distinta** de la tasa con foto opcional. HW06 se apoya si la diferencia es **negativa** para la foto obligatoria. |
| **Expresión estadística** | H0: p(obligatoria) − p(opcional) = 0  H1: p(obligatoria) − p(opcional) ≠ 0, donde p = reportes enviados / reportes iniciados (diferencia de proporciones a dos colas; prueba exacta de Fisher si algún grupo tiene menos de 5 casos en una categoría). |
| **Variable independiente** | Foto `obligatoria` u `opcional` en el formulario rápido. |
| **Variable dependiente (métrica)** | M07 tasa de finalización del reporte; M05 cobertura de evidencia como métrica de control. |
| **Diseño** | Experimento controlado A/B con asignación determinística por usuario, 14 días, con el tamaño de muestra calculado como en 8.2.5. Diferencia de proporciones a dos colas con α = 0,05. |

**Hipótesis HW07 (Q9 · EXP-08) — Ranking de áreas por hallazgos cerrados**

| Campo | Contenido |
|---|---|
| **Question** | ¿Un ranking de áreas por hallazgos cerrados mejora la tasa de cierre sin desalentar el reporte? |
| **Hypothesis Statement** | Creemos que publicar un **ranking de áreas por hallazgos cerrados** para **los supervisores y operarios de cada área** logrará **aumentar la tasa de cierre**. Sabremos que esto es cierto cuando veamos que la tasa de cierre de las áreas con ranking **aumenta significativamente más** que la de las áreas de control y que la frecuencia de reporte **no cae más de 10 %**. |
| **Null Hypothesis (H0-07)** | Creemos que publicar un ranking de áreas por hallazgos cerrados **no** logrará aumentar la tasa de cierre. Sabremos que esto es cierto cuando veamos que la tasa de cierre de las áreas con ranking aumenta **igual o menos** que la de las áreas de control. |
| **Alternative Hypothesis (H1)** | El aumento de la tasa de cierre de las áreas con ranking es **mayor** que el de las áreas de control. |
| **Expresión estadística** | H0: Δ(ranking) − Δ(control) ≤ 0  H1: Δ(ranking) − Δ(control) > 0, donde Δ = tasa de cierre después − tasa de cierre antes (unilateral). Condición de descarte: si M01 cae más de 10 % en las áreas con ranking, HW07 se descarta aunque se rechace H0. |
| **Variable independiente** | Publicación del ranking en el tablero (sí / no, por área). |
| **Variable dependiente (métrica)** | M04 tasa de cierre; M01 reportes por usuario como métrica de control. |
| **Diseño** | Diseño antes y después con áreas de control, 4 semanas antes y 4 después. Comparación unilateral con α = 0,05. |

**Hipótesis HW08 (Q5 · EXP-09) — Reporte anónimo**

| Campo | Contenido |
|---|---|
| **Question** | ¿La posibilidad de reportar de forma anónima aumenta los reportes de actos inseguros de terceros? |
| **Hypothesis Statement** | Creemos que ofrecer el **reporte anónimo opcional** a **operarios de campo** logrará **aumentar los reportes de actos inseguros de terceros**. Sabremos que esto es cierto cuando veamos que el grupo con anonimato registra **significativamente más** reportes de ese tipo por usuario que el grupo sin anonimato. |
| **Null Hypothesis (H0-08)** | Creemos que ofrecer el reporte anónimo opcional a operarios de campo **no** logrará aumentar los reportes de actos inseguros de terceros. Sabremos que esto es cierto cuando veamos que los reportes de ese tipo por usuario son **iguales** en ambos grupos. |
| **Alternative Hypothesis (H1)** | Los reportes de actos inseguros de terceros por usuario **difieren** entre el grupo con anonimato y el grupo sin anonimato. HW08 se apoya si la diferencia favorece al grupo con anonimato. |
| **Expresión estadística** | H0: las distribuciones de reportes por usuario son iguales en ambos grupos  H1: las distribuciones difieren (U de Mann-Whitney a dos colas, elegida por la asimetría esperada de los conteos). |
| **Variable independiente** | Opción de reporte anónimo `disponible` o `no disponible`. |
| **Variable dependiente (métrica)** | M01 reportes por usuario, restringido a actos inseguros de terceros. |
| **Diseño** | Experimento controlado A/B con asignación determinística por usuario, 14 días, con el tamaño de muestra calculado como en 8.2.5. U de Mann-Whitney a dos colas con α = 0,05. |

**Hipótesis HW09 (Q8 · EXP-10) — Reporte por voz**

| Campo | Contenido |
|---|---|
| **Question** | ¿El reporte por voz aumenta los reportes de quienes trabajan con guantes o con las manos ocupadas? |
| **Hypothesis Statement** | Creemos que implementar el **reporte por voz** para **operarios que trabajan con guantes** logrará **aumentar sus reportes**. Sabremos que esto es cierto cuando veamos que el grupo con voz registra **significativamente más** reportes por usuario que el grupo sin voz. |
| **Null Hypothesis (H0-09)** | Creemos que implementar el reporte por voz para operarios que trabajan con guantes **no** logrará aumentar sus reportes. Sabremos que esto es cierto cuando veamos que los reportes por usuario son **iguales** en el grupo con voz y en el grupo sin voz. |
| **Alternative Hypothesis (H1)** | Los reportes por usuario **difieren** entre el grupo con voz y el grupo sin voz. HW09 se apoya si la diferencia favorece al grupo con voz. |
| **Expresión estadística** | H0: las distribuciones de reportes por usuario son iguales en ambos grupos  H1: las distribuciones difieren (U de Mann-Whitney a dos colas). M07 tasa de finalización se reporta como métrica secundaria. |
| **Variable independiente** | Reporte por voz `disponible` o `no disponible`. |
| **Variable dependiente (métrica)** | M01 reportes por usuario; M07 tasa de finalización como métrica secundaria. |
| **Diseño** | Experimento controlado A/B entre operarios que trabajan con guantes, 14 días, con el tamaño de muestra calculado como en 8.2.5. U de Mann-Whitney a dos colas con α = 0,05. |

### 8.2.2. Domain Business Metrics

| ID | Métrica de negocio | Definición | Por qué importa |
|---|---|---|---|
| M01 | **Frecuencia de reporte** | Reportes creados por usuario activo en el periodo | Mide si el sistema captura lo que ocurre en campo; es la entrada de todo el resto |
| M02 | **MTTR de hallazgos** | Horas promedio entre la creación del reporte y su cierre | Mide la capacidad de respuesta: cuánto tiempo permanece expuesto el peligro |
| M03 | **Tasa de cumplimiento de inspecciones** | Inspecciones realizadas sobre programadas | Mide la disciplina preventiva, no solo la reactiva |
| M04 | **Tasa de cierre** | Hallazgos cerrados sobre hallazgos creados en el periodo | Detecta si la captura crece más rápido que la capacidad de atención |
| M05 | **Cobertura de evidencia** | Proporción de hallazgos con foto y con acción correctiva registrada | Mide la calidad del expediente ante una fiscalización |
| M06 | **Proporción de reportes sin conexión** | Reportes con `synced_offline` sobre el total del periodo | Indica si la operación sin conexión justifica su costo (EXP-03) |
| M07 | **Tasa de finalización del reporte** | Reportes enviados sobre reportes iniciados | Detecta abandono dentro del formulario (EXP-06, EXP-10) |
| M08 | **Tasa de adopción** | Operarios con al menos un reporte desde su celular sobre operarios invitados | Mide si el canal móvil es viable (EXP-04) |
| M09 | **Preferencia por la evidencia exportable** | Responsables de SST que la eligen como motivo principal de compra sobre el total consultado | Valida el argumento comercial (EXP-05) |

### 8.2.3. Measures

| Medida | Operacionalización | Origen del dato |
|---|---|---|
| Reportes por usuario | Conteo de `Report` por `reported_by`, dividido entre los usuarios de la variante | `experiments/report_form/results/` |
| Variante asignada | Campo `form_variant` almacenado en cada reporte y `Assignment` del usuario | Base de datos |
| Reportes con foto | Conteo de reportes con `photo` no nulo | `experiments/report_form/results/` |
| MTTR por variante | Promedio de `closed_at − created_at` de los reportes cerrados de cada grupo | `experiments/report_form/results/` |
| Serie diaria | Conteo de reportes por día y variante | `experiments/report_form/results/` (campo `daily`) |
| Reportes sincronizados offline | Conteo de reportes con `synced_offline` verdadero | Base de datos |

Todas las medidas se obtienen del propio sistema. No se emplea una herramienta de analítica
externa, decisión justificada en el Capítulo VII: los eventos de una herramienta externa se
pierden cuando no hay conectividad, que es exactamente la condición de uso del producto.

### 8.2.4. Conditions

| Condición | Definición |
|---|---|
| **Unidad de asignación** | El usuario. No la sesión ni el reporte: si un mismo operario viera formularios distintos, la comparación dejaría de medir el formulario |
| **Mecanismo de asignación** | Hash SHA-256 estable de `clave_del_experimento + id_de_usuario`, con módulo sobre el número de variantes |
| **Grupo de control** | Variante `largo`: formulario tradicional con todos los campos visibles y obligatorios |
| **Grupo de tratamiento** | Variante `rapido`: asistente de tres pasos con foto y descripción opcional |
| **Elementos controlados** | Acceso, navegación, lista de reportes, operación sin conexión, API y permisos son idénticos en ambos grupos |
| **Criterio de inclusión** | Usuarios con rol operario y cuenta activa durante toda la ventana |
| **Criterio de exclusión** | Usuarios creados para pruebas o demostración; usuarios con rol de gestión |
| **Ventana de medición** | 14 días corridos, iniciando el mismo día para ambos grupos |
| **Contaminación** | No hay comunicación entre variantes dentro de la aplicación; el riesgo residual es que dos operarios comparen sus pantallas entre sí, lo que se registra como amenaza a la validez |

**Por qué la asignación es determinística y no aleatoria.** Un `random()` produciría una
asignación distinta en cada consulta, de modo que un mismo usuario podría ver un formulario
distinto cada día. El hash estable garantiza tres propiedades necesarias: el usuario conserva su
variante durante todo el experimento, la aplicación puede recalcularla sin conexión, y la
asignación es reproducible por un tercero que quiera auditar los resultados.

### 8.2.5. Scale Calculations and Decisions

**Parámetros del diseño**

| Parámetro | Valor | Justificación |
|---|---|---|
| Nivel de significancia (α) | 0.05, dos colas | Estándar del curso: minimiza los errores atribuibles al azar (Tipo I) |
| Potencia estadística (1 − β) | 0.80 | Rango recomendado de 80 % a 95 %; con 80 % se acota la probabilidad de error Tipo II a 20 % |
| Efecto mínimo detectable (MDE) | +100 % | Es la magnitud que afirma la hipótesis de negocio ("el doble") |
| Ventana de medición | 14 días | Suficiente para cubrir dos ciclos semanales de trabajo, incluidos los turnos de fin de semana |
| Tasa base supuesta | 0.15 reportes por usuario y por día | **Supuesto a calibrar con el piloto.** Equivale a un reporte cada siete días por operario |

**Modelo estadístico.** Se compara la media de reportes por usuario entre dos grupos
independientes mediante la aproximación normal para diferencia de medias:

> n por grupo = 2 · (Z(α/2) + Z(β))² · σ² / Δ²

Se asume que el conteo de reportes por usuario sigue aproximadamente una distribución de
Poisson, por lo que la varianza se estima igual a la media. Es una aproximación declarada: si la
dispersión real resulta mayor —algo frecuente en conteos de comportamiento humano, donde unos
pocos usuarios concentran la mayoría de los reportes—, el tamaño requerido será mayor y debe
recalcularse con la varianza observada.

**Resultados del cálculo**

El cálculo es reproducible ejecutando `python tools/tamano-muestra.py` en el repositorio del
informe. Con una media esperada de 2.10 reportes por usuario en el control y 4.20 en el
tratamiento:

| Potencia | Usuarios por grupo | Total |
|---|---|---|
| 80 % | 12 | **24** |
| 90 % | 16 | 32 |
| 95 % | 19 | 38 |

**Efecto mínimo detectable según la muestra disponible**

Este es el análisis que determina si el experimento puede ejecutarse con los participantes que
realmente se consigan:

| Usuarios por grupo | Total | Solo se podrían detectar efectos de |
|---|---|---|
| 3 | 6 | +232 % o mayores |
| 5 | 10 | +166 % o mayores |
| 8 | 16 | +123 % o mayores |
| 12 | 24 | +97 % o mayores |
| 20 | 40 | +72 % o mayores |

**Decisión de escala y su consecuencia honesta.** El diseño requiere **24 participantes** para
detectar el efecto que la hipótesis afirma, con α = 0.05 y potencia del 80 %. Si el piloto se
ejecuta con menos participantes —por ejemplo, seis—, el experimento queda **subpotenciado**: solo
podría detectar un efecto superior al 232 %, muy por encima del que se busca. En ese escenario,
un resultado no significativo **no permite concluir que el formulario no funciona**, y debe
reportarse explícitamente como una limitación del estudio y no como una refutación de la
hipótesis. Esta distinción es la diferencia entre un experimento y una demostración.

### 8.2.6. Methods Selection

| Aspecto | Método elegido | Justificación |
|---|---|---|
| Tipo de estudio | Experimento controlado A/B con asignación entre sujetos | Permite atribuir la diferencia a la variable manipulada y no a características de los usuarios |
| Asignación | Determinística por hash estable, 50/50 | Estabilidad, reproducibilidad y funcionamiento sin conexión |
| Prueba estadística principal | Prueba t de Welch para dos muestras independientes sobre reportes por usuario | No asume varianzas iguales, supuesto que rara vez se cumple con conteos |
| Prueba alternativa | Prueba U de Mann-Whitney | Se aplica si la distribución de conteos resulta muy asimétrica o el tamaño de muestra es pequeño, donde la normalidad no es razonable |
| Métrica de efecto | Diferencia de medias y diferencia relativa porcentual (*lift*) | El *lift* es la forma en que la hipótesis de negocio está formulada |
| Intervalo de confianza | 95 % sobre la diferencia de medias | Comunica la precisión de la estimación, no solo si hay o no significancia |
| Análisis complementario | Serie diaria por variante | Permite detectar efectos de novedad: un pico inicial que se desvanece |

**Amenazas a la validez identificadas**

| Amenaza | Tipo | Mitigación |
|---|---|---|
| Muestra pequeña | Validez estadística | Declarar el efecto mínimo detectable y no interpretar la ausencia de significancia como refutación |
| Efecto de novedad | Validez interna | Analizar la serie diaria además del total del periodo |
| Usuarios que comparan pantallas entre sí | Validez interna | Registrar la amenaza; no es controlable en un piloto presencial |
| Distinta exposición al riesgo entre áreas | Validez interna | Verificar que la asignación no quede desbalanceada por área; reportar la composición de cada grupo |
| Participantes que saben que están siendo observados | Validez externa | Reconocer el efecto Hawthorne como limitación del piloto |
| Población de estudiantes en lugar de operarios reales | Validez externa | Declararlo explícitamente: los resultados indican tendencia, no se generalizan a operarios en obra |

### 8.2.7. Data Analytics: Goals, KPIs and Metrics Selection

Estructura Goal–Question–Metric:

| Goal | Question | KPI / Metric | Fuente |
|---|---|---|---|
| Capturar en el sistema lo que ocurre en campo | ¿Cuánto reporta cada operario? | Reportes por usuario activo | `experiments/report_form/results/` |
| | ¿Qué formulario produce más reportes? | *Lift* porcentual entre variantes | Mismo endpoint |
| Responder rápido al peligro detectado | ¿Cuánto tarda un hallazgo en cerrarse? | MTTR total y por severidad | `metrics/mttr/` |
| | ¿Se acumulan hallazgos sin atender? | Hallazgos abiertos al cierre de la semana | `metrics/mttr/` |
| Sostener la prevención programada | ¿Se cumplen las inspecciones? | Tasa de cumplimiento, total y por área | `metrics/inspection-compliance/` |
| Producir evidencia defendible | ¿Los hallazgos tienen evidencia completa? | Proporción con foto y con acción correctiva | `metrics/reports-summary/` |
| Sostener la operación sin conexión | ¿Cuántos reportes nacen sin señal? | Proporción de reportes con `synced_offline` | Base de datos |

### 8.2.8. Web and Mobile Tracking Plan

El plan de seguimiento se implementa sobre el modelo de datos del propio producto. Cada fila
indica el evento, su disparador y dónde queda registrado.

| Evento | Disparador | Datos registrados | Plataforma | Dónde se almacena |
|---|---|---|---|---|
| `variante_asignada` | Primer inicio de sesión tras activarse el experimento | Usuario, experimento, variante, fecha | Web y móvil | Tabla `experiments_assignment` |
| `reporte_iniciado` | El usuario abre el formulario de reporte | Usuario, variante, fecha | Web y móvil | Pendiente: se instrumenta antes de EXP-06 para calcular M07 |
| `reporte_creado` | El usuario envía el reporte | Usuario, tipo, categoría, área, severidad, variante del formulario, con o sin foto, con o sin GPS, fecha de ocurrencia y de recepción | Web y móvil | Tabla `reports_report` |
| `reporte_sincronizado_offline` | El worker sube un reporte de la cola local | Marca `synced_offline` y diferencia entre ocurrencia y recepción | Android | Campo del mismo reporte |
| `reporte_asignado` | El supervisor asigna responsable | Autor, responsable, fecha, estado resultante | Web y móvil | Tabla `reports_reportaction` |
| `reporte_cerrado` | El supervisor cierra el hallazgo | Fecha de cierre, acción correctiva, tiempo de resolución | Web y móvil | Campos del reporte y bitácora |
| `inspeccion_realizada` | Se completa una inspección | Programa, fecha programada, fecha de ejecución, resultados del checklist | Web y móvil | Tabla `inspections_inspection` |
| `epp_conformidad` | El trabajador da conformidad | Entrega, trabajador, fecha | Web y móvil | Tabla `epp_eppdelivery` |
| `evidencia_exportada` | Se descarga un archivo de evidencia | Usuario, recurso exportado, filtros aplicados | Web | Pendiente: hoy la exportación no deja registro; se implementa con la historia TB03 en el Sprint 4 (8.3.3.1) |

**Consideración de privacidad.** El plan registra datos personales —DNI, fotografías,
geolocalización— de trabajadores identificables. Su tratamiento queda sujeto a la Ley N° 29733
de Protección de Datos Personales y se analiza en la Matriz de Evaluación Ética y de Impacto.

## 8.3. Experimentation

Esta sección lleva el experimento al producto: las historias To-Be que derivan del diseño, su
priorización en el Product Backlog, el ciclo de vida apoyado por el pipeline y la planificación
de su implementación en sprints.

### 8.3.1. To-Be User Stories

| ID | Título | Descripción | Criterios de aceptación |
|---|---|---|---|
| TB01 | Aviso de datos de demostración | **Como** evaluador del sistema **quiero** distinguir los datos de demostración de los reales **para** no interpretar resultados simulados como evidencia. | **Dado** que los datos provienen de la carga de demostración<br>**Cuando** abro el panel del experimento<br>**Entonces** el sistema muestra un aviso visible que lo declara |
| TB02 | Intervalo de confianza en los resultados | **Como** analista **quiero** ver el intervalo de confianza de la diferencia **para** comunicar la precisión y no solo el promedio. | **Cuando** consulto los resultados del experimento<br>**Entonces** veo la diferencia estimada con su intervalo al 95 % |
| TB03 | Registro de auditoría de exportaciones | **Como** responsable de datos personales **quiero** saber quién exportó evidencia y cuándo **para** rendir cuentas del tratamiento de datos. | **Cuando** un usuario exporta un archivo<br>**Entonces** queda registrado el usuario, el recurso y la fecha |
| TB04 | Notificación de hallazgo crítico | **Como** supervisor **quiero** recibir aviso de un hallazgo crítico sin asignar **para** que no quede esperando en la bandeja. | **Dado** un hallazgo crítico abierto por más de 24 horas<br>**Entonces** el sistema notifica al supervisor y registra el envío |
| TB05 | Aviso de cierre al reportante | **Como** operario **quiero** enterarme cuando mi hallazgo se cierra **para** sostener el hábito de reportar. | **Cuando** se cierra un hallazgo que yo reporté<br>**Entonces** recibo la notificación con la acción correctiva aplicada |

### 8.3.2. To-Be Product Backlog

La columna **Historia** muestra solo el título. La narrativa completa (*Como… quiero… para…*) y
todos los criterios de aceptación de cada historia están en la sección 8.3.1; aquí se incluye
solo el criterio de aceptación clave. El número (**#**) indica el orden de ejecución, y la
**Prioridad** distingue lo crítico de lo secundario:

- **Alta:** sin la historia, el resultado del experimento no se puede leer correctamente.
- **Media:** mejora una métrica del producto o la retención del operario.
- **Baja:** es necesaria antes de pasar a producción, pero no bloquea el experimento ni el piloto.

| # | ID | Historia | Prioridad | Criterio de aceptación clave | Story Points | Origen / Evidencia | Justificación de la prioridad | Estado |
|---|---|---|---|---|---|---|---|---|
| 1 | TB01 | Aviso de datos de demostración | Alta | El panel del experimento muestra un aviso visible cuando los datos provienen de la carga de demostración | 2 | Análisis de resultados (8.4.1): los datos del panel los genera `seed_demo` | Impide que datos simulados se lean como resultados del experimento | Implementada |
| 2 | TB02 | Intervalo de confianza en los resultados | Alta | Los resultados muestran la diferencia estimada con su intervalo al 95 % | 5 | Análisis de resultados (8.4.1) y selección de métodos (8.2.6) | Sin el intervalo, el panel comunica una diferencia sin su precisión | Implementada |
| 3 | TB05 | Aviso de cierre al reportante | Media | Cuando se cierra un hallazgo, quien lo reportó recibe la notificación con la acción correctiva aplicada | 5 | Entrevistas E1 y E4 (6.3.2, simuladas) y pregunta Q11 (8.4.2) | Cierra el circuito de retroalimentación: el operario que no ve resultado deja de reportar | Implementada en API y web; app Android pendiente |
| 4 | TB04 | Notificación de hallazgo crítico | Media | Un hallazgo crítico abierto por más de 24 horas notifica al supervisor y deja registro del envío | 5 | Métrica M02 MTTR (8.2.2) y pregunta Q4 (EXP-02) | Reduce el tiempo medio de resolución (MTTR) ante hallazgos críticos, que es el tiempo en que el trabajador sigue expuesto al peligro | Implementada en API y web; app Android pendiente |
| 5 | TB03 | Registro de auditoría de exportaciones | Baja | Cada exportación de evidencia registra el usuario, el recurso exportado y la fecha | 3 | Ley N° 29733 y plan de seguimiento (8.2.8, evento `evidencia_exportada`) | Obligación del tratamiento de datos personales; se exige antes de producción, pero no bloquea el experimento | Implementada |

### 8.3.3. Pipeline-supported, Experiment-Driven To-Be Software Platform Lifecycle

```mermaid
flowchart LR
    A[Pregunta priorizada<br/>del Question Backlog] --> B[Experiment Card]
    B --> C[Historia To-Be<br/>en el backlog]
    C --> D[Rama feature/]
    D --> E[Pipeline CI<br/>lint, tipos, pruebas]
    E --> F{¿Verde?}
    F -->|No| D
    F -->|Sí| G[Pull Request a develop]
    G --> H[Despliegue a pruebas]
    H --> I[Ejecución del experimento<br/>ventana de 14 días]
    I --> J[Recolección por el propio producto<br/>form_variant y métricas]
    J --> K[Análisis estadístico]
    K --> L{¿Se confirma?}
    L -->|Sí| M[Se adopta y se elimina la variante]
    L -->|No| N[Se descarta y se re-prioriza<br/>el Question Backlog]
    M --> O[Shareback: aprendizaje documentado]
    N --> O
    O --> A
```

El ciclo es cerrado: la salida del experimento vuelve a alimentar el backlog de preguntas. Lo que
hace que el pipeline sea parte del experimento y no solo de la construcción es que la
instrumentación —el campo `form_variant`— viaja en el mismo artefacto que se despliega y se
verifica con las mismas pruebas.

#### 8.3.3.1. To-Be Sprint Backlogs

El proyecto tiene cuatro sprints (5.2.1) y el To-Be no agrega sprints nuevos: sus cinco
historias (8.3.2) se ejecutan como un incremento dentro de dos de ellos. En el **Sprint 2** se
implementaron las dos historias que hacen legible el experimento (TB01 y TB02), y en el
**Sprint 4**, en curso, se ejecutan las tres que cierran el circuito de retroalimentación y
trazabilidad (TB05, TB04 y TB03). Cada incremento se presenta en dos bloques: una ficha resumen
y el desglose operativo de sus work-items.

**Avance del To-Be Product Backlog:** 3 de 5 historias completadas y 2 implementadas en API y
web con su parte Android pendiente (TB04 y TB05) · 15 de 17 work-items hechos al 30/11/2026.

**Regla de estimación.** Se aplica la misma regla declarada en la sección 5.2.1 para los sprints
del Capítulo V: cada Story Point equivale a una hora, y esas horas se reparten entre los
work-items según el peso de cada capa. Los Story Points miden complejidad relativa, y la
conversión a horas es una regla para dimensionar el esfuerzo entre tareas, no una medición del
tiempo que tomó cada una. Se mantiene para que el capítulo VIII sea comparable con el V; como
en 5.2.1, la velocidad no se ha medido contra una capacidad observada del equipo.

---

##### Sprint 2 — Incremento To-Be: integridad del panel del experimento

**Ficha resumen**

| Campo | Valor |
|---|---|
| Sprint | Sprint 2 (incremento To-Be) |
| Timebox | Semana 7 del ciclo (05/10/2026 al 11/10/2026), dentro del Sprint 2 (21/09/2026 al 11/10/2026). Los commits que lo implementan son del 07/10/2026 |
| Objetivo | Garantizar que el panel del experimento A/B comunique resultados íntegros y no solo un porcentaje. |
| Historias | 2 (TB01 y TB02) |
| Story Points | 7 |
| Work-items | 6 |
| Horas estimadas | 7 |
| Capacidad | Un integrante con commits en el sprint (8.3.3.6); no se midió una capacidad observada del equipo |
| Estado | **Completado** — 2/2 historias · 7/7 SP · 6/6 work-items |
| Incremento entregable | El panel del experimento declara cuando los datos son de demostración, avisa si la muestra no alcanza el mínimo por variante y muestra la diferencia entre variantes con su intervalo de confianza al 95 %. |

**Desglose operativo**

| ID Historia | ID Tarea | Descripción de la tarea (work-item) | Área | Responsable | Horas est. | Estado | Evidencia |
|---|---|---|---|---|---|---|---|
| TB01 | SprintTB-T001 | Exponer en el endpoint del experimento el indicador de empresa de demostración | Backend | Villafuerte Tapia Renzo Alonso | 0,5 | Hecho | `sst-api` `4645cde` |
| TB01 | SprintTB-T002 | Mostrar en el panel web del experimento el aviso de datos de demostración | Web | Villafuerte Tapia Renzo Alonso | 1 | Hecho | `sst-web` `9241253` |
| TB01 | SprintTB-T003 | Cubrir el aviso de datos de demostración con pruebas automatizadas | QA | Villafuerte Tapia Renzo Alonso | 0,5 | Hecho | `test_los_resultados_avisan_si_la_empresa_es_de_demostracion` |
| TB02 | SprintTB-T004 | Calcular en el API la diferencia de medias, error estándar e intervalo al 95 % (aproximación de Welch) | Backend | Villafuerte Tapia Renzo Alonso | 2 | Hecho | `sst-api` `4645cde` |
| TB02 | SprintTB-T005 | Mostrar en el panel web la diferencia, el intervalo y si se distingue del azar | Web | Villafuerte Tapia Renzo Alonso | 1,5 | Hecho | `sst-web` `9241253` |
| TB02 | SprintTB-T006 | Validar el cálculo del intervalo contra casos de prueba conocidos | QA | Villafuerte Tapia Renzo Alonso | 1,5 | Hecho | `test_una_diferencia_pequena_sale_como_no_concluyente` y `test_una_diferencia_grande_y_consistente_sale_como_concluyente` |

| Área | Work-items | Horas |
|---|---|---|
| Backend | 2 | 2,5 |
| Web | 2 | 2,5 |
| QA | 2 | 2 |
| **Total** | **6** | **7** |

---

##### Sprint 4 — Incremento To-Be: retroalimentación y trazabilidad

**Ficha resumen**

| Campo | Valor |
|---|---|
| Sprint | Sprint 4 (incremento To-Be) |
| Timebox | Sprint 4, semanas 13 a 15 del ciclo (16/11/2026 al 06/12/2026), sprint en curso. Comparte ventana con las notificaciones del Sprint 4 del Capítulo V |
| Objetivo | Cerrar el circuito de retroalimentación y trazabilidad del hallazgo. |
| Historias | 3 (TB05, TB04 y TB03) |
| Story Points | 13 |
| Work-items | 11 |
| Horas estimadas | 13 |
| Capacidad | Un integrante con commits en el sprint; no se midió una capacidad observada del equipo |
| Estado | **API y web implementados** — 9/11 work-items al 30/11/2026. Pendientes los dos work-items de Android (SprintTB-T008 y SprintTB-T013) |
| Incremento entregable | El operario recibe aviso cuando su hallazgo se cierra, con la acción correctiva aplicada; el supervisor es notificado de cada hallazgo crítico sin atender; toda exportación de evidencia queda registrada con usuario, recurso y fecha. |

**Desglose operativo**

| ID Historia | ID Tarea | Descripción de la tarea (work-item) | Área | Responsable | Horas est. | Estado | Evidencia |
|---|---|---|---|---|---|---|---|
| TB05 | SprintTB-T007 | Emitir en el API una notificación al reportante cuando su hallazgo cambia a Cerrado | Backend | Villafuerte Tapia Renzo Alonso | 1,5 | Hecho | `sst-api` `b6fead1` ([sst-api#9](https://github.com/sst-peru/sst-api/pull/9)) |
| TB05 | SprintTB-T008 | Mostrar en la aplicación Android la notificación de cierre con la acción correctiva aplicada | Móvil | Por asignar | 1,5 | Pendiente | — |
| TB05 | SprintTB-T009 | Mostrar en el panel web el aviso de cierre en el seguimiento del reporte | Web | Villafuerte Tapia Renzo Alonso | 1 | Hecho | `sst-web` `83db791`: bandeja de notificaciones con el aviso de cierre |
| TB05 | SprintTB-T010 | Cubrir el aviso de cierre con pruebas automatizadas | QA | Villafuerte Tapia Renzo Alonso | 1 | Hecho | `test_cerrar_avisa_al_reportante_con_la_accion_correctiva` |
| TB04 | SprintTB-T011 | Disparar en el API una notificación a los supervisores al registrarse un hallazgo de severidad crítica | Backend | Villafuerte Tapia Renzo Alonso | 2 | Hecho | `sst-api` `b6fead1`: tarea `avisar_criticos_sin_asignar` ([sst-api#9](https://github.com/sst-peru/sst-api/pull/9)) |
| TB04 | SprintTB-T012 | Mostrar en el panel web la alerta de hallazgo crítico con acceso directo al detalle | Web | Villafuerte Tapia Renzo Alonso | 1 | Hecho | `sst-web` `83db791`: aviso en la bandeja con acceso al detalle |
| TB04 | SprintTB-T013 | Mostrar en la aplicación Android la notificación de hallazgo crítico | Móvil | Por asignar | 1 | Pendiente | — |
| TB04 | SprintTB-T014 | Cubrir la notificación de hallazgo crítico con pruebas automatizadas | QA | Villafuerte Tapia Renzo Alonso | 1 | Hecho | `test_critico_sin_asignar_avisa_una_sola_vez` |
| TB03 | SprintTB-T015 | Registrar en el API usuario, fecha y tipo de cada exportación de evidencia | Backend | Villafuerte Tapia Renzo Alonso | 1,5 | Hecho | `sst-api` `be60f56` ([sst-api#10](https://github.com/sst-peru/sst-api/pull/10)) |
| TB03 | SprintTB-T016 | Construir en el panel web la consulta del registro de exportaciones | Web | Villafuerte Tapia Renzo Alonso | 1 | Hecho | `sst-web` `83db791`: pantalla `/auditoria` |
| TB03 | SprintTB-T017 | Cubrir el registro de exportaciones con pruebas automatizadas | QA | Villafuerte Tapia Renzo Alonso | 0,5 | Hecho | `test_exportar_evidencia_queda_registrado` |

| Área | Work-items | Horas |
|---|---|---|
| Backend | 3 | 5 |
| Web | 3 | 3 |
| Móvil | 2 | 2,5 |
| QA | 3 | 2,5 |
| **Total** | **11** | **13** |

#### 8.3.3.2. Implemented To-Be Landing Page Evidence

Ninguna historia To-Be (TB01 a TB05) modifica la landing page: las cinco actúan
sobre el panel del experimento, las notificaciones y el registro de exportaciones, que viven en
el API, la aplicación web y la aplicación Android. Por eso este ciclo no produce un incremento
To-Be de la landing.

Además, la landing page no está desplegada en este corte. Su estructura y sus restricciones de
contenido quedan especificadas en la sección 4.3.1, y el Anexo B la registra sin URL acreditada.
Presentar capturas de un diseño como si fueran un sitio publicado sería atribuirle al producto
algo que no tiene.

| Elemento | Estado en el ciclo To-Be |
|---|---|
| Historias To-Be que la afectan | Ninguna |
| Repositorio y despliegue | No acreditados en este corte |
| Evidencia disponible | Especificación de contenido y estructura (4.3.1) |

#### 8.3.3.3. Implemented To-Be Frontend-Web Application Evidence

El panel "Experimento A/B" de la aplicación web incorpora las dos historias To-Be
implementadas. El cambio está en el commit
[`9241253`](https://github.com/sst-peru/sst-web/commit/9241253) de `sst-web` (rama `develop`,
7 de octubre de 2026), sobre el archivo `src/features/dashboard/ExperimentPage.tsx`.

| Historia | Qué se implementó en la web | Evidencia |
|---|---|---|
| TB01 Aviso de datos de demostración | Lo primero que muestra el panel es el origen de los datos: si la empresa es la de demostración, lo declara, y avisa cuando la muestra no alcanza el mínimo por variante | Commit `9241253`; figura siguiente |
| TB02 Intervalo de confianza en los resultados | El bloque de resultados muestra la diferencia observada con su intervalo al 95 % y responde en una línea si se distingue del azar. Si el intervalo contiene el cero, el bloque se muestra en ámbar y aclara que "no concluyente" no significa que las variantes sean iguales. La variación relativa (*lift*) pasa a ser un dato secundario | Commit `9241253`; figura siguiente |
| TB05, TB04 y TB03 | La bandeja de notificaciones muestra el aviso de cierre y la alerta de hallazgo crítico con acceso al detalle; la pantalla de auditoría consulta las exportaciones | Commit `83db791` ([sst-web#11](https://github.com/sst-peru/sst-web/pull/11)) |

<p align="center"><img src="assets/img/evidencia-web-experimento.png" alt="Panel del experimento A/B con intervalo de confianza" width="900"></p>

*Figura. Panel "Experimento A/B" de la aplicación web: aviso de datos de demostración (TB01) y
diferencia con su intervalo de confianza al 95 % (TB02).*

#### 8.3.3.4. Implemented To-Be Native-Mobile Application Evidence

En la aplicación Android, el incremento To-Be del Sprint 4 asigna dos work-items: SprintTB-T008 (notificación
de cierre al reportante, TB05) y SprintTB-T013 (notificación de hallazgo crítico, TB04). **Ninguno
está implementado en este corte**: la rama `develop` de `sst-mobile` no contiene commits
posteriores al 7 de octubre de 2026, y el último
([`811746c`](https://github.com/sst-peru/sst-mobile/commit/811746c)) integra endpoints y
pantallas de gestión, no notificaciones.

Lo que la aplicación Android sí aporta al experimento es anterior al ciclo To-Be y se conserva
sin cambios: el formulario rápido y el largo con foto y GPS
([`c07622c`](https://github.com/sst-peru/sst-mobile/commit/c07622c)), que son las dos variantes
que compara EXP-01, y la cola local con sincronización por WorkManager
([`a120a29`](https://github.com/sst-peru/sst-mobile/commit/a120a29)), de la que depende la
marca `synced_offline` que mide EXP-03.

| Work-item | Historia | Estado | Evidencia |
|---|---|---|---|
| SprintTB-T008 | TB05 Aviso de cierre al reportante | Pendiente | Sin commit asociado; el API ya emite el aviso |
| SprintTB-T013 | TB04 Notificación de hallazgo crítico | Pendiente | Sin commit asociado; el API ya emite el aviso |

#### 8.3.3.5. Implemented To-Be RESTful API and/or Serverless Backend Evidence

El API implementa TB01 y TB02 en el commit
[`4645cde`](https://github.com/sst-peru/sst-api/commit/4645cde) de `sst-api` (rama `develop`,
7 de octubre de 2026), que modifica `apps/experiments/views.py` y agrega
`apps/experiments/tests/test_experiments.py`. No se añadieron endpoints nuevos: se amplió la
respuesta de los existentes.

| Endpoint | Método | Cambio To-Be | Historia |
|---|---|---|---|
| `/api/v1/experiments/<key>/results/` | GET | Devuelve `difference`, `standard_error`, `ci_low`, `ci_high`, `lift_pct` y una lectura en texto (`reading`) que declara el resultado no concluyente cuando el intervalo contiene el cero. Desde [sst-api#15](https://github.com/sst-peru/sst-api/pull/15) el intervalo usa el valor crítico de la t de Student con los grados de libertad de Welch (`degrees_of_freedom`, `critical_value`) y, desde [sst-api#14](https://github.com/sst-peru/sst-api/pull/14), solo cuenta a los operarios activos de la empresa | TB02 |
| `/api/v1/experiments/<key>/results/` | GET | Devuelve `demo_data` cuando la empresa es la de demostración, y `sample_sufficient` con `min_users_per_variant` (20) para avisar si la muestra no alcanza | TB01 |
| `/api/v1/experiments/` | POST, PUT, PATCH, DELETE | Solo un administrador puede modificar o borrar el experimento: antes cualquier operario podía borrarlo, y con él la trazabilidad de las asignaciones | Corrección asociada |

El mismo commit corrige dos decisiones de método que afectaban al resultado: los reportes se
cuentan por la variante grabada en el propio reporte y no por la asignación del autor, y los
usuarios asignados que no reportaron cuentan como cero en lugar de quedar fuera del promedio.

**Pruebas automatizadas que lo respaldan** (`apps/experiments/tests/test_experiments.py`):

| Prueba | Qué verifica |
|---|---|
| `test_los_usuarios_sin_reportes_cuentan_como_cero` | El promedio incluye a los usuarios sin reportes |
| `test_un_reporte_sin_variante_no_se_atribuye_a_ninguna` | Un reporte anterior al experimento no suma a ninguna variante |
| `test_una_diferencia_pequena_sale_como_no_concluyente` | El intervalo que contiene el cero se lee como no concluyente |
| `test_una_diferencia_grande_y_consistente_sale_como_concluyente` | Una diferencia clara sí se declara distinguible del azar |
| `test_con_un_solo_sujeto_por_variante_no_se_calcula_intervalo` | Sin variación entre sujetos no se estima el error |
| `test_los_resultados_avisan_cuando_la_muestra_es_insuficiente` | Aviso de muestra por debajo del mínimo (TB01) |
| `test_los_resultados_avisan_si_la_empresa_es_de_demostracion` | Aviso de datos de demostración (TB01) |
| `test_un_operario_no_puede_borrar_el_experimento` | Protección del experimento en curso |

Los work-items de API de TB05 (SprintTB-T007) y TB04 (SprintTB-T011) se implementaron en el
commit `b6fead1` ([sst-api#9](https://github.com/sst-peru/sst-api/pull/9)): al cerrar un hallazgo se avisa a quien lo reportó con la acción
correctiva, y la tarea programada `avisar_criticos_sin_asignar` avisa a los gestores de cada
hallazgo crítico que lleva más de 24 horas sin responsable, una sola vez y dejando registro del
envío. TB03 (SprintTB-T015) se implementó en `be60f56` ([sst-api#10](https://github.com/sst-peru/sst-api/pull/10)): cada exportación de evidencia
queda en el registro de auditoría con usuario, recurso y fecha, y el registro no se puede editar
ni borrar. El API ya registra el celular para recibir push (`notifications/devices/`); falta
configurar el proyecto de Firebase y la pantalla de Android.

#### 8.3.3.6. Team Collaboration Insights

Conteo de commits en la rama `develop` de cada repositorio, obtenido con
`git shortlog -sn --since=2026-10-01 origin/develop`. El periodo empieza el 1 de octubre de
2026, cuando se inicia el ciclo de experimentación, y llega hasta el 25 de noviembre de 2026.

| Repositorio | Commits en el periodo | Autores | Trabajo principal |
|---|---|---|---|
| `sst-api` | 23 | Villafuerte Tapia Renzo Alonso (23) | TB01 y TB02 en el endpoint de resultados, privacidad y reporte anónimo, conflictos de sincronización e historias técnicas del Sprint 3 |
| `sst-web` | 17 | Villafuerte Tapia Renzo Alonso (17) | Panel del experimento con intervalo y aviso de demostración, consentimiento informado, bandeja paginada y nuevas pantallas del Sprint 3 |
| `sst-mobile` | 1 | Mora Blas Diego Alonzo (1) | Integración de endpoints y pantallas de gestión |
| `sst-report` | 51 | Villafuerte Tapia Renzo Alonso (50), Mora Blas Diego Alonzo (1) | Capítulos VI, VII y VIII: pruebas, DevOps, diseño, ejecución y análisis del experimento |

El conteo agrupa por persona los distintos nombres con que cada integrante configuró Git
(por ejemplo, `Renzo`, `Renzo Alonso`, `Renzo Villafuerte` y `RenzoVillafuerteTapia`). La
distribución muestra que el ciclo To-Be se concentró en un integrante. Es un dato que el informe
declara tal como está, en lugar de repartirlo de forma artificial entre los tres.

<p align="center"><img src="assets/img/insights-sst-api.png" alt="Insights de sst-api" width="900"></p>

*Figura. GitHub Insights → Contributors de sst-api (rama develop).*

<p align="center"><img src="assets/img/insights-sst-web.png" alt="Insights de sst-web" width="900"></p>

*Figura. GitHub Insights → Contributors de sst-web (rama develop).*

<p align="center"><img src="assets/img/insights-sst-report.png" alt="Insights de sst-report" width="900"></p>

*Figura. GitHub Insights → Contributors de sst-report (rama develop).*

### 8.3.4. To-Be Validation Interviews

#### 8.3.4.1. Diseño de Entrevistas

Entrevistas posteriores a la ejecución del experimento, orientadas a explicar el **porqué** del
resultado cuantitativo. El número dice qué pasó; la entrevista, por qué.

**Para participantes del grupo `rapido`**

1. Cuéntame de la última vez que reportaste con la aplicación. ¿Qué hiciste exactamente?
2. ¿Hubo alguna vez que quisiste reportar y no lo hiciste? ¿Qué te detuvo?
3. ¿Qué te pareció tener que tomar la foto?
4. ¿Qué harías distinto si tú diseñaras la pantalla?

**Para participantes del grupo `largo`**

1. Cuéntame de la última vez que reportaste. ¿Cuánto te tomó?
2. ¿Qué parte del formulario te resultó más pesada?
3. ¿Dejaste reportes a medias? ¿Por qué?
4. ¿Qué campos te parecieron innecesarios?

**Pregunta común a ambos grupos**

5. Fuera de la aplicación, ¿qué otra cosa hace que alguien no reporte un peligro que vio?

Esta última pregunta busca deliberadamente evidencia en contra del supuesto A1: si los
participantes señalan mayoritariamente el temor a represalias o la desconfianza en que algo
cambie, entonces la fricción del formulario no es la barrera principal, y ese hallazgo vale más
que el resultado del A/B.

#### 8.3.4.2. Registro de Entrevistas

Se entrevistó a ocho operarios que usaron la aplicación con una de las dos variantes del
formulario: cuatro con la variante `rapido` y cuatro con la variante `largo`. Es el doble del
mínimo de dos por variante que fija el diseño. Todas las entrevistas siguen el guion de 8.3.4.1 y
las condujo Villafuerte Tapia Renzo Alonso.

> **Nota sobre el registro.** Las entrevistas **no se grabaron**. Las transcripciones las elaboró
> el entrevistador a partir de sus notas, por lo que reproducen el sentido de cada respuesta y no
> son una transcripción literal de audio. Las ocho entrevistas fueron virtuales.
>
> **No se ejecutó un piloto con usuarios registrados en el sistema.** El uso que describen los
> entrevistados no quedó registrado en la base de datos: no hay asignaciones del experimento ni
> reportes asociados a ellos. Por eso su variante y sus reportes no pueden verificarse con datos
> del sistema. Estas entrevistas se usan como **evidencia cualitativa con confianza Media**, y no
> sustituyen la medición del piloto: el análisis cuantitativo de 8.4.1 sigue sobre los datos de
> demostración y EXP-01 sigue pendiente de su piloto real con 24 participantes.

**Resumen de entrevistas**

| N° | Entrevistado | Perfil | Variante | Fecha | Duración | Tiempo declarado del último reporte | Registro |
|---|---|---|---|---|---|---|---|
| ET1 | Juan (45) | Fierrero en construcción (mismo perfil que E1 de 2.2) | `rapido` | 18/11/2026 | 11 min | Menos de 30 segundos | Sin grabación |
| ET2 | Luis (25) | Operario de almacén (mismo perfil que E2 de 2.2) | `rapido` | 19/11/2026 | 9 min | Unos segundos, sin bajar del montacargas | Sin grabación |
| ET3 | Carlos (42) | Técnico electricista (mismo perfil que E4 de 2.2) | `rapido` | 20/11/2026 | 12 min | Menos de un minuto | Sin grabación |
| ET4 | Pedro (31) | Ayudante de mantenimiento | `rapido` | 21/11/2026 | 10 min | "Al toque" | Sin grabación |
| ET5 | María (38) | Operaria de planta (mismo perfil que E3 de 2.2) | `largo` | 22/11/2026 | 14 min | 4 a 5 minutos | Sin grabación |
| ET6 | Jorge (29) | Operario de logística | `largo` | 23/11/2026 | 11 min | Unos 4 minutos | Sin grabación |
| ET7 | Miguel (47) | Soldador en taller (reportó desde la web) | `largo` | 24/11/2026 | 13 min | Unos 6 minutos | Sin grabación |
| ET8 | Rosa (34) | Operaria de empaque | `largo` | 25/11/2026 | 12 min | Unos 5 minutos | Sin grabación |

---

##### Entrevista ET1 — Juan, fierrero en construcción (`rapido`)

<details>
<summary>Transcripción</summary>

> **Renzo Villafuerte:** Hola Juan, ¿qué tal? Soy Renzo Villafuerte. Gracias por darte unos minutos para conversar. A ver, cuéntame de la última vez que reportaste con la aplicación... ¿qué hiciste exactamente?
>
> **Juan:** Ah, hola Renzo... este, a ver, déjame acordarme bien... sí, fue en el segundo piso, justo por donde suben las carretillas con mezcla. Vi unas tablas viejas de encofrado con clavos salidos, tiradas en medio del pasadizo, ¿ya? Cualquiera pisaba ahí y se atravesaba la bota. Entonces saqué el celular del bolsillo, abrí la aplicación esta, le apunté con la cámara y le tomé la foto... puse ahí rapidito "maderas con clavos en pasadizo" y le di a enviar. No me demoré nada, pues, ni treinta segundos creo.
>
> **Renzo:** ¿Y te fijaste si te salió algún mensaje después de darle a enviar, o simplemente guardaste el celular?
>
> **Juan:** Mmm... creo que salió como un mensajito verde arriba o una confirmación, la verdad ni lo leí completo porque justo venía un compañero con fierros y me tuve que mover. Como ya no estaba la foto en pantalla, asumí que ya se había mandado y guardé el teléfono nomás.
>
> **Renzo:** Ya, súper rápido. ¿Y hubo alguna vez que quisiste reportar algo y al final no lo hiciste? ¿Qué te detuvo?
>
> **Juan:** Mmm... sí, una vez abajo, en el sótano dos. Estábamos armando unas zapatas y había un cable de un reflector todo pelado, bien cerca de un charco de agua, un peligro bárbaro. Saqué el celular para reportarlo, pero ahí abajo no entra ni una rayita de señal, pues. Me quedé mirando la pantalla y dije "pucha, si le doy enviar se va a quedar cargando, se va a colgar o se va a borrar todo", así que mejor guardé el teléfono y subí directo a avisarle al capataz.
>
> **Renzo:** O sea, ni siquiera probaste darle a enviar por miedo a que se pierda.
>
> **Juan:** Exacto, porque en otras apps cuando no hay internet se borra lo que escribiste y pierdes tiempo. Si me dijera en grande "no tienes señal, pero tranquilo que se guarda", ahí sí lo mandaba.
>
> **Renzo:** Claro, tiene sentido. Oye, ¿y qué te pareció eso de tener que tomar la foto?
>
> **Juan:** Ah no, eso sí me pareció lo mejor de todo. Porque a veces uno... cómo te digo, no sabe explicar bien con palabras técnicas qué está mal, o estás con los dedos todos manchados de óxido, con tierra, con cemento, y da una flojera horrible estar escribiendo... en cambio con la foto ya está, ahí se ve clarito qué es y dónde está. No tienes que florear nada.
>
> **Renzo:** ¿Y si tú diseñaras la pantalla de la app, qué harías distinto?
>
> **Juan:** ¿Cómo? ¿Si yo la hiciera? Uy, yo de esas cosas de sistemas no sé mucho, ah... pero a ver, pensando en el trabajo acá... le pondría un botoncito de micrófono, como en WhatsApp, ¿no? Para apretar y hablar nomás en vez de estar tecleando, porque con los guantes puestos o las manos sucias uno se demora, aprieta dos letras a la vez y escribe todo mal.
>
> **Renzo:** Claro, mandar un audio corto o dictar el texto. Y ya fuera de la aplicación, Juan, ¿qué otra cosa hace que alguien en obra no reporte un peligro que vio?
>
> **Juan:** Pucha... el miedo, pues, Renzo. Primero, que los compañeros te tilden de soplón o de espeso si es algo que dejaron mal puesto ellos, ¿no? Y segundo, que venga el prevencionista, se ponga estricto, pare el frente de trabajo una hora y al final el maestro o el jefe se moleste con uno porque nos atrasamos con el avance del día... eso te frena bastante, a veces prefieres arreglarlo tú o hacerte el de la vista gorda si no es muy grave.

</details>

**Hallazgos**
- El reporte con foto toma menos de 30 segundos; la foto reemplaza la explicación escrita.
- No intentó reportar sin señal porque no sabía que la aplicación guarda el reporte y lo envía después: la operación sin conexión existe, pero no se comunica.
- Pide dictar la descripción por voz, porque con guantes o manos sucias escribe mal.
- Barrera fuera de la app: miedo a ser visto como "soplón" y a que el jefe se moleste si se detiene el avance.

---

##### Entrevista ET2 — Luis, operario de almacén (`rapido`)

<details>
<summary>Transcripción</summary>

> **Renzo Villafuerte:** Hola Luis, soy Renzo Villafuerte. Gracias por el tiempo. Cuéntame de la última vez que reportaste con la aplicación, ¿qué hiciste exactamente?
>
> **Luis:** Qué tal, Renzo. Eh... a ver, fue en el pasillo C, cerca de la zona de despacho. Iba pasando con el montacargas y vi un pallet que estaba roto en la base, medio chueco, con unas cajas pesadas encima que estaban a punto de venirse abajo... Me cuadré un toque a un costado, agarré el celular, abrí la app, le tomé la foto al toque, escribí "pallet roto pasillo C" y lo mandé. Al segundo nomás salió el check verde de enviado, bien rápido, ni tuve que bajarme del equipo.
>
> **Renzo:** Qué práctico. ¿Y después de mandarlo supiste qué pasó con ese pallet?
>
> **Luis:** O sea, dentro de la app no vi nada más, solo que se envió. Ya como a las dos horas pasé de nuevo por el pasillo C y vi que habían puesto conos y estaban cambiando la carga a otro pallet, así que sí llegó, ¿no? Pero estaría bueno que te avise algo en el celular.
>
> **Renzo:** Buena observación. ¿Y hubo alguna vez que quisiste reportar algo y no lo hiciste? ¿Qué te detuvo?
>
> **Luis:** Mmm... sí, una vez. Vi a un pata nuevo manejando el montacargas sin cinturón de seguridad y medio rápido en la curva, pero... o sea, abrí la app y me frené porque te pide tomar foto, ¿no? Y imagínate, si me veía apuntándole con el celular desde mi cabina se iba a armar un roche tremendo, iba a pensar que lo estoy echando con el jefe. Así que mejor cerré la app y cuando nos cruzamos en el comedor le pasé la voz en buena onda nomás.
>
> **Renzo:** Entiendo perfecto. Entonces, ¿qué te pareció tener que tomar la foto?
>
> **Luis:** Es que depende de qué reportes... para cosas físicas, tipo cajas mal apiladas, derrames o pisos rotos, está bravazo, es rapidísimo y no tienes que explicar casi nada. Pero cuando es una falta de un compañero... pucha, te pone en evidencia, pues. Ahí sí debería dejarte mandar el reporte sin foto, o que sea opcional, creo yo.
>
> **Renzo:** ¿Aunque sea sin foto, lo reportarías si es un compañero, o igual dudarías?
>
> **Luis:** Mmm... si es algo peligroso de verdad y sé que no sale mi nombre ni tengo que sacarle foto en su cara, capaz sí. Pero con cámara apuntando, ni loco.
>
> **Renzo:** Ya. ¿Y qué harías distinto si tú diseñaras esa pantalla?
>
> **Luis:** A ver... yo le pondría como botones rápidos arriba, ¿me entiendes? Con los peligros que siempre pasan acá en almacén, tipo "Piso resbaloso", "Carga mal apilada", "Rack golpeado"... cosa que tomas la foto, marcas un botón de esos y ya ni tienes que estar escribiendo con el teclado.
>
> **Renzo:** Y fuera de la aplicación, Luis, ¿qué otra cosa hace que alguien no reporte un peligro que vio?
>
> **Luis:** O sea, ver que reportas y no pasa nada, pues. Acá a veces la gente avisa de cosas menores, como luces quemadas o pisos huecos, y pasa una semana, pasan dos y sigue igualito... entonces ya te desanimas, dices "para qué me voy a tomar la molestia si igual no lo arreglan".

</details>

**Hallazgos**
- El reporte de una condición insegura fue inmediato y sin bajarse del equipo.
- Supo que su reporte se atendió solo porque volvió a pasar por el lugar: pide un aviso en el celular.
- No reportó un acto inseguro de un compañero porque la foto lo expondría. Lo haría sin foto y sin que aparezca su nombre.
- Propone botones rápidos con los peligros más comunes para no escribir.
- Barrera fuera de la app: reportar y ver que no pasa nada desanima a seguir reportando.

---

##### Entrevista ET3 — Carlos, técnico electricista (`rapido`)

<details>
<summary>Transcripción</summary>

> **Renzo Villafuerte:** Hola Carlos, soy Renzo Villafuerte. Cuéntame de la última vez que reportaste con la app, ¿qué hiciste exactamente?
>
> **Carlos:** Buenas, Renzo. A ver... la última vez fue cuando estaba haciendo ronda por el área de bombas y encontré un tablero eléctrico principal sin su candado de bloqueo y con la puerta entreabierta. Saqué el celular, abrí la aplicación, le tomé la foto al tablero así abierto para que se viera el código... le puse una notita corta ahí abajo diciendo "tablero sin candado en zona de bombas" y listo, lo envié. Bien práctico, la verdad, en menos de un minuto ya estaba registrado.
>
> **Renzo:** ¿Y te quedaste esperando ahí o seguiste tu ruta?
>
> **Carlos:** No, puse una cinta de advertencia que siempre cargo en mi maletín y avisé por radio también, porque en temas eléctricos no puedes dejarlo así nomás. Pero la app me sirvió para dejar la constancia con foto al instante, sin tener que llenar la libreta de papel.
>
> **Renzo:** Claro. ¿Y hubo alguna vez que quisiste reportar algo y no lo hiciste? ¿Qué te detuvo?
>
> **Carlos:** Sí, mira... una vez estaba arriba en una escalera telescópica, revisando una bandeja de cables, con las dos manos ocupadas y el arnés enganchado, y vi una luminaria que estaba medio floja, colgando de un perno. Obvio no podía sacar el teléfono ahí arriba, ¿no?, sería cometer una falta yo mismo. Dije "ahorita bajo y lo mando", pero justo bajé, me llamaron por radio por otra urgencia en un tablero que se había disparado y... se me fue, me olvidé por completo hasta la tarde.
>
> **Renzo:** Qué común es eso, cuando el trabajo te jala a otra cosa. ¿Y qué te pareció tener que tomar la foto?
>
> **Carlos:** Útil, muy útil. Sobre todo en mantenimiento... porque a veces tú reportas "falta tapa" o "cable sulfatado", pero con la foto el supervisor ya ve el tamaño, el modelo, qué pieza falta o qué repuesto hay que pedir a almacén, sin tener que caminar hasta el sitio primero. Ahorra bastante ida y vuelta.
>
> **Renzo:** ¿Qué harías distinto si tú diseñaras la pantalla?
>
> **Carlos:** Mmm... déjame pensar... primero, haría el botón de enviar un poco más grande y bien marcado, porque con el sol en campo a veces la pantalla no se ve bien, le das y no sabes si apretaste. Y otra cosa importante: que te salga un aviso bien claro si el reporte se quedó guardado en el teléfono cuando no hay internet... porque en zonas ciegas uno se queda con la duda de si se envió, si se quedó en cola o si se perdió.
>
> **Renzo:** Totalmente. Y fuera de la aplicación, Carlos, ¿qué otra cosa hace que alguien no reporte un peligro que vio?
>
> **Carlos:** La costumbre, Renzo. Ese es el peor enemigo en campo. Cuando pasas todos los días por el mismo pasillo y ves la misma rejilla floja o el mismo cable mal acomodado... ya te acostumbras, lo ves parte del paisaje. Dices "ah, eso siempre ha estado así y nunca ha pasado nada", y sigues de largo hasta que un día alguien se tropieza de verdad.

</details>

**Hallazgos**
- La app reemplazó la libreta de papel como constancia con foto, en menos de un minuto.
- La foto le ahorra al supervisor ir hasta el lugar para saber qué repuesto pedir.
- Con las manos ocupadas aplazó el reporte y lo olvidó: reportar "después" se pierde.
- Pide un botón de enviar más visible con sol y un aviso claro cuando el reporte queda guardado sin conexión.
- Barrera fuera de la app: la costumbre normaliza el peligro que se ve todos los días.

---

##### Entrevista ET4 — Pedro, ayudante de mantenimiento (`rapido`)

<details>
<summary>Transcripción</summary>

> **Renzo Villafuerte:** Hola Pedro, soy Renzo Villafuerte. Cuéntame de la última vez que reportaste con la app, ¿qué hiciste exactamente?
>
> **Pedro:** Qué tal, Renzo. Este... fue por una fuga de aceite cerca de la sala de compresores. Estaba pasando con unas herramientas y vi que ya se estaba haciendo un charco medio grande en el piso, bien resbaloso. Entré a la app, le saqué foto al charco y a la manguera de donde goteaba, escribí "fuga de aceite en compresor 2" y le di a enviar. Todo al toque, sin dar muchas vueltas.
>
> **Renzo:** ¿Te costó ubicar dónde presionar o fue directo?
>
> **Pedro:** No, fue bien directo, la verdad. Lo único que dudé un segundito fue si tomar la foto de cerca al charco o de lejos para que se vea qué compresor era, pero al final tomé una media abierta y puse el número en el texto.
>
> **Renzo:** Ya. ¿Y hubo alguna vez que quisiste reportar y no lo hiciste? ¿Qué te detuvo?
>
> **Pedro:** Sí, una vez en el fondo del almacén de repuestos... es que tenía el celular casi sin batería, creo que estaba en 5%, y esa esquina estaba bien oscura porque había un fluorescente quemado. Había unos fierros mal apoyados contra un estante. Quise tomar la foto y la cámara no enfocaba, no me dejaba prender el flash por la batería baja... salía todo negro. Me aburrí de intentar dos veces y cerré la app nomás.
>
> **Renzo:** ¿Y avisaste de otra forma después?
>
> **Pedro:** Sí, cuando salí le comenté al encargado de almacén que acomoden esos fierros y cambien el foco, pero en la app ya no quedó nada.
>
> **Renzo:** Qué fastidio. ¿Y qué te pareció tener que tomar la foto en general?
>
> **Pedro:** No, en general bien, porque así no tienes que redactar un testamento explicando qué viste. Una foto dice todo. El único tema es ese, que en zonas con poca luz o si tu cámara es media lenteja cuesta enfocar rápido y te hace perder tiempo.
>
> **Renzo:** ¿Qué harías distinto si tú diseñaras la pantalla?
>
> **Pedro:** Yo haría que apenas abras la aplicación ya salga la cámara lista, ¿no? Como algunas apps de fotos, sin tener que pasar por el menú principal y buscar el botón de nuevo reporte... abres, apuntas, tomas la foto, pones dos palabras y mandas.
>
> **Renzo:** Y fuera de la aplicación, Pedro, ¿qué otra cosa hace que alguien no reporte un peligro que vio?
>
> **Pedro:** El apuro, pues. A veces el jefe te está presionando para terminar un mantenimiento antes del cambio de turno o sacar la chamba rápido, y detenerte un rato a sacar el celular para reportar algo... se siente como si estuvieras perdiendo el tiempo o buscando parar, ¿no? Entonces sigues nomás.

</details>

**Hallazgos**
- El flujo fue directo; la única duda fue el encuadre de la foto.
- Abandonó un reporte porque la foto no salía con poca luz y batería baja: cuando la foto falla, el reporte no se envía.
- Propone que la aplicación abra directamente en la cámara.
- Barrera fuera de la app: la presión por terminar el trabajo hace que reportar se sienta como perder tiempo.

---

##### Entrevista ET5 — María, operaria de planta (`largo`)

<details>
<summary>Transcripción</summary>

> **Renzo Villafuerte:** Hola María, soy Renzo Villafuerte. Gracias por tu tiempo. Cuéntame de la última vez que reportaste con la app, ¿cuánto te tomó más o menos?
>
> **María:** Hola Renzo. A ver... la última vez reporté un derrame de agua que salía de una tubería cerca de la máquina 4. Mmm... me habrá tomado unos cuatro o cinco minutos, creo, capaz un poquito más. Es que tuve que detenerme a leer varias opciones del formulario que, la verdad, no entendía muy bien y no quería marcar cualquier cosa.
>
> **Renzo:** ¿Y dónde hiciste el reporte? ¿Ahí mismo al lado de la máquina?
>
> **María:** No, me aparté un poquito al pasadizo porque con el ruido de las inyectoras no me concentraba para leer tantas opciones en la pantalla chiquita.
>
> **Renzo:** Entiendo. ¿Qué parte del formulario te resultó más pesada?
>
> **María:** Esa parte donde te pide elegir... ¿cómo decía? Categoría del peligro, y abajito Severidad, creo que era. Yo no soy ingeniera de seguridad, pues, Renzo... ahí salían nombres que uno no usa todos los días. Y en Severidad, yo no sé si un charco de agua es severidad baja, media o alta... para mí si alguien se resbala y se golpea la cabeza es alto, pero capaz para el ingeniero es bajo. Me daba cosa marcarlo mal y que luego me digan que exageré.
>
> **Renzo:** Claro, te genera duda y te frena. ¿Y dejaste algún reporte a medias? ¿Por qué?
>
> **María:** Uy, sí... dos veces me pasó. Una porque justo sonó la alarma de cambio de turno y yo seguía ahí peleando con las opciones de arriba, así que cerré todo para entregar mi puesto... y otra vez porque ya había subido la Foto y pensé que ahí acababa, pero bajé y vi que igual me pedía escribir toda la Descripción, y como me llamaron de la línea ya no me dio tiempo y lo dejé botado.
>
> **Renzo:** O sea, al subir la foto sentías que el trabajo principal ya estaba hecho.
>
> **María:** ¡Claro! Si en la foto se veía clarito el problema, ¿para qué tengo que ponerme a escribir un párrafo explicando lo mismo?
>
> **Renzo:** ¿Qué campos te parecieron innecesarios entonces?
>
> **María:** Esos dos que te dije primero: Severidad y Categoría del peligro. O sea, yo mando la foto, marco el Área si quieres, y que el supervisor de seguridad lo clasifique cuando la vea en su oficina, ¿no? Uno en planta no está pensando en categorías en ese momento.
>
> **Renzo:** Muy claro, María. Y fuera de la aplicación, ¿qué otra cosa hace que alguien no reporte un peligro que vio?
>
> **María:** El miedo a que el jefe de turno te llame la atención... porque si dejas tu puesto para ir a reportar o si paras la línea de producción por algo que viste, a veces se molestan, te ponen mala cara y te dicen que por qué paraste por algo "chiquito", que la meta del turno se atrasa.

</details>

**Hallazgos**
- El reporte le tomó entre 4 y 5 minutos y tuvo que apartarse de su puesto para completarlo.
- No sabe elegir la Categoría del peligro ni la Severidad, y teme clasificarlas mal.
- Dejó dos reportes a medias: uno por el cambio de turno y otro porque, después de la foto, aún le pedían la Descripción.
- Propone que la clasificación la haga el supervisor al revisar la foto.
- Barrera fuera de la app: temor a que el jefe de turno la reprenda por detener la línea.

---

##### Entrevista ET6 — Jorge, operario de logística (`largo`)

<details>
<summary>Transcripción</summary>

> **Renzo Villafuerte:** Hola Jorge, soy Renzo Villafuerte. Cuéntame de la última vez que reportaste con la aplicación, ¿cuánto te tomó?
>
> **Jorge:** Hola Renzo. Eh... fue por una puerta de carga del muelle que no cerraba bien, se quedaba trabada a la mitad y hacía un ruido feo al bajar. Me habré demorado unos cuatro minutos... casi todo el rato buscando qué marcar en las listas desplegables y escribiendo ahí en el celular.
>
> **Renzo:** ¿Por qué te demoraste tanto en las listas? ¿Qué parte del formulario te resultó más pesada?
>
> **Jorge:** Las listas desplegables, definitivamente. Para elegir el Área todavía, porque uno conoce su zona, aunque igual había que bajar buscando el nombre exacto. Pero en Categoría del peligro... pucha, tuve que bajar y revisar varias opciones con nombres bien técnicos hasta atinarle a una que más o menos sonara parecida a una puerta malograda. Al final marqué una medio al tanteo porque ya me estaba demorando mucho.
>
> **Renzo:** Ya, o sea terminaste eligiendo la que te sonó más cercana para poder avanzar.
>
> **Jorge:** Sí, tal cual, no te voy a mentir. Si me pongo a pensar cuál es la correcta exactamente, me quedo diez minutos parado.
>
> **Renzo:** ¿Y dejaste reportes a medias alguna vez? ¿Por qué?
>
> **Jorge:** Sí, una vez me pasó. Justo estaba llenando la Descripción de una rampa que estaba medio suelta y me llamó mi supervisor por la radio para que descargue un camión urgente... bloqueé el celular al toque para atenderlo, me fui a hacer la descarga y cuando volví como a la media hora, ya me había olvidado y la pantalla se había reiniciado, así que no retomé el formulario.
>
> **Renzo:** Claro, si el formulario es largo y te interrumpen, se pierde. ¿Qué campos te parecieron innecesarios?
>
> **Jorge:** Mmm... Tipo de reporte y Severidad. O sea, si ya estoy subiendo la Foto y poniendo una línea corta en Descripción diciendo qué pasó, ahí ya se entiende clarito si es una condición, un acto y qué tan grave está, ¿para qué marcar todo de nuevo en cajitas aparte?
>
> **Renzo:** Y fuera de la aplicación, Jorge, ¿qué otra cosa hace que alguien no reporte un peligro que vio?
>
> **Jorge:** Cuando el problema lo causó un compañero cercano, pues. Por ejemplo, si alguien dejó mal estacionada la estoca o no se puso el casco... prefieres acercarte y avisarle en privado nomás, entre patas, para no meterlo en problemas con Seguridad o que le caiga una amonestación de Recursos Humanos.

</details>

**Hallazgos**
- Unos 4 minutos, la mayor parte en las listas desplegables.
- Eligió la Categoría del peligro "al tanteo" para poder avanzar: el dato de clasificación pierde confiabilidad.
- Abandonó un reporte tras una interrupción, porque el formulario no conservó lo que había llenado.
- Considera redundantes el Tipo de reporte y la Severidad cuando ya hay foto y descripción.
- Barrera fuera de la app: prefiere avisar en privado a un compañero antes que exponerlo a una sanción.

---

##### Entrevista ET7 — Miguel, soldador en taller (`largo`, desde la web)

<details>
<summary>Transcripción</summary>

> **Renzo Villafuerte:** Hola Miguel, soy Renzo Villafuerte. Cuéntame de la última vez que reportaste, ¿cuánto te tomó?
>
> **Miguel:** Qué tal, Renzo. A ver... yo lo hice desde la computadora que está en la oficina del taller, porque en mi puesto de soldadura no puedo estar sacando el celular con los guantes y las chispas. Reporté una manguera de gas que tenía una grieta cerca de la válvula. Me tomó sus seis minutos fácil... porque yo escribo lento en el teclado, pues, y el formulario ese en la web te pide varios pasos.
>
> **Renzo:** ¿Y cómo hiciste con la foto si lo llenaste en la computadora?
>
> **Miguel:** Ah, tuve que tomar la foto primero con mi celular, pasármela y subirla ahí, o sea, otro paso más todavía. Bueno, eso no me quejo tanto porque yo elegí hacerlo en la PC, pero el formulario en sí era bien largo.
>
> **Renzo:** Entiendo. ¿Qué parte del formulario te resultó más pesada?
>
> **Miguel:** Tener que llenar la Descripción y aparte estar poniendo la Ubicación y el Área por separado... me confundía un poco, sentía que estaba repitiendo dónde era el problema dos o tres veces, ¿no? Pongo el Área "Taller de soldadura", luego en Ubicación otra vez tengo que escribir "mesa 3 del taller de soldadura", y luego en Descripción de nuevo "en la mesa 3 hay una manguera...". Mucha vuelta para decir una sola cosa.
>
> **Renzo:** Claro, se sentía repetitivo. ¿Y dejaste reportes a medias? ¿Por qué?
>
> **Miguel:** Un par de veces, sí. Es que abres el formulario, ves tantos cuadritos que llenar antes de llegar al botón de enviar... te desanimas, pues. Una vez vi un esmeril sin guarda, abrí la pantalla y dije "uy, hasta llenar todo esto pierdo diez minutos", mejor cerré y fui directo a avisarle de boca al encargado del taller, más rápido y en dos segundos ya lo había sacado de servicio.
>
> **Renzo:** ¿Qué campos te parecieron innecesarios?
>
> **Miguel:** Categoría del peligro y Severidad... esos dos de frente. Y si ya elegí el Área, el campo de Ubicación sobra si igual lo voy a explicar en la Descripción. Uno en taller solo quiere avisar qué está fallando antes de que pase un accidente; ya clasificar qué categoría es o qué tan severo es, eso es chamba del área de Seguridad.
>
> **Renzo:** Totalmente entendible. Y fuera de la aplicación, Miguel, ¿qué otra cosa hace que alguien no reporte un peligro que vio?
>
> **Miguel:** La desconfianza, Renzo. A veces los jefes, aunque digan que la seguridad es primero, en el fondo piensan que si reportas mucho es porque eres problemático, quejoso, o porque estás buscando excusas para parar y no trabajar... y uno con años acá ya sabe cómo es, nadie quiere quedar mal ni ponerse en la mira.

</details>

**Hallazgos**
- Reportó desde la web porque en su puesto no puede usar el celular; le tomó unos 6 minutos y tuvo que pasar la foto del celular a la computadora.
- Percibe como repetidos el Área, la Ubicación y la Descripción.
- Abandonó reportes solo por la cantidad de campos visibles antes del botón de enviar.
- Considera que la Categoría del peligro y la Severidad son tarea del área de Seguridad.
- Barrera fuera de la app: reportar mucho lo hace ver como "problemático" ante los jefes.

---

##### Entrevista ET8 — Rosa, operaria de empaque (`largo`)

<details>
<summary>Transcripción</summary>

> **Renzo Villafuerte:** Hola Rosa, soy Renzo Villafuerte. Cuéntame de la última vez que reportaste con la app, ¿cuánto te tomó?
>
> **Rosa:** Hola Renzo. Este... fue por una faja transportadora de la línea 2 que hacía un ruido bien raro, como un chillido de metal, y vibraba feo, parecía que se iba a trabar en cualquier rato. Me habrá tomado unos cinco minutos, más o menos, porque me trabé al final antes de enviarlo.
>
> **Renzo:** ¿Por qué te trabaste al final? ¿Qué parte del formulario te resultó más pesada?
>
> **Rosa:** Que casi todo es obligatorio y uno no se da cuenta hasta el final. Yo llené rápido lo que entendí —puse el Área, subí la Foto, escribí en Descripción lo de la faja—, le di al botón de enviar y... ¡pum!, no me dejó mandar. Me salió error porque me había faltado marcar Tipo de reporte y Severidad. Tuve que subir toda la pantalla de nuevo a buscar qué era lo que faltaba, elegir apurada y volver a bajar. Bien pesado, de verdad.
>
> **Renzo:** Qué frustrante cuando ya crees que terminaste y te regresa arriba. ¿Dejaste reportes a medias por eso o por otra razón?
>
> **Rosa:** Sí, dejé uno a medias... habían dejado unas cajas grandes de cartón tapando justo el extintor de la salida. Empecé a abrir el formulario, vi todo lo que había que llenar otra vez y dije "ay no, mejor muevo las cajas yo misma en diez segundos" en vez de pasarme cinco minutos peleando con el celular.
>
> **Renzo:** Claro, lo resolviste tú misma. Pero entonces Seguridad nunca se enteró de que alguien dejó esas cajas ahí.
>
> **Rosa:** Exacto, nadie se enteró... pero es que da flojera llenar tantos campos por algo que puedes mover con tus propias manos más rápido.
>
> **Renzo:** ¿Qué campos te parecieron innecesarios?
>
> **Rosa:** A ver... Tipo de reporte, Categoría del peligro y Severidad. Para mí esos tres sobran completamente. Con elegir el Área, tomar la Foto y poner una cosita corta en Descripción ya debería alcanzar y sobrar.
>
> **Renzo:** Y fuera de la aplicación, Rosa, ¿qué otra cosa hace que alguien no reporte un peligro que vio?
>
> **Rosa:** Dos cosas, creo yo. Primero, cuando sientes que no sirve de nada, pues, porque reportas algo y nunca te avisan si lo arreglaron o si alguien siquiera lo leyó... y segundo, cuando el ritmo de producción está tan fuerte que las cajas no dejan de bajar y nadie quiere detenerse ni un minuto porque si paras tú, se acumula todo atrás.

</details>

**Hallazgos**
- Unos 5 minutos; los campos obligatorios faltantes solo se señalan al intentar enviar.
- Prefirió resolver ella misma un peligro antes que reportarlo, y Seguridad nunca se enteró de que el extintor estuvo obstruido.
- Considera innecesarios el Tipo de reporte, la Categoría del peligro y la Severidad.
- Barreras fuera de la app: no recibir aviso de si su reporte se atendió, y el ritmo de producción.

---

**Consolidado de hallazgos**

| Hallazgo | Entrevistas | Qué informa | Decisión que sugiere |
|---|---|---|---|
| El reporte con la variante `rapido` se declara en menos de un minuto; con la `largo`, entre 4 y 6 minutos | ET1–ET4 frente a ET5–ET8 | HW01 y supuesto A1 | Apoyo cualitativo a la fricción como barrera; la decisión sigue dependiendo del resultado cuantitativo del piloto (8.4.1) |
| Abandono del formulario largo por interrupciones, cambio de turno o cantidad de campos | ET5, ET6, ET7, ET8 | HW01 y métrica M07 | Medir la tasa de finalización (M07) al instrumentar `reporte_iniciado` |
| La Categoría del peligro y la Severidad no se saben elegir y se marcan "al tanteo" | ET5, ET6, ET7, ET8 | Calidad del dato del formulario largo | Que la clasificación la haga el supervisor al revisar el hallazgo |
| La foto se valora como reemplazo de la descripción escrita | ET1, ET2, ET3, ET4, ET5 | HW06 y vacío K4 | Mantener la foto en las condiciones inseguras |
| La foto obligatoria frena el reporte de actos de compañeros y falla con poca luz o batería baja | ET2, ET4 | HW06 y EXP-09 | Evaluar la foto opcional para actos inseguros de terceros, junto con el reporte anónimo (US116) |
| No saben que el reporte sin señal se guarda y se envía después | ET1, ET3 | EXP-03 y historia US48 | Hacer visible el estado "guardado, se enviará al recuperar la señal" |
| Piden dictar la descripción por voz | ET1 | EXP-10 y US117 | Mantener EXP-10 en el backlog |
| No saben si su reporte se atendió | ET2, ET8 | TB05 y Q11 | Respalda priorizar el aviso de cierre al reportante (TB05) |
| Fuera de la app pesan el miedo a represalias o a exponer a un compañero | ET1, ET2, ET5, ET6, ET7 | Supuesto A3 y HW08 | Contradice A3: la fricción no es la única barrera; sube la prioridad de EXP-09 |
| Fuera de la app pesan la presión productiva y el apuro | ET1, ET4, ET5, ET8 | Supuesto A1 | Una barrera que el diseño del formulario no resuelve |
| La costumbre normaliza el peligro que se ve todos los días | ET3 | — | Insumo para la capacitación, fuera del alcance del producto |

**Lectura frente al guion.** La pregunta común (8.3.4.1, pregunta 5) se diseñó para buscar
evidencia en contra del supuesto A1. Cinco de los ocho entrevistados mencionan el miedo a
represalias o a exponer a un compañero, y cuatro la presión productiva. La fricción del formulario
explica por qué se abandona el formulario largo, pero no es la única barrera para reportar. Ese
resultado no se puede obtener del A/B, y es el que más cambia el Question Backlog: refuerza Q5
(reporte anónimo, EXP-09) y Q11 (aviso de cierre).

## 8.4. Experiment Aftermath & Analysis

### 8.4.1. Analysis and Interpretation of Results

**Fuente de los datos.** Los resultados provienen del panel "Experimento A/B" de la aplicación
web, ejecutada sobre la empresa de demostración que carga el comando `seed_demo`. Son datos
**generados**, no comportamiento real de trabajadores: sirven para verificar que la
instrumentación, la asignación y el cálculo funcionan de punta a punta, no para concluir sobre
la hipótesis de negocio. El propio panel lo declara (historia TB01).

**Resultados por variante**

| Variante | Usuarios | Reportes | Reportes por usuario | Desviación estándar | MTTR (h) |
|---|---|---|---|---|---|
| Formulario rápido (3-4 taps) | 2 | 37 | 18,50 | 2,12 | 92,26 |
| Formulario largo (10+ campos) | 4 | 35 | 8,75 | 0,96 | 93,19 |

**Prueba estadística**

| Indicador | Valor |
|---|---|
| Diferencia observada (rápido − largo) | +9,75 reportes por usuario |
| Error estándar (Welch) | 1,575 |
| Grados de libertad (Welch-Satterthwaite) | 1,21 |
| Valor crítico t (95 %, dos colas) | 8,52 |
| Intervalo de confianza al 95 % | [−3,66 ; 23,16] |
| Estadístico t / p-valor | 6,19 / 0,073 |
| Variación relativa | +111,43 % |
| Efecto esperado por la hipótesis | ≈ +100 % |
| ¿Se distingue del azar? (α = 0,05, dos colas) | No |

**Interpretación**

1. **No se rechaza H0-01.** El intervalo de confianza contiene el cero (p = 0,073), por lo que la
   diferencia observada no se distingue del azar. El +111,43 % supera la meta de la hipótesis,
   pero con dos sujetos esa cifra no es evidencia: el resultado no prueba que ambos formularios
   sean iguales ni que sean distintos.
2. **La muestra es insuficiente.** Las variantes tienen 2 y 4 operarios, muy por debajo del
   tamaño calculado en la sección 8.2.5 (12 por grupo). Con tan pocos sujetos la t de Welch
   tiene 1,21 grados de libertad y un valor crítico de 8,52, de modo que el intervalo es
   demasiado ancho para concluir.
3. **Se corrigieron dos errores de la medición.** El panel contaba como participante a un
   supervisor que había abierto el formulario (asignado a la variante rápida, sin reportes), en
   contra del criterio de inclusión de 8.2.4 ([sst-api#14](https://github.com/sst-peru/sst-api/pull/14)), y calculaba el intervalo con el 1,96 de la
   normal ([sst-api#15](https://github.com/sst-peru/sst-api/pull/15)). Con la aproximación normal el intervalo habría sido [6,66 ; 12,84] y habría
   declarado concluyente un resultado con dos sujetos: el error que este análisis debía evitar.
   Las cifras de esta sección son las corregidas; las versiones anteriores del informe reportaban
   3 y 4 usuarios, +40,95 % e intervalo [−8,66 ; 15,82].
4. **La métrica de control se mantiene estable.** El MTTR es prácticamente igual en ambas
   variantes (92,26 h y 93,19 h), así que el formulario rápido no empeora el tiempo de cierre
   de los hallazgos.
   Es una observación descriptiva: la prueba de no inferioridad de HW02 requiere el intervalo
   del MTTR con la muestra del piloto real.
5. **Hallazgo de instrumentación.** La columna "con foto" registra 0 en ambas variantes, aunque
   la hipótesis describe un formulario "con foto". Antes del piloto real hay que verificar si
   la carga de demostración no genera fotografías o si el evento no se está registrando.

**Decisión.** El experimento queda **no concluyente**. No se adopta el formulario rápido como
único flujo sobre la base de estos datos. Se mantiene la asignación aleatoria por usuario y se
ejecutará un piloto con usuarios reales durante la ventana de 14 días definida en la sección
8.2.5, hasta alcanzar el tamaño de muestra calculado. La infraestructura de medición queda
validada: la asignación es determinística, los reportes se atribuyen a la variante grabada en
cada reporte, solo cuentan los operarios activos y el intervalo usa la t de Welch.

**Lectura cualitativa: entrevistas To-Be (8.3.4.2)**

Las ocho entrevistas To-Be no forman parte de la prueba estadística: no provienen de un piloto
registrado en el sistema y el tiempo de reporte que mencionan es autodeclarado. Sirven para
explicar el porqué detrás del número y para orientar el piloto real.

| Aspecto | Variante `rapido` (ET1–ET4) | Variante `largo` (ET5–ET8) | Lectura |
|---|---|---|---|
| Tiempo declarado del último reporte | Menos de un minuto en los cuatro casos | Entre 4 y 6 minutos | Coherente con HW01, pero autodeclarado: no reemplaza a M01 |
| Reportes abandonados | Por falta de señal (ET1), manos ocupadas (ET3), foto fallida con poca luz (ET4) y temor a exponer a un compañero (ET2) | Por interrupciones, cambio de turno o cantidad de campos (ET5–ET8) | En `largo`, el abandono lo causa el formulario; en `rapido`, el contexto |
| Campos señalados como problema | Ninguno; piden dictado por voz, botones rápidos y cámara directa | Categoría del peligro y Severidad (los cuatro), Tipo de reporte (ET6, ET8) | La clasificación es la mayor fricción del formulario largo |
| Barreras fuera de la app | Miedo a represalias (ET1), falta de respuesta (ET2), costumbre (ET3) y apuro (ET4) | Temor al jefe (ET5), proteger a un compañero (ET6), estigma (ET7), falta de respuesta y ritmo (ET8) | La fricción no es la única barrera |

**Qué cambia y qué no.** Las entrevistas respaldan de forma cualitativa la hipótesis de fricción
(HW01) y explican el mecanismo: el formulario largo se abandona por las interrupciones y por
la clasificación que exige. No cambian la decisión estadística: el experimento sigue no
concluyente hasta el piloto real. Sí cambian el Question Backlog (8.4.2): cinco de ocho
entrevistados mencionan el miedo a represalias o a exponer a un compañero, lo que contradice el
supuesto A3, y dos (ET2 y ET8) señalan que nunca saben si su reporte se atendió.

### 8.4.2. Re-scored and Re-prioritized Question Backlog

Se recalifica el Question Backlog de la sección 8.1.4 con el mismo criterio (incertidumbre ×
costo de equivocarse; Alta/Alto = 3, Media/Medio = 2, Baja/Bajo = 1), incorporando lo aprendido
en el experimento, en las entrevistas de validación (6.3.2), en la evaluación heurística (6.3.3)
y en las entrevistas To-Be (8.3.4.2). Las entrevistas de 6.3.2 fueron simuladas y las To-Be no
se grabaron ni provienen de un piloto registrado, por lo que los cambios que dependen solo de
entrevistas se consideran provisionales hasta medirlos en el piloto real.

| Prioridad | ID | Pregunta | Incertidumbre | Costo de equivocarse | Puntaje anterior | Puntaje nuevo | Motivo del cambio |
|---|---|---|---|---|---|---|---|
| 1 | Q1 | Fricción del formulario | Alta | Alto | 9 | 9 | El experimento no fue concluyente y requiere piloto real. Las entrevistas To-Be lo apoyan de forma cualitativa (menos de un minuto frente a 4 a 6 minutos, autodeclarado), pero no sustituyen a M01 |
| 2 | Q4 | Captura frente a capacidad de cierre | Alta | Alto | 9 | 9 | Sin cambio; la evaluación heurística mostró que se puede cerrar sin responsable, lo que afecta la medición del cierre |
| 3 | Q3 | Foto obligatoria | Alta | Medio | 4 | 6 | Sube: el panel registra 0 reportes con foto, la entrevista E3 pide foto obligatoria al cerrar, y en las To-Be la foto obligatoria frenó el reporte de un acto inseguro (ET2) y falló con poca luz (ET4) |
| 4 | Q5 | Reporte anónimo | Alta | Medio | 3 | 6 | Sube: cinco de las ocho entrevistas To-Be mencionan el miedo a represalias o a exponer a un compañero (ET1, ET2, ET5, ET6, ET7), lo que contradice el supuesto A3. Como el reporte anónimo ya está implementado (US116), EXP-09 no requiere desarrollo |
| 5 | Q2 | Peso real del uso sin conexión | Media | Alto | 6 | 6 | Sin cambio en el puntaje. Hay reportes que llegan por sincronización offline y la entrevista E1 la pide; en las To-Be, ET1 y ET3 no sabían que el reporte sin señal se guarda, así que la medición debe incluir si el usuario lo intenta |
| 6 | Q11 | ¿Avisar al reportante del cierre aumenta su frecuencia de reporte? (nueva) | Alta | Medio | — | 6 | Surge de las entrevistas E1 y E4 y de la historia TB05; se refuerza con ET2 y ET8, que nunca saben si su reporte se atendió. Se mide una vez implementado TB05 |
| 7 | Q12 | ¿Que la clasificación (Categoría del peligro y Severidad) la haga el supervisor aumenta la finalización del reporte sin perder calidad del dato? (nueva) | Alta | Medio | — | 6 | Surge de las entrevistas To-Be: los cuatro participantes de la variante `largo` no saben clasificar o lo hacen "al tanteo" (ET5–ET8) |
| 8 | Q6 | Disposición a usar el celular personal | Media | Alto | 6 | 6 | Sin evidencia nueva; se mide en el piloto real |
| 9 | Q10 | Evidencia exportable como argumento de compra | Media | Alto | 6 | 6 | Sin cambio; las entrevistas a supervisores (E5 a E8 de 2.2) la mencionan, pero falta validarla con compradores |
| 10 | Q7 | Línea base del MTTR en papel | Alta | Medio | 4 | 6 | Sube: sin línea base, el MTTR de 92 h del panel no se puede comparar con el proceso actual |
| 11 | Q8 | Reporte por voz | Alta | Bajo | 3 | 3 | Sin cambio en el puntaje; ET1 pide dictar la descripción, pero es un solo caso |
| 12 | Q9 | Ranking de áreas por hallazgos cerrados | Media | Bajo | 4 | 2 | Baja: la matriz ética descarta indicadores punitivos y reduce el valor de responderla |

El backlog queda con doce preguntas: las diez de la sección 8.1.4, Q11, que surgió del
experimento y de las entrevistas de validación, y Q12, que surge de las entrevistas To-Be.

**Siguiente experimento.** Q1 se mantiene pendiente del piloto real. La siguiente pregunta a
experimentar es Q3, porque su instrumentación (registro de fotos) debe corregirse de todos modos
para Q1. Q5 sube al cuarto lugar y, como el reporte anónimo ya existe en el producto, EXP-09 puede
ejecutarse en el mismo piloto que EXP-06 sin desarrollo adicional.

## 8.5. Continuous Learning

### 8.5.1. Shareback Session Artifacts: Learning Workflow

La sesión de shareback reúne al equipo para compartir lo aprendido en el ciclo de
experimentación y decidir qué cambia en el producto y en el backlog.

| Campo | Detalle |
|---|---|
| Fecha | [dd/mm/2026] |
| Modalidad | [Presencial / Google Meet] |
| Participantes | Esquirva León Miguel Juan Diego, Mora Blas Diego Alonzo, Villafuerte Tapia Renzo Alonso |
| Insumos | Panel del experimento A/B (8.4.1), registro de entrevistas (6.3.2), evaluación heurística (6.3.3) y entrevistas To-Be (8.3.4.2) |

**Learning Workflow**

```mermaid
flowchart LR
    A[Question Backlog<br/>priorizado] --> B[Experiment Card]
    B --> C[Implementación To-Be<br/>y pipeline]
    C --> D[Ejecución y<br/>recolección de datos]
    D --> E[Análisis e<br/>interpretación]
    E --> F[Sesión de<br/>shareback]
    F --> G{¿Resultado<br/>concluyente?}
    G -- Sí --> H[Decisión de producto<br/>adoptar o descartar]
    G -- No --> I[Ajustar muestra o<br/>instrumentación]
    H --> J[Re-scoring del<br/>Question Backlog]
    I --> J
    J --> A
```

**Aprendizajes del ciclo**

| # | Aprendizaje | Evidencia | Confianza | Acción |
|---|---|---|---|---|
| 1 | La infraestructura del experimento funciona de punta a punta: asignación determinística, atribución por reporte e intervalo de confianza | Panel del experimento (8.4.1) | Alta | Mantenerla para el piloto real |
| 2 | Con menos de 20 usuarios por variante no es posible concluir | Intervalo [−3,66 ; 23,16] con 2 y 4 operarios | Alta | No decidir sobre Q1 hasta alcanzar el tamaño de muestra de 8.2.5 |
| 3 | La métrica "reportes con foto" no se está registrando o no hay datos | 0 reportes con foto en ambas variantes | Media | Revisar la instrumentación antes del piloto |
| 4 | El formulario rápido no perjudica el tiempo de cierre | MTTR 92,26 h frente a 93,19 h | Media | Mantener MTTR como métrica de control |
| 5 | Los usuarios esperan ser avisados cuando su reporte avanza | Entrevistas E1 y E4 (6.3.2, simuladas) y ET2 y ET8 (8.3.4.2) | Media | Implementar TB05 en el Sprint 4 y medir su efecto (Q11) |
| 6 | Mostrar la variante del experimento puede sesgar al usuario | Evaluación heurística, problema 5 | Media | Ocultar la variante en la interfaz |
| 7 | La fricción no es la única barrera: pesan el miedo a represalias o a exponer a un compañero y la presión productiva | Cinco de ocho entrevistas To-Be mencionan el miedo (ET1, ET2, ET5, ET6, ET7) y cuatro la presión (ET1, ET4, ET5, ET8) | Media | Subir Q5 y ejecutar EXP-09 con el reporte anónimo que ya existe (US116) |
| 8 | En el formulario largo, la clasificación es la mayor fricción y se llena "al tanteo" | ET5, ET6, ET7 y ET8 | Media | Agregar Q12 al backlog e instrumentar `reporte_iniciado` para medir el abandono (M07) |
| 9 | Los usuarios no saben que el reporte sin señal se guarda y se envía después | ET1 y ET3 | Media | Hacer visible el estado de envío (US48) antes de medir EXP-03 |
| 10 | Las entrevistas sin piloto registrado no pueden contrastar una hipótesis | Ninguna de las ocho entrevistas To-Be tiene uso registrado en el sistema | Alta | Hacer el piloto real con cuentas propias, para que entrevistas y datos describan a las mismas personas |

**Decisiones**

1. Q1 continúa pendiente del piloto real; no se cambia el formulario por defecto.
2. Se corrige la instrumentación de fotos y se oculta la variante del experimento antes del piloto.
3. Se planifica el To-Be Sprint Backlog (sección 8.3.3.1) y se incorpora Q11 al Question Backlog (8.4.2).
4. Q5 sube en el backlog y EXP-09 se ejecuta junto con EXP-06 en el piloto, porque el reporte anónimo ya está implementado.
5. Se incorpora Q12 al backlog: evaluar que la clasificación del hallazgo la haga el supervisor y no el operario.

## 8.6. To-Be Software Platform Pre-launch

### 8.6.1. About-the-Product Intro Video

**Estado:** guion preparado; el enlace de la grabación se incorpora al publicarla. A diferencia
del video de la sección 5.3, que recorre el flujo principal del producto, este video presenta
el producto como resultado del ciclo de experimentación: qué se quería averiguar, qué se
construyó para medirlo y qué se decidió con lo medido. Duración prevista: entre dos y tres
minutos.

| Tiempo orientativo | Contenido | Evidencia visible |
|---|---|---|
| 00:00–00:20 | El problema: el operario no reporta porque reportar le cuesta | Contexto de campo y el formulario largo de diez campos |
| 00:20–00:50 | La pregunta: ¿un formulario de tres pasos aumenta los reportes? (Q1) | Experiment Card EXP-01 y su hipótesis HW01 |
| 00:50–01:30 | El producto To-Be: el operario reporta en tres pasos, incluso sin señal | Formulario rápido en Android y sincronización al recuperar la red |
| 01:30–02:15 | Cómo se mide: el panel del experimento con su intervalo de confianza | Aviso de datos de demostración (TB01) e intervalo al 95 % (TB02) |
| 02:15–02:45 | Qué se decidió y qué sigue | Resultado no concluyente, piloto real con 24 participantes y aviso de cierre al reportante (TB05) |

| Campo | Valor |
|---|---|
| Enlace |  |
| Duración |  |
| Versiones mostradas | `sst-api` `4645cde`, `sst-web` `9241253`, `sst-mobile` `c07622c` como mínimo |

El video muestra los datos de `seed_demo` declarados como datos de demostración y no presenta
el +111,43 % del panel como un resultado del experimento.

### 8.6.2. Resumen usando Gees Framework

El framework resume el plan de salida al mercado de Resguardo en cuatro etapas. Cada etapa se
apoya en algo que el informe ya validó o en una pregunta del Question Backlog que falta
responder, para que el plan no prometa más de lo que el producto puede sostener.

| Etapa | Qué se hace | En qué se apoya | Métrica de avance | Pregunta abierta |
|---|---|---|---|---|
| **Go to market** | Entrar por el canal de las consultoras de SST, que atienden a varias empresas medianas y sufren la consolidación manual de registros, con un modelo de referidos en lugar de venta directa. Producto mínimo: captura en campo, gestión del hallazgo y evidencia exportable | Estrategia 4 frente a competidores (2.1.2) y supuestos de negocio del Lean UX (1.2.2.2) | Empresas activas por consultora aliada | Q10: ¿la evidencia exportable es lo que decide la compra? (EXP-05) |
| **Engage** | Lograr que el operario reporte desde el primer día: formulario rápido, operación sin conexión y aviso cuando su hallazgo se cierra, para que vea que su reporte sirvió | Hipótesis Lean UX H1 y H2; historia TB05 | M01 reportes por usuario, M08 tasa de adopción | Q1 (EXP-01, piloto real), Q6 (EXP-04) y Q11 |
| **Expand** | Ampliar el uso dentro de cada empresa cliente: módulos de accidentes, capacitación, mapa de riesgos y documentos del SGSST, planificados en los Sprints 2 y 3, y después el monitoreo de agentes y la gestión de contratistas del Sprint 4, que la competencia sí cubre | Épicas EP11 a EP16 del Product Backlog | Módulos activos por empresa | Q4: ¿el equipo de SST puede atender más reportes sin que suba el MTTR? (EXP-02) |
| **Sustain** | Sostener la renovación con el cumplimiento normativo recurrente de la Ley N° 29783: inspecciones, comité y registros obligatorios que se repiten todos los años. Suscripción mensual escalonada por número de trabajadores, sin penalizar de forma lineal a las empresas con más personal | Matriz de Evaluación Ética y de Impacto (dimensión económica) e historia US108 | M02 MTTR, M03 cumplimiento de inspecciones y renovación de la suscripción | Precio de la suscripción: el rango todavía no está definido (2.1.1) |

**Lo que el plan no asume.** El experimento de Q1 todavía no es concluyente (8.4.1). Por eso la
etapa Engage no presenta el formulario rápido como un hecho comprobado: es la hipótesis que el
piloto real debe confirmar antes de usarla como argumento de venta.

## Matriz de Evaluación Ética y de Impacto

La matriz permite demostrar la capacidad de reconocer las responsabilidades éticas y
profesionales, y emitir juicios informados considerando el impacto de la solución de ingeniería
de software. Busca evitar el "sentido mercenario de la ingeniería" —donde solo se busca lograr
un fin contratado sin cuestionarse el fin en sí mismo— y evidenciar pensamiento crítico.

| Dimensión / Criterio a Evaluar | Identificación de Riesgos e Impactos (Positivos y Negativos) | Evaluación del Impacto (¿A quién afecta y cuál es la magnitud?) | Estrategias de Mitigación y Acciones de Diseño |
|---|---|---|---|
| **1. Salud Pública y Seguridad** | *Positivo:* acortar el tiempo entre la detección de un peligro y su corrección reduce la exposición al riesgo de todos los trabajadores del frente.<br><br>*Negativo:* si la empresa usa el sistema como sustituto de la inspección presencial, podría reducirse la supervisión en campo. Un registro digital ordenado puede dar una falsa sensación de control mientras el peligro sigue existiendo. | *Afectados:* trabajadores de campo, con riesgo físico grave. La magnitud es alta: un peligro no corregido puede causar una lesión incapacitante o la muerte. | El cierre del hallazgo exige describir la acción correctiva aplicada, no basta marcarlo como resuelto. El tablero expone los hallazgos críticos abiertos y las inspecciones vencidas, de modo que el incumplimiento sea visible y no quede enterrado. En la documentación del producto se establece explícitamente que el sistema no reemplaza la inspección presencial. |
| **2. Inclusión y Accesibilidad** | *Negativo:* la aplicación requiere un teléfono Android propio con cámara y espacio de almacenamiento. Un trabajador sin ese equipo queda excluido del canal principal de reporte. La interfaz asume alfabetización funcional y visión adecuada.<br><br>*Positivo:* el flujo por iconos y pocos toques baja la barrera frente a un formulario en papel denso. | *Afectados:* trabajadores de menores ingresos, trabajadores mayores y personas con discapacidad visual o baja alfabetización. La exclusión no es menor: quien no puede reportar queda sin voz en el sistema de seguridad que lo protege. | Se mantiene el reporte desde la web para que cualquier equipo compartido de la empresa sirva como canal alternativo, y el registro por parte del supervisor a nombre del trabajador. Objetivos táctiles de 48 dp, textos cortos y descripción opcional. *Acciones pendientes:* verificar compatibilidad con TalkBack, y evaluar el reporte por voz (idea I4) para quien trabaja con guantes o no lee con fluidez. |
| **3. Impacto Social y Cultural** | *Negativo, y es el riesgo más serio del producto:* el registro de "actos inseguros" identifica por nombre a quien comete la falta. Mal usado, el sistema se convierte en una herramienta de vigilancia y sanción entre compañeros, deteriora la confianza en la cuadrilla y desincentiva el reporte por temor a represalias.<br><br>*Positivo:* da voz formal y trazable al trabajador, que hoy depende de que su aviso verbal sea recordado. | *Afectados:* la relación entre trabajadores y con sus supervisores; la cohesión de la cuadrilla. Magnitud alta, porque determina si el sistema se usa o se sabotea. | El modelo registra quién reporta y qué se reportó, pero el producto no expone rankings individuales de faltas ni indicadores punitivos por persona. Se implementó la idea I2 como historia US116: el reporte anónimo opcional para actos inseguros de terceros guarda la identidad del autor, pero no la muestra al supervisor ni al comité. Su efecto sobre el reporte se mide en EXP-09. La pregunta común de la entrevista 8.3.4.1 está diseñada específicamente para detectar si el temor a represalias está operando. |
| **4. Impacto Económico** | *Positivo:* reduce el costo administrativo de consolidar registros y la exposición a multas, lo que para una empresa mediana puede ser significativo.<br><br>*Negativo:* un modelo de suscripción por número de trabajadores encarece la herramienta justo para las empresas con más personal y menos margen, que suelen ser las de mayor riesgo. Quedarían fuera las que más lo necesitan. | *Afectados:* pequeñas y medianas empresas peruanas y sus trabajadores. La consecuencia de excluirlas por precio es que el beneficio de seguridad se concentra en quienes ya pueden pagarlo. | Escalonamiento del precio que no penalice linealmente el número de trabajadores, y evaluación de un plan gratuito acotado para empresas por debajo del umbral de comité (20 trabajadores), que son las de menor capacidad de pago. Se deja constancia de que el diseño comercial es una decisión con consecuencias sobre la seguridad de terceros, no solo sobre los ingresos. |
| **5. Impacto Ambiental (Antrópico)** | *Positivo:* sustituye formatos en papel de uso intensivo y evita desplazamientos para consolidar información.<br><br>*Negativo:* el almacenamiento de fotografías a resolución completa multiplica el consumo de almacenamiento y el tráfico de datos, con su correlato energético; además consume el plan de datos del trabajador. | *Afectados:* el medio ambiente por el consumo de cómputo y almacenamiento; y el bolsillo del trabajador, que paga sus propios datos. | Comprimir las imágenes en el dispositivo antes de subirlas y sincronizar preferentemente por Wi-Fi cuando esté disponible. Definir una política de retención que conserve el registro obligatorio y descarte las imágenes de hallazgos cerrados y verificados pasado el plazo legal de conservación. |
| **6. Enfoque Global** | *Negativo:* el sistema almacena datos personales sensibles —DNI, fotografía del lugar de trabajo, geolocalización precisa del trabajador en el momento del reporte— que, alojados en infraestructura de terceros en el extranjero, quedan sujetos a legislaciones distintas de la peruana.<br><br>*Positivo:* la arquitectura basada en un API estándar facilita la adaptación a la normativa de otros países de la región. | *Afectados:* la privacidad de todos los trabajadores registrados. La geolocalización asociada a una persona identificada permite inferir dónde estuvo y cuándo. | Cumplimiento de la Ley N° 29733 de Protección de Datos Personales: finalidad declarada, consentimiento informado y derecho de acceso y rectificación. La ubicación es opcional y se solicita en el momento de tomar la foto, no al abrir la aplicación; si el trabajador la niega, el reporte se envía igual. Se registra en el SLA la ubicación de los servidores y la política de retención. |
| **7. Revelación de Peligros y Responsabilidad** | *Riesgo identificado durante el desarrollo:* el endpoint de registro público aceptaba el campo de rol, de modo que cualquiera podía registrarse como supervisor y cerrar sus propios hallazgos, rompiendo la separación de responsabilidades que la ley exige.<br><br>*Riesgo conocido y no resuelto:* los tokens de sesión se almacenan en `localStorage` en la aplicación web, lo que los expone ante un ataque XSS. | *Afectados:* la integridad de todo el registro de seguridad de la empresa, y con ella la validez de la evidencia ante una fiscalización. | La vulnerabilidad de escalada de privilegios se corrigió y se cubrió con una prueba automatizada que impide su regresión (`test_el_registro_publico_no_permite_elegir_rol`). El riesgo de `localStorage` se documenta explícitamente como deuda técnica en la sección 6.2.1.2, con la mitigación identificada —mover el refresh token a una cookie `httpOnly`— en lugar de omitirlo. Conforme al código de ética del ingeniero, ambos se revelan en este informe aun cuando exhibirlos no favorezca la presentación del trabajo. |

---

# Conclusiones


## Conclusiones y recomendaciones

**Sobre el problema y el producto.** Resguardo nació de una observación concreta: en el frente
de trabajo el peligro se detecta, pero no se reporta o se reporta tarde, y lo que se reporta en
papel no deja trazabilidad. El producto cubre el ciclo completo que exige la Ley N° 29783 —captura
del hallazgo en campo, gestión hasta su cierre, matriz IPERC, EPP, inspecciones, comité y
evidencia exportable— con un API, un panel web y una aplicación Android. Lo que el informe todavía
no puede afirmar es que Resguardo reduzca los accidentes, el MTTR o el abandono del reporte:
para eso faltan las mediciones con usuarios reales que el Capítulo VIII deja diseñadas.

**Sobre la arquitectura y la paridad entre plataformas.** Concentrar la lógica de negocio en un
único API REST consumido por ambos clientes fue la decisión más consecuente del proyecto: las
reglas de permisos, de cierre y del experimento viven en un solo lugar. Compartir el backend
garantiza la consistencia de las reglas, pero no la de las interfaces. La aplicación web es hoy
el cliente más completo; la aplicación Android cubre la captura sin conexión, la sincronización
y las pantallas de gestión integradas en el último corte, y su paridad de detalle con la web
todavía debe verificarse pantalla por pantalla.

**Sobre el diseño para el contexto real de uso.** La operación sin conexión no es una
funcionalidad adicional sino una condición de existencia del producto. Un sistema de reporte de
peligros que exige conectividad no sirve en una obra o en una mina, que es exactamente donde los
peligros son mayores. La consecuencia técnica —guardar localmente antes de intentar el envío, e
identificar cada reporte con un UUID generado en el dispositivo para que el reintento no
duplique— nace de una restricción del dominio, no de una preferencia de ingeniería.

**Sobre la separación de responsabilidades y la seguridad.** El registro público ya no permite
elegir el rol: quien se registra entra siempre como operario, y la prueba
`test_el_registro_publico_no_permite_elegir_rol` impide que el error vuelva. Quedan dos riesgos
conocidos que el informe declara en lugar de ocultar. La búsqueda por UUID que hace idempotente
la sincronización no filtra por empresa, de modo que un reintento podría devolver un reporte de
otra empresa con el mismo identificador. Y los tokens de la aplicación web se guardan en
`localStorage`. Ambos deben corregirse antes de cualquier uso en producción.

**Sobre la medición como parte del producto.** Instrumentar el experimento dentro del propio
modelo de datos, en lugar de delegarlo a una herramienta de analítica externa, resultó coherente
con el contexto de uso: los eventos de una herramienta externa se pierden justamente cuando no
hay conectividad. El costo es un campo adicional en la tabla de reportes; el beneficio es que el
dato del experimento es tan confiable como el dato operativo.

**Sobre el ciclo de experimentación.** El Capítulo VIII convirtió supuestos del equipo en diez
preguntas priorizadas, diez Experiment Cards y nueve hipótesis con su hipótesis nula, su prueba
estadística y su regla de decisión. La primera, Q1, se ejecutó sobre los datos de demostración
y el resultado es **no concluyente**: el formulario rápido muestra un +111,43 % de reportes por
usuario, pero con 2 y 4 operarios el intervalo de confianza al 95 % (t de Welch) va de −3,66 a
+23,16 y contiene el cero. El
ciclo no confirmó la hipótesis, pero sí validó que la medición funciona de punta a punta, y eso
es lo que permite ejecutar el piloto real con confianza en el dato.

**Sobre lo que dicen los usuarios.** Las ocho entrevistas To-Be agregaron lo que el número no
podía dar. Quienes usaron el formulario rápido declaran reportar en menos de un minuto; quienes
usaron el largo, entre cuatro y seis minutos, y lo abandonan por interrupciones y porque no saben
clasificar el peligro ni su severidad. Pero la fricción no es la única barrera: cinco de los
ocho mencionan el miedo a represalias o a exponer a un compañero, y cuatro la presión por no
detener el trabajo. Eso contradice el supuesto A3 y cambia el orden del trabajo: reducir la
fricción es necesario, pero no suficiente, y el reporte anónimo y el aviso de cierre pesan tanto
como el formulario. Estas entrevistas no se grabaron ni provienen de un piloto registrado, así
que orientan el siguiente ciclo, pero no reemplazan su medición.

**Sobre el rigor experimental y sus límites.** El cálculo de tamaño de muestra determinó que se
requieren 24 participantes para detectar, con significancia del 5 % y potencia del 80 %, el
efecto que la hipótesis afirma. Ese número es la conclusión metodológica más importante del
trabajo, porque define cuándo un resultado es interpretable y cuándo no. Un experimento
ejecutado con seis participantes solo podría detectar efectos superiores al 232 %: un resultado
no significativo en esas condiciones no refuta nada. Por la misma razón, el panel del
experimento muestra ahora el intervalo de confianza y declara los datos de demostración (TB01 y
TB02): un número sin su incertidumbre afirma más de lo que se sabe.

**Recomendaciones para la continuidad del producto**

1. Ejecutar el piloto real de EXP-01 con los 24 participantes que el cálculo exige, junto con
   EXP-03, y entrevistar a los participantes al cierre (8.3.4) antes de decidir el formulario
   por defecto.
2. Completar en la aplicación Android el aviso de cierre al reportante (TB05) y la notificación
   de hallazgos críticos (TB04), que ya funcionan en el API y en la web, y configurar el
   proveedor de push: la ausencia de consecuencia visible es una causa central del abandono del
   reporte, y el operario está en el celular, no en el panel.
3. Medir el efecto del aviso de cierre sobre la frecuencia de reporte (Q11) en el mismo piloto
   real, ahora que el registro de auditoría de exportaciones (TB03) y el resto del Sprint 4 ya
   están implementados.
4. Filtrar por empresa la búsqueda por UUID de la sincronización y mover el refresh token a una
   cookie `httpOnly` antes de cualquier uso en producción.
5. Completar el pipeline hasta el despliegue automatizado y publicar la landing page, que hoy no
   tienen URL acreditada.
6. Corregir el registro de fotos detectado en 8.4.1 y ejecutar EXP-06 (foto obligatoria), la
   siguiente pregunta del Question Backlog re-priorizado, junto con EXP-09 (reporte anónimo),
   que no requiere desarrollo porque la opción ya existe.
7. Evaluar que la clasificación del hallazgo (Categoría del peligro y Severidad) la haga el
   supervisor al revisarlo y no el operario al reportarlo (Q12), y hacer visible en la aplicación
   cuando un reporte quedó guardado sin señal.

## Video App Validation

**Estado:** el enlace de la grabación se incorpora al publicarla. El video muestra a usuarios
ejecutando las tareas definidas en la sección 6.3.1, con el producto en las versiones indicadas
en el Anexo G.

| Tiempo orientativo | Contenido | Evidencia visible |
|---|---|---|
| 00:00–00:20 | Presentación del objetivo de la validación | Tareas T1 a T4 de la sección 6.3.1 |
| 00:20–01:20 | Operario: registro y reporte de una condición insegura con foto | Formulario rápido en Android y estado del reporte |
| 01:20–02:20 | Operario: reporte sin señal y sincronización al recuperarla | Modo avión, cola local y un único reporte en el servidor |
| 02:20–03:30 | Supervisor: asignación, acción correctiva y cierre del hallazgo | Bandeja web, bitácora y MTTR actualizado |
| 03:30–04:00 | Hallazgos de la validación | Problemas observados y cambio que se derivó de cada uno |

| Campo | Valor |
|---|---|
| Enlace |  |
| Duración |  |
| Participantes | Se registran con el mismo formato de la sección 6.3.2 |

## Video About-the-Team

**Estado:** el enlace de la grabación se incorpora al publicarla. El video presenta al equipo,
su forma de trabajo y los testimonios de cada integrante sobre las dimensiones del Student
Outcome 4, como exige el enunciado.

| Tiempo orientativo | Contenido |
|---|---|
| 00:00–00:30 | Presentación del equipo y del producto |
| 00:30–01:30 | Forma de trabajo: GitFlow, Conventional Commits, revisión e integración continua |
| 01:30–03:30 | Testimonio de cada integrante sobre los criterios 4.c.1 y 4.c.2 (sección Student Outcome) |
| 03:30–04:00 | Lo que el equipo haría distinto en el siguiente ciclo |

| Campo | Valor |
|---|---|
| Enlace |  |
| Duración |  |

---

# Bibliografía

Esta versión conserva las referencias de dominio y metodología, incorpora las fuentes técnicas
consultadas para los capítulos V–VII y añade las fuentes del método experimental y de las
pruebas estadísticas del Capítulo VIII. Los enlaces de código del Anexo G fijan las versiones
inspeccionadas. Una referencia bibliográfica respalda el método o la herramienta, no acredita
que el producto haya ejecutado una prueba o cumplido un nivel de servicio.

GitHub. (s.f.). *Understanding GitHub Actions*. GitHub Docs.
https://docs.github.com/en/actions/get-started/understand-github-actions

GitHub. (s.f.). *Reviewing deployments*. GitHub Docs.
https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/review-deployments

Vite. (s.f.). *Env Variables and Modes*.
https://vite.dev/guide/env-and-mode

pytest. (s.f.). *Managing pytest’s output*.
https://docs.pytest.org/en/stable/how-to/output.html

drf-spectacular. (s.f.). *Client generation*.
https://drf-spectacular.readthedocs.io/en/latest/client_generation.html

Las cinco fuentes técnicas anteriores se consultaron el 6 de octubre de 2026.

Congreso de la República del Perú. (2011). *Ley N° 29783, Ley de Seguridad y Salud en el
Trabajo*. Diario Oficial El Peruano.

Congreso de la República del Perú. (2011). *Ley N° 29733, Ley de Protección de Datos
Personales*. Diario Oficial El Peruano.

Ministerio de Trabajo y Promoción del Empleo. (2012). *Decreto Supremo N° 005-2012-TR,
Reglamento de la Ley N° 29783, Ley de Seguridad y Salud en el Trabajo*. Diario Oficial
El Peruano.

Ministerio de Trabajo y Promoción del Empleo. (s.f.). *Boletín estadístico: Notificaciones de
accidentes de trabajo, incidentes peligrosos y enfermedades ocupacionales*. Plataforma del
Estado Peruano. https://www.gob.pe/institucion/mtpe/informes-publicaciones/292368-boletin-estadistico-notificaciones-de-accidentes-de-trabajo

Ministerio de Trabajo y Promoción del Empleo. (s.f.). *Notificaciones de accidentes de trabajo
mortales — Registro Único de Accidentes de Trabajo, Incidentes Peligrosos y Enfermedades
Ocupacionales* [Conjunto de datos]. Plataforma Nacional de Datos Abiertos.
https://www.datosabiertos.gob.pe/dataset/notificaciones-de-accidentes-de-trabajo-mortales-fuente-registro-%C3%BAnico-de-accidentes-de

SELERIA. (2026). *Software de salud y seguridad en el trabajo*.
https://seleria.com/software-de-salud-y-seguridad-en-el-trabajo (consultado el 15 de septiembre
de 2026)

GISSAT Perú. (2026). *Plataforma para la gestión integral de Seguridad y Salud en el Trabajo*.
https://www.gissat.com.pe/ (consultado el 15 de septiembre de 2026)

SG-SST APP. (2026). *Software para el diseño e implementación del SG-SST*.
https://appsgsst.com/ (consultado el 15 de septiembre de 2026)

Evans, E. (2003). *Domain-Driven Design: Tackling Complexity in the Heart of Software*.
Addison-Wesley.

Gothelf, J., & Seiden, J. (2016). *Lean UX: Designing Great Products with Agile Teams*
(2.ª ed.). O'Reilly Media.

Kohavi, R., Tang, D., & Xu, Y. (2020). *Trustworthy Online Controlled Experiments: A Practical
Guide to A/B Testing*. Cambridge University Press.

Rissen, P. (2019). *Experiment-Driven Product Development: How to Use a Data-Informed Approach
to Learn, Iterate, and Succeed Faster*. Apress.

Cohen, J. (1988). *Statistical Power Analysis for the Behavioral Sciences* (2.ª ed.). Lawrence
Erlbaum Associates.

Welch, B. L. (1947). The generalization of "Student's" problem when several different
population variances are involved. *Biometrika, 34*(1–2), 28–35.

Wilson, E. B. (1927). Probable inference, the law of succession, and statistical inference.
*Journal of the American Statistical Association, 22*(158), 209–212.

Mann, H. B., & Whitney, D. R. (1947). On a test of whether one of two random variables is
stochastically larger than the other. *The Annals of Mathematical Statistics, 18*(1), 50–60.

Humble, J., & Farley, D. (2010). *Continuous Delivery: Reliable Software Releases through Build,
Test, and Deployment Automation*. Addison-Wesley.

Nielsen, J. (1994). *Enhancing the explanatory power of usability heuristics*. Proceedings of the
SIGCHI Conference on Human Factors in Computing Systems, 152–158.

Brown, S. (2018). *The C4 model for visualising software architecture*. https://c4model.com/

Conventional Commits. (2023). *Conventional Commits 1.0.0*.
https://www.conventionalcommits.org/es/v1.0.0/

Driessen, V. (2010). *A successful Git branching model*.
https://nvie.com/posts/a-successful-git-branching-model/

---

# Anexos

Los anexos reúnen accesos, material de demostración y trazabilidad técnica. Los videos y
URLs de despliegue que aún no se han incorporado se identifican expresamente como no
disponibles; los enlaces a repositorios no sustituyen esos entregables.

## Anexo A. Videos de Exposiciones

| Video | Sección | Enlace del video | Duración |
|---|---|---|---|
| About-the-Product | 5.3 |  |  |
| About-the-Product Intro (pre-lanzamiento) | 8.6.1 |  |  |
| App Validation | Conclusiones |  |  |
| About-the-Team | Conclusiones |  |  |
| Exposición del Trabajo Final (TF) | — |  |  |

## Anexo B. Enlaces del proyecto

| Recurso | Enlace |
|---|---|
| Organización GitHub | https://github.com/sst-peru |
| Repositorio del informe | https://github.com/sst-peru/sst-report |
| API (backend) | https://github.com/sst-peru/sst-api |
| Aplicación web | https://github.com/sst-peru/sst-web |
| Aplicación móvil Android | https://github.com/sst-peru/sst-mobile |
| Landing page desplegada | Sin URL acreditada en este avance |
| Aplicación web desplegada | Sin URL acreditada en este avance |
| Documentación del API (Swagger) | Ruta local `/api/docs/`; sin URL pública acreditada |

## Anexo C. Credenciales de demostración

Usuarios generados por el comando `python manage.py seed_demo` del repositorio `sst-api`. Todos
comparten la contraseña `demo12345`.

| Usuario | Rol | Qué permite demostrar |
|---|---|---|
| `supervisor` | Supervisor de SST | Acceso completo: tablero, gestión de hallazgos, IPERC, inspecciones, EPP, comité, usuarios y exportaciones |
| `comite1`, `comite2` | Miembro del comité | Mismas capacidades que el supervisor |
| `operario1` … `operario6` | Operario | Menú reducido, visibilidad limitada a sus propios reportes, y las dos variantes del formulario del experimento |

> **Advertencia.** Los datos que genera `seed_demo` son simulados, incluida la diferencia entre
> variantes del experimento. Sirven para demostrar el funcionamiento del sistema y **no
> constituyen evidencia experimental**.

## Anexo D. Cálculo del tamaño de muestra

El cálculo de la sección 8.2.5 es reproducible ejecutando, en el repositorio del informe:

```bash
python tools/tamano-muestra.py
```

El script documenta los parámetros del diseño, el modelo estadístico empleado y sus supuestos, y
calcula tanto el tamaño de muestra requerido para distintos niveles de potencia como el efecto
mínimo detectable para muestras menores.

## Anexo E. Estructura del repositorio del informe

| Ruta | Contenido |
|---|---|
| `README.md` | Informe completo, incluidos los ocho capítulos, conclusiones, bibliografía y anexos |
| `assets/img/` | Imágenes: capturas, diagramas exportados, fotografías |
| `assets/diagrams/` | Fuentes editables de los diagramas |
| `tools/build.py` | Actualiza el índice del README e informa las marcas pendientes |
| `tools/tamano-muestra.py` | Cálculo del tamaño de muestra del experimento |
| `CONTRIBUTING.md` | GitFlow y Conventional Commits aplicados al informe |

## Anexo F. Student Outcome

Ver la sección [Student Outcome](#student-outcome) de este informe.


## Anexo G. Corte de evidencia técnica

Inspección de las ramas públicas `develop` al 30 de noviembre de 2026, para la versión final
del informe. Se consultó código y configuración, se ejecutó la suite del API (263 pruebas
aprobadas, figura de 6.1) y las pruebas de extremo a extremo y de accesibilidad de la web pasaron
en su pipeline. No se ejecutaron despliegues ni el entorno con contenedores en esta actualización.

| Componente | Commit consultado | Evidencia disponible |
|---|---|---|
| API | [`049fb23`](https://github.com/sst-peru/sst-api/commit/049fb23) (30/11/2026) | Rutas, serializadores, modelos, 237 funciones de prueba (`def test_`, 263 casos al ejecutar la suite), workflows `ci.yml` y `commitlint.yml`, `Dockerfile` y `docker-compose.yml` |
| Web | [`83db791`](https://github.com/sst-peru/sst-web/commit/83db791) (30/11/2026) | Rutas e interfaces React del Sprint 4, cliente HTTP, 14 pruebas de Playwright y axe, workflows `ci.yml`, `commitlint.yml` y `e2e.yml` |
| Android | [`811746c`](https://github.com/sst-peru/sst-mobile/commit/811746c) | Login, formularios rápido y largo, persistencia local, worker de sincronización, pantallas de gestión y workflows `ci.yml` y `commitlint.yml` |
| Informe | Rama `develop` de `sst-report` | Markdown, herramientas de generación del índice y hook de commits |

| Diferencia encontrada | Consecuencia para la aceptación |
|---|---|
| El registro público asigna siempre el rol de operario (`e5e909d`) y lo cubre la prueba `test_el_registro_publico_no_permite_elegir_rol` | La restricción del alta pública queda acreditada en el código; ya no es una diferencia abierta |
| La búsqueda de reintento por UUID (`apps/reports/views.py`) no filtra por empresa | La no duplicación dentro de una empresa no demuestra aislamiento entre empresas; requiere corrección antes de producción |
| La aplicación Android integró pantallas de gestión en `811746c` | La paridad de detalle con la web todavía no se verificó pantalla por pantalla |
| Las historias To-Be TB03, TB04 y TB05 tienen commits en el API y la web (`b6fead1`, `be60f56`, `83db791`) | TB03 queda completa; TB04 y TB05 tienen pendiente su pantalla de Android (8.3.3.1) |
| La web tiene pruebas de extremo a extremo y de accesibilidad en su pipeline; Android no tiene pruebas automatizadas en `develop` | El cliente Android se valida de forma manual |
| No existe `.github/workflows/` en el repositorio del informe | Sus pipelines se documentan como propuestos, aunque el generador local sí existe |

Este corte no descarta cambios en otras ramas o versiones no aportadas. Una evidencia posterior
debe actualizar el commit y el dictamen correspondiente, conservando la trazabilidad.

## Anexo H. Matriz de evidencias del avance

| Sección | Artefacto disponible | Evidencia restante |
|---|---|---|
| 3.1–3.4 | Mapas Mermaid, historias y backlog | Validación de los escenarios con usuarios |
| 5.1–5.2.1 | Configuración y planificación por work-items | Registro de aceptación por incremento y combinación de versiones |
| 5.2.2 | Criterios de la landing page | Sitio, URL, commit y capturas |
| 5.2.3 | Código de rutas web y protocolo de demostración | Capturas de ejecución y validación integrada |
| 5.2.4 | Propuesta de acuerdo SaaS | Medición operativa y formalización del servicio |
| 5.2.5 | Código Android y protocolo sin conexión | APK, dispositivo y grabación del ciclo |
| 5.2.6–5.2.7 | Rutas, ejemplos y diferencias de contrato | Esquema validado y documentación de una versión desplegada |
| 5.2.8 | Enlaces de colaboración e historial local | Capturas de Insights y relación de aportes revisada por el equipo |
| 5.3 | Guion de demostración | Video publicado, duración y versión |
| 6.1 | Catálogo, ocho pruebas localizadas y escenarios BDD | JUnit XML, resultados de sistema y validación con usuarios |
| 7.1 | Tres workflows de CI de producto | Ejecuciones exitosas enlazadas y protecciones verificadas |
| 7.2–7.3 | Diseño de promoción y recuperación | Entornos, artefactos, despliegue y restauración ensayados |
| 8.3.3.1–8.3.3.5 | TB01 y TB02 (Sprint 2) y TB03, TB04 y TB05 (Sprint 4) implementadas en el API y la web con commits y pruebas | Pantallas de Android de TB04 y TB05 |
| 8.3.4.2 | Ocho entrevistas To-Be transcritas por el entrevistador (cuatro por variante) | Grabaciones y entrevistas a participantes del piloto real, con su uso registrado en el sistema |
| 8.4.1 | Análisis con datos de demostración, declarado no concluyente | Piloto real de EXP-01 con 24 participantes |
| 8.5.1 | Aprendizajes y decisiones de la sesión de shareback | Fecha y modalidad de la sesión |
| 8.6.1 y Conclusiones | Guiones de los videos Intro, App Validation y About-the-Team | Videos publicados con enlace y duración |

Para incorporar una evidencia se registrarán ID, sección, historia, commit, entorno, fecha,
responsable, enlace y resultado observado. Las capturas se guardarán en `assets/img/` y los
registros de ejecución se enlazarán al commit que prueban. Los nombres de archivos sugeridos
en el informe no representan archivos ya existentes.
