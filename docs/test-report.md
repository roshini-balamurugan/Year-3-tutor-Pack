# Day 21 - Test Report

Date: 21-12-2026
Tester: Roshini BV

## Automated Tests

- Total tests: 19
- Passed: 19
- Failed: 0
- Deliberate failure test: 1 test failed as expected when MAX_LENGTH was changed to 400.
- After restoring MAX_LENGTH to 300: All 19 tests passed.

## Manual Tests

| Test | What we typed | Expected | Actual | Pass? |
|------|---------------|----------|--------|-------|
| R1 - Empty question | Empty input | Please type the question | Please type the question displayed | Yes |
| R2 - FAQ answer | What are the library timings? | Library timing answer | Library timing answer displayed with FAQ source | Yes |
| R3 - Unknown question | Who won the cricket match? | Unknown-question response | Please contact the office message displayed | Yes |
| R4 - AI unavailable | What are the library timings? | FAQ fallback answer | Library timing answer displayed without AI API key | Yes |

## Findings

- The long-question test correctly detected a failure when the limit was temporarily changed to 400.
- After restoring the limit to 300, all 19 automated tests passed.
- The FAQ fallback worked even when the AI API key was unavailable.
- No manual test failures were observed.

