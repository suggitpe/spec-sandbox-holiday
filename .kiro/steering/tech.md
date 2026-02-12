# Technology Stack

## Frontend

- React (single-page application)
- UI Framework: Material-UI or Tailwind CSS
- State Management: React Context or Redux
- Local Storage for user preferences

## Backend

- Node.js with Express.js
- RESTful API architecture
- Middleware: Request validation, rate limiting, authentication

## Data Layer

- PostgreSQL (user preferences, search history)
- Redis (API response caching, session management)

## External Integrations

- Flight Data API (e.g., Skyscanner, Amadeus)
- Accommodation API (e.g., Booking.com, Airbnb)

## Testing

- Unit Tests: Jest
- Property-Based Tests: fast-check (minimum 100 iterations per property)
- E2E Tests: For critical user flows

## Common Commands

Since the project is not yet implemented, these commands will be relevant once development begins:

```bash
# Install dependencies
npm install

# Start development server (frontend)
npm run dev

# Start backend API server
npm run server

# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Run property-based tests
npm run test:pbt

# Build for production
npm run build

# Run linter
npm run lint

# Type checking (if using TypeScript)
npm run type-check
```

## Development Guidelines

- Use TypeScript for type safety
- Follow RESTful API conventions
- Implement comprehensive error handling
- Cache external API responses (flights: 1 hour, accommodation: 2 hours)
- Rate limit: 100 requests per minute per IP
- API timeout: 10 seconds for external calls
- Target load time: < 3 seconds on 3G connections
