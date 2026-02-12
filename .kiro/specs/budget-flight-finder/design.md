# Design Document: Budget Flight Finder

## Overview

The Budget Flight Finder is a web application that revolutionizes travel planning by enabling users to discover destinations based on their budget rather than requiring them to choose a destination first. The system integrates with flight and accommodation APIs to provide real-time pricing data and presents users with complete trip packages (flights + accommodation) that fit within their specified budget.

The application follows a modern web architecture with a React-based frontend, a Node.js/Express backend API, and integration with third-party travel data providers. The design emphasizes user experience through intelligent filtering, deal highlighting, and persistent user preferences.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    User[User Browser]
    Frontend[React Frontend]
    Backend[Express API Server]
    FlightAPI[Flight Data API]
    AccomAPI[Accommodation API]
    Cache[Redis Cache]
    DB[(PostgreSQL Database)]
    
    User --> Frontend
    Frontend --> Backend
    Backend --> FlightAPI
    Backend --> AccomAPI
    Backend --> Cache
    Backend --> DB
    
    Cache -.->|Cache Hit| Backend
    FlightAPI -.->|Flight Data| Backend
    AccomAPI -.->|Accommodation Data| Backend
```

### Architecture Layers

1. **Presentation Layer (Frontend)**
   - React single-page application
   - Responsive UI components using Material-UI or Tailwind CSS
   - Client-side state management with React Context or Redux
   - Local storage for user preferences

2. **API Layer (Backend)**
   - RESTful API built with Express.js
   - Request validation and sanitization
   - Rate limiting and authentication middleware
   - Error handling and logging

3. **Business Logic Layer**
   - Search orchestration service
   - Deal scoring algorithm
   - Activity-destination mapping service
   - Budget allocation optimizer

4. **Data Integration Layer**
   - Flight API adapter (e.g., Skyscanner, Amadeus)
   - Accommodation API adapter (e.g., Booking.com, Airbnb)
   - Data normalization and transformation
   - Response caching strategy

5. **Data Persistence Layer**
   - PostgreSQL for user preferences and search history
   - Redis for API response caching
   - Session management

## Components and Interfaces

### Frontend Components

#### 1. SearchForm Component
**Purpose**: Capture user search criteria

**Props**:
```typescript
interface SearchFormProps {
  onSearch: (criteria: SearchCriteria) => void;
  savedPreferences: UserPreferences | null;
}

interface SearchCriteria {
  homeLocation: string;
  budget: number;
  currency: string;
  dateRange: DateRange;
  tripDuration: DurationRange;
  activities: string[];
  accommodationPrefs: AccommodationPreferences;
}
```

**Responsibilities**:
- Validate user inputs
- Load saved preferences
- Submit search criteria to backend
- Display validation errors

#### 2. ResultsList Component
**Purpose**: Display search results with filtering and sorting

**Props**:
```typescript
interface ResultsListProps {
  results: TripResult[];
  onSort: (sortBy: SortOption) => void;
  onFilter: (filters: FilterOptions) => void;
  loading: boolean;
}

interface TripResult {
  id: string;
  destination: string;
  totalCost: number;
  flight: FlightDetails;
  accommodation: AccommodationDetails;
  valueScore: number;
  isHighlighted: boolean;
  highlightReason?: string;
}
```

**Responsibilities**:
- Render trip results in card format
- Apply sorting and filtering
- Highlight exceptional deals
- Handle pagination

#### 3. TripCard Component
**Purpose**: Display individual trip details

**Props**:
```typescript
interface TripCardProps {
  trip: TripResult;
  onBook: (tripId: string) => void;
  onSave: (tripId: string) => void;
}
```

**Responsibilities**:
- Show flight and accommodation details
- Display cost breakdown
- Provide booking links
- Show deal badges

#### 4. PreferencesPanel Component
**Purpose**: Manage user preferences

**Props**:
```typescript
interface PreferencesPanelProps {
  preferences: UserPreferences;
  onSave: (prefs: UserPreferences) => void;
}

