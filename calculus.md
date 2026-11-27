# Methods to Solve Limit Problems

Here are the standard techniques, roughly in the order you should try them.

## 1. Direct Substitution
Plug in the value. If you get a real number, you're done.

lim(x→2) (x² + 3x) = 4 + 6 = **10**

If you get 0/0 or ∞/∞ (indeterminate forms), move to the methods below.

## 2. Factorisation and Cancelling
Use when substitution gives 0/0 in a rational expression.

lim(x→3) (x² − 9)/(x − 3) = lim (x − 3)(x + 3)/(x − 3) = lim (x + 3) = **6**

## 3. Rationalisation
Use when square roots cause 0/0. Multiply by the conjugate.

lim(x→0) (√(1+x) − 1)/x
= lim (1+x − 1) / [x(√(1+x) + 1)]
= lim 1/(√(1+x) + 1) = **1/2**

## 4. Dividing by the Highest Power (limits at infinity)
For rational functions as x → ∞, divide numerator and denominator by the highest power of x.

lim(x→∞) (3x² + 2x)/(5x² − 1) = lim (3 + 2/x)/(5 − 1/x²) = **3/5**

Quick rule for degrees:
- deg(num) < deg(den): limit is 0
- deg(num) = deg(den): ratio of leading coefficients
- deg(num) > deg(den): limit is ±∞

## 5. Standard Limits
Memorise these:

| Limit | Value |
|---|---|
| lim(x→0) sin x / x | 1 |
| lim(x→0) tan x / x | 1 |
| lim(x→0) (1 − cos x)/x² | 1/2 |
| lim(x→0) (eˣ − 1)/x | 1 |
| lim(x→0) ln(1+x)/x | 1 |
| lim(x→0) (aˣ − 1)/x | ln a |
| lim(x→∞) (1 + 1/x)ˣ | e |
| lim(x→0) (1+x)^(1/x) | e |
| lim(x→a) (xⁿ − aⁿ)/(x − a) | n·aⁿ⁻¹ |

Example: lim(x→0) sin 3x / x = lim 3·(sin 3x / 3x) = **3**

## 6. L'Hôpital's Rule
If the limit gives 0/0 or ∞/∞, differentiate numerator and denominator separately:

lim f(x)/g(x) = lim f′(x)/g′(x)

lim(x→0) (eˣ − 1 − x)/x² → (eˣ − 1)/(2x) → eˣ/2 = **1/2**

(Apply repeatedly if the form persists. Other indeterminate forms like 0·∞, ∞−∞, 1^∞, 0⁰, ∞⁰ must first be rewritten as 0/0 or ∞/∞, often using logarithms.)

## 7. Series Expansion (Taylor/Maclaurin)
Replace functions with their series near the point.

lim(x→0) (sin x − x)/x³: since sin x = x − x³/6 + …, the limit is **−1/6**

## 8. Squeeze (Sandwich) Theorem
If g(x) ≤ f(x) ≤ h(x) and g and h share the same limit L, then f has limit L.

lim(x→0) x² sin(1/x): since −x² ≤ x² sin(1/x) ≤ x², the limit is **0**

## 9. Left-Hand and Right-Hand Limits
Essential for piecewise functions, absolute values, and floor functions. The limit exists only if both sides agree.

lim(x→0) |x|/x: right side = 1, left side = −1, so the limit **does not exist**.

## 10. Substitution / Change of Variable
Simplify the form by letting t = some expression.

lim(x→∞) x·sin(1/x): let t = 1/x, so t → 0 and the limit becomes lim sin t / t = **1**

## 11. Handling 1^∞ Form
Use: lim f(x)^g(x) = e^[lim g(x)(f(x) − 1)] when f(x) → 1 and g(x) → ∞.

lim(x→0) (1 + 2x)^(1/x) = e^(lim 2x/x) = **e²**

## Strategy Cheat Sheet

1. Try direct substitution.
2. If 0/0 with polynomials: factorise.
3. If roots are involved: rationalise.
4. If trig/exp/log: use standard limits.
5. If still stuck: L'Hôpital or series expansion.
6. If x → ∞: divide by highest power.
7. If bounded oscillating terms appear: squeeze theorem.

If you'd like, send me a specific problem and I'll walk through it step by step, or I can make practice questions sorted by method (useful for GATE-style preparation too).
