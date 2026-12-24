# College FAQ Helper

College students can ask questions and get answers from an approved college FAQ.
The app displays the FAQ section used and responds with
"I do not know. Please contact the office." when it cannot find an answer.

## Live Demo

https://year-3-tutor-pack.onrender.com

Note: The free server may sleep when unused. The first visit can take about a minute.

## How It Works

Browser -> Flask server -> FAQ section matching -> AI generates a short answer.

If the AI service is unavailable, the app displays the matching FAQ text.

## Features

- Answers questions using approved college FAQ content
- Displays the source FAQ heading
- Provides a safe response for unknown questions
- Shows FAQ text when AI is unavailable
- Includes input limits and an AI call limit
- Provides a JSON API at /api/ask
- Includes a health check at /health
- Runs automated tests using GitHub Actions

## Technologies Used

- Python
- Flask
- Gemini API
- HTML and CSS
- pytest
- GitHub Actions
- Render

## Run Locally

    python -m venv .venv
    .venv\Scripts\activate
    pip install -r requirements.txt
    python app.py

Open http://127.0.0.1:5000

To enable AI answers, create a .env file using .env.example
and add your own Gemini API key.

## Run Tests

    python -m pytest -q

## Project Development

This project was developed as part of a guided AI-DLC learning project.
AI assistance and project decisions are documented in docs/ai-use.md.

## My Contribution

- Worked on the College FAQ Helper using Python and Flask.
- Added and tested college FAQ sections and question-matching functionality.
- Integrated Gemini AI responses with a fallback when AI is unavailable.
- Tested the application using pytest, with 21 tests passing.
- Verified the API, health check, security checks and live deployment.

## Limitations

- Word matching may select the wrong section for unusual questions.
- AI-generated answers may contain errors, so important information must be verified.
- The AI call limit is shared by all visitors.