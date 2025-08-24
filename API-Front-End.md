# Storyline API Integration

## Overview

This project implements a **branching storyline game** where players progress through scenarios and make choices that affect outcomes.
The system is split into:

* **Backend (Django)** → Provides API endpoints to deliver story data (scenarios, questions, choices, results).
* **Frontend (React)** → Calls these APIs using **Axios** and manages game flow with **React Query** and **React Router**.


## Libraries Used in Frontend For API Integration

* **axios** → Simplified HTTP requests to backend.
* **@tanstack/react-query** → Caching and syncing server state (avoid repeated calls).

These libraries enable smooth user experience with optimized API calls.


## Backend Endpoints

### 1. Get Story Background

**Endpoint:**
`GET /api/storyline/start`

**Query Params:**

* `year` (required)

**Response:**

```json
{
  "year": 2035,
  "scenario": "The world faces new challenges in renewable energy adoption."
}
```

### 2. Get Story Question

**Endpoint:**
`GET /api/storyline/question`

**Query Params:**

* `year` (required)

**Response:**

```json
{
  "year": 2035,
  "question": "How should the government handle renewable energy adoption?",
  "options": ["Invest in solar", "Subsidize wind", "Maintain fossil fuels"]
}
```


### 4. Submit Story Result 
This enables the user's choice/output to be send to backend for image generation

**Endpoint:**
`POST /api/storyline/result`

**Request Body:**

```json
{
  "year": 2035,
  "choice": "Subsidize wind"
}
```

## Frontend API Wrappers

All wrappers share a common Axios setup (`api.js`):

```js
import axios from "axios";

const api = axios.create({
  baseURL: "http://127.0.0.1:8000/api",
  headers: { "Content-Type": "application/json" },
});

export default api;
```

This means API calls have already been set up so there will not a be need to define base URL and structure of the JSON file every time.

### Scenario API

```js
export const getScenario = async (year) => {
  const response = await api.get("/storyline/start", { params: { year } });
  return response.data;
};
```


### Question API

```js
export const getQuestion = async (year) => {
  const response = await api.get("/storyline/question", { params: { year } });
  return response.data;
};
```


### Answer API

```js
export const submitChoice = async (year, choice) => {
  const response = await api.post("/storyline/result", { year, choice });
  return response.data;
};
```

### Image API

```js
export const getImage = async () => {
  const res = await api.get("/image");
  return res.data;
};
```

## Example Usage in CodeBase Using ReactQuery
```js
import { useQuery } from "@tanstack/react-query";
import { getScenario } from "../../api/scenarioApi";

function ScenarioScreen({ year }) {
  const { data, isLoading, error } = useQuery({
    queryKey: ["scenario", year],
    queryFn: () => getScenario(year),
  });

  if (isLoading) return <p>Loading...</p>;
  if (error) return <p>Error loading scenario</p>;

  return <h3>{data.scenario}</h3>;
}
```
In this above example, queryKey defines the parameters that the api call getScenario() expects as part of the response where queryFn define the function to call. Both of them are wrapped in ```useQuery()``` function wrapper which enables these API calls


## Example Game Flow

1. **Player starts game**

   * Frontend → `getScenario(2035)`
   * Backend → `/storyline/start?year=2035`

   Response:

   ```json
   { "year": 2035, "scenario": "The world faces new challenges..." }
   ```

2. **Player continues to question**

   * Frontend → `getQuestion(2035)`
   * Backend → `/storyline/question?year=2035`

   Response:

   ```json
   { "year": 2035, "question": "...", "options": ["Yes...", "No..."] }
   ```

3. **Player selects a choice**

   * Frontend → `submitChoice(2035, "Yes..")`
   * Backend → `/storyline/result`

   Response:

   ```json
   { "year": 2035, "choice": "Invest in solar" }
   ```

## API Call Setup Types

* **GET** → Retrieve data (scenarios, questions).
* **POST** → Send user input (choices).


## Summary

* **Backend** provides endpoints to fetch scenarios, questions, and record player choices.
* **Frontend** uses **Axios** wrappers for clean API calls and React Query for caching.
* **Game Flow:**
  `Scenario → Question → Choice → Result → Next Year`


