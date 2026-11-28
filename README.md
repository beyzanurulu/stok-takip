# Stock Management System (FLO Internship Project)

A full-stack stock management system built during the FLO Online Internship program. Store staff can track products, see low and out-of-stock items, update stock and manage the product catalog through a dashboard.

```
stok-takip/
├── backend/    Spring Boot REST API (Java 17, PostgreSQL, JWT auth)
└── frontend/   React + Vite dashboard
```

## Tech Stack

| Part | Stack |
|---|---|
| Backend | Java 17, Spring Boot 2.7, Spring Data JPA, Spring Security, JWT (jjwt), Bean Validation, Lombok |
| Database | PostgreSQL |
| Frontend | React 19, Vite, Recharts, Lucide Icons, plain CSS |
| Deployment | Frontend on Vercel, backend at `https://stokyonetim.xyz` |

## Features

- **Auth:** register and login with JWT. Passwords are hashed with BCrypt. The API is stateless; every request except `/auth/**` needs a token.
- **Roles:** `ADMIN`, `MANAGER`, `PERSONNEL`. All roles can view products. `ADMIN` and `MANAGER` can create categories and list users. Only `ADMIN` can delete products and users.
- **Products:** create, list (paginated), view, update and delete. Each product has name, description, SKU, stock, reorder point (ROP), size, color, gender, price, kids flag and category.
- **Stock views:** total stock and low-stock list (stock at or below ROP) come from the backend.
- **Dashboard:** total SKUs, total stock, low/out-of-stock counts, total value and a category-based stock chart.
- **Products page:** search, filters, server-side pagination, debounced search suggestions and CSV export.

More detail on the frontend is in [`frontend/README.md`](frontend/README.md).

## Architecture

```
React (Vite)  ──HTTP + JWT──▶  Spring Boot API  ──JPA──▶  PostgreSQL
                               controller → service → repository
```

The backend follows a layered structure: `controller`, `service`, `repository`, `entity`, `dto`, `helper` (mappers), `exception` and `security` (JWT filter, security config).

## API Endpoints

| Method | Path | Description |
|---|---|---|
| POST | `/auth/register` | Create a user |
| POST | `/auth/login` | Log in, returns a JWT |
| GET | `/product?page=&size=&sort=` | Paginated product list |
| GET | `/product/all-products` | All products |
| GET | `/product/{id}` | Single product |
| POST | `/product` | Create a product |
| PUT | `/product/{id}` | Update a product |
| DELETE | `/product/{id}` | Delete a product (ADMIN only) |
| GET | `/product/all-stock` | Total stock |
| GET | `/product/low-stock` | Products at or below ROP |
| GET / POST | `/category` | List / create categories (create: ADMIN, MANAGER) |
| GET | `/users?page=&size=` | List users (ADMIN, MANAGER) |
| GET | `/users/{id}` | Get a user (ADMIN only) |
| DELETE | `/users/{id}` | Delete a user (ADMIN only) |

## Running Locally

### 1. Database

Create a PostgreSQL database:

```sql
CREATE DATABASE stokyonetimdb;
```

### 2. Backend

Requirements: Java 17. Set the environment variables, then run:

```bash
cd backend
export DB_URL=jdbc:postgresql://localhost:5432/stokyonetimdb   # optional, this is the default
export DB_USERNAME=your_db_user
export DB_PASSWORD=your_db_password
export JWT_SECRET=a_long_random_secret
./mvnw spring-boot:run        # http://localhost:8081
```

Tables are created automatically (`ddl-auto=update`).

> CORS currently allows only the Vercel domain. For local development, add `http://localhost:5173` to `allowedOriginPatterns` in `backend/src/main/java/com/floproje/StokYonetim/security/config/WebSecurityConfig.java`.

### 3. Frontend

Requirements: Node.js 18+.

```bash
cd frontend
echo "VITE_API_URL=http://localhost:8081" > .env
npm install
npm run dev                   # http://localhost:5173
```
