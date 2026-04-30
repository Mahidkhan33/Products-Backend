# Products Backend API

RESTful API for product management with authentication (Node.js/Express/Mongoose).

## Quick Start
```bash
cd backend
npm install
# Set MONGODB_URI, PORT, JWT_SECRET in .env
npm run dev
```

## Project Index
- `backend/server.js`: App entry point.
- `backend/src/models`: Mongoose schemas (User, Product).
- `backend/src/routes`: API endpoints.
- `backend/src/controllers`: Logic handlers.

## API Endpoints
| Category | Endpoint | Action | Auth |
| :--- | :--- | :--- | :--- |
| **Auth** | `POST /auth/register` | Register User | No |
| | `POST /auth/login` | Get JWT | No |
| **Products** | `GET /products` | List Products | No |
| | `GET /products/:id` | View Product | No |
| | `POST /products` | Create Product | Yes |
| | `PUT /products/:id` | Update Product | Yes |
| | `DELETE /products/:id` | Delete Product | Yes |
