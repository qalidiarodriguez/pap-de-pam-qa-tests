# Test Plan — Primera evaluación (baseline)

Fecha: 2026-12-01
Estado: borrador, pendiente de aprobación de Pam.
Versión bajo prueba: por confirmar (ver `docs/test-environment.md`).

## 1. Alcance de la primera evaluación

**Dentro del alcance:**

- Contención: flujo completo, escucha, reflejo, memoria, seguridad, recursos por ubicación.
- Recursos: tarjetas, semáforo por recurso, «¿Sin internet?», botón «Profesionales de salud mental» (debe mostrar «Próximamente», sin inventar profesionales).
- Inicio, Ayudar, Yo cuido: navegación y textos visibles, sin probar a fondo sus contenidos en esta primera evaluación.
- Banner de límite, modo claro/oscuro, botón Dona (solo que abre el enlace correcto, sin donar).
- Resumen en PDF: solo que se genera si la persona lo pide, con lo que eligió, sin diagnóstico.

**Fuera del alcance (esta primera evaluación):**

- IA en vivo (no existe en la app; es fase 2 futura).
- Integración de la base de datos de profesionales en la app.
- «Mi Elemento» a fondo (solo verificar que no aparece antes de la calma y el consentimiento).
- Tiendas de apps (Play Store / App Store): la app es web por ahora.
- Automatización de pruebas.

## 2. Objetivos

1. Documentar el comportamiento actual de Contención antes de la mejora Opción A (baseline).
2. Confirmar con evidencia el defecto de escucha detectado por Pam el 1 dic 2026 (respuesta genérica ante «no he logrado encontrar trabajo»).
3. Verificar la detección de riesgo y los números de emergencia de México y Chile.
4. Verificar que sin ubicación no se inventan recursos locales.
5. Dejar 12 escenarios listos, en NOT RUN, para ejecutar en la primera corrida.

## 3. Recursos y responsabilidades

| Rol | Persona | Responsabilidad |
|---|---|---|
| QA Lead | Pam (Lidia Pamela Rodriguez Vigueras) | Define y aprueba estrategia, criterios de aceptación, priorización de defectos, aprobación de cambios y resultado final. Ejecuta las pruebas. |
| Apoyo en análisis y documentación | Musa (asistente) | Inspección, documentación, revisión técnica, propuestas. No toma decisiones de producto ni declara versiones aprobadas. |
| Revisión profesional (pendiente) | Por definir | Revisión del protocolo PAP y de los criterios de seguridad. No es parte de esta primera tarea. |

## 4. Ambiente de pruebas

Ver `docs/test-environment.md`. Resumen: app publicada en https://mirar-escuchar-conectar.lovable.app, navegador Chrome en Android (teléfono de Pam) y navegador de escritorio; ubicación sintética; datos sintéticos.

## 5. Actividades y entregables

| # | Actividad | Entregable | Estado |
|---|---|---|---|
| 1 | Inspección de repos y código | `docs/inspeccion-inicial.md` | Hecho (1 dic 2026) |
| 2 | Base documental | `docs/*.md`, `templates/*.md`, `CHANGELOG.md` | Hecho (esta entrega) |
| 3 | Escenarios iniciales | `test-cases/escenarios-iniciales.md` (12 casos, NOT RUN) | Hecho (esta entrega) |
| 4 | Aprobación de Pam | Decisión registrada en el informe de entrega | Pendiente |
| 5 | Ejecución del baseline | `test-runs/` con resultados y evidencias | Pendiente (siguiente fase) |
| 6 | Reportes de defectos | `bug-reports/` | Pendiente (según hallazgos) |
| 7 | Re-test tras Opción A | Nueva corrida con los mismos escenarios | Pendiente (tras implementación) |

## 6. Riesgos del propio plan

- La versión publicada puede no incluir los últimos edits de Lovable; el baseline debe registrar fecha/hora y, si es posible, el commit.
- Probar escenarios de riesgo con datos sintéticos requiere hacerlo de forma controlada y documentada, sin exponer a personas reales.
- La app cambia en Lovable sin aviso a este repo; cada corrida debe fijar la versión probada.
