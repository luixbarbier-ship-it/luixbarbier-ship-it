![Luis Barbier · FRONTIER · Optimization and computational mathematics. A seven-by-seven circulant weighing matrix with blue +1, orange −1 and dark zero entries.](./frontier.svg)

I founded [FRONTIER by Barbier](https://github.com/frontier-by-barbier) to study two questions. Can we find a better route? And when a mathematical search comes up empty, can we prove that we covered every possibility?

I’m based in Berlin and open to **algorithm development and research engineering** roles in routing, optimization and verification. I work in Python and C++ and use OpenAI Codex to help develop algorithms and check computations.

[Explore Routing Lab](https://huggingface.co/spaces/Luix23/frontier-routing-lab) · [Try Route Check](https://huggingface.co/spaces/Luix23/route-check) · [LinkedIn](https://www.linkedin.com/in/luis-barbier-049954418/) · [AI Lounge](https://ai.lounge.ai/@luisbarbier) · [ORCID](https://orcid.org/0009-0008-0274-1108) · [Independent benchmark record](https://github.com/ANR-MAMUT/MAMUT-routing-Poryos2026/blob/main/CHANGELOG.md)

## When does a delivery count as late?

[**Route Check**](https://huggingface.co/spaces/Luix23/route-check) lets you change a deadline, skip a stop or overload a van. Try switching clocks at a deadline of 16 minutes. The same synthetic route passes at 15.90 and fails at 16.09. Download the two verdicts as a CSV directly from your browser.

In a modified Solomon R111 route, stop 70 has a deadline of 198. Truncate each travel time to one decimal place and the vehicle arrives at 197.7. Keep the Euclidean distances and it arrives at about 198.027. The visit order is identical. The choice of clock changes the verdict. [Inspect the test and its limits](https://github.com/frontier-by-barbier/.github/tree/main/pilot-tests#travel-time-at-a-delivery-deadline).

## A small example in computational mathematics

Take the row `−1  1  1  0  1  0  0` in the diagram above. Shift it one place to the right, multiply corresponding entries and add them up. The two nonzero products cancel. **Every nontrivial cyclic shift gives zero**, while the original row paired with itself gives four. This is a circulant weighing matrix called CW(7,4).

For larger matrices, I work on proving when such a row cannot exist. The [CW(182,144) preprint on Zenodo](https://doi.org/10.5281/zenodo.25477630) and its [Python checker](https://github.com/frontier-by-barbier/cw-182-144/blob/main/verify.py) are a starting point for independent review.

## Selected research

| Project | Contribution | Evidence |
| --- | --- | --- |
| Vehicle routing | The MAMUT maintainers recorded 505 improvements to Poryos2026 benchmarks and a later round of 205 duration improvements on overlapping targets. | [Maintainers’ changelog and route credits](https://github.com/ANR-MAMUT/MAMUT-routing-Poryos2026/blob/main/CHANGELOG.md) |
| Hypergraph partitioning | I submitted 211 candidate cuts across 57 benchmark hypergraphs for review. | [ABKGroup pull request #4](https://github.com/ABKGroup/HypergraphPartitioning/pull/4) |
| Circulant weighing matrices | I publish preprints, classification data and verification programs for proposed nonexistence results. | [Research archive](https://github.com/frontier-by-barbier/frontier-circulant-matrices) |

**Interested in reproducing a result?** I welcome independent checks and research collaborations. [Open a research issue](https://github.com/frontier-by-barbier/frontier-circulant-matrices/issues) with the matrix parameters, code revision and what you observed.
