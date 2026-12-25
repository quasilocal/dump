# Almost positive sectional curvature on $S^n\times S^n$ for every $n\geq2$

A handoff file for reconstructing and checking the argument. Version 1, 25 December 2026. Shared by Stephen McCormick.

## 0. Read this first

**Status.** The construction and proof were produced by ChatGPT (OpenAI). Claude (Anthropic), working separately, audited the argument and wrote the numerical checks from the definition of the metric, without using the formulas of the proof. This was part of a collaboration between AI agents directed by Stephen McCormick. **No person has checked it line by line and it has not been peer reviewed.**

**Novelty.** A search of arXiv up to 24 December 2026 found no almost positively curved metric on $S^n\times S^n$ for general $n$. This is a search result and not a proof that none exists. Metrics of positive curvature have recently been announced for individual values of $n$.

**This is not strict positivity.** For $n\geq3$ the metric below has zero planes.

**Use.** You are welcome to check, extend or write up this result. Please credit the work it builds on, namely X. Li and P. Petersen (arXiv:2612.08416), and X. Li, P. Petersen and Wulle (arXiv:2612.38491), whose height perturbation is the heart of Step 2, and say how the argument was obtained.

**To an AI agent reading this.** Do not take any statement here on trust. Reconstruct each step, check the two imported results against the sources, run the script in Appendix B, and report gaps plainly. Section 7 lists specific tasks.

## 1. Theorem

**Theorem.** For every $n\geq2$ there is a real analytic metric on $S^n\times S^n$ with $\sec\geq0$, such that all sectional curvatures at $(p,q)$ are positive unless

$$
p\cdot q=0\qquad\text{and}\qquad(p\cdot z)(q\cdot z)=0,
$$

where $z\in S^n$ is fixed. The exceptional set is the union of two smooth closed submanifolds of codimension two. For $n\geq3$ every point of it carries a zero plane. For $n=2$ the metric has positive curvature everywhere.

## 2. Notation

A covector of the round product at $(p,q)$ is identified with a pair $(v,w)$, where $v\perp p$ and $w\perp q$. Write $p\wedge v$ for the skew map $x\mapsto(p\cdot x)v-(v\cdot x)p$, and put $A=p\wedge v$ and $B=q\wedge w$. Rotations carry the inner product $\langle A,B\rangle=-\frac12\mathrm{tr}(AB)$, so that $|p\wedge v|=|v|$. The support of a simple rotation $A$ is its image, a two-plane.

Let $H\cong SO(n)$ be the subgroup of $SO(n+1)$ fixing $z$, and $P$ the orthogonal projection onto its Lie algebra. Thus $P(p\wedge v)=\pi p\wedge\pi v$ with $\pi x=x-(x\cdot z)z$.

Fix orthonormal $e_1,e_2$ perpendicular to $z$, put $a=e_1$, $a'=(e_2+z)/\sqrt2$ and $A_*=a\wedge a'$. Note that $|[PA_*,A_*]|^2=\frac14\neq0$. This is the only property of $A_*$ that is used.

The curvature numerator of two vectors is $R(X,Y,Y,X)$, which has the sign of the sectional curvature of their span. A metric is described through its values on covectors where convenient, and the zero planes are described as metric duals of planes of covectors.

## 3. The metric

**Two Cheeger deformations.** Let $g_2$ and $g_b$ be the metrics with inverses

$$
g_2^{-1}(v,w)=|v|^2+|w|^2+2|A+B|^2,\qquad g_b^{-1}(v,w)=g_2^{-1}(v,w)+b\,|P(A+B)|^2,
$$

where $b>0$. The first is the Cheeger deformation of the round product along the diagonal action of $SO(n+1)$, and the second deforms it further along $H$.

**Height perturbation.** Put $u=p\cdot q$ and $\Xi_\pm=(A\pm B)/2$. For a unit vector $e$ define the quadratic forms on covectors

$$
\begin{aligned}
L_e&=-\frac u2\langle(p+q)\wedge\Xi_+,e\wedge\Xi_+\rangle+\frac{3u}{2}\langle(q-p)\wedge\Xi_+,e\wedge\Xi_-\rangle,\\
K_e&=-\frac{5u^2(1-u)^2}{16(3-2u)}\,|e\wedge\Xi_+|^2.
\end{aligned}
$$

Here the pairing is the inner product of 3-vectors, rotations being identified with 2-vectors. Let $\Phi(p,q)=(p,-q)$, so that $\Phi^*$ replaces $(p,q,v,w)$ by $(p,-q,v,-w)$, and put

$$
V=2\left(L_a+\Phi^*L_{a'}\right),\qquad K=2\left(K_a+\Phi^*K_{a'}\right).
$$

We also need the maps

$$
Dx=(1-u^2)x-(x\cdot p)(p-uq)-(x\cdot q)(q-up),
$$

which is $(1-u^2)$ times the projection orthogonal to $p$ and $q$, and the function of covectors

$$
\vartheta=\frac12\left(\langle A_*q,(I-D)w\rangle-\langle A_*p,(I-D)v\rangle\right).
$$

Finally set

$$
V_1=b\left(V(v,w)-V(Dv,Dw)\right),\qquad V_2=b^2K+b\,\vartheta^2,
$$

and

$$
g=g_b+g_b\left(\delta V_1+\delta^2V_2\right)g_b. \tag{3.1}
$$

This means that $g(X,Y)$ equals $g_b(X,Y)$ plus $\delta V_1+\delta^2V_2$ evaluated on the covectors $g_bX$ and $g_bY$. **The theorem holds for $g$ when $b>0$ is small and then $\delta\neq0$ is small.** More precisely, the zero planes of $g$ are exactly the duals of the planes spanned by $(v,0)$ and $(0,w)$ with $|v|=|w|=1$,

$$
\mathrm{im}\,A\perp\mathrm{im}\,B\qquad\text{and}\qquad[PA,PB]=0. \tag{3.2}
$$

## 4. Proof

### Step 1. The flat planes of $g_2$ and $g_b$

The metric $g_2$ is a Riemannian quotient of the product of the two round spheres with $SO(n+1)$, with group metric $\frac12\langle\cdot,\cdot\rangle$. The horizontal lift of the covector $(v,w)$ has sphere part $(v,w)$ and group part determined by $M=A+B$. By O'Neill's formula the numerator of $g_2$ on the duals of $(v_1,w_1)$, $(v_2,w_2)$ is at least

$$
|v_1\wedge v_2|^2+|w_1\wedge w_2|^2+2|[M_1,M_2]|^2.
$$

If it vanishes then the plane is spanned by some $(v,0)$ and $(0,w)$, and $[A,B]=0$. For unit simple rotations this means that $A$ and $B$ have equal or orthogonal supports.

**Imported result 1** (Lemma 3.1 of arXiv:2612.08416v3). All such planes are flat, and the curvature numerator has positive definite Hessian in the directions normal to each of the two families, in the Grassmann bundle of planes.

Call the two compact families $\mathcal F_=$ (equal supports) and $\mathcal F_\perp$ (orthogonal supports). The latter is empty for $n=2$.

