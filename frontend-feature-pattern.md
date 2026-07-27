---
name: frontend-feature-pattern
description: Implement frontend features following scalable architecture and component patterns. Use when creating pages, routes, components, or frontend features.
---

# Frontend Feature Pattern

Maintain a clean separation between presentation, business logic, and data access.

## Architecture
Page
↓
Feature Components
↓
Shared Components
↓
Hooks / State
↓
API Service

## Requirements

- [ ] Business logic stays outside UI components.
- [ ] API calls use the existing service layer.
- [ ] Components remain focused on presentation.
- [ ] Shared logic is extracted into reusable hooks or utilities.

## UI States

Every feature should handle:

- [ ] Loading
- [ ] Empty
- [ ] Error
- [ ] Success
- [ ] Retry

## Verification

- [ ] Component hierarchy is clean.
- [ ] No duplicated logic.
- [ ] Error handling implemented.