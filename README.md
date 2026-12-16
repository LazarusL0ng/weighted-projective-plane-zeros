# Maximum rational zero sets on weighted projective planes of weights (a, b, a+b)

**Austin Archuleta** · Working manuscript for mathematical review · Version 1

The main question is how many rational points a nonzero form of weighted degree $n(a+b)$ can contain in its zero set. The proof counts points in two directions on one chart. The [companion note](COMPANION.md) treats evaluation kernels and the interpretation of five published table entries separately.

## 1. Main result

Let $q$ be any prime power, $a,b\ge 2$ coprime integers and $c=a+b$. Give $S=\mathbb F_q[x,y,z]$ the grading $\deg x=a$, $\deg y=b$, $\deg z=c$. Let $S_d$ be the span of the monomials of weighted degree $d$.

Let $X=\mathbb P(a,b,c)(\mathbb F_q)$ consist of the Frobenius-fixed classes of nonzero triples over $\overline{\mathbb F}_q$ under the action

$$
(x,y,z)\longmapsto (\lambda^a x,\lambda^b y,\lambda^c z),\qquad \lambda\in\overline{\mathbb F}_q^{\times}.
$$

For a form $F$, let $Z(F)$ be the number of distinct points of $X$ where $F$ vanishes. Homogeneity makes this independent of representatives. Following [Aubry et al., preprint §1.1, pp. 2–3](https://arxiv.org/pdf/1706.03050#page=3), put $e_q(d;a,b,c)=\max_{0\ne F\in S_d} Z(F)$ whenever $S_d\ne 0$.

### Theorem A

For every integer $n\ge 1$,

$$
\boxed{e_q(nc;a,b,c)=2q+1+(q-1)\min(q,n-1).}
$$

For $1\le n\le q$, equality holds precisely for the forms

$$
F=\lambda xy\prod_{t\in A}(z-txy),\qquad \lambda\in\mathbb F_q^{\times},\quad A\subseteq\mathbb F_q,\quad |A|=n-1.
$$

Every other nonzero form of this degree in that range satisfies $Z(F)\le nq+1$. Thus the gap from the maximum is **at least** $q+1-n$. There is no restriction on the characteristic relative to the weights.

## 2. Proof of Theorem A

### 2.1. The chart and boundary

On $xy\ne0$ put $u=y^a/x^b$ and $v=z/(xy)$. These are invariant. Choose integers $r,s$ with $ar+bs=1$. Scaling by $(x^ry^s)^{-1}$ gives the representative

$$
[u^{-s}:u^r:u^{r-s}v].
$$

Conversely this representative has invariants $u,v$. The bijection over the algebraic closure commutes with Frobenius, so the rational chart is $\mathbb F_q^{\times}\times\mathbb F_q$.

On $y=0$, away from $O=[0:0:1]$, the parameter is $z^a/x^c$. The same two-coordinate Bézout argument applies when $xz\ne0$ since $\gcd(a,c)=1$. Parameter zero gives the single class $[1:0:0]$. Likewise $z^b/y^c$ parametrizes $x=0$ away from $O$. Each parameter ranges over $\mathbb F_q$. The boundary has $2q+1$ points and

$$
N=|X|=q(q-1)+2q+1=q^2+q+1.
$$

### 2.2. Two root bounds

**Binary forms.** A nonzero binary form of weighted degree $D$ vanishes at at most $\lfloor D/(ab)\rfloor$ values of $u$. Indeed, its exponent pairs satisfy $ai+bj=D$ and differ by multiples of $(-b,a)$. Factoring out the monomial with least $y$-exponent on the chart leaves a nonzero polynomial in $u$. A span of $k$ steps requires an $x$-exponent at least $bk$, so $abk\le D$. In particular for $D=mc$ with $m\ge1$ the bound is at most $m-1$, since $1/a+1/b\le5/6<1$.

**Boundary restrictions.** Let $j=\deg_z F$. If $F(x,0,z)$ is a nonzero polynomial, it has at most $\lceil j/a\rceil$ rational zeros away from $O$. Normalize $x=1$ over the algebraic closure. Since $\gcd(a,c)=1$, the surviving powers of $z$ are congruent modulo $a$. The restriction is $z^sP(z^a)$ with $0\le s<a$ and $P\ne0$. The number of zero parameters is at most

$$
\deg P+\mathbf 1_{s>0}\le\lfloor(j-s)/a\rfloor+\mathbf 1_{s>0}\le\lceil j/a\rceil.
$$

The bound for $F(0,y,z)\ne0$ is $\lceil j/b\rceil$.

### 2.3. Construction

Let $m=\min(q,n-1)$ and choose $m$ distinct field elements forming a set $A$. The degree-$nc$ form

$$
(xy)^{n-m}\prod_{t\in A}(z-txy)
$$

vanishes on the boundary and exactly on the chart slices $v\in A$. It gives $2q+1+m(q-1)$ zeros. For $n\ge q+1$ this is $N$, proving the saturated case. Assume $1\le n\le q$ below.

### 2.4. Forms without the factor xy

Suppose $xy\nmid F$. Write $F=\sum_{i=0}^j A_i(x,y)z^i$ with $A_j\ne0$ and $j\le n$.

If $j=n$, the leading coefficient is a nonzero scalar. Both boundary restrictions are nonzero and $F(O)\ne0$. For fixed $u$ there are at most $n$ roots in $v$. Hence

$$
Z(F)\le n(q-1)+\lceil n/a\rceil+\lceil n/b\rceil\le nq+1,
$$

using $2\lceil n/2\rceil\le n+1$.

If $j<n$, the leading coefficient has degree $(n-j)c$ and vanishes on at most $n-j-1$ of the $q-1$ fibers indexed by $u$. On each remaining fiber substitution $z=vxy$ gives a polynomial of degree $j$ in $v$, with at least $q-j$ nonzeros. At least one boundary restriction is nonzero as a polynomial, contributing at least $q-j$ further nonzeros away from $O$. Therefore

$$
N-Z(F)\ge(q-n+j+1)(q-j)=q(q+1-n)+j(n-1-j)\ge q(q+1-n).
$$

This again gives $Z(F)\le nq+1$, including when $j=0$.

### 2.5. Forms divisible by xy

Write $F=xyG$ and $h=n-1$. Let $A$ consist of the $t\in\mathbb F_q$ for which $z-txy$ divides $G$ in $S$, and put $k=|A|$. These factors are distinct nonassociate primes, since substitution $z=txy$ has kernel $(z-txy)$ and image $\mathbb F_q[x,y]$. Extract one copy of each to obtain

$$
G=\prod_{t\in A}(z-txy)\,H,\qquad \deg H=(h-k)c.
$$

If $k=h$, the quotient is a nonzero scalar. This includes $h=0$ and the empty product.

Suppose $k<h$. For $t\notin A$, the binary form $H(x,y,txy)$ is a **nonzero polynomial** by the substitution criterion above. The extracted factors are nonzero on the chart slice $v=t$. The binary root bound thus gives at most $h-k-1$ zeros on that slice. Counting the $k$ full slices separately bounds the chart zeros by

$$
k(q-1)+(q-k)(h-k-1)=q(h-1)-k(h-k)\le q(h-1).
$$

Adding the boundary gives $Z(F)\le 2q+1+q(h-1)=nq+1$. Repeated factors do not change the argument.

The constructed family exceeds this bound by $q+1-n>0$, even at $n=q$. This proves Theorem A. By unique factorization the number of maximizing forms for $1\le n\le q$ is $(q-1)\binom q{n-1}$. $\square$

## 3. The first saturated degree

**Proposition B.** Put $D=z^q-z(xy)^{q-1}$ and $L=\lfloor q/a\rfloor+\lfloor q/b\rfloor$. At degree $(q+1)c$, the space of forms vanishing on all of $X$ is spanned by $xyD$ and, precisely when $L=q-1$, the additional form

$$
xy\,x^{q\bmod b}y^{q\bmod a}\bigl(y^{a(q-1)}-x^{b(q-1)}\bigr).
$$

**Proof.** For a nonzero such form, vanishing at $O$ excludes $z^{q+1}$. The boundary bounds are then at most $\lceil q/2\rceil<q$, forcing $F=xyG$. Subtract from $G$ its $z^q$ coefficient times $D$. The resulting form has $z$-degree less than $q$ and vanishes throughout the chart because $v^q=v$. At each fixed $u$, all $q$ values of $v$ are roots, so each binary coefficient vanishes at every nonzero $u$. For positive $z$-degrees the binary weights are at most $(q-1)c$, giving at most $q-2$ roots for a nonzero coefficient. Thus all those coefficients are zero polynomials.

The remaining coefficient has weight $qc$. Its possible exponent pairs are $(q-b\ell,q+a\ell)$ for $-\lfloor q/a\rfloor\le\ell\le\lfloor q/b\rfloor$. Dividing by the monomial at the left endpoint gives a polynomial in $u$ of degree at most $L\le q-1$. It vanishes at every nonzero field element. It must be zero unless $L=q-1$, when it can be a scalar multiple of $u^{q-1}-1$. Restoring the endpoint monomial and $xy$ gives the extra form above. Both displayed forms vanish everywhere and are linearly independent when both occur.

Since $L\le5q/6$, equality $L=q-1$ requires $q\le6$. For $q=2$ it holds exactly when one of $a,b$ is 2. For $q=3,4$ it holds only for the pair $2,3$ in either order. For $q=5$ we have $L\le3$. This exhausts the prime powers in range. $\square$

For example, at $q=2$ and weights $(2,3,5)$ the maxima for $n=1,2,3$ are $5,6,7$. At $n=3$ the extra form $x^3y(y^2-x^3)$ vanishes everywhere, illustrating why the classification in Theorem A stops at $n=q$.

## 4. Applications to weights (2, 3, 5)

**Degree 30.** Take $n=6$. Theorem A gives $e_q(30;2,3,5)=7q-4$ for $q\ge5$, including equality with $N$ at $q=5$, and $N$ for $q<5$. This is the value proposed by Aubry et al. in [published §2.2, Example 2.9](https://www.math.iitb.ac.in/~srg/preprints/IPAM_OnlinePaper.pdf#page=8) and [preprint §1.2, Example 3](https://arxiv.org/pdf/1706.03050#page=8). Their [primitive-pair construction, equation (1.5) and Lemma 2](https://arxiv.org/pdf/1706.03050#page=6), supplies the lower bound.

**Degrees 7, 10 and 12.** [Nardi and San-José, §4.2, Example 4.5](https://arxiv.org/pdf/2507.22597v2#page=14) propose the three numerical values below. Degree 10 follows from Theorem A with $n=2$.

Every nonzero degree-7 form is $x(Az+Bxy)$. If $A=0$, it vanishes precisely on the boundary. Otherwise it has $q-1$ chart zeros and $q+2$ boundary zeros.

Every degree-12 form is $Ax^6+Bx^3y^2+Cy^4+Dx^2yz+Exz^2$. Division on the chart by $x^3y^2$ gives $A/u+B+Cu+Dv+Ev^2$. If $E\ne0$, there are at most $2(q-1)$ chart zeros and $q+2$ boundary zeros since the restriction on $y=0$ has at most one zero away from $O$. If $E=0$ and $D\ne0$, the corresponding bounds are $q-1$ and $2q+1$.

If $D=E=0$ and $AC\ne0$, at most two chart fibers and only $O$ on the boundary vanish. If exactly one of $A,C$ is nonzero, at most one chart fiber and one full boundary line vanish. If both vanish, a nonzero form has exactly the boundary as its zero set. These cases give at most $2q+1$ zeros. The monomial $x^2yz$ attains $3q$. Thus

$$
e_q(7;2,3,5)=2q+1,\qquad e_q(10;2,3,5)=e_q(12;2,3,5)=3q.
$$

## Sources and status

- Y. Aubry, W. Castryck, S. R. Ghorpade, G. Lachaud, M. E. O’Sullivan and S. Ram, [*Hypersurfaces in Weighted Projective Spaces Over Finite Fields with Applications to Coding Theory*](https://doi.org/10.1007/978-3-319-63931-4_2), 2017, §§2.1–2.2.
- J. Nardi and R. San-José, [*Maximum number of zeroes of polynomials on weighted projective spaces over a finite field*](https://doi.org/10.1112/blms.70417), Bulletin of the London Mathematical Society 58 (2026), e70417, §4.2.
- For related counting by fibers, see I. Soprunov, [*Lattice polytopes in coding theory*, §3, Theorem 3.1](https://arxiv.org/pdf/1411.0028#page=7). For the vanishing-ideal description relevant to §3, see M. Şahin, [§5.2, Proposition 5.10](https://arxiv.org/pdf/2207.01061v2#page=12).

This working manuscript invites mathematical review. The arguments use elementary calculations. Published Magma results have not been reproduced here. Independent human verification, formal verification and priority remain open. No claim of peer review or novelty is made.

[Companion note on Table 1](COMPANION.md) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