interface UserPreferences {
  homeLocation: string;
  currency: string;
  favoriteActivities: string[];
  accommodationPrefs: AccommodationPreferences;
}
```

### Backend API Endpoints

#### 1. POST /api/search
**Purpose**: Execute trip search based on criteria

**Request Body**:
```typescript
{
  homeLocation: string;
  budget: number;
  currency: string;
  dateRange: {
    start: string; // ISO date
    end: string;   // ISO date
  };
  tripDuration: {
    min: number; // days
    max: number; // days
  };
  activities?: string[];
  accommodationPrefs?: {
    type: 'hotel' | 'apartment' | 'both';
    minRating: number;
    amenities: string[];
  };
  flightOnly?: boolean;
}
```

**Response**:
```typescript
{
  results: TripResult[];
  searchId: string;
  timestamp: string;
  totalResults: number;
}
```

#### 2. GET /api/destinations/activities
**Purpose**: Retrieve available activity categories and associated destinations

**Response**:
```typescript
{
  activities: Array<{
    id: string;
    name: string;
    destinations: string[];
  }>;
}
```

#### 3. POST /api/preferences
**Purpose**: Save user preferences

**Request Body**:
```typescript
{
  userId?: string;
  preferences: UserPreferences;
}
```

#### 4. GET /api/search/history
**Purpose**: Retrieve user's search history

**Response**:
```typescript
{
  searches: Array<{
    id: string;
    criteria: SearchCriteria;
    timestamp: string;
    resultCount: number;
  }>;
}
```

### Backend Services

#### 1. SearchOrchestrator Service
**Purpose**: Coordinate flight and accommodation searches

**Interface**:
```typescript
class SearchOrchestrator {
  async searchTrips(criteria: SearchCriteria): Promise<TripResult[]>;
  private async searchFlights(criteria: FlightCriteria): Promise<Flight[]>;
  private async searchAccommodations(criteria: AccommodationCriteria): Promise<Accommodation[]>;
  private combineResults(flights: Flight[], accommodations: Accommodation[]): TripResult[];
  private filterByBudget(trips: TripResult[], budget: number): TripResult[];
}
```

**Responsibilities**:
- Execute parallel API calls to flight and accommodation providers
- Combine flight and accommodation options into trip packages
- Filter results by total budget
- Handle API failures gracefully

#### 2. DealScorer Service
**Purpose**: Calculate value scores for trips

**Interface**:
```typescript
class DealScorer {
  calculateValueScore(trip: TripResult): number;
  identifyExceptionalDeals(trips: TripResult[]): TripResult[];
  private getAveragePrice(destination: string): number;
  private calculatePriceDeviation(trip: TripResult, average: number): number;
}
```

**Algorithm**:
- Compare trip price to historical average for destination
- Factor in accommodation rating and flight convenience
- Weight by destination popularity during travel dates
- Score range: 0-100 (higher is better value)

#### 3. ActivityMapper Service
**Purpose**: Map activities to suitable destinations

**Interface**:
```typescript
class ActivityMapper {
  getDestinationsForActivities(activities: string[]): string[];
  getActivitiesForDestination(destination: string): string[];
  private activityDatabase: Map<string, string[]>;
}
```

**Data Structure**:
- Maintains mapping of activities to destinations
- Considers seasonal availability (e.g., skiing only in winter)
- Updates based on destination data

#### 4. BudgetAllocator Service
**Purpose**: Optimize budget split between flights and accommodation

**Interface**:
```typescript
class BudgetAllocator {
  allocateBudget(totalBudget: number, tripDuration: number): BudgetAllocation;
}

