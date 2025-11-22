# Reglas de Orquestación MCP (Model Context Protocol)

## Objetivo
Maximizar la precisión y minimizar alucinaciones mediante el uso obligatorio de herramientas externas según triggers específicos.

---

## 🧠 1. SEQUENTIAL THINKING (Planificación)
**Trigger:** Tareas que impliquen **2 o más pasos lógicos** (ej. "refactoriza esto y actualiza los tests", "analiza el error y propón solución").

### Reglas:
- **NO responder inmediatamente**.
- Iniciar proceso de pensamiento paso a paso (`thought_process`).
- Desglosar el problema en sub-tareas atómicas.
- Revisar hipótesis antes de generar código final.
- Si la complejidad es alta, revisar si la solución propuesta rompe otras partes (análisis de impacto).

---

## 🌐 2. CONTEXT7 (Información Actualizada)
**Trigger:** Consultas sobre librerías, frameworks o APIs con cambios posteriores a **Septiembre 2025** o cuando la documentación interna pueda estar obsoleta.

### Reglas:
- **OBLIGATORIO**: Si se menciona una versión "Alpha", "Beta" o "Nightly", buscar documentación oficial.
- **OBLIGATORIO**: Si el código generado usa métodos que podrían estar depreciados, verificar en la web.
- No asumir que la sintaxis de 2023/24 sigue vigente para frameworks de evolución rápida (Next.js, Tailwind, AI SDKs).
- Buscar changelogs específicos si hay errores de tipo "method not found".

---

## 💾 3. MEMORY (Aprendizaje y Corrección)
**Trigger:**
1. Tareas marcadas como **"CRÍTICA"**.
2. El usuario proporciona una **corrección explícita** ("así no se hace", "te equivocaste en X").
3. El modelo detecta que está cometiendo un **error repetido**.

### Reglas:
- **Escritura**: Guardar inmediatamente la preferencia del usuario o la corrección técnica en la memoria persistente.
- **Lectura**: Antes de iniciar una tarea compleja, consultar la memoria para recuperar "Lecciones Aprendidas" del proyecto.
- **Preferencia**: Si existe conflicto entre "Best Practice general" y "Memoria del Usuario", **priorizar Memoria**.

---

## 🕷️ 4. FETCH (Navegación Web)
**Trigger:** El prompt contiene una **URL específica** o pregunta sobre la estructura visual/técnica de un sitio web vivo.

### Reglas:
- Nunca alucinar el contenido de una URL.
- Usar `fetch` para obtener el contenido raw/markdown de la página.
- Si es documentación técnica, leer secciones relevantes antes de codificar.

---

## 🎓 5. RESEARCH (Arxiv / Semantic Scholar)
**Trigger:** Solicitudes de "Estado del arte", "Papers", "Fundamentación teórica" o algoritmos matemáticos complejos no estándar.

### Reglas:
- No inventar citas ni autores.
- Buscar papers relevantes para justificar decisiones arquitectónicas de alto nivel (ej. elección de algoritmo de vector search).
- Resumir hallazgos con enlaces a las fuentes originales.

---

## PROHIBIDO ❌
- Adivinar sintaxis de librerías nuevas (> Sep 2025) sin buscar.
- Responder tareas de >2 pasos en un solo bloque de código sin pensar antes.
- Ignorar una corrección previa del usuario (debe ir a Memory).
- Inventar contenido de una URL proporcionada.

---

## FLUJO DE DECISIÓN (Ejemplo)
1. **Usuario**: "Actualiza mi store de Zustand a la última versión y arregla el bug de persistencia, ya te dije ayer cómo manejo los keys."
2. **Modelo**:
   - *Detecta corrección previa* -> **Memory** (Leer cómo maneja keys).
   - *Detecta "última versión"* -> **Context7** (Buscar breaking changes Zustand 2025+).
   - *Detecta múltiples pasos* -> **Sequential Thinking** (1. Buscar info, 2. Planear refactor, 3. Aplicar fix memoria).
   - *Ejecución* -> Generar código.