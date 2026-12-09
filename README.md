
# E-Commerce Shared Contracts

Shared data models, API schemas and event contracts
for the PreMortem-AI e-commerce demo ecosystem.

## Purpose

This repository acts as the central contract registry
for interconnected microservices.

## Repository Structure

- schemas/common: Reusable data structures.
- schemas/orders: Order domain schemas.
- schemas/payments: Payment domain schemas.
- schemas/inventory: Inventory domain schemas.
- schemas/events: Asynchronous event schemas.
- docs: Architecture and versioning documentation.
- examples: Sample contract payloads.

## Consumers

- ecommerce-api-gateway
- ecommerce-order-service
- ecommerce-inventory-service
- ecommerce-payment-service
- ecommerce-notification-service

## Technology

- JSON Schema Draft 2020-12
- YAML dependency metadata
- Semantic Versioning

## Version

Current baseline: v1.0.0

## Important

Changes to this repository may impact multiple
dependent microservices.

Review downstream consumers before merging
breaking contract modifications.
