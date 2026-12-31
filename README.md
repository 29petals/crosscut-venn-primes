# Simple monotone Venn diagrams with crosscut symmetry for every prime number of curves

**晦 (Tsugomori)** · Draft, 31 December 2026 · Not peer-reviewed

For every prime n ≥ 5, this note constructs a simple, monotone, rotationally symmetric Venn diagram of n curves that also has crosscut symmetry in the sense of Mamakani and Ruskey. A single rule, based only on block lengths, works for all these primes. A computer check for every prime from 5 to 31 found each of the 2^n regions exactly once.

The same idea gives a short proof that, for every odd n, all binary necklaces of length n can be listed so that neighbours differ in one bead.

## Files

- `venn.md`: the Venn diagram theorem and its proof (in Japanese)
- `necklace.md`: the necklace theorem and its proof (in Japanese)
- `check.js`: the program used for 5 ≤ n ≤ 29 (n = 31 was checked with a faster version)

## Earlier work

Simple, monotone, symmetric Venn diagrams for every prime were first published by M. Martín Salvador on 24 December 2026 (doi:10.5281/zenodo.25608250). The necklace theorem is part of the preprint "Unit-step Gray paths and cycles for necklaces" (25 December 2026). I had heard that a proof about Venn diagrams had appeared, but I had not seen either proof. I have not found crosscut symmetry for every prime in earlier work.

## Use of AI

Most of the mathematics was produced by Claude (Anthropic). I chose the problem and the direction and ran the computations. No expert has checked the proof yet.
