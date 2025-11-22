# AI Rules Library

> **⚠️ IMPORTANTE:** Sé que configurar esto puede parecer tedioso al principio, pero créeme: estas reglas te van a ahorrar **horas de frustración, código roto y refactorizaciones innecesarias**. La diferencia entre un proyecto que la IA mantiene limpio y uno que se convierte en un desastre es seguir estas reglas desde el día uno.

Biblioteca modular de reglas para asistentes de IA en desarrollo de software.

## Estructura

```
ai-rules-library/
├── Plantilla.md              # Plantilla para crear nuevas reglas
│
├── 00-core/                  # SIEMPRE SE INCLUYEN
│   ├── master-rules.md       # Instrucciones maestras de gestión y código
│   ├── mcp-orchestration.md  # Reglas de orquestación MCP
│   ├── security.md           # Seguridad Fullstack (OWASP)
│   ├── git-workflow.md       # Stack Git + Husky + Conventional Commits
│   ├── refactoring-guard.md  # Refactorización y Compliance
│   └── workspace-hygiene.md  # El Conserje del Proyecto
│
├── 01-backend/               # ELIGE UNO
│   ├── rest-postgres.md      # NestJS + Postgres + REST + CQRS
│   └── graphql-postgres.md   # NestJS + Postgres + GraphQL + CQRS
│
├── 02-frontend/              # ELIGE UNO
│   ├── react-rest.md         # React + REST + Tailwind
│   └── react-graphql.md      # React + GraphQL + Apollo Codegen
│
└── 03-devops/                # ELIGE UNO
    ├── docker-make.md        # Docker + Make + Cache Management
    └── paas-vercel.md        # PaaS (Vercel/Netlify)
```

## Uso

### Reglas Core (00-core/)
Estas reglas se aplican **siempre** en todos los proyectos. Incluyen:
- Gestión de archivos y estándares de código
- Orquestación de herramientas MCP
- Seguridad y buenas prácticas
- Workflow de Git
- Refactorización y compliance
- Higiene del workspace

### Módulos Opcionales
Selecciona **uno** de cada categoría según tu stack:

**Backend (01-backend/):**
- `rest-postgres.md` → API REST con NestJS
- `graphql-postgres.md` → API GraphQL con NestJS

**Frontend (02-frontend/):**
- `react-rest.md` → React con API REST
- `react-graphql.md` → React con Apollo GraphQL

**DevOps (03-devops/):**
- `docker-make.md` → Containerización con Docker
- `paas-vercel.md` → Deployment en PaaS

## Ejemplo de Configuración

Para un proyecto **NestJS + GraphQL + React + Docker**:
```
✓ 00-core/* (todos)
✓ 01-backend/graphql-postgres.md
✓ 02-frontend/react-graphql.md
✓ 03-devops/docker-make.md
```

## Mejores Prácticas de Uso

### 🔄 Gestión de Chats
- **Siempre inicia en un chat nuevo** para cada tarea o feature
- **Si encuentras un error:** NO pidas que lo solucione en el mismo chat
  - Restaura al último commit estable de Git
  - Abre un nuevo chat
  - Reformula tu solicitud con más ejemplos y contexto específico

### 🌿 Workflow con Git
- **Trabaja en ramas nuevas** para solicitudes que abarquen múltiples cambios
- **Haz commits pequeños y frecuentes** después de cada modificación correcta
- Esto te permite revertir fácilmente si algo sale mal

### 🎯 Contexto Limpio
- **NO mezcles diferentes solicitudes en el mismo chat**
- El contexto de la IA es limitado: hablar de varios temas lo contamina
- Un chat = Una tarea específica = Mejor resultado

### 💡 Prompts Efectivos
La IA trabaja con probabilidades basadas en tu prompt. **Cuanto más específico seas, más probable es que cumpla tu solicitud.**

**Ejemplo malo:**
> "Agrega autenticación"

**Ejemplo bueno:**
> "Implementa autenticación JWT en NestJS con:
> - Guard para proteger rutas
> - Refresh token con Redis
> - Decorador @CurrentUser()
> - Ejemplo: POST /auth/login retorna { accessToken, refreshToken }"

Más contexto + ejemplos concretos = Mejores resultados.

## Contribuir Nuevas Reglas

Si quieres agregar reglas para un nuevo stack o tecnología:

1. **Usa la plantilla**: Revisa `Plantilla.md` para mantener consistencia
2. **Sigue el formato**: Todas las reglas deben tener la misma estructura
3. **Sin emojis**: Mantén el código y las reglas limpias
4. **Sé específico**: Incluye ejemplos concretos y accionables
5. **Categoriza correctamente**: Coloca el archivo en la carpeta apropiada (backend/frontend/devops)

La plantilla incluye guías detalladas para cada sección y un checklist de verificación.
