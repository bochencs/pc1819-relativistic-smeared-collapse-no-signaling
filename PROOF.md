# PC-001819. Ricci-selected collapses of a propagating scalar field

## Result and scope

Consider the fixed curved spacetime and Born rule below. Both the Poisson intensity \(\lambda>0\) and the resolution \(\sigma>0\) can be arbitrary. Choose a sufficiently small proper duration \(2a>0\). Start each diamond at its candidate point, as in the future-directed prescription in Muciño, Okon, Sudarsky and Wiedemann, arXiv:2608.26474v1 §§6.2.1–2. We also solve the centered-diamond variant. The following conclusions hold simultaneously.

* The Ricci discriminant is nonzero everywhere. The metric and time orientation specify the diamonds. No additional velocity field or slicing is an input.
* The retained relation is acyclic. The density is \(\lambda e^{-\lambda W}\) with \(W\) in (2). A set of **spacelike** pairs with positive density survives, has a forced relative order, and has order-dependent collapse statistics.
* The model uses a massive Klein–Gordon field with finite mean energy added per event. The joint statistics of ordinary local experiments obey operational no-signaling, also with entanglement and adaptive records.
* Even all collapse readings may be made available. Give each reading to an observer on the center worldline a proper time \(\ell\ge0\) after that event. With the controls in §5, no-signaling holds **if and only if** \(\ell\ge 2a\) in the future-directed version, or \(\ell\ge a\) in the centered version. In particular immediate access fails after averaging over both the outcomes and the candidate process.

Section 7 gives a separate flat-space obstruction. [EXPANDING](EXPANDING.md) treats a nonparallel Ricci direction and a time-dependent geometry. [CYCLES](CYCLES.md) exhibits genuine three-cycles for a third geometry. The results concern specified fixed backgrounds. They impose no law of gravitational back-reaction, no invariant vacuum under collapses and no bounded total heating over infinite time.

## 1. The metric and its intrinsic clock

Use signature \((-+++)\). Take \(M=\mathbb R\times\Sigma\) with metric \(-dt^2+h\). On \(\Sigma=SU(2)\) take a left-invariant metric with orthonormal frame satisfying
\[
 [e_2,e_3]=c_1 e_1,\quad [e_3,e_1]=c_2 e_2,\quad
 [e_1,e_2]=c_3 e_3,\qquad (c_1,c_2,c_3)=(4,5,6).
\]
For brackets normalized to unit structure constants, rescale the original \(i\)-th vector by \(\sqrt{c_j c_k}\), with \(i,j,k\) cyclic. The frame only describes the metric. The spatial Ricci eigenvalues are
\[
 \rho_i=\tfrac12(c_i^2-(c_j-c_k)^2),\qquad
 (\rho_1,\rho_2,\rho_3)=(15,21,35)/2.
\]
Indeed \(2\langle\nabla_i e_j,e_k\rangle=c_k-c_i+c_j\) for cyclic indices, with the remaining entries by skew symmetry and \(\nabla_i e_i=0\). Substitution into \(R(X,Y)=[\nabla_X,\nabla_Y]-\nabla_{[X,Y]}\) gives the displayed diagonal Ricci tensor. The spacetime Ricci endomorphism adds the simple eigenvalue 0 with timelike eigendirection. Thus \(\Delta_R\ne0\) in the strict sense of the source's (50)–(51), even though the spacetime is homogeneous.

The future unit timelike eigenvector \(u=\partial_t\) is parallel. Its orthogonal leaves are the compact Cauchy surfaces \(t=\text{constant}\). Their order and all time differences are intrinsic. Every time-oriented isometry preserves the construction. There is a distinguished rest frame **of this metric**. The claim concerns covariance on this geometry and its isometric copies, with no free choice of frame. The source distinguishes fixed-background field theory from back-reaction in §6.2.4.

## 2. Survival and the order

