# The uniqueness gate cannot fire under the locked meter (methods note)

**Status:** Methods / negative note. HOLD. Never CLAIM_3. No mint. U definition frozen unless Edwin green-lights a reset.

## Plain English

We tried to unlock a “only dimension 3 is special” claim with a fixed test called U. That test asks: among dimensions that look right on a spectral meter, is 3 uniquely best on two Huygens∩Gauss scores (H high, G low)?

On the sealed run, dimension 1 stays in the “looks right” set (a short path graph), and its G score is exactly 0 — lower than 2, 3, and 4. So the unique G-winner is always 1 whenever 1 is in the set. Dimension 3 can win on H and still fail U, because U needs both wins at once.

Making the 3D and 4D boxes bigger does not help: H and G come from a separate infinite-grid calculation, not from those box sizes.

**Outcome:** U_CANNOT_AT_THIS_LOCK. We refuse to redefine U to force a 3. Redefining U would reset the HOLD-lift gate on purpose.

## What this is not

Not a theorem that space is three-dimensional. Not a HOLD lift. Not CLAIM_3.

## Sealed sources

- `U_DEFINITION.md` (locked)
- `local_gate_u_v1.json` (held false)
- `local_gate_u_v2.json` (prove-stop obstruction)
- `GATE_U_V2.md` (technical detail)
- Parent policy: `METAPROMPT_HOLD_LIFT.md`

## One sentence

**Under this locked U, path-like dimension 1 steals the G minimum, so “unique at 3” cannot fire — and we will not smuggle 3 by rewriting the test.**
