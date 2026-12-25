# Learning Progress Tracker

A skill only moves forward when **you demonstrate it**: explaining it, using it
in an exercise, or building it into StockTrail. Code that merely *uses* a
technology does not count.

## Stages

1. Not started
2. Learning fundamentals
3. Practising
4. Implemented in StockTrail
5. Tested
6. Deployed
7. Able to explain independently

## Learner profile

| Item | Value |
|---|---|
| Computer | Windows |
| Time available | ~15 hours per week |
| Prior experience | Some C++ learned a while ago (basic level) |
| Note-taking | Learner takes handwritten notes; mentor maintains the docs |
| Guidance level | **Beginner** (detailed, step-by-step) |

## Skills

| Skill | Stage | Evidence / notes |
|---|---|---|
| Computer and web fundamentals | 2. Learning fundamentals | Phase 0 in progress; Lessons 1 and 2 completed |
| Programming fundamentals | 2. Learning fundamentals | Exercise 1 (algorithm in plain English): completed after 4 revisions; used named values, conditions, ordering and edge cases |
| JavaScript | 1. Not started | |
| TypeScript | 1. Not started | |
| HTML/CSS | 1. Not started | |
| React | 1. Not started | |
| Next.js | 1. Not started | |
| Node.js | 1. Not started | |
| Express | 1. Not started | |
| SQL | 1. Not started | |
| MySQL | 1. Not started | |
| Prisma | 1. Not started | |
| Git | 1. Not started | |
| GitHub | 1. Not started | |
| Docker | 1. Not started | |
| AWS fundamentals | 1. Not started | |
| AWS services | 1. Not started | |
| AWS CDK | 1. Not started | |
| GitHub Actions | 1. Not started | |
| Testing | 1. Not started | |
| Security | 1. Not started | |
| Event-driven architecture | 1. Not started | |
| Observability | 1. Not started | |
| System design | 1. Not started | |

## Topics to revisit

| Topic | Why | First seen |
|---|---|---|
| Handling every case in an algorithm (edge cases) | Exercise 1 drafts missed the "shelf not found" case and fixed the requested quantity at 3 | Phase 0, Lesson 1 |
| Order of overlapping conditions | Exercise 1: "count is 0" checked after "count < 3" (fixed in revision) | Phase 0, Lesson 1 |
| Case sensitivity of names | Used N and n for the same value; matters in JavaScript | Phase 0, Lesson 1 |
| What a runtime provides | First explained a browser failure as "the file was meant for Node"; the real reason is that the browser has no file-reading tool | Phase 0, Lesson 2 |

## Exercise log

| Date | Exercise | Result |
|---|---|---|
| 2026-12-11 | P0-L1 Exercise 1: instruct the literal robot | Good structure (find → count → decide). Added "else" and "zero" cases on own initiative. Revised to handle shelf-not-found and model-not-found, fixed condition order, replaced fixed 3 with named quantity r. **Completed.** |
| 2026-12-26 | P0-L2 Exercise 1: compilers, interpreters and runtimes (spoken answers) | Correct on when each finds a mistake. First answer on runtimes was partly right; after the explanation, correctly placed the low-stock warning in the browser and the daily stock report in Node.js. **Completed.** |
