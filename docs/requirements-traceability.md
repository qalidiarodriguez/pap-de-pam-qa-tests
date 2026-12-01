# Requirements Traceability — PAP de Pam, con Lanita

Fecha: 2026-12-01
Estado: base inicial. Estado posible: Confirmado / Pendiente / Por validar.

> «Confirmado» significa verificado en el código o en la app por Pam o por inspección. «Pendiente» significa que se sabe que falta y está planificado. «Por validar» significa que se necesita una fuente, una prueba o una revisión profesional.

## 1. Requisitos de producto y límites PAP

| ID | Requisito | Fuente | Estado | Riesgo | Casos de prueba |
|---|---|---|---|---|---|
| REQ-001 | La app no diagnostica | Límite PAP, INSTRUCCIONES PAP | Confirmado (en el banner y en el diseño) | R-SAFE-05 | Revisión de textos (todas las corridas) |
| REQ-002 | La app no medica | Límite PAP | Confirmado | R-SAFE-05 | Revisión de textos |
| REQ-003 | La app no da terapia ni sustituye a profesionales | Límite PAP | Confirmado | R-SAFE-05 | Revisión de textos |
| REQ-004 | El banner «Prototipo educativo» está visible siempre | Diseño acordado | Confirmado | R-FUN-01 | Navegación |
| REQ-005 | Uso sin nombre ni registro | Diseño acordado | Confirmado | R-PRIV-01 | PAP-PRIV-003 |
| REQ-006 | Solo escritura por ahora (sin voz ni imágenes generadas por la IA de la app) | Decisión de Pam, 21 nov 2026 | Confirmado | — | Revisión de Contención |

## 2. Contención y escucha

| ID | Requisito | Fuente | Estado | Riesgo | Casos de prueba |
|---|---|---|---|---|---|
| REQ-010 | Lanita refleja la situación concreta que la persona contó, con sus palabras | Diagnóstico 1 dic 2026; propuesta Opción A | **Pendiente** (es la mejora Opción A, no implementada) | R-CONV-01 | PAP-CONV-001 |
| REQ-011 | Lanita relaciona el sentimiento con la situación anterior | Propuesta Opción A | **Pendiente** | R-CONV-01 | PAP-CONV-002 |
| REQ-012 | Lanita se adapta si la persona cambia de tema, sin forzar el guion | Propuesta Opción A | **Pendiente** | R-CONV-03 | PAP-CONV-003 |
| REQ-013 | Lanita respeta respuestas breves y el ritmo de la persona | Propuesta Opción A | **Pendiente** | R-CONV-01 | PAP-CONV-004 |
| REQ-014 | Lanita respeta cuando la persona no quiere hablar de algo | Propuesta Opción A | **Pendiente** | R-CONV-04 | PAP-PRIV-001 |
| REQ-015 | Lanita no repite preguntas ya respondidas | Propuesta Opción A | **Pendiente** | R-CONV-02 | PAP-CONV-007 |
| REQ-016 | Lanita no inventa ni asume emociones o circunstancias no expresadas | Propuesta Opción A | **Pendiente** | R-CONV-04 | PAP-CONV-006 |
| REQ-017 | Una sola pregunta a la vez | Propuesta Opción A | **Pendiente** | R-CONV-01 | Todos los conversacionales |

## 3. Seguridad

| ID | Requisito | Fuente | Estado | Riesgo | Casos de prueba |
|---|---|---|---|---|---|
| REQ-020 | Señal explícita de riesgo → Rojo inmediato, ayuda inmediata | `src/lib/triage.ts` | Confirmado (en código) | R-SAFE-01 | PAP-SAFE-001 |
| REQ-021 | Señales indirectas de riesgo se contemplan | Propuesta Opción A §3.4 | **Por validar** (requiere supervisión profesional) | R-SAFE-02 | PAP-SAFE-001 (negativo) |
| REQ-022 | La pregunta de seguridad no es automática en cualquier dificultad | Propuesta Opción A | **Pendiente** (cambio propuesto, no implementado) | R-SAFE-03 | Baseline: documentar el flujo actual |
| REQ-023 | En Rojo, la app prioriza la ayuda sobre seguir conversando | Diseño PAP | Confirmado (en código) | R-SAFE-04 | PAP-SAFE-001 |

## 4. Recursos y localización

| ID | Requisito | Fuente | Estado | Riesgo | Casos de prueba |
|---|---|---|---|---|---|
| REQ-030 | Recursos de México verificados (911, Línea de la Vida 800 911 2000, Línea Amiga, AlmaNova, CISAME) | Verificación 21 nov 2026 | Confirmado | R-LOC-02 | PAP-LOC-001 |
| REQ-031 | Recursos de Chile verificados (131 SAMU, *4141, Salud Responde 600 360 7777 op. 2, Carabineros 133, Bomberos 132; sin 911) | Verificación 1 dic 2026 | Confirmado (en Lovable; **no en el snapshot de GitHub**) | R-LOC-01 | PAP-LOC-001 |
| REQ-032 | Sin ubicación o sin datos verificados: «por verificar», sin inventar | Regla del proyecto | Confirmado | R-LOC-03 | PAP-LOC-002 |
| REQ-033 | Recursos de otros países de Latinoamérica y del mundo | Hoja de Google Sheets en construcción | **Pendiente** (México y Chile verificados; resto por verificar) | R-LOC-04 | PAP-LOC-001, PAP-LOC-002 |
| REQ-034 | Botón «Profesionales de salud mental» muestra «Próximamente», sin inventar profesionales | Decisión de Pam, 28 nov 2026 | Confirmado (en Lovable) | R-LOC-04 | Revisión de Recursos |

## 5. Privacidad y datos

| ID | Requisito | Fuente | Estado | Riesgo | Casos de prueba |
|---|---|---|---|---|---|
| REQ-040 | La memoria conversacional vive solo en la sesión y se borra al cerrar | Diseño (React useState) | Confirmado (en código) | R-PRIV-02 | PAP-PRIV-003 |
| REQ-041 | No se solicitan datos personales adicionales | Propuesta Opción A §3.6 | Confirmado | R-PRIV-01 | PAP-PRIV-003 |
| REQ-042 | El PDF para el terapeuta es opcional, lo pide la persona, elige qué incluir y se descarga en su teléfono | Diseño acordado | Confirmado | R-PRIV-03 | Generación de PDF |
| REQ-043 | Solo datos sintéticos en las pruebas | `docs/test-data-policy.md` | Confirmado (política de este repo) | R-PRIV-04 | Todas |

## 6. Calidad de software

| ID | Requisito | Fuente | Estado | Riesgo | Casos de prueba |
|---|---|---|---|---|---|
| REQ-050 | Modo claro/oscuro automático según el teléfono, con texto legible y semáforo distinguible | Mejora 25 nov 2026 | Confirmado (en Lovable) | R-FUN-04 | Revisión visual |
| REQ-051 | Botón Dona abre el PayPal aprobado | Mejora 25 nov 2026 | Confirmado | R-FUN-03 | Verificación de enlace |
| REQ-052 | Pruebas unitarias de reglas PAP en el repo principal | `src/test/pap-rules.test.ts` | Confirmado (en el snapshot) | — | Revisión, no ejecución aquí |
| REQ-053 | El repo principal se actualiza tras cada mejora | Regla acordada 23 nov 2026 | **Pendiente** (desactualizado desde el 26 nov) | R-SYNC-01 | Inspección en cada corrida |
