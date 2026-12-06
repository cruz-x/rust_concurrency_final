



-- first cycle:

* ran all tests, 17 passed, 1 was ignored *

- updated the cpu and worker peaks; peaks should be reflecting the maximum number of resources simultaneously reserved, not the values observed only when workers begin
- reserved cpu budget and worker slots at dispatch time; since these are unavailable during job/until job finishes, they should be reserved immediately
- removed the cpu reservation from on_start; the budget was being charged at the start, so having it reserved at dispatch would be counting it twice. 
- changed shutdown to require arrivals to close, empty waiting queue, and all jobs to be finished; previous checks could stop the manager during a quet gap before future jobs arrived.