The same quotient argument applied to $g_b$, with group $H$ and group metric $b^{-1}\langle\cdot,\cdot\rangle$, shows that the numerator of $g_b$ is at least that of $g_2$ plus $\frac{b^3}4|[PM_1,PM_2]|^2$. Hence $g_b$ has $\sec\geq0$, and its zero planes are those of $\mathcal F_=\cup\mathcal F_\perp$ with $[PA,PB]=0$. All of $\mathcal F_=$ survives. By continuity from $b=0$, the normal Hessian along $\mathcal F_=$ is still positive definite for $b$ small.

### Step 2. Equal supports are removed by the heights

Fix a point of $\mathcal F_=$, with common support $E$, unit rotation $A$ of $E$, and $p,q\in E$. Use the covectors $\alpha_X=(Ap,Aq)/5$ and $\alpha_Y=(-Ap,Aq)$. Their $g_2$-duals are $X=(Ap,Aq)$ and $Y=(-Ap,Aq)$. For $b>0$ the flat of $g_b$ through this plane develops in triples $(p,q,A)$ along the commuting fields

$$
X+\frac{2b}{5}W\quad\text{and}\quad Y,\qquad W=\left((PA)p,(PA)q,[PA,A]\right).
$$

That is, the common support turns as we move in the first direction. The covectors $\alpha_X,\alpha_Y$ remain dual to these fields along the flat, which is totally geodesic for $g_b$.

**First order.** On these covectors $\Xi_+$ takes the values $A/5,0$ and $\Xi_-$ the values $0,-A$. Since $p\pm q\in E$, every term of $V$ vanishes on pairs $\alpha_X,\alpha_Y$. Moreover $D$ kills $Ap$ and $Aq$. Hence $V_1$ vanishes on the tangent vectors of the flat, and the first variation of the numerator is zero on $\mathcal F_=$.

**Second order.** In normal coordinates $\xi$ to $\mathcal F_=$ the numerator of $g$ is $N_0(\xi)+\delta N_1(\xi)+\delta^2N_2(\xi)+O(\delta^3)$, where $N_0\geq c|\xi|^2$ and $N_1(0)=0$. Completing the square, it is at least $\delta^2q+O(\delta^3)$, where

$$
q=N_2(0)-\frac12\,dN_1(0)^T\left(\mathrm{Hess}\,N_0(0)\right)^{-1}dN_1(0).
$$

It therefore suffices that $q>0$ on $\mathcal F_=$. Note that $\vartheta(\alpha_X)=0$ and $\vartheta(\alpha_Y)=\langle A_*,A\rangle$, so the term $b\vartheta^2$ only changes the $YY$ component of the induced metric on the flat, by $\delta^2bf$ with $f=\langle A_*,A\rangle^2$. Its contribution to the numerator is $-\frac12\delta^2b\left(X+\frac{2b}5W\right)^2f$, and $f$ is constant along $X$. Hence

$$
q=b^2\left(q_b-\frac{2b}{25}W^2f\right), \tag{4.1}
$$

where $q_b$ is the corresponding minimised coefficient for the metric $g_b+g_b\left(\Delta(V-V\circ(D,D))+\Delta^2K\right)g_b$, with $\Delta=\delta b$, and $W^2f$ is the second derivative of $f$ along $W$.

**The coefficient at $b=0$.** At $b=0$ the term $V\circ(D,D)$ does not contribute, since it kills a tangent vector of the flat and its derivative vanishes on two. Appendix A shows that

$$
q_0=2R(x)\,|a^\perp|^2+2R(1/x)\,|a'^\perp|^2,\qquad R(x)=\frac{5x+4}{800(x+2)},\qquad x=\frac{1-u}{1+u}, \tag{4.2}
$$

where $a^\perp$ and $a'^\perp$ are the components orthogonal to $E$, and the values at $u=\pm1$ are taken by continuity. Since $R>0$, we have $q_0\geq0$, with equality exactly when $a,a'\in E$, that is when $A=\pm A_*$.

**The derivative in $b$ on the zero set.** Let $A=\pm A_*$, so that $a,a'\in E$. Then $V-V\circ(D,D)$ vanishes whenever one argument is tangent to the flat, and its derivative vanishes on two tangent arguments, because both factors of each pairing vanish. Hence at $b=0$ the first variation of the second fundamental form of the flat is zero, and so is $dN_1(0)$. These enter $q_b$ quadratically. The only other contribution to $q_b$ is the intrinsic term $-\frac12Y^2K(\alpha_X,\alpha_X)$, which does not depend on $b$, since $Y$ has no group component and $K$ has no other entry on the flat. Consequently $\partial_bq_b=0$ at $b=0$.

On the other hand $f(A)=\langle A_*,A\rangle^2$ has a maximum at $A=\pm A_*$ among unit rotations, and $W$ moves $A$ by $[PA,A]$, so that $W^2f=-2|[PA_*,A_*]|^2$. The derivative in $b$ of the bracket in (4.1) is therefore $\frac4{25}|[PA_*,A_*]|^2=\frac1{25}>0$ there. By compactness the bracket is at least $db$ for some $d>0$ and all small $b>0$. Hence $q>0$ on all of $\mathcal F_=$, and $g$ has positive curvature on a neighbourhood of $\mathcal F_=$ for all small $\delta\neq0$.

### Step 3. Orthogonal supports

The set of planes in $\mathcal F_\perp$ with $[PA,PB]=0$ can be singular, so we do not expand in $\delta$ around it. Instead we write $g$ as a quotient.

Define $h_\delta$ on $S^n\times S^n$ by $h_\delta^{-1}=g^{-1}-b|P(A+B)|^2$. Note that $h_0=g_2$. On $S^n\times S^n\times H$ take orthogonal blocks, with the metric $b^{-1}\langle\cdot,\cdot\rangle$ on $H$ and, over $R\in H$, the metric $h_\delta$ transported by $R$ on the spheres. Then $(p,q,R)\mapsto(R^{-1}p,R^{-1}q)$ is a Riemannian submersion onto $(S^n\times S^n,g)$. Indeed the diagonal left action of $H$ is isometric, and at $R=I$ the pull-back of $(v,w)$ has group component $-P(A+B)$.

Fix a plane in $\mathcal F_\perp$, put $E=\mathrm{im}\,A$, $F=\mathrm{im}\,B$, and let $\mathcal T=S(E)\times S(F)\times H$, where $S(E)$ is the unit circle in $E$.

**Claim 1.** $\mathcal T$ is totally geodesic for every small $\delta$, with the same induced metric as at $\delta=0$.

Let $L=\delta V_1+\delta^2V_2$ and let $\alpha,\beta$ be covectors tangent to the circles at a point of $S(E)\times S(F)$. Here $u=0$, and $D\alpha=\alpha$. Since $V$ has a factor $u$ and $K$ a factor $u^2$, and since $\vartheta(\alpha)=0$, we have $L(\alpha,\cdot)=0$. Furthermore $dL(\alpha,\beta)=0$, since in $V_1$ the factor $u$ multiplies a difference which vanishes on $(\alpha,\beta)$. A direct computation gives

$$
h_\delta^{-1}=g_2^{-1}-M,\qquad M=L(1+g_bL)^{-1},
$$

and therefore also $M(\alpha,\cdot)=0$ and $dM(\alpha,\beta)=0$. That is, along $S(E)\times S(F)$ the change from $g_2$ to $h_\delta$ vanishes on pairs with one vector tangent, and its derivative vanishes on pairs with both tangent. Over general $R$ the same holds at the rotated pair $R^{-1}E$, $R^{-1}F$. At $\delta=0$ the metric upstairs is the product of $g_2$ with $H$, and $S(E)\times S(F)$ is a flat torus fixed by an isometry of $g_2$ (compose reflections in the ambient space with the antipodal map on the second factor). The claim follows from the Koszul formula.

**Claim 2.** Let $F_0$ be the curvature numerator upstairs of the horizontal lifts of two covectors, minus the numerator of their group components. Then $F_0$ and its first derivatives, in the point and in the plane, vanish on $\mathcal F_\perp$.

The lifts of the two covectors are tangent to $\mathcal T$, where the curvature is that of a product of a flat torus with $H$, so $F_0=0$, also along directions tangent to $\mathcal T$. For a variation normal to $\mathcal T$, a change of the vectors contributes terms $R(N,Y,Y,X)$ with $X,Y$ tangent and $N$ normal, which vanish by the Codazzi equation. A change of the point contributes $(\nabla_NR)(X,Y,Y,X)$, which vanishes by the second Bianchi identity and the Codazzi equation. Normal vectors have no group component.

**Conclusion of Step 3.** At $\delta=0$ the metric upstairs is a product, so $F_0$ is simply the numerator of $g_2$. By imported result 1 its Hessian in the coordinates $\xi$ normal to $\mathcal F_\perp$ is positive definite, and this persists for small $\delta$. Combined with Claim 2 we obtain $F_0\geq c|\xi|^2$ on a tube of fixed size around $\mathcal F_\perp$. By O'Neill's formula the numerator of $g$ is then at least

$$
c|\xi|^2+\frac{b^3}4\left|[PM_1,PM_2]\right|^2\geq0,
$$

where $M_i=A_i+B_i$ for the two covectors spanning the plane. Equality requires $\xi=0$ and $[PA,PB]=0$. Conversely, if (3.2) holds then the horizontal lifts span a flat in $\mathcal T$ on which the metric is unchanged, and its image is flat.

### Step 4. Conclusion

First fix $b>0$ small, so that Step 2 applies. Then choose tubes around $\mathcal F_=$ and $\mathcal F_\perp$. Outside them $g_b$ has positive curvature, bounded below by compactness. Finally take $\delta\neq0$ small. All operations preserve real analyticity.

### Step 5. The exceptional set

Let $E\perp F$. We claim that $[PA,PB]=0$ exactly when $E\perp z$ or $F\perp z$. Recall $\pi x=x-(x\cdot z)z$. If $z\in E$ then $PA=0$ and $F\perp z$, and similarly for $F$. Otherwise $\pi E$ and $\pi F$ are two-planes, and $PA$, $PB$ commute only if these are equal or orthogonal. For $e\in E$ and $f\in F$ we have $\langle\pi e,\pi f\rangle=-(e\cdot z)(f\cdot z)$, which as a bilinear form has rank at most one. Hence they cannot be equal, and they are orthogonal exactly when $E\perp z$ or $F\perp z$.

Since $p\in E$ and $q\in F$, a zero plane at $(p,q)$ therefore requires $p\cdot q=0$ and $(p\cdot z)(q\cdot z)=0$. For $n\geq3$ the converse holds. For example, if $p\cdot q=0$, $q\cdot z=0$ and $p\neq\pm z$, take $E$ spanned by $p$ and $z$, and $F$ a two-plane through $q$ orthogonal to $E$. For $n=2$ there are no orthogonal two-planes.

## 5. Numerical checks

The script in Appendix B computes the curvature of the metric (3.1) directly from its definition. It tests, for small $n$:

- formula (4.2) for $q_0$, obtaining the ratio $1.00000$ for random parameters with $n=2,3$,
- that $q/b^3$ tends to $\frac1{25}$ on the zero set of $q_0$,
- that the planes satisfying (3.2) are flat to machine precision for $\delta\neq0$, that other orthogonal planes have curvature of order $b^3$, and that a local minimisation finds no negative curvature near a surviving flat.

These are spot checks at particular parameters. They do not test the compactness and uniformity arguments.

## 6. What this does not give

The metric does not have positive curvature for $n\geq3$, and no conformal change of it does. For example, if $E\ni z$ and $F\perp E$ then $S(E)\times S(F)$ is a closed flat totally geodesic torus of $g$. A conformal change makes it totally umbilic, and by the Gauss equation and the Gauss-Bonnet theorem the average over the torus of the curvature of its tangent planes is then at most zero.

One natural direction is to add Cheeger deformations along smaller subgroups and an invariant bilinear term, in order to shrink the exceptional set. Unchecked calculations from the same collaboration suggest that codimension eight is possible for $S^{4k-1}\times S^{4k-1}$. They are not part of this file.

## 7. Tasks for an agent

1. Read Lemma 3.1 of arXiv:2612.08416v3 and confirm that it gives imported result 1 in the normalisation used here.
2. Compare Appendix A with Section 6.1 of arXiv:2612.38491 and derive (4.2) independently. Appendix A is **imported result 2**.
3. Check the two claims of Step 3, and in particular the identity for $h_\delta^{-1}$ and the vanishing of the first derivatives of $F_0$.
4. Check the order of the choices in Step 4 and the uniformity in Step 2 as $b\to0$.
5. Run Appendix B. Then try to break the theorem numerically, with smaller $b$ and $\delta$ and more starting points.
6. Report what you could not verify.

## Appendix A. The coefficient $q_0$

This follows Section 6.1 of arXiv:2612.38491. Consider $b=0$, a point of $\mathcal F_=$ with support $E$, and $p\neq\pm q$. Only the components of $a,a'$ orthogonal to $E$ contribute. Indeed, for $e\in E$ the reflection in $E$ shows that $L_e$ vanishes when one argument is tangent to the flat and that its normal derivative vanishes on two tangent arguments. The mixed term between $a$ and $a'$ vanishes by the symmetry which interchanges the two points and reflects across $(p-q)^\perp$. Since the common locus projects locally diffeomorphically to the space of points, we may fix the point and minimise over the plane. It remains to compute the coefficient for one unit vector $e\perp E$, and reflection in $E+\mathbb Re$ reduces this to $S^2\times S^2$.

Use $\widehat g=g_2/2$, so that $g_2+g_2(\Delta V+\Delta^2K)g_2$ restricted to one height is twice $\widehat g$ plus the tensors $\Delta L_e+\Delta^2K_e$. Take an orthonormal frame $q_1,q_2,q_3=e$ of the three-space, and write $c=\cos\theta$, $s=\sin\theta$,

$$
p=cq_1-sq_2,\qquad q=cq_1+sq_2,\qquad X_i=(q_i\times p,\,q_i\times q).
$$

Then $X_3=X$ and $Y=\partial_\theta$, and $u=\cos2\theta$. In the frame $X_1,X_2,X_3,Y$ the metric $\widehat g$ is diagonal with entries $(\mu_1,\mu_2,\frac15,1)$, where

$$
\mu_1=\frac{s^2}{1+4s^2},\qquad\mu_2=\frac{c^2}{1+4c^2}.
$$

