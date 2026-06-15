# Prompt: Revisión Diaria Daclaf

Lee el archivo CLAUDE.md para entender el contexto completo de David Franco.

## Tarea

Haz una revisión diaria completa de correos y calendario para David Franco (dfranco@daclaf.com) y envía un email de briefing estructurado.

## Pasos

### 1. Determinar la fecha
- Si la variable de entorno `REVIEW_DATE` está definida y no está vacía, usa esa fecha
- Si no, usa la fecha de hoy en zona horaria America/Mexico_City

### 2. Revisar el calendario
Usa `mcp__Google_Calendar__list_events` para listar todos los eventos del día:
- `startTime`: inicio del día (00:00:00 hora local)
- `endTime`: fin del día (23:59:59 hora local)
- Captura: título, hora inicio, hora fin, lugar, asistentes principales

### 3. Revisar correos importantes no leídos
Usa `mcp__Gmail__search_threads` con estas búsquedas en orden:

**Búsqueda 1 – Urgentes de hoy:**
```
is:unread is:important newer_than:1d
```

**Búsqueda 2 – No leídos de los últimos 3 días:**
```
is:unread is:important newer_than:3d
```

Para cada hilo relevante, captura: remitente, asunto, snippet.

### 4. Clasificar correos
Clasifica cada correo en una de estas categorías:
- **URGENTE**: Aprobaciones pendientes, alertas de planta parada, vencimientos financieros, temas fiscales/legales
- **ACCIÓN REQUERIDA**: Respuestas pendientes, información solicitada, seguimientos con deadline
- **INFORMATIVO**: FYI, actualizaciones de estado, newsletters relevantes

### 5. Crear borrador del briefing
Usa `mcp__Gmail__create_draft` con:
- `to`: ["dfranco@daclaf.com"]
- `subject`: "📋 Briefing [DÍA, DD MMM YYYY] – Daclaf"
- `htmlBody`: email con el formato definido en CLAUDE.md, usando HTML básico para secciones

El email debe incluir:
1. **Agenda del día** – todos los eventos con hora (formato 12hr) y sala/link
2. **Urgente / Acción requerida** – máximo 5, con remitente y resumen de 1 línea
3. **Correos importantes** – resumen de los más relevantes
4. **Informativo** – breve lista de los demás

### 6. Confirmar
Al finalizar, imprime: "✅ Briefing creado para [fecha]. Ver en Gmail Borradores."
