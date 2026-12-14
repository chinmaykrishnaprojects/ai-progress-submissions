# AI Progress: benchmark submissions

Submit a benchmark and its scores for [ai.chinmaykrishna.org](https://ai.chinmaykrishna.org), which places every AI model on one scale.

[Open a submission](../../issues/new?template=benchmark.yml). Give the scores any way that's easy:
- typed, one model per line (`Claude Fable 5.2: 71%`),
- a link to a results page, or
- a screenshot of a results table (drag it into the form).

What happens next, automatically, every two hours:
1. Typed scores are read as written. A link or screenshot is transcribed by a model.
2. The submission counts once at least 8 of its models are already on the scale and its ordering tracks
   their skill (rank correlation 0.5 or more). Until then it is listed with the reason it is held.
3. Counting submissions enter the fit as **provisional** benchmarks, marked "submitted" on the site.
   Like every benchmark, each gets its own noise estimate, so a loosely measured test carries little weight.

Submissions never add new models, and anything can be withdrawn by labeling the issue `rejected`.
