# Reglas Frontend React + GraphQL + Tailwind

## Stack: React | TypeScript | Apollo Client | GraphQL Codegen | Tailwind

---

## ESTRUCTURA
src/
  components/ui/            # UI Kit agnóstico
  features/
    {modulo}/
      graphql/              # .graphql files (fragments/queries)
      components/           # Componentes del dominio
      hooks/                # Hooks generados + Custom logic
  graphql/                  # Schema y tipos generados (Codegen)

---

## REGLAS OBLIGATORIAS

### GraphQL & Data
- **Code First**: Escribir query `.graphql` -> Ejecutar Codegen -> Usar Hook generado.
- **Fragmentos**: Cada componente define su fragmento de datos (`UserInfoFragment`).
- **Colocación**: El archivo `.graphql` vive al lado del componente que lo usa.
- **Fetch Policy**: `cache-first` por defecto, `network-only` para datos críticos.

### Estilos y Contraste
- **Design System**: Definir colores en `tailwind.config.js` basados en tokens (`surface`, `content-subtle`).
- **Texto**: Usar `text-slate-900 dark:text-slate-50` como base.
- **Estados**: Definir estilos para `hover`, `active`, `disabled` visualmente claros.

### Arquitectura de Componentes
- **Container/Presentational**: 
  - *Container*: Usa el Hook generado (`useGetUsuarioQuery`).
  - *Presentational*: Recibe datos puros y renderiza.
- **Memoización**: `useMemo` para cálculos costosos derivados de GQL.

### Código Limpio
- **Nombrado**: Queries = `Get{Entidad}`, Mutations = `Update{Entidad}`.
- **Error Handling**: UI específica para `error` de Apollo.
- **Validación**: Zod + React Hook Form alineado con Schema GQL.

---

## PROHIBIDO ❌
- Escribir queries `gql` dentro del archivo .tsx.
- Usar `any` en respuestas (usar tipos generados).
- Ignorar estados de `loading` y `error`.
- Textos con bajo contraste (gris claro sobre blanco).
- Emojis en código.

---

## CHECKLIST
- [ ] Hooks generados por Codegen
- [ ] Fragmentos por componente
- [ ] Contraste AA verificado
- [ ] No lógica en JSX
- [ ] Manejo de Loading/Error

---

## EJEMPLO
graphql
# usuario-card.graphql
fragment UsuarioCardData on Usuario {
  id
  nombre
  avatar
  rol
}

query GetPerfil($id: ID!) {
  usuario(id: $id) {
    ...UsuarioCardData
  }
}

typescript
// UsuarioContainer.tsx
export const UsuarioContainer = ({ id }: { id: string }) => {
  // Hook autogenerado por Codegen
  const { data, loading, error } = useGetPerfilQuery({ variables: { id } });

  if (loading) return <Skeleton className="h-32 w-full bg-surface-muted" />;
  if (error) return <ErrorAlert message="Error al cargar perfil" />;

  return <UsuarioCard usuario={data.usuario} />;
};

// UsuarioCard.tsx
interface Props {
  usuario: UsuarioCardDataFragment; // Tipo estricto del fragmento
}

export const UsuarioCard = ({ usuario }: Props) => (
  <div className="bg-surface p-4 rounded-lg border border-border shadow-sm">
    <h3 className="text-lg font-bold text-content-strong">{usuario.nombre}</h3>
    <span className="text-sm text-content-subtle">{usuario.rol}</span>
  </div>
);