Write \(d\) for spatial geodesic distance and \(V(r)\) for the volume of a geodesic ball of radius \(r\), independent of its center. Take \(a\) so small that \(8a\) is below the spatial injectivity radius and satisfies the local wave estimate in §3. Use candidate centers from a Poisson process of intensity \(\lambda\) per invariant four-volume. Use either one fixed pair
\[
 (L,H)=(0,2a)\quad\text{or}\quad (a,a).
\]
For \(x=(t,p)\) use the closed causal diamond \(D_x\) from \((t-L,p)\) to \((t+H,p)\). Both points are obtained by proper-time translation along \(u\). The center refers to the candidate \(x\) throughout.

For a second candidate \(y=(t+s,q)\), \(s\ge0\), let \(r=d(p,q)\). In this product metric causal precedence means time gap at least spatial distance. Transitivity and the two extreme tips therefore give
\[
 D_x\longrightarrow D_y\ \Longleftrightarrow\ r\le 2a+s,\qquad
 D_y\longrightarrow D_x\ \Longleftrightarrow\ r\le 2a-s. \tag{1}
\]
Equality and equal-time pairs have zero Poisson factorial measure. A spacelike conflict is exactly \(s<r\le 2a-s\). Delete both members of every such pair in the original process. Every remaining one-way arrow increases \(t\), as does every timelike center order. Hence there is no cycle. Incomparable pairs have wholly spacelike diamonds and commute in §4. The clock order thus implements the prescription. On any finite slab every other linear extension gives the same field instrument indexed by the labeled outcomes, by adjacent swaps of incomparable events.

An inserted center survives exactly when its conflict set, of volume
\[
 W=2\int_0^a [V(2a-s)-V(s)]\,ds,\qquad
 \lambda_{\rm ret}=\lambda e^{-\lambda W}, \tag{2}
\]
contains no other candidate. The intensity follows from Poisson insertion and the void probability. Define a pair window by
\[
 3a<s<13a/4,\qquad 7a/2<r<15a/4. \tag{3}
\]
These centers are spacelike. They have a one-way arrow and have disjoint conflict neighborhoods since each neighborhood extends at most \(a\) in time. The density of such ordered retained pairs, per four-volume of first centers, is
\[
 \lambda^2 e^{-2\lambda W}\,(a/4)[V(15a/4)-V(7a/2)]>0.
\]
This uses the two-point Poisson insertion formula. Both densities hold almost surely. Counts by unit slabs of first centers have finite expectation and depend on a bounded time enlargement of each slab. Split into finitely many residue classes with disjoint enlargements and apply the independent strong law in each class. End slabs have negligible contribution, also for continuous time by monotonicity. This geometry is sampled on the full spacetime. Dynamics can start on any initial leaf without preparing a state in the infinite past.

## 3. A short-time positive wave kernel

Take \(m=1\), \(\Omega=(-\Delta_h+m^2)^{1/2}\) with nonpositive Laplacian, and \(S_s=\sin(s\Omega)/\Omega\). We prove positivity on a sufficiently short interval. This step will give a strict sign for two distinct signaling and order tests. Mere finite propagation would give only a support bound.

For \(r=d(p,q)\) below the injectivity radius put
\[
 d{\rm vol}_h(p)=r^2 j_q(r,n)\,dr\,dn,\quad
 p=\exp_q(rn),\qquad U(p,q)=j_q(r,n)^{-1/2}.
\]
Here \(dn\) is area on the unit sphere. The smooth positive normal-coordinate density has expansion
\(j_q=1-r^2{\rm Ric}_q(n,n)/6+O(r^3)\), by the Jacobi equation for the differential of the exponential map. Thus \(\Delta_p U(q,q)={\rm Scal}_h/6>m^2\). Compactness gives a uniform neighborhood where \(k(p,q)=(\Delta_p U)/U-m^2>0\).

For short positive times let \(G_s\) and \(K_s\) have spatial kernels
\[
 G_s(p,q)=\frac{U(p,q)}{4\pi r}\delta(s-r),
 \qquad K_s(p,q)=k(p,q)G_s(p,q).
\]
Both are positive measures, with row and column masses \(O(s)\). For the row bound use polar coordinates about \(p\) and uniform boundedness of both densities. In the wave operator applied in \(p\), the term \((\partial_r\log j_q)\partial_r\) in the radial Laplacian cancels the cross derivative by \(2\partial_r U+U\partial_r\log j_q=0\). The flat radial wave kernel then gives
\[
 (\partial_s^2-\Delta_p+m^2)G_s=-K_s,\qquad
 G_0=0,\quad \partial_sG_0=I.
\]
The initial data follow directly by integrating a test function in polar coordinates. All kernels here are used strictly before any cut locus. In particular this argument requires no sign assumption on the global propagator.

