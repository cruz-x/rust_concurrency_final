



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

* ran all tests, 18 passed, 1 was ignored 

* tested a longest-duration-first fitting policy against baseline 

changes:

- changed pop() to look through waiting jobs and select the longest fitting job instead of the shortest fitting job
- added a test to verify that a later 200 ms CPU job is selected before an older 20 ms IO job
- ran the 1000-job release comparison
- baseline took 191.481 seconds, while the longest-first solution took 191.494 seconds
- the result was a 0.01% slowdown, or 13 ms, so I reverted the change
- restored the shortest-fitting-job policy from cycle two


-- fifth cycle:

* ran all tests, 19 passed, 1 ignored *

* improved the shortest-fitting-job policy with a cpu-cost tie-breaker 

changes:

- changed pop() func to use job duration as the primary choice
- when durations are equal, lower CPU cost is now chosen to use the budget more efficiently
- added a test called equal_duration_job_prefers_lower_cpu_cost
- this test verifies that a 10-cost job is selected instead of a 35-cost job when durations match





* final 1000 job comparison *

- baseline took 198.948 seconds, the solution took 198.933 seconds
- the solution was 15 ms faster, saving time of 0.01%
- the comparison test passed; the final policy is valid