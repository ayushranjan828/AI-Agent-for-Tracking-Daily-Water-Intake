# AI Agent for Tracking Daily Water Intake

This project is a simple AI-powered water intake tracker that helps users log their daily hydration and receive intelligent feedback about whether they should drink more water.

## Project Overview

The application combines a FastAPI backend, an AI agent, and a SQLite database to provide a lightweight hydration tracking system. A user can submit how much water they consumed, the system stores the record, and an AI model analyzes the intake and returns a short hydration suggestion.

## What This Project Does

- Logs water intake entries for each user
- Stores records in a local SQLite database
- Uses an AI agent to analyze the amount of water consumed
- Returns a simple hydration recommendation
- Exposes API endpoints for logging and viewing history

## Project Analysis

### Architecture
The project is organized into a few clear modules:

- src/agent.py: contains the AI logic for generating hydration feedback
- src/api.py: exposes REST API endpoints with FastAPI
- src/database.py: manages SQLite database operations
- src/logger.py: handles basic logging

### Strengths
- Clear separation of concerns between API, AI logic, and database handling
- Easy to extend with more features such as daily goals, reminders, and dashboards
- Lightweight setup using Python and SQLite

### Areas for Improvement
- Add input validation for water intake values
- Add authentication for user-specific tracking
- Support daily goals and progress summaries
- Add automated tests
- Improve error handling and API documentation

## Tech Stack

- Python
- FastAPI
- SQLite
- LangChain + Mistral AI
- Python-dotenv
- Uvicorn

## Project Structure

```text
src/
  agent.py
  api.py
  database.py
  logger.py
requirements.txt
README.md
```

## Installation

1. Create and activate a virtual environment

```powershell
python -m venv myenv
myenv\Scripts\activate
```

2. Install dependencies

```powershell
pip install -r requirements.txt
```

3. Set up your environment variable for the AI model

```powershell
$env:MISTRAL_API_KEY="your_api_key_here"
```

## Running the Application

Start the API server with:

```powershell
uvicorn src.api:app --reload
```

The app will be available at:

```text
http://127.0.0.1:8000
```

## API Endpoints

### POST /log_intake
Logs a new water intake record.

Request body:

```json
{
  "user_id": "user1",
  "intake_ml": 1500
}
```

### GET /history/{user_id}
Returns the intake history for a specific user.

## Example Usage

You can test the API with curl:

```powershell
curl -X POST "http://127.0.0.1:8000/log_intake" -H "Content-Type: application/json" -d "{\"user_id\":\"user1\",\"intake_ml\":1500}"
```

## Future Enhancements

Potential improvements for the project include:

- A Streamlit web dashboard
- Daily hydration goals and reminders
- User authentication and profiles
- Charts and visual analytics
- Better AI prompts and personalized recommendations

## Summary

This project is a good beginner-friendly example of combining AI, APIs, and databases in a single Python application. It demonstrates how an LLM can be used to provide meaningful feedback based on simple user input, and it has strong potential for future expansion into a full personal wellness app.
