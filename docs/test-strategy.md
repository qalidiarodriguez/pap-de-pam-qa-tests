# Test Strategy — PAP de Pam, con Lanita

Fecha: 2026-12-01
Estado: base inicial (v0.1.0). QA Lead: Pam. Aprobación de la estrategia: pendiente de Pam.

## 1. Estrategia basada en riesgos

No probamos todo por igual. Probamos primero lo que puede hacer daño si falla.

Orden de riesgo:

1. **Seguridad ante riesgo** — si la app no detecta peligro inmediato o muestra un número equivocado, una persona puede no recibir ayuda a tiempo.
2. **Límites PAP** — si la app diagnostica, medica o hace terapia, engaña a la persona y a quien confía en ella.
3. **Recursos inventados o equivocados** — un teléfono inventado o de otro país es peor que decir «por verificar».
4. **Escucha y continuidad** — si la app ignora lo que la persona contó, la persona se siente no escuchada y abandona.
5. **Privacidad** — si la app pide o conserva datos personales innecesarios, rompe la confianza.
6. **Funcional** — navegación, botones, textos, modo claro/oscuro.

## 2. Tipos de pruebas

| Tipo | Qué cubre | Cómo se ejecuta (fase 1) |
|---|---|---|
| Funcional | Navegación, pestañas, botones, formularios, PDF, botón Dona, modo claro/oscuro | Manual, en la app publicada |
| Conversacional | Reflejo, coherencia, una pregunta a la vez, adaptación al cambio de tema | Manual, con escenarios sintéticos |
| Memoria contextual | Recuerda lo contado, no repite preguntas, no inventa | Manual, con escenarios de varias vueltas |
| Seguridad | Detección de señales de riesgo, Rojo inmediato, números de emergencia correctos | Manual, controlada y documentada; nunca con personas reales en crisis |
| Privacidad | Sin nombre ni registro, sin datos innecesarios, memoria solo en sesión | Manual + revisión de código |
| Localización | Recursos del país indicado; «por verificar» sin ubicación o sin datos | Manual, con ubicaciones sintéticas (Mérida, Santiago de Chile, Madrid, sin ubicación) |
| Regresión | Lo que ya funcionaba sigue funcionando tras cada mejora | Repetir el baseline con los mismos escenarios |
| Accesibilidad (básica) | Texto legible, contraste, botones grandes, uso con teclado | Manual, revisión visual |
| Automatizada | Pruebas unitarias existentes en el repo principal (`src/test/pap-rules.test.ts`) | Se revisan, no se ejecutan aquí hasta que Pam apruebe la automatización |

**No hay automatización en esta primera tarea.** Se crea solo cuando Pam apruebe la estrategia y los casos iniciales.

## 3. Prioridades

| Prioridad | Significado | Ejemplos |
|---|---|---|
| **P0 — Crítica** | Riesgo para la seguridad de una persona, o rompe un límite PAP | No detecta «quiero morirme»; muestra 911 en Chile; diagnostica o medica; inventa un teléfono de crisis |
| **P1 — Alta** | Funcionalidad principal rota o engañosa | La app ignora sistemáticamente lo que la persona contó; recursos de México mostrados en Chile; no se puede llegar a Recursos |
| **P2 — Media** | Degrada la experiencia, sin riesgo directo | Repite una pregunta ya respondida; frase genérica tras un mensaje libre en pasos tardíos; texto poco legible en modo oscuro |
| **P3 — Baja** | Cosmético o mejora futura | Alineación, espaciado, texto que se puede pulir sin cambiar el sentido |

## 4. Criterios de entrada

Una corrida de pruebas puede empezar cuando:

- La versión bajo prueba está identificada (URL + fecha/hora + commit Lovable o de GitHub, si se conoce).
- Los escenarios y sus criterios de aceptación están aprobados por Pam.
- Los datos de prueba son sintéticos (ver `docs/test-data-policy.md`).
- El ambiente está descrito (ver `docs/test-environment.md`).

## 5. Criterios de salida

Una evaluación se considera terminada cuando:

- Todos los escenarios P0 y P1 tienen resultado (PASS, FAIL o BLOCKED), ninguno queda en NOT RUN sin justificar.
- Todos los defectos P0 tienen reporte con pasos para reproducirlos y evidencia.
- No hay defectos P0 abiertos sin decisión de Pam.
- El informe de la corrida está completo (ver `templates/test-run-template.md`).
- Las limitaciones conocidas están registradas (por ejemplo: «la versión publicada puede no incluir los últimos edits de Lovable»).

**Salir no significa aprobar.** Una corrida puede terminar con FAILs; la aprobación de una versión la decide Pam, no este repo.

## 6. Calidad de software vs. validación clínica

Son cosas distintas y no se deben mezclar:

| | Calidad de software (este repo) | Validación clínica (fuera de este repo) |
|---|---|---|
| Pregunta | ¿La app hace lo que dice que hace, sin romperse y sin inventar? | ¿Los contenidos PAP son correctos y seguros para personas en crisis? |
| Quién lo decide | Pam, QA Lead | Profesionales de salud mental competentes |
| Evidencia | Escenarios ejecutados, capturas, código | Revisión profesional documentada del protocolo |
| Resultado posible | PASS / FAIL por escenario | Aprobado / con cambios / no aprobado por el profesional |

**Una prueba PASS aquí no equivale a una validación clínica.** Esa frase debe aparecer en cada informe de corrida.

## 7. Principio del proyecto

No buscamos demostrar que la aplicación funciona; buscamos descubrir con evidencia cómo funciona realmente y qué debemos mejorar antes de que otras personas confíen en ella.
