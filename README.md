# payment-gateway
Payment Gateway System

A Razorpay / Stripe–style Payment Gateway Implementation

📌 Overview

This project implements a fully functional payment gateway inspired by Razorpay and Stripe, built to handle real-world payment workflows including merchant onboarding, order creation, multi-method payments, and a hosted checkout experience.

The system allows:

Merchants to create and manage payment orders via secure APIs

Customers to complete payments using UPI or Card

Merchants to view transactions and analytics via a dashboard

Deterministic testing through a configurable test mode

The entire system is Dockerized and starts with a single command.

✨ Key Features
🔐 Merchant Authentication

API Key & API Secret–based authentication

All protected endpoints validate credentials

Test merchant auto-seeded on startup

📦 Order Management

Create and fetch payment orders

Strict validation rules

Guaranteed unique order IDs

💳 Payment Processing

Supported methods: UPI and Card

UPI VPA validation using regex

Card validation using Luhn algorithm

Card network detection (Visa, Mastercard, Amex, RuPay)

Secure handling (only last 4 digits stored)

🧾 Hosted Checkout Page

Public checkout flow (no authentication required)

Dynamic payment forms

Processing, success, and failure states

Payment status polling

📊 Merchant Dashboard

View API credentials

Transaction statistics

Payments table with real-time data

🧪 Test Mode (Evaluator Friendly)

Deterministic success/failure

Fixed processing delays

Designed for automated evaluation

🛠 Tech Stack
Layer	Technology
Backend	Node.js (Express)
Database	PostgreSQL 15
Dashboard	React
Checkout	React
Containers	Docker & Docker Compose
📁 Project Structure
payment-gateway/
├── docker-compose.yml
├── README.md
├── .env.example
├── backend/
│   ├── Dockerfile
│   └── src/
├── frontend/
│   ├── Dockerfile
│   └── src/
└── checkout-page/
    ├── Dockerfile
    └── src/

🚀 Getting Started
Prerequisites

Docker

Docker Compose

Start All Services
docker-compose up -d --build


This command starts all services in the correct order using health checks.

🌐 Service URLs
Service	URL
Backend API	http://localhost:8000

Dashboard	http://localhost:3000

Checkout Page	http://localhost:3001

PostgreSQL	localhost:5432
⚙️ Environment Configuration

Create .env using .env.example.

DATABASE_URL=postgresql://gateway_user:gateway_pass@postgres:5432/payment_gateway
PORT=8000

# Pre-seeded test merchant
TEST_MERCHANT_EMAIL=test@example.com
TEST_API_KEY=key_test_abc123
TEST_API_SECRET=secret_test_xyz789

# Payment simulation
UPI_SUCCESS_RATE=0.90
CARD_SUCCESS_RATE=0.95
PROCESSING_DELAY_MIN=5000
PROCESSING_DELAY_MAX=10000

# Test mode (required for evaluation)
TEST_MODE=false
TEST_PAYMENT_SUCCESS=true
TEST_PROCESSING_DELAY=1000

🧑‍💼 Test Merchant (Auto-Seeded)

The application automatically creates a test merchant at startup.

Merchant ID : 550e8400-e29b-41d4-a716-446655440000
Email       : test@example.com
API Key     : key_test_abc123
API Secret  : secret_test_xyz789


If the merchant already exists, insertion is skipped gracefully.

🔌 API Endpoints
Health Check
GET /health

{
  "status": "healthy",
  "database": "connected",
  "timestamp": "2024-01-15T10:30:00Z"
}

Create Order
POST /api/v1/orders


Requires:

X-Api-Key
X-Api-Secret

Get Order
GET /api/v1/orders/{order_id}

Create Payment
POST /api/v1/payments


Payments start in processing state

Flow: processing → success / failed

Get Payment
GET /api/v1/payments/{payment_id}

Public Checkout Endpoints
GET  /api/v1/orders/{order_id}/public
POST /api/v1/payments/public


No authentication required.

Test Endpoint (Evaluation)
GET /api/v1/test/merchant


Used by automated evaluators to verify system setup.

💳 Payment Validation Logic
UPI Validation

Regex based VPA validation

Format: username@bank

Card Validation

Luhn algorithm

Expiry date validation

Network detection

Secure storage (last 4 digits only)

🧪 Test Mode (Important)

Enable deterministic behavior for evaluation:

TEST_MODE=true
TEST_PAYMENT_SUCCESS=true
TEST_PROCESSING_DELAY=1000


When enabled:

No randomness

Fixed processing time

Predictable results

🖥 Frontend Routes
Dashboard
/login
/dashboard
/dashboard/transactions

Checkout
/checkout?order_id=order_xxxxxxxxxxxxxxxx

✅ Compliance Checklist

✔ Correct ID formats (order_ / pay_)

✔ Proper HTTP status codes

✔ Authentication enforced

✔ No sensitive data stored

✔ Deterministic test mode

✔ Docker dependency handling

✔ Required data-test-id attributes

📌 Notes

Designed for automated evaluation

Follows real-world payment gateway patterns

Emphasizes correctness, security, and reliability

👨‍💻 Author

Built as a FinTech payment gateway project demonstrating backend system design, validation logic, and production-grade API practices.