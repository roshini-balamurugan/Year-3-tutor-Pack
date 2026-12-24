# Operations Note

## Application
College FAQ Helper

## Start the application
Run:
python app.py

## Health check
Open:
https://year-3-tutor-pack.onrender.com/health

Expected response:
{"status":"ok"}

## Logs
Logs show:
- Request mode
- FAQ source
- Question length

Actual student questions are not stored in logs.

## Testing
Run:
python -m pytest -q

## Rollback
If a deployment causes a problem, use Git revert to safely undo the problematic commit.