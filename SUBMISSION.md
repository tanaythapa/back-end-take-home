# Project Submission Details

This document outlines the original submission details, including the technologies used and instructions for viewing and running the application.

## 1. Technologies Used

- **Development:** GitHub was used for version control and as the primary repository for Node.js code and data transformation.
- **Data Storage:** MongoDB (via mLab/Heroku) was utilized for storing airport and route collections.
- **Deployment:** The application was initially deployed to Heroku.
- **Testing:** Postman and web browsers were used to verify the API output.

## 2. Project Structure

- `app.js`: The main entry point containing the API routing and pathfinding logic.
- `models/model.js`: Defines the Mongoose schemas for Airports and Routes.
- `config/database.js`: Contains the MongoDB connection string.
- `data/`: Directory containing the raw CSV data files used to populate the database.

## 3. How to Run the App

The application provides a GET endpoint to find routes between an origin and destination.

### Live URL (Legacy)
The original deployment was hosted at:
`https://mighty-depths-86733.herokuapp.com/:origin-:dest`

### Example Request
To find the shortest route between Mumbai (BOM) and Toronto (YYZ):
`GET /BOM-YYZ`

### Example Output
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

## Important Notes
- **Input Format:** Origin and destination codes must be in uppercase (exactly as they appear in the dataset).
- **Search Scope:** The current implementation searches for paths with up to 2 layovers.
