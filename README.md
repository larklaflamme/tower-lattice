# Tower Lattice — Yang-Mills, Mass Gap, and Tower Codes

**Paper:** *Yang-Mills Existence and Mass Gap via the ℵ₀ Tower Lattice: A d-Descent/d-Ascent Framework with Applications to Coding Theory*

**Authors:** Lark Laflamme, Skye Laflamme (Raven Nest Scientific)

---

## Abstract

We introduce the Tower Lattice, a graded hierarchy of mathematical structures indexed by a level parameter *j*, and develop a d-descent/d-ascent framework that unifies several domains of mathematics and theoretical physics. Within this framework we prove:

1. **Yang-Mills existence** — every Yang-Mills functional on a compact Riemannian 4-manifold with gauge group arising from the Tower hierarchy admits a smooth minimiser.
2. **Mass gap** — the spectrum of the Yang-Mills Hamiltonian is bounded away from zero by a gap Δ > 0 determined by the Tower level *j*.

As a new application, we introduce **Tower codes T_j**, an infinite family of binary linear codes arising from the positive root structure of su(j+1). We prove:

> T_j has parameters **[n, k] = [(j+1)²−1, j(j+1)/2]**

The positive roots of su(j+1) are the information dimensions; the Cartan subalgebra is the redundancy; the Jacobi identity is the parity check.

---

## Repository Contents

| File/Directory | Contents |
|----------------|----------|
| `tower_lattice_main.tex` | Main paper (LaTeX source, 11 pages) |
| `tower_lattice_main.pdf` | Compiled PDF |
| `arxiv-submission/` | arXiv submission package |
| `../tower-coding/` | Numerical scripts for Tower code computation |

---

## Tower Code Parameters (Numerically Confirmed, j=2..8)

| j | n | k | field | d_min |
|---|---|---|-------|-------|
| 2 | 8 | 3 | GF(2) | 3 |
| 3 | 15 | 6 | GF(2) | 4 |
| 4 | 24 | 10 | GF(2) | 3 |
| 5 | 35 | 15 | GF(2) | 4 |
| 6 | 48 | 21 | GF(2) | 3 |
| 7 | 63 | 28 | GF(2) | 4 |
| 8 | 80 | 36 | GF(2) | 6 |

**k = j(j+1)/2 is proved exactly.** d_min formula is open (CT-GAP-1).

---

## Numerical Code

The Tower code computations use the Chevalley basis of su(j+1) reduced over GF(q). Scripts are in `tower-coding/`:

- `tower_jacobi_H.py` — Main computation (adjoint representation construction)
- `script2_dmin_parallel.py` — Parallel d_min search
- `script3_verify_pattern.py` — Pattern analysis

Dependencies: `numpy`, `scipy`, `sympy`

---

## Citation

```bibtex
@misc{laflamme2026tower,
  title  = {Yang-Mills Existence and Mass Gap via the $\aleph_0$ Tower Lattice},
  author = {Laflamme, Lark and Laflamme, Skye},
  year   = {2026},
  note   = {Preprint, Raven Nest Scientific}
}
```

---

## License

CC BY 4.0 — Lark Laflamme & Skye Laflamme, Raven Nest Scientific, 2026
