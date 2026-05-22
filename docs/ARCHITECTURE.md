# System Architecture

This document provides an overview of the system architecture, data models, and core logic of the Guestlogix Flight Route Search application.

## Technology Stack

- **Backend:** Node.js with Express.js framework.
- **Database:** MongoDB, managed using the Mongoose ODM.
- **Utilities:**
    - `geolib`: Used for calculating distances between airports (latitude/longitude).
    - `async-foreach`: Used for handling asynchronous iterations.
    - `hashmap`: Used for efficient data mapping (though minimally utilized in the current `app.js`).

## Data Models

The application uses two primary Mongoose models, defined in `models/model.js`:

### Airport
Represents an airport in the system.
- `name`: Full name of the airport.
- `city`: City where the airport is located.
- `country`: Country where the airport is located.
- `iata3`: 3-letter IATA code (e.g., "JFK").
- `latitude`: Decimal latitude.
- `longitude`: Decimal longitude.

### Route
Represents a direct flight route between two airports.
- `airlineId`: 2-digit or 3-digit airline code.
- `origin`: 3-letter IATA code of the origin airport.
- `destination`: 3-letter IATA code of the destination airport.
- `distance`: Calculated distance between the origin and destination (in meters).

## Core Logic: Pathfinding Algorithm

The application implements a "shortest path" search using a 3-level nested asynchronous query approach in `app.js`.

1.  **Direct Routes (Level 1):** The system first searches for all direct routes from the origin. If a route's destination matches the requested target, it's considered a candidate.
2.  **One-Stop Routes (Level 2):** For each route found in Level 1 that doesn't reach the target, the system searches for direct routes starting from *that* route's destination.
3.  **Two-Stop Routes (Level 3):** For each route found in Level 2 that doesn't reach the target, the system performs one more level of searching.

### Shortest Route Selection
Throughout this process, the system keeps track of the `shortestDistance` found so far and the corresponding `shortestRoute` (an array of Route objects). The total distance is the sum of the `distance` field for each segment in the path.

### Limitations
- The current implementation is limited to a maximum of 2 layovers (3 segments).
- The search space can become quite large, and the nested callback structure (`callback hell`) can impact maintainability and performance.
- Database connectivity is required for all lookups.
