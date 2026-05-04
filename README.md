# sales.domain
Sales.Domain contains the core domain model for the Sales application. It defines entities, value objects, domain events, and domain-level invariants and logic. This project is intentionally free of infrastructure concerns so it can be reused and tested in isolation.

## Purpose

- Define the domain entities (for example `Product`, `Order`, `CartItem`) and their behavior
- Contain domain services, value objects, and domain events
- Keep business rules and invariants centralized and implementation-agnostic

## Prerequisites

- .NET 10 SDK

## Dependencies

- None on other solution projects — `Sales.Domain` should be framework-agnostic and contain only POCOs and domain logic. Higher-level projects (for example `Sales.Api`, `Sales.Services`, `Sales.Data`) depend on this project.

## Project responsibilities

- No I/O or framework-dependent code (persistence, web, UI, or external APIs belong to other projects)
- Provide clean interfaces and POCOs consumed by `Sales.Services`, `Sales.Api`, and `Sales.Data`
- Include validation and business rule enforcement at the domain boundary

## Testing

- Unit tests should target domain behavior and invariants. Prefer small, fast tests that exercise rules without external dependencies.
- Use test projects that reference `Sales.Domain` directly.

## Typical changes

- Add or evolve entities when business requirements change
- Add domain services when logic spans multiple entities
- Introduce domain events for decoupled integration between layers

## Contributing

- Keep domain logic explicit and free from side effects
- Favor expressive, intention-revealing names for entities and methods
- Add unit tests for new business rules and edge cases

## License

Refer to the repository root for license information.
