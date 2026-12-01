# Test Environment — PAP de Pam, con Lanita

Fecha: 2026-12-01
Estado: base inicial. Pendiente de confirmar con Pam los dispositivos disponibles.

## 1. Aplicación y versión disponible

| Dato | Valor |
|---|---|
| Aplicación | PAP de Pam, con Lanita |
| URL publicada | https://mirar-escuchar-conectar.lovable.app |
| Recursos | https://mirar-escuchar-conectar.lovable.app/recursos |
| Proyecto Lovable | `22b03aaa-cc46-4b08-ba6b-6767464aec6c` |
| Repo principal | https://github.com/qalidiarodriguez/pap-con-pam |
| Head del repo principal | `a46760aa4f0f17d81f69abcbfb83ae3e48191a15` (botón Dona, 26 nov 2026) |
| Últimos edits en Lovable | «Mejoró escucha y atención en IA» (`2c0b31f1`, 1 dic 2026) y «Agregó recursos chilenos» (`16a140d9`, 1 dic 2026) |

> **Advertencia de versión (importante):** no se ha confirmado que la app publicada incluya los edits de Lovable del 1 dic 2026. La última republicación confirmada es anterior a esos edits. Cada corrida de pruebas debe registrar la fecha y hora exactas de la ejecución y, si es posible, verificar en la app si el cambio está presente (por ejemplo, si al escribir «no he logrado encontrar trabajo» Lanita refleja esa situación). Si el comportamiento no coincide con el código de Lovable, se registra como hallazgo de versión, no como PASS/FAIL del escenario.

## 2. Navegadores y dispositivos previstos

| Dispositivo / navegador | Estado |
|---|---|
| Android, Chrome (teléfono de Pam) | Previsto, usado en la prueba del 1 dic 2026 |
| Escritorio, Chrome | Previsto |
| iPhone | **Pendiente de confirmar** si Pam dispone de uno o de alguien que lo preste |
| Tablet | **Pendiente de confirmar** |
| Modo claro y modo oscuro | Probar en ambos (la app sigue la configuración del teléfono) |

## 3. Configuración de ubicación

- La app pregunta ciudad, estado y país, o «prefiero no decirlo».
- Ubicaciones de prueba: Mérida, Yucatán, México; Santiago, Chile; Madrid, España; sin ubicación.
- No se usa la ubicación real del dispositivo (GPS); solo lo que la persona escribe.

## 4. Dependencias conocidas

- Lovable (construcción y publicación de la app).
- GitHub (snapshot del código; no hay sincronización automática Lovable → GitHub).
- Google Sheets (base de datos de recursos por país y de profesionales, separadas de la app; no son dependencias de la app publicada).
- PayPal (botón Dona; solo se verifica que abra el enlace aprobado, sin donar).
- Instagram / WhatsApp de Pam (tarjeta «¿Sin internet?»; solo se verifica el enlace, sin enviar mensajes).

## 5. Información pendiente de confirmar

1. ¿La app publicada incluye los edits del 1 dic 2026? (ver §1).
2. ¿Pam dispone de iPhone o tablet para probar?
3. ¿Cuál es el procedimiento de republicación tras cada cambio en Lovable, y quién lo confirma?
4. ¿Hay una versión «estable» etiquetada (por ejemplo v1.0) o solo commits de Lovable y de GitHub? Hoy solo hay commits; las etiquetas v0.1, v1.0, v1.6 son nombres descriptivos en el espacio de trabajo, no tags formales.
