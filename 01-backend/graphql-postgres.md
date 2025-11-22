# Reglas Backend NestJS + Postgres + GraphQL (Code First)

## Stack: NestJS | GraphQL (Mercurius/Apollo) | Postgres | TypeScript

---

## ESTRUCTURA
src/modulo/
  resolvers/                # GraphQL Resolvers
  cqrs/
    commands/               # Mutations logic
    queries/                # Queries logic
  dto/
    args/                   # InputTypes (Args)
    models/                 # ObjectTypes (Salida)
  domain/ ...               # Igual a REST
  dataloaders/              # Batching logic

---

## REGLAS OBLIGATORIAS

### Resolvers (GraphQL)
- `@Resolver()` define el módulo.
- `@Query()` para lectura, `@Mutation()` para escritura.
- Retornar `ObjectTypes`, nunca entidades de BD.
- Documentar con `{ description: '...' }` en decoradores.

### Performance & DataLoaders
- **CRÍTICO**: Usar DataLoaders para resolver campos anidados (Field Resolvers).
- Prohibido consultas SQL dentro de un loop de resolución.
- Limitar profundidad de query (Complexity).

### CQRS Adaptado
- Mutations -> Commands.
- Queries -> Queries (CQRS).
- Validar `Args` con `class-validator`.

### Postgres Optimization
- Selectivo: Pedir a BD solo columnas solicitadas por GQL (Info object).
- Uso estricto de índices y Foreign Keys.

### Código Limpio
- Handlers puros.
- Sin lógica de negocio en Resolvers.
- Nombres en español, tipos GQL en inglés técnico (ej. `CustomerInput`).

---

## PROHIBIDO ❌
- N+1 Queries (Usar DataLoader).
- Exponer IDs internos secuenciales (usar UUID).
- Mutations sin DTOs de entrada.
- Retornar `any` o JSON crudo.
- Emojis en código.

---

## CHECKLIST
- [ ] DataLoaders implementados
- [ ] Inputs validados
- [ ] Descripción en Schema GQL
- [ ] Handler <20 líneas
- [ ] Mappers BD↔GQL

---

## EJEMPLO
typescript
// usuario.resolver.ts
@Resolver(() => UsuarioModel)
export class UsuarioResolver {
  constructor(private readonly handler: GetUsuarioHandler) {}

  @Query(() => UsuarioModel, { name: 'usuario' })
  async obtenerUsuario(@Args('id') id: string) {
    return await this.handler.handle(new GetUsuarioQuery(id));
  }

  // Field Resolver para evitar N+1
  @ResolveField(() => [PedidoModel])
  async pedidos(
    @Parent() usuario: UsuarioModel,
    @Loader() pedidosLoader: DataLoader<string, PedidoModel[]>
  ) {
    return pedidosLoader.load(usuario.id);
  }
}