# Maximum rational zero sets on weighted projective planes of weights (a, b, a+b)

**Austin Archuleta** · Working manuscript for mathematical review · Version 1

[Archived version](https://doi.org/10.5281/zenodo.25295438) · [Proof](#2-proof-of-theorem-a) · [Applications](#4-applications-to-weights-2-3-5) · [Companion note](COMPANION.md)

How many rational points can be zeros of a nonzero form of weighted degree $n(a+b)$? Theorem A gives the maximum for weights $(a,b,a+b)$ by counting zeros in two directions on a single chart. For weights $(2,3,5)$ and degree $30$, it gives $7q-4$ for every prime power $q\ge 5$.

## 1. Main result

Let $q$ be a prime power. Let $a,b\ge 2$ be coprime integers and put $c=a+b$. Give $S=\mathbb{F}_q[x,y,z]$ the grading

```math
\deg x=a,\quad \deg y=b,\quad \deg z=c.
```

Write $S_d$ for the span of all monomials of weighted degree $d$.

Let $X=\mathbb{P}(a,b,c)(\mathbb{F}_q)$ consist of the Frobenius-fixed classes of nonzero triples over $\overline{\mathbb{F}}_q$. The equivalence classes are the orbits of the following action for $\lambda\in\overline{\mathbb{F}}_q^{\times}$.

```math
(x,y,z)\longmapsto (\lambda^a x,\lambda^b y,\lambda^c z).
```

Write $Z(F)$ for the number of distinct points of $X$ where $F$ vanishes. Homogeneity makes this independent of the representatives. When $S_d\ne 0$, we follow [Aubry et al., §1.1, pp. 2–3](https://arxiv.org/pdf/1706.03050#page=3) and define

```math
e_q(d;a,b,c)=\max_{0\ne F\in S_d} Z(F).
```

### Theorem A

**Maximum.** For every integer $n\ge 1$, put $m=\min(q,n-1)$. Then

```math
e_q(nc;a,b,c)=2q+1+(q-1)m.
```

**Equality.** For $1\le n\le q$, the maximizing forms are precisely

```math
F=\lambda xy\prod_{t\in A}(z-txy),
```

where $\lambda\in\mathbb{F}_q^{\times}$ and $A\subseteq\mathbb{F}_q$ has $n-1$ elements.

**Gap.** In the same range, every other nonzero form of degree $nc$ satisfies

```math
Z(F)\le nq+1.
```

The gap from the maximum is at least $q+1-n$. There is no restriction on the characteristic relative to the weights.

## 2. Proof of Theorem A

### 2.1. The chart and boundary

On $xy\ne 0$, use the invariant coordinates

```math
u=\frac{y^a}{x^b},\qquad v=\frac{z}{xy}.
```

Choose integers $r,s$ with $ar+bs=1$. Scaling by $(x^ry^s)^{-1}$ gives the representative

```math
[u^{-s}:u^r:u^{r-s}v].
```

Conversely this representative has invariants $u,v$. The bijection over the algebraic closure commutes with Frobenius, so the rational chart is $\mathbb{F}_q^{\times}\times\mathbb{F}_q$.

On $y=0$, away from $O=[0:0:1]$, the parameter is $z^a/x^c$. The same two-coordinate Bézout argument applies when $xz\ne0$ since $\gcd(a,c)=1$. Parameter zero gives the single class $[1:0:0]$. Likewise $z^b/y^c$ parametrizes $x=0$ away from $O$.

Each parameter ranges over $\mathbb{F}_q$. The boundary has $2q+1$ points. Adding the chart gives the total $N=|X|$.

```math
N=q(q-1)+2q+1=q^2+q+1.
```

### 2.2. Two root bounds

**Binary forms.** A nonzero binary form of weighted degree $D$ vanishes for at most $\lfloor D/(ab)\rfloor$ values of $u$. Indeed, its exponent pairs satisfy $ai+bj=D$ and differ by multiples of $(-b,a)$. Factoring out the monomial with least $y$-exponent on the chart leaves a nonzero polynomial in $u$. A span of $k$ steps requires an $x$-exponent at least $bk$, so $abk\le D$.

In particular, for $D=rc$ with $r\ge 1$ the bound is at most $r-1$, since $1/a+1/b\le5/6<1$.

**Boundary restrictions.** Let $j=\deg_z F$. If $F(x,0,z)$ is a nonzero polynomial, it has at most $\lceil j/a\rceil$ rational zeros away from $O$. Normalize $x=1$ over the algebraic closure. Since $\gcd(a,c)=1$, the surviving powers of $z$ are congruent modulo $a$.

The restriction is $z^sP(z^a)$ with $0\le s<a$ and $P\ne0$. Write $I=1$ if $s>0$ and $I=0$ otherwise. The number of zero parameters is at most

```math
\begin{aligned}
\deg P+I
&\le \left\lfloor\frac{j-s}{a}\right\rfloor+I \\ &\le \left\lceil\frac{j}{a}\right\rceil.
\end{aligned}
```

The bound for $F(0,y,z)\ne0$ is $\lceil j/b\rceil$.

### 2.3. Construction

Choose a set $A\subseteq\mathbb{F}_q$ of size $m=\min(q,n-1)$. The following form has weighted degree $nc$.

```math
F=(xy)^{n-m}\prod_{t\in A}(z-txy).
```

It vanishes on the boundary and exactly on the chart slices $v\in A$. This gives $2q+1+m(q-1)$ zeros.

For $n\ge q+1$ this count is $N$, proving the saturated case. For the rest of the proof assume $1\le n\le q$.

### 2.4. Forms without the factor xy

Suppose $xy\nmid F$. With $j=\deg_z F\le n$ and $A_j\ne 0$, write

```math
F=\sum_{i=0}^{j} A_i(x,y)z^i.
```

**Case 1.** If $j=n$, the leading coefficient is a nonzero scalar. Both boundary restrictions are nonzero and $F(O)\ne0$. For fixed $u$ there are at most $n$ roots in $v$. Hence

```math
\begin{aligned}
Z(F)&\le n(q-1)+\lceil n/a\rceil+\lceil n/b\rceil \\ &\le nq+1,
\end{aligned}
```

using $2\lceil n/2\rceil\le n+1$.

**Case 2.** If $j<n$, the leading coefficient has degree $(n-j)c$ and vanishes on at most $n-j-1$ of the $q-1$ fibers indexed by $u$. On each remaining fiber substitution $z=vxy$ gives a polynomial of degree $j$ in $v$, with at least $q-j$ nonzeros.

At least one boundary restriction is nonzero as a polynomial, contributing at least $q-j$ further nonzeros away from $O$. Therefore

```math
\begin{aligned}
N-Z(F)&\ge(q-n+j+1)(q-j) \\ &=q(q+1-n)+j(n-1-j) \\ &\ge q(q+1-n).
\end{aligned}
```

This again gives $Z(F)\le nq+1$, including when $j=0$.

### 2.5. Forms divisible by xy

Write $F=xyG$ and $h=n-1$. Let $A$ consist of the $t\in\mathbb{F}_q$ for which $z-txy$ divides $G$ in $S$, and put $k=|A|$.

These factors are distinct nonassociate primes, since substitution $z=txy$ has kernel $(z-txy)$ and image $\mathbb{F}_q[x,y]$. Extracting one copy of each gives a form $H$ of degree $(h-k)c$ such that

```math
G=H\prod_{t\in A}(z-txy).
```

If $k=h$, the quotient is a nonzero scalar. This includes $h=0$ and the empty product.

Suppose $k<h$. For $t\notin A$, the binary form $H(x,y,txy)$ is a **nonzero polynomial** by the substitution criterion above. The extracted factors are nonzero on the chart slice $v=t$. The binary root bound thus gives at most $h-k-1$ zeros on that slice.

Counting the $k$ full slices separately bounds the chart zeros by

```math
\begin{aligned}
&k(q-1)+(q-k)(h-k-1) \\ &\quad=q(h-1)-k(h-k) \\ &\quad\le q(h-1).
\end{aligned}
```

Adding the boundary gives $Z(F)\le 2q+1+q(h-1)=nq+1$. Repeated factors do not change the argument.

The constructed family exceeds this bound by $q+1-n>0$, even at $n=q$. This proves Theorem A. $\square$

**Number of maximizers.** By unique factorization there are exactly $(q-1)\binom{q}{n-1}$ maximizing forms for $1\le n\le q$.

## 3. The first saturated degree

**Proposition B.** Put

```math
\begin{aligned}
D&=z^q-z(xy)^{q-1}, \\ L&=\lfloor q/a\rfloor+\lfloor q/b\rfloor.
\end{aligned}
```

At degree $(q+1)c$, the space of forms vanishing on all of $X$ is spanned by $xyD$ and, precisely when $L=q-1$, the additional form

```math
xy\cdot x^{q\bmod b}y^{q\bmod a}
\bigl(y^{a(q-1)}-x^{b(q-1)}\bigr).
```

**Proof.** For a nonzero such form, vanishing at $O$ excludes $z^{q+1}$. The boundary bounds are then at most $\lceil q/2\rceil<q$, forcing $F=xyG$.

Subtract from $G$ its $z^q$ coefficient times $D$. The resulting form has $z$-degree less than $q$ and vanishes throughout the chart because $v^q=v$.

At each fixed $u$, all $q$ values of $v$ are roots, so each binary coefficient vanishes at every nonzero $u$. For positive $z$-degrees the binary weights are at most $(q-1)c$, giving at most $q-2$ roots for a nonzero coefficient. Thus all those coefficients are zero polynomials.

The remaining coefficient has weight $qc$. Its possible exponent pairs are $(q-b\ell,q+a\ell)$ with

```math
-\lfloor q/a\rfloor\le\ell\le\lfloor q/b\rfloor.
```

Dividing by the monomial at the left endpoint gives a polynomial in $u$ of degree at most $L\le q-1$. It vanishes at every nonzero field element. It must be zero unless $L=q-1$, when it can be a scalar multiple of $u^{q-1}-1$.

Restoring the endpoint monomial and $xy$ gives the extra form above. Both displayed forms vanish everywhere and are linearly independent when both occur.

Since $L\le 5q/6$, equality $L=q-1$ requires $q\le 6$. The following cases exhaust the prime powers in this range.

| Field size | When $L=q-1$ |
|:---|:---|
| $q=2$ | One of $a,b$ is $2$. |
| $q=3$ or $4$ | The weights $a,b$ are $2,3$ in either order. |
| $q=5$ | Never, since $L\le 3$. |

This proves Proposition B. $\square$

For example, at $q=2$ and weights $(2,3,5)$ the maxima for $n=1,2,3$ are $5,6,7$. At $n=3$ the extra form $x^3y(y^2-x^3)$ vanishes everywhere, illustrating why the classification in Theorem A stops at $n=q$.

## 4. Applications to weights (2, 3, 5)

### Degree 30

Take $n=6$. For every prime power $q\ge 5$, Theorem A gives

```math
e_q(30;2,3,5)=7q-4.
```

At $q=5$ this equals $N$. For $q<5$ the maximum is also $N$.

Aubry et al. proposed the value $7q-4$ for $q\ge 5$ in [published §2.2, Example 2.9](https://www.math.iitb.ac.in/~srg/preprints/IPAM_OnlinePaper.pdf#page=8) and [preprint §1.2, Example 3](https://arxiv.org/pdf/1706.03050#page=8). Their [primitive-pair construction, equation (1.5) and Lemma 2](https://arxiv.org/pdf/1706.03050#page=6) supplies the lower bound.

### Degrees 7, 10 and 12

[Nardi and San-José, §4.2, Example 4.5](https://arxiv.org/pdf/2507.22597v2#page=14) propose the three numerical values below. Degree 10 follows from Theorem A with $n=2$.

**Degree 7.** Every nonzero degree-7 form is $x(Az+Bxy)$. If $A=0$, it vanishes precisely on the boundary. Otherwise it has $q-1$ chart zeros and $q+2$ boundary zeros.

**Degree 12.** Every form of this degree has the shape

```math
Ax^6+Bx^3y^2+Cy^4+Dx^2yz+Exz^2.
```

Dividing on the chart by $x^3y^2$ gives

```math
A/u+B+Cu+Dv+Ev^2.
```

If $E\ne0$, there are at most $2(q-1)$ chart zeros and $q+2$ boundary zeros since the restriction on $y=0$ has at most one zero away from $O$.

If $E=0$ and $D\ne0$, the corresponding bounds are $q-1$ and $2q+1$.

If $D=E=0$ and $AC\ne0$, at most two chart fibers and only $O$ on the boundary vanish. If exactly one of $A,C$ is nonzero, at most one chart fiber and one full boundary line vanish. If both vanish, a nonzero form has exactly the boundary as its zero set.

Together the cases with $D=E=0$ give at most $2q+1$ zeros. The monomial $x^2yz$ attains $3q$. This proves

```math
\begin{aligned}
e_q(7;2,3,5)&=2q+1, \\ e_q(10;2,3,5)&=3q, \\ e_q(12;2,3,5)&=3q.
\end{aligned}
```

## Sources and status

- Y. Aubry, W. Castryck, S. R. Ghorpade, G. Lachaud, M. E. O’Sullivan and S. Ram, [*Hypersurfaces in Weighted Projective Spaces Over Finite Fields with Applications to Coding Theory*](https://doi.org/10.1007/978-3-319-63931-4_2), 2017, §§2.1–2.2.
- J. Nardi and R. San-José, [*Maximum number of zeroes of polynomials on weighted projective spaces over a finite field*](https://doi.org/10.1112/blms.70417), Bulletin of the London Mathematical Society 58 (2026), e70417, §4.2.
- For related counting by fibers, see I. Soprunov, [*Lattice polytopes in coding theory*, §3, Theorem 3.1](https://arxiv.org/pdf/1411.0028#page=7). For the vanishing-ideal description relevant to §3, see M. Şahin, [§5.2, Proposition 5.10](https://arxiv.org/pdf/2207.01061v2#page=12).

This working manuscript invites mathematical review. The arguments use elementary calculations. Published Magma results have not been reproduced here. Independent human verification, formal verification and priority remain open. No claim of peer review or novelty is made.

[Companion note on Table 1](COMPANION.md) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
