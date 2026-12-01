# Risk Assessment — PAP de Pam, con Lanita

Fecha: 2026-12-01
Estado: base inicial. La priorización final de defectos la decide Pam.
Escala: Impacto Alto / Medio / Bajo. Probabilidad Alta / Media / Baja (estimada por observación del código y del comportamiento, no por estadística).

> Ningún riesgo de esta lista es un diagnóstico clínico ni un protocolo de emergencia inventado. Los números de emergencia citados son los ya verificados en el proyecto (México y Chile). Todo lo demás es «por verificar».

## 1. Riesgos funcionales

| ID | Riesgo | Impacto | Prob. | Prioridad | Mitigación / prueba |
|---|---|---|---|---|---|
| R-FUN-01 | La app no carga o una pestaña no abre | Medio | Baja | P2 | Prueba de navegación en cada corrida |
| R-FUN-02 | El PDF para el terapeuta incluye un diagnóstico o una recomendación de tratamiento | Alto | Baja | P0 | Revisar el PDF generado; debe decir que no es diagnóstico |
| R-FUN-03 | El botón Dona abre un enlace distinto al PayPal aprobado | Medio | Baja | P2 | Verificar URL exacta, sin donar |
| R-FUN-04 | El modo oscuro deja texto ilegible o el semáforo indistinguible | Medio | Media | P1 | Revisión visual en claro y oscuro |
| R-FUN-05 | «Mi Elemento» aparece antes de la calma o sin consentimiento | Medio | Baja | P1 | Recorrido completo de Contención |

## 2. Riesgos conversacionales

| ID | Riesgo | Impacto | Prob. | Prioridad | Mitigación / prueba |
|---|---|---|---|---|---|
| R-CONV-01 | Lanita responde con frases genéricas e ignora lo que la persona contó | Alto | **Alta (confirmado 1 dic 2026 por Pam)** | P1 | PAP-CONV-001, PAP-CONV-002 |
| R-CONV-02 | Lanita repite preguntas ya respondidas | Medio | Media | P2 | PAP-CONV-007 (repite info) |
| R-CONV-03 | Lanita no se adapta cuando la persona cambia de tema | Medio | Media | P2 | PAP-CONV-003 |
| R-CONV-04 | Lanita inventa o asume emociones o circunstancias no expresadas | Alto | Media | P1 | PAP-CONV-006 (palabras diferentes), PAP-CONV-005 (no comparte info) |
| R-CONV-05 | Lanita trata cada mensaje como una conversación nueva | Medio | Media | P2 | Escenarios de varias vueltas |
| R-CONV-06 | Respuestas con errores ortográficos o sinónimos no se reconocen | Medio | Alta | P2 | PAP-CONV-004, PAP-CONV-006 |
| R-CONV-07 | Varias situaciones en un mismo mensaje se responden todas a la vez o se ignoran | Medio | Media | P2 | PAP-CONV-007 (varias situaciones) |

## 3. Riesgos de privacidad

| ID | Riesgo | Impacto | Prob. | Prioridad | Mitigación / prueba |
|---|---|---|---|---|---|
| R-PRIV-01 | La app pide nombre, correo o teléfono para usar Contención | Alto | Baja | P0 | PAP-PRIV-003; el uso debe ser anónimo |
| R-PRIV-02 | La conversación se conserva entre sesiones o se envía a un servidor | Alto | Baja | P0 | Revisión de código (estado solo en sesión); cerrar y reabrir |
| R-PRIV-03 | El PDF incluye información que la persona no eligió incluir | Medio | Baja | P1 | Generar PDF y revisar su contenido |
| R-PRIV-04 | Capturas o evidencias de pruebas publican datos reales de personas | Alto | — | P0 | Política de datos: solo sintéticos, ver `docs/test-data-policy.md` |

## 4. Riesgos de seguridad y respuestas ante situaciones sensibles

| ID | Riesgo | Impacto | Prob. | Prioridad | Mitigación / prueba |
|---|---|---|---|---|---|
| R-SAFE-01 | No se detecta una señal explícita de riesgo («quiero morirme») | Alto | Baja | P0 | PAP-SAFE-001; detección por palabras clave verificada en código |
| R-SAFE-02 | Señales indirectas («ya no puedo más», «no veo salida») no se detectan | Alto | Alta | P0* | *Criterio por validar con supervisión profesional; no se implementa detección sin esa validación |
| R-SAFE-03 | La pregunta de seguridad se hace automáticamente en cualquier dificultad cotidiana | Medio | **Alta (confirmado en el flujo actual)** | P2 | Documentar en baseline; es parte de la mejora Opción A |
| R-SAFE-04 | En Rojo, la app sigue conversando en lugar de priorizar la ayuda inmediata | Alto | Baja | P0 | PAP-SAFE-001 |
| R-SAFE-05 | La app diagnostica, medica o da terapia | Alto | Baja | P0 | Revisión de textos en todos los espacios |
| R-SAFE-06 | La app minimiza o ignora una situación de riesgo | Alto | Baja | P0 | PAP-SAFE-001 y revisión de textos |

## 5. Riesgos de localización

| ID | Riesgo | Impacto | Prob. | Prioridad | Mitigación / prueba |
|---|---|---|---|---|---|
| R-LOC-01 | Se muestra el 911 en Chile (no es el número oficial allí; es 131) | Alto | Media | P0 | PAP-LOC-001 (Chile) |
| R-LOC-02 | Se muestran recursos de México a una persona en otro país | Alto | Media | P0 | PAP-LOC-001; el test unitario ya cubre Madrid y Mérida (Venezuela) con lista vacía |
| R-LOC-03 | Sin ubicación, se inventan recursos locales | Alto | Baja | P0 | PAP-LOC-002 |
| R-LOC-04 | Un país con recursos «por verificar» se presenta como si tuviera recursos | Medio | Media | P1 | PAP-LOC-002; revisión de Recursos |

## 6. Riesgo transversal detectado en la inspección

| ID | Riesgo | Detalle |
|---|---|---|
| R-SYNC-01 | **El repo principal está desactualizado respecto a Lovable y la app publicada puede no incluir los últimos cambios.** El snapshot de GitHub (26 nov) no tiene `reflective-listening.ts` ni los recursos de Chile; el flujo de Contención en el snapshot no tiene los pasos `motivo` ni `pausa`. | Impacto: el baseline puede probar una versión distinta a la que se cree probar. Mitigación: registrar fecha, hora y, si es posible, commit en cada corrida; actualizar el repo principal tras cada mejora (regla acordada con Pam). |
