# Inventory API

A RESTful inventory management API built with [NestJS](https://nestjs.com/), [Prisma](https://www.prisma.io/), and PostgreSQL, featuring JWT authentication and interactive Swagger/OpenAPI documentation.

## Tech Stack

- **Framework:** NestJS 12 (ESM, TypeScript)
- **Database & ORM:** PostgreSQL with Prisma (`@prisma/client` & `@prisma/adapter-pg`)
- **Authentication:** JWT (`@nestjs/jwt`) & `bcrypt` password hashing
- **API Documentation:** Swagger / OpenAPI (`@nestjs/swagger`)
- **Testing:** Vitest & Supertest
- **Linting & Formatting:** Oxlint & Prettier

## Prerequisites

- [Node.js](https://nodejs.org/) (v20+ recommended)
- [PostgreSQL](https://www.postgresql.org/) database instance

## Getting Started

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Environment Variables

Create a `.env` file in the root directory with the following variables:

```env
DATABASE_URL="postgresql://USER:PASSWORD@HOST:PORT/DATABASE?schema=public"
JWT_SECRET="your-secret-key"
JWT_EXPIRES_IN="1d"
PORT=3000
```

| Variable | Description | Default |
| --- | --- | --- |
| `DATABASE_URL` | PostgreSQL connection string | — (required) |
| `JWT_SECRET` | Secret key for signing JWT tokens | — (required) |
| `JWT_EXPIRES_IN` | JWT token expiration duration | `1d` |
| `PORT` | Port the HTTP server listens on | `3000` |

### 3. Run Database Migrations

Generate the Prisma client and apply migrations:

```bash
npx prisma generate
npx prisma migrate deploy
```

For local development with migration creation:

```bash
npx prisma migrate dev
```

### 4. Start the Application

```bash
# Development (watch mode)
npm run start:dev

# Standard start
npm start

# Production build & run
npm run build
npm run start:prod
```

Once running, the API is available at `http://localhost:3000/api` and Swagger UI is available at `http://localhost:3000/docs`.

## API Endpoints

All routes are prefixed with `/api`.

### Health / Root

| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/api` | Public | Basic welcome/health check |

### Authentication

| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/api/auth/register` | Public | Register a new user |
| `POST` | `/api/auth/login` | Public | Log in and receive a JWT access token |

**Request body (`POST /api/auth/register` & `POST /api/auth/login`):**

```json
{
  "email": "user@example.com",
  "passWord": "yourpassword"
}
```

> **Note:** `passWord` must be a string with at least 6 characters.

### Products

All `/api/products` endpoints require a Bearer token in the `Authorization` header:

```text
Authorization: Bearer <your-jwt-token>
```

| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/api/products` | Bearer | Create a new product |
| `GET` | `/api/products` | Bearer | List products (supports `offset`, `count`, and `name` query params) |
| `GET` | `/api/products/:id` | Bearer | Get a single product by ID |
| `PATCH` | `/api/products/:id` | Bearer | Update a product by ID |
| `DELETE` | `/api/products/:id` | Bearer | Delete a product by ID |

**Create Product body (`POST /api/products`):**

```json
{
  "name": "Wireless Mouse",
  "quantity": 100,
  "price": 29.99
}
```

## Available Scripts

| Script | Command | Description |
| --- | --- | --- |
| `npm run build` | `nest build` | Compile the TypeScript project to `dist/` |
| `npm start` | `nest start` | Start the application |
| `npm run start:dev` | `nest start --watch` | Start in watch mode for development |
| `npm run start:debug` | `nest start --debug --watch` | Start in debug watch mode |
| `npm run start:prod` | `node dist/main` | Run the compiled production build |
| `npm test` | `vitest run` | Run unit tests |
| `npm run test:watch` | `vitest` | Run unit tests in watch mode |
| `npm run test:cov` | `vitest run --coverage` | Run unit tests with coverage report |
| `npm run test:e2e` | `vitest run --config ./vitest.config.e2e.ts` | Run end-to-end tests |
| `npm run lint` | `oxlint --type-aware src/ test/` | Lint source and test files |
| `npm run format` | `prettier --write "src/**/*.ts" "test/**/*.ts"` | Format source and test files |

## Project Structure

```text
├── prisma/
│   ├── migrations/        # Prisma database migrations
│   └── schema.prisma      # Database schema (User, Product)
├── src/
│   ├── auth/              # Authentication module, controller, service, guard & DTOs
│   ├── prisma/            # Prisma module & service
│   ├── products/          # Products CRUD module, controller, service & DTOs
│   ├── app.controller.ts  # Root controller
│   ├── app.module.ts      # Root NestJS module
│   ├── app.service.ts     # Root service
│   └── main.ts            # Application entry point & Swagger setup
├── test/                  # End-to-end tests
├── prisma.config.ts       # Prisma configuration
├── vitest.config.ts       # Unit test configuration
└── vitest.config.e2e.ts   # E2E test configuration
```

## License

This project is marked as `UNLICENSED` (`private: true` in `package.json`).
