# Atenas Copiloto

Genera conceptos, ganchos, guiones, storyboards y textos de publicación para Atenas Style Shop. El historial sirve para retomar ideas y reducir la repetición de enfoques.

## Vista previa

![Atenas Copiloto — Generador de contenido con datos de ejemplo](vista-previa.svg)

Vista ilustrada del software basada en su interfaz, con datos de ejemplo.

[Ver proyecto en línea](https://atenas-copiloto.vercel.app)

## Arquitectura

```mermaid
flowchart LR
    UI[Formulario y resultados] --> API[API de Next.js]
    API --> Servicio[Servicio de contenido]
    Servicio --> Demo[Ejemplo local sin clave]
    Servicio <--> Modelo[Generación y evaluación con OpenAI]
    Servicio <--> BD[(PostgreSQL vía Prisma)]
```

## Funcionalidades

- Propone contenido según objetivo, audiencia, formato y duración.
- Genera un ejemplo local sin clave de OpenAI y lo guarda en el historial.
- Con OpenAI, usa el historial para reducir repeticiones. Si la evaluación queda bajo 65, revisa la propuesta y la evalúa de nuevo.
- Permite marcar propuestas como favoritas, en uso o publicadas y registrar métricas.

## Modelo de datos

```mermaid
erDiagram
    PRODUCT o|--o{ CONTENT_POST : relacion_opcional
    PRODUCT {
        string id PK
        string nombre
        string categoria
    }
    CONTENT_POST {
        string id PK
        string productoId FK
        json resultadoRaw
        boolean favorito
        datetime createdAt
    }
```

La relación con productos existe en el esquema. El generador actual guarda el identificador de producto vacío. El esquema vigente usa PostgreSQL y el historial de migraciones incluido todavía corresponde a SQLite.

## Tecnologías y requisitos

Next.js 16, React 19, TypeScript, Tailwind CSS, Zod, Prisma 6 y PostgreSQL. Usa Node.js 22 con npm y una base PostgreSQL de desarrollo vacía. La clave de OpenAI es opcional.

## Configuración local

Desde la raíz, crea el archivo de entorno y configura `DATABASE_URL` con la conexión a tu base de desarrollo. Deja `OPENAI_API_KEY` vacía para probar la demo.

```bash
cp .env.example .env
npm ci
npx prisma db push
npm run dev
```

Abre http://localhost:3000. Usa `db push` únicamente con la base de desarrollo desechable descrita arriba. Las migraciones versionadas requieren una revisión antes de aplicarlas a PostgreSQL.

| Variable | Uso |
| --- | --- |
| `DATABASE_URL` | Conexión a PostgreSQL. Requerida también en modo demo. |
| `OPENAI_API_KEY` | Habilita generación y evaluación remotas. |
| `OPENAI_MODEL` | Modelo generador. Valor por defecto `gpt-4o-mini`. |
| `OPENAI_EVALUATOR_MODEL` | Modelo evaluador. Valor por defecto `gpt-4o-mini`. |

## Scripts

| Comando | Uso |
| --- | --- |
| `npm run dev` | Servidor de desarrollo. |
| `npm run lint` | Analiza el código con ESLint. |
| `npm run build` | Genera el cliente Prisma y compila Next.js. |
| `npm start` | Sirve la compilación de producción. |

## API

| Método | Ruta | Acceso en el código | Uso |
| --- | --- | --- | --- |
| POST | `/api/generate` | Sin autenticación en el controlador | Valida la entrada, genera una propuesta y la guarda. |
| GET | `/api/history` | Sin autenticación en el controlador | Devuelve hasta 200 propuestas recientes. |
| PATCH | `/api/history` | Sin autenticación en el controlador | Actualiza estado o métricas por `id`. |
| DELETE | `/api/history` | Sin autenticación en el controlador | Elimina la propuesta indicada por `id`. |

```bash
curl -sS http://localhost:3000/api/generate \
  -H 'Content-Type: application/json' \
  -d '{"idea":"Demostrar un producto en tres tomas","objetivo":"ensenar","audiencia":"consumidoras","formato":"reel"}'
```

La respuesta incluye `propuesta`, `evaluacion`, `revisada`, `demo` y `contenidoId`. El generador devuelve HTTP 500 en errores de validación o servicio. El historial responde HTTP 400 ante un identificador ausente en una actualización o eliminación.

```mermaid
sequenceDiagram
    actor U as Usuaria
    participant S as Servicio
    participant O as OpenAI
    participant D as PostgreSQL
    U->>S: Enviar idea y parámetros
    alt Hay clave de OpenAI
      S->>D: Consultar el historial
      S->>O: Generar y evaluar
      opt Puntaje menor a 65
        S->>O: Revisar y reevaluar
      end
    else Modo demo
      S->>S: Construir un ejemplo local
    end
    S->>D: Guardar propuesta
    S-->>U: Mostrar propuesta y evaluación
```

## Pruebas y despliegue

Ejecuta `npm run lint`. En una base de pruebas, genera una propuesta con el comando anterior, comprueba `demo: true` y verifica que aparezca en `GET /api/history`.

Configura PostgreSQL y las variables en el entorno del servidor. Antes de publicar con datos reales o una clave de OpenAI, protege el acceso a las rutas de generación y al historial. Mantén `.env` fuera del repositorio.
