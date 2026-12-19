# Expectation vs Sample Mean

## What is it?

Two ways to compute an average outcome:

- **Theory** — when you know the probability distribution: weighted sum/integral $E[Y] = \sum_i P(y_i)\, y_i$
- **Samples** — when you only have drawn samples: plain mean $\hat{E}[Y] = \frac{1}{n} \sum_{i=1}^n y^{(i)}$ (a Monte Carlo estimate)

## Why is it needed?

The intuition: when probabilities are *known*, you weight by them explicitly. With *samples*, the probabilities are already baked into how often each outcome shows up — so a plain mean does the weighting automatically. No separate probability table needed.

## How does it work?

Example — dropout: each mask draw keeps units with probability $1-p$ and drops with $p$. Drawing many masks and doing `np.mean(..., axis=0)` estimates the expected activation, because high-probability outcomes naturally appear more often in the sample.

## Important details

- Sample mean converges to the true expectation as $n \to \infty$ (law of large numbers) — Monte Carlo is an *estimate*, not the exact value.
- This is the standard trick when the distribution is complex or unknown: draw samples, average.

## Related concepts

- [[Morris Counter]] — same family of "probabilistic answer instead of exact one"

## Projects / Journeys

## Sources

- TrenTorch `dropout_expectation` exercise discussion

## Questions / Things to revisit

- Variance/error of Monte Carlo estimates — how does accuracy scale with $n$? ($1/\sqrt{n}$)
