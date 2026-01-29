# Go Simple CRUD API 2

A simple RESTful API built with Go, PostgreSQL, and standard libraries. This project implements a layered architecture (Controller/Handler, Service, Repository, Model) for managing Categories and Products.

## Live Demo

[https://go-simple-crud-2-production.up.railway.app/](https://go-simple-crud-2-production.up.railway.app/)

## Tech Stack

- **Language**: Go (Golang)
- **Database**: PostgreSQL
- **Configuration**: Viper
- **Driver**: lib/pq

## Project Structure

```text
.
├── database/           # Database connection & initialization
├── handlers/           # HTTP Handlers (Controllers)
├── models/             # Data structures (Entities)
├── repositories/       # Database access layer (CRUD logic)
├── services/           # Business logic layer
├── .env                # Environment variables (Configuration)
├── go.mod              # Go dependencies
└── main.go             # Application entry point & Routing
```

## API Endpoints

### Categories

| Method   | Endpoint             | Description              |
| :------- | :------------------- | :----------------------- |
| `GET`    | `/api/category`      | Get all categories       |
| `GET`    | `/api/category/{id}` | Get category by ID       |
| `POST`   | `/api/category`      | Create new category      |
| `PUT`    | `/api/category/{id}` | Update existing category |
| `DELETE` | `/api/category/{id}` | Delete category          |

### Products

| Method   | Endpoint            | Description                                |
| :------- | :------------------ | :----------------------------------------- |
| `GET`    | `/api/product`      | Get all products (includes category name)  |
| `GET`    | `/api/product/{id}` | Get product by ID (includes category name) |
| `POST`   | `/api/product`      | Create new product                         |
| `PUT`    | `/api/product/{id}` | Update existing product                    |
| `DELETE` | `/api/product/{id}` | Delete product                             |

## API Request Examples

### 1. Create Category

**POST** `/api/category`

```json
{
  "name": "Electronics",
  "description": "Gadgets and devices"
}
```

### 2. Create Product

**POST** `/api/product`

```json
{
  "name": "Smartphone",
  "price": 5000000,
  "stock": 50,
  "category_id": 1
}
```

### 3. Get Product Detail

**GET** `/api/product/1`
**Response:**

```json
{
  "id": 1,
  "name": "Smartphone",
  "price": 5000000,
  "stock": 50,
  "category_id": 1,
  "category_name": "Electronics"
}
```

## Run Locally

### 1. Prerequisites

- Go 1.22+
- PostgreSQL database

### 2. Setup Environment

Create a `.env` file in the root directory:

```env
PORT=8080
DB_CONNECTION=postgres://user:password@localhost:5432/dbname?sslmode=disable
```

### 3. Install Dependencies

```bash
go mod tidy
```

### 4. Run the Application

```bash
go run main.go
```

## Database Schema

The project uses a simple relational schema:

- **`categories`**: `id`, `name`, `description`
- **`products`**: `id`, `name`, `price`, `stock`, `category_id` (FK)

> [!NOTE]
> When fetching products, the application perform a `LEFT JOIN` with the `categories` table to provide the `category_name` in the response for better usability.
