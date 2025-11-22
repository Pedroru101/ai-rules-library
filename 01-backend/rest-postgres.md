# Reglas Backend NestJS + Postgres + REST (TypeORM/Prisma)

## Stack: NestJS | PostgreSQL | TypeORM/Prisma | TypeScript | Jest

---

## ESTRUCTURA
src/modulo/
  controllers/              # Endpoints REST
  cqrs/
    commands/               # Escritura (Transaccional)
    queries/                # Lectura (Optimizado)
  dto/
    request/                # DTOs entrada
    response/               # DTOs salida
  domain/
    entities/               # Entidades ORM
    interfaces/             # IRepo
  repository/
    mappers/                # Entity ↔ Domain
  database/
    migrations/             # SQL versionado

---

## NOMENCLATURA
- Variables: camelCase
- Clases: PascalCase
- Tablas SQL: snake_case
- *Español* (salvo keywords)

---

## REGLAS OBLIGATORIAS

### Controllers (REST)
- 1 endpoint = 1 responsabilidad
- Swagger (@ApiProperty) obligatorio
- Inyección directa de Handler

### CQRS & Postgres
- **Commands**: Usar transacciones (@Transaction) si tocas >1 tabla.
- **Queries**: Usar `.select()` explícito (nunca `select *`).
- Handlers: Máx 20 líneas.
- *NO Services*, lógica en Handlers.

### Persistencia
- Migraciones obligatorias para cambios de schema.
- Índices en columnas de búsqueda frecuente.
- Repositorios retornan modelos de dominio (no entidades ORM directas).

### Performance
- Evitar N+1: Usar `JOIN` o `relationLoadStrategy: 'query'`.
- Paginación obligatoria en listas (`take`, `skip`).

### Código Limpio
- Early return.
- Máx 3 niveles indentación.
- Comentarios explicando el "por qué".
- Sin emojis en código.

---

## PROHIBIDO ❌
- Lazy loading en loops (N+1).
- Queries sin filtros/índices.
- Hard delete (usar soft delete).
- Services (usar Handlers).
- Lógica en Controllers.

---

## CHECKLIST
- [ ] Handler <20 líneas
- [ ] Transacción en escritura compleja
- [ ] Indices creados
- [ ] Swagger documentado
- [ ] Mappers usados
- [ ] Sin N+1 queries

---

## EJEMPLO
typescript
// crear-pedido.command-handler.ts
@CommandHandler(CrearPedidoCommand)
export class CrearPedidoCommandHandler {
  constructor(
    private readonly repo: IPedidoRepository,
    private readonly dataSource: DataSource 
  ) {}

  async handle(cmd: CrearPedidoCommand): Promise<PedidoRespuesta> {
    return await this.dataSource.transaction(async manager => {
      const producto = await this.repo.buscarProducto(cmd.productoId, manager);
      if (!producto.stock) throw new SinStockException();

      const pedido = await this.repo.guardar(cmd, manager);
      return PedidoMapper.toDto(pedido);
    });
  }
}