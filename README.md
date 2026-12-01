# PAP de Pam, con Lanita — QA Testing

Proyecto independiente de aseguramiento de calidad para PAP de Pam, con Lanita.

«La calidad también es una forma de cuidar. Este repositorio documenta cómo evaluamos, encontramos y corregimos problemas antes de que una herramienta llegue a las personas que podrían necesitarla.»

## 🌱 Sobre el proyecto

«PAP de Pam, con Lanita» (https://mirar-escuchar-conectar.lovable.app) es una aplicación web que busca orientar a las personas mediante los principios de Primeros Auxilios Psicológicos (PAP): Mirar, Escuchar y Conectar.

Su propósito es ofrecer orientación inicial y facilitar la conexión con recursos de apoyo. No pretende diagnosticar, medicar ni sustituir la atención psicológica, médica o profesional.

Este repositorio es el espacio independiente donde se planifican, documentan y ejecutan pruebas de calidad para evaluar el comportamiento de la aplicación antes y después de sus mejoras.

> **Aviso importante:** este proyecto documenta pruebas de software y evaluaciones de comportamiento observables. No constituye una certificación clínica, una evaluación profesional de salud mental ni una garantía de que la aplicación sea adecuada para todas las situaciones. La aplicación no debe utilizarse como sustituto de servicios de emergencia o atención profesional.

## 🎯 Objetivo de QA

Evaluar la calidad del producto desde distintas perspectivas:

- Pruebas funcionales: navegación, botones, formularios y comportamiento general.
- Calidad conversacional: comprensión del contexto, coherencia, escucha y continuidad.
- Memoria contextual: capacidad de mantener y utilizar adecuadamente la información compartida durante una conversación.
- Seguridad y límites PAP: respuestas apropiadas ante situaciones sensibles y respeto de los límites de la herramienta.
- Privacidad: tratamiento responsable de la información y de los datos de ubicación.
- Localización: pertinencia de los recursos según la ubicación de la persona.
- Regresión: comprobar que las mejoras no introduzcan nuevos problemas.

## 🧪 Enfoque de trabajo

El proyecto comienza con una evaluación de línea base (baseline): documentar el comportamiento actual de la aplicación antes de realizar cambios.

Después se compararán los resultados de las mejoras con los mismos escenarios de prueba, para identificar avances, regresiones y problemas pendientes.

El proceso seguirá este principio:

1. Definir escenarios y criterios de aceptación.
2. Ejecutar las pruebas y registrar resultados.
3. Conservar evidencias reproducibles y anonimizadas.
4. Documentar defectos con pasos para reproducirlos.
5. Analizar y proponer correcciones.
6. Volver a probar y ejecutar regresión.
7. Registrar los resultados y las limitaciones conocidas.

Una prueba aprobada no equivale a una validación clínica. Las evaluaciones de seguridad y pertinencia de los contenidos requieren también revisión de profesionales competentes.

## 👩‍💻 Roles y colaboración

Este proyecto es coordinado por Pam, QA Engineer certificada, quien define la estrategia de pruebas, los criterios de aceptación, la ejecución y la evaluación de resultados.

La colaboración puede incluir:

- Revisión de código y arquitectura.
- Asesoría en implementación y buenas prácticas.
- Revisión de criterios de seguridad y límites PAP por profesionales pertinentes.
- Revisión de casos de prueba, resultados y documentación.
- Propuestas de mejora y revisión de regresiones.

Las propuestas técnicas no se consideran aprobadas hasta que se revisen y acepten los criterios correspondientes.

## 📂 Organización del repositorio

```text
pap-de-pam-qa-tests/
├── README.md
├── CHANGELOG.md
├── docs/
│   ├── project-overview.md
│   ├── test-strategy.md
│   ├── test-plan.md
│   ├── risk-assessment.md
│   ├── test-data-policy.md
│   ├── test-environment.md
│   ├── requirements-traceability.md
│   └── inspeccion-inicial.md
├── test-cases/
│   ├── escenarios-iniciales.md
│   ├── conversational/
│   ├── safety/
│   ├── privacy/
│   └── localization/
├── test-runs/
├── bug-reports/
├── test-evidence/
├── release-validation/
└── templates/
    ├── test-case-template.md
    ├── bug-report-template.md
    └── test-run-template.md
```

La estructura se irá completando conforme avance el proyecto. La existencia de una carpeta no significa que sus pruebas ya hayan sido diseñadas o ejecutadas.

## 📋 Estados de prueba

| Estado | Significado |
|---|---|
| PASS | El resultado cumple el esperado. |
| FAIL | El resultado no cumple el esperado. |
| BLOCKED | No fue posible completar la prueba. |
| NOT RUN | La prueba todavía no se ha ejecutado. |

Los defectos se documentarán con prioridad, pasos para reproducirlos, resultado esperado, resultado actual y evidencia disponible.

## 🔐 Privacidad y uso responsable

La aplicación aborda situaciones personales y potencialmente sensibles. Por ello:

- Se utilizarán datos ficticios o sintéticos para las pruebas.
- No se publicarán conversaciones reales de personas que busquen apoyo.
- Las evidencias públicas deberán estar anonimizadas.
- No se incluirán credenciales, claves, tokens ni datos personales.
- Los escenarios de riesgo se probarán de forma controlada y documentada.
- Los hallazgos de seguridad se comunicarán responsablemente, evitando publicar detalles que puedan facilitar abusos.

Este repositorio es público para facilitar la transparencia, el aprendizaje y la colaboración. Eso no significa que deban compartirse datos sensibles.

## ⚠️ Alcance y limitaciones

Este proyecto documenta pruebas de software y evaluaciones de comportamiento observables. No constituye una certificación clínica, una evaluación profesional de salud mental ni una garantía de que la aplicación sea adecuada para todas las situaciones.

La aplicación no debe utilizarse como sustituto de servicios de emergencia o atención profesional.

## 🤝 ¿Quieres colaborar?

Son bienvenidas las observaciones respetuosas, revisiones técnicas y propuestas de mejora relacionadas con la calidad, seguridad, privacidad, accesibilidad y experiencia de uso.

Antes de reportar un problema, evita incluir información personal o conversaciones reales. Para colaborar, puedes abrir un issue o una pull request.

---

Created and coordinated by Pam — QA Engineer.

Testing with care. Improving with evidence.
