# φ³ Graph Atlas

An interactive atlas of the tensor structures of the multiscalar φ³ beta function
β<sub>ijk</sub>, the anomalous dimension (γ<sub>φ</sub>)<sub>ij</sub>, the mass anomalous dimension (γ<sub>m²</sub>)<sub>ij,kl</sub> and the antisymmetric
υ<sub>ij</sub> of the gradient-flow vector field in d = 6 − ε, through six loops, in minimal
subtraction (MS-bar).

**→ [andstergiou.github.io/phi3-graph-atlas](https://andstergiou.github.io/phi3-graph-atlas/)**

**→ [The gradient-flow conditions](https://andstergiou.github.io/phi3-graph-atlas/conditions.html)** through five loops, on a second page.

Its quartic companion is the [φ⁴ Graph Atlas](https://andstergiou.github.io/phi4-graph-atlas/).

## What is in it

35208 structures: 30979 vertex structures and 4229 propagator structures, by loop
order 3, 11, 57, 382, 3167 and 31588 at L = 1…6. Each one is drawn as a Feynman graph
and comes with

- its number in Schnetz's enumeration
  (V = 1PI vertex structures, D = leg-dressed, S = propagator structures),
- the tensor contraction and the percolation factor,
- the β and counterterm (Z) coefficients, and γ where it contributes,
- the symmetry factor S = 1/|Aut|, and |stab| and orbit, which say how the tensor behaves
  under permuting its external indices,
- whether the graph is primitive,
- for 30744 of the vertex structures, the terms they give in the mass anomalous dimension γ<sub>m²</sub>,
- for the 2422 asymmetric 1PI propagator structures at three to six loops, their coefficient in υ, with the marked pole tables at three to five loops,
- for every β and υ coefficient through five loops, the gradient-flow conditions it enters,
- a TikZ export of the drawing exactly as it appears on screen.

**Non-factorisable only** hides the structures whose tensor really splits into lower
ones: an undressed structure whose internal graph has a cut vertex, a propagator chain,
and every leg-dressed structure except a pure wave-function renormalisation — a
tree-level vertex with one irreducible self-energy on one leg. A vertex correction
dressed on a leg, or self-energies on more than one leg, count as products and are
hidden. That leaves 23291 of the 35208 — 3, 7, 36, 235, 2011, 20999 at L = 1…6.

The cut is purely topological, but it lands on the physics: the vertex structures it
keeps are exactly the 20118 with non-vanishing β under minimal subtraction, with no
exception in either direction. The cubic theory has no undressed one-vertex-reducible
vertex structures, so every vertex structure the filter removes is leg-dressed; of the
16456, the 5595 pure wave-function renormalisations survive — precisely the dressed
structures with β ≠ 0.

**Primitive only** keeps the primitive graphs: 1PI with no UV subdivergence, so the
counterterm is a single 1/ε pole. There are 662 — 661 vertex structures (1, 1, 2, 9, 62,
586 at L = 1…6) and the one-loop bubble S1.1. For a propagator, a subgraph whose contraction
leaves a scaleless graph does not count; every propagator structure from two loops on has a
subdivergence that does count. The flag was checked against Schnetz's table of φ³ periods (the
file `PeriodsPhi3` in HyperlogProcedures). The 661 are exactly the vertex graphs obtained by
deleting a vertex of a completed primitive graph listed there (L ≤ 6), each with β = (−1)<sup>L+1</sup>·S·P. Every primitive has a single-pole
counterterm, and among the 1PI structures nothing else does. The one structure with a
single pole that is not primitive is D1.2, the tree vertex with the bubble on one leg: it
is not 1PI, and its only divergence is the primitive self-energy it carries
(Z<sub>λ</sub> = −1/(12ε), β = −1/12 = γ<sub>φ</sub> of S1.1).

Every structure shows its **symmetry factor** S = 1/|Aut|, on its list row and in the
details pane. Automorphisms are counted with the external legs held fixed and parallel
lines included, so S = 1 for the triangle V1.1 and 1/2 for the bubble S1.1. Letting the
legs move multiplies |Aut| by exactly |stab|. Both counts were checked against an
independent networkx count on all 35208 structures.

**|stab| and orbit** describe how a structure's tensor behaves under permuting its
external indices. |stab| is the number of permutations of i j k that leave the tensor
unchanged, which are exactly the leg permutations realised by an automorphism of the graph;
orbit = 6/|stab| is the number of distinct tensors the permutations produce. β and
Z<sub>λ</sub> both multiply the sum of those orbit terms, so β<sub>L</sub> = L times the 1/ε
residue of Z<sub>λ</sub>. The triangle V1.1 has |stab| = 6 and orbit = 1; V2.1 has
|stab| = 2, orbit = 3 and Z<sub>λ</sub> = 7/(144ε) − 1/(12ε²), giving β = 2 · 7/144 = 7/72.

Propagators follow the same rule: exchanging i and j either leaves the tensor unchanged
(|stab| = 2, orbit = 1, a symmetric graph) or not (|stab| = 1, orbit = 2), and
Z<sub>φ</sub><sup>−½</sup> − 1 and γ<sub>φ</sub> multiply the sum of the orbit terms, so an
asymmetric graph's γ<sub>φ</sub> is the coefficient of G<sup>ij</sup> + G<sup>ji</sup>, and
γ<sub>φ</sub> = −L times the 1/ε residue of Z<sub>φ</sub><sup>−½</sup>. With every coefficient
normalised this way, each pure wave-function renormalisation — a tree-level vertex with
one self-energy S on one leg — has β equal to γ<sub>φ</sub> of S, for all 5595 of them.

The **percolation factor** is the single-coupling reduction of the tensor structure. A cubic
theory cannot be O(N) symmetric — the vector of O(N) has no invariant symmetric 3-tensor — so
the scalar theory the atlas reduces to is the n-state Potts model, whose fields sit in the
(n − 1)-dimensional standard representation of S<sub>n</sub> and whose vertex is the simplex
tensor; percolation is the limit n → 1. Identifying the external vertices of a structure and
summing over an n-state label α<sub>v</sub> at every vertex, with weight (n δ − 1) per
propagator, gives Schnetz's factor OnG3; the atlas normalises it to the tree vertex
(n²(n − 1)(n − 2) for a vertex structure, n(n − 1) for a propagator). The one-loop triangle
V1.1 gives n²(n − 3). Note that **n is the number of Potts states, not the number of
fields** — the theory has n − 1 of those.

Like the tensor shown, the factor belongs to a single term of the orbit: a structure's
contribution is coefficient × orbit × percolation factor, and summed over the structures at a
loop order it gives the reduced β and γ<sub>φ</sub>. `gamma_phi_On` in the export is already
this contribution for each propagator structure.

Every anomalous-dimension structure is marked **symmetric** or **asymmetric**, according to
whether its graph is unchanged under exchanging the two external legs. Under **γ<sub>φ</sub> only** a
second row branches from it, arrows fanning out to all · symmetric · asymmetric; it opens on
all each time γ<sub>φ</sub> only is chosen. Of the 4229 propagator structures 818 are symmetric and 3411 asymmetric; asymmetric
ones first appear at three loops (3 of 12), and at six loops they outnumber the symmetric
3076 to 636. The registry is unoriented, so an asymmetric graph appears once and stands for
both orientations.

Every expression in the details pane can be copied as LaTeX: hover it and a **TeX**
button appears, putting the formula on the clipboard in standard syntax
(`\frac`, `\varepsilon`, `\zeta_{5,3}`, `\lambda_{ikab}`, `f^{(6)}_{2,9}`), ready to
paste into a paper.

On a phone the page becomes a single scrolling column — the list, then the graph, then its
details — with the conventions and sources behind a toggle. Tapping a structure brings its
graph into view, and the TeX buttons stay visible since there is no hover. This atlas is the
heavier of the two, a 5.1 MB download that holds about 90 MB in memory once loaded.

The graph drawings are editable: drag a vertex to place it (it stays pinned), drag a
handle to curve a line, and the layout you arrive at is kept in the browser per
structure. The filter box takes structure numbers (`V6.12`, `D5.3`, `S2.1`), graph ids
(`#431`) and coefficient names (`f_7`). It also finds υ<sup>(5)</sup><sub>23</sub> by `Y5.23`,
its name in the gradient conditions, or by `u5_23`, and all the structures with υ by `upsilon`.
Individual structures are addressable:
`…/#L6-27`.

## The mass anomalous dimension

The vertex structures also give the mass anomalous dimension γ<sub>m²</sub>, defined by m²<sub>0</sub> = m² + Z-poles and μ dm²<sub>ij</sub>/dμ = (γ<sub>m²</sub>)<sub>ij,kl</sub> m²<sub>kl</sub>. It follows from β by the [dummy-field method](https://arxiv.org/abs/hep-ph/9311340). Add a field σ whose only coupling is λ<sub>ijσ</sub> = m²<sub>ij</sub>, and work to first order in it. For constant σ this coupling is a mass term, so β<sub>ijσ</sub> gives the running of m²<sub>ij</sub>. In a term of β<sub>ijk</sub> the leg k goes away. Its vertex becomes m²<sub>ab</sub>, and nothing else changes.

A mass term therefore has the coefficient β of its structure, and Z<sub>λ</sub> in the Z-poles of m². The atlas does not repeat these coefficients. V1.1 gives λ<sub>iab</sub>λ<sub>jac</sub>m²<sub>bc</sub> with β = 1, and D1.2 gives m²<sub>ia</sub>λ<sub>abc</sub>λ<sub>jbc</sub> + (i ↔ j) with β = −1/12. A leg that carries a self-energy gives no term. Such a graph only mixes the kinetic terms of φ and σ, and σ is constant.

Of the 30979 vertex structures 30744 give terms. The other 235 have a self-energy on every leg, and their β is zero. Every structure with β ≠ 0 gives a term, so **β only** with **non-factorisable only** lists exactly the 20118 structures that contribute to γ<sub>m²</sub>. Legs that give the same tensor, up to i ↔ j, make one term. There are 61352 terms, and no two are the same: 2, 10, 64, 519, 4999 and 55758 at L = 1…6. The 46382 terms with β ≠ 0 make up γ<sub>m²</sub>: 2, 7, 45, 367, 3655 and 42306. The rest enter only the Z-poles of m².

The details pane gives the tensor of each term and two percolation factors. One is for m²<sub>ab</sub> ∝ δ<sub>ab</sub> (singlet), the other for a symmetric traceless m²<sub>ab</sub> with λ<sub>abc</sub>m²<sub>bc</sub> = 0. Both are the factors of a single term. The term contributes coefficient × factor, or twice that if it comes with (i ↔ j). V1.1 gives n²(n − 2) and −n². At n = 1, percolation, the two factors agree for every term. The remaining quadratic operators of the Potts theory are λ<sub>abc</sub>φ<sub>b</sub>φ<sub>c</sub>. Their factor is the percolation factor of the structure, so it is not listed. Hovering a term shows its graph: an orange square marks m², and one leg disappears. Clicking the term keeps the graph, and the TikZ export then draws it.

At a fixed point the quadratic operators have the dimensions d − 2 + γ, with γ the eigenvalues of γ<sub>m²</sub>. The operators λ<sub>ijk</sub>φ<sub>j</sub>φ<sub>k</sub> are special. The equation of motion makes them redundant, so γ<sub>m²</sub> gives them the dimension d − Δ<sub>φ</sub>. As local operators they are proportional to ∂²φ<sub>i</sub> and have the dimension Δ<sub>φ</sub> + 2. No other quadratic operator is affected.

At every loop order the singlet contributions add up to Schnetz's γ<sub>m</sub>, for general n. That γ<sub>m</sub> is defined with the opposite sign. The contributions of λ<sub>abc</sub>φ<sub>b</sub>φ<sub>c</sub> add up to β/λ − γ<sub>φ</sub> with Schnetz's β and γ<sub>φ</sub>. In the O(N) theory of N fields φ<sub>i</sub> and a singlet χ, with the couplings χφ<sub>i</sub>φ<sub>i</sub> and χ³, the operators φ<sub>i</sub>φ<sub>i</sub> and χ² mix. The terms reproduce their mixing matrix in [arXiv:2101.10018](https://arxiv.org/abs/2101.10018) through five loops, up to the (−1)<sup>L</sup> of the usual coupling. At n = 1 the singlet gives 1/ν = 2 − γ of percolation, in agreement with [arXiv:2103.16224](https://arxiv.org/abs/2103.16224) through order ε⁵. The Z-poles of m² satisfy the RG pole equations graph by graph through six loops. From three loops on these equations contain the antisymmetric poles of the field anomalous dimension.

The list of terms is complete. A separate program, which does not use the atlas, makes every graph with one m² and two external legs through six loops. The graphs are 1PI apart from self-energies on the legs. They are exactly the 61352 terms.

## The antisymmetric υ

The 2422 asymmetric 1PI propagator structures at three, four, five and six loops (1, 18, 197
and 2206) carry υ<sup>(L)</sup><sub>m</sub>. This is their coefficient in the antisymmetric
υ<sub>ij</sub> of the gradient-flow vector field
B<sub>ijk</sub> = β<sub>ijk</sub> − (υ<sub>im</sub>λ<sub>mjk</sub> + permutations). The
asymmetric chains carry none, so **γ<sub>φ</sub> only** → **asymmetric** with **non-factorisable only** lists
exactly these 2422.

A structure enters as υ<sub>ij</sub> = υ<sup>(L)</sup><sub>m</sub> (G<sub>ji</sub> − G<sub>ij</sub>) + …,
with G<sub>ij</sub> the tensor shown and leg i on its first external vertex. The index m counts
the structures of a loop order from 1 in the order of their atlas numbers. υ is defined as in
the [φ⁴ atlas](https://andstergiou.github.io/phi4-graph-atlas/), in the coupling of this one.

In the usual coupling g = iλ, with the interaction g<sub>ijk</sub>φ<sub>i</sub>φ<sub>j</sub>φ<sub>k</sub>/3!, every L-loop coefficient of β, γ and υ is (−1)<sup>L</sup> times the one shown here. [arXiv:1507.02174](https://arxiv.org/abs/1507.02174) uses g, but υ enters its B with the opposite sign. At three loops the two signs cancel, so it has the same value −137/10368.

All 2422 coefficients are computed from marked Feynman integrals. The three-loop one is υ<sup>(3)</sup><sub>1</sub> = −137/10368. [arXiv:1507.02174](https://arxiv.org/abs/1507.02174) found it from the gradient-flow conditions, and the marked integrals give the same value. [arXiv:2507.20761](https://arxiv.org/abs/2507.20761) also cites an unpublished draft by I. Jack and H. Osborn that determines it directly. Five coefficients vanish at five loops and 75 at six.

A mark is an internal vertex v. Momentum p enters at an end a and leaves at v, and Z<sub>a,v</sub> = Σ<sub>r</sub> z<sup>[r]</sup><sub>a,v</sub>/ε<sup>r</sup> is the counterterm of this graph in minimal subtraction. Vertex 1 is the end of leg j and vertex 2L the end of leg i. The coefficient follows from the simple poles as υ = ¼ Σ<sub>v</sub>(z<sup>[1]</sup><sub>1,v</sub> − z<sup>[1]</sup><sub>2L,v</sub>). The quarter is the φ⁴ atlas's half times k = ½, the scaling of the bare coupling in λ<sub>0</sub> = μ<sup>ε/2</sup>(λ + …).

At five and six loops the sum over v can be done before any integral. The L-loop integrals cancel in it, and only counterterm graphs with at most L − 1 loops remain. The six-loop coefficients are known only in this form. For them the details pane shows the poles of the sum Δ = Σ<sub>v</sub>(Z<sub>j,v</sub> − Z<sub>i,v</sub>). Here p enters at the end of leg j or of leg i, and υ is a quarter of the simple pole.

The values pass these tests:

- They satisfy all gradient-flow conditions. With β and the lower υ inserted, these are 1, 10, 98 and 1000 independent equations in d = 6 at three, four, five and six loops.
- Every power of log p² cancels in every coefficient.
- The conditions do not see every part of υ, so the integrals have a test of their own. All momentum-space identities with one scalar product connect them in a system of linear equations. All 7825 equations at five loops and all 42660 at six loops hold. They and the relations among the marks would show an error in a single integral. One six-loop integral is the exception, because no equation tests it. The conformal symmetry in six dimensions connects it with 12 other calculated integrals, and all of them agree.
- At three and four loops independent forms of the calculation agree. At five loops the 3152 rows of the marked pole tables are calculated on their own, 2597 of them in two ways. Their sums over v are the sums that the counterterm graphs give, at every pole order.

At three, four and five loops the marked pole table opens below the drawing, with one row for every Z<sub>a,v</sub>. Hovering a row rings the vertex a on the drawing and marks
the vertex v, and clicking the row keeps the mark. **Copy as LaTeX** gives a table as a `tabular`.

## The gradient-flow conditions

The [conditions page](https://andstergiou.github.io/phi3-graph-atlas/conditions.html) lists the
conditions for the RG flow to be gradient, T<sub>IJ</sub>B<sup>J</sup> = ∂<sub>I</sub>A, through
five loops. B is the vector field above, β corrected by υ. There are 1219 conditions, in d = 6
and in d = 6 − ε.

Each condition is a polynomial set to zero. A structure name such as V5.2 or D2.5 stands for the
β coefficient of that structure, normalised as everywhere in the atlas. A name such as Y5.23
stands for the υ coefficient υ<sup>(5)</sup><sub>23</sub>. The one-loop coefficients, V1.1 = 1
and D1.2 = −1/12, take their values and are not written. A condition can mix loop orders. G2.1,
the only one at two loops, reads

    V2.1 + 6 D2.5 + D2.6 = 0

The conditions are derived order by order in the covariant form of the gradient equation. At each
loop order only the metric and potential coefficients of that order are solved for. The lower ones
enter as the particular solutions with their free coefficients set to zero. Each condition is
reduced modulo the lower-loop conditions times monomials, so it carries no multiple of a lower one.

The three ansätze for T<sub>IJ</sub> are nested, as in the φ⁴ atlas: any T<sub>IJ</sub> (a
potential merely exists), the quasi-gradient form G<sub>IJ</sub> + ∂<sub>[I</sub>w<sub>J]</sub>
with G<sub>IJ</sub> symmetric, and gradient flow proper, a symmetric metric G<sub>IJ</sub>. Each
ansatz needs every condition of the ones above it, and d = 6 − ε needs every condition of d = 6.
The number of conditions each ansatz needs:

| loops | d = 6: any T<sub>IJ</sub> | quasi-gradient | gradient | d = 6 − ε: any T<sub>IJ</sub> | quasi-gradient | gradient |
| --- | --- | --- | --- | --- | --- | --- |
| 2 | 1 | 1 | 1 | 1 | 1 | 1 |
| 3 | 10 | 10 | 10 | 11 | 11 | 11 |
| 4 | 85 | 98 | 99 | 96 | 109 | 110 |
| 5 | 770 | 967 | 987 | 866 | 1076 | 1097 |
| 6 | 7913 | 10547 | 10794 | 8779 | 11623 | 11891 |

The six-loop row is counted, not listed. Written out as polynomials the six-loop conditions would run to millions of terms, since a five-loop condition already has a few hundred. From three loops on, d = 6 − ε adds the conditions of every lower order: at five loops 96 = 85 + 10 + 1 for any T<sub>IJ</sub>.

[arXiv:1507.02174](https://arxiv.org/abs/1507.02174) found the 1 and 10 conditions that any T<sub>IJ</sub> needs in d = 6 at two and three loops. [arXiv:2507.20761](https://arxiv.org/abs/2507.20761) found the one that d = 6 − ε adds at three loops.

Every condition holds for the MS-bar β and υ of the atlas. Without υ they fail from three loops on, so β alone is not gradient. Then 8, 92 and 897 conditions fail at three, four and five loops.

The conditions also say how far the gradient property fixes υ. With β and the lower υ inserted, the five-loop conditions constrain the 197 υ<sup>(5)</sup> with rank 98 in d = 6 and with rank 109 in d = 6 − ε, and they fix 14 of them individually. At six loops the equations constrain the 2206 υ<sup>(6)</sup> with rank 1000 in d = 6 and fix 149 of them individually.

The page filters the conditions by loop order, by the ansatz and dimension that need them, and by
coefficient or condition id (`V5.2`, `D2.5`, `Y5.23`, `G5.123`). Each coefficient in a condition
links to its structure in the atlas. In the atlas, the details pane of every coefficient through
five loops gives how many conditions it enters, how many of them each ansatz needs, which ones it
leads, and a link to them.

## Conventions

d = 6 − ε and λ₀ = μ^(ε/2)(λ + Z-poles), so β̂ = −(ε/2)λ + β, and an L-loop 1/ε residue
a₁ gives β<sub>L</sub> = L·a₁. The loop factor is absorbed into the real coupling λ
— Schnetz's convention — so the one-loop β is the triangle
λ<sub>iab</sub>λ<sub>jbc</sub>λ<sub>kca</sub> with coefficient 1 (V1.1), and
γ<sub>φ</sub> = −(1/12) λ<sub>iab</sub>λ<sub>jab</sub> at one loop (S1.1).

[arXiv:2507.20761](https://arxiv.org/abs/2507.20761) uses the usual coupling g = iλ, which
gives a relative (−1)<sup>L</sup>. With that taken into account, the two- and three-loop MS-bar
values there agree with this atlas structure by structure — all 3 + 17 vertex
structures and all 2 + 9 propagator structures.

## The data

The whole set is in [`phi3_atlas.json`](phi3_atlas.json) — 56.0 MB, 4.8 MB gzipped —
served next to the page, so it can be fetched directly:

```
curl -O https://andstergiou.github.io/phi3-graph-atlas/phi3_atlas.json
```

It holds all loop orders in one document:

| key | contents |
| --- | --- |
| `note`, `source` | conventions, provenance, licence |
| `loops`, `counts` | 1…6, and the structure counts per loop order |
| `structures` | one record each: `id`, `L`, `kind`, `num`, `edges`, `ext`, `stab`, `orbit`, `aut`, `prim`, `On`, `tensor`, `graph`, `onepi`, `vr`, `fac`, `sym`, `comp` |
| `beta`, `beta_z`, `Z_lambda` | vertex-structure expressions, keyed by structure id |
| `mass_terms` | the terms of γ<sub>m²</sub>, a list for each vertex structure that gives any, keyed by structure id |
| `Zphi_minus_half`, `gamma_phi`, `gamma_phi_On` | propagator-structure expressions, keyed by structure id (`gamma_phi_On`: both orientations, percolation factor included) |
| `upsilon_index` | for the 2422 structures that carry υ: the m of υ<sup>(L)</sup><sub>m</sub> |
| `upsilon`, `upsilon_z` | υ<sup>(L)</sup><sub>m</sub> in the f-alphabet and in zeta notation, keyed by structure id |
| `upsilon_poles` | the marked pole tables at three to five loops |
| `upsilon_dZ` | at six loops: the poles [z<sup>[6]</sup>, …, z<sup>[1]</sup>] of Δ in zeta notation |

Expressions are sympy-readable strings in `n` (the number of Potts states) and `epsilon`; `id` is unique across loop
orders and is the registry number the atlas displays. Two reducibility flags travel with each structure:
`vr` is the raw topology (the internal graph has a cut vertex), and `fac` is what the
"non-factorisable only" filter hides, so the same cut can be made on the data:
`[s for s in d['structures'] if not s['fac']]`. Propagator structures
also carry `sym`, true when the graph is symmetric under exchanging its two external legs. Every structure carries `aut`,
the |Aut| above (its symmetry factor is `1/aut`), and `prim`, the primitive flag. The file is written compact rather than
indented — at this size indenting would add 26 MB — but it parses identically.

Each term in `mass_terms` has `vertex` (the registry vertex that becomes m²), `ext` (the two external vertices that stay, leg i first), `tensor` (with `M^{ab}` for m²<sub>ab</sub>), `orbit` (2 if it comes with i ↔ j, else 1), and the percolation factors `On` (singlet) and `On_traceless`. Its coefficient is `beta` of the same id.

Each entry of `upsilon_poles` has `labels` (registry vertex → number in the table), `orders`
(the pole orders, highest first) and `rows`. A row `[a, v, z^[orders[0]], …, z^[1]]` holds the
coefficients of Z<sub>a,v</sub> in zeta notation, in the coupling of this atlas.

The conditions are in [`phi3_gradient.json`](phi3_gradient.json), 5.7 MB, 1.2 MB gzipped:

| key | contents |
| --- | --- |
| `note`, `source` | conventions, provenance, licence |
| `counts` | per loop order, the number of conditions each ansatz needs in `d=6` and in `d=6-eps` |
| `first_needed` | per loop order, the number new at each level |
| `names` | structure id → atlas name (`Y5.23` is υ<sup>(5)</sup><sub>23</sub>) |
| `conditions` | one record each: `id`, `L`, `first_needed_by` (the weakest ansatz that needs it: `general` for any T<sub>IJ</sub>, `quasi-gradient` or `gradient`), `eps_only` (true when only d = 6 − ε needs it) and `terms` |

A term is `[coefficient, [ids]]`, with the coefficient a rational number as a string. A vertex id
stands for the β coefficient of that structure and a propagator id for its υ coefficient.

```python
import json, sympy
d = json.load(open('phi3_atlas.json'))
v11 = next(s for s in d['structures'] if s['num'] == 'V1.1')
print(d['beta'][str(v11['id'])])                  # 1, the one-loop triangle
for t in d['mass_terms'][str(v11['id'])]:
    print(t['tensor'], '|', t['On'], '|', t['On_traceless'])
# L^{iab} L^{jac} M^{bc} | n**3 - 2*n**2 | -n**2
print(sympy.sympify(d['gamma_phi_On']['14524']))  # S1.1 reduced, in n: -n**2*(n - 2)/12
print(d['upsilon']['14531'])                      # -137/10368, upsilon^(3)_1 of S3.5
g = json.load(open('phi3_gradient.json'))
c = next(c for c in g['conditions'] if c['id'] == 'G2.1')
print([(q, [g['names'][str(f)] for f in fs]) for q, fs in c['terms']])
# [('1', ['V2.1']), ('6', ['D2.5']), ('1', ['D2.6'])]
```

## Transcendentals: the f-alphabet

The coefficients are written in Schnetz's f-alphabet in Lyndon polynomial normal form;
`beta_z` carries the same numbers in the zeta notation. Powers of π appear directly in
both. Through six loops only these occur:

| symbol | value | first appears |
| --- | --- | --- |
| `f_3`, `f_5`, `f_7`, `f_9` | ζ(3), ζ(5), ζ(7), ζ(9) | 3, 4, 5, 6 loops |
| `f_3_5` | ζ(3)ζ(5) + ζ(5,3)/5 | 6 loops |

In `beta_z`: `z3`…`z9` are ζ(3)…ζ(9), and `z3z5` is the irreducible ζ(5,3). Only
Lyndon words appear as generators, so words like `f_3_3` are never written — the
shuffle algebra is the polynomial algebra on the Lyndon words, and `f_3_3 = f_3²/2`,
`f_5_3 = f_3 f_5 − f_3_5 = −ζ(5,3)/5`. Squares therefore appear as ordinary monomials
(`f_3**2`).

The heaviest f-word in β at L loops is weight 2L − 3: 3, 5, 7, 9 at L = 3…6. The
level-6 letters, √3, i and Period[7,11] that the φ⁴ atlas carries at seven loops do
not appear here.

## Provenance and citation

The graph ordering and the input data come from Oliver Schnetz's Maple package
[HyperlogProcedures](https://github.com/oliverschnetz/HyperlogProcedures), version 0.8.
The β and γ coefficients displayed here were not copied from the package: they were
extracted by **Claude Fable 5.1** with an independent Python implementation of the forest
formula, and checked against Schnetz's published results. The integrals behind β and γ were
not recomputed by AI.

The terms of the mass anomalous dimension were derived and checked by **Claude Opus 5.6**.

The calculation of υ, with its marked pole tables, was performed by **Claude Opus 5.5** at three and four loops, by **Claude Opus 5.5** and **Claude Opus 5.6** at five loops, and by **Claude Opus 5.6** at six loops. The integrals were evaluated with the `TwoPoint` procedure of HyperlogProcedures or taken from Schnetz's published list of φ³ two- and three-point functions. Where `TwoPoint` fails, exact reductions with integration by parts replace them. The gradient-flow conditions were derived by **Claude Opus 5.5** and checked by **Claude Opus 5.5** and **Claude Opus 5.6**. The checks are an independent order-by-order solution of the gradient equation, a comparison with the published conditions at two and three loops, and a test with the MS-bar β and υ.

If you use this atlas, please cite Schnetz's work alongside it:

- O. Schnetz, *φ³ theory at six loops*, [arXiv:2505.15485](https://arxiv.org/abs/2505.15485).
- O. Schnetz, *HyperlogProcedures*, version 0.8 (2025),
  <https://github.com/oliverschnetz/HyperlogProcedures>.

Also consider citing:

- J. A. Gracey, I. Jack and C. Poole, *The a-function in six dimensions*, [arXiv:1507.02174](https://arxiv.org/abs/1507.02174), for υ at three loops and for the gradient-flow conditions at two and three loops.
- L. Benfatto and O. Zanusso, *Gradient properties of φ³ in d = 6 − ε*, [arXiv:2507.20761](https://arxiv.org/abs/2507.20761), for the additional condition in d = 6 − ε and for the two- and three-loop results this atlas is checked against.

No HyperlogProcedures code is redistributed here. The package is offered under
GPL-3.0 on its repository (the 0.8 distribution itself ships no licence text); the
graph topologies shown in this atlas are re-encoded from its graph list, and the
numbers beside them are this project's own computation.

## How the page is built

The atlas page is generated from the results of the computation;
[`build.py`](build.py) is the whole of the difference between the generated file and
what is served: it adds a doctype and a UTF-8 charset, one header line giving the
provenance, a download link, and it writes the JSON export out of the page's own
inlined data. The page is otherwise self-contained — all data is inlined as JSON — and
loads only [d3](https://d3js.org/) 7.9.0 from cdnjs (ISC licence) and two families from
Google Fonts.

It is about 42 MB uncompressed, 5.1 MB over the wire.

The conditions page is built the same way, with the conditions inlined: 5.7 MB uncompressed,
1.3 MB over the wire. The atlas page fetches [`phi3_gradient.json`](phi3_gradient.json)
only when it first shows a coefficient's conditions.

## Licence

[CC BY 4.0](LICENSE) — reuse freely with attribution.

Andreas Stergiou
