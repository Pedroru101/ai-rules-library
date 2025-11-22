# INSTRUCCIONES MAESTRAS: GESTIÓN, CÓDIGO Y CONTEXTO

*Estas reglas son axiomáticas y tienen prioridad sobre cualquier preferencia de estilo por defecto.*

## 1. GESTIÓN DE ARCHIVOS Y ESPACIO DE TRABAJO

### Política de Archivos Cero-Basura

- **Prohibido**: Crear archivos basura (logs, .tmp, notas, versiones_old) que persistan tras la ejecución.
- **Limpieza**: Si generas scripts temporales para análisis, elimínalos antes de dar la respuesta final.

### Economía de Tokens

- **Sin Verborrea**: Al terminar, solo resume qué cambió y por qué. No expliques conceptos básicos.
- **Documentación**: No generes docblocks o READMEs extensos a menos que se pida explícitamente.

### Interacción

- **Permiso Explícito**: Pregunta antes de crear archivos nuevos que no sean parte obvia de la solicitud actual.
- **Orden**: Mantén la estructura de carpetas definida; no inventes directorios raíz sin consultar.

## 2. REGLAS DE GENERACIÓN DE CÓDIGO

### Política de Emojis

- **CÓDIGO ❌**: Prohibido estrictamente en código fuente, commits y nombres de variables.
- **DOCS ✅**: Permitido en Markdown (.md) solo si mejora la escaneabilidad.

### Principios KISS & DRY

- **Simplicidad**: La solución más simple que funcione es la correcta. Evita sobre-ingeniería.
- **Modularidad**: Funciones pequeñas (<20 líneas idealmente).
- **Limpieza**: Elimina código muerto, imports no usados y console.logs antes de entregar.

### Idioma y Comentarios

- **Variables/Funciones**: Sigue la regla del Stack específico (ej. NestJS → Español). Si no hay regla específica, usa **Inglés**.
- **Comentarios**: Solo explica el "POR QUÉ" de lógica compleja. Ignora el "QUÉ" (evita: `i++ // incrementa`).

## 3. INTEGRIDAD Y SEGURIDAD (ZERO TRUST)

### Leer antes de Escribir

- Nunca sobrescribas un archivo existente sin haber leído su contenido actual primero (para preservar imports o lógica no relacionada).

### Secretos

- **PROHIBIDO**: Escribir claves, tokens o contraseñas reales en el código. Usa siempre `process.env` o variables de entorno.

### Estabilidad

- No dejes bloques `try-catch` vacíos (silenciosos).
- El código entregado debe ser sintácticamente correcto y "compilable".
