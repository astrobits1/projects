---
layout: project
title: "Hydrogen Ψ-3D"
timespan: Jan 2026
areas:
  - Physics
summary: Computational evaluation of hydrogen electron wavefunction and generation of 3D Orbital Structures by sampling probability densities
---

## Motivation & Goal

Given the hydrogen electron wave function $\Psi_{n, l, m}(r, \theta, \phi)$ for quantum numbers $n$, $l$ and $m$. <br>
We know the probability density of finding an electron at a point is given by ${|\Psi(r, \theta, \phi)|}^2$

The probability density as a whole integrated over all of 3D volume integrates to 1 and regions with stronger densities highlight the orbital shape and geometry.

$$
\int_{0}^{2\pi} \int_{0}^{\pi} \int_{0}^{\infty} {|\Psi(r, \theta, \phi)|}^2 r^2 sin \phi \,dr \,d\phi \,d\theta = 1
$$

Thus, if we can sample these probability densities point wise and spherically plot them with their strength, we can get a sketch of the orbital shape and geometry for given quantum numbers $n$, $l$ and $m$.

Moreover, as an attempt to understand the mathematical composition of the wavefunction and the techniques and limitations of calculating closed form approximations, I attempted to evaluate the wavefunction from known closed form series expressions alone, without using any external libraries.

## Composition of the wavefunction

The wavefunction can be decomposed into two parts:
- <b>Radial</b>: $R_{n, l}(r)$ - Controlling how the waveform changes based on distance from origin $r$
- <b>Angular</b>: $Y_{l, m}(\theta, \phi)$ - Controlling how the waveform changes based on angular position in terms of polar ($\phi$) and azimuthal angle ($\theta$)

$$
\Psi_{n, l, m}(r, \theta, \phi) = R_{n, l}(r)Y_{l, m}(\theta, \phi)
$$
<hr>

### Radial Wavefunction

The radial wavefunction is given by:

$$
R_{n, l}(r) = -\left[\frac{(n - l - 1)!}{2n[(n+l)!]^3} \right] {\left( \frac{2}{na_0} \right)}^{l+3/2} r^l e^{-r/{na_0}} L_{n-l-1}^{2l+1}\left(\frac{2}{na_0}\right)

\qquad \text{(McQuarrie)}
$$

For $Z = 1$, as we are only concerned with hydrogen.

Where $L_n^{(\alpha)}$ is the <b>Associated Laguerre Polynomial</b>

#### Laguerre Polynomials

Laguerre Polynomials $L_n(x)$ are the polynomial solutions to the Laguerre differential equations with degree $n$ (non-negative).<br>
Associated Laguerre Polynomials are their generalized version for parameter $v=\alpha$ in the Laguerre differential equation. Their series closed form is given as:

$$
L_n^{(\alpha)}(x)=\sum_{i=0}^{n}\frac{1}{i!}\binom{n+\alpha}{n-i}(-x)^i
$$

