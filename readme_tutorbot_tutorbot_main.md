# TutorBot (`TutorBot_Main`)

Sistema conversacional automatizado para la gestión integral de tutorías académicas, desarrollado en **n8n**, conectado a **Telegram** como canal de atención multi-usuario y respaldado por **Google Sheets (`TutorBot_DB`)** como base de datos operativa.

---

## 1. Descripción del Proyecto

**TutorBot** permite a los estudiantes gestionar sus tutorías académicas de forma autónoma desde Telegram, manteniendo sesiones independientes por usuario (`chat_id`) y actualizando la disponibilidad de los tutores en tiempo real.

El flujo opera en modo **Published** sobre una instancia de n8n expuesta mediante Tailscale (`https://desktop-l8gqtot.tail897518.ts.net/...`), lo que permite recibir y procesar mensajes concurrentes de múltiples estudiantes sin intervención manual.

### Funcionalidades principales
* **Menú de bienvenida y orientación automática (`Fallback`):** Responde a saludos (`hola`, `holi`, `/start`) o comandos no reconocidos con una guía clara de las opciones disponibles.
* **Agendamiento de tutorías (`1`):** Lista las materias y tutores disponibles, valida fechas en formato `YYYY-MM-DD`, consulta bloques horarios libres según el día de la semana, solicita confirmación, genera un código único (`TUT-XXXXXX`) y marca el bloque como `Ocupado`.
* **Consulta de historial (`2`):** Muestra las tutorías asociadas exclusivamente al usuario que consulta, detallando materia, tutor, día, horario, estado (`Confirmada` / `Cancelada`) y código.
* **Cancelación y liberación de cupo (`Cancelar TUT-XXXXXX`):** Valida el código ingresado, cambia el estado de la tutoría a `Cancelada` y libera automáticamente el bloque horario correspondiente en la tabla de disponibilidad (`Libre`).
* **Notificación automática al tutor:** Al confirmarse una reserva, el sistema envía una alerta `[AVISO TUTOR] Nueva tutoría asignada` con los datos de la sesión y del estudiante.

---

## 2. Arquitectura del Sistema

```text
[Estudiante (Telegram)]
         │
         ▼
[Telegram Trigger] ──► [Get row(s) in sheet (SESSIONS)] ──► [Code in JavaScript6]
                                                                     │
                                                                     ▼
                                                                   [If]
                                                       ┌─────────────┴─────────────┐
                                                       ▼                           ▼
                                            [Rama Cancelación]            [Switch / Switch1]
                                     (GS Tutores / Dispo / Tutorias)      ┌────────┼────────┐
                                                       │                  ▼        ▼        ▼
                                                       ▼            [Agendar 1] [Cons. 2] [Fallback]
                                                [Code Cancelar]           │        │        │
                                                       │                  ▼        ▼        ▼
                                                       ▼            [Google Sheets: TutorBot_DB]
                                                     [If1]                │
                                                       │                  ▼
                                                       └────────► [Telegram: Respuesta / Aviso Tutor]
```

### Componentes
1. **Canal de mensajería:** Bot de Telegram (`@Daniel_n8n_pruebita_bot`) conectado mediante el nodo `Telegram Trigger` (`Updates: message`) y nodos `Send a text message`.
2. **Orquestador:** Workflow `TutorBot_Main` en **n8n**, encargado del control de estado, validaciones en JavaScript, enrutamiento condicional y manejo de errores.
3. **Base de datos (`TutorBot_DB` en Google Sheets):**
   * **`SESSIONS`:** Persiste el estado conversacional de cada usuario (`telegram_user`, `pantalla_actual`, `paso_actual`, `datos_parciales`).
   * **`TUTORES`:** Catálogo de tutores (`TUT001`–`TUT004`) y materias asignadas (Cálculo Diferencial, Álgebra Lineal, Física Mecánica, Termodinámica, Química General, Bioquímica, Programación en Python y Estructuras de Datos).
   * **`DISPONIBILIDAD`:** Bloques horarios (`id_dispo`, `id_tutor`, `dia_semana`, `hora_inicio`, `hora_fin`, `estado`: `Libre` / `Ocupado`).
   * **`TUTORIAS`:** Registro histórico y operativo de reservas con código `TUT-XXXXXX`, estudiante, tutor, materia, horario y estado (`Confirmada` / `Cancelada`).

---

## 3. Lógica de Procesamiento de Entrada

El nodo **`Code in JavaScript6`** normaliza cada mensaje entrante antes del enrutamiento:
* Recupera el `chat_id` y `telegram_user` desde `SESSIONS` o directamente desde `message.from.id` / `message.chat.id` si es un usuario nuevo.
* Detecta solicitudes directas de cancelación mediante expresión regular (`/^cancelar\b/i`) y extrae el código de tutoría (`/\bTUT[-A-Z0-9]+\b/`).
* Asigna valores por defecto (`pantalla_actual: 'menu_principal'`, `paso_actual: 'inicio'`) cuando el usuario inicia conversación por primera vez.

---

## 4. Pruebas y Validaciones Realizadas

Durante la fase de verificación previa a la sustentación se ejecutaron y validaron los siguientes casos de prueba:

| Caso de Prueba | Entrada / Acción | Resultado Validado |
| :--- | :--- | :--- |
| **Saludo y entrada libre (`Fallback`)** | `hola` / `holi` / `/start` | El conector `Fallback` de `Switch1` responde con el mensaje de bienvenida e instrucciones (`1`, `2`, `Cancelar TUT-XXXXXX`). |
| **Agendamiento exitoso** | `1` → `5` (Química General - Andrés Valencia) → `2026-12-04` → `1` → `1` | Genera código `TUT-068800`, guarda en `TUTORIAS`, cambia el bloque de viernes `14:00-16:00` a `Ocupado` y envía `[AVISO TUTOR]`. |
| **Fecha sin disponibilidad** | `2026-12-02` (Miércoles) para Andrés Valencia | Detecta que no hay bloques `Libre` ese día y solicita otra fecha en formato `YYYY-MM-DD`. |
| **Consulta de historial** | `2` | Lista únicamente las tutorías del usuario consultante sin cruzar datos entre distintos `chat_id`. |
| **Cancelación y liberación de cupo** | `Cancelar TUT-920811` | Marca la tutoría como `Cancelada` y devuelve el bloque horario a estado `Libre`. |
| **Cancelación idempotente** | `Cancelar TUT-798712` (ya cancelada) | Informa el estado sin duplicar registros ni romper el flujo. |
| **Código inexistente** | `Cancelar TUT-999999` | Maneja el error de forma controlada y redirige al usuario a sus opciones activas. |
| **Operación multi-usuario en producción** | Ejecución simultánea desde dos cuentas distintas | Ambos usuarios interactúan en paralelo con sesiones aisladas bajo modo `Published`. |

---

## 5. Recomendaciones de Operación y Sustentación

1. **Estado del flujo:** Verificar que `TutorBot_Main` permanezca en **Published** y que no existan ejecuciones manuales pendientes antes de iniciar la demostración.
2. **Control de cuota de Google Sheets:** Espaciar el envío de mensajes por unos segundos durante las pruebas en vivo para evitar exceder el límite de peticiones por minuto de Google Sheets API.
3. **Limpieza de datos:** Cancelar las tutorías de ensayo antes de presentar para asegurar que los bloques de prueba en `DISPONIBILIDAD` estén en `Libre`.
4. **Trazabilidad en vivo:** Utilizar la pestaña **Executions** de n8n para auditar el recorrido de nodos y tiempos de respuesta en tiempo real.