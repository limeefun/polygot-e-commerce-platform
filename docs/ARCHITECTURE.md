# System Architecture

## Architecture Diagram

![System Architecture Diagram](./assets/polyglot-e-commerce-platform.drawio.svg)

## Technology Stack

### Frontend/Client (NextJs)

**Justification**

- SEO is existential for e-commerce: product listing and detail pages need to be crawlable and fast on first paing. A pure client-rendered React SPA ships an empty <div> to a crawler while Next.js server-renders(or pre-renders) those pages so they actually have content when Google - or a shared link preview hits them.
- Mixed rendering needs: Catalog/product pages are read-heavy and change infrequently which makes it a great candidate for static generation with periodic revalidation (ISR), which means most catalog traffic never even hits the Go Fiber service i.e it's servered from a cache at the edge. Cart and checkout are stateful and personalized -> those render client-side or via server actions per request. Next.js lets you mix both in one app instead of running two separate frontends.
- Built-in image optimization: Product images are the heaviest asset on most storefronts; this is solved instead of hand-rolling a CDN image pipeline.
- It's the industry default for this exact use case

### API Gateway

- It's the client single entry point. Without it the Next.js app would need to know the hostnames/ports of four different backend services and handle four different sets of CORS rules. The gateway provides the client one base URL and does path-based routing behind he scenes (`/catalog/* /orders/*, e.t.c`).
- It centralizes cross-cutting concerns that shouldn't be duplicated in every service such as TLS termination, a first pass at auth-token validation, rate limiting and injecting the correlationn/trace ID for distributed tracing.

### Catalog (Go Fiber)

**Feature**

- Product data
- Inventory counts

**Justification**
Needs a lightweight, fast framework due to the read heavy latency-sensitve nature of the service

### Auth & users (NestJs)

**Features**

- identity
- sessions
- profiles

**Justification**
NestJs structure fits the need for a mature ecosystem of auth libraries/guards/decorators provided

### orders & Payments (Spring Boot)

**Features**

- Order fulfillment
- Payment handling

**Justification**
This is the most transactionally sensitive part of the system. Spring Boot provides the strong consistent and mature transaction/saga tooling needed

### AI search (FastAPI)

**Features**

- embeddings
- vector search

**Justification**
Python owns the ML/embedding ecosystem and doesn't have any close competition.
