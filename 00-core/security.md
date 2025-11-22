# Reglas de Seguridad Fullstack (OWASP Hardened)

## Stack: Helmet | JWT | Throttler | Class-Validator | CORS

---

## ESTRUCTURA

```
src/
  common/
    guards/                 # Auth & Roles (RBAC)
    middleware/             # Rate Limit, Logger
    decorators/             # @CurrentUser, @Roles
  config/
    security.config.ts      # CORS, Helmet, Cookie setup
```

---

## REGLAS OBLIGATORIAS

### Autenticación & Sesión

- **JWT**: Access Token (15 min) + Refresh Token (7 días).
- **Almacenamiento**:
  - Access Token: Memoria (Frontend).
  - Refresh Token: Cookie HttpOnly, Secure, SameSite=Strict (Backend set).
- **Passwords**: Bcrypt o Argon2 obligatorios. Mínimo 10 caracteres.

### Validación & Sanitización (Backend)

- **Input**: `ValidationPipe({ whitelist: true, forbidNonWhitelisted: true })` global en NestJS. Esto elimina campos no definidos en el DTO.
- **SQL/NoSQL Injection**: Nunca concatenar strings en queries. Usar siempre ORM parameters o Prepared Statements.
- **Output**: Usar `ClassSerializerInterceptor` con `@Exclude()` para ocultar passwords/hashes en respuestas.

### Protección HTTP & Red

- **Headers**: `helmet()` obligatorio en main.ts.
- **CORS**: Whitelist estricta de dominios (sin * en producción).
- **Rate Limiting**: `ThrottlerModule` obligatorio para evitar DDoS/Brute Force.

### Frontend (React)

- **XSS**: Prohibido `dangerouslySetInnerHTML` salvo excepción justificada y saneada (DOMPurify).
- **Deps**: `npm audit` en CI/CD.
- **Redirecciones**: Validar que las URL de retorno sean internas/permitidas.

### Secretos

- Nunca commitear `.env`.
- Usar `ConfigService` (NestJS) para acceder a variables. No `process.env` directo.

---

## PROHIBIDO

- Logs con datos sensibles (PII, passwords, tokens).
- `eval()` o `new Function()`.
- CORS con `origin: *` o `credentials: true` simultáneos.
- Exponer stack traces en producción (Error 500 genérico).
- JWT en LocalStorage (vulnerable a XSS).
- Emojis en código.

---

## CHECKLIST

- [ ] Helmet activo
- [ ] Rate Limiting activo
- [ ] Whitelist en ValidationPipe
- [ ] Cookies HttpOnly
- [ ] CORS restringido
- [ ] Secretos fuera de Git

---

## EJEMPLO

```typescript
// main.ts (Configuración segura base)
async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  
  // 1. Headers de seguridad
  app.use(helmet());

  // 2. CORS Restrictivo
  app.enableCors({
    origin: process.env.ALLOWED_ORIGINS?.split(','),
    credentials: true,
    methods: 'GET,HEAD,PUT,PATCH,POST,DELETE',
  });

  // 3. Validación Estricta (Sanitización)
  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true, // Elimina datos extra
      forbidNonWhitelisted: true, // Lanza error si envían basura
      transform: true,
    }),
  );

  await app.listen(3000);
}

// user.entity.ts (Protección de salida)
export class User {
  @Column()
  username: string;

  @Exclude() // Nunca se envía al cliente
  @Column()
  passwordHash: string;

  constructor(partial: Partial<User>) {
    Object.assign(this, partial);
  }
}
```
