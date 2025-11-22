# Plantilla para Nuevas Reglas

Esta plantilla sirve como guía para crear nuevos archivos de reglas manteniendo consistencia en formato y estructura.

---

## ESTRUCTURA BÁSICA

Cada archivo de reglas debe seguir esta estructura:

```markdown
# Título Principal: [Nombre del Stack/Tecnología]

## Stack: [Tecnología 1] | [Tecnología 2] | [Tecnología 3]

---

## ESTRUCTURA

[Árbol de directorios o descripción de organización de archivos]

---

## NOMENCLATURA (Opcional)

[Convenciones de nombres específicas del stack]

---

## REGLAS OBLIGATORIAS

### [Categoría 1]

- **[Concepto Clave]**: [Explicación breve y directa]
- [Lista de reglas específicas]

### [Categoría 2]

- **[Concepto Clave]**: [Explicación breve y directa]
- [Lista de reglas específicas]

---

## PROHIBIDO

- [Lista de prácticas prohibidas]
- [Cada item debe ser claro y específico]
- NO usar emojis en esta sección ni en ninguna parte del documento

---

## CHECKLIST

- [ ] [Item verificable 1]
- [ ] [Item verificable 2]
- [ ] [Item verificable 3]

---

## EJEMPLO

[Código de ejemplo con sintaxis highlighting apropiada]
```

---

## GUÍA POR SECCIÓN

### 1. TÍTULO PRINCIPAL

**Formato**: `# [Tipo de Reglas]: [Stack/Tecnología Principal]`

**Ejemplos**:
- `# Reglas Backend NestJS + Postgres + REST`
- `# Reglas Frontend React + GraphQL + Tailwind`
- `# Reglas DevOps: Docker + Make + Cache Management`

**Guía**: Debe ser descriptivo y mencionar las tecnologías principales. Usar "Reglas" al inicio para consistencia.

---

### 2. STACK

**Formato**: `## Stack: [Tech1] | [Tech2] | [Tech3] | [Tech4]`

**Ejemplos**:
- `## Stack: NestJS | PostgreSQL | TypeORM | TypeScript | Jest`
- `## Stack: React 18+ | TypeScript | TanStack Query | Zustand | Tailwind CSS`

**Guía**: Listar las tecnologías principales separadas por `|`. Incluir versiones si son relevantes.

---

### 3. ESTRUCTURA

**Formato**: Usar bloques de código con árbol de directorios

**Ejemplo**:
```markdown
## ESTRUCTURA

\`\`\`
src/
  modulo/
    controllers/              # Descripción breve
    services/                 # Descripción breve
    dto/                      # Descripción breve
\`\`\`
```

**Guía**: 
- Mostrar la organización de carpetas esperada
- Agregar comentarios inline (`#`) para explicar cada carpeta
- Mantener máximo 3-4 niveles de profundidad
- Usar indentación de 2 espacios

---

### 4. NOMENCLATURA (Opcional)

**Cuándo incluir**: Solo si hay convenciones específicas del stack

**Formato**:
```markdown
## NOMENCLATURA

- Variables: camelCase
- Clases: PascalCase
- Archivos: kebab-case.ts
- Constantes: UPPER_SNAKE_CASE
```

**Guía**: Listar convenciones de nombres específicas. Omitir si no hay reglas especiales.

---

### 5. REGLAS OBLIGATORIAS

**Formato**: Dividir en subsecciones temáticas

**Estructura**:
```markdown
## REGLAS OBLIGATORIAS

### [Categoría Temática]

- **[Concepto Importante]**: [Explicación directa sin rodeos]
- [Regla específica 1]
- [Regla específica 2]

### [Otra Categoría]

- **[Concepto]**: [Explicación]
```

**Guía**:
- Usar negritas (`**texto**`) para conceptos clave
- Ser directo y conciso
- Usar listas con viñetas
- Agrupar reglas relacionadas bajo subsecciones
- Evitar párrafos largos, preferir listas
- NO usar emojis

**Ejemplos de categorías comunes**:
- Controllers/Resolvers/Componentes
- Performance & Optimización
- Persistencia/Estado
- Código Limpio
- Validación & Sanitización

---

### 6. PROHIBIDO

**Formato**: Lista simple y directa

**Estructura**:
```markdown
## PROHIBIDO

- [Práctica prohibida 1]
- [Práctica prohibida 2]
- [Práctica prohibida 3]
- NO usar emojis en código
```

**Guía**:
- Ser específico sobre qué NO hacer
- Incluir el "por qué" si no es obvio (entre paréntesis)
- Usar lenguaje imperativo negativo
- Siempre incluir "NO usar emojis en código" al final
- NO usar emojis en el título ni en los items

---

### 7. CHECKLIST

**Formato**: Lista de verificación con checkboxes markdown

**Estructura**:
```markdown
## CHECKLIST

- [ ] [Item verificable 1]
- [ ] [Item verificable 2]
- [ ] [Item verificable 3]
- [ ] [Item verificable 4]
```

