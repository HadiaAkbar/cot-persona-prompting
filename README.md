# Chain-of-Thought + Persona Prompting: A Live Before/After Comparison

This repo contains two live, runnable comparisons of **plain prompting** vs.
**Chain-of-Thought (CoT) + persona prompting** on reasoning problems, using
the Claude API directly in-browser.

Open either `.html` file in a browser and click **"re-run both ↻"** to fire
both prompt variants live against `claude-sonnet-4-6` and see fresh completions.

## Files

- `cot-persona-diff.html` — Round 1: EC2 Reserved Instance ROI problem (multi-step business math, no hidden trap)
- `cot-persona-diff-hard.html` — Round 2: Vendor pricing comparison with a deliberate trap (successive vs. additive percentage discounts + unit conversion)

## Method

For each problem:
1. **Plain prompt** — the problem statement only, no persona, no reasoning instruction
2. **CoT + persona prompt** — same problem, prepended with a relevant expert persona (e.g. "senior FP&A analyst") and an explicit instruction to think step-by-step through named sub-steps before answering
3. Both prompts are fired against the same model in parallel, live
4. Each output is graded against a hand-worked ground-truth answer

## Results

### Round 1 — EC2 Reserved Instance migration
Both prompts reached the correct final numbers ($8,554 net savings). The
only difference was the plain prompt reported breakeven as a raw decimal
(2.62 months) while the CoT+persona prompt applied the practical rounding
convention (3 months) explicitly, matching how a real business would need
to act on the number.

### Round 2 — Vendor pricing with a stacked-discount trap
Designed to test whether a plain prompt would fall for reading "20% off
plus 8% off" as 28% off, instead of correctly compounding the discounts
to 26.4% off. **Both prompts avoided the trap and reached the identical
correct answer** ($2,381.28, Vendor A cheaper). The model was strong
enough zero-shot that the trap didn't break it.

## Why CoT + persona changed the result

Plain prompts invite a model to pattern-match toward a fast, surface-level
answer, since nothing in the prompt asks it to slow down or justify
intermediate steps. Adding "think step-by-step" forces the model to
externalize each calculation in sequence, which creates checkpoints where
an arithmetic or logical slip would otherwise go straight into the final
answer. The persona narrows the model's implicit framing and vocabulary —
a "senior financial analyst" reliably reaches for margin/breakeven/ROI
structure rather than treating the prompt as a vague word problem.
Together, the two techniques trade some verbosity for a structured,
auditable derivation, which is why the effect is largest on multi-step
problems with a plausible wrong shortcut, and smallest on problems a
capable model can already solve reliably zero-shot.

## Conclusion

Across both test problems, Claude Sonnet 4.6 reached the correct final
answer with and without CoT + persona prompting — correctness alone
wasn't where the technique showed its value here. The real gap was in
**auditability**: the CoT+persona run explicitly named the wrong-answer
shortcut it avoided ("a naive additive approach would have given 28%
off... that would be incorrect"), while the plain run applied the same
correct math without flagging that a trap existed. A plain answer that
happens to be right is indistinguishable, without independent
verification, from one that got lucky; the CoT run leaves a paper trail
a reviewer can actually check. On a model this capable, CoT + persona's
main value isn't fixing wrong answers — it's producing **verifiable**
right ones.

A genuinely harder problem (multi-entity state tracking, cascading
early assumptions, 8+ sequential dependent steps) would likely be needed
to find a problem this model gets wrong zero-shot but right with CoT.
Two-hop percentage math turned out to be comfortably inside its reliable
range even without scaffolding.
