# Rollout plan

> Module 5 · Drive adoption with a staged rollout
> The Marlow pilot, from the first test to the last site.

## The benchmark pre-flight check

> Move to integrated testing when the system misses 0 documents that should be listed as missing, on 15 real files in a row, checked by the Blockers eval. All 15 must pass: one miss fails the file, and the count starts again. So far: 3 cases, 1 real.
>
> The rollout stops the first time a draft calls Screen clear when it isn't, or says a file is ready while a blocker is open. One event is enough, even if every other file passed. It has not been triggered.

## Schedule

| Phase | Weeks | What it proves |
|---|---|---|
| Pre-production on real data | weeks 1 to 2 | It holds up on real cases. |
| Benchmark and iterate | weeks 3 to 5 | It is good enough to show the client. |
| Integrated testing | weeks 6 to 7 | It works beyond the cases it was built with. |
| UAT | weeks 8 to 9 | The super users can do the work with it. |
| Go-live at the first site | week 10 | It works with real consequences. |
| Hypercare | weeks 11 to 13 | It is stable. |
| Widen to the rest of the desk | weeks 14 to 15 | It holds up across the whole desk. |
