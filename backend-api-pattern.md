---
name: backend-api-pattern
description: Build maintainable backend APIs with consistent validation, error handling, and service architecture.
---

# Backend API Pattern

## Endpoint Design

Document:

- [ ] HTTP Method
- [ ] URL
- [ ] Authentication
- [ ] Request schema
- [ ] Response schema

## Validation

- [ ] Validate all external input.
- [ ] Return consistent validation errors.
- [ ] Never expose internal exceptions.

## Architecture
Route
↓
Controller
↓
Service
↓
Repository
↓
Database

## Verification

- [ ] Input validated
- [ ] Errors standardized
- [ ] Business logic isolated