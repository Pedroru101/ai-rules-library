# Reglas Frontend React + REST + Tailwind

## Stack: React 18+ | TypeScript | TanStack Query | Zustand | Tailwind CSS | Axios

---

## ESTRUCTURA
src/
  components/ui/            # Átomos visuales (Button, Input) - Reutilizables
  features/                 # Módulos de negocio
    {modulo}/
      api/                  # Endpoints y tipos
      components/           # Organismos específicos
      hooks/                # Lógica de estado y queries
  hooks/                    # Hooks globales (useTheme, useAuth)
  lib/                      # Config (axios, queryClient)
  routes/                   # Definición de rutas

---

## NOMENCLATURA
- Componentes: PascalCase.tsx
- Hooks: useCamelCase.ts
- Clases CSS: Tailwind Utility-first
- *Español* (excepto props estándar y keywords)

---

## REGLAS OBLIGATORIAS

### Componentes (UI)
- **Logic-less**: Solo reciben props y renderizan.
- **Atomicidad**: Máximo 100 líneas por archivo (dividir en sub-componentes).
- **Estilos**: Tailwind obligatorio. No CSS modules ni Styled Components.
- **Accesibilidad**: Todo elemento interactivo debe tener `aria-label` si no tiene texto visible.

### Manejo de Estado (REST)
- **Server State**: `TanStack Query` obligatorio para todo GET.
- **Mutations**: `useMutation` para POST/PUT/DELETE. Invalidar queries tras éxito.
- **Client State**: `Zustand` solo para estado global UI (modales, tema).
- **No useEffect**: Evitar para fetching de datos (usar useQuery).

### Contrastes y Diseño (Tailwind)
- **Colores Semánticos**: Usar variables (`bg-primary`, `text-on-primary`) no colores duros (`bg-blue-500`).
- **Modo Oscuro**: Soporte nativo `dark:` en todos los componentes base.
- **Ratio**: Texto pequeño mín 4.5:1, grande 3:1 (WCAG AA).
- **Focus**: `focus-visible:ring` obligatorio en inputs/botones.

### Código Limpio
- **Separación**: 1 Componente = 1 Hook personalizado (si tiene lógica).
- **Imports**: Absolutos (`@/components/...`).
- **Early Return**: Renderizar `if (isLoading) return <Skeleton />`.
- **Tipado**: `interface Props` explícita en cada componente.

---

## PROHIBIDO ❌
- `useEffect` para llamadas API.
- Estilos inline (`style={{...}}`).
- Hardcodear colores HEX (usar config de Tailwind).
- Componentes >200 líneas.
- Lógica de negocio dentro del JSX.
- Emojis en el código.

---

## CHECKLIST
- [ ] Componente separado de lógica (Hook)
- [ ] TanStack Query implementado
- [ ] Soporte Dark Mode verificado
- [ ] Tipos estrictos (no any)
- [ ] Colores semánticos usados

---

## EJEMPLO
typescript
// use-crear-usuario.ts
export const useCrearUsuario = () => {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: (nuevoUsuario: CrearUsuarioDto) => api.post('/usuarios', nuevoUsuario),
    onSuccess: () => {
      queryClient.invalidateQueries(['usuarios']);
      toast.success('Usuario creado');
    }
  });
};

// CrearUsuarioForm.tsx
export const CrearUsuarioForm = () => {
  const { mutate, isPending } = useCrearUsuario(); // Lógica extraída
  const { register, handleSubmit } = useForm<CrearUsuarioDto>();

  return (
    <form onSubmit={handleSubmit((data) => mutate(data))} className="space-y-4">
      <input 
        {...register('nombre')} 
        className="bg-background text-foreground border-input focus:ring-primary"
      />
      <Button isLoading={isPending} type="submit">
        Guardar
      </Button>
    </form>
  );
};