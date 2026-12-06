# Step 0: Perplexity

Took a while to start working on this. It wasn't really very complicated, and i'm very familiar with github, but for some reason it felt a little daunting. Maybe because it was a final. But after getting the overwhelming feeling off, it was sort of a breeze. I knew it was gonna take a lot of trial and error, and as someone who likes problem solving, I knew it was going to be some sort of fun.

# Step 1: Comprehension

There are 1,000 jobs, and each one has a duration, an arrival time, and a cost.
Io jobs cost 10 units and cpu jobs cost 35. The program has 8 workers and 100
budget units.

A job can only be dispatched if there is a worker available and enough budget
for its cost. Jobs arrive over time, and the policy chooses which waiting job
to send next. The goal is to finish the jobs faster than the baseline.

I was allowed to change `src/solution.rs` and add my own tests in
`src/tests.rs`. I had to leave the baseline and the client's tests alone, and
the number of workers and budget had to stay the same.

I used ai to explain some parts I was unsure about, like what certain
structures and functions were doing and how to read the tests. Also used it to work out some logic on some scheduling logic.

# Step 2: Engagement

At first I thought about keeping jobs in arrival order, but that might leave
budget unused if the first job does not fit. I wanted to try picking a job
that fits instead, and maybe pick shorter jobs first so they finish sooner. I
could also try cheaper jobs first, but I needed to test if that actually made
the whole run faster.

-- first cycle:

- ran all tests, 17 passed, 1 was ignored

changes:

- updated the cpu and worker peaks because they should reflect the maximum
  number of resources reserved at once, not only the values when workers begin
- reserved cpu budget and worker slots at dispatch time, since they are
  unavailable from dispatch until the job finishes
- removed the cpu reservation from `on_start` because the budget would be
  counted twice if it was reserved at dispatch and again when the job started
- changed shutdown to wait for arrivals to close, the waiting queue to be
  empty, and all jobs to finish; before, the manager could stop during a quiet
  gap before more jobs arrived

-- second cycle:

- ran all tests, 18 passed, 1 was ignored
- ran baseline: it took 196.608 seconds and the solution took 196.603 seconds,
  so the improvement was basically 0.00%

changes:

- changed `pop()` to look through waiting jobs and choose the shortest one
  that fits instead of blocking behind the first job
- added `fitting_job_bypasses_blocked_head` to check that a fitting 10 cost
  job is selected before a blocked 35 cost job

-- third cycle:

- ran all tests, 18 passed, 1 was ignored
- tried a few changes to worker receiving and dispatch, but none were worth
  keeping
- replaced the blocking worker receive with `try_recv` and `yield_now`; it
  made the benchmark slower, from 40.310 seconds for baseline to 47.340 seconds
  for the solution, a 17.44% slowdown
- replaced `yield_now` with a 1 ms sleep and tested again; that was also
  slower, from 39.064 seconds to 44.565 seconds, a 14.08% slowdown
- tested cost first dispatch and shortest duration tie breaking; that was
  basically unchanged, with baseline at 197.743 seconds and solution at
  197.751 seconds
- reverted the experiments because they did not improve things, and kept the
  fitting first policy from cycle two

-- fourth cycle:

- ran all tests, 18 passed, 1 was ignored
- tested a longest duration first fitting policy against baseline

changes:

- changed `pop()` to select the longest fitting job instead of the shortest
- added a test to check that a later 200 ms cpu job is selected before an
  older 20 ms io job
- ran the 1,000 job release comparison
- baseline took 191.481 seconds and the longest first solution took 191.494
  seconds
- it was a 0.01% slowdown, or 13 ms, so I reverted the change and went back
  to the shortest fitting policy

-- fifth cycle:

- ran all tests, 19 passed, 1 was ignored
- improved the shortest fitting policy with a cpu cost tie breaker

changes:

- changed `pop()` to use job duration as the main choice
- when durations are equal, it chooses the job with lower cpu cost
- added `equal_duration_job_prefers_lower_cpu_cost`
- this checks that a 10 cost job is selected before a 35 cost job when their
  durations match

- final 1,000 job comparison:
- baseline took 198.948 seconds and the solution took 198.933 seconds
- the solution was 15 ms faster, or about 0.01%
- the comparison test passed

# Step 3: Discourse

I looked at Bruno's approach and compared it with mine. I used shortest
fitting first, with lower cpu cost as a tie breaker. Bruno used a mix of
longest first, fifo, and cheapest first. From what he wrote, his cheapest
first choice was only used when one worker slot was open and the other choices
did not find a job.

Bruno said his final method was about 3.13% faster than baseline across four
runs. My final comparison was only 15 ms faster, so like 0.01%. But that was on 1 workload.
His result looks better, obviously, but we used different random workloads, so it isn't a
direct comparison. This showed me there are different ways to combine
scheduling rules, but they still need to be tested to see if they actually
help.

# Step 4: Reflections

I learned that the budget needs to be reserved when a job is dispatched, and
that the manager needs to wait through gaps in arrivals. I also learned that
an idea that sounds faster isn't always faster when you test it. Some of my
worker and job order experiments were slower, so I reverted them instead of
keeping them. My final test was only 15 ms faster on one randomly generated workload, so I
can't say for sure that the solution is meaningfully faster yet. If I kept
working on it, I would run more tests using the same workloads and more random
ones too.