interface BudgetAllocation {
  flightBudget: number;
  accommodationBudget: number;
  strategy: 'balanced' | 'flight-priority' | 'accommodation-priority';
}
```

**Strategy**:
- Default: 60% flights, 40% accommodation
- Adjust based on trip duration (longer trips need more accommodation budget)
- Consider destination distance (long-haul flights need higher flight budget)

#### 5. CacheManager Service
**Purpose**: Manage API response caching

**Interface**:
```typescript
class CacheManager {
  async get<T>(key: string): Promise<T | null>;
  async set<T>(key: string, value: T, ttl: number): Promise<void>;
  async invalidate(pattern: string): Promise<void>;
}
```

**Caching Strategy**:
- Cache flight searches for 1 hour
- Cache accommodation searches for 2 hours
- Cache activity-destination mappings for 24 hours
- Use search criteria hash as cache key

## Data Models

### User Preferences Model
```typescript
interface UserPreferences {
  id: string;
  userId?: string; // null for anonymous users
  homeLocation: {
    city: string;
    airport: string;
    coordinates: {
      lat: number;
      lng: number;
    };
  };
  currency: string;
  favoriteActivities: string[];
  accommodationPrefs: {
    type: 'hotel' | 'apartment' | 'both';
    minRating: number;
    amenities: string[];
  };
  createdAt: Date;
  updatedAt: Date;
}
```

### Trip Result Model
```typescript
interface TripResult {
  id: string;
  destination: {
    city: string;
    country: string;
    airport: string;
  };
  totalCost: {
    amount: number;
    currency: string;
    breakdown: {
      flight: number;
      accommodation: number;
      taxes: number;
    };
  };
  flight: {
    outbound: FlightLeg;
    return: FlightLeg;
    airline: string;
    bookingUrl: string;
  };
  accommodation: {
    name: string;
    type: 'hotel' | 'apartment';
    rating: number;
    reviewScore: number;
    reviewCount: number;
    amenities: string[];
    nightlyRate: number;
    totalCost: number;
    bookingUrl: string;
    images: string[];
  };
  dates: {
    departure: Date;
    return: Date;
    nights: number;
  };
  valueScore: number;
  isHighlighted: boolean;
  highlightReason?: string;
  activities: string[];
}

interface FlightLeg {
  departure: {
    airport: string;
    time: Date;
  };
  arrival: {
    airport: string;
    time: Date;
  };
  duration: number; // minutes
  stops: number;
  layovers?: Array<{
    airport: string;
    duration: number;
  }>;
}
```

### Search History Model
```typescript
interface SearchHistory {
  id: string;
  userId?: string;
  criteria: SearchCriteria;
  resultCount: number;
  timestamp: Date;
  savedName?: string; // for saved searches
}
```

### Activity-Destination Mapping Model
```typescript
interface ActivityDestination {
  activity: string;
  destinations: Array<{
    city: string;
    country: string;
    seasonality: {
      bestMonths: number[]; // 1-12
      availableMonths: number[];
    };
    popularity: number; // 0-100
  }>;
}
```


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property 1: Location Validation
*For any* user input string, the location validation function should return true only for strings that match known cities or airport codes in the location database.
**Validates: Requirements 1.2**

### Property 2: Location Persistence Round-Trip
*For any* valid location, storing it as the home location and then retrieving it should return an equivalent location value.
**Validates: Requirements 1.3**

### Property 3: Location Update Persistence
*For any* valid location, updating the home location should persist the new value and make it retrievable in subsequent requests.
**Validates: Requirements 1.4**

### Property 4: Invalid Location Error Handling
*For any* invalid location input, the system should return an error response and not store the invalid value.
**Validates: Requirements 1.5**

### Property 5: Budget Filtering
*For any* budget amount and search results, all returned trips should have a total cost less than or equal to the specified budget.
**Validates: Requirements 2.1**

### Property 6: Currency Acceptance
*For any* valid ISO 4217 currency code, the system should accept it as a valid currency input.
**Validates: Requirements 2.2**

### Property 7: Price Sorting
*For any* set of trip results, when sorted by price, each result should have a total cost greater than or equal to the previous result.
**Validates: Requirements 2.3**

### Property 8: Cost Breakdown Consistency
*For any* trip result, the sum of flight cost, accommodation cost, and taxes should equal the total cost.
**Validates: Requirements 2.4, 4.6**

### Property 9: Flight-Only Mode Filtering
*For any* search with flight-only mode enabled, all returned results should have null or undefined accommodation data.
**Validates: Requirements 2.6**

### Property 10: Activity Filtering
*For any* selected activity and search results, all returned destinations should be associated with that activity in the activity-destination mapping.
**Validates: Requirements 3.2**

### Property 11: Combined Budget and Activity Filtering
*For any* search with both budget and activity filters, all results should satisfy both the budget constraint AND the activity constraint.
**Validates: Requirements 3.3**

### Property 12: Multiple Activity Union
*For any* set of selected activities, all returned destinations should be associated with at least one of the selected activities.
**Validates: Requirements 3.5**

### Property 13: Trip Display Completeness
*For any* trip result, the rendered output should contain destination name, total price, flight details (departure/return dates, airline, duration), and accommodation details (name, type, rating, nightly rate).
**Validates: Requirements 4.1, 4.2, 4.3**

### Property 14: Flight Classification
*For any* flight, it should be classified as direct if stops equals 0, otherwise as having layovers.
**Validates: Requirements 4.4**

### Property 15: Layover Details Display
*For any* flight with stops greater than 0, the rendered output should include the number of layovers and duration of each layover.
**Validates: Requirements 4.5**

### Property 16: Booking Links Presence
*For any* trip result, the rendered output should contain valid URLs for both flight booking and accommodation booking.
**Validates: Requirements 4.7**

### Property 17: Date Range Acceptance
*For any* valid date range (start date before end date, both in the future), the system should accept it as valid search criteria.
**Validates: Requirements 5.1**

### Property 18: Duration Range Acceptance
*For any* valid duration range (min less than or equal to max, both positive integers), the system should accept it as valid search criteria.
**Validates: Requirements 5.2**

### Property 19: Date Range Coverage
*For any* search with a specified date range, the returned results should include trips with departure dates spanning the entire range (if available).
**Validates: Requirements 5.3**

### Property 20: Result Date Specificity
*For any* trip result, it should include specific departure and return dates (not ranges).
**Validates: Requirements 5.4**

### Property 21: Value Score Calculation
*For any* trip result, the value score should be a number between 0 and 100 inclusive.
**Validates: Requirements 6.1**

### Property 22: Deal Highlighting Logic
*For any* trip with a value score above 75, it should be marked as highlighted (isHighlighted = true).
**Validates: Requirements 6.2**

### Property 23: Best Deals Sorting
*For any* set of trip results sorted by "Best Deals", each result should have a value score less than or equal to the previous result.
**Validates: Requirements 6.3**

### Property 24: Below-Average Badge
*For any* trip that costs less than 80% of the average price for its destination, it should display a below-average price badge.
**Validates: Requirements 6.4**

### Property 25: Highlight Explanation Presence
*For any* trip where isHighlighted is true, the highlightReason field should be a non-empty string.
**Validates: Requirements 6.5**

### Property 26: Search History Bounded Size
*For any* sequence of searches, the search history should never exceed 10 entries, with the oldest entry removed when an 11th search is added.
**Validates: Requirements 7.1**

### Property 27: Search History Display Completeness
*For any* search history entry, the displayed information should include the search criteria and timestamp.
**Validates: Requirements 7.2**

### Property 28: Search Re-run Consistency
*For any* search in history, re-running it should use the exact same search criteria as the original search.
**Validates: Requirements 7.3**

### Property 29: Saved Search Round-Trip
*For any* search criteria saved with a custom name, retrieving the saved search by that name should return equivalent criteria.
**Validates: Requirements 7.4**

### Property 30: Saved Search Retrieval Completeness
*For any* set of saved searches, retrieving all saved searches should return all previously saved entries.
**Validates: Requirements 7.5**

### Property 31: Responsive Rendering
*For any* viewport width between 320px and 2560px, the application should render without horizontal scrolling or layout overflow.
**Validates: Requirements 8.1**

### Property 32: Touch Target Sizing
*For any* interactive element on mobile viewports (width < 768px), the touch target should be at least 44x44 pixels.
**Validates: Requirements 8.2**

### Property 33: Load Time Performance
*For any* page load on a simulated 3G connection, the time to interactive should be less than 3 seconds.
**Validates: Requirements 8.5**

### Property 34: Cache Expiration
*For any* cached data with a timestamp older than 24 hours, the system should fetch fresh data from the API rather than using the cache.
**Validates: Requirements 9.3**

### Property 35: Result Timestamp Presence
*For any* search result, the response should include a timestamp indicating when the pricing data was last updated.
**Validates: Requirements 9.4**

### Property 36: Price Refresh Before Booking
*For any* trip selected for booking, the system should fetch the current price and display it if it differs from the search result price.
**Validates: Requirements 9.5**

### Property 37: API Error Handling
*For any* API request that fails (timeout, 500 error, network error), the system should return a user-friendly error message and not crash.
**Validates: Requirements 9.6**

### Property 38: Accommodation Type Acceptance
*For any* accommodation type value in the set {'hotel', 'apartment', 'both'}, the system should accept it as valid.
**Validates: Requirements 10.1**

### Property 39: Rating Range Acceptance
*For any* rating value between 0 and 5 (inclusive), the system should accept it as a valid minimum rating.
**Validates: Requirements 10.2**

### Property 40: Accommodation Preference Filtering
*For any* search with accommodation preferences (type, rating, amenities), all returned accommodations should match those preferences.
**Validates: Requirements 10.4**

### Property 41: Accommodation Preference Persistence
*For any* accommodation preferences, saving them and then retrieving them should return equivalent preference values.
**Validates: Requirements 10.6**

### Property 42: User Preferences Storage
*For any* user preferences object, storing it should result in the preferences being retrievable from local storage or user account.
**Validates: Requirements 11.1**

### Property 43: Preferences Auto-Load Round-Trip
*For any* stored preferences, closing and reopening the application should automatically load those preferences.
**Validates: Requirements 11.2**

### Property 44: Preferences Clearing
*For any* stored preferences, calling the clear preferences function should result in no preferences being retrievable (or default preferences being loaded).
**Validates: Requirements 11.3**

### Property 45: Preferences Session Persistence
*For any* stored preferences, they should remain available across multiple browser sessions until explicitly cleared.
**Validates: Requirements 11.5**


## Error Handling

### Frontend Error Handling

#### 1. Input Validation Errors
- Display inline validation messages for invalid inputs
- Prevent form submission until all validations pass
- Provide helpful suggestions for correcting errors (e.g., "Did you mean 'Birmingham, UK'?")

#### 2. API Request Errors
- Show user-friendly error messages for network failures
- Implement retry logic with exponential backoff for transient failures
- Display specific error messages for different failure types:
  - Network timeout: "Request timed out. Please check your connection and try again."
  - Server error: "We're experiencing technical difficulties. Please try again in a few moments."
  - No results: "No trips found within your budget. Try increasing your budget or adjusting your filters."

#### 3. Loading States
- Display loading indicators during API requests
- Show skeleton screens for result cards while loading
- Implement timeout handling (30 seconds max) with user notification

#### 4. Graceful Degradation
- If flight API fails but accommodation API succeeds, show accommodation-only results with notice
- If both APIs fail, show cached results (if available) with staleness warning
- Maintain core functionality even when optional features fail

### Backend Error Handling

#### 1. API Integration Errors
- Wrap all external API calls in try-catch blocks
- Log detailed error information for debugging
- Return standardized error responses to frontend
- Implement circuit breaker pattern to prevent cascading failures

#### 2. Data Validation Errors
- Validate all incoming request data against schemas
- Return 400 Bad Request with detailed validation errors
- Sanitize inputs to prevent injection attacks

#### 3. Rate Limiting
- Implement rate limiting per IP address (100 requests per minute)
- Return 429 Too Many Requests with Retry-After header
- Use Redis for distributed rate limiting

#### 4. Database Errors
- Handle connection failures with retry logic
- Implement connection pooling to prevent exhaustion
- Log database errors for monitoring
- Return 503 Service Unavailable for database outages

#### 5. Timeout Handling
- Set timeouts for all external API calls (10 seconds for flights, 10 seconds for accommodation)
- Cancel in-flight requests when client disconnects
- Return partial results if one API times out but the other succeeds

### Error Response Format

All API errors follow a consistent format:

```typescript
interface ErrorResponse {
  error: {
    code: string;           // Machine-readable error code
    message: string;        // Human-readable error message
    details?: any;          // Additional error context
    timestamp: string;      // ISO timestamp
    requestId: string;      // For support/debugging
  };
}
```

### Error Codes

- `INVALID_LOCATION`: Location not found in database
- `INVALID_BUDGET`: Budget amount is invalid or negative
- `INVALID_CURRENCY`: Currency code not supported
- `INVALID_DATE_RANGE`: Date range is invalid or in the past
- `API_TIMEOUT`: External API request timed out
- `API_ERROR`: External API returned an error
- `NO_RESULTS`: No trips found matching criteria
- `RATE_LIMIT_EXCEEDED`: Too many requests
- `SERVER_ERROR`: Internal server error

## Testing Strategy

### Overview

The testing strategy employs a dual approach combining unit tests for specific examples and edge cases with property-based tests for universal correctness properties. This ensures both concrete bug detection and general correctness verification.

### Property-Based Testing

Property-based testing will be implemented using **fast-check** for JavaScript/TypeScript. Each correctness property from the design will be implemented as a property-based test.

#### Configuration
- Minimum 100 iterations per property test
- Each test tagged with: `Feature: budget-flight-finder, Property {number}: {property_text}`
- Tests run in CI/CD pipeline on every commit

#### Property Test Examples

**Property 5: Budget Filtering**
```typescript
// Feature: budget-flight-finder, Property 5: Budget Filtering
it('should return only trips within budget', () => {
  fc.assert(
    fc.property(
      fc.integer({ min: 100, max: 10000 }), // budget
      fc.array(generateTripResult()),        // trip results
      (budget, trips) => {
        const filtered = filterByBudget(trips, budget);
        return filtered.every(trip => trip.totalCost.amount <= budget);
      }
    ),
    { numRuns: 100 }
  );
});
```

**Property 8: Cost Breakdown Consistency**
```typescript
// Feature: budget-flight-finder, Property 8: Cost Breakdown Consistency
it('should have cost breakdown sum equal to total cost', () => {
  fc.assert(
    fc.property(
      generateTripResult(),
      (trip) => {
        const sum = trip.totalCost.breakdown.flight +
                   trip.totalCost.breakdown.accommodation +
                   trip.totalCost.breakdown.taxes;
        return Math.abs(sum - trip.totalCost.amount) < 0.01; // floating point tolerance
      }
    ),
    { numRuns: 100 }
  );
});
```

**Property 29: Saved Search Round-Trip**
```typescript
// Feature: budget-flight-finder, Property 29: Saved Search Round-Trip
it('should retrieve saved search criteria unchanged', () => {
  fc.assert(
    fc.property(
      generateSearchCriteria(),
      fc.string({ minLength: 1, maxLength: 50 }), // search name
      async (criteria, name) => {
        await saveSearch(name, criteria);
        const retrieved = await getSavedSearch(name);
        return deepEqual(criteria, retrieved);
      }
    ),
    { numRuns: 100 }
  );
});
```

### Unit Testing

Unit tests focus on specific examples, edge cases, and integration points. Tests will be written using **Jest** for JavaScript/TypeScript.

#### Frontend Unit Tests
- Component rendering with various props
- User interaction handling (clicks, form submissions)
- State management logic
- Local storage operations
- Responsive layout breakpoints

#### Backend Unit Tests
- API endpoint request/response handling
- Input validation logic
- Error handling scenarios
- Database query operations
- Cache operations

#### Example Unit Tests

**Location Validation Edge Cases**
```typescript
describe('Location Validation', () => {
  it('should accept valid city names', () => {
    expect(validateLocation('Birmingham, UK')).toBe(true);
    expect(validateLocation('New York, USA')).toBe(true);
  });

  it('should accept valid airport codes', () => {
    expect(validateLocation('BHX')).toBe(true);
    expect(validateLocation('JFK')).toBe(true);
  });

  it('should reject empty strings', () => {
    expect(validateLocation('')).toBe(false);
  });

  it('should reject unknown locations', () => {
    expect(validateLocation('Fakecity, Nowhere')).toBe(false);
  });
});
```

**No Results Edge Case**
```typescript
describe('Search Results', () => {
  it('should display no results message when budget too low', async () => {
    const criteria = { budget: 10, homeLocation: 'BHX', currency: 'GBP' };
    const results = await searchTrips(criteria);
    
    expect(results.trips).toHaveLength(0);
    expect(results.message).toContain('No trips found');
    expect(results.suggestion).toContain('increase your budget');
  });
});
```

**Default Date Range**
```typescript
describe('Date Range Defaults', () => {
  it('should default to 6 months when no date range specified', () => {
    const criteria = { budget: 1000, homeLocation: 'BHX' };
    const searchParams = buildSearchParams(criteria);
    
    const expectedEnd = new Date();
    expectedEnd.setMonth(expectedEnd.getMonth() + 6);
    
    expect(searchParams.dateRange.start).toBeInstanceOf(Date);
    expect(searchParams.dateRange.end.getMonth()).toBe(expectedEnd.getMonth());
  });
});
```

### Integration Testing

Integration tests verify that components work together correctly.

#### API Integration Tests
- Test full request/response cycle for search endpoint
- Verify API adapter integration with mock external APIs
- Test database operations with test database
- Verify caching behavior with Redis

#### End-to-End Tests
- User completes full search flow (set location → search → view results)
- User saves and retrieves search history
- User updates preferences and they persist
- Mobile responsive behavior

### Test Coverage Goals

- Unit test coverage: Minimum 80% for business logic
- Property test coverage: 100% of correctness properties implemented
- Integration test coverage: All API endpoints and critical user flows
- E2E test coverage: All primary user journeys

### Continuous Integration

- All tests run on every pull request
- Property tests run with 100 iterations in CI
- Failed tests block merging
- Coverage reports generated and tracked over time
- Performance benchmarks for critical operations

### Test Data Generation

For property-based tests, custom generators will be created:

```typescript
// Generate valid trip results
function generateTripResult(): fc.Arbitrary<TripResult> {
  return fc.record({
    id: fc.uuid(),
    destination: generateDestination(),
    totalCost: generateCost(),
    flight: generateFlight(),
    accommodation: generateAccommodation(),
    dates: generateDates(),
    valueScore: fc.integer({ min: 0, max: 100 }),
    isHighlighted: fc.boolean(),
    activities: fc.array(fc.string(), { maxLength: 5 })
  });
}

// Generate valid search criteria
function generateSearchCriteria(): fc.Arbitrary<SearchCriteria> {
  return fc.record({
    homeLocation: fc.constantFrom('BHX', 'LHR', 'MAN', 'JFK', 'LAX'),
    budget: fc.integer({ min: 100, max: 10000 }),
    currency: fc.constantFrom('GBP', 'USD', 'EUR'),
    dateRange: generateDateRange(),
    tripDuration: generateDurationRange(),
    activities: fc.array(fc.constantFrom('skiing', 'beach', 'culture'), { maxLength: 3 }),
    accommodationPrefs: generateAccommodationPrefs()
  });
}
```

### Manual Testing

While automated testing covers most scenarios, manual testing is required for:
- Visual design and aesthetics
- User experience and flow
- Accessibility with screen readers
- Cross-browser compatibility
- Mobile device testing on real devices

