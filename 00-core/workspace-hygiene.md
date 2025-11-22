# Reglas de Higiene de Workspace y Estructura (Directory Mastery)

## Objetivo
Mantener la entropía del proyecto en cero. Estructura de archivos predecible, semántica y sin basura digital.

---

## ESTRUCTURA & COLOCACIÓN (Colocation)

### Screaming Architecture
- Al mirar la raíz `src/`, se debe saber de qué trata el negocio (ej. `ventas/`, `auth/`), NO la tecnología (`components/`, `utils/`).
- **Modularidad**: Todo lo relacionado con una feature (tests, estilos, lógica, vistas) vive en la misma carpeta.

### Gestión de Archivos
- **Barrel Files (index.ts)**: Obligatorio en cada módulo para exponer solo lo público. Encapsulamiento real.
- **Nomenclatura Estricta**:
  - Clases/Componentes: `PascalCase.tsx`
  - Archivos lógicos/útiles: `kebab-case.ts`
  - Constantes: `UPPER_SNAKE_CASE.ts`

---

## REGLAS DE LIMPIEZA OBLIGATORIAS

### Eliminación de "Zombie Code"
- Ejecutar análisis de dependencias (ej. `knip` o `depcheck`) antes de cerrar una tarea grande.
- **Eliminar**:
  - Archivos no importados por nadie.
  - Exportaciones no usadas.
  - Dependencias en `package.json` que no se usan en el código.

### El Vertedero "Utils/Helpers"
- **PROHIBIDO** crear carpetas genéricas llamadas `utils` o `helpers` o `common` que crecen infinitamente.
- **Solución**: Buscar un nombre de dominio específico.
  - MAL: `utils/formatDate.ts`
  - BIEN: `shared/date-formatting/` o mejor, dentro del dominio que lo usa.

### Organización de Imports
- Usar `alias` de TypeScript (`@/domain`, `@/components`).
- **Orden**:
  1. Librerías externas (React, Nest).
  2. Imports absolutos internos (`@/shared`).
  3. Imports relativos (`./styles`).
- Prohibido subir niveles excesivos: `../../../../` (Usar alias).

---

## PROHIBIDO
- Archivos vacíos o con solo comentarios.
- Carpetas con un solo archivo (a menos que sea arquitectura hexagonal estricta).
- Mezclar idiomas (inglés/español) en nombres de archivos.
- Archivos temporales (`test.js`, `copia_de_user.ts`).

---

## COMANDO DE VERIFICACIÓN (Para la IA)
"Ejecuta `tree -L 3 -I node_modules` y verifica si algún archivo viola la nomenclatura o ubicación. Si encuentras archivos 'huerfanos' o carpetas 'utils' genéricas, propón una reestructuración."