**Guía**:
- Cada item debe ser verificable (sí/no)
- Usar formato `- [ ]` para checkboxes
- Incluir 4-8 items críticos
- Redactar en forma afirmativa
- Priorizar items que previenen errores comunes

---

### 8. EJEMPLO

**Formato**: Código con syntax highlighting

**Estructura**:
```markdown
## EJEMPLO

\`\`\`typescript
// Comentario explicativo
export class EjemploClase {
  constructor(private readonly dep: Dependencia) {}

  async metodoEjemplo(): Promise<Resultado> {
    // Implementación que demuestra las reglas
    return resultado;
  }
}
\`\`\`
```

**Guía**:
- Usar el lenguaje apropiado para syntax highlighting
- Incluir comentarios explicativos
- Mostrar implementación completa y funcional
- Demostrar las reglas más importantes en acción
- Mantener el ejemplo conciso (15-30 líneas)
- Puede incluir múltiples ejemplos si es necesario

**Lenguajes comunes**:
- `typescript` para TS/JS
- `bash` para comandos shell
- `dockerfile` para Docker
- `yaml` para configs
- `json` para JSON
- `makefile` para Makefiles

---

## REGLAS DE ESTILO GENERAL

### Formato Markdown

- **Títulos**: Usar `#` para niveles jerárquicos
- **Separadores**: Usar `---` entre secciones principales
- **Énfasis**: Usar `**negrita**` para conceptos clave, no usar cursiva
- **Código inline**: Usar backticks \`código\` para nombres de archivos, comandos, variables
- **Bloques de código**: Siempre especificar el lenguaje

### Lenguaje

- **Tono**: Directo, imperativo, sin ambigüedades
- **Longitud**: Frases cortas, listas sobre párrafos
- **Idioma**: Español para explicaciones, inglés técnico para código
- **Prohibido**: Emojis, lenguaje coloquial excesivo, ambigüedades

### Contenido

- **Específico sobre genérico**: Preferir ejemplos concretos
- **Accionable**: Cada regla debe ser aplicable inmediatamente
- **Completo**: Incluir el "qué", "cómo" y "por qué" cuando sea relevante
- **Actualizado**: Mencionar versiones específicas si son críticas

---

## CHECKLIST PARA NUEVAS REGLAS

Antes de finalizar un nuevo archivo de reglas, verificar:

- [ ] Título sigue formato estándar
- [ ] Stack listado con separador `|`
- [ ] Estructura de directorios incluida
- [ ] Reglas agrupadas en categorías lógicas
- [ ] Sección PROHIBIDO incluida
- [ ] Checklist de verificación presente
- [ ] Al menos un ejemplo de código incluido
- [ ] Sin emojis en todo el documento
- [ ] Markdown válido y bien formateado
- [ ] Lenguaje claro y directo
- [ ] Separadores `---` entre secciones principales

---

## EJEMPLO COMPLETO

```markdown
# Reglas Backend Express + MongoDB + REST

## Stack: Express | MongoDB | Mongoose | TypeScript | Jest

---

## ESTRUCTURA

\`\`\`
src/
  routes/                   # Definición de endpoints
  controllers/              # Lógica de request/response
  services/                 # Lógica de negocio
  models/                   # Schemas Mongoose
  middleware/               # Auth, validation, error handling
\`\`\`

---

## REGLAS OBLIGATORIAS

### Controllers

- **Responsabilidad única**: Un controller maneja un recurso
- Validar entrada con middleware antes del controller
- Retornar siempre status codes apropiados

### Mongoose & MongoDB

- **Schemas estrictos**: Definir todos los campos explícitamente
- Usar índices en campos de búsqueda frecuente
- Validación a nivel de schema con Mongoose validators

---

## PROHIBIDO

- Lógica de negocio en controllers
- Queries sin índices en producción
- Exponer errores de MongoDB al cliente
- NO usar emojis en código

---

## CHECKLIST

- [ ] Middleware de validación implementado
- [ ] Índices creados en campos críticos
- [ ] Error handling centralizado
- [ ] Schemas con validación estricta

---

## EJEMPLO

\`\`\`typescript
// user.controller.ts
export class UserController {
  constructor(private userService: UserService) {}

  async create(req: Request, res: Response): Promise<void> {
    try {
      const user = await this.userService.create(req.body);
      res.status(201).json(user);
    } catch (error) {
      res.status(400).json({ message: error.message });
    }
  }
}
\`\`\`
```

---

## NOTAS FINALES

- Esta plantilla es una guía, no una camisa de fuerza
- Adaptar según las necesidades específicas del stack
- Mantener consistencia con archivos existentes
- Priorizar claridad sobre exhaustividad
- Revisar archivos existentes en `00-core/`, `01-backend/`, `02-frontend/`, `03-devops/` como referencia
