# Reglas DevOps: Docker + Make + Cache Management

## Stack: Docker | Docker Compose | Makefile | Linux/Unix Shell

---

## ESTRUCTURA

```
raiz/
  docker/
    Dockerfile.dev          # Hot Reload + Debug
    Dockerfile.prod         # Multi-stage + Alpine
  docker-compose.yml        # Base + Dev config
  docker-compose.prod.yml   # Overrides Producción
  Makefile                  # Orquestador comandos
  .dockerignore             # Ignorar node_modules/.git
```

---

## REGLAS OBLIGATORIAS

### Estrategia de Imágenes

- **Dev**: Imagen base completa (ej. `node:20`). Mapeo de volúmenes bidireccional (Host ↔ Container) para Hot Reload.
- **Prod**: Multi-stage build.
  - **Builder**: Instala deps y compila.
  - **Runner**: Alpine, solo copia `/dist` y `node_modules` de producción.
- **Cache Layering**: Copiar `package.json` antes del código fuente.

### Makefile & Comandos

- Nombres cortos (`dev`, `prod`, `nuke`).
- **Regla de Oro**: Cada comando de rebuild debe aceptar forzado de limpieza (`--no-cache`).
- Uso de `@` para silenciar el echo de comandos en terminal.

### Gestión de Caché (Rebuilds)

- **Dev Rebuild**: Debe eliminar contenedores huérfanos.
- **Hard Rebuild (Nuke)**:
  - Bajar contenedores.
  - Borrar volúmenes (opcional/confirmar).
  - `build --no-cache`.
  - `system prune` (limpieza de dangling images).

### Host Reload (Desarrollo)

- **NestJS**: Flag `--watch` activo en `package.json`.
- **React/Vite**: Polling habilitado si estás en Windows/WSL (`usePolling: true`).
- **Volumen**: `- ./src:/app/src` obligatorio.

---

## PROHIBIDO

- Copiar `node_modules` del host al contenedor.
- Usar `latest` en producción (fijar versiones SHA o tags).
- Ejecutar como root en producción (usar usuario `node`).
- Dejar imágenes "dangling" (`<none>`) acumulándose tras rebuilds.
- Emojis en Makefile.

---

## CHECKLIST

- [ ] .dockerignore configurado
- [ ] Multi-stage en Prod
- [ ] Volúmenes para Hot Reload
- [ ] Comando 'nuke' implementado
- [ ] Usuario no-root en Prod

---

## EJEMPLO (Makefile & Docker)

### Makefile

```makefile
# Makefile
.PHONY: dev prod stop nuke logs shell

# Variables
DC_DEV = docker-compose -f docker-compose.yml
DC_PROD = docker-compose -f docker-compose.yml -f docker-compose.prod.yml

# --- DESARROLLO (Hot Reload) ---
dev:
	@echo "Iniciando entorno DEV..."
	$(DC_DEV) up -d --remove-orphans

# Reconstruir DEV (Sin cache de capas)
dev-rebuild:
	@echo "Reconstruyendo DEV desde cero..."
	$(DC_DEV) build --no-cache
	$(DC_DEV) up -d --force-recreate

# --- PRODUCCION ---
prod:
	@echo "Desplegando PROD..."
	$(DC_PROD) up -d --build

# --- MANTENIMIENTO & CACHE ---
# Detiene todo
stop:
	docker-compose down

# ELIMINACION TOTAL (The Nuke)
# Borra contenedores, redes, cache de build y modulos huerfanos
nuke:
	@echo "EJECUTANDO LIMPIEZA PROFUNDA..."
	docker-compose down -v --remove-orphans
	docker system prune -f
	docker builder prune -f
	@echo "Limpieza completada. Ejecuta 'make dev-rebuild' para regenerar."

# Utilidades
logs:
	docker-compose logs -f --tail=100

shell:
	docker-compose exec app /bin/sh
```

### Ejemplo Dockerfile.prod (Multi-stage)

```dockerfile
# Stage 1: Build
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Runner
FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
USER node
# Copiar solo lo necesario
COPY --from=builder --chown=node:node /app/dist ./dist
COPY --from=builder --chown=node:node /app/node_modules ./node_modules
COPY --from=builder --chown=node:node /app/package.json ./

CMD ["node", "dist/main"]
```
