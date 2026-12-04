# 🤖 TutorBot – Sistema de Asesorías Académicas

Sistema de gestión de tutorías académicas que integra **Telegram** (interfaz del estudiante), **n8n** (automatización) y **Google Sheets** (base de datos). El estudiante agenda, consulta y cancela tutorías escribiéndole a un bot, sin salir de Telegram.

> **Estado:** ✅ Funcionando con infraestructura y credenciales propias (n8n local + túnel ngrok + Google Cloud OAuth2).

---

## 📑 Tabla de contenido

1. [Descripción general](#-descripción-general)
2. [Arquitectura](#-arquitectura)
3. [Funcionalidades del bot](#-funcionalidades-del-bot)
4. [Base de datos (Google Sheets)](#-base-de-datos-google-sheets)
5. [Cambios e implementaciones realizadas](#-cambios-e-implementaciones-realizadas)
6. [Guía de instalación paso a paso](#-guía-de-instalación-paso-a-paso)
7. [Problemas encontrados y soluciones](#-problemas-encontrados-y-soluciones)
8. [Pruebas de funcionamiento](#-pruebas-de-funcionamiento)
9. [Cómo ejecutar el proyecto cada vez](#-cómo-ejecutar-el-proyecto-cada-vez)
10. [Estructura del repositorio](#-estructura-del-repositorio)

---

## 📌 Descripción general

TutorBot permite a los estudiantes:

- Agendar una tutoría eligiendo materia, fecha y tutor disponible.
- Consultar las tutorías registradas y su estado.
- Cancelar una tutoría activa con su código.

Todo el flujo se orquesta en **n8n**, que recibe los mensajes desde Telegram, consulta y actualiza las hojas de Google Sheets y responde automáticamente al usuario.

---

## 🏗️ Arquitectura

```
┌────────────┐    mensaje     ┌──────────────┐   lectura/escritura   ┌────────────────┐
│  Telegram  │ ─────────────► │     n8n      │ ◄───────────────────► │ Google Sheets  │
│ (Estudiante)│ ◄───────────── │ (local, npm) │                       │ (TutorBot_DB)  │
└────────────┘   respuesta    └──────┬───────┘                       └────────────────┘
                                     │
                              webhook público
                                     │
                              ┌──────┴───────┐
                              │ ngrok (túnel)│
                              │ dominio fijo │
                              └──────────────┘
```

| Componente | Tecnología | Función |
|---|---|---|
| Interfaz | Telegram Bot (BotFather) | Recibe y envía mensajes |
| Automatización | n8n 2.48.5 (instalado con npm) | Orquesta la lógica del flujo |
| Base de datos | Google Sheets | Guarda tutores, disponibilidad y tutorías |
| Conectividad | ngrok (dominio estático gratuito) | Expone n8n local para el webhook de Telegram |
| Autenticación | Google Cloud OAuth 2.0 | Permite a n8n acceder a Sheets y Drive |

---

## 💬 Funcionalidades del bot

| Comando | Acción |
|---|---|
| `start` | Mensaje de bienvenida con el menú de opciones |
| `1` | Agendar una tutoría (materia → fecha → tutor → confirmación → notificación) |
| `2` | Consultar las tutorías registradas del usuario |
| `Cancelar TUT-XXXXXX` | Cancelar una tutoría activa usando su código |

**Estados de una tutoría:** `Solicitada` → `Asignada` → `Confirmada` → `Finalizada` (o `Cancelada`).

---

## 🗄️ Base de datos (Google Sheets)

Archivo **TutorBot_DB** con las hojas:

| Hoja | Contenido |
|---|---|
| `TUTORES` | Tutores registrados y sus materias |
| `DISPONIBILIDAD` | Horarios disponibles por tutor |
| `TUTORIAS` | Tutorías creadas, con código, estado, día y hora |
| `SESSIONS` | Estado de la conversación de cada usuario en el bot |

---

## 🛠️ Cambios e implementaciones realizadas

El flujo original funcionaba con las credenciales de otro integrante del equipo. En esta versión se migró todo a **infraestructura y credenciales propias**:

### 1. Entorno propio de n8n
- Instalación y ejecución de **n8n en local con npm** (Node.js v24).
- Habilitación de la ejecución de scripts de PowerShell (`RemoteSigned`) para poder iniciar n8n.
- Configuración de la variable `WEBHOOK_URL` para que n8n use la dirección pública.

### 2. Túnel público con ngrok
- Creación de cuenta en ngrok y configuración del `authtoken`.
- Uso de un **dominio estático gratuito** (`*.ngrok-free.dev`), de modo que la URL no cambia al reiniciar.
- Corrección del puerto del túnel: de `8080` a `5678`, que es el puerto real de n8n.

### 3. Bot de Telegram propio
- Creación del bot con **BotFather** (`CaroparraBot`).
- Nueva credencial de Telegram en n8n con el token propio.
- Registro automático del webhook de Telegram al publicar el flujo.

### 4. Integración propia con Google Sheets (OAuth 2.0)
- Creación de un proyecto en **Google Cloud Console**.
- Habilitación de **Google Sheets API** y **Google Drive API**.
- Configuración de la **pantalla de consentimiento OAuth** (tipo Externo, modo de prueba) y registro de la cuenta como **usuario de prueba**.
- Creación de un **ID de cliente OAuth** (aplicación web) con la URI de redirección:
  `https://<tu-dominio>.ngrok-free.dev/rest/oauth2-credential/callback`
- Nueva credencial **Google Sheets OAuth2 API** en n8n, conectada con *Sign in with Google*.
- Reasignación de la credencial propia en **todos los nodos de Google Sheets** del flujo y selección del documento y la hoja correspondientes.

### 5. Corrección de errores del flujo
- Se corrigió el nodo **"Enviar mensaje de texto13"** (mensaje de bienvenida): su campo **ID de chat** apuntaba a un nodo que no existía en el flujo. Se reemplazó por una expresión que lee el chat del trigger:
  ```
  {{ $('Telegram Trigger').item.json.message.chat.id }}
  ```
- Se publicó nuevamente el flujo para que las ejecuciones reales usaran la versión corregida.

---

## 🚀 Guía de instalación paso a paso

### Requisitos
- Windows con **Node.js** instalado
- Cuenta de **ngrok** (gratuita)
- Cuenta de **Google** y proyecto en **Google Cloud**
- Bot de Telegram creado con **BotFather**

### 1. Instalar n8n
```bash
npm install -g n8n
```

### 2. Permitir scripts en PowerShell (solo una vez)
```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

### 3. Configurar ngrok
```bash
ngrok config add-authtoken TU_TOKEN
ngrok http --url=<tu-dominio>.ngrok-free.dev 5678
```

### 4. Iniciar n8n con la URL pública
En otra ventana de PowerShell:
```powershell
$env:WEBHOOK_URL="https://<tu-dominio>.ngrok-free.dev/"
n8n start
```

### 5. Configurar Google Cloud
1. Crear un proyecto en [Google Cloud Console](https://console.cloud.google.com).
2. **Biblioteca** → habilitar *Google Sheets API* y *Google Drive API*.
3. **Pantalla de consentimiento OAuth** → tipo *Externo* → agregar tu correo en *Usuarios de prueba*.
4. **Credenciales → Crear credenciales → ID de cliente de OAuth** → *Aplicación web*.
5. En *URIs de redirección autorizados* agregar:
   `https://<tu-dominio>.ngrok-free.dev/rest/oauth2-credential/callback`
6. Copiar el **ID de cliente** y el **Secreto de cliente**.

### 6. Crear las credenciales en n8n
- **Telegram API:** pegar el token entregado por BotFather.
- **Google Sheets OAuth2 API:** pegar ID y secreto de cliente → *Sign in with Google* → aceptar los permisos de Sheets y Drive.

### 7. Importar y publicar el flujo
1. En n8n: menú ⋯ → **Import from file** → seleccionar `TutorBot_Main.json`.
2. Asignar las credenciales propias a los nodos de Telegram y Google Sheets.
3. Seleccionar el documento **TutorBot_DB** y la hoja correcta en cada nodo de Sheets.
4. Pulsar **Publicar**.

---

## 🧯 Problemas encontrados y soluciones

| Problema | Causa | Solución |
|---|---|---|
| `n8n.ps1 no se puede cargar` en PowerShell | Ejecución de scripts deshabilitada en Windows | `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned` |
| Telegram no llegaba a n8n | ngrok apuntaba al puerto `8080` | Reiniciar el túnel apuntando al puerto `5678` |
| La pantalla de credenciales pedía elegir una API | Se estaba creando una *Clave de API* en lugar de un *ID de cliente OAuth* | Crear un **ID de cliente de OAuth** (aplicación web) |
| `Error 403: access_denied` al conectar Google | App en modo prueba y cuenta no registrada | Agregar el correo como **usuario de prueba** |
| `La API de Google Drive no se ha utilizado… o está deshabilitada` | Drive API sin habilitar en el proyecto | Habilitar **Google Drive API** (y Sheets API) en la Biblioteca |
| Aviso: *"n8n no puede escuchar pruebas y producción al mismo tiempo"* | Telegram solo permite un webhook por bot; el flujo ya estaba publicado | Probar escribiendo al bot con el flujo publicado, o anular la publicación para usar *Ejecutar* |
| Nodo 13: *"No se pudo encontrar el recurso que solicita"* | El **ID de chat** referenciaba un nodo inexistente | Usar `{{ $('Telegram Trigger').item.json.message.chat.id }}` y volver a **Publicar** |
| Los cambios no se reflejaban en el bot | El bot usa la versión **publicada** del flujo | Publicar de nuevo tras cada cambio |

---

## ✅ Pruebas de funcionamiento

- **Túnel de ngrok:** activo, apuntando al puerto `5678` de n8n y registrando las peticiones entrantes.
- **n8n:** inicia en el puerto `5678` y reconoce la dirección pública de ngrok como acceso al editor.
- **Credencial de Google Sheets:** propia, conectada con *Sign in with Google* y asignada a los nodos del flujo.
- **Ejecución en n8n:** el flujo completo se ejecuta en verde (Telegram Trigger → Sheets → Código → Switch → respuesta).
- **Prueba en Telegram:** el bot responde automáticamente:
  - `start` → mensaje de bienvenida con el menú.
  - `2` → listado de tutorías registradas (por ejemplo, *Química General* – Cancelada, *Termodinámica* – Confirmada).

---

## ▶️ Cómo ejecutar el proyecto cada vez

1. **Ventana 1 – ngrok:**
   ```bash
   ngrok http --url=<tu-dominio>.ngrok-free.dev 5678
   ```
2. **Ventana 2 – n8n:**
   ```powershell
   $env:WEBHOOK_URL="https://<tu-dominio>.ngrok-free.dev/"
   n8n start
   ```
3. Abrir `https://<tu-dominio>.ngrok-free.dev` y verificar que el flujo esté **Publicado**.
4. Escribirle al bot en Telegram.

> ⚠️ Mantén ambas ventanas abiertas mientras uses el bot. Si cierras alguna, el bot deja de responder.

---

## 📂 Estructura del repositorio

```
Proyecto_TutorBot_ApellidoNombre/
├── README.md
└── TutorBot_Main.json        # Flujo de n8n exportado
```

> 🔒 **Seguridad:** no subas a GitHub el token del bot, el ID/secreto de cliente de Google ni el `authtoken` de ngrok. Al exportar el `.json`, n8n no incluye los secretos de las credenciales.

---

## 👩‍💻 Autora

**Carolina** – Técnico de Programación en Software e Inteligencia Artificial, CampusLand (San Gil, Santander, Colombia).
