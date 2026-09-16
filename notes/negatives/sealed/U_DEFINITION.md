# U_DEFINITION (gate_u_v1) — locked 2026-08-22 before stamp

Meter M: even-t random-walk return spectral ds = -2 dlogP/dlogt, t in {4,6,8,10,12}, mid centers.

Bands B(d): 1→[0.5,1.5], 2→[1.7,2.3], 3→[2.5,3.5], 4→[3.5,4.5].

H,G: Discrete Huygens∩Gauss from huygens_gauss.py (binomial H at t=6; Gauss CV of phi(r)=|S_r|/r^{d-1}, r=2..6, R=8).

U(M,d) TRUE iff:
1. spectral_in_band(d)
2. Among S={d' in {1,2,3,4}: spectral_in_band(d')}, d uniquely maximizes H and uniquely minimizes G.

U_vol(d): same with volume LMF mid-r in-band instead of spectral.
If argmax/argmin ties or S empty → no U true.

Changing this definition resets the HOLD-lift gate.
