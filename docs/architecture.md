
# Shared Contracts Architecture

## Purpose

This repository provides language-independent contracts
for the e-commerce microservices ecosystem.

## Consumers

- ecommerce-api-gateway
- ecommerce-order-service
- ecommerce-inventory-service
- ecommerce-payment-service
- ecommerce-notification-service

## Contract Categories

### Common
Reusable structures such as Money and Address.

### Domain
Order, Payment and InventoryReservation schemas.

### Events
Asynchronous event contracts:

- OrderCreated
- PaymentCompleted
- PaymentFailed
- InventoryReserved

## Communication

Services use REST API contracts for synchronous
communication and event schemas for asynchronous
communication.

## Change Impact

Changes to shared contracts may affect multiple
downstream repositories.

Every contract modification should be evaluated
against its registered consumers.