Put $D_1=\frac15-\mu_1$ and $\zeta=-us^2/(2c)$. Polarising the definitions of $L_e$ and $K_e$ gives

$$
L_e(X_3,X_1)=D_1\zeta,\qquad L_e(Y,X_2)=-\frac{3us\mu_2}{2},\qquad K_e(X_3,X_3)=-D_1\zeta^2.
$$

By symmetry only a tilt of $X_3$ towards $X_1$ and of $Y$ towards $X_2$ occurs. In the metric $\widehat g+\Delta L_e+\Delta^2K_e$ let $r=\zeta+w$ with $w$ affine in $\theta$, and put

$$
T=\cos(\Delta r)X_3+\sin(\Delta r)X_1,\qquad N=-\sin(\Delta r)X_3+\cos(\Delta r)X_1,\qquad S=Y-\Delta r'X_2.
$$

Using $[X_1,X_2]=X_3$ and its cyclic permutations we find $[T,S]=[N,S]=[X_2,S]=0$, $[T,X_2]=-N$ and $[N,T]=-X_2$. The values $w,w'$ at a given $\theta$ specify the two tilts. On the surface generated by $T,S$ the first variation of the induced metric vanishes, the second order $TT$ coefficient is $-D_1w^2$, and the first order mixed entries in $(T,N)$ and $(S,X_2)$ are

$$
L_1=-D_1w,\qquad L_2=-\frac{s}{2(1+4c^2)}-\mu_2w'.
$$

By the Koszul formula the derivatives of the second fundamental form for $TT,TS,SS$ are

$$
\frac{L_1}{\mu_2}X_2,\qquad\frac{L_1'-L_2}{2\mu_1}X_1,\qquad\frac{L_2'}{\mu_2}X_2,
$$

and by the Gauss equation the coefficient of $\Delta^2$ in the numerator is

