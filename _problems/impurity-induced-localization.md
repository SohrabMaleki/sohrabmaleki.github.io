---
title: Impurity-Induced Localization in a Tight-Binding Chain
date: 2026-12-11
topics: [Many-Body Physics, Green's Function]
teaser: How a single impurity in a chain leads to a localized bound state?
---


Consider an infinite one-dimensional tight-binding chain with a single impurity located at site $j=0$. The Hamiltonian is

$$
H=H_0+H_{\mathrm{imp}},
$$

where

$$
H_0=-t\sum_{j=-\infty}^{\infty}
\left(c_{j+1}^{\dagger}c_j+c_j^\dagger c_{j+1}\right),
$$

and

$$
H_{\mathrm{imp}}=Vc_0^\dagger c_0.
$$

Here, $t>0$ is the nearest-neighbor hopping amplitude, and $V$ is the impurity potential, which can be either positive or negative. Take the lattice spacing and $$\hbar$$ to be unity.

Define the retarded single-particle Green's functions

$$
G_{ij}^{(0)}(\omega)=
\left\langle i\left|
\frac{1}{\omega-H_0+i0^+}
\right|j\right\rangle,
$$

and

$$
G_{ij}(\omega)=
\left\langle i\left|
\frac{1}{\omega-H+i0^+}
\right|j\right\rangle.
$$

## (a) Unperturbed system

Diagonalize $$H_0$$ using a Fourier transformation and obtain its energy spectrum.

Calculate the local Green's function

$$
G_{00}^{(0)}(\omega)
$$

analytically, both inside and outside the energy band.

Calculate and plot the corresponding local spectral function,

$$
A_0^{(0)}(\omega)=
-\frac{1}{\pi}\operatorname{Im}
G_{00}^{(0)}(\omega).
$$

Discuss its behavior near the band edges.

## (b) Green's function in the presence of the impurity

Using the definitions of $$G$$ and $$G^{(0)}$$, derive the Dyson equation

$$
G=G^{(0)}+G^{(0)}H_{\mathrm{imp}}G.
$$

Obtain an exact expression for $$G_{ij}(\omega)$$ in terms of the unperturbed Green's functions.

In particular, calculate the local Green's function at the impurity site,

$$
G_{00}(\omega).
$$

## (c) Emergence of a bound state

Investigate the poles of $$G_{00}(\omega)$$ outside the energy band of the unperturbed Hamiltonian.

- Under what conditions does a bound state appear?
- Determine its energy $$E_b$$ as a function of $$V$$.
- Is there a minimum impurity strength required for a bound state to exist?
- What is the physical difference between attractive and repulsive impurities?

Plot $$E_b/t$$ as a function of $$V/t$$, indicating the original energy band.

## (d) Spatial structure of the bound state

Using the Lehmann representation,

$$
G_{ij}(\omega)=
\sum_\alpha
\frac{
\langle i|\alpha\rangle
\langle\alpha|j\rangle
}{
\omega-E_\alpha+i0^+
},
$$

extract the normalized wave function

$$
\psi_b(j)=\langle j|\psi_b\rangle
$$

associated with the isolated pole.

Investigate whether the state is exponentially localized,

$$
|\psi_b(j)|\propto e^{-|j|/\xi},
$$

and determine the localization length $$\xi$$ as a function of $$V/t$$.

Plot the probability distribution $$\lvert\psi_b(j)\rvert$$ for several impurity strengths.

Compare the wave functions corresponding to attractive and repulsive impurities.

## (e) Redistribution of spectral weight

Calculate the local spectral function at the impurity site,

$$
A_0(\omega)=
-\frac{1}{\pi}\operatorname{Im}G_{00}(\omega).
$$

Separate the continuum and bound-state contributions:

$$
A_0(\omega)=A_{\mathrm{cont}}(\omega)
+Z_b\delta(\omega-E_b).
$$

Calculate the spectral weight $$Z_b$$ associated with the bound state.

Verify the spectral sum rule

$$
\int_{-\infty}^{\infty}A_0(\omega)\,d\omega=1.
$$

Plot the continuum contribution and investigate how spectral weight is transferred from the continuum to the bound state as $$\lvert V\rvert$$ increases.

## (f) Limiting cases

Investigate the weak- and strong-impurity limits,

$$
|V|\ll t,\qquad |V|\gg t.
$$

Obtain the leading-order behavior of:

- The bound-state energy $$E_b$$.
- The localization length $$\xi$$.
- The spectral weight $$Z_b$$.

Explain the physical meaning of these limits.

## (g) Optional: The role of dimensionality

Repeat the bound-state analysis for a two-dimensional square lattice and a three-dimensional simple cubic lattice, with dispersions

$$
\epsilon_{\mathbf{k}}^{(2D)}
=-2t(\cos k_x+\cos k_y),
$$

and

$$
\epsilon_{\mathbf{k}}^{(3D)}
=-2t(\cos k_x+\cos k_y+\cos k_z).
$$

Investigate whether an arbitrarily weak impurity can produce a bound state in each dimension.

Relate the existence of bound states to the behavior of the unperturbed density of states near the band edges.
