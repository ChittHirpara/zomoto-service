# Zomato Microservices Backend

A Zomato-style food ordering backend built using **Node.js microservices** and **RabbitMQ** (`fanout` exchange `zomato_order_events`).

## Architecture

```text
                      Client / Postman
                             |
                             v
                       API Gateway
                          :4000
                 /          |           \
                v           v            v
     User Order Service  Restaurant    Delivery
           :5001          Service      Service
             |             :5002        :5003
             v               |            |
        PostgreSQL           v            v
             |            MongoDB     PostgreSQL
             |                            ^
             +-----> RabbitMQ (fanout) ---+
                         |
                         v
                Restaurant Service
```

## Services

- **API Gateway (`:4000`)** — Proxies `/api/auth`, `/api/orders`, `/api/restaurants`, and `/api/deliveries`.
- **User Order Service (`:5001`)** — PostgreSQL (`zomato_users`), JWT auth, order lifecycle (`PLACED`, `CANCELLED`), publishes `order.created` and `order.cancelled` events.
- **Restaurant Service (`:5002`)** — MongoDB (`zomato_restaurants`), restaurant & food management, consumes order events via `restaurant_order_events`.
- **Delivery Service (`:5003`)** — PostgreSQL (`zomato_deliveries`), consumes order events via `delivery_order_events`, manages delivery partner assignment and delivery statuses.

## Setup

1. Create PostgreSQL databases:
   ```sql
   CREATE DATABASE zomato_users;
   CREATE DATABASE zomato_deliveries;
   ```
2. Copy each `.env.example` to `.env` and fill in your PostgreSQL, MongoDB, JWT, and RabbitMQ credentials.
3. Install dependencies in `api-gateway` and each service under `services/`:
   ```bash
   cd api-gateway && npm install
   cd ../services/user-order-service && npm install
   cd ../restaurant-service && npm install
   cd ../delivery-service && npm install
   ```
4. Start the services:
   ```bash
   cd services/user-order-service && npm run dev
   cd services/restaurant-service && npm run dev
   cd services/delivery-service && npm run dev
   cd api-gateway && npm run dev
   ```
