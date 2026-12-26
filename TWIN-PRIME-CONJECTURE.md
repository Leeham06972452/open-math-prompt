# The Twin Prime Conjecture

Investigate whether infinitely many pairs of primes differ by exactly two. Attempt an unconditional proof or disproof. Use the examples and failed arguments below to test your approach, and check the research summary against the literature before claiming a new result.

## 1. Notation and definitions

Let $\mathbb{N}=\{1,2,3,\ldots\}$ and let $\mathbb{P}$ be the set of positive primes. A **twin prime pair** is a pair $(p,p+2)$ with both entries in $\mathbb{P}$.

- Let $p_n$ be the $n$th prime and $g_n=p_{n+1}-p_n$ the gap between consecutive primes.
- Write $H_1=\liminf_{n\to\infty}g_n$.
- Let $\mathbf{1}_{\mathbb{P}}(n)$ equal 1 if $n$ is prime and 0 otherwise.
- Let $\Omega(n)$ count prime factors with multiplicity. For example, $\Omega(9)=2$.
- Let $\Lambda(n)=\log p$ if $n=p^k$ for a prime $p$ and integer $k\geq 1$, and let $\Lambda(n)=0$ otherwise. All logarithms are natural.

Count pairs by their **smaller** member. For real $x\geq 2$, define

$$
\pi_2(x)=\sum_{1\leq n\leq x}\mathbf{1}_{\mathbb{P}}(n)\mathbf{1}_{\mathbb{P}}(n+2).
$$

For a weighted version and the twin prime constant, write

$$
S_2(x)=\sum_{1\leq n\leq x}\Lambda(n)\Lambda(n+2),
\qquad
C_2=\prod_{\substack{p\in\mathbb{P}\\p>2}}\left(1-\frac{1}{(p-1)^2}\right).
$$

## 2. Solution framework

A proof may take any of the following forms.

- **Direct existence.** Given an arbitrary threshold $N$, prove that a twin prime pair exists with smaller member greater than $N$.
- **Construction.** Produce a strictly increasing sequence $(a_k)$ and prove that $a_k$ and $a_k+2$ are prime for every $k$.
- **Lower bound.** Prove that $\pi_2(x)$ is unbounded. Since the count is nondecreasing, even a lower bound tending to infinity along a sequence $x_j\to\infty$ suffices.
- **Contradiction.** Assume that only finitely many twin prime pairs exist and derive a contradiction with independently established facts.

A disproof must show that there is a threshold beyond which no twin prime pair exists. An explicit value for the threshold is optional.

Other methods are welcome. If using a reformulation, prove that your conclusion settles the original question.

## 3. Success criteria

For an affirmative answer, verify all three properties.

1. **Simultaneous primality.** Both members of each pair are prime.
2. **Exact separation.** The larger member exceeds the smaller by exactly two.
3. **Infinitude.** The smaller members exceed every fixed threshold.

For a negative answer, prove that some $N\in\mathbb{N}$ satisfies

$$
\forall p\in\mathbb{P},\qquad p>N\implies p+2\notin\mathbb{P}.
$$

For either answer, justify every essential inference, state the hypotheses of the results you invoke and check them in the setting where you apply them. Identify any unproved dependency and label the resulting conclusion as conditional.

## 4. Constraints

- **Avoid circularity.** Check that no lemma silently assumes the required supply of prime pairs. Prove any stronger conjecture on which an unconditional argument depends.
- **Justify correlations.** Explain why any model for primality at two nearby integers gives a rigorous statement about the primes. Divisibility at the two positions is linked even modulo 2.
- **Control errors.** If $\pi_2(x)=M(x)+E(x)$, prove that the error leaves a lower bound sufficient for your conclusion. A growing main term alone cannot rule out cancellation.
- **Track the range of each estimate.** In particular, check whether bounds for a fixed sieving depth remain valid as the depth grows with $x$. An average over many shifts also needs a separate argument to isolate the shift 2.
- **Explain computational evidence.** State exactly what a finite calculation certifies and prove any step extending it to arbitrary thresholds.
- **Address the parity problem when relevant.** If using a sieve that cannot distinguish primes from products of two primes in the required lower bound, identify the extra information that makes this distinction possible.

## 5. Problem statement

**Prove or disprove the Twin Prime Conjecture.**

$$
\forall N\in\mathbb{N},\quad \exists p\in\mathbb{P}\quad
\text{such that}\quad p>N\quad\text{and}\quad p+2\in\mathbb{P}.
$$

Either of the following statements is equivalent to the conjecture.

$$
\lim_{x\to\infty}\pi_2(x)=\infty,\qquad H_1=2.
$$

The gap formulation works because all primes after 2 are odd. Their consecutive gaps are even and at least two, and the integer between two odd primes at distance two is even and greater than two.

Develop a rigorous argument, prove the intermediate claims it needs and test the most vulnerable step against Sections 3 and 4. If a gap remains, isolate it precisely.

## 6. Known successful examples

### Verified pairs

The pairs $(3,5)$, $(5,7)$, $(11,13)$ and $(101,103)$ all have prime entries at distance two. For example, the last pair settles the existence question for $N=100$. The task is to handle arbitrary $N$.

### A solved single-prime problem

For any integer $N\geq 2$, let $M$ be the product of all primes at most $N$. Every prime divisor of $M+1$ is greater than $N$, since none divides $M$. This is Euclid's argument for arbitrarily large individual primes.

To see the difficulty with pairs, consider $M-1$ and $M+1$. Both avoid the small primes, but taking a prime divisor of each can destroy the separation of two. For $M=210$, we have $209=11\cdot19$ while $211$ is prime.

### A solved restriction with a fixed set of divisors

Fix a finite nonempty set of primes $S$ and put $M=\prod_{p\in S}p$. For every integer $k\geq2$,

$$
\gcd((kM-1)(kM+1),M)=1.
$$

Indeed, the product is congruent to $-1$ modulo every prime in $S$. This gives infinitely many pairs at distance two avoiding every divisor in the prescribed set. Section 7 shows why the size of that set matters.

### An analogue over polynomial rings

In a polynomial ring over a finite field, irreducible polynomials play the role of primes. [Will Sawin and Mark Shusterman](https://arxiv.org/abs/1808.04001) proved a quantitative twin prime analogue under hypotheses on the field. If drawing on their argument, identify which steps use the geometry of the polynomial setting and justify any proposed transfer to integers.

## 7. Non-examples

### A necessary congruence

Every twin prime pair with smaller member greater than 3 has the form $(6k-1,6k+1)$. The converse fails. At $k=20$ we get

$$
119=7\cdot17,\qquad 121=11^2.
$$

The congruence rules out divisibility by 2 and 3. It fails the simultaneous primality criterion.

### A fixed sieve applied at a moving threshold

Let $P(z)=\prod_{p\leq z,\ p\in\mathbb{P}}p$. The fixed-set construction proves that for every fixed $z\geq2$ there are arbitrarily large $n$ with

$$
\gcd(n(n+2),P(z))=1.
$$

For $n>2$, a sufficient test for simultaneous primality is

$$
\gcd(n(n+2),P(\sqrt{n+2}))=1,
$$

because each composite integer has a prime factor at most its square root. The first argument lets $n$ grow without controlling its size relative to $z$. It gives no guarantee that the chosen $z$ reaches $\sqrt{n+2}$.

### A bounded gap or an almost-prime

A bound $H_1\leq 6$ allows the smallest recurring gap to be 4 or 6. It fails to establish exact separation. Likewise, $\Omega(p+2)\leq2$ permits $p=13$ and $p+2=15=3\cdot5$. The bound alone leaves open the possibility that only finitely many candidates have prime second members.

### A divergent prediction

Treating the two primality events as independent suggests summing $1/(\log n)^2$ over $n\geq2$. The series diverges, but the model supplies no proved lower bound for $\pi_2(x)$. Even a more accurate prediction needs a proof connecting it to the actual count.

## 8. Current state of research

As of December 2026, the Twin Prime Conjecture over the integers remains open. Check for subsequent developments and distinguish established results from new claims.

**Brun's theorem.** The [sum of the reciprocals of twin primes](https://mathworld.wolfram.com/BrunsTheorem.html) converges. A convergent series can have infinitely many positive terms, so this leaves the question of infinitude open.

**Chen's theorem and parity.** Infinitely many primes $p$ satisfy $\Omega(p+2)\leq2$. The unresolved step in this approach is to show that the case $\Omega(p+2)=1$ occurs infinitely often. [Terence Tao's discussion of the parity problem](https://terrytao.wordpress.com/2014/11/21/a-general-parity-problem-obstruction/) explains why certain sieve arguments struggle to separate these cases.

**Bounded gaps.** Building on Zhang and Maynard, [Polymath8b](https://arxiv.org/abs/1407.4897) proved $H_1\leq246$ unconditionally and $H_1\leq6$ assuming the generalised Elliott–Halberstam conjecture. A [December 2026 preprint by Zhao Song and Song Yue](https://arxiv.org/abs/2612.03693) claims $H_1\leq176$. Treat this as a preprint claim. Even that improvement would leave the exact gap of two unresolved.

**Hardy–Littlewood prediction.** The prime tuples conjecture predicts

$$
\pi_2(x)\sim 2C_2\frac{x}{(\log x)^2}.
$$

This gives a conjectural rate of growth. Infinitude alone requires only that the count be unbounded.

**A sufficient estimate to investigate.** As one possible direction, consider the [weighted prime correlation](https://terrytao.wordpress.com/2016/07/17/notes-on-the-bombieri-asymptotic-sieve/). It would suffice to prove that some fixed $c>0$ satisfies

$$
S_2(x)\geq cx \quad\text{for arbitrarily large }x.
$$

To see why, there are $O(\sqrt{x}\log x)$ higher prime powers $p^k\leq x+2$ with $k\geq2$. There are $O(\log x)$ possible exponents and at most $\sqrt{x+2}$ possible bases per exponent. Each term of the correlation is at most $\log^2(x+2)$, so terms involving a higher power in either position contribute at most $O(\sqrt{x}\log^3 x)=o(x)$. Finitely many genuine twin prime pairs would contribute only a bounded amount. Together these would contradict the proposed lower bound.

The missing step here is to prove the lower bound itself. You may pursue any other route. End by stating what you have proved, what still depends on an assumption, and the first step that remains unproved. If your investigation adds no new result, say so explicitly.
