# Proyecto

Backend profesional de autenticación construido con:

* NestJS
* PostgreSQL
* Prisma ORM
* JWT
* bcrypt
* Passport JWT
* Swagger

Objetivo:
Construir una plantilla backend enterprise reutilizable para futuros proyectos profesionales usando arquitectura moderna Node.js.

El proyecto NO tiene frontend.
Las pruebas se realizan mediante:

* Postman
* Swagger UI

---

# Objetivo Principal del Proyecto

Aprender arquitectura backend moderna real de mercado utilizando:

```text
NestJS
PostgreSQL
Prisma ORM
JWT Authentication
Passport
Guards
Swagger
```

El objetivo es construir una base profesional reutilizable para:

* SaaS
* APIs REST
* aplicaciones móviles
* paneles administrativos
* videojuegos backend
* microservicios

---

# Stack Tecnológico

## Backend

* Node.js
* NestJS
* TypeScript

## Base de datos

* PostgreSQL

## ORM

* Prisma ORM

## Seguridad

* JWT
* bcrypt
* passport
* passport-jwt

## Validaciones

* class-validator
* class-transformer

## Documentación

* Swagger
* OpenAPI

## Configuración

* dotenv
* @nestjs/config

## Desarrollo

* NestJS CLI
* hot reload
* ESLint
* Prettier

---

# Filosofía Arquitectónica

El proyecto sigue principios de:

```text
Arquitectura limpia
Separación de responsabilidades
Backend escalable
Código reusable
Buenas prácticas profesionales
```

NestJS utiliza arquitectura modular basada en:

```text
Modules
Controllers
Services
Providers
Guards
Strategies
Filters
DTOs
```

---

# Arquitectura Actual del Proyecto

```text
backend-nest-auth/
│
├── docs/
│   └── PROJECT_CONTEXT.md
│
├── prisma/
│   ├── migrations/
│   └── schema.prisma
│
├── src/
│   │
│   ├── auth/
│   │   ├── dto/
│   │   │   ├── login.dto.ts
│   │   │   └── register.dto.ts
│   │   │
│   │   ├── guards/
│   │   │   └── jwt-auth.guard.ts
│   │   │
│   │   ├── strategies/
│   │   │   └── jwt.strategy.ts
│   │   │
│   │   ├── auth.controller.ts
│   │   ├── auth.module.ts
│   │   └── auth.service.ts
│   │
│   ├── common/
│   │   └── filters/
│   │       └── http-exception.filter.ts
│   │
│   ├── prisma/
│   │   ├── prisma.module.ts
│   │   └── prisma.service.ts
│   │
│   ├── users/
│   │   ├── users.module.ts
│   │   └── users.service.ts
│   │
│   ├── app.module.ts
│   └── main.ts
│
├── .env
├── prisma.config.ts
├── package.json
├── tsconfig.json
└── nest-cli.json
```

---

# Variables de Entorno

Archivo:

```text
.env
```

Contenido actual:

```env
PORT=3000

JWT_SECRET=CLAVE_SUPER_SECRETA_CAMBIAR

DATABASE_URL="postgresql://postgres:PASSWORD@localhost:5432/backend_nest_auth?schema=public"
```

---

# Configuración Actual main.ts

Actualmente el backend configura:

* ValidationPipe global
* HttpExceptionFilter global
* Swagger
* puerto dinámico desde `.env`

Ejemplo:

```ts
const port = process.env.PORT ?? 3000;
```

---

# Base de Datos

## PostgreSQL

Base de datos principal del proyecto.

Razones:

* estándar profesional
* robustez
* escalabilidad
* ampliamente usado en empresas
* excelente integración con Prisma

Base de datos actual:

```text
backend_nest_auth
```

---

# Prisma ORM

ORM principal del proyecto.

Ventajas:

* tipado TypeScript
* migraciones
* queries limpias
* autocompletado
* seguridad tipada
* integración moderna con NestJS

---

# Prisma Service

El proyecto utiliza un `PrismaService` centralizado.

Responsabilidades:

```text
Conexión PostgreSQL
Acceso Prisma Client
Dependency Injection NestJS
```

Actualmente utiliza:

```text
@prisma/adapter-pg
```

por compatibilidad con Prisma 7.

---

# Modelo Actual Prisma

Archivo:

```text
prisma/schema.prisma
```

Modelo implementado:

```prisma
model User {
  id        String   @id @default(uuid())
  email     String   @unique
  password  String
  name      String?
  role      Role     @default(USER)
  isActive  Boolean  @default(true)
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

enum Role {
  USER
  ADMIN
}
```

---

# Sistema de Autenticación

Actualmente el backend implementa:

```text
Registro usuarios
Login JWT
Passport JWT
Guards
Rutas protegidas
Bearer Authentication
```

---

