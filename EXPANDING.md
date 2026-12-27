# A nonparallel Ricci direction with the same operational threshold

Use the future-endpoint model of [PROOF](PROOF.md) on
\[
 g=b(t)^2(-dt^2+h),
\]
where \(h\) is the same anisotropic metric. Take \(b\) smooth, positive, nonconstant, periodic with period \(P\), and sufficiently close to 1 in \(C^2\). One may use a small periodic smooth bump perturbation vanishing near the initial slice. All statements below hold on this specified background, with no matter feedback.

## Geometric prescription and survival

The mixed time-space Ricci entries vanish. The change of the covariant spatial Ricci tensor is proportional to \(h\), by the conformal Ricci formula. All eigenvalues remain simple. The future timelike eigenvector \(u=b^{-1}\partial_t\) is geodesic and has \(\nabla_X u=b'/b^2\,X\) for spatial \(X\). Thus this direction is not parallel where \(b'\ne0\). Its leaves and the optical coordinates used below are intrinsic. In particular the gap of the largest and smallest **spatial** Ricci eigenvalues is \((\rho_3-\rho_1)/b^2\), so \(b\) is recovered from the metric using the fixed normalization in PROOF §1. Integration of \(u\)-proper time divided by \(b\) gives \(t\) up to an additive constant.

Write \(F_\delta(t)\) for the unique solution of
\[
 \int_t^{F_\delta(t)} b(v)\,dv=\delta.
\]
For fixed \(\tau=2a\), the endpoint of the Ricci geodesic at each center \((t,p)\) is \((F(t),p)\), where \(F=F_\tau\) is strictly increasing. The spatial cone speed in these coordinates is one. For \(v>t\) the two arrow bounds on distance are \(F(v)-t\) and \(F(t)-v\), in that order. The former is strictly larger. Hence one-way arrows increase \(t\) and the relation has no cycles. With \(V(z)=0\) for \(z\le0\), the conflict four-volume at \(t\) is
\[
 W(t)=\int_{\mathbb R} b(v)^4
 \left[V(F(\min(t,v))-\max(t,v))-V(|v-t|)\right]_+\,dv.
\]
Indeed the second radius here removes the timelike pairs. This bounded periodic function gives the exact almost sure density
\[
 \lambda\,
 \frac{\int_0^P b(t)^4 e^{-\lambda W(t)}dt}{\int_0^P b(t)^4dt}>0.
\]
Apply Poisson insertion and split counts by periods into finitely many independent residue classes as before. In (3) of PROOF the two windows of possible conflict remain disjoint for sufficiently small perturbations, since each time reach is bounded by \(\tau/(2\inf b)\). The inequalities defining the one-way arrow there have uniform slack. This yields positive density again.

## Field and reading

Use the usual minimally coupled massive scalar equation \((-\Box_g+m^2)\phi=0\), \(m=1\). In optical variables \(\psi=b\phi\) satisfies
\[
 (\partial_t^2-\Delta_h+D(t))\psi=0,\qquad
 D(t)=m^2 b(t)^2-b''(t)/b(t).
\]
This follows by differentiating \(b^{-1}\psi\) twice. The Cauchy symplectic form for \(\phi\) is the ordinary one for \(\psi\), since its factor \(b^2\) cancels the two rescalings and the extra velocity term is symmetric. Use Fock Cauchy data for \(\psi\) on the initial leaf as in PROOF, then solve the linear equation for the field operators. Equivalently, propagate smooth tests back to that leaf by the hyperbolic Cauchy problem and use the initial Weyl representation. This requires no stationary vacuum in the changed metric.

For real \(f\), the smearing of \(\phi\) against invariant volume is the smearing of \(\psi\) against \(b^3 f\,dt\,d{\rm vol}_h\). Use the same positive bump in optical coordinates as in PROOF, with \(L=0,\ H=F(t)-t\). Multiplication by \(b^3\) preserves strict interior positivity. By conservation of the symplectic form the commutator kernel for ordered times \(s<v\) is the forward sine evolution \(S(v,s)\) of \(\psi\) from zero position and unit velocity at \(s\). In particular every field label is a linear combination of smooth Cauchy labels, and (5) holds with the actual two-parameter solution operators transposed in the test integrals.

For the direct kernel \(G_{v-s}\) of PROOF §3 use
\[
 K(v,s)=(\Delta_p U/U-D(v))G_{v-s}.
\]
For sufficiently small perturbations and sufficiently small \(a\), this is nonnegative for \(0<v-s<8a\) on its support. The equation and initial data for \(G\) give
\[
 S(v,s)=G_{v-s}+\int_s^v S(v,r)K(r,s)\,dr.
\]
The Schur bound for \(K\) is \(C(v-s)\). The same bound for \(S\) follows by Duhamel about the constant-mass equation, iterating a bounded potential difference against the free sine norm \(\le v-s\). Thus the positive expansion (4) still holds. The spacelike pair test in (3) still has a strictly positive direct contribution because \(r-s\) lies strictly between 0 and \(F(t+s)-(t+s)\) with uniform slack.

The event-time Cauchy support is contained in the radius \(F(t)-t\) ball. For a release along \(u\) at proper delay \(\ell\ge\tau\), the entire ball lies in its past. The proof of §5 now applies unchanged. For \(\ell<\tau\), take a prospective event at time \(t\), a source at time \(t-3a\), and spatial separation strictly between
\[
 3a+F_\ell(t)-t \quad\text{and}\quad 3a+F(t)-t.
\]
Both endpoints are below \(8a\) and the gap is positive, however close \(\ell\) is to \(\tau\). The argument of §6 gives signaling. Hence the exact public-readout threshold remains the fixed proper duration \(\tau\). The stationary energy-injection identity (7) is asserted only for the original static geometry.