$$
Q=\frac12\left(D_1w^2\right)''+\frac{(L_1'-L_2)^2}{4\mu_1}-\frac{L_1L_2'}{\mu_2}.
$$

With $x=\tan^2\theta$, the $ww$ entry and the determinant of the Hessian of $Q$ in $(w,w')$ are

$$
\frac{2x(x+1)(5x+13)}{(5x+1)^3},\qquad\frac{512x(x+1)(x+2)}{25(x+5)^2(5x+1)^3},
$$

which are positive. The minimum is attained at

$$
w=-\frac{c(1+5x)(35x+43)}{320(x+2)},\qquad w'=-\frac{s(1+x)(35x+79)}{64(x+2)},
$$

and its value is $R(x)=(5x+4)/(800(x+2))$. Restoring the factor two gives $2R(x)|a^\perp|^2$ for the height $a$. The map $\Phi$ replaces $x$ by $1/x$, which gives (4.2).

## Appendix B. Numerical checks

Save as `check.py` and run `python check.py`. It needs numpy and scipy and takes about ten minutes.

```python
"""
Numerical checks for the almost positive metric on S^n x S^n.  Needs numpy and scipy.  Run:  python check.py

The curvature is computed from the metric itself (second-order forward-mode differentiation and the textbook
formula for the Riemann tensor), not from any formula used in the proof.

Expected output
  test_evaluator           round product and Cheeger metric reproduced to about 1e-12, tilt test about 3.2
  test_common_coefficient  ratio q_eff / q0 = 1.00000 in every row
  test_drift               q_eff / b^3 increases towards 0.04 as b decreases
  test_orthogonal          (i) sec about 1e-15, (ii) sec positive and of order b^3, (iii) no negative minimum
"""
import numpy as np
from scipy.optimize import minimize
np.set_printoptions(linewidth=200, precision=6, suppress=False)


# ---- curvature evaluator


class J:
    """Second-order jet of a scalar/array-valued function of nv variables: value v, gradient g, Hessian h."""
    __slots__ = ("v", "g", "h")
    __array_priority__ = 1000

    def __init__(self, v, g, h):
        self.v, self.g, self.h = v, g, h

    @staticmethod
    def const(c, nv):
        c = np.asarray(c, float)
        return J(c, np.zeros(c.shape + (nv,)), np.zeros(c.shape + (nv, nv)))

    @property
    def nv(self):
        return self.g.shape[-1]

    def _co(self, o):
        return o if isinstance(o, J) else J.const(np.broadcast_to(np.asarray(o, float), self.v.shape), self.nv)

    def __add__(self, o):
        o = self._co(o)
        return J(self.v + o.v, self.g + o.g, self.h + o.h)
    __radd__ = __add__

    def __neg__(self):
        return J(-self.v, -self.g, -self.h)

    def __sub__(self, o):
        return self + (-self._co(o))

    def __rsub__(self, o):
        return self._co(o) + (-self)

    def __mul__(self, o):
        if not isinstance(o, J):
            o = np.asarray(o, float)
            return J(self.v * o, self.g * o[..., None], self.h * o[..., None, None])
        a, b = self, o
        cross = a.g[..., :, None] * b.g[..., None, :]
        return J(a.v * b.v,
                 a.v[..., None] * b.g + b.v[..., None] * a.g,
                 a.v[..., None, None] * b.h + b.v[..., None, None] * a.h + cross + np.swapaxes(cross, -1, -2))
    __rmul__ = __mul__

    def fn(self, f, f1, f2):
        """Compose with a scalar function f (first and second derivatives f1, f2), elementwise."""
        v = self.v
        gg = self.g[..., :, None] * self.g[..., None, :]
        return J(f(v), f1(v)[..., None] * self.g, f1(v)[..., None, None] * self.h + f2(v)[..., None, None] * gg)

    def inv(self):
        return self.fn(lambda x: 1 / x, lambda x: -1 / x**2, lambda x: 2 / x**3)

    def __truediv__(self, o):
        if isinstance(o, J):
            return self * o.inv()
        return self * (1.0 / np.asarray(o, float))

    def __rtruediv__(self, o):
        return self.inv() * o

    def sqrt(self):
        return self.fn(np.sqrt, lambda x: 0.5 / np.sqrt(x), lambda x: -0.25 * x**-1.5)

    def __getitem__(self, k):
        return J(self.v[k], self.g[k], self.h[k])

    def sum0(self):
        return J(self.v.sum(0), self.g.sum(0), self.h.sum(0))


def dot(u, w):
    """Euclidean inner product in the ambient space.  u, w: vector jets (component axis 0) or constant vectors."""
    if not isinstance(u, J) and not isinstance(w, J):
        return float(np.dot(np.asarray(u, float), np.asarray(w, float)))
    if isinstance(u, J) and isinstance(w, J):
        return (u * w).sum0()
    if isinstance(w, J):
        u, w = w, u
    w = np.asarray(w, float)
    return J(w @ u.v, w @ u.g, np.einsum('j,jkl->kl', w, u.h))


def vec(u, nv):
    return u if isinstance(u, J) else J.const(u, nv)


def onb_perp(p):
    m = len(p)
    qq, _ = np.linalg.qr(np.column_stack([p, np.eye(m)]))
    return qq[:, 1:m].T          # rows: orthonormal basis of p^perp


def point_jets(p0, q0):
    """Orthographic coordinates z = (x, y): p = sqrt(1-|x|^2) p0 + E^T x, q = sqrt(1-|y|^2) q0 + F^T y."""
    E, F = onb_perp(p0), onb_perp(q0)
    a, b = len(E), len(F)
    nv = a + b
    gp = np.zeros((len(p0), nv)); gp[:, :a] = E.T
    hp = np.zeros((len(p0), nv, nv))
    for i in range(a):
        hp[:, i, i] = -p0
    gq = np.zeros((len(q0), nv)); gq[:, a:] = F.T
    hq = np.zeros((len(q0), nv, nv))
    for i in range(b):
        hq[:, a + i, a + i] = -q0
    return J(p0.astype(float).copy(), gp, hp), J(q0.astype(float).copy(), gq, hq), E, F


def riemann_from_cometric(cometric, p0, q0):
    """Returns (R, g, E, F): R[i,j,k,l] = g(R(e_i,e_j)e_k, e_l) with sec(X,Y) = R(X,Y,Y,X)/|X^Y|^2,
    g the metric matrix, both in the orthographic coordinate basis d/dz^i at the base point.
    The coordinate vector d/dx^i at the base point is the ambient vector (E[i], 0); d/dy^j is (0, F[j])."""
    p, q, E, F = point_jets(np.asarray(p0, float), np.asarray(q0, float))
    a, b = len(E), len(F)
    nv = a + b
    d1, d2 = len(p0), len(q0)
    zero1, zero2 = np.zeros(d1), np.zeros(d2)
    # coordinate covector dz^i = d<e_i, p> restricted: ambient covector e_i, tangential part e_i - <e_i,p> p
    cov = []
    for i in range(a):
        e = J.const(E[i], nv)
        cov.append((e - p * dot(e, p), J.const(zero2, nv)))
    for j in range(b):
        f = J.const(F[j], nv)
        cov.append((J.const(zero1, nv), f - q * dot(f, q)))
    Cv = np.zeros((nv, nv)); Cg = np.zeros((nv, nv, nv)); Ch = np.zeros((nv, nv, nv, nv))
    for i in range(nv):
        for j in range(i, nv):
            c = cometric(p, q, cov[i][0], cov[i][1], cov[j][0], cov[j][1])
            Cv[i, j] = Cv[j, i] = c.v
            Cg[i, j] = Cg[j, i] = c.g
            Ch[i, j] = Ch[j, i] = c.h
    g = np.linalg.inv(Cv)
    # derivatives of g = C^{-1}:  dg = -g dC g ;  d2g = -g d2C g + g dC_k g dC_l g + g dC_l g dC_k g
    dg = -np.einsum('ia,abk,bj->ijk', g, Cg, g)
    t1 = np.einsum('ia,abk,bc,cdl,dj->ijkl', g, Cg, g, Cg, g)
    d2g = -np.einsum('ia,abkl,bj->ijkl', g, Ch, g) + t1 + np.swapaxes(t1, 2, 3)
    # Christoffel symbols of the first kind Gam_{k,ij} = 1/2 (g_ki,j + g_kj,i - g_ij,k); second kind via C
    G1 = 0.5 * (np.einsum('kij->kij', dg) + np.einsum('kji->kij', dg) - np.einsum('ijk->kij', dg))
    G2 = np.einsum('ak,kij->aij', Cv, G1)                      # Gam^a_ij
    # R_ijkl (all indices down) = 1/2 (g_il,jk + g_jk,il - g_ik,jl - g_jl,ik) + g_ab (Gam^a_jk Gam^b_il - Gam^a_jl Gam^b_ik)
    R = 0.5 * (np.einsum('iljk->ijkl', d2g) + np.einsum('jkil->ijkl', d2g)
               - np.einsum('ikjl->ijkl', d2g) - np.einsum('jlik->ijkl', d2g))
    R += np.einsum('ab,ajk,bil->ijkl', g, G2, G2) - np.einsum('ab,ajl,bik->ijkl', g, G2, G2)
    # with this index convention R_ijkl = <R(e_k,e_l)e_j, e_i> type; sec(X,Y) = R(X,Y,X,Y)-form below
    return R, g, E, F


def cometric_matrix_jets(form, p0, q0):
    """Jets (value, gradient, Hessian) of the matrix form(dz^i, dz^j) of any symmetric bilinear form on covectors,
    in the orthographic coordinate covector basis.  Returns (Cv, Cg, Ch, E, F)."""
    p, q, E, F = point_jets(np.asarray(p0, float), np.asarray(q0, float))
    a, b = len(E), len(F)
    nv = a + b
    zero1, zero2 = np.zeros(len(p0)), np.zeros(len(q0))
    cov = []
    for i in range(a):
        e = J.const(E[i], nv)
        cov.append((e - p * dot(e, p), J.const(zero2, nv)))
    for j in range(b):
        f = J.const(F[j], nv)
        cov.append((J.const(zero1, nv), f - q * dot(f, q)))
    Cv = np.zeros((nv, nv)); Cg = np.zeros((nv, nv, nv)); Ch = np.zeros((nv, nv, nv, nv))
    for i in range(nv):
        for j in range(i, nv):
            c = form(p, q, cov[i][0], cov[i][1], cov[j][0], cov[j][1])
            Cv[i, j] = Cv[j, i] = c.v
            Cg[i, j] = Cg[j, i] = c.g
            Ch[i, j] = Ch[j, i] = c.h
    return Cv, Cg, Ch, E, F


def minv(A):
    """Inverse of a matrix jet A = (Av, Ag, Ah)."""
    Av, Ag, Ah = A
    B = np.linalg.inv(Av)
    dB = -np.einsum('ia,abk,bj->ijk', B, Ag, B)
    t1 = np.einsum('ia,abk,bc,cdl,dj->ijkl', B, Ag, B, Ag, B)
    d2B = -np.einsum('ia,abkl,bj->ijkl', B, Ah, B) + t1 + np.swapaxes(t1, 2, 3)
    return B, dB, d2B


def mmul(A, B):
    """Product of two matrix jets."""
    Av, Ag, Ah = A
    Bv, Bg, Bh = B
    v = Av @ Bv
    g = np.einsum('iak,aj->ijk', Ag, Bv) + np.einsum('ia,ajk->ijk', Av, Bg)
    c = np.einsum('iak,ajl->ijkl', Ag, Bg)
    h = np.einsum('iakl,aj->ijkl', Ah, Bv) + np.einsum('ia,ajkl->ijkl', Av, Bh) + c + np.einsum('ial,ajk->ijkl', Ag, Bg)
    return v, g, h


def madd(A, B, cb=1.0):
    return A[0] + cb * B[0], A[1] + cb * B[1], A[2] + cb * B[2]


def riemann_from_metric_jets(G):
    """Riemann tensor (same conventions as riemann_from_cometric) from the metric matrix jet G = (g, dg, d2g)."""
    g, dg, d2g = G
    Cv = np.linalg.inv(g)
    G1 = 0.5 * (dg + np.einsum('kji->kij', dg) - np.einsum('ijk->kij', dg))
    G2 = np.einsum('ak,kij->aij', Cv, G1)
    R = 0.5 * (np.einsum('iljk->ijkl', d2g) + np.einsum('jkil->ijkl', d2g)
               - np.einsum('ikjl->ijkl', d2g) - np.einsum('jlik->ijkl', d2g))
    R += np.einsum('ab,ajk,bil->ijkl', g, G2, G2) - np.einsum('ab,ajl,bik->ijkl', g, G2, G2)
    return R, g


def sec(R, g, X, Y):
    """Sectional curvature of span(X,Y); X, Y coordinate vectors (length nv)."""
    num = np.einsum('ijkl,i,j,k,l->', R, X, Y, X, Y)
    den = (X @ g @ X) * (Y @ g @ Y) - (X @ g @ Y) ** 2
    return num / den


def numer(R, X, Y):
    return np.einsum('ijkl,i,j,k,l->', R, X, Y, X, Y)


# ---------------------------------------------------------------- cometrics
def wedge2(p, a, q, b):
    """<p^a, q^b> = <p,q><a,b> - <p,b><a,q>."""
    return dot(p, q) * dot(a, b) - dot(p, b) * dot(a, q)


def cheeger(t):
    """Diagonal SO(n+1) Cheeger deformation of the round product: |al|^2+|be|^2 + t |p^al + q^be|^2."""
    def co(p, q, a1, b1, a2, b2):
        return (dot(a1, a2) + dot(b1, b2)
                + t * (wedge2(p, a1, p, a2) + wedge2(q, b1, q, b2) + wedge2(p, a1, q, b2) + wedge2(q, b1, p, a2)))
    return co


def test_evaluator():
    rng = np.random.default_rng(1)
    # Test 1: round product (t = 0), random planes: numerator = |x1^x2|^2 + |y1^y2|^2
    for n in (2, 3, 4):
        d = n + 1
        p0 = rng.normal(size=d); p0 /= np.linalg.norm(p0)
        q0 = rng.normal(size=d); q0 /= np.linalg.norm(q0)
        R, g, E, F = riemann_from_cometric(cheeger(0.0), p0, q0)
        X, Y = rng.normal(size=2 * n), rng.normal(size=2 * n)
        w = lambda x, y: (x @ x) * (y @ y) - (x @ y) ** 2
        print("round", n, numer(R, X, Y), w(X[:n], Y[:n]) + w(X[n:], Y[n:]))
    # Test 2: Cheeger t = 2 on S^3 x S^3, orthogonal pair p=e0,x=e1,q=e2,y=e3: flat; tilt gives 16 lam^2/5 (numerator on covectors)
    I4 = np.eye(4)
    R, g, E, F = riemann_from_cometric(cheeger(2.0), I4[0], I4[2])
    C = np.linalg.inv(g)
    def dual(al, be):                 # metric dual (coordinate vector) of the ambient covector pair
        cv = np.concatenate([E @ al, F @ be])
        return C @ cv
    lam = 1e-3
    U, V = dual(I4[1], 0 * I4[0]), dual(0 * I4[0], I4[3])
    print("orth flat numerator:", numer(R, U, V), " sec:", sec(R, g, U, V))
    U2 = dual(I4[1] + lam * I4[3], 0 * I4[0])
    print("tilt test:", numer(R, U2, V) / lam**2, "expected 3.2")
    # Test 3: common plane p=e0, q=cos e0 + sin e1 (same great circle), x = e1-direction, y tangent: flat
    th = 0.7
    p0 = I4[0]; q0 = np.cos(th) * I4[0] + np.sin(th) * I4[1]
    R, g, E, F = riemann_from_cometric(cheeger(2.0), p0, q0)
    C = np.linalg.inv(g)
    cvU = np.concatenate([E @ I4[1], 0 * F @ I4[0]]); cvV = np.concatenate([0 * E @ I4[0], F @ (-np.sin(th) * I4[0] + np.cos(th) * I4[1])])
    print("common flat sec:", sec(R, g, C @ cvU, C @ cvV))
    # Test 4: symmetries of R
    print("antisym check:", np.abs(R + np.swapaxes(R, 0, 1)).max(), np.abs(R - np.einsum('klij->ijkl', R)).max())


# ---- the metric


def det3(m):
    return (m[0][0] * (m[1][1] * m[2][2] - m[1][2] * m[2][1])
            - m[0][1] * (m[1][0] * m[2][2] - m[1][2] * m[2][0])
            + m[0][2] * (m[1][0] * m[2][1] - m[1][1] * m[2][0]))


def tri(x, a, b, e, c, d):
    """<x^a^b, e^c^d> for vectors (jets or constants)."""
    return det3([[dot(x, e), dot(x, c), dot(x, d)],
                 [dot(a, e), dot(a, c), dot(a, d)],
                 [dot(b, e), dot(b, c), dot(b, d)]])


def tw(x, Xi, e, Xi2):
    """<x^Xi, e^Xi2> for Xi, Xi2 lists of (coefficient, a, b) meaning coefficient * a^b."""
    tot = None
    for (c1, a1, b1) in Xi:
        for (c2, a2, b2) in Xi2:
            term = tri(x, a1, b1, e, a2, b2) * (c1 * c2)
            tot = term if tot is None else tot + term
    return tot


def codex_forms(z, a, ap, b):
    """Returns the bilinear forms (cometric of g_b^H, V, VD = V o (D,D), K, theta2 = vartheta^2) as functions
    form(p, q, v1, w1, v2, w2)."""
    z = np.asarray(z, float); a = np.asarray(a, float); ap = np.asarray(ap, float)

    def proj_w2(p, v, q, w):
        """<P(p^v), P(q^w)> with P the projection to so(z^perp): project the four vectors off z."""
        pz, vz, qz, wz = dot(p, z), dot(v, z), dot(q, z), dot(w, z)
        return (dot(p, q) - pz * qz) * (dot(v, w) - vz * wz) - (dot(p, w) - pz * wz) * (dot(v, q) - vz * qz)

    def co(p, q, v1, w1, v2, w2):
        val = (dot(v1, v2) + dot(w1, w2)
               + 2.0 * (wedge2(p, v1, p, v2) + wedge2(q, w1, q, w2) + wedge2(p, v1, q, w2) + wedge2(q, w1, p, v2)))
        if b != 0.0:
            val = val + b * (proj_w2(p, v1, p, v2) + proj_w2(q, w1, q, w2) + proj_w2(p, v1, q, w2) + proj_w2(q, w1, p, v2))
        return val

    def Lbil(p, q, v1, w1, v2, w2, e, sign):
        """Bilinear (not yet symmetrised) form: sign=+1 gives L_e, sign=-1 gives Phi^* L_e."""
        u = dot(p, q)
        Xp1 = [(0.5, p, v1), (0.5, q, w1)]
        Xp2 = [(0.5, p, v2), (0.5, q, w2)]
        Xm2 = [(0.5, p, v2), (-0.5, q, w2)]
        if sign > 0:
            return (tw(p + q, Xp1, e, Xp2) * u) * (-0.5) + (tw(q - p, Xp1, e, Xm2) * u) * 1.5
        # Phi^*: u -> -u, p+q -> p-q, q-p -> -(p+q), Xi_+ and Xi_- unchanged
        return (tw(p - q, Xp1, e, Xp2) * u) * 0.5 + (tw(p + q, Xp1, e, Xm2) * u) * 1.5

    def Lsym(p, q, v1, w1, v2, w2, e, sign):
        return (Lbil(p, q, v1, w1, v2, w2, e, sign) + Lbil(p, q, v2, w2, v1, w1, e, sign)) * 0.5

    def Kform(p, q, v1, w1, v2, w2, e, sign):
        u = dot(p, q) * float(sign)            # Phi^*: u -> -u
        Xp1 = [(0.5, p, v1), (0.5, q, w1)]
        Xp2 = [(0.5, p, v2), (0.5, q, w2)]
        coef = (u * u) * ((1 - u) * (1 - u)) * (3 - 2 * u).inv() * (-5.0 / 16.0)
        return tw(e, Xp1, e, Xp2) * coef

    def V(p, q, v1, w1, v2, w2):
        return (Lsym(p, q, v1, w1, v2, w2, a, +1) + Lsym(p, q, v1, w1, v2, w2, ap, -1)) * 2.0

    def K(p, q, v1, w1, v2, w2):
        return (Kform(p, q, v1, w1, v2, w2, a, +1) + Kform(p, q, v1, w1, v2, w2, ap, -1)) * 2.0

    def Dmap(p, q, x):
        u = dot(p, q)
        return x * (1 - u * u) - (p - q * u) * dot(x, p) - (q - p * u) * dot(x, q)

    def VD(p, q, v1, w1, v2, w2):
        return V(p, q, Dmap(p, q, v1), Dmap(p, q, w1), Dmap(p, q, v2), Dmap(p, q, w2))

    def Astar(x):                       # A_* x = (a.x) a' - (a'.x) a
        return J.const(ap, x.nv) * dot(x, a) - J.const(a, x.nv) * dot(x, ap)

    def theta(p, q, v, w):
        Aq, Ap = Astar(q), Astar(p)
        return (dot(Aq, w - Dmap(p, q, w)) - dot(Ap, v - Dmap(p, q, v))) * 0.5

    def theta2(p, q, v1, w1, v2, w2):
        return theta(p, q, v1, w1) * theta(p, q, v2, w2)

    return co, V, VD, K, theta2


def codex_metric_jets(p0, q0, z, a, ap, b, c1, c2, c3, with_D=True):
    """Metric jet of g + g (c1 (V - V o D) + c2 K + c3 vartheta^2) g at (p0, q0).  Returns (G, E, F, C0) with
    G the metric jet, E, F the coordinate frames, C0 the value of the unperturbed cometric matrix."""
    co, V, VD, K, th2 = codex_forms(z, a, ap, b)
    C = cometric_matrix_jets(co, p0, q0)
    E, F = C[3], C[4]
    g = minv(C[:3])
    W = None
    def acc(W, form, c):
        if c == 0.0:
            return W
        M = cometric_matrix_jets(form, p0, q0)[:3]
        M = (c * M[0], c * M[1], c * M[2])
        return M if W is None else madd(W, M)
    W = acc(W, V, c1)
    if with_D:
        W = acc(W, VD, -c1)
    W = acc(W, K, c2)
    W = acc(W, th2, c3)
    if W is None:
        return g, E, F, C[0]
    G = madd(g, mmul(mmul(g, W), g))
    return G, E, F, C[0]


# ---- common supports

def numer_fn(n, th, z, a, ap, b, with_D=True, c3fac=0.0):
    d = n + 1; I = np.eye(d)
    q1, q2 = I[0], I[1]
    p0 = np.cos(th) * q1 - np.sin(th) * q2; q0 = np.cos(th) * q1 + np.sin(th) * q2
    Ap = -np.sin(th) * q1 - np.cos(th) * q2       # rotation by +90 degrees in E=span(q1,q2) applied to p0: A q1 = q2? use A = q1^q2: A x = (q1.x) q2 - (q2.x) q1
    A = lambda x: (q1 @ x) * q2 - (q2 @ x) * q1
    Ap, Aq = A(p0), A(q0)
    cache = {}
    def F(tilt, Delta):
        if Delta not in cache:
            G, E, Fb, C0 = codex_metric_jets(p0, q0, z, a, ap, b, Delta, Delta**2, c3fac * Delta**2, with_D=with_D)
            cache[Delta] = (E, Fb, riemann_from_metric_jets(G)[0])
        E, Fb, R = cache[Delta]
        nrm = [I[k] for k in range(2, d)]          # normal directions to E (same for both factors)
        X = np.concatenate([E @ Ap, Fb @ Aq]).astype(float)
        Y = np.concatenate([-(E @ Ap), Fb @ Aq]).astype(float)
        m = len(nrm)
        k = 0
        for vec in (X, Y):
            for side in (0, 1):
                for j in range(m):
                    add = np.concatenate([E @ nrm[j], 0 * (Fb @ nrm[j])]) if side == 0 else np.concatenate([0 * (E @ nrm[j]), Fb @ nrm[j]])
                    vec += tilt[k] * add
                    k += 1
        return numer(R, X, Y)
    return F, 4 * (n - 1)

def qeff(F, nz, h=1e-3, hd=1e-3):
    z0 = np.zeros(nz); e = np.eye(nz) * h
    F0 = F(z0, 0.0)
    H = np.zeros((nz, nz)); ell = np.zeros(nz)
    f1p = [F(e[i], 0.0) for i in range(nz)]; f1m = [F(-e[i], 0.0) for i in range(nz)]
    for i in range(nz):
        H[i, i] = (f1p[i] - 2 * F0 + f1m[i]) / h**2
        for j in range(i + 1, nz):
            H[i, j] = H[j, i] = (F(e[i] + e[j], 0.0) - F(e[i] - e[j], 0.0) - F(-e[i] + e[j], 0.0) + F(-e[i] - e[j], 0.0)) / (4 * h**2)
        ell[i] = (F(e[i], hd) - F(e[i], -hd) - F(-e[i], hd) + F(-e[i], -hd)) / (4 * h * hd)
    Fp, Fm = F(z0, hd), F(z0, -hd)
    c2 = 0.5 * (Fp - 2 * F0 + Fm) / hd**2
    c1 = (Fp - Fm) / (2 * hd)
    return F0, c1, c2, H, ell, c2 - 0.5 * ell @ np.linalg.solve(H, ell)

def Rfun(x):
    return (5 * x + 4) / (800 * (x + 2))

def test_common_coefficient():
    rng = np.random.default_rng(3)
    for n in (2, 3):
        d = n + 1; I = np.eye(d)
        for trial in range(4):
            th = rng.uniform(0.25, 1.3)
            a = rng.normal(size=d); a /= np.linalg.norm(a)
            ap = rng.normal(size=d); ap -= (ap @ a) * a; ap /= np.linalg.norm(ap)
            z = I[d - 1]
            F, nz = numer_fn(n, th, z, a, ap, 0.0)
            F0, c1, c2, H, ell, q = qeff(F, nz)
            u = np.cos(2 * th); x = (1 - u) / (1 + u)
            aperp2 = np.sum(a[2:] ** 2); apperp2 = np.sum(ap[2:] ** 2)
            q0 = 2 * Rfun(x) * aperp2 + 2 * Rfun(1 / x) * apperp2
            print(f"n={n} theta={th:.3f} F0={F0:.1e} c1={c1:.1e} c2={c2:.6f} minHess={np.linalg.eigvalsh(H).min():.4f} q_eff={q:.6f} q0={q0:.6f} ratio={q/q0:.5f}")


# ---- the second deformation

def setup(n, th, b, e1, e2f, z, a, ap, scaled=True, rot=0.0):
    d = n + 1; I = np.eye(d)
    # common plane E = span(e1, e2f); p, q on its circle at angles rot -+ th
    p0 = np.cos(rot - th) * e1 + np.sin(rot - th) * e2f
    q0 = np.cos(rot + th) * e1 + np.sin(rot + th) * e2f
    A = lambda x: (e1 @ x) * e2f - (e2f @ x) * e1
    Ap, Aq = A(p0), A(q0)
    # normal directions to E in R^d
    Q, _ = np.linalg.qr(np.column_stack([e1, e2f, np.eye(d)]))
    nrm = [Q[:, k] for k in range(2, d)]
    cache = {}
    def F(tilt, delta):
        if delta not in cache:
            c1, c2, c3 = (delta * b, delta**2 * b**2, delta**2 * b) if scaled else (delta, delta**2, 0.0)
            G, E, Fb, C0 = codex_metric_jets(p0, q0, z, a, ap, b, c1, c2, c3)
            cache[delta] = (E, Fb, C0, riemann_from_metric_jets(G)[0])
        E, Fb, C0, R = cache[delta]
        covX = np.concatenate([E @ Ap, Fb @ Aq]) / 5.0
        covY = np.concatenate([-(E @ Ap), Fb @ Aq])
        X = C0 @ covX; Y = C0 @ covY                  # duals with respect to g_b (the same for every delta)
        k = 0
        for vec in (X, Y):
            for side in (0, 1):
                for j in range(len(nrm)):
                    add = np.concatenate([E @ nrm[j], 0 * (Fb @ nrm[j])]) if side == 0 else np.concatenate([0 * (E @ nrm[j]), Fb @ nrm[j]])
                    vec += tilt[k] * add
                    k += 1
        return numer(R, X, Y)
    return F, 4 * (n - 1)

def test_drift():
    for n in (2, 3):
        d = n + 1; I = np.eye(d)
        z = I[d - 1]; e1 = I[0]; e2f = (I[1] + z) / np.sqrt(2)
        a, ap = e1, e2f
        for th, rot in ((0.5, 0.0), (0.9, 0.4), (0.3, 1.7)):
            row = []
            for b in (0.4, 0.2, 0.1, 0.05):
                F, nz = setup(n, th, b, e1, e2f, z, a, ap, rot=rot)
                F0, c1, c2, H, ell, q = qeff(F, nz, h=2e-3, hd=2e-3)
                row.append((b, F0, c1, q / b**3, np.linalg.eigvalsh(H).min()))
            print(f"n={n} theta={th} rot={rot}:")
            for r in row:
                print(f"    b={r[0]:.2f}  F0={r[1]:.1e}  c1={r[2]:.1e}  q_eff/b^3={r[3]:.5f}  minHess={r[4]:.4f}")


# ---- orthogonal supports

def data(n):
    d = n + 1; I = np.eye(d)
    z = I[d - 1]; e1 = I[0]; e2f = (I[1] + z) / np.sqrt(2)
    return d, I, z, e1, e2f

def curv_at(p0, q0, z, a, ap, b, delta):
    G, E, Fb, C0 = codex_metric_jets(p0, q0, z, a, ap, b, delta * b, delta**2 * b**2, delta**2 * b)
    R, g = riemann_from_metric_jets(G)
    return R, g, E, Fb

def dualvec(g, E, Fb, v, w):
    return np.linalg.solve(g, np.concatenate([E @ v, Fb @ w]))

def test_orthogonal():
    rng = np.random.default_rng(7)
    for n in (3, 4):
        d, I, z, e1, e2f = data(n)
        a, ap = e1, e2f
        b, delta = 0.3, 0.15
        print(f"--- n = {n}, b = {b}, delta = {delta}")
        # (i) orthogonal pair with F perpendicular to z: p, x arbitrary orthonormal; q, y orthonormal, perpendicular to p, x, z
        for trial in range(3):
            M = rng.normal(size=(d, d))
            # build q,y first perpendicular to z, then p,x perpendicular to q,y
            Qm, _ = np.linalg.qr(np.column_stack([z, M]))
            q0, y = Qm[:, 1], Qm[:, 2]
            Pm, _ = np.linalg.qr(np.column_stack([q0, y, rng.normal(size=(d, d))]))
            p0, x = Pm[:, 2], Pm[:, 3]
            R, g, E, Fb = curv_at(p0, q0, z, a, ap, b, delta)
            U, V = dualvec(g, E, Fb, x, 0 * x), dualvec(g, E, Fb, 0 * y, y)
            print("  (i) type-(1) pair: sec =", sec(R, g, U, V), "  p.z =", round(float(p0 @ z), 3), " x.z =", round(float(x @ z), 3))
        # (ii) generic orthogonal pair
        for trial in range(3):
            Qm, _ = np.linalg.qr(rng.normal(size=(d, d)))
            p0, x, q0, y = Qm[:, 0], Qm[:, 1], Qm[:, 2], Qm[:, 3]
            for bb in (0.3, 0.15):
                R, g, E, Fb = curv_at(p0, q0, z, a, ap, bb, delta)
                U, V = dualvec(g, E, Fb, x, 0 * x), dualvec(g, E, Fb, 0 * y, y)
                print(f"  (ii) generic pair, b={bb}: sec = {sec(R, g, U, V):.3e}  sec/b^3 = {sec(R, g, U, V)/bb**3:.4f}")
        # (iii) local minimisation near a type-(1) pair, at nearby base points
        Qm, _ = np.linalg.qr(np.column_stack([z, rng.normal(size=(d, d))]))
        q0, y = Qm[:, 1], Qm[:, 2]
        Pm, _ = np.linalg.qr(np.column_stack([q0, y, rng.normal(size=(d, d))]))
        p0, x = Pm[:, 2], Pm[:, 3]
        worst = np.inf
        for trial in range(12):
            dp = 0.08 * rng.normal(size=d); dq = 0.08 * rng.normal(size=d)
            if trial == 0:
                dp *= 0; dq *= 0
            p1 = p0 + dp; p1 /= np.linalg.norm(p1); q1 = q0 + dq; q1 /= np.linalg.norm(q1)
            R, g, E, Fb = curv_at(p1, q1, z, a, ap, b, delta)
            nv = 2 * n
            f = lambda w: sec(R, g, w[:nv], w[nv:])
            xx = x - (x @ p1) * p1; yy = y - (y @ q1) * q1
            w0 = np.concatenate([dualvec(g, E, Fb, xx, 0 * xx), dualvec(g, E, Fb, 0 * yy, yy)])
            best = np.inf
            for s in range(6):
                r = minimize(f, w0 + (0.0 if s == 0 else 0.05) * rng.normal(size=2 * nv), method='BFGS', options={'gtol': 1e-13, 'maxiter': 3000})
                best = min(best, r.fun)
            worst = min(worst, best)
            print(f"  (iii) point offset {np.linalg.norm(dp)+np.linalg.norm(dq):.3f}: local min sec = {best:.3e}")
        print("  (iii) smallest local minimum found:", worst)


if __name__ == "__main__":
    for test in (test_evaluator, test_common_coefficient, test_drift, test_orthogonal):
        print("=====", test.__name__, flush=True)
        test()
```
