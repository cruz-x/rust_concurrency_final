



-- first cycle:

* ran all tests, 17 passed, 1 was ignored 

changes: 

- updated the cpu and worker peaks because they should be reflecting the maximum number of resources simultaneously reserved, not the values observed only when workers begin
- i reserved cpu budget and worker slots at dispatch time since these are unavailable during job/until job finishes, so they should be reserved immediately
- i removed the cpu reservation from on_start. the budget was being charged at the start, so having it reserved at dispatch would be counting it twice. 
- i changed the shutdown to require arrivals to close, empty waiting queue, and all jobs to be finished; previous checks could stop the manager during a quet gap before future jobs arrived.



-- second cycle:

* ran all tests, 18 passed, 1 was ignored 

* ran baseline, it took 196.608 seconds and after the solution, it took 196.603 seconds, so the improvement was, a BIG 0.00% 

changes: 

- i changed the pop() func to look through the waiting jobs and choose the shortest one that currently fits, instead of blocking behind the first job
- i added a test called fitting_job_bypasses_blocked_head to verify that a fitting 10-cost job is selected before a blocked 35-cost job



-- third cycle:

*ran all tests, 18 passed, 1 ignored

i tested a few attempts to improve worker and dispatch speed, but none were worth enough to keep

changes:

- i replaced the blockign worker to receive with try_recv and yield_now, then tested it
- the worker benchmark became slower, from 40ish (40.310) seconds to 47.34 in the solution. a 17.44% slowdown. 
- i replaced the yield_now with a 1ms sleep and tested it again
- that version was also slower.  39.064 -> 44.565 ; 14.08% slowdown
- i tested cost-first dispatch and shortest-duration tie-breaking
- that version was effectively unchanged: baseline 197.743 seconds, solution 197.751 seconds
- reverted both experiments because they did not improve the program, and kept the fitting-first policy from cycle two


-- fourth cycle:

