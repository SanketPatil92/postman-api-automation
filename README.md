# 🚀 DummyJSON API Test Automation Suite

A robust, automated API testing framework designed to validate foundational e-commerce backend workflows using **Postman**. This suite implements end-to-end integration flows across user authentication, product search capabilities, and dynamic shopping cart modifications.

---

## 🎯 Key Features & Test Coverage

The test collection maximizes validation stability across multiple functional areas, executing **83 assertions**:

* **🔐 Authentication Workflows (`/auth`)**
    * Simulates dynamic user login sequences (`POST /auth/login`).
    * Extracts bearer authentication tokens programmatically to authorize subsequent user requests (`GET /auth/me`).
* **📦 Product Catalog Verification (`/products`)**
    * Validates data contract models for retrieval endpoints (All Products vs Single Product).
    * Ensures deep payload integrity (type assertions verifying positive integers, non-empty strings, and required fields).
    * Implements edge-case error boundary assertions for invalid product resource IDs.
* **🛒 Cart State Lifecycle (`/carts`)**
    * Validates operations for items added to shopping carts (`POST`).
    * Assures real-time calculations work properly (verifying totals change appropriately based on item mutation).
    * Validates structural payload updates via `PUT`/`PATCH` methods.
* **🖼️ Media Handling (`/images`)**
    * Validates image resource paths and structure.
* **⚠️ Negative Boundary Scenarios**
    * Assures API resilience against corrupt parameters and enforces payload constraints.

---

---

## ▶️ How to Run

```bash
npm install -g newman
npm run test:regression
```

> **Note:** one negative scenario (`Negative Scenarios / Get Image with background color`) asserts JPEG magic bytes against a PNG response and **fails by design**, so Newman exits with a non-zero code. Everything else is expected to pass.

## 📁 Repo Layout

* `postman_collection.json` : collection executed by Newman
* `postman/` : Postman Git-sync format (collections + environments)
* `postman/environments/TestEnv1.environment.json` : environment used by the `test:regression` script
