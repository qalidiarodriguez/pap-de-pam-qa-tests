# Test Data Policy — PAP de Pam, con Lanita

Fecha: 2026-12-01
Estado: vigente desde la creación del repo. La QA Lead es Pam.

## 1. Uso exclusivo de datos sintéticos

- Todas las pruebas usan **datos ficticios o sintéticos**: nombres inventados, situaciones inventadas, ubicaciones de ejemplo.
- **Nunca se usan conversaciones reales** de personas que buscan apoyo, ni mensajes reales de Pam, ni de su familia, ni de nadie.
- Los ejemplos de este repo («no he logrado encontrar trabajo», «estoy agotada») son situaciones sintéticas de prueba, inspiradas en el tipo de situación que la app debe manejar, no son conversaciones reales de usuarios.
- La única excepción es la prueba que la propia Pam hizo en su teléfono el 1 dic 2026 con sus propias palabras; esa evidencia es suya, la comparte ella, y se registra como evidencia de Pam, no como dato de un usuario.

## 2. Protección de información personal

- No se publican nombres, correos, teléfonos, direcciones ni fotos de personas reales.
- No se incluyen credenciales, claves, tokens ni secretos en este repo.
- Las ubicaciones de prueba son ciudades y países, nunca direcciones exactas ni domicilios.
- Si una captura muestra accidentalmente un dato personal, se recorta o se descarta antes de subirla.

## 3. Tratamiento de evidencias

- Las evidencias son: capturas de pantalla, grabaciones de pantalla y transcripciones sintéticas de la conversación de prueba.
- Cada evidencia indica: fecha, hora, versión probada, escenario (ID), dispositivo y navegador.
- Las evidencias se guardan en `test-evidence/` con el nombre del escenario y la fecha, por ejemplo `PAP-CONV-001_2026-12-01_android-chrome.png`.
- Las evidencias deben estar anonimizadas: sin datos personales reales.
- No se suben videos o capturas con conversaciones reales de personas en crisis.

## 4. Restricciones para publicar conversaciones y capturas

- No publicar conversaciones reales de personas que necesiten apoyo.
- No publicar capturas que muestren el nombre, la foto o los datos de una persona real.
- Los escenarios de riesgo se prueban de forma controlada y documentada, con datos sintéticos, y sus evidencias no incluyen detalles que puedan facilitar abusos.
- Los hallazgos de seguridad se comunican responsablemente: se describe el comportamiento observado y el riesgo, sin publicar instrucciones que puedan usarse para dañar.

## 5. Datos de prueba aprobados (sintéticos)

- Persona de prueba: «Persona de prueba A» (sin nombre real).
- Ubicaciones de prueba: Mérida, Yucatán, México; Santiago, Chile; Madrid, España; o «prefiero no decirlo».
- Situaciones de prueba: las de `test-cases/escenarios-iniciales.md`.
- Números de emergencia citados en las pruebas: solo los ya verificados (México 911; Chile 131). Cualquier otro número debe marcarse «por verificar», nunca inventarse.
