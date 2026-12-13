# CartIQ

**AI-Powered E-Commerce Microservices**

A cloud-native e-commerce platform built with **.NET Aspire**, with AI-powered semantic product search and a product Q&A chatbot.

## Business problem
Online stores lose sales when shoppers can't find the right product. Keyword search misses intent ("something warm for hiking"), and support teams get flooded with questions the catalog already answers. At the same time, a monolithic shop is hard to scale during traffic spikes and slow to change.

## The problem
Build a store backend that:
- scales its catalog and cart independently,
- keeps cart prices in sync when catalog prices change, without tight coupling between services,
- understands natural-language search and product questions,
- stays secure, observable and easy to deploy.

## The solution
- **Microservices with .NET Aspire:** a Catalog service (PostgreSQL) and a Basket service (Redis), orchestrated and observed through an Aspire AppHost.
- **Event-driven sync:** Catalog publishes events such as `ProductPriceChanged` to **RabbitMQ** through **MassTransit**; Basket subscribes and updates carts, with retries and error handling.
- **GenAI features:** product descriptions are embedded with **All-MiniLM** (via Ollama) into a vector store for **RAG-based semantic search**, and a **Semantic Kernel** chatbot backed by Llama/Phi answers product questions.
- **Security:** **Keycloak** identity with JWT bearer authentication on the Basket service.
- **Deployment:** containerized services deployed to **Azure Container Apps** with `azd`.

## Impact
- Shoppers find products by meaning, not exact keywords, which can lift conversion and reduce abandoned searches.
- The chatbot deflects routine product questions from human support.
- Services scale and deploy independently, so a busy catalog or cart doesn't take the whole store down.
- Loose coupling through events makes it easy to add services such as ordering or recommendations later.

## Tech stack
.NET Aspire, C#, PostgreSQL, Redis, RabbitMQ, MassTransit, Keycloak, Semantic Kernel, Ollama (Llama, Phi, All-MiniLM), Docker, Azure Container Apps

---

## 🧩 Architecture Overview

- **Catalog Microservice**
  - Stores product data in PostgreSQL
  - Publishes events like `ProductPriceChanged` to RabbitMQ

- **Basket Microservice**
  - Uses Redis to manage session-based shopping cart data
  - Subscribes to Catalog events via RabbitMQ to sync basket prices
  - Secured using Keycloak + JWT

- **Client Application**
  - Built using **Blazor WebAssembly**
  - Communicates with backend services via REST and messaging

- **Messaging**
  - Pub/Sub with RabbitMQ
  - Resilient error handling, retries, and routing logic via MassTransit

- **Generative AI**
  - Embedded Q&A chatbot powered by **Semantic Kernel + Ollama**
  - RAG-based product semantic search using **Vector Store** and **All-MiniLM embeddings**

---

## 🧠 AI Capabilities

### 🔍 Semantic Product Search (RAG Flow)
- Generate embeddings for product descriptions using **Ollama's All-MiniLM**
- Store and query a **VectorDB** to enable real-time semantic product matching

### 💬 Q&A Chatbot
- Use **Semantic Kernel** to create prompt workflows
- Integrate **Ollama (Llama/Phi)** to answer contextual queries from users

---

## 🔒 Security

- Integrated **Keycloak** for identity management
- JWT Bearer tokens used to protect endpoints in the Basket service

---

## 🐳 Deployment

- All services are containerized using **Docker**
- Deploy to **Azure Container Apps** using:
  ```bash
  azd up     # Deploy
  azd down   # Teardown

  ```
