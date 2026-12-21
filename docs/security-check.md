# Day 22 - Security Check

Date: 21-12-2026
Project: College FAQ Helper
Tester: Roshini BV

| Security Check | Result | Evidence |
|---|---|---|
| .env is ignored by Git | PASS | git check-ignore confirmed .env |
| .env is not tracked | PASS | git ls-files showed no .env |
| API key prefix check in tracked files | PASS | git grep "AIza" returned no matches |
| API key prefix check in commit history | PASS | git log -S"AIza" returned no matches |
| Long input (301 characters) rejected | PASS | test_long_question expects HTTP 400 |
| Script injection protection | PASS | test checks raw script tag is absent |
| GitHub Actions workflow | PASS | pytest job completed successfully |

## Notes
- No API key values were added to this report.
- The checks above are limited to the commands and tests performed.
- Existing unrelated changes in ask_gemini.py and ask_gemini_backup.py were not included.
