# Async Payment Gateway System 

A **production-ready asynchronous payment gateway** designed to showcase scalable fintech system design.
The system supports background payment processing, secure webhook delivery, embeddable checkout SDK, refund handling, and idempotent APIs with strong fault tolerance.

---

## ✨ Features Overview

### 🔄 Asynchronous Payment Processing

* Background execution using **Bull + Redis**
* Dedicated queues for:

  * Payment execution
  * Webhook delivery
  * Refund processing
* Independent worker services for each queue
* Payment lifecycle:

```
pending → success / failed
```

---

### 📡 Webhook Delivery System

* Secure **HMAC-SHA256** signature via `X-Webhook-Signature`
* Automatic retries with **exponential backoff**
* Production retry schedule:

  * 1 min → 5 min → 30 min → 2 hrs
* Test mode retry schedule:

  * 5s → 10s → 15s → 20s
* Maximum **5 retry attempts**
* Supported webhook events:

  * `payment.success`
  * `payment.failed`
  * `refund.processed`
* Webhook URL and secret configurable from merchant dashboard

---

### 🧩 Embeddable Checkout SDK

* Modal / iframe-based checkout experience
* No external redirection
* Secure communication using `postMessage`
* Fully responsive for mobile and desktop
* Supported callbacks:

  * `onSuccess`
  * `onFailure`
  * `onClose`

---

### 💸 Refund Handling

* Supports **full and partial refunds**
* Refunds processed asynchronously
* Webhook notification after completion
* Refund amount validation enforced
* Refund lifecycle:

```
pending → processed
```

---

### 🔑 Idempotency Support

* APIs protected using `Idempotency-Key`
* Duplicate requests return cached responses
* Keys expire after **24 hours**
* Scoped per merchant
* Prevents duplicate charges and retries

---

## 🏗 Architecture

```
Payment Gateway System
│
├── Backend (Express.js | Port 8000)
│   ├── REST APIs
│   ├── Bull Queues
│   │   ├── paymentWorker.js
│   │   ├── webhookWorker.js
│   │   └── refundWorker.js
│   └── PostgreSQL
│       ├── merchants
│       ├── orders
│       ├── payments
│       ├── refunds
│       ├── webhook_logs
│       └── idempotency_keys
│
├── Redis (Port 6379)
│   └── Queue storage
│
├── Frontend
│   ├── Dashboard (React + Vite | Port 3000)
│   │   ├── /dashboard
│   │   ├── /dashboard/transactions
│   │   ├── /dashboard/webhooks
│   │   └── /dashboard/docs
│   │
│   ├── Checkout App (React + Vite | Port 3001)
│   │   ├── /checkout
│   │   └── /checkout?embedded=true&order_id=X
│   │
│   └── Checkout SDK (checkout.js)
│
└── Test Utilities
└── Webhook Receiver (Port 3002)
```

---

## 🚀 Getting Started

### Prerequisites

* Docker Desktop
* Git

---

### Setup & Run

1. **Clone the repository**

```bash
git clone https://github.com/AmruthaImmidisetti/async-payment-gateway.git
cd async-payment-gateway
```

2. **Build and start services**

```bash
docker-compose up -d --build
```

3. **Verify running containers**

```bash
docker-compose ps
```

---

### Service URLs

* API: [http://localhost:8000](http://localhost:8000)
* Dashboard: [http://localhost:3000](http://localhost:3000)
* Checkout: [http://localhost:3001](http://localhost:3001)

---

### Health Check

```bash
curl http://localhost:8000/health
```

---

## 🧪 Test Merchant Details

Auto-seeded during startup:

| Field      | Value                                       |
| ---------- | ------------------------------------------- |
| Email      | [test@example.com](mailto:test@example.com) |
| API Key    | key_test_abc123                             |
| API Secret | secret_test_xyz789                          |

---

## 📘 API Usage

### Base URL

```
http://localhost:8000
```

### Authentication Headers

```http
X-Api-Key: key_test_abc123
X-Api-Secret: secret_test_xyz789
```

---

### Create Order

**POST** `/api/v1/orders`

```json
{
  "amount": 50000,
  "currency": "INR",
  "receipt": "receipt_123",
  "notes": {
    "customer_name": "John Doe"
  }
}
```

---

### Create Payment

**POST** `/api/v1/payments`

**UPI**

```json
{
  "order_id": "order_id",
  "method": "upi",
  "vpa": "user@paytm"
}
```

**Card**

```json
{
  "order_id": "order_id",
  "method": "card",
  "card": {
    "number": "4111111111111111",
    "expiry_month": "12",
    "expiry_year": "2025",
    "cvv": "123",
    "holder_name": "John Doe"
  }
}
```

Payments are created instantly and finalized asynchronously.

---

## 🖥 Frontend Applications

### Dashboard (Port 3000)

* Merchant authentication
* API key and secret management
* Payment analytics
* Transactions listing
* Webhook configuration
* API documentation

### Checkout (Port 3001)

* Order summary
* Payment method selection
* Processing state indicator
* Success / failure screens

---

## 🗄 Database Design

Tables included:

* merchants
* orders
* payments
* refunds
* webhook_logs
* idempotency_keys

(Refer schema files for details.)

---

## 🧪 Test Mode Configuration

```bash
TEST_MODE=true
TEST_PAYMENT_SUCCESS=true
TEST_PROCESSING_DELAY=1000
```

Ensures deterministic behavior during evaluation.

---

## 🔁 Async Processing Flow

```
Client submits payment
→ API stores payment (pending)
→ Job added to queue
→ Worker processes payment
→ Status updated
→ Webhook triggered
→ Merchant notified
```

---

## 📁 Project Structure

```
async-payment-gateway/
├── backend/
├── frontend/dashboard/
├── checkout/
├── docker-compose.yml
├── README.md
└── .env.example
```

---

## 📝 Deployment Notes

* Secure secrets management
* TLS for all services
* Independent worker scaling
* Webhook observability
* Configurable retry and backoff strategies

---

## ✅ Deliverable 2 Coverage

* Asynchronous job queues
* Redis-backed workers
* Secure webhooks with retries
* Embeddable checkout SDK
* Refund processing
* Idempotency enforcement
* Dockerized deployment
* Merchant dashboard
* Test utilities

---

## 🔚 Summary

This project demonstrates a **real-world asynchronous payment gateway architecture**, focusing on scalability, reliability, and production-grade fintech system design.


Just tell me 😊
