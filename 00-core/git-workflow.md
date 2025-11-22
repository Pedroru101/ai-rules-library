# Stack Git + Husky + Conventional Commits + Markdown

---

## ESTRUCTURA

```
raiz/
  .husky/                   # Hooks pre-commit
  docs/
    ai-context/             # Memoria para el IDE
      architecture.md       # Mapa alto nivel
      db-schema.md          # Estructura datos actual
      business-rules.md     # Lógica compleja explicada
  .cursorrules              # (Opcional) Reglas prompt automáticas
```

---

## REGLAS OBLIGATORIAS

### Conventional Commits

- **Formato estricto**: `tipo(scope): descripción breve`.
- **Tipos**:
  - `feat`: Nueva funcionalidad.
  - `fix`: Corrección de bug.
  - `refactor`: Cambio de código que no altera lógica.
  - `chore`: Configuración, deps, limpieza.
- **Por qué**: La IA lee el historial para entender por qué se cambió algo antes.

### Archivos de Contexto IA (docs/ai-context/)

- Mantener archivos Markdown pequeños y actualizados específicamente para que la IA los lea.
- **No escribir prosa extensa**: Usar listas, diagramas Mermaid y tablas.
- Al iniciar chat con la IA, referenciar: "Usa @architecture.md como contexto".

### Pre-commit Hooks (Husky)

- **Lint-staged**: Ejecutar linter/prettier solo en archivos staged.
- Bloquear commits si hay errores de compilación (TSC) o tests fallidos.
- Prohibido commitear `console.log` o `debugger`.

### Ramas (Branching)

- **Nombres descriptivos**: `feat/login-auth0`, `fix/boton-pagar`.
- **Commits atómicos**: Un commit = Un cambio lógico completo (compilable).

---

## PROHIBIDO

- Commits tipo "wip", "fix", "update" (sin detalles).
- Subir código comentado (muerto).
- Archivos de documentación desactualizados (confunden a la IA).
- Ramas de vida larga (más de 2 días sin merge).
- Emojis en mensajes de commit.

---

## CHECKLIST

- [ ] Husky instalado y activo
- [ ] Mensajes siguen Conventional Commits
- [ ] docs/ai-context actualizado
- [ ] Sin console.log en staging

---

## EJEMPLO

```bash
# Mal commit
git commit -m "arreglado el error del login"

# Buen commit
git commit -m "fix(auth): corregir validacion de token expirado en guard"
```

### Ejemplo contenido docs/ai-context/business-rules.md

```markdown
# REGLAS DE NEGOCIO FACTURACION

1. Si el usuario es VIP, descuento 10% automático.
2. Facturas > $1000 requieren aprobación manual (estado PENDING_APPROVAL).
3. No se permite borrar facturas emitidas, solo anular (soft delete).
```
