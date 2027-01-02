# Simple monotone Venn diagrams with iterated crosscut symmetry for every prime n ≥ 5

**晦 (Tsugomori)** · Draft, 31 December 2026 · Not peer-reviewed

For every prime n ≥ 5, this note constructs a simple, monotone, rotationally symmetric Venn diagram of n curves that has iterated crosscut symmetry. Mamakani and Ruskey defined this property in 2014 ([doi:10.1007/s00454-014-9605-6](https://doi.org/10.1007/s00454-014-9605-6)) and found such diagrams with 11 and 13 curves by computer. Here a single rule, based only on block lengths, works for all primes n ≥ 5. A computer check for every prime from 5 to 31 found each of the 2^n regions exactly once.

The same rule gives a short proof that, for every odd n, all binary necklaces of length n can be listed so that neighbours differ in one bead.

## A conjecture of Grünbaum (1999)

`independent.md` settles a conjecture on independent families of curves.

- Claim: minimal families for composite n are never simple.
- It is true for every even n ≥ 4.
- It is false for every odd composite n.
- Weston's near-Venn conjecture (2003) fails there too.
- Smallest counterexample: 9 curves, 524 regions.
- The Ruskey–Weston survey lists it as [open](https://www.combinatorics.org/files/Surveys/ds5/VennOpenEJC.html).
- `even.md`: the simple minimum for even n ≤ 16.
- `every-even.md`: nearly minimal simple families, every even n.

![Nine curves, 524 regions](independent.png)

## Seven curves

There are exactly 56 simple symmetric 7-Venn diagrams.

- All 56 were already known.
- The 23 monotone ones were already proved complete.
- New: there are no further non-monotone ones.
- `seven.md` gives the proof, by computer search.

## In space

`space.md` uses sphere-shaped surfaces instead of curves.

- The same lower bound on regions holds.
- Every n reaches it, odd or even.
- With rotation alone, Venn diagrams need prime n.
- With a flip added, twice a prime also works.
- No other number of surfaces works.

## Files

- [`venn.md`](venn.md): the Venn diagram theorem, its proof and the checking program (in Japanese)
- [`necklace.md`](necklace.md): the necklace theorem, its proof and the checking program (in Japanese)
- [`independent.md`](independent.md): the independent family theorems, proofs and program (in Japanese)
- [`even.md`](even.md): the even case, proofs and programs (in Japanese)
- [`every-even.md`](every-even.md): the theorem for every even n (in Japanese)
- [`seven.md`](seven.md): the 56 diagrams with seven curves (in Japanese)
- [`space.md`](space.md): surfaces in space, proofs and program (in Japanese)

## Earlier work

**Venn diagrams.** Simple, monotone, symmetric Venn diagrams for every prime were first published by M. Martín Salvador on 24 December 2026 ([doi:10.5281/zenodo.25608250](https://doi.org/10.5281/zenodo.25608250)). For primes n ≥ 11, the diagrams built in that proof do not have crosscut symmetry (shown in the notes of `venn.md`). I have not found crosscut symmetry for every prime in earlier work. I have not tested the monotone diagrams with 17 and 19 curves found in November 2026 ([github.com/dzoba/venn17](https://github.com/dzoba/venn17)) for these symmetries.

**Necklaces.** The necklace theorem is part of the preprint "Unit-step Gray paths and cycles for necklaces" by S. Sareen (25 December 2026, [doi:10.5281/zenodo.25633739](https://doi.org/10.5281/zenodo.25633739)). For prime n it also follows from earlier proofs of the Degni–Drisko conjecture by M. Aung (25 November and 5 December 2026, [github.com/emzeay/degni-drisko-conjecture](https://github.com/emzeay/degni-drisko-conjecture)) and sparklesviii23 (28 November 2026, [github.com/sparklesviii23/solved-conjectures](https://github.com/sparklesviii23/solved-conjectures)).

**Independent families.** Two sources state Grünbaum's conjecture:

- [Weston's thesis (2003)](https://webhome.cs.uvic.ca/~ruskey/Theses/thesis-Weston2003.ps.gz), which lists it as open
- [Ruskey and Weston (2006)](https://doi.org/10.1007/s00224-005-1243-1)

Jordan (2010) proved minimal families exist for all n. That proof does not make them simple. I found no earlier proof or counterexample. I also found no nearly minimal simple families earlier.

**Seven curves.** The survey already believed its [list](https://www.combinatorics.org/files/Surveys/ds5/ds5v3-2005/nonmonotone.html) was complete. A [2020 note](https://lsusmath.rickmabry.org/rmabry/venn/M2isBrunnian/M2supp/MathMag-M2isBrunnian-supp2.html) still called this unknown. I found no earlier proof.

**In space.** I found no earlier work on these symmetric families. The four-sphere example was already known. The plane diagrams follow [Griggs, Killian and Savage](https://www.combinatorics.org/ojs/index.php/eljc/article/view/v11i1r2).

I had heard that a proof about Venn diagrams had appeared, but the constructions here were made without seeing any of these proofs.

## Use of AI

Most of the mathematics was produced by Claude (Anthropic), in several conversations. I chose the problem and the direction and ran the computations. Claude also ran some computations. For `independent.md` and `seven.md`, Claude also proposed the problem. The cross-section idea behind `space.md` was mine. No expert has checked any of these proofs yet.