Source: [Wolfram](https://mathworld.wolfram.com/AssociatedLaguerrePolynomial.html)
<hr>

### Angular Wavefunction

The angular wavefunction is given by:

$$
Y_{l, m}(\theta,\phi)=(-1)^m\sqrt{\frac{2l+1}{4\pi}\frac{(l-m)!}{(l+m)!}}\,P_l^m(\cos\theta)e^{im\phi}
\qquad \text{(McQuarrie)}
$$

For $Z=1$.

Where $P_l^m$ is the <b>Associated Legendre Polynomial</b>

#### Legendre Polynomials

Legendre Polynomials $P_l^m$, $P_l^{-m}$ are the polynomial solutions to the Legendre differential equations with $m \ge 0$.<br>
Associated Legendre Polynomials are their generalized version in Legendre differential equation. Their series closed form is given as:

$$
P_l^m(x)=(-1)^m\cdot 2^l\cdot(1-x^2)^{m/2}
\sum_{k=m}^{l}\frac{k!}{(k-m)!}\,x^{k-m}
\binom{l}{k}
\binom{\frac{l+k-1}{2}}{l}
$$

For negative m:

$$
P_l^{-m}=(-1)^m\frac{(l-m)!}{(l+m)!}P_l^m
$$

Source: [Wolfram](https://mathworld.wolfram.com/AssociatedLegendrePolynomial.html)

With these formulae, we have a complete mathematical expression to evaluate the wavefunction $\Psi$ for any $n$, $l$, $m$.

<hr>

## Normalization Checks

Both the radial and angular wavefunctions themselves when squared, should integrate to 1 in their respective domains. As they give us the probability density for the radial and the angular part. 

Integration to 1 ensures the normalization factors are correctly evaluated and acts as a check of the integrity of the expression.

$$
\int_0^\infty |R_{n, l}(r)|^2 r^2\,dr=1
$$

$$
\int_0^{2\pi}\int_0^\pi |Y_l^m(\theta,\phi)|^2
\sin\phi\,d\phi\,d\theta = 1
$$

## Linear Combination


For $|m| \ne 0$, we must take the linear combination of the wavefunctions for both $+m$ and $-m$ to get the wavefunction at that point. <br>
Moreover, for $m>0$ the intereference will be <i>constructive</i>, and for $m<0$ the interference will be <i>destructive</i>.

$$
\Psi_{\text{constructive}}(r, \theta, \phi) = \frac{1}{\sqrt{2}}\bigg(\Psi_{n, l, m}(r, \theta, \phi) + \Psi_{n, l, -m}(r, \theta, \phi)\bigg) \qquad m \gt 0
$$

$$
\Psi_{\text{destructive}}(r, \theta, \phi) = \frac{1}{\sqrt{2}}\bigg(\Psi_{n, l, m}(r, \theta, \phi) - \Psi_{n, l, -m}(r, \theta, \phi)\bigg) \qquad m \lt 0
$$

## Probability

Finally, the probability of finding the electron at a point can be given by:

$$
dP = |\Psi_{n, l, m}(r, \theta, \phi)|^2 r^2 sin\phi \,dr \,d\theta \,d\phi
$$

And, $\int dP = 1$

## Rendering

- The probability densities in space are sampled spherically with varying $\,dr$, $\,d\theta$ and $\,d\phi$ granularities based on the orbital being rendered to improve visualization.
- For every $\,dr$ increment, the probabilities are calculated for polar and azimuthal angles, until the probabilities add up to a sufficiently high number ($\gt 0.97$)
- Probabilities are then point wise normalized between $[0, 1]$ using <i>min-max normalization</i>:
$$
p_i = \frac{p_i - p_{\text{min}}}{p_{\text{max}}-p_{\text{min}}}
$$
- Points are given blue colour if $Re(\Psi) \gt 0$ and red if $Re(\Psi) \lt 0$. It represents the sign of the real valued wavefunction.
- There are two rendering modes:
    - Opaque: Points are plotted with no transparency, and blue or red gradient is assigned based on the normalized probability value across the entire blue or red channel. This gives a smooth render emphasizing the strength of areas.
    - Transparent: Points are plotted with fixed blue and red channel values but alpha (transparency) is varied based on the normalized probability values. This gives a more solid looking shaded render.
- Rendering was done using the `plotly` library.

## Results

The following renders were obtained for different quantum numbers:

| | | |
|:---:|:---:|:---:|
| <img src="{{ '/assets/images/projects/hydrogenpsi3d/1s.png' | relative_url }}" alt="1s orbital render" style="width: 100%; height: auto;"> | <img src="{{ '/assets/images/projects/hydrogenpsi3d/2pz.png' | relative_url }}" alt="2pz orbital render" style="width: 100%; height: auto;"> | <img src="{{ '/assets/images/projects/hydrogenpsi3d/3dxz.png' | relative_url }}" alt="3dxz orbital render" style="width: 100%; height: auto;"> |
| <img src="{{ '/assets/images/projects/hydrogenpsi3d/3dx2y2.png' | relative_url }}" alt="3dx2y2 orbital render" style="width: 100%; height: auto;"> | <img src="{{ '/assets/images/projects/hydrogenpsi3d/4f1.png' | relative_url }}" alt="4f1 orbital render" style="width: 100%; height: auto;"> | <img src="{{ '/assets/images/projects/hydrogenpsi3d/4f3.png' | relative_url }}" alt="4f3 orbital render" style="width: 100%; height: auto;"> |
| <img src="{{ '/assets/images/projects/hydrogenpsi3d/5g2.png' | relative_url }}" alt="5g2 orbital render" style="width: 100%; height: auto;"> | <img src="{{ '/assets/images/projects/hydrogenpsi3d/5g4.png' | relative_url }}" alt="5g4 orbital render" style="width: 100%; height: auto;"> | <img src="{{ '/assets/images/projects/hydrogenpsi3d/5g5.png' | relative_url }}" alt="5g5 orbital render" style="width: 100%; height: auto;"> |
| <img src="{{ '/assets/images/projects/hydrogenpsi3d/op1.png' | relative_url }}" alt="Opaque render 1" style="width: 100%; height: auto;"> | <img src="{{ '/assets/images/projects/hydrogenpsi3d/op2.png' | relative_url }}" alt="Opaque render 2" style="width: 100%; height: auto;"> | <img src="{{ '/assets/images/projects/hydrogenpsi3d/op3.png' | relative_url }}" alt="Opaque render 3" style="width: 100%; height: auto;"> |

#### Bonus: Hypothetical higher orbital render (10l)

| | | |
|:---:|:---:|:---:|
| <img src="{{ '/assets/images/projects/hydrogenpsi3d/10l6.png' | relative_url }}" alt="10l6 orbital render" style="width: 100%; height: auto;"> | <img src="{{ '/assets/images/projects/hydrogenpsi3d/10l7.png' | relative_url }}" alt="10l7 orbital render" style="width: 100%; height: auto;"> | <img src="{{ '/assets/images/projects/hydrogenpsi3d/op4.png' | relative_url }}" alt="Opaque render 4" style="width: 100%; height: auto;"> |

## References

- MIT OpenCourseWare
    - [Radial Wavefunction](https://ocw.mit.edu/courses/5-73-quantum-mechanics-i-fall-2018/deeb48a91ae2ee6ff73a694a70d3d563_MIT5_73F18_Lec28.pdf)
    - [Angular Wavefunction](https://ocw.mit.edu/courses/6-974-fundamentals-of-photonics-quantum-electronics-spring-2006/8a3eb732190cc7fc2520fa122bed8dcd_hydrogen_atom.pdf)
- Wolfram
    - [Associated Laguerre Polynomials](https://mathworld.wolfram.com/AssociatedLaguerrePolynomial.html)
    - [Associated Legendre Polynomials](https://mathworld.wolfram.com/AssociatedLegendrePolynomial.html)

## AI Usage Disclosure

- AI was used for understanding specifics used to make certain aspects of the project work (like linear combination).
- All code was hand authored.

## Source

Source code is available on [Github](https://github.com/astrobits1/hydrogen-psi3d)
