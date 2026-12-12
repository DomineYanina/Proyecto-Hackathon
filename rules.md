# Reglas del Proyecto (`rules.md`)

> **Fuente de verdad obligatoria** para toda generación de código, arquitectura y documentación en este repositorio.
> **Contexto:** Hackathon AWS (Reto 3: Impacto Social) — Herramienta web de lectura y comprensión paso a paso para personas con dislexia ("1 motor, 2 modos": `estudio` y `tramite`).
> **Región AWS fija:** `us-east-1`.

---

## 1. Stack Tecnológico y Versiones

### Backend (`/backend`)
- **Runtime:** Node.js **20+** en AWS Lambda.
- **Sistema de módulos:** Usar **ES Modules (`"type": "module"`, `import`/`export`)** de manera estricta y consistente en todos los archivos de `/backend` (no mezclar `require` con `import`).
- **AWS SDK:** Usar exclusivamente **AWS SDK v3** modular (`@aws-sdk/client-bedrock-runtime`, `@aws-sdk/client-polly`, `@aws-sdk/client-s3`, `@aws-sdk/s3-request-presigner`, `@aws-sdk/client-dynamodb`, `@aws-sdk/lib-dynamodb`).
  - **Prohibido:** `aws-sdk` v2.
- **Dependencias:** Mantener el `package.json` ligero para despliegues rápidos de Lambda.

### Frontend (`/frontend`)
- **Framework:** **Angular moderno** con **Standalone Components** (sin `NgModules` innecesarios).
- **Control flow y estado:** Preferir sintaxis moderna (`@if`, `@for`) y `signals` / servicios simples cuando reduzcan complejidad.
- **Persistencia local:** Sin sistema de login. Guardar únicamente la lista de `docId` (y preferencias visuales de accesibilidad) en `localStorage` para la sección **"Mi Mochila"**.
- **Despliegue:** AWS Amplify Hosting.

---

## 2. Arquitectura Modular Estricta en `/backend`

**Regla inquebrantable:** Está prohibido colocar toda la lógica en un solo archivo monolítico. El backend debe respetar estrictamente la separación de responsabilidades en tres carpetas:

```text
/backend
├── handlers/    # Orquestación, validación de entrada y respuestas HTTP
├── services/    # Acceso encapsulado a servicios AWS
└── prompts/     # Prompts y reglas de estructuración por modo
```

- **`/backend/handlers/`**:
  - Contiene los handlers de Lambda (`procesar.js`, `obtenerDocumento.js`, `actualizarPaso.js` o equivalentes acordados en el contrato).
  - Responsabilidades únicas: parsear el evento de API Gateway (HTTP API), validar inputs, invocar servicios en `/backend/services/`, manejar errores con `try/catch` y devolver respuestas HTTP estandarizadas con CORS.
  - No debe contener textos largos de prompts ni instancias directas de clientes AWS.
- **`/backend/services/`**:
  - `bedrockService.js`: Invocación a Amazon Bedrock, extracción y validación de JSON estricto.
  - `pollyService.js`: Síntesis de voz en español (MP3) con Amazon Polly por cada paso.
  - `s3Service.js`: Subida de archivos MP3 al bucket privado y generación de **Presigned URLs** temporales.
  - `dynamoService.js`: Operaciones CRUD sobre la tabla `Documentos` (PK: `docId` tipo String).
- **`/backend/prompts/`**:
  - `modes.js`: Centraliza los prompts del sistema/usuario para los modos `estudio` y `tramite`, junto con la especificación del formato JSON esperado.

---

## 3. Seguridad y Configuración

- **Cero valores hardcodeados:** Nunca escribir en el código credenciales, claves secretas, ARNs, nombres de buckets S3, nombres de tablas DynamoDB ni IDs de modelos de Bedrock.
- **Variables de entorno obligatorias (`process.env`):**
  - `AWS_REGION` (región de operación: `us-east-1`)
  - `BUCKET_NAME` (nombre del bucket S3 privado de audios)
  - `TABLE_NAME` (nombre de la tabla DynamoDB, ej. `Documentos`)
  - `BEDROCK_MODEL_ID` (identificador del modelo en Amazon Bedrock)
- Validar la existencia de las variables de entorno requeridas antes de ejecutar llamadas a AWS, lanzando un error claro en logs si alguna falta.
- **Privacidad de S3:** El bucket S3 debe mantenerse **100% privado**. Los archivos MP3 jamás se exponen con ACLs públicas; el frontend solo recibe **Presigned URLs** con expiración corta (ej. 15–60 minutos) generadas dinámicamente en `POST /procesar` y regeneradas en `GET /documento/{id}`.
- **Secretos en Git:** Nunca commitear archivos `.env` ni credenciales locales.

---

## 4. Contrato de API, Manejo de Errores y CORS

### Rutas fijas (API Gateway HTTP API)
1. `POST /procesar` — Procesa texto + modo (`estudio` | `tramite`), orquesta Bedrock + Polly + S3 + DynamoDB.
2. `GET /documento/{id}` — Obtiene el documento, su progreso y URLs firmadas vigentes de audio.
3. `PATCH /documento/{id}` — Actualiza el estado `completado` de un paso específico en DynamoDB.