# Flujo Actual de Registro

## Endpoint

```http
POST /auth/register
```

## Flujo

```text
1. Validar DTO
2. Verificar usuario existente
3. Hash password con bcrypt
4. Crear usuario en PostgreSQL
5. Responder JSON seguro
```

---

# Flujo Actual de Login

## Endpoint

```http
POST /auth/login
```

## Flujo

```text
1. Validar DTO
2. Buscar usuario por email
3. Comparar password con bcrypt
4. Generar JWT
5. Devolver access_token
```

---

# JWT Strategy

El backend utiliza:

```text
Passport JWT Strategy
```

Archivo:

```text
jwt.strategy.ts
```

Responsabilidades:

```text
Leer Bearer Token
Validar JWT
Extraer payload
Inyectar req.user
```

Payload actual:

```ts
{
  sub: user.id,
  email: user.email,
  role: user.role,
}
```

---

# Guards

El backend utiliza:

```text
JwtAuthGuard
```

Basado en:

```text
AuthGuard('jwt')
```

Permite proteger rutas usando:

```ts
@UseGuards(JwtAuthGuard)
```

---

# Ruta Protegida Actual

## Endpoint

```http
GET /auth/profile
```

## Requiere

```text
Authorization: Bearer TOKEN
```

## Flujo

```text
Bearer Token
↓
JwtAuthGuard
↓
JwtStrategy
↓
req.user
↓
Ruta protegida
```

---

# DTO Validation

Actualmente el backend utiliza:

```text
ValidationPipe global
```

Configuración:

```ts
app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true,
    forbidNonWhitelisted: true,
    transform: true,
  }),
);
```

---

# Validaciones Implementadas

## RegisterDto

* email válido
* password mínima
* nombre opcional

## LoginDto

* email válido
* password mínima

---

# Manejo Centralizado de Errores

El backend implementa:

```text
HttpExceptionFilter global
```

Archivo:

```text
http-exception.filter.ts
```

Responsabilidades:

```text
400 Bad Request
401 Unauthorized
409 Conflict
500 Internal Server Error
```

Formato actual respuestas error:

```json
{
  "success": false,
  "statusCode": 400,
  "timestamp": "...",
  "path": "...",
  "message": "..."
}
```

---

# Swagger Documentation

Swagger está configurado globalmente.

Ruta:

```text
http://localhost:3000/api
```

Actualmente documenta:

```text
POST /auth/register
POST /auth/login
GET /auth/profile
```

Incluye:

* Bearer Authentication
* DTO documentation
* request examples
* response examples
* OpenAPI integration

---

# Endpoints Actuales

## Registro

```http
POST /auth/register
```

## Login

```http
POST /auth/login
```

## Perfil protegido

```http
GET /auth/profile
```

---

# Arquitectura Backend Actual

Flujo general:

```text
Client
↓
Controller
↓
Service
↓
Prisma ORM
↓
PostgreSQL
```

Flujo autenticación:

```text
Login
↓
JWT
↓
Bearer Token
↓
JwtAuthGuard
↓
JwtStrategy
↓
req.user
↓
Protected Route
```

---

# Testing

Herramientas actuales:

```text
Postman
Swagger UI
```

El proyecto NO tiene frontend actualmente.

---

# Estado Actual del Proyecto

## Implementado completamente

* NestJS
* PostgreSQL
* Prisma ORM
* Prisma Migrations
* Prisma Client
* bcrypt
* JWT
* Passport JWT
* JwtStrategy
* JwtAuthGuard
* rutas protegidas
* DTO Validation
* ValidationPipe
* Exception Filter
* Swagger/OpenAPI
* arquitectura modular
* tipado TypeScript

---

# Objetivo Actual del Backend

Construir una:

```text
Auth API enterprise-ready
```

con:

* arquitectura escalable
* seguridad moderna
* buenas prácticas backend
* documentación automática
* separación responsabilidades
* reutilización futura

---

# Próximas Fases Recomendadas

```text
Roles y permisos (RBAC)
Refresh Tokens
ConfigModule avanzado
Variables entorno tipadas
Logging profesional
Rate limiting
Docker
Testing unitario
Testing e2e
Deploy producción
```

---

# Notas Importantes

## El proyecto utiliza TypeScript

No JavaScript tradicional.

---

## NestJS abstrae Express internamente

Express sigue existiendo debajo de NestJS.

---

## El backend es completamente stateless

La autenticación se basa en JWT.

---

## Prisma reemplaza SQL manual

Ejemplo:

```ts
prisma.user.create()
prisma.user.findUnique()
```

---

# Objetivo Final

Crear una plantilla backend moderna, profesional y reusable para futuros proyectos reales usando:

```text
NestJS
PostgreSQL
Prisma
JWT
Passport
Swagger
TypeScript
```
