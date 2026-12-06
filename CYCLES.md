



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

