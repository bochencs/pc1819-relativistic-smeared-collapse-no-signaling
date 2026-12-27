# Directed cycles for the strict Ricci prescription

This supplement concerns the geometric part of PC-001819. It uses exactly the future-pointing exponential map with fixed **proper** duration \(\tau\). Every point passes the nondegeneracy test in arXiv:2608.26474v1 §6.2.2. For an open family of time-oriented periodic metrics and every Poisson intensity \(0<\lambda<\infty\), the second deletion removes positive density and still leaves positive density. Thus one cannot omit the cycle rule even for this curvature prescription. The field solution in [PROOF](PROOF.md) uses another metric and has no cycles.

## 1. A three-cycle from prescribed Ricci directions

Start with the ultrastatic metric \(g_0=-dt^2+h\) in PROOF §1. Write \(B={\rm Ric}_h^\sharp\), viewed as a positive endomorphism. Choose \(\tau>0\) small compared with the injectivity radius, with
\[
 2\tau/\max{\rm spec}(B)>\tau-\sin\tau.
\]
On the slice \(t=0\) choose a geodesic equilateral triangle with vertices \(p_i\), indices modulo 3, and side \(\tau\). Indeed from \(p_1\) take two radius-\(\tau\) rays and vary their angle from zero to \(\pi\). The opposite distance varies continuously from zero to \(2\tau\). At each \(p_i\) let \(a_i,b_i\) be the unit initial tangents to \(p_{i-1},p_{i+1}\) respectively. They are distinct. Take a smooth real function \(F\) on \(\Sigma\) with
\[
 F(p_i)=0,\qquad
 \nabla F(p_i)=[2\tau B(p_i)^{-1}-(\tau-\sin\tau)I]^{-1}(a_i-b_i).
\]
Disjoint normal coordinate balls and cutoffs of linear functions realize these jets.

Use the spacetime metric
\[
 g_\epsilon=e^{2\epsilon\sin(t) F(p)}g_0.
\]
This description constructs a metric. The collapse prescription uses only that metric, time orientation and \(\tau\), with no marked triangle or assigned velocity. For all sufficiently small \(\epsilon\) the four simple real Ricci eigenvalues persist uniformly on the compact period cell by continuity of the simple roots. The timelike eigenline remains timelike. The causal cones and Cauchy leaves agree with those of \(g_0\) as sets. For any candidate \(x\), let \(y_\epsilon(x)\) be the endpoint at proper parameter \(\tau\) of the geodesic with initial velocity the future unit timelike Ricci eigenvector. The assigned diamond is \([x,y_\epsilon(x)]\). These geodesics exist and are uniformly close to the unperturbed segments by smooth dependence on the compact period cell.

At \(x_i=(0,p_i)\) the conformal exponent \(\omega=\epsilon\sin(t)F(p)\) and its first derivatives vanish. Its only nonzero Hessian components there are the mixed ones \(\epsilon\,dF\). In four dimensions the Ricci change there is \(-2\nabla^2\omega-g_0\Box_{g_0}\omega\). The spatial part of the timelike eigenvector equation therefore gives
\[
 u_\epsilon(x_i)=\partial_t+
 2\epsilon B(p_i)^{-1}\nabla F(p_i)+O(\epsilon^2).
\]
The time component has no linear change by unit normalization.

Use spatial normal coordinates at \(p_i\) and vary the geodesic with respect to \(\epsilon\) at zero. Along the unperturbed curve \((v,p_i)\) the spatial first variation \(Z\) and time first variation \(T\) satisfy
\[
 Z''(v)=-\sin(v)\nabla F(p_i),\quad Z'(0)=2 B(p_i)^{-1}\nabla F(p_i),
 \qquad T''(v)=T'(0)=0,\qquad Z(0)=T(0)=0.
\]
Indeed the conformal connection addition is
\(d\omega(X)Y+d\omega(Y)X-g_0(X,Y)\nabla^{g_0}\omega\). Applied to two time vectors its spatial part is \(\nabla_h\omega\) and its time part is \(\partial_t\omega\), zero on the reference curve. The product connection has vanishing time-time coefficients identically. Since \(\int_0^\tau(\tau-v)\sin v\,dv=\tau-\sin\tau\), the endpoint has coordinates
\[
 y_\epsilon(x_i)=\big(\tau+O(\epsilon^2),\
 \exp_{p_i}[\epsilon(a_i-b_i)+O(\epsilon^2)]\big). \tag{1}
\]
First variation of distance to \(p_{i-1}\) at \(p_i\) has gradient \(-a_i\). Thus the new endpoint has spatial distance
\(\tau-\epsilon(1-\langle a_i,b_i\rangle)+O(\epsilon^2)\) to \(p_{i-1}\).
Its distance to \(p_{i+1}\) has the **plus** sign before the linear term.

A causal arrow from one future-directed diamond to another is equivalent to precedence of the first center before the second endpoint. Causality for \(g_\epsilon\) is exactly the time-versus-distance comparison for \(g_0\). For small fixed \(\epsilon>0\) we get precisely \(x_{i-1}\to x_i\) around the triangle, with all reverse comparisons strictly false. All centers are pairwise spacelike. Both tests are strict and persist in a product of small open candidate windows. They also persist under sufficiently small smooth periodic changes of the metric. For this last assertion the timelike curves persist by openness. The failed comparisons have a strict margin against a slightly wider product cone, and endpoint dependence is continuous. One may restrict throughout to small periodic conformal changes if desired.

## 2. Why both densities are positive

Here is a general argument, including cycles of unbounded length. Assume a periodic metric with compact spatial section, a global time coordinate strictly increasing on future causal curves, and a periodic assignment of diamonds from each center to an endpoint at time at most \(D\) later. In our example \(D=2\tau\) works. Every arrow decreases time by at most \(D\). A time slab of width strictly greater than \(D\) devoid of candidates therefore forbids any right-to-left passage. No directed cycle can cross it. Nor can a pairwise deletion connect its two sides.

Use any block of duration \(P\) equal to an integer multiple of the period and much larger than \(D\), with a translated cycle window from §1 in its middle. Let \(V_P\) be the four-volume of the block. For three disjoint windows of volumes \(v_1,v_2,v_3>0\) at distance greater than \(D\) from both temporal ends, the probability of one candidate per window and none elsewhere in the block is
\[
 e^{-\lambda V_P}\lambda^3 v_1v_2v_3>0.
\]
No candidate outside the block can conflict with these points. They pass the pairwise deletion and are then all removed by the cycle rule. In contrast one candidate in a fixed middle window of volume \(v>0\), with the rest of the block empty, has probability \(e^{-\lambda V_P}\lambda v>0\). This candidate survives even the full rule. Both events recur at positive frequencies by independence of successive blocks.

For completeness the exact densities exist, even though the cycle test need not be local. Every full empty block separates all pairwise and cycle decisions across it. Almost surely there are empty blocks arbitrarily far in both time directions. Given any block, the decision is determined by a finite graph between the nearest exterior empty blocks. The block counts are therefore measurable, integrable functions of the stationary ergodic two-sided sequence of independent identically distributed blocks. The ergodic theorem gives almost sure limits equal to their means divided by \(V_P\). The positive lower bounds above apply to these limits.

There is also an effective finite-volume characterization. To approximate the mean survivor count per block, truncate to \(n\) additional blocks on each side, apply both deletions and count the central survivors. The absolute error in mean is at most
\[
 2\lambda V_P(1-e^{-\lambda V_P})^n.
\]
The only possible error occurs in the absence of an empty block on one or both sides. This event is independent of the original central count, which bounds the discrepancy. In particular a removal at the second stage is a genuine positive-density correction here, even though none is needed in the ultrastatic model.
