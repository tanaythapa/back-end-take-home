# Guestlogix Flight Route Search

This project is a backend API that allows users to find the shortest flight route between two airports based on a dataset of airlines, airports, and routes.

## Features

- **Shortest Path Search:** Calculates the shortest route between two IATA airport codes.
- **Multi-segment Routes:** Supports direct, 1-stop, and 2-stop flight paths.
- **Distance Calculation:** Uses geographical coordinates to determine the shortest total travel distance.
- **RESTful API:** Provides a simple GET endpoint for route queries.

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (Recommended version: 8.6.0 as per `package.json`)
- [MongoDB](https://www.mongodb.com/) (Local or remote instance)

### Installation

1.  Clone the repository.
2.  Install dependencies:
    ```bash
    npm install
    ```
3.  Configure your MongoDB connection in `config/database.js`.

### Running the Application

Start the server:
```bash
npm start
```
The server will start on port `3001` (or the port specified by the `PORT` environment variable).

## Usage

Make a GET request to the following endpoint:
```
GET /:origin-:dest
```
Example:
```
http://localhost:3001/BOM-YYZ
```

## Documentation

For more detailed information, please refer to the following documents in the `docs/` directory:

- [API Specification](docs/API.md) - Detailed endpoint and response information.
- [System Architecture](docs/ARCHITECTURE.md) - Overview of technology stack and pathfinding logic.
- [Original Submission](SUBMISSION.md) - Details on the initial project deployment and technologies used.

## Data Source

The application utilizes CSV datasets located in the `data/` directory:
- `airports.csv`: Contains airport names, locations, and IATA codes.
- `airlines.csv`: Contains airline names and codes.
- `routes.csv`: Contains available flight routes between airports.