Write \((A*B)_s=\int_0^s A_{s-v} B_v\,dv\). Duhamel gives \(S=G+S*K\). Indeed \(G\) acting on smooth data is a smooth spherical integral with the indicated equation and initial data. The Schur bound gives \(\|K_s\|_{2\to2}\le Cs\) and the spectral theorem gives \(\|S_s\|\le s\). The remainder \(S*K^{*n}\) has norm at most \(C^n s^{2n+1}/(2n+1)!\). All terms \(G*K^{*j}\) preserve nonnegativity. For nonnegative smooth \(g,h\) and \(0<s<8a\) we obtain
\[
 \langle g,S_s h\rangle\ \ge\ \langle g,G_s h\rangle. \tag{4}
\]
Choose \(a\) small enough for this proof and \(2am<\pi/2\). A positive direct contribution needs only a pair of strictly positive patches meeting along a nontrivial light cone.

## 4. The collapse instrument and its energy cost

Use the real free scalar field in the interaction picture. In the symmetric Fock representation over \(L^2(\Sigma;\mathbb C)\), with the inner product linear in the second variable, set
\[
 k_f=\int dt\,(2\Omega)^{-1/2}e^{it\Omega} f(t,\cdot),\qquad
 \phi(f)=a^*(k_f)+a(k_f),\qquad W(f)=e^{i\phi(f)}.
\]
Here \(f\) is real smooth and compactly supported. The commutator on finite particle vectors is \(i E(f,g)I\), where
\[
 E(f,g)=2\operatorname{Im}\langle k_f,k_g\rangle
 =\iint dt\,ds\,\langle f(t),S_{s-t} g(s)\rangle.
\]
Equivalently \(W(f)W(g)=e^{-iE(f,g)/2}W(f+g)\). We use bounded Weyl operators and spectral functions below. Finite propagation gives \(E=0\) for spacelike supports, so all the corresponding spectral functions commute. Field and momentum controls on a leaf use the same formulas with time delta functions and their first derivatives, smeared smoothly in space.

Take \(f_x\) a positive interior bump on the whole diamond. For example, with \(v\) time relative to \(x\), \(r\) distance to its spatial location and \(\chi(w)=e^{-1/w}\) for \(w>0\), zero otherwise, take
\[
 f_x=\chi((v+L)^2-r^2)\,\chi((H-v)^2-r^2)
 \quad(-L<v<H)
\]
and extend by zero. Smoothness at the tips follows from flatness of \(\chi\) there on the nonzero region. Its support avoids the cut locus. The spatial constant mode of \(k_{f_x}\) is nonzero by positivity and \(2am<\pi/2\), after removing the phase \(e^{itm}\) of the center.

At the clock time of \(x\), make an objective update with \(Q_x=\phi(f_x)\), real outcome \(z\), and Kraus density
\[
 M_x(z)=(2\pi\sigma^2)^{-1/4}\exp[-(z-Q_x)^2/(4\sigma^2)].
\]
The probability density is \({\rm tr}(M_x(z)\rho M_x(z))\) and the posterior is the normalized numerator state. The spectral theorem gives \(\int M_x(z)^2dz=I\). In particular this is a linear instrument on unnormalized states with no state-dependent selection of smearing or intensity. The full finite history is defined by composing these instruments and laboratory operations in clock order. Ties with preassigned times are null for the Poisson process. For deliberately synchronized operations fix an order at equal times in the protocol.

One can evaluate the observable from the Cauchy data at the event time alone. If \((\varphi_t,\pi_t)\) are the field and its velocity on that leaf, then
\[
 Q_x=\varphi_t\left(\int \cos(v\Omega)f_x(t+v)\,dv\right)
 +\pi_t\left(\int S_v f_x(t+v)\,dv\right). \tag{5}
\]
The two coefficients are smooth and supported on \(\overline B_H(p)\). Indeed every point of the diamond has spatial radius plus \(|v|\) at most \(H\) since \(H\ge L\). Finite propagation now gives the support inclusion. Formula (5) specifies the update even when later events intervene inside the diamond. It does not use the later interacting state.

