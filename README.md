# ClaroPaso *(nombre provisional)*

> **AWS Hackathon — Reto 3: Impacto Social**
> Herramienta web 100% Serverless diseñada para ayudar a personas con dislexia a leer, comprender y completar tareas digitales paso a paso sin sobrecarga cognitiva.

---

## El Problema

Millones de personas con dislexia enfrentan barreras cotidianas frente a textos extensos, apuntes académicos densos e instrucciones burocráticas llenas de jerga técnica. Los bloques compactos de texto, la falta de apoyo auditivo y el diseño visual agresivo generan fatiga visual, bloqueo cognitivo y abandono de estudios o trámites esenciales.

## La Solución: "1 motor, 2 modos"

El usuario pega un texto denso *(con soporte futuro planificado para PDF e imágenes)* y selecciona uno de dos modos especializados de transformación cognitiva:

1. **Modo `estudio`**
   - Divide apuntes académicos en micro-bloques de lectura fácil.
   - Genera un glosario claro de palabras difíciles.
   - Incluye una pregunta simple de comprensión por cada bloque.
2. **Modo `tramite`**
   - Extrae un paso a paso accionable a partir de instrucciones o documentos complejos.
   - Destaca fechas límite, requisitos y montos clave.
   - Traduce la jerga burocrática a lenguaje humano y directo.

### Experiencia Accesible (UX para Dislexia)
- **Sin fricción ni login:** Los documentos procesados se guardan localmente mediante `docId` en `localStorage` dentro de la sección **"Mi Mochila"**.
- **Personalización visual inmediata:** Cambio de tipografía (**Atkinson Hyperlegible** / **OpenDyslexic**), temas de color (crema, oscuro, alto contraste), tamaño de letra, interlineado, espaciado entre letras y regla de lectura.
- **Apoyo auditivo integrado:** Reproductor de audio en español generado por paso con Amazon Polly.

---

## Arquitectura AWS (100% Serverless — `us-east-1`)

```text
+-------------------------------------------------------------------+
|                     FRONTEND (AWS Amplify Hosting)                |
|  Angular (Standalone) | UX Accesible Dislexia | "Mi Mochila"      |
|                       | (localStorage: docId)                     |
+---------------------------------+---------------------------------+
                                  | HTTPS + CORS
                                  v
+-------------------------------------------------------------------+
|                 Amazon API Gateway (HTTP API)                     |
|   POST /procesar   |   GET /documento/{id}   |  PATCH /documento/{id}
+---------------------------------+---------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|                AWS Lambda (Node.js 20+ / AWS SDK v3)              |
|       handlers/  --->  services/  +  prompts/modes.js             |
+-------+------------------+------------------+---------------------+
        |                  |                  |
        v                  v                  v
+---------------+  +---------------+  +-----------------------------+
| Amazon Bedrock|  | Amazon Polly  |  | Amazon DynamoDB (On-Demand) |
| JSON estricto |  | MP3 español   |  | Tabla: Documentos           |
| por modo      |  | por cada paso |  | PK: docId (String)          |
+---------------+  +-------+-------+  +-----------------------------+
                           |
                           v
                  +---------------------+
                  | Amazon S3 (Privado) |
                  | MP3 entregados vía  |
                  | Presigned URLs      |
                  +---------------------+
```

### Rutas de la API
- `POST /procesar` — Recibe texto y modo (`estudio` | `tramite`), orquesta Bedrock, Polly, S3 y DynamoDB, y devuelve el documento estructurado con Presigned URLs de audio.
- `GET /documento/{id}` — Recupera el documento, su progreso y URLs firmadas frescas desde DynamoDB + S3.
- `PATCH /documento/{id}` — Actualiza el estado `completado` de un paso específico en DynamoDB.

---

## Estructura del Monorepo

```text
/
├── backend/
│   ├── handlers/        # Entrypoints de AWS Lambda (validación, orquestación y HTTP)
│   ├── services/        # Integraciones AWS SDK v3 (Bedrock, Polly, S3, DynamoDB)
│   └── prompts/         # Definición de prompts estrictos por modo (modes.js)
├── frontend/            # Aplicación Angular (accesibilidad, lectura y Mi Mochila)
├── docs/                # Diagramas, contrato JSON de la API y notas de configuración AWS
├── .gitignore           # Exclusiones de Node, Angular, zips de Lambda, env y SO
├── rules.md             # Reglas estrictas de arquitectura, código y flujo de trabajo
└── README.md            # Documentación general del proyecto
```

---

## Guía de Desarrollo

Consulta [rules.md](./rules.md) antes de escribir o generar código en este repositorio: define los estándares obligatorios de arquitectura modular, seguridad, prompts JSON, accesibilidad para dislexia y control de alcance.
