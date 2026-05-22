# API Documentation

This document describes the API endpoints available in the Guestlogix Flight Route Search application.

## Endpoints

### Get Shortest Route

Finds the shortest route between an origin and a destination airport.

*   **URL:** `/:origin-:dest`
*   **Method:** `GET`
*   **Path Parameters:**
    *   `origin` (Required): The 3-letter IATA code of the starting airport (e.g., `BOM`).
    *   `dest` (Required): The 3-letter IATA code of the destination airport (e.g., `YYZ`).
*   **Success Response:**
    *   **Code:** 200 OK
    *   **Content:** A JSON object containing the shortest route and the total distance.
    *   **Example:**
        ```json
        {
          "shortestRoute": [
            {
              "_id": "5a3ab6687c59c84a43f9e848",
              "airlineId": "TK",
              "origin": "BOM",
              "destination": "IST",
              "distance": 4823286
            },
            {
              "_id": "5a3ab6687c59c84a43f9e961",
              "airlineId": "TK",
              "origin": "IST",
              "destination": "KZR",
              "distance": 235408
            },
            {
              "_id": "5a3ab6687c59c84a43f9e9d7",
              "airlineId": "TK",
              "origin": "KZR",
              "destination": "YYZ",
              "distance": 235408
            }
          ],
          "shortestDistance": 5294102
        }
        ```
*   **Failure Response:**
    *   **Code:** 200 OK (Note: The current implementation returns 200 OK even for "not found")
    *   **Content:** `No Routes Found` (Plain text)
    *   **Example:**
        ```
        No Routes Found
        ```

## Notes
- Origin and destination codes should be in uppercase as they appear in the dataset.
- The system currently searches for routes with a maximum of 2 layovers (3 flight segments).
