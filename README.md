# Control de Calidad Alco (APP INSTRUCTIVOS ALCO)

Plataforma web de **gestión de calidad** de **Alco S.A.S. (Alco Windows & Doors)**. Reúne en un solo lugar los instructivos de control, los estándares y la documentación de cada proceso productivo, y ofrece al equipo de Calidad un portal de administración para publicar y mantener esa información, de modo que supervisores y colaboradores de planta la consulten desde el computador o desde el celular.

El objetivo del proyecto es poner la información técnica al servicio del equipo de gestión de calidad y que esa misma información la usen los supervisores y colaboradores de cada área, apoyando la **mejora continua** de los procesos de la empresa.

- **Aplicación publicada:** <https://app-instructivos-alco.vercel.app/>
- **Portal de administración:** <https://app-instructivos-alco.vercel.app/crm/login>
- **Registro público de asistencia a divulgaciones:** <https://app-instructivos-alco.vercel.app/asistencia>

---

## Contenido

1. [Qué incluye](#qué-incluye)
2. [Procesos productivos y módulos](#procesos-productivos-y-módulos)
3. [Portal de administración](#portal-de-administración)
4. [Estructura del proyecto](#estructura-del-proyecto)
5. [Tecnologías empleadas](#tecnologías-empleadas)
6. [Base de datos y almacenamiento](#base-de-datos-y-almacenamiento)
7. [Seguridad](#seguridad)
8. [Puesta en marcha](#puesta-en-marcha)
9. [Variables de entorno](#variables-de-entorno)
10. [Despliegue](#despliegue)
11. [Reglas de desarrollo](#reglas-de-desarrollo)

---

## Qué incluye

El proyecto tiene dos partes que comparten la misma base de datos:

| Parte | Quién la usa | Ruta | Acceso |
| --- | --- | --- | --- |
| **Aplicación de consulta** | Supervisores y colaboradores de planta | `/` | Abierto, sin inicio de sesión |
| **Portal de administración (CRM)** | Equipo de Calidad | `/crm` | Correo y contraseña, con perfiles de administrador y editor |

Funciones principales de la aplicación de consulta:

- **Menú de módulos de planta:** tarjetas de los nueve procesos productivos con buscador por proceso, código o área, estado de vigencia y semáforo de salud (porcentaje de consultas que se resuelven sin escalar a Calidad).
- **Detalle de cada proceso:** publicaciones, documentación vigente, formularios, inspecciones y demás módulos según el proceso (ver la siguiente sección).
- **Instructivos de Control:** biblioteca de instructivos organizada por carpetas (generales y por áreas), con orden alfabético y visor de cada documento.
- **Dashboard operativo:** indicadores de inspecciones en campo y de metrología, con selector de periodo (7, 30 y 90 días), tarjetas de resumen, gráficos y actualización automática cada minuto.
- **Asistente IA de Calidad:** chat flotante que responde preguntas sobre cada proceso con **RAG** (búsqueda semántica sobre los PDF cargados), con respaldo entre varios modelos.
- **Código QR por proceso** para abrir directamente el módulo desde la planta.
- **Aplicación instalable (PWA)** y opción **Guardar sin conexión** para consultar un proceso sin internet.
- **Notificaciones push** cuando se publica algo nuevo en un proceso.
- **Registro público de asistencia** (`/asistencia`): un único enlace, con código QR, donde cualquier colaborador elige el comunicado o la divulgación, escribe su nombre y su cédula, elige su proceso o sección y firma con el dedo.

## Procesos productivos y módulos

Los nueve procesos se definen en `src/data/processesData.ts`:

1. Control Calidad
2. Perfilería y Corte
3. Pintura
4. Troquelados y Mecanizado
5. Felpa y Empaques
6. Vidrio Crudo y Templado
7. Ensamble
8. Despachos y Transporte
9. Instalación

Cada proceso muestra las pestañas que le corresponden:

| Módulo | Dónde aparece | Descripción |
| --- | --- | --- |
| **Principal** | Todos los procesos | Publicaciones y avisos del proceso, con comentarios y opción de recibir notificaciones. |
| **Documentación del Proceso** | Todos | Documentos vigentes del proceso. Los PDF alimentan al asistente IA. |
| **Matriz de Autonomía** | Todos (configurable) | Quién puede decidir qué en cada control del proceso. |
| **Formularios** | Control Calidad | Formularios de inspección que se abren dentro de la aplicación. |
| **Inspecciones en Campo** | Control Calidad | Registro, búsqueda y edición de inspecciones por orden de producción, área y plano; carga masiva desde Excel; fotos y medidas. |
| **Metrología Pro** | Control Calidad | Entregas y reposiciones de instrumentos de medición y certificados de calibración, con alertas de vencimiento y exportación a PDF. |
| **Reclamos a Proveedores** | Control Calidad | Informe de no conformidad (materia prima, accesorio o insumo) con redacción asistida por IA, fotos tomadas con la cámara, comentarios y marcas (recuadro, círculo, flecha y etiqueta), y exportación a PDF y Word con la plantilla de Alco. |
| **Comunicados y Procedimientos** | Control Calidad | Comunicados y procedimientos con redacción asistida, dictado por voz, adjuntos temporales, imágenes con título y marcas, firmas dibujadas en la aplicación y exportación a Word y PDF. Incluye las **divulgaciones**: planilla de asistencia con firma y enlace de registro. |
| **Tareas** | Control Calidad | Tablero de tareas del área de Calidad, con responsables, comentarios y adjuntos. |
| **Validación de Matriz** | Perfilería y Corte | Revisión de la ficha de matriz con la cámara del dispositivo y visión artificial. |
| **Criterios NTC 1909** | Vidrio Crudo y Templado | Criterios de aceptación y rechazo de defectos en vidrio según la NTC 1909:2023. |
| **Verificaciones del Supervisor** | Ensamble | Verificación por unidad que registra el supervisor, auditada luego por Calidad. |
| **Buzón de mejoras** | Todos | Propuestas de mejora de los colaboradores, con seguimiento del estado hasta su cierre. |

## Portal de administración

El portal está en `/crm` y se abre desde la aplicación:

- **En computador:** oprimir **Control+Q** (no funciona mientras se escribe en un campo de texto).
- **En celular:** tocar el **engranaje** de la parte superior, junto al botón Salir.
- **Directo:** `/crm/login`.

Secciones del menú lateral: Principal, Comentarios, Documentos, Instructivos de Control, Base de Conocimiento, Videos, Formularios de Inspección, Inspecciones en Campo, Metrología Pro, Autonomía, Verificaciones del Supervisor, Buzón de Mejoras, **Usuarios** y **Auditoría**.

| Perfil | Permisos |
| --- | --- |
| **Administrador** | Administra todos los contenidos, crea y gestiona usuarios y consulta el registro de auditoría. |
| **Editor** | Actualiza los contenidos de los módulos, sin acceso a usuarios ni a la auditoría. |

El login incluye recuperación de contraseña por correo con enlace de restablecimiento y límite de intentos. No existe registro público de usuarios: el primer administrador se crea con un script (ver [Puesta en marcha](#puesta-en-marcha)) y los siguientes, desde `/crm/usuarios`.

## Estructura del proyecto

```
App_Instructivos_Alco/
├── middleware.ts                 Protege /crm y /api/crm: valida la sesión en el servidor
├── next.config.ts                Configuración de Next.js
├── postcss.config.mjs            Tailwind CSS 4 vía PostCSS
├── tsconfig.json                 TypeScript (alias @/*)
├── package.json
├── .env.example                  Plantilla de variables de entorno (sin valores reales)
├── CLAUDE.md                     Reglas de desarrollo del proyecto
│
├── public/
│   ├── logo-alco.png             Logo de la empresa
│   ├── icons/icon.svg            Ícono de la aplicación instalable
│   └── sw.js                     Service worker: consulta sin conexión y notificaciones push
│
├── db/                           Scripts SQL (se ejecutan en el editor SQL de Supabase)
│   ├── schema.sql                Esquema base
│   └── migrate_*.sql             Migraciones idempotentes, una por funcionalidad
│
├── scripts/
│   └── seed-admin-user.mjs       Crea el primer usuario del portal de administración
│
└── src/
    ├── types.ts                  Tipos compartidos
    ├── data/                     Datos estáticos: procesos, criterios de vidrio, opciones de formularios
    │
    ├── app/                      Rutas (App Router de Next.js)
    │   ├── globals.css           Estilos globales (Tailwind)
    │   ├── manifest.ts           Manifiesto de la aplicación instalable
    │   ├── (public)/             Aplicación de consulta, con encabezado y menú
    │   │   ├── page.tsx              Menú de módulos de planta
    │   │   ├── procesos/[slug]/      Detalle de cada proceso
    │   │   ├── instructivos/         Biblioteca de instructivos de control
    │   │   └── dashboard/            Dashboard operativo
    │   ├── asistencia/           Registro público de asistencia (sin menú de la aplicación)
    │   ├── crm/                  Portal de administración
    │   │   ├── login/ y restablecer/ Acceso y recuperación de contraseña
    │   │   └── (app)/                Secciones: principal, documentos, instructivos, formularios,
    │   │                             inspecciones-campo, metrologia, autonomia, mejoras,
    │   │                             usuarios, auditoria, base-conocimiento, videos, comentarios...
    │   └── api/                  API del servidor (rutas públicas y /api/crm protegidas)
    │       ├── chat/, rag/           Asistente IA y búsqueda sobre documentos
    │       ├── processes/, circulares/, improvements/, videos/, dashboard/
    │       ├── field-inspections/, metrology-*/, inspection-forms/
    │       ├── supplier-claims/      Reclamos a proveedores
    │       ├── communiques/, divulgaciones/, asistencia/
    │       ├── quality-tasks/, self-certifications/, competencies/, matrix-analysis/
    │       ├── push/, qr/, health/, process-health/
    │       └── crm/                  Usuarios, autenticación, auditoría y gestión de contenidos
    │
    ├── components/               Interfaz (React)
    │   ├── ProcessList / ProcessDetail      Menú y detalle de procesos
    │   ├── InstructivosView / DashboardView Instructivos y dashboard (más dashboard/ con gráficos)
    │   ├── FloatingAiAssistant / AiChatPanel Asistente IA
    │   ├── SupplierClaim*                   Reclamos a proveedores
    │   ├── Communique* / Comunicados*       Comunicados y procedimientos
    │   ├── Divulgacion* / AttendanceRegistration  Divulgaciones y registro de asistencia
    │   ├── Metrology*                       Metrología Pro
    │   ├── Process*Panel                    Pestañas de cada proceso
    │   ├── SignaturePad / SignatureDialog   Firmas dibujadas
    │   ├── PhotoCaptureModal / PhotoMarkEditor  Fotos con cámara y marcas
    │   └── crm/                             Interfaz del portal de administración
    │
    └── lib/                      Lógica del servidor y utilidades
        ├── *Store.ts             Acceso a datos por módulo (Supabase)
        ├── adminAuth.ts          Sesiones y validación del portal (JWT)
        ├── geminiClient.ts, geminiJson.ts, openRouterClient.ts   Modelos de IA y respaldo
        ├── ragEngine.ts, ragRetrieval.ts, knowledgePdfExtraction.ts  RAG sobre PDF
        ├── *PdfExport.ts, *WordExport.ts   Informes en PDF y Word
        ├── rateLimit.ts          Límite de solicitudes por IP
        ├── emailService.ts       Correo de recuperación de contraseña
        └── imageCompression.ts, signatureImage.ts, photoMarks.ts   Imágenes y firmas
```

## Tecnologías empleadas

### Aplicación

| Capa | Tecnología | Uso en el proyecto |
| --- | --- | --- |
| Framework | **Next.js 16** (App Router) | Rutas, renderizado, API del servidor y middleware de seguridad. |
| Interfaz | **React 19** | Componentes de la aplicación y del portal. |
| Lenguaje | **TypeScript 5.8** | Tipado de todo el código. |
| Estilos | **Tailwind CSS 4** (PostCSS) | Diseño responsivo, mobile first, con la paleta corporativa. |
| Íconos y animación | **lucide-react**, **motion** | Íconos y transiciones. |
| Gráficos | **Recharts 3** | Dashboard operativo. |
| Estándares web | HTML5, CSS3 y JavaScript | Base de todo lo anterior: HTML semántico, CSS Grid y Flexbox. |

### Informes, archivos y documentos

| Tecnología | Uso |
| --- | --- |
| **jsPDF** y **jspdf-autotable** | Informes y planillas en PDF. |
| **docx** | Informes, comunicados y planillas en Word. |
| **xlsx** | Carga masiva de inspecciones desde Excel. |
| **pdf-parse** y **mammoth** | Lectura del texto de PDF y de Word subidos como documentación o adjuntos. |
| **qrcode** | Códigos QR por proceso y para el enlace de asistencia. |

### Datos y servicios en la nube

| Servicio | Uso |
| --- | --- |
| **Supabase** (`@supabase/supabase-js`) | Base de datos PostgreSQL con **pgvector**, almacenamiento de archivos (Storage) y subida directa desde el navegador. |
| **Google Gemini** (`@google/genai`) | Asistente IA, redacción de informes y comunicados, visión artificial y embeddings (`gemini-embedding-001`). Cadena de modelos con respaldo. |
| **OpenRouter** | Respaldo gratuito de IA cuando Gemini está saturado o sin cuota. |
| **Resend** | Correo de recuperación de contraseña del portal. |
| **Web Push** (`web-push`, llaves VAPID) | Notificaciones push de nuevas publicaciones. |
| **Vercel** | Alojamiento y despliegue automático desde GitHub. |
| **GitHub** | Repositorio, ramas y pull requests. |

### Seguridad y sesiones

| Tecnología | Uso |
| --- | --- |
| **bcryptjs** | Contraseñas de los usuarios del portal guardadas cifradas (hash). |
| **jose** | Sesiones firmadas (JWT) del portal. |
| **dotenv** | Variables de entorno para los scripts. |

### Funciones del navegador

- **PWA:** manifiesto, service worker (`public/sw.js`) y botón de instalación.
- **Cámara** para fotos de defectos, inspecciones y validación de matriz.
- **Dictado por voz** en comunicados.
- **Lienzo** (canvas) para firmas dibujadas y marcas sobre las fotos.

## Base de datos y almacenamiento

El esquema vive en `db/`. Cada funcionalidad tiene su propio script `migrate_*.sql`, escrito para poder ejecutarse más de una vez sin dañar los datos. Las tablas tienen habilitado RLS y el servidor accede con la clave de servicio.

| Grupo | Tablas |
| --- | --- |
| Portal y seguridad | `admin_users`, `admin_password_resets`, `admin_audit_log` |
| Contenido por proceso | `circulares`, `circular_comments`, `process_videos`, `process_improvements`, `inspection_forms` |
| IA y documentos | `rag_custom_documents`, `rag_document_chunks`, `knowledge_documents`, `knowledge_document_chunks`, `dynamic_criteria`, `chat_queries`, `chat_feedback` |
| Calidad en planta | `field_inspections`, `field_inspection_links`, `non_conformities`, `self_certifications`, `autonomy_role_assignments`, `collaborator_competencies` |
| Metrología | `metrology_deliveries`, `metrology_replacements`, `metrology_calibrations` |
| Reclamos y comunicación | `supplier_claims`, `communiques`, `divulgaciones`, `divulgacion_asistentes` |
| Tareas y avisos | `quality_tasks`, `quality_task_assignees`, `quality_task_comments`, `quality_task_attachments`, `push_subscriptions` |

Buckets de Storage: `rag-pdfs`, `knowledge-base-source`, `circular-attachments`, `field-inspection-photos`, `metrology-calibration-certificates`, `supplier-claim-photos`, `process-videos`, `quality-task-attachments` y `matrix-analysis-temp`.

## Seguridad

- El portal `/crm` y su API `/api/crm/*` se protegen en el servidor con `middleware.ts`; no depende de ocultar botones en la interfaz.
- Contraseñas con hash (bcrypt) y sesiones firmadas (JWT) con `ADMIN_JWT_SECRET`.
- Recuperación de contraseña con enlace de un solo uso, con vencimiento y límite de intentos.
- Límite de solicitudes por IP en los puntos públicos (por ejemplo, el registro de asistencia).
- El registro público de asistencia identifica cada divulgación con un código y nunca expone la lista de asistentes, sus cédulas ni sus firmas.
- Validación de los datos en el cliente y en el servidor, y conexión por HTTPS en producción.
- Registro de auditoría de los cambios hechos desde el portal.
- Ningún secreto se guarda en el repositorio: `.env*` está en `.gitignore` y solo se versiona `.env.example`.

## Puesta en marcha

**Requisitos:** Node.js 20 o superior, un proyecto de Supabase y una clave de la API de Gemini.

```bash
# 1. Instalar dependencias
npm install

# 2. Crear el archivo de variables de entorno y completarlo
cp .env.example .env

# 3. Crear las tablas: ejecutar db/schema.sql y luego los db/migrate_*.sql
#    en el editor SQL de Supabase (Dashboard > SQL Editor)

# 4. Crear el primer administrador del portal
node scripts/seed-admin-user.mjs correo@alco.com.co "contraseña" "Nombre Completo" administrador

# 5. Iniciar en modo desarrollo
npm run dev
```

La aplicación queda en <http://localhost:3000>. Scripts disponibles:

| Comando | Qué hace |
| --- | --- |
| `npm run dev` | Servidor de desarrollo. |
| `npm run build` | Compila para producción. |
| `npm run start` | Sirve la versión compilada. |
| `npm run lint` | Revisa los tipos con TypeScript (`tsc --noEmit`). |
| `npm run clean` | Borra la carpeta `.next`. |

## Variables de entorno

La plantilla completa está en `.env.example`. Nunca subas los valores reales al repositorio.

| Variable | Obligatoria | Para qué sirve |
| --- | --- | --- |
| `GEMINI_API_KEY` | Sí | Clave de la API de Gemini (asistente, informes, comunicados, embeddings). |
| `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` | Sí | Conexión a Supabase desde el servidor (casi todos los módulos guardan sus datos allí). |
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Sí | Subida de archivos grandes directo a Storage desde el navegador. |
| `ADMIN_JWT_SECRET` | Sí | Firma las sesiones del portal. Debe ser un valor aleatorio largo. |
| `APP_URL` | Sí | URL pública de la aplicación, para armar enlaces de correo. |
| `OPENROUTER_API_KEY`, `OPENROUTER_MODEL` | Recomendada | Respaldo de IA cuando Gemini falla o se agota la cuota. |
| `GEMINI_MODEL`, `GEMINI_FALLBACK_MODELS` | Opcional | Modelo principal de Gemini y lista de respaldo, separada por comas. |
| `RESEND_API_KEY`, `RESEND_FROM_EMAIL` | Para recuperar contraseñas | Envío del correo de recuperación de contraseña. |
| `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_SUBJECT` | Para notificaciones | Llaves de Web Push. |

## Despliegue

La aplicación se despliega en **Vercel** conectada a este repositorio: cada pull request fusionado a `master` genera un despliegue de producción. Las variables de entorno se configuran en el panel del proyecto en Vercel y las migraciones SQL se ejecutan a mano en Supabase antes de usar la función nueva que las necesite.

Para confirmar qué versión está corriendo, `GET /api/health` devuelve el estado, el commit desplegado y si Supabase y OpenRouter están configurados.

## Reglas de desarrollo

Las reglas del proyecto están en [`CLAUDE.md`](./CLAUDE.md): principios KISS, YAGNI, DRY y SOLID, archivos de máximo 500 líneas y funciones de máximo 50, nombres en `camelCase`, `PascalCase`, `UPPER_SNAKE_CASE` y `kebab-case` según corresponda, y validación con `npm run lint` y `npm run build` antes de cada cambio. Las carpetas `.claude/` y `.agents/` contienen la configuración opcional de asistentes de IA usados durante el desarrollo; no forman parte de la aplicación.
