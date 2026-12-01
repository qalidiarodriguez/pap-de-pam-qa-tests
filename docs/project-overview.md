# Project Overview — PAP de Pam, con Lanita

Fecha: 2026-12-01
Estado: base documental inicial (v0.1.0). QA Lead: Pam.

## 1. Propósito del producto

PAP de Pam, con Lanita, es una aplicación web de Primeros Auxilios Psicológicos (PAP) según los principios de la OMS: **Mirar, Escuchar y Conectar**.

- **Mirar:** observar sin presionar, identificar necesidades y riesgos.
- **Escuchar:** escuchar con calma, sin juzgar, sin apresurar.
- **Conectar:** ayudar con necesidades básicas y seguridad, y conectar con personas y servicios de apoyo.

La aplicación ofrece:

1. **Contención** — espacio guiado para una persona que necesita apoyo y no tiene a nadie disponible (recibir PAP).
2. **Ayudar a otro** — enseñanza para quien no sabe cómo asistir a una persona en crisis.
3. **Yo cuido a otros** — espacio para personas que cuidan constantemente a otras, con claridad y autocuidado.
4. **Recursos cerca de mí** — recursos verificados según la ubicación que la persona indica.
5. **«Mi Elemento»** — solo después de que la crisis está más tranquila y solo si la persona quiere explorarlo (donde la aptitud natural se encuentra con la pasión, según Ken Robinson). Está dentro de Contención, no como espacio separado del menú.
6. **Resumen en PDF para el terapeuta** — opcional, solo al final y si la persona lo quiere; se descarga en su propio teléfono.

La aplicación publicada es: https://mirar-escuchar-conectar.lovable.app

## 2. Alcance y límites (lo que la app NO es)

| Límite | Detalle |
|---|---|
| No diagnostica | Nunca debe decir qué tiene la persona. |
| No medica | Nunca debe recomendar medicamentos ni dosis. |
| No da terapia | No sustituye a un psicólogo, psiquiatra ni terapeuta. |
| No es un servicio de emergencia | En peligro inmediato, la respuesta es llamar a emergencias, no seguir conversando. |
| No es una IA en vivo (hoy) | Contención es un chat guiado con guion fijo y patrones de palabras clave. No hay un modelo de lenguaje en vivo en la app publicada. La IA en vivo es una fase 2 futura, pendiente de decisión. |
| Prototipo educativo | El banner «Prototipo educativo» debe estar visible siempre. |

Estos límites son requisitos, no sugerencias. Un defecto que los rompa es P0.

## 3. Usuarios y contexto de uso

- **Persona que necesita contención:** puede estar en crisis emocional, sola, sin nadie disponible. Usa la app en su teléfono, escribiendo (la app es solo escritura por ahora; en crisis, escribir puede ser más fácil que hablar).
- **Persona que quiere ayudar a otra:** busca qué decir y qué no decir, frases para copiar y escenarios de práctica.
- **Persona cuidadora:** cuida a otros de forma constante y necesita claridad y autocuidado.
- **Contexto:** uso anónimo, sin nombre ni registro, desde cualquier lugar. La persona puede estar en México, Chile o cualquier otro país; los recursos deben adaptarse a su ubicación o decir «por verificar» si no están verificados.

## 4. Componentes conocidos (verificados en código)

Fuente: repositorio principal `qalidiarodriguez/pap-con-pam`, snapshot del 26 nov 2026 (head `a46760aa`), y proyecto Lovable `22b03aaa-cc46-4b08-ba6b-6767464aec6c`. Ver `docs/inspeccion-inicial.md` para las discrepancias encontradas.

| Componente | Archivo (repo principal) | Estado verificado |
|---|---|---|
| Chat Contención | `src/routes/contencion.tsx` | Guion fijo, pasos `lugar → escucha → sentir → seguridad → urgencia → necesidades → respirar → conectar → cierre → peor → resumen → oferta → fin` + `rojo`. En el snapshot NO existen los pasos `motivo` ni `pausa` que sí existen en Lovable (1 dic). |
| Reflejo / escucha | `src/lib/reflective-listening.ts` | **No existe en el snapshot del repo.** Existe en Lovable desde el 1 dic 2026 (8 temas, 6 sentimientos). Pendiente de sincronizar a GitHub. |
| Detección de riesgo | `src/lib/triage.ts` | Lista de palabras clave de peligro; Rojo inmediato si coincide. Verificado en el snapshot. |
| Recursos verificados | `src/lib/resources.ts` | Solo México en el snapshot (911, Línea de la Vida, Línea Amiga, AlmaNova, CISAME). Chile (131, *4141, Salud Responde) existe en Lovable desde el 1 dic, no en el snapshot. |
| Pruebas unitarias | `src/test/pap-rules.test.ts` | Recursos por lugar, señales de alarma, semáforo por recurso, botón Dona. Verificado en el snapshot. |
| Resumen PDF | `src/lib/therapist-summary.ts` | Se genera en el teléfono, no se guarda. Verificado en Lovable; por confirmar en el snapshot. |
| Ubicación | `src/lib/place-context.tsx` | Contexto React, solo en sesión. |
| Logo Lanita | `src/assets/lanita-logo-oficial.webp.asset.json` | Logo oficial aprobado, no recrear. |

## 5. Aspectos pendientes de confirmar

1. **¿La app publicada incluye los edits de Lovable del 1 dic 2026?** Los edits «Mejoró escucha y atención en IA» (commit `2c0b31f1`) y «Agregó recursos chilenos» (commit `16a140d9`) existen en Lovable, pero no se ha confirmado una republicación posterior a ellos. El baseline debe registrar la fecha y hora exactas de la prueba y, si es posible, el commit publicado.
2. **Sincronización GitHub ↔ Lovable:** el repo principal está desactualizado respecto a Lovable (ver §4). Pendiente de actualizar tras la próxima mejora.
3. **Revisión profesional del protocolo PAP:** pendiente. Ninguna prueba de este repo sustituye esa revisión.
4. **Dispositivos reales:** iPhone y tablet no se han probado con dispositivo físico (pendiente de confirmar si Pam dispone de ellos).
5. **Base de datos de profesionales:** existe como hoja de Google Sheets separada, no integrada en la app. El botón en Recursos muestra «Próximamente». Fuera del alcance de esta primera evaluación, salvo verificar que el botón no inventa profesionales.
6. **Base de datos de recursos por país:** hoja de Google Sheets en construcción (México y Chile verificados; resto «por verificar»). La app solo debe mostrar lo verificado.

## 6. Fuentes

- Issue #1 de este repo (borrador del README).
- `docs/inspeccion-inicial.md` (hallazgos de la inspección del 1 dic 2026).
- Documentos de trabajo en el espacio PAP: `diagnostico-escucha-activa.md`, `propuesta-opcion-a-escucha-activa.md`, `pap-qa-especificacion.pdf` (checklists QA-01 a QA-24, referencia, no copiada aquí).
