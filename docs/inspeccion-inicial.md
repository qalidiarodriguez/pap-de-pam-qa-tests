# Inspección inicial — 1 dic 2026

QA Lead: Pam. Apoyo: Musa.
Alcance de la inspección: repositorio QA, Issue #1, repositorio principal, código disponible en Lovable.

## 1. Repositorio QA — estado inicial

- URL: https://github.com/qalidiarodriguez/pap-de-pam-qa-tests
- Creado: 2026-12-01 10:09 UTC. Rama principal: `main`.
- **Contenido: vacío.** Sin archivos, sin commits. La lectura de `README.md` devuelve error 409 «Git Repository is empty».
- Issue #1, título «Readme», estado abierto: contiene el borrador completo del README (propósito, objetivos de QA, enfoque baseline, roles, organización del repo, estados de prueba, privacidad, alcance y limitaciones). Ese texto es la base del `README.md` creado en esta entrega, conservado casi íntegro, con dos mejoras propuestas (ver §4).
- Acceso: verificado. La búsqueda de repos de `qalidiarodriguez` muestra el repo y su descripción.

## 2. Repositorio principal — acceso y estado

- URL: https://github.com/qalidiarodriguez/pap-con-pam
- Acceso: verificado (lectura de archivos y de `README.md`).
- Público, rama `main`, 5 commits. Head: `a46760aa4f0f17d81f69abcbfb83ae3e48191a15` (botón Dona, 26 nov 2026).
- **El snapshot está desactualizado respecto a Lovable.** Hallazgos verificados leyendo los archivos del repo:
  - `src/lib/reflective-listening.ts` **no existe** en el repo (error «path does not point to a file»). Sí existe en Lovable desde el 1 dic 2026.
  - `src/lib/resources.ts` en el repo solo tiene México (911, Línea de la Vida, Línea Amiga, AlmaNova, CISAME). **No tiene Chile** (131, *4141, Salud Responde), que sí existe en Lovable desde el 1 dic.
  - `src/routes/contencion.tsx` en el repo tiene los pasos `lugar → escucha → sentir → seguridad → urgencia → necesidades → respirar → conectar → cierre → peor → resumen → oferta → fin`. **No tiene los pasos `motivo` ni `pausa`** que sí existen en Lovable.
  - `src/lib/triage.ts` y `src/test/pap-rules.test.ts` sí existen en el repo y coinciden con lo verificado en Lovable (lista de palabras clave de riesgo; recursos por lugar; semáforo; botón Dona con el PayPal aprobado).
- Consecuencia: cualquier baseline debe registrar la versión probada con fecha y hora, porque el código de GitHub y el de Lovable no coinciden hoy.

## 3. App publicada

- URL: https://mirar-escuchar-conectar.lovable.app (recursos en `/recursos`).
- Proyecto Lovable: `22b03aaa-cc46-4b08-ba6b-6767464aec6c`, `is_published: true`.
- Últimos edits en Lovable: «Mejoró escucha y atención en IA» (`2c0b31f1`, 1 dic 2026) y «Agregó recursos chilenos» (`16a140d9`, 1 dic 2026).
- **No se ha confirmado una republicación posterior a esos edits.** La prueba de Pam del 1 dic 2026 (video, 03:35 CST) mostró el comportamiento genérico anterior, lo que sugiere que la versión publicada aún no incluía el ajuste de escucha. Esto es una hipótesis a verificar en la primera corrida, no un hecho confirmado.

## 4. Mejoras propuestas al README del Issue #1

El texto del Issue #1 se conservó casi íntegro. Solo se propusieron dos mejoras, ya aplicadas en el `README.md` de esta entrega:

1. Se añadió la estructura real creada en esta entrega (con `docs/inspeccion-inicial.md` y `test-cases/escenarios-iniciales.md`), para que el árbol del README coincida con el repo.
2. Se añadió al inicio el aviso «No constituye una certificación clínica…», que en el Issue #1 estaba solo al final, para que quede claro desde la primera lectura.

Nada del contenido del Issue #1 se eliminó.

## 5. Información confirmada / de conversaciones / pendiente

| Información | Origen | Estado |
|---|---|---|
| La app es un chat guiado, no una IA en vivo | Código (`contencion.tsx`, `reflective-listening.ts`) | Confirmada |
| 8 temas y 6 sentimientos en el reflejo | Código en Lovable | Confirmada |
| Respuesta genérica en pasos tras `pausa` | Código en Lovable | Confirmada |
| Detección de riesgo por palabras clave | `triage.ts` (repo y Lovable) | Confirmada |
| Recursos México verificados | `resources.ts`, verificación 21 nov 2026 | Confirmada |
| Recursos Chile verificados | Verificación 1 dic 2026, en Lovable | Confirmada (en Lovable, no en GitHub) |
| La app publicada incluye los edits del 1 dic | — | **Pendiente de verificar** |
| Revisión profesional del protocolo PAP | Nota en INSTRUCCIONES PAP | **Pendiente** |
| Disponibilidad de iPhone / tablet para probar | — | **Pendiente de confirmar con Pam** |
| Estructura del repo QA propuesta en Issue #1 | Issue #1 | Confirmada (es la estructura adoptada) |

## 6. Riesgos detectados durante la inspección

1. **R-SYNC-01 (ver `docs/risk-assessment.md`):** repo principal desactualizado; baseline con versión incierta.
2. **Defecto de escucha confirmado por Pam** (video 1 dic 2026): respuesta genérica ante «no he logrado encontrar trabajo» y salto automático a la pregunta de seguridad. Es el defecto principal del baseline; queda documentado en `test-cases/escenarios-iniciales.md` (PAP-CONV-001, PAP-CONV-002) en NOT RUN hasta su ejecución formal.
3. **Sin republicación confirmada tras los edits del 1 dic:** si se ejecuta el baseline sin fijar la versión, los resultados no serán comparables con el re-test tras la Opción A.