Integrating out a reading gives the adjoint channel
\[
 \Phi_x^*(A)=\mathbb E_\xi\, W(\xi f_x)^* A W(\xi f_x),\qquad
 \xi\sim N(0,1/(4\sigma^2)),\qquad
 \Phi_x^*(W(g))=e^{-E(f_x,g)^2/(8\sigma^2)}W(g). \tag{6}
\]
Indeed the integral of the two scalar Gaussian Kraus factors at spectral values \(b,b'\) is \(\exp[-(b-b')^2/(8\sigma^2)]\). The same kernel is the characteristic function of \(\xi\) at \(b-b'\). One may first test on rank-one operators using the two spectral measures, then use normality. The Weyl relation proves the second identity. In particular the channel preserves **every** algebra generated by local Weyl operators, even where the supports overlap. The averaged channels in (6) commute. The selective laws do not reduce to those channels.

For (3) all times in \(D_y\) are later than all times in \(D_x\), with gaps below \(8a\). The direct light cone connects their interiors. Indeed take spatial arguments \(p,q\), and two offsets strictly between \(-L\) and \(H\) with difference \(r-s\in(0,2a)\). Nearby arguments give positive mass in (4), by integrating the delta function in the second time variable. Thus \(E(f_x,f_y)>0\). The two observables fail to commute. If \(x\) goes first and its reading is marginalized, the characteristic function of the \(y\) reading acquires the extra factor
\[
 e^{-\theta^2 E(f_x,f_y)^2/(8\sigma^2)}.
\]
It differs from the reverse-order marginal near \(\theta=0\) for every input state. This two-event test can be made in isolation at positive density by also requiring the finite intervening slab to have no other candidates. Such an additional Poisson void costs only a strictly positive factor. Consequently the canonical order has observable content even with the delayed readings of §5.

For the vacuum-subtracted energy \(H_0=d\Gamma(\Omega)\), one collapse adds exactly
\[
 \Delta=\frac{\|\Omega^{1/2}k_{f_x}\|^2}{4\sigma^2}
 \quad\text{in mean}. \tag{7}
\]
This number is positive, finite and independent of \(x\) and of the incoming finite-energy state. In each mode, conjugation by \(W(\xi f_x)\) shifts the annihilator by the scalar \(i\xi(k_{f_x})_j\). The linear term vanishes on averaging and the square gives (7) on summing. Monotone convergence applies to the positive finite-mode energies on both sides. Smooth smearing gives finiteness already by \(\|\Omega^{1/2}k_{f_x}\|\le2^{-1/2}\int\|f_x(t)\|_2dt\). In the absence of laboratory driving the exact expected energy increase per four-volume is \(\lambda_{\rm ret}\Delta\). This gives a finite heating rate, with no conservation claim.

## 5. Which operational choices are covered

Let \(A,B\) be fixed compact, wholly spacelike separated laboratory windows common to all branches, including adaptive ones. Use arbitrary finite protocols with finitely many scheduled intervention times. At a time \(s\) allow a laboratory any normal instrument with bounded Kraus operators in its local field algebra on that leaf and its private ancillas. Require the spatial field support to be compact in the laboratory section. One may choose instruments using that laboratory's own previous classical records, retaining quantum memories as well. Allow initial entanglement between all systems. Laboratory choices are interventions, with no dependence of the initial state or candidate process on the tested setting. Summing the sender's outcomes is essential. Postselection at the sender is outside the no-signaling statement.

The unscheduled collapse events occur independently of these controls as to geometry, with state-dependent Born outcomes. Release a reading at \((t+\ell,p)\), or keep it entirely unobserved. A released classical reading may thereafter be copied along causal paths. We test the full joint distribution of the receiver's records, including any such accessible readings. The release model fixes where information can be obtained. It allows no manipulation of the collapse law, geometry or release delay. There is no third-party operation acting jointly on spacelike-separated laboratories. The statements include spacetime-smeared Weyl controls implemented with both Cauchy coefficients supported inside the corresponding laboratory section.

For a compact spatial set \(F\) write \(\mathcal A_s(F)\) for the intersection over open neighborhoods of \(F\) of the von Neumann algebras generated by field and momentum Weyls supported in those neighborhoods on the leaf \(s\). Two facts follow directly from the canonical commutation relations and finite propagation.

1. Disjoint compact sets on the same leaf give commuting algebras. For \(r<s\), \(\mathcal A_s(F)\subseteq \mathcal A_r(F^{s-r})\), where \(F^b\) is the closed spatial \(b\)-neighborhood. Indeed, for every open neighborhood of \(F^{s-r}\) one can slightly enlarge \(F\) before propagating its Cauchy data and still land inside that neighborhood.
2. Equation (6) maps \(\mathcal A_s(F)\) into itself for every event. It suffices to check the Weyl generators for each open neighborhood, since their span is an algebra and the map is normal.

**Sufficiency.** Assume \(\ell\ge H\). Condition on the event geometry in a finite history. Let \(B_0\) be the receiver window, including the sites where classical readings are collected. Set
\[
 F_s=\{q:(s,q)\in J^-(B_0)\}.
\]
All readings released in \(J^-(B_0)\) may be retained jointly for this test. At the time \(t\) of every such event, \(\overline B_H(p)\subseteq F_t\) by \(\ell\ge H\). Thus (5) places every selective Kraus operator needed for this record in \(\mathcal A_t(F_t)\).

Propagate a bounded receiver test backwards, with the identity on the sender's ancillas. At every stage it belongs to \(\mathcal A_s(F_s)\) tensored with the receiver's ancilla algebra, for each fixed available earlier receiver history. Between times this follows from \(F_s^{s-r}\subseteq F_r\). Receiver operations and the retained collapse instruments have their Kraus operators in that algebra. Every other collapse acts on the test by (6) and preserves it as a local observable. At each sender step the test commutes with all sender Kraus operators. Their sum over outcomes therefore leaves the test unchanged. This is true for every branch of the sender's earlier history, so backward induction removes even adaptive sender choices. A reading unavailable at the receiver may control a sender operation. The same elimination makes the later test independent of that control before the corresponding collapse is averaged. For continuous records these steps are weak operator integrals of bounded tests against normal instruments. They also follow first for simple record tests and then by bounded monotone limits.

The resulting probability is independent of the sender setting for every fixed geometry. Averaging over the experiment-independent geometry proves the assertion. This argument also covers an initial leaf with no observations until later and any geometry-dependent pattern of receiver access within \(B_0\). With no available collapse readings all collapses use (6), without any delay condition.

## 6. Necessity of the delay

Suppose \(0\le\ell<H\). Place a prospective event at \(y=(s,q)\) with \(s=3a\). A source at \((0,p)\) can be chosen with
\[
 s+\ell<d(p,q)<s+H. \tag{8}
\]
Use a nonnegative smooth spatial test \(g\) supported sufficiently close to \(p\), strictly positive there. The sender chooses identity or the local unitary \(e^{i\varphi_0(g)}\). Denote the corresponding time-zero smearing by \(g_0\). Equation (4) gives
\[
 E(g_0,f_y)>0.
\]
Indeed all smearing times are positive, and at the strictly interior time \(d(p,q)\) the spatial point \(q\) contributes to the direct light cone from \(p\). Positivity persists on a small open window \(U\) about \(y\). By the first strict inequality in (8), the release window \(U+(\ell,0)\) and the source laboratory can be taken wholly spacelike. These windows are fixed before sampling the process.

Let the receiver use the first retained center in \(U\) and output a separate symbol if there is none. The probability of an event is positive by (2) and is the same for both settings. Conditional on geometry with selected center \(y'\), sum all preceding post-source readings. Their adjoints multiply \(W(\theta f_{y'})\) by positive scalar factors from (6). The source shifts the law of the chosen reading by the deterministic amount \(E(g_0,f_{y'})\), independently of all these factors. This follows by taking the characteristic function of its Gaussian POVM, \(e^{-\sigma^2\theta^2/2} W(\theta f_{y'})\). Later events cannot change an existing record. For example the expected value of the bounded test \(\arctan z\), set to zero on the separate symbol, strictly increases for every geometry with a selected event. Thus the change persists on averaging, without postselection or knowledge of the unseen candidates. This proves the strict converse.