### Reglas de Handlers
- **Siempre `try/catch`:** Ningún handler puede dejar excepciones sin capturar.
- **Validación estricta de entrada:**
  - Verificar JSON válido en `event.body`.
  - Validar que `texto` exista, sea `string`, no esté vacío tras `.trim()` y respete límites razonables de longitud.
  - Validar que `modo` sea estrictamente `"estudio"` o `"tramite"`.
  - Validar `id` en parámetros de ruta y tipos en `PATCH` (`pasoId` / índice y `completado` booleano).
- **Respuestas HTTP limpias y consistentes:**
  - `200` — Operación exitosa.
  - `400` — Error de validación / payload inválido.
  - `404` — Documento o paso no encontrado.
  - `500` — Error interno inesperado (devolver mensaje genérico seguro al cliente; registrar el error completo en CloudWatch con `console.error`).
- **Headers CORS obligatorios** en todas las respuestas (éxito y error):
  - `Content-Type: application/json`
  - `Access-Control-Allow-Origin` (configurable vía `ALLOWED_ORIGIN` o `*` en entorno hackathon)
  - `Access-Control-Allow-Headers: Content-Type`
  - `Access-Control-Allow-Methods: GET,POST,PATCH,OPTIONS`

---

## 5. Prompts de Amazon Bedrock y Audio con Polly

- **JSON estricto obligatorio:** Todo prompt definido en `/backend/prompts/modes.js` debe instruir explícitamente a Bedrock a responder **ÚNICAMENTE con un objeto JSON válido y parseable**, sin texto introductorio, sin explicaciones, sin comentarios y sin bloques de código Markdown (```` ```json ````).
- **Parseo defensivo:** `bedrockService.js` debe limpiar delimitadores accidentales si ocurrieran, ejecutar `JSON.parse()` dentro de un bloque controlado y validar que la estructura mínima requerida esté presente antes de continuar el flujo.
- **Estructura funcional por modo:**
  - `estudio`: micro-bloques cortos y claros de lectura fácil, glosario de palabras difíciles y una pregunta simple de comprensión por bloque.
  - `tramite`: pasos concretos y accionables en orden secuencial, fechas y montos clave destacados, y traducción de jerga burocrática a lenguaje cotidiano.
- **Audio por paso:** Almacenar en DynamoDB la clave de S3 (`audioKey`) de cada MP3 generado por Polly (en español) para poder re-firmar Presigned URLs en futuras consultas `GET /documento/{id}`.

---

## 6. Estándares de Accesibilidad (UX Dislexia) en `/frontend`

La accesibilidad para personas con dislexia es el núcleo del producto, no un extra opcional:

- **Fondos y Temas de Color:**
  - **Nunca usar blanco puro (`#FFFFFF`) como única opción de fondo** ni forzarlo como tema por defecto agresivo.
  - Incluir selector de temas accesibles: **Crema / Sepia suave** (recomendado por defecto), **Oscuro suave** y **Alto Contraste**.
  - Garantizar contraste legible (mínimo WCAG AA, objetivo AAA en Alto Contraste) en textos, botones, bordes y estados activos.
- **Tipografía y Espaciado Configurable:**
  - Permitir alternar entre **Atkinson Hyperlegible** y **OpenDyslexic** (con fallback sans-serif limpio).
  - Controles accesibles para ajustar: tamaño de fuente, interlineado (`line-height`) y espaciado entre letras (`letter-spacing`).
  - **Prohibido** usar texto justificado (`text-align: justify`); alinear siempre a la izquierda y evitar bloques largos en cursiva o mayúsculas sostenidas.
- **Ayudas de Lectura y Cognición:**
  - Regla de lectura activable para reducir pérdida de renglón.
  - Reproductor de audio claro por cada paso con controles simples (reproducir/pausar).
  - Presentación progresiva por pasos con estado visual claro de completado.
- **HTML Semántico y Teclado:**
  - Usar etiquetas semánticas (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<button>`, `<label>`).
  - Todos los controles interactivos deben ser 100% operables por teclado (`Tab`, `Enter`, `Space`) con indicador `:focus-visible` de alto contraste.
  - Usar `aria-label`, `aria-pressed`, `aria-live="polite"` para anunciar cambios de estado, cargas y errores.

---

## 7. Control de Alcance (Anti Sobre-Ingeniería)

- **Principio guía:** Código simple, limpio, mantenible y listo para demo en producción durante la hackathon.
- **Estrictamente fuera de alcance (NO proponer ni agregar):**
  - Autenticación / AWS Cognito / gestión de usuarios.
  - Bases de datos relacionales (Amazon RDS, PostgreSQL, MySQL).
  - Servidores tradicionales (Amazon EC2, contenedores ECS/EKS).
  - Infraestructura como Código compleja (Terraform, AWS CDK, CloudFormation avanzado).
  - Patrones o dependencias innecesarias que compliquen el despliegue en consola AWS o Amplify.

---

## 8. Flujo de Trabajo y Control de Versiones (Git)

- **PROHIBIDO ejecutar `git commit` o `git push` automáticamente.** Todas las operaciones de commit y push las ejecuta manualmente el usuario.
- Al finalizar cada bloque de desarrollo o conjunto de cambios, **sugerir únicamente el mensaje de commit** siguiendo el estándar **Conventional Commits**:
  - `feat:` nueva funcionalidad
  - `fix:` corrección de error
  - `docs:` documentación
  - `chore:` configuración, estructura o mantenimiento
  - `refactor:` reestructuración sin cambio de comportamiento
  - `style:` estilos visuales o accesibilidad CSS sin cambio de lógica
