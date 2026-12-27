# PC-1819: Operational No-Signaling, Exact Public-Record Delay Threshold, Non-Extinction, and Metric-Selected Cycles in Covariantly Ordered Discrete Smeared-Collapse Models

- **Problem**: PC-1819 (*Operational no-signaling and non-extinction of collapses in covariantly ordered discrete smeared-collapse models*)
- **Author**: Bo Chen (University of Hong Kong, `bochencs`)
- **AI Assistance**: GPT-6 series (`trace/session_trace.jsonl`, `AI_TRAJECTORY.md`)

## Main Results

Going substantially beyond Issue #6661 (which treated a comoving spin lattice with no propagation between sites, an externally supplied flat rest frame, and hidden readings), we solve both the non-extinction and operational no-signaling questions for a **propagating relativistic scalar field** whose collapse geometry is selected intrinsically by the spacetime Ricci tensor:

1. **Propagating relativistic field, metric-selected geometry, and exact delay threshold (`PROOF.md`)**:
   - On a fixed curved $(3+1)$-dimensional spacetime with distinct spatial Ricci eigenvalues $(15/2, 21/2, 35/2)$ and zero timelike eigenvalue, the smeared-collapse diamonds are selected intrinsically by the metric (no supplied external rest frame), have exact positive retained density after mutual conflict deletion, and exhibit actual spacelike-separated noncommuting collapse pairs (`PROOF.md` §§1–3).
   - **Operational no-signaling & sharp converse (`PROOF.md` §§4–6)**: Ordinary local experiments without access to collapse readings satisfy exact operational no-signaling. For **public** collapse readings, proper-time delay $\ell \ge 2a$ after the center in the future-directed endpoint convention $(L, H) = (0, 2a)$ (or $\ell \ge a$ for centered diamonds) is **both necessary and sufficient** for operational no-signaling across arbitrary preexisting entanglement and adaptive local controls: any strictly shorter delay admits an explicit signaling protocol (`PROOF.md` §6).
   - **Flat-spacetime obstruction (`PROOF.md` §7)**: Proves a flat-spacetime obstruction even with dependent random marks under joint Poincaré invariance and finite nonzero intensity.
2. **Time-dependent expanding background (`EXPANDING.md`)**:
   - Establishes non-extinction, propagating-field collapse dynamics, and the exact full-proper-duration delay threshold under a time-dependent expanding metric with nonparallel Ricci direction (making no claim of a constant stationary heating rate on that background).
3. **Genuine one-way three-cycles and positive retained density (`CYCLES.md`)**:
   - Constructs a smooth family passing the same strict Ricci-discriminant test in which genuine one-way three-cycles occur with positive density after pairwise deletion, proves the completed deletion rule retains strictly positive density at every finite positive intensity, and derives an explicit geometric truncation error bound.
4. **Scope**:
   - Applies to the specified curved-spacetime propagating-field collapse models, expanding variant, and Ricci-discriminant cycle family; makes no claim of universality over all collapse laws, arbitrary Lorentzian spacetimes, or state-dependent geometries.

## Independent Audit & Verification

- `audit/REVIEW.md`: Independent mathematical audit checking `PROOF.md`, `EXPANDING.md`, and `CYCLES.md` (including the compact receiver window, retarded Duhamel sign, selective operators, converse signaling shift, expanding optical-time geometry, and empty-block cycle separation).
- Integrity check: `shasum -a 256 -c SHA256SUMS`.

## References

- R. Muciño, E. Okon, D. Sudarsky, and M. Wiedemann, *Demystifying Relativistic Quantum Collapse* (2026), https://arxiv.org/abs/2608.26474.
- OpenPhysics Commons Issue #6661, https://github.com/OpenRSI-Foundation/physics-commons/issues/6661.