For the future-directed diamonds there is also a spatial version of the obstruction. In (5) the momentum coefficient pairs strictly positively with every nonzero nonnegative smooth function supported inside \(B_H(p)\). To use the direct cone in (4), for distance \(r_0<H\) from \(p\) to a test point, choose \(v>0\) and a point of distance \(v\) from the test point in the interior of the radius \(\min(v,H-v)\) section. For \(0<r_0<H\) one can take \(v=r_0\) and that point to be \(p\). Every nonzero smooth test contains such a point. Thus if the past of a proposed release misses an open part of the event-time ball, a local field kick there shifts the reading. The kick can be made just before the event by continuity. Conversely containment of that ball in the release past is exactly the support condition sufficient in §5. The explicit windows above establish the stochastic converse for the stated worldline releases.

## 7. Why random directions alone cannot do this in Minkowski space

Here is a complement with different hypotheses. In \(1+d\) dimensional Minkowski spacetime, \(d\ge1\), suppose the marked center process has a jointly translation- and proper orthochronous Lorentz-invariant law. Assume finite strictly positive mean intensity. Allow dependence among all centers and marks. Even an assignment depending on the entire unmarked process and extra randomness is covered if this joint invariance holds.

At a typical center translate its mark back to the origin. Its probability law is Lorentz invariant. To see this, the expected count with recentered mark in a measurable class \(C\), as a measure on center position, is translation invariant and locally finite. It is a constant times volume. Divide that constant by the unmarked intensity to get a probability \(\mu(C)\). Lorentz transformations preserve volume and transform the recentered marks by their ordinary linear action, proving invariance of \(\mu\).

