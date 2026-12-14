# Cyclotomic periods and special values

**Kenan Jiang** · Two companion preprints · [Mathematics collection](https://github.com/LabmemJiang/math#number-theory)

## 1. Kummer moments on punctured lines and the algebraic independence of even beta and odd zeta values

[Paper · 13 pages](cyclotomic-moments/main.pdf) · [LaTeX](cyclotomic-moments/main.tex) · [Finite checks](cyclotomic-moments/verify.py)

The first paper computes how a Galois action changes a polylogarithm coordinate of an ordinary path comparison matrix. Section 5 treats π, Catalan's constant and ζ(3) using a matrix of dimension 46 and two covers of degree 25. Sections 6–8 give the translation formula and apply it to all positive even beta values and odd zeta values above one.

## 2. Noncritical Dirichlet values, relative algebraic independence and ranks of Hurwitz zeta values

[Paper · 15 pages](cyclotomic-dirichlet/main.pdf) · [LaTeX](cyclotomic-dirichlet/main.tex) · [Finite checks](cyclotomic-dirichlet/verify.py)

The second paper uses Proposition 6.1 and Lemmas 6.2 and 8.1 of the first paper. It combines the translation formula with [cyclotomic regulator results](https://doi.org/10.4171/DM/37-5) to treat noncritical primitive Dirichlet values. Section 5 addresses the strong Chowla–Milnor conjecture and ranks across moduli. Sections 6–7 treat Diophantine approximation.

## Path comparison and approximation

Both papers use [polynomial stability for path matrices](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/OAI/NumberTheory/Transcendence/MixedTate/LoopD/Qual.lean#L24-L32) and the accompanying path results. The quantitative results in the second paper also use the [subspace theorem for curve periods](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/OAI/NumberTheory/Transcendence/CurvePeriods/ApproximationAndSubspace.lean#L170-L187).

## Reproduce the finite checks

Run from the repository root with Python 3.10 or later. Both scripts use only the standard library. They check finite identities, residues and ranks.

~~~sh
python -B -I cyclotomic-moments/verify.py
python -B -I cyclotomic-dirichlet/verify.py
~~~

## Build a paper

From either paper directory, run the following command twice with TeX Live. Replace `OUTPUT_DIRECTORY` with a separate existing directory outside the repository for each paper.

~~~sh
pdflatex -interaction=nonstopmode -halt-on-error -output-directory=OUTPUT_DIRECTORY main.tex
~~~
