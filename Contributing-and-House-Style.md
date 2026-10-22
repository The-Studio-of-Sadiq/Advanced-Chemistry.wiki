# Contributing and House Style

Corrections, better derivations and new figures are welcome. Open an issue or a pull request against `main`. The full rules are in [`CONTRIBUTING.md`](https://github.com/The-Studio-of-Sadiq/Advanced-Chemistry/blob/main/CONTRIBUTING.md). This page summarizes them.

## The non-negotiables

1. **Start from the physical problem, not the formula.** Each chapter opens with an explicit question.
2. **Derive rather than announce.** Follow the chain: simple theory → failure → observation → mathematics → interpretation → chemical consequence.
3. **Give every mathematical object a chemical destination.** Each chapter opens with a *result → destination* table.
4. **Add a status box after every important principle**, labelled Fundamental, Derived, Approximate or Empirical (see [[About the Book]]).
5. **Show why an approximation works, then where it fails.** A failure is missing physics, never a new arbitrary law.
6. **Make forward references with purpose.** End each chapter with "What remains unexplained" and a "Next:" line.
7. **Don't overclaim.** Label literature values quoted approximately and model parameters chosen for illustration.

## Formatting

| Element | Format |
|---|---|
| Chapter heading | `# Chapter N — Title`, then a `*Part …*` line |
| Section | `## N.x Title`, with `---` between sections |
| Status box | `> **Status of the principle: name**` then `> *Derived.* one sentence` |
| Inline / display math | `$…$` / `$$…$$` on their own lines |
| Pipes in table math | `\lvert … \rvert`, `\mid` |
| Exercises | **None.** Use worked examples inside the text instead. |

## Checking numbers

Recompute every worked example; past reviews have caught real errors this way. Use CODATA 2018 constants ([Appendix D](https://github.com/The-Studio-of-Sadiq/Advanced-Chemistry/blob/main/Appendices/Appendix%20d.md)).

## Adding a figure

1. Add a function to `figures/scripts/chNN.py` that computes the figure from the physics in the text.
2. Call `save(fig, "NN", "name")`.
3. Run `python figures/scripts/chNN.py` and check the PNG by eye.
4. Embed it with `![Figure N.k — …](../figures/chNN/name.png)` followed by an italic caption.
5. Run `npm run pdf -- --parts NN` and confirm it reports no math or image errors.