For any nonempty bounded support \(D\) of a recentered mark, consider
\[
 R_{j,\pm}=\sup_{z\in D}|z^0\pm z^j|.
\]
Assume these random suprema are measurable, as for compact random sets. An axial boost dilates each by an arbitrary positive factor. A finite nonnegative random variable with this invariance vanishes almost surely, by partitioning the positive line into dyadic intervals. The finitely many coordinates force \(D\subseteq\{0\}\). Even an unbounded region of finite positive volume is impossible. Average its normalized volume measure under \(\mu\) to obtain a Lorentz-invariant probability on vectors. The same argument on singletons forces this probability to be concentrated at zero. This contradicts absolute continuity. More generally the argument applies to any covariantly assigned finite nonzero positive measure, including the total variation of a signed smearing measure. Its normalized law can only charge the center.

These arguments can be applied after restricting to centers carrying the indicated nontrivial mark, or after any invariant thinning with positive intensity. Zero intensity implies almost sure emptiness by countable bounded exhaustion. Thus fully invariant finite-intensity disorder in flat space supplies no extended finite marks of these kinds. The obstruction does not apply to a law with velocity or state data that break boost invariance.

## 8. Comparison and limits

Qingyun Qian's Commons #6661 treats aligned diamonds on Minkowski space with a supplied uniform timelike velocity, nonpropagating spins and latent readings. Equation (2) uses the same Poisson conflict calculation with the curved spatial volume. Substituting \(V(r)=V_3r^3\) recovers \(W=7 V_3 a^4\). The extra conclusions here use a metric satisfying the source's strict Ricci test, propagation, positive-density **spacelike ordered** noncommutation, and an exact public-access threshold. The averaged Weyl representation still plays a role. The support proof must handle field propagation and genuinely selective instruments for the readings that can reach the receiver. Replacing those instruments indiscriminately by random Weyl operators would miss (8).

No part claims that all local instruments are causal when used as unconstrained intermediate relays. We specify two separate labs, causal copying of readings and the stated collapse dynamics between operations. A subsequent lab cannot control past candidate geometry by an intervention. Changing the mark process by matter-dependent feedback would require a new analysis. The flat obstruction is conditional on a joint invariant law, while the curved realization uses a specified time-oriented metric as in the fixed-background discussion of the source.
