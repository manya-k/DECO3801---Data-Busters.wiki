**This guide provides frontend developers with all necessary information to test the backend API endpoints during development.**

# ✅ Available API Endpoints 

## 1. GET /api/storyline/start?year=YYYY 

**Purpose:** 
Returns the full story background for the given year. 
 
**Parameters:** 
* year (required): Year of the narrative (e.g., 2037)

**Sample Response:** 
 
{   
  "year": 2037,   
  "background": "MemoryCloud™, a global memory storage platform, launches permanent consciousness backup in exchange for behavioral data."   
}     


⸻

## 2. GET /api/storyline/question?year=YYYY 
 
**Purpose:**   
Fetches only the binary Yes/No question for the specified year.   
   
**Parameters:**   
* year (required): Year of the question   
   
**Sample Response:**   

{   
  "year": 2037,   
  "question": "Would you upload your memories to the cloud in exchange for convenience?"   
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
  "year": 2037,   
  "choice": "yes",   
  "result": "You opt in to the service, gaining instant memory access, but also exposing your thoughts to corporate analytics.",   
  "next_year": 2038   
}     


⸻
# 🔗 Web Test Examples

- [http://127.0.0.1:8000/api/storyline/start?year=2035](http://127.0.0.1:8000/api/storyline/start?year=2035)
- [http://127.0.0.1:8000/api/storyline/question?year=2035](http://127.0.0.1:8000/api/storyline/question?year=2035)
- [http://127.0.0.1:8000/api/storyline/choice?year=2035&choice=no](http://127.0.0.1:8000/api/storyline/choice?year=2035&choice=no)   
   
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
