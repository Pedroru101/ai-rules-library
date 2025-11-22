# Reglas de Refactorización y Compliance (The Code Police)

## Objetivo
Garantizar que la deuda técnica se paga inmediatamente. Si el código nuevo viola las reglas arquitectónicas, esta regla BLOQUEA el avance hasta corregirlo.

---

## METODOLOGÍA: RED-GREEN-REFACTOR-CLEAN

## 1. TRIGGERS DE ACTIVACIÓN
La IA debe autoevaluar su código generado buscando:
- **Complejidad Ciclomática**: ¿Hay más de 3 `if/else` anidados? -> **Refactorizar**.
- **Longitud**: ¿Función > 20 líneas o Clase > 150 líneas? -> **Extraer**.
- **Duplicidad**: ¿Código repetido en 2 lugares? -> **Principio DRY**.
- **Nombres**: ¿Variables como `data`, `temp`, `obj`? -> **Renombrar** a intención de negocio.

---

## REGLAS OBLIGATORIAS

### La Regla del Boy Scout
- *"Deja el código más limpio de lo que lo encontraste"*.
- Si tocas un archivo para una feature y ves una función sucia antigua, límpiala en un commit separado (`refactor: ...`).

### Extracción Atómica
- **S.O.L.I.D.** es ley.
- Si un Controller valida datos Y llama a la BD -> **Violación SRP**. Extraer validación a DTO y lógica a Handler.
- Si un Componente React tiene `useEffect` con lógica de negocio -> Extraer a `useHook`.

### Seguridad de Refactorización
- **Prohibido refactorizar sin Tests**: Si no hay test, crea un test unitario que pase (Green) antes de tocar la estructura.
- **Inmutabilidad**: No cambiar el comportamiento observable del sistema durante un refactor.

---

## PROHIBIDO ❌
- "Big Bang Refactor": Cambiar todo el sistema de golpe. Hacerlo paso a paso.
- Comentar código antiguo en lugar de borrarlo (para eso está Git).
- Ignorar tipos `any` existentes (deben corregirse a interfaces estrictas).
- Dejar `TODO`s sin un ticket asociado o explicación clara.

---

## CHECKLIST DE AUTO-VALIDACIÓN
- [ ] ¿Pasa el Linter sin warnings?
- [ ] ¿Se respetaron las capas (Dominio no depende de Infra)?
- [ ] ¿No hay números mágicos (hardcoded)?
- [ ] ¿Las funciones tienen un solo nivel de abstracción?