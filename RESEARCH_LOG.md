# Optimal Relay with Finite Blocklength: Research Log

Updated: 2026-12-03

## One-screen summary

- Model: \(X\to A\to B\to Y\), with
  \[
  C_n(\epsilon)=\max_{p,\Phi}\frac1n I(p,Q_n\Phi Q_n),
  \quad Q_n=Q_1(\epsilon)^{\otimes n}.
  \]
- \(p\) is the input distribution; \(\Phi\) is the relay. They form a joint
  optimization and must not be optimized independently without proof.
- Random relays are unnecessary here: for fixed \(p\), mutual information is
  convex in the relay matrix, so an optimum exists among deterministic
  one-hot row-stochastic matrices.
- Identity relay gives
  \[
  \Phi=I:\quad \frac1n I(p,(Q^2)^{\otimes n})=I(p,Q^2),
  \]
  hence its best value is \(C(Q^2)=1-h_2(2\epsilon(1-\epsilon))\).
- Data processing gives the universal upper bound
  \[
  C_n(\epsilon)\le C(Q)=1-h_2(\epsilon).
  \]
- The upper bound is asymptotically achievable by using a capacity-achieving
  code, decoding at the relay, and decoding again at the receiver:
  \[
  \lim_{n\to\infty}C_n(\epsilon)=1-h_2(\epsilon).
  \]
- Because \(C(Q^2)<C(Q)\), identity ceases to be optimal for sufficiently
  large \(n\). The strict inequality proves eventual failure of identity; it
  does not give the threshold or the optimal relay.

## Small cases

| Case | Current conclusion | Status |
| --- | --- | --- |
| \(n=1\) | \(C_1=1-h_2(2\epsilon(1-\epsilon))\); identity/flip optimal | Proved |
| \(n=2\) | all 256 maps enumerated; identity optimal for tested \(\epsilon\) | Numerical |
| \(n=3\) | non-identity can beat identity at higher noise | Candidate construction |
| General finite \(n\) | no complete characterization in current work | Open here |

- Normalization warning: draft Example 2 gives total MI \(0.410673\) at
  \(\epsilon=0.1\); the objective value is \(0.410673/2=0.205336\), below
  identity's \(0.319923\).
- For \(n=3\), use \(000,111\) with equal prior and majority decoding. This
  beats identity for \(\epsilon\gtrsim0.1627566\). This is only the crossover
  of an explicit candidate, not a proved global phase transition.

## Research method

1. Use computation as a microscope for \(n\le3\), not as the final proof.
2. Classify by input support size \(m=|\operatorname{supp}p|\) and relay image
   size/rank.
3. Search structured relay families for general \(n\): identity, repetition
   codes, standard codes, and nearest-codeword decoders.
4. Derive a matching upper bound to turn a candidate into a theorem.
5. Do not brute-force \(n\ge4\): the map count is \(2^{n2^n}\).

## Literature check

- No exact-title public match found in Crossref, arXiv, DBLP, OpenAlex, or
  general web search; this does not prove the problem is unpublished/open.
- Closest material:
  - Huleihel--Ordentlich, arXiv:1701.03119, BSC output quantization;
  - Huleihel--Polyanskiy--Shayevitz, ISIT 2019, one-bit tandem BSC relaying;
  - Ling--Scarlett, arXiv:2208.02003 and 2311.14251, relay error exponents.

## Next concrete step

Characterize \(n=3\) by support size \(m=2,4,8\), scan
\(\epsilon\in[0.05,0.45]\), and compare identity, repetition, small codebooks,
and nearest-codeword relays. Then extract and prove a general-\(n\) structure.
