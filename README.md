# Exact Relaxation Optima, Global Two-Parameter Torus Bounds, Simplex Reweighting to 25/34, and Rational Clarke Stationarity on U(6)^3

Verification artifacts, standalone Mathlib-free Lean 4.36.0 proofs, exact 32-dimensional multiquadratic number-field verifier, and manuscript source for **AIRR record `ARR-2026-3RH54K4NC58MRSX3` v3** by **Lluis Eriksson**.

## Summary of Certified Results

1. **Global Optimum Over the Entire Two-Parameter RLE Torus $\mathbb{T}^2$ (Theorem 3.3):**
   Exact five-entry block-circulant overlap decomposition $(A, B, C_1, C_0, \Delta)$ across $\mathbb{T}^2$, exact cancellation of $\Delta$ on three explicit 3D subspaces, and a five-region / four-corner concavity proof certifying $\max_{\mathbb{T}^2} \gamma_{\mathrm{unif}} = 73/100$ attained uniquely at $(u, v) = (7/10, -2/5)$.
2. **Exact $C_3$ Permutation Intertwiner and Simplex Reweighting to $25/34$ (Lemma 4.1 & Theorem 4.2):**
   Explicit order-three permutation intertwiner $\Pi_{C_3}$ ($\Pi_{C_3}^3 = I_{18}$) on all of $\mathbb{T}^2$ (even when $\Delta \ne 0$) and operator convexity proving $\max_{\mathbb{T}^2 \times \Delta_3} \gamma_{\mathrm{RLE}} = 25/34 \approx 0.735294$, attained uniquely at $(u, v) = (7/10, -2/5)$ and $p^* = (9/34, 25/102, 25/102, 25/102)$ ($12$-fold top eigenvalue $9/34$, $+9/1700$ over uniform $73/100$, $+7/102 = +10.29\%$ over the sharp $2/3$ product-vector ceiling).
3. **Exact Rational Clarke Stationarity on All $108$ Dimensions of $U(6)^3$ and $111$ Dimensions of $U(6)^3 \times \Delta_3$ (Theorem 5.1):**
   Explicit rational dual density matrices $S^* = \frac{1}{15} P_{E_-^{(3)}} + \frac{1}{5} P_{E_+^{(4)}}$ and $W_{\mathrm{full}}^* = \frac{9}{170} P_{B_0^{(5)}} + \frac{5}{102} P_{E_-^{(3)}} + \frac{5}{34} P_{E_+^{(4)}}$ certifying $A_b - A_b^* = 0_{6\times 6}$ ($b = 1, 2, 3$), $G_{p^*} W_{\mathrm{full}}^* = \frac{9}{34} W_{\mathrm{full}}^*$, $\mathrm{Tr}(S^*_{mm}) = 1/3$, and $\mathrm{Tr}(W_{\mathrm{full}}^* \partial_{p_m} G_p) = 9/34$ ($m = 0,1,2,3$) in the exact $32$-dimensional multiquadratic number field $\mathbb{Q}(i,\sqrt{2},\sqrt{3},\sqrt{5},\sqrt{7})$.

## Reproducing All Checks Locally

```bash
# 1. Lean 4.36.0 standalone proofs (23 public theorems, 0 sorry, 0 native_decide, 0 custom axioms)
cd lean
lean -DwarningAsError=true -o RleRelaxationV3.olean RleRelaxationV3.lean
LEAN_PATH=. lean -DwarningAsError=true AuditAxioms.lean
cd ..

# 2. AST-audited zero-float exact multiquadratic verifier (24/24 red-team rejections)
python scripts/verify_rle_v3.py

# 3. Full pytest suite (including 108-entry symbolic T^2 SymPy verification)
pytest -v tests/test_rle_v3.py
```

- **Cryptographic Binding:** `master_sha256 = 8148b70c7bf55ff4fdbd7892951ca28b3a0af37e574d7164616f15158b277d0b`
- **Licenses:** MIT (code & Lean), CC-BY-4.0 (manuscript), CC0-1.0 (metadata & certificates).
