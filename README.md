# Pure-Mathematics-Research

Formal mathematical research in complex analysis, analytic number theory, functional operators, and modular arithmetic. Research papers by **Lenin Raúl Cuellar García** — Independent Researcher (ORCID: [0009-0005-8275-1514](https://orcid.org) | Email: `leninraulcuellar2013@gmail.com`).

Welcome to the official repository of formal mathematical papers introducing new integral operators, exact analytical representations, asymptotic regularizations, and modular invariance theorems across pure and applied mathematics, with direct transferability to numerical analysis, signal processing, continuum mechanics, and computational arithmetic.

---

## 📚 Published & Preprint Papers (Zenodo Open Access)

### 1. Non-Conformal Torsion & Hadamard Regularization in the Complex Plane
* **English Title:** On Integral Regularization and Asymptotic Regimes of a Non-Conformal Torsion Functional in the Complex Plane
* **Spanish Title:** Sobre la regularización integral y los regímenes asintóticos de un funcional de torsión no-conforme en el plano complejo
* **MSC 2020:** `30C62`, `30G20`, `32A26`, `53A05`
* **Key Result:** Introduces the *Cauchy-Beltrami Singular Torsion Functional* (\(\mathcal{T}_\alpha\)) coupling Wirtinger derivatives with a radial singular kernel \(\vert{}z - w\vert{}^{-\alpha}\) for \(\alpha \in (0, 2)\), establishes an exact boundary reduction via the complex Stokes-Green theorem, derives logarithmically weighted integral identities by parametric differentiation, and isolates the finite *Hadamard Renormalized Torsion* (\(\mathcal{T}_{\mathrm{Had}}\)) after subtracting the simple pole residue \(-2\pi g(w)\) at the critical threshold \(\alpha \to 2^-\).
* **Links:** `[Pending Zenodo DOI]` | [English PDF](pdf/cauchy-beltrami-torsion-en.pdf) | [Spanish PDF](pdf/torsion-cauchy-beltrami-es.pdf)

### 2. The Sigma Integral Operator & Non-Contractive Partition Refinement
* **English Title:** On the Sigma Integral Operator: Dynamic Partition Refinement without Scalar Contraction
* **Spanish Title:** Sobre el Operador Integral Sigma: Refinamiento Dinámico de Particiones sin Contracción Escalar
* **MSC 2020:** `26A42`, `28A25`, `46E15`, `06B23`
* **Key Result:** Defines the non-contractive *Sigma Integral* operator (\(\int_a^b\) / \(\sum_a^b\)) over \(\mathcal{B}([a, b])\), preserving full discretization trajectories across temporal cascades \(t_i \to \infty\) via lattice suprema \(\mathcal{Q}_{t_i} = \mathcal{P}_{t_{i-1}} \vee \mathcal{P}_{t_i}\). Proves via elementary number theory that the exact number of internal transition cuts between uniform partitions of orders \(n_1, n_2\) is \(\kappa = n_1 + n_2 - \gcd(n_1, n_2) - 1\), establishes uniform \(\ell^1\)-boundedness \(\le (b - a)\Vert{}f\Vert{}_\infty\), bounds pulse morphism trace discrepancy via local Darboux oscillation, and proves asymptotic convergence to the classical Riemann integral under \(\operatorname{Tr}\).
* **Links:** `[Pending Zenodo DOI]` | [Spanish PDF](pdf/operador-integral-sigma-es.pdf)

### 3. Integral Reduction of a Prime-Power Weighted Dirichlet Series
* **English Title:** On the Integral Reduction of a Prime-Power Weighted Dirichlet Series
* **Spanish Title:** Sobre la reducción integral de una serie de Dirichlet ponderada por potencias de primos
* **MSC 2020:** `11M41`, `11A25`, `11M06`, `33B30`
* **Key Result:** Establishes an exact integral representation in \(\Re(s) > 1\) for Dirichlet series modulated by prime multiplicity \((\Omega(n))^\alpha\) in the denominator, linking discrete arithmetic sums to zero-order polylogarithmic operators \(\operatorname{Li}_0(p^{-s}e^{-t})\). Proves continuous interpolation between \(-\zeta'(s)/\zeta(s)\) as \(\alpha \to 0^+\), closed prime logarithmic sums at \(\alpha = 1\), and the prime zeta derivative \(-P'(s)\) as \(\alpha \to +\infty\), deriving an exact Euler-Mascheroni (\(\gamma\)) integral identity via parametric differentiation.
* **Links:** `[Pending Zenodo DOI]` | [English PDF](pdf/dirichlet-series-prime-power-en.pdf) | [Spanish PDF](pdf/serie-dirichlet-potencias-primos-es.pdf)

### 4. Modular Invariance of Polynomial Functions in Base \(m\)
* **English Title:** Modular Invariance of the Polynomial Function \(f(a, b) = ab \pm a \pm b\) in Base \(m\)
* **Spanish Title:** Invariancia modular de la función polinómica \(f(a, b) = ab \pm a \pm b\) en base \(m\)
* **MSC 2020:** `11A07`, `11A63`, `11Y16`
* **Key Result:** Demonstrates across four independent theorems for both positive and negative integer domains (\(a \in \mathbb{Z}_{\ge m}\) and \(a \in \mathbb{Z}_{\le -m}\)) that the base-\(m\) units residue of \(f(a, b) = ab \pm a \pm b\) depends exclusively on the initial remainder \(b \equiv \vert{}a\vert{} \pmod m\), establishing exact quadratic residue laws (\(b^2 \pm 2b\), \(b^2\), \(-b^2\), \(-b^2 \pm 2b\)) with applications to lightweight data-integrity check digits, ALU cycle optimization, and modular cryptography.
* **Links:** `[Pending Zenodo DOI]` | [Spanish PDF](pdf/invariancia-modular-base-m-es.pdf)

---

## 📁 Repository Structure

```text
Pure-Mathematics-Research/
├── README.md
├── LICENSE
├── pdf/
│   ├── cauchy-beltrami-torsion-en.pdf
│   ├── torsion-cauchy-beltrami-es.pdf
│   ├── operador-integral-sigma-es.pdf
│   ├── dirichlet-series-prime-power-en.pdf
│   ├── serie-dirichlet-potencias-primos-es.pdf
│   └── invariancia-modular-base-m-es.pdf
└── src/
    ├── cauchy-beltrami-torsion-en.tex
    ├── torsion-cauchy-beltrami-es.tex
    ├── operador-integral-sigma-es.tex
    ├── dirichlet-series-prime-power-en.tex
    ├── serie-dirichlet-potencias-primos-es.tex
    └── invariancia-modular-base-m-es.tex
```

---

## 🔗 Academic & Social Profiles

* **Author:** Lenin Raúl Cuellar García
* **Affiliation:** Independent Researcher
* **Email:** `leninraulcuellar2013@gmail.com`
* **ORCID:** [0009-0005-8275-1514](https://orcid.org)
* **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](https://creativecommons.org))
