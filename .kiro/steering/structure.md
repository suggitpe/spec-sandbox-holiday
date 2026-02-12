# Project Structure

## Current State

The project currently contains only specification documents. Implementation has not yet begun.

## Planned Architecture

The application follows a modern web architecture with clear separation of concerns:

### Architecture Layers

1. **Presentation Layer** - React frontend with responsive UI components
2. **API Layer** - Express.js RESTful API with middleware
3. **Business Logic Layer** - Core services (search orchestration, deal scoring, activity mapping)
4. **Data Integration Layer** - External API adapters and caching
5. **Data Persistence Layer** - PostgreSQL and Redis

### Recommended Folder Structure

Once implementation begins, follow this structure:

```
/
├── .kiro/
│   ├── specs/
│   │   └── budget-flight-finder/
│   │       ├── requirements.md
│   │       ├── design.md
│   │       └── tasks.md
│   └── steering/
│       ├── product.md
│       ├── tech.md
│       └── structure.md
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── SearchForm/
│   │   │   ├── ResultsList/
│   │   │   ├── TripCard/
│   │   │   └── PreferencesPanel/
│   │   ├── services/
│   │   ├── hooks/
│   │   ├── utils/
│   │   └── App.tsx
│   ├── public/
│   └── package.json
├── backend/
│   ├── src/
│   │   ├── routes/
│   │   ├── services/
│   │   │   ├── SearchOrchestrator.ts
│   │   │   ├── DealScorer.ts
│   │   │   ├── ActivityMapper.ts
│   │   │   ├── BudgetAllocator.ts
│   │   │   └── CacheManager.ts
│   │   ├── adapters/
│   │   │   ├── FlightAPIAdapter.ts
│   │   │   └── AccommodationAPIAdapter.ts
│   │   ├── models/
│   │   ├── middleware/
│   │   └── server.ts
│   ├── tests/
│   └── package.json
└── README.md
```

## Key Conventions

- Co-locate tests with source files using `.test.ts` suffix
- Group related components in feature folders
- Keep services stateless and testable
- Use TypeScript interfaces for all data models
- Separate API adapters for external integrations

## Spec-Driven Development

This project follows spec-driven development methodology:

1. Requirements are documented in `requirements.md` with user stories and acceptance criteria
2. Design is detailed in `design.md` with architecture, components, and correctness properties
3. Implementation tasks are tracked in `tasks.md`
4. All correctness properties must be validated with property-based tests

Refer to `.kiro/specs/budget-flight-finder/` for the complete specification before implementing any features.
