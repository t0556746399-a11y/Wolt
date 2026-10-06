 # 🛵 Wolt Clone

A food and grocery delivery platform with three roles: **customers** order from stores and restaurants, **managers** run their store and orders, and **couriers** pick up and complete deliveries. Order updates and customer feedback are delivered in real time with Socket.IO.

![Node.js](https://img.shields.io/badge/Node.js-Express_5-339933?logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_8-47A248?logo=mongodb&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-4-010101?logo=socketdotio&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens&logoColor=white)

## Features

**Customers**
- Browse stores and restaurants, filter by type and category, and search by name
- Browse products, add them to a basket, and check out
- Track orders and rate a store after delivery

**Managers**
- Create and edit a store, with image upload
- Add, update, and delete products
- View store orders and hand them over to couriers

**Couriers**
- Register as a courier
- See a live table of orders waiting for delivery and mark them as finished

**Platform**
- JWT authentication with role-based access control
- Request validation with Joi and password hashing with bcrypt
- Real-time notifications for new deliveries, finished deliveries, and customer feedback

## Order Flow

```mermaid
flowchart LR
    A([Customer checks out]) --> B[waiting]
    B -->|Manager hands over| C[deliver]
    C -->|Courier completes| D[finish]
    D --> E([Customer rates the store])
```

## Tech Stack

| | |
|---|---|
| **Server** | Node.js, Express 5, MongoDB with Mongoose, Socket.IO, JWT, bcryptjs, Joi, Multer, Morgan |
| **Client** | Vanilla JavaScript, HTML and CSS (Hebrew, RTL), Axios, Vite |

## Getting Started

**Requirements:** Node.js 18+ and a local MongoDB instance on `mongodb://localhost:27017`

```bash
git clone https://github.com/t0556746399-a11y/Wolt.git
cd Wolt
```

**1. Server** (runs on `http://localhost:3000`)

```bash
cd server
npm install
```

Create `server/.env`:

```env
JWT_SECRET=your_long_random_secret
PORT=3000        # optional
```

```bash
npm run dev      # or: npm start
```

The database `woltDB` is created automatically.

**2. Client**

```bash
cd client/client-wolt
npm install
npm run dev
```

Open the address Vite prints, followed by `/main.html`.

> The Socket.IO CORS list in `server/app.js` allows `127.0.0.1:5500` and `127.0.0.1:5501` (VS Code Live Server). If you use Vite, add its origin to that list.

## Roles

| Role | Value in code | Can do |
|---|---|---|
| Customer | `claient` | Browse, order, view own orders |
| Manager | `menager` | Manage own store, products, and orders |
| Courier | `deliver` | View delivery orders, mark them finished |

## API

Base URL: `http://localhost:3000`. Protected endpoints require `Authorization: Bearer <token>`.

| Resource | Endpoints |
|---|---|
| **Users** | `POST /users` register · `POST /users/login` · `GET /users/:id` · `PUT /users/:id` |
| **Stores** | `GET /stores` · `GET /stores/:id` · `POST /stores` · `PUT /stores/:id` · `DELETE /stores/:id` |
| **Products** | `GET /products` · `POST /products` · `PUT /products/:id` · `DELETE /products/:id` |
| **Orders** | `GET /orders` · `POST /orders` · `PUT /orders/:id` |

Store and product creation use `multipart/form-data` for image upload. Orders are filtered by role: customers see their own, managers see their store's, couriers see orders in `deliver` status.

### Real-time events

| Event | Direction | Purpose |
|---|---|---|
| `register` | client → server | Link a user to their socket |
| `order_transferred_to_deliver` | client → server | Announce a new delivery |
| `new_delivery_notification` | server → all | Notify couriers |
| `finish_delivery_from_courier` | client → server | Courier finished a delivery |
| `finish_delivery_notification` | server → all | Notify manager and customer |
| `message` | client ↔ server | Customer feedback request and rating |

## Project Structure

```text
Wolt/
├── server/
│   ├── app.js            # Express and Socket.IO setup
│   ├── config/           # Database connection
│   ├── models/           # Mongoose schemas and Joi validation
│   ├── controllers/      # Business logic
│   ├── routers/          # Route definitions
│   └── middlewares/      # Auth, validation, error handling
└── client/client-wolt/
    ├── main.html         # Home page
    ├── src/html/         # Pages: login, register, products, basket, checkout, manager, courier
    ├── src/js/           # Page logic
    ├── src/css/          # Page styles
    └── public/images/    # Store and product images
```
