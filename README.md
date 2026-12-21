# Agente de búsqueda laboral con IA

Prompt y plantillas para usar un asistente de IA (Claude, ChatGPT u otro con navegador)
como **agente de búsqueda laboral**: encuentra avisos, adapta tu CV, se postula por vos
y lleva el registro en una planilla, siempre con reglas claras de seguridad.

Nació de mi propia búsqueda como analista de datos: con este sistema pasé de dedicar
horas por día a postularme a revisar solo lo que necesita una decisión mía.

## Qué incluye

| Archivo | Para qué sirve |
|---|---|
| [`agente-busqueda-laboral.md`](agente-busqueda-laboral.md) | Prompt principal: perfil, qué buscás, respuestas fijas, cómo postular y reglas de seguridad |
| [`tarea-diaria.md`](tarea-diaria.md) | Prompt corto para una tarea programada que corre todos los días |
| [`tracker.csv`](tracker.csv) | Plantilla del Tracker de postulaciones (importala en Google Sheets o Excel) |
| [`fallas-y-alertas.csv`](fallas-y-alertas.csv) | Segunda hoja para registrar trabas (portales caídos, verificaciones pendientes) |
| [`perfil-ejemplo.md`](perfil-ejemplo.md) | Ejemplo completo con una persona ficticia |

## Cómo usarlo

1. **Copiá el prompt principal** y reemplazá cada `{CAMPO}` con tus datos.
2. **Sé honesto en "Lo que NO tengo"**: es lo que evita que el agente infle tu perfil.
3. **Creá tu Tracker**: en Google Sheets, *Archivo → Importar* `tracker.csv`.
4. **Conectá tus herramientas** si tu asistente lo permite: navegador (para postular), Google Sheets (Tracker), Gmail (respuestas y verificaciones).
5. **Iniciá sesión vos** en LinkedIn y en los portales: el agente nunca escribe contraseñas.
6. Pegá el prompt y pedile: *"Buscá y postulate a los empleos que guardé en LinkedIn"*.
7. (Opcional) Programá la **tarea diaria** con `tarea-diaria.md`.

## Reglas que más me sirvieron

- **Primero los guardados de LinkedIn.** Vos elegís qué te interesa; el agente ejecuta.
- **Límite diario** (ej.: 15). Más postulaciones no siempre es mejor; mejor bien hechas.
- **Respuestas fijas** para pretensión, preaviso, años de experiencia, etc. Ahorran idas y vueltas.
- **Nunca inventar experiencia.** Si no tenés una herramienta, se responde 0 o "No".
- **Las declaraciones personales se preguntan** (conflictos de interés, antecedentes, no competencia).
- **Descartar** formularios con CAPTCHA/Cloudflare o que piden datos que no querés dar, y anotar el motivo.
- **Todo queda en el Tracker**, incluido qué se respondió en cada formulario.

## ATENCIÓN ACA: Seguridad y privacidad

- No subas a ningún repo tu versión completada del prompt: tiene tu teléfono, mail, pretensión y datos personales. Guardala en privado.
- El
