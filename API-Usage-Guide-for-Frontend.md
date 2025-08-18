**This guide provides frontend developers with all necessary information to test the backend API endpoints during development.**

# ✅ Available API Endpoints 

## 1. GET /api/storyline/start?year=YYYY 

**Purpose:** 
Returns the full story content for the given year, including background, question, and both branching options. 
 
**Parameters:** 
* year (required): Year of the narrative (e.g., 2035)

**Sample Response:** 
 
{   
   "year": 2035,   
   "background": "In 2035, society is shaken by a breakthrough memory-erasure technique that promises to eliminate traumatic memories within minutes.",   
   "question": "Should individuals be allowed to erase painful memories?",   
   "options": {   
     "yes": "You choose to erase your darkest memories, but find your identity becoming fractured as pieces of your past disappear.",   
     "no": "You keep your painful memories, growing stronger through them, but continue to struggle with emotional weight."   
   }   
}   


⸻

## 2. GET /api/storyline/question?year=YYYY 
 
**Purpose:**   
Fetches only the binary Yes/No question for the specified year.   
   
**Parameters:**   
* year (required): Year of the question   
   
**Sample Response:**   

{   
  "year": 2035,   
  "question": "Should individuals be allowed to erase painful memories?"   
}   


⸻

## 3. GET /api/storyline/choice?year=YYYY&choice=yes|no
   
**Purpose:**   
Returns the story outcome based on the user’s choice for a given year.   
   
**Parameters:**   
* year (required): Year of the story   
* choice (required): yes or no   
   
**Sample Response:**   
   
{   
  "year": 2035,   
  "choice": "yes",   
  "result": "You choose to erase your darkest memories, but find your identity becoming fractured as pieces of your past disappear.",   
  "next_year": 2036   
}   


⸻

# 🧪 curl Testing Examples

Paste these into a separate terminal to simulate frontend fetch behavior:

**Full story content for 2035**   
curl "http://127.0.0.1:8000/api/storyline/start?year=2035"   
   
**Get question only**   
curl "http://127.0.0.1:8000/api/storyline/question?year=2035"   
   
**Get story result based on choice**   
curl "http://127.0.0.1:8000/api/storyline/choice?year=2035&choice=yes"   


⸻

# ⚠️ CORS is Enabled

You can directly fetch() these endpoints from the frontend (React) without running into CORS errors.

**Example:**   

fetch("http://127.0.0.1:8000/api/storyline/start?year=2035")   
  .then(res => res.json())   
  .then(data => console.log(data));   


⸻

# 🔁 Make Sure the Backend Server is Running

Before testing any API endpoint, ensure that the Django development server is running in a separate terminal:   

`python manage.py runserver`   

Once running, the backend will be accessible at:   

`http://127.0.0.1:8000/`   

You must keep this terminal open during frontend fetch or curl testing.   
