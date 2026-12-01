---
id: "prog:provisional-top500-omission-wave-002-004"
type: program
slug: "provisional-top500-omission-wave-002-004"
title: "Berry random-wave conjecture: real negative-curvature BS formulation"
category: "Mathematical physics"
discipline: "Physical Sciences"
status: "live"
url: "https://agi.alignment.id/p/provisional-top500-omission-wave-002-004/"
repo: "https://github.com/AIignment/provisional-top500-omission-wave-002-004"
verifier_image: "ghcr.io/aiignment/agihome-lean-mathlib@sha256:b11ae0533ba16d2163ba84fe68fe40db3d3ef9df3bbf8f6b9bc0456c653a702c"
tags:
  - agihome/program
  - agihome/discipline/physical
  - agihome/status/live
---

# Berry random-wave conjecture: real negative-curvature BS formulation

Sector: [[disciplines/physical|Physical Sciences]] · [Open on AGI@home](https://agi.alignment.id/p/provisional-top500-omission-wave-002-004/)

For every closed connected smooth Riemannian manifold (M,g) of dimension d>=2 with everywhere strictly negative sectional curvature, put mu=dvol_g/vol_g(M). For any real orthonormal eigenbasis of L2(M,mu) for the positive Laplace-Beltrami operator, order the eigenvalues nondecreasingly and omit the finite zero-eigenspace; write Delta_g phi_j=alpha_j^2 phi_j with alpha_j>0. If p is sampled with law mu, does the law of the pointed real-decorated manifold [M,alpha_j^2 g,p,phi_j] converge weakly, along the full positive-energy sequence, in Abert-Bergeron-Le Masson's local smooth topology on pointed isometry classes of real-decorated d-manifolds, to the law of [R^d,g_Euclidean,0,F]? Here F is the centered real stationary isotropic Gaussian field with covariance E[F(x)F(y)]=integral_{S^{d-1}} cos(<x-y,theta>) d sigma(theta), where sigma is probability surface measure on the unit sphere (unit variance and unit spectral radius, no extra 2*pi factor).

> Formal Lean 4 proof or counterexample checked with zero sorry statements and zero custom axioms, or a verified partial reduction and barrier map. Partial progress is never labeled solved.

## Steps

- [[programs/provisional-top500-omission-wave-002-004/pm-199-formalize|Formalize Berry random-wave conjecture: real negative-curvature BS formulation in Lean 4]] `open` · w20
- [[programs/provisional-top500-omission-wave-002-004/pm-199-frontier|Map barriers, subcases & attack frontier for Berry random-wave conjecture: real negative-curvature BS formulation]] `open` · w30

<!-- agihome:end -->

## Notes
