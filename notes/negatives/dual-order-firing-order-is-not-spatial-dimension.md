# Draft note: Firing order is not spatial dimension

**Status:** Methods / negative note. Not a claim that space is 3. HOLD. Never CLAIM_3. No mint.

**Failure-mode check (before this draft):**  
- Overfitting: guarded by quoting sealed numbers only; no new runs tuned to the story.  
- Underfitting: the claim is narrow (Dual Order cannot unique-3), not a full 3+1 theory.  
- Data leakage: U / HOLD-lift gate was not used to pick these meters after the fact for a 3 claim — this note refuses that claim.  
- Distribution shift: Cloud vs local not re-audited here; numbers are local sealed JSONs. Say so.  
- Concept drift: Dual Order definition frozen (LeastRecent vs MostRecent on the same sequential engine).  
- Label noise: “path-like” means one event per causal depth; not a hand label of “looks 3.”

---

## Abstract

In sequential hypergraph rewriting, “LeastRecent” and “MostRecent” edge-firing are two schedules on one engine. On standard causal-lag and shell-ratio meters, MostRecent collapses to path-time (lag 0, shell ratio 1). That collapse is a scheduling artifact. It is not evidence that the rewrite is spatially three-dimensional. Matching yes on simple 1-like controls does not change that.

## 1. The trap

People looking for “why 3” in Wolfram-style rewriting sometimes treat an observer’s firing order as if it were geometry. If one schedule looks bushy and another looks like a thin path, it is tempting to read “dimension” off the path.

This note kills that reading for a concrete Dual Order protocol.

## 2. Dual Order (definition)

Fix a sequential single-fire engine. Each consumed edge remembers a writer time. At each step, among injective matches:

- **LeastRecent** prefers matches whose consumed edges are oldest (minimize max writer, then min writer, then a fixed tie-break).  
- **MostRecent** prefers newest writers (maximize max writer, then min writer, same tie-break).

Same rule. Same initial state. Same match finder. Only the schedule key changes. Call this pair **Dual Order**.

Meters (already named in the project; not redefined here):

- **Causal firing lag** at step \(t\): \(t\) minus the causal depth of the event fired at \(t\).  
- **Causal shell ratio** at depth \(t\): event count at depth \(t\) over event count at depth \(t-2\).

Two windows: a mid \(t\) and a large \(t\) that the history actually reaches.

## 3. What we measured (sealed; not rerun for this draft)

### 3.1 Three MATCH-no rewriting histories

On the project’s parked trio (convenience names dim27, chain27, Flat 2D; MATCH no), under **MostRecent**:

| Meter | Mid | Large |
|---|---|---|
| Firing lag (dim27 / chain27 / Flat 2D) | 0 / 0 / 0 (t=49) | 0 / 0 / 0 (t=149) |
| Shell ratio | 1.0 / 1.0 / 1.0 (t=51) | 1.0 / 1.0 / 1.0 (t=149) |

All three histories look path-like under MostRecent. The “2-ish versus tree” split that can appear under LeastRecent does **not** survive Dual Order. Verdict: order artifact. Not unique-3.

### 3.2 MATCH-yes control: pathPush (unique match)

Rule `{{{x,y},{y,z}}->{{y,z},{z,x}}}`, init `{{1,2},{2,3}}`. MATCH yes. One injective match every step, so LeastRecent and MostRecent cannot fork.

Lag 0 at mid and large in **both** orders. Shell ratio 1.0 in both. Still not unique-3. So “MATCH yes” does not rescue Dual Order as a dimension lock.

### 3.3 MATCH-yes control: idEdge on a path of 13 vertices

Rule `{{{x,y}}->{{x,y}}}` on Path13. MATCH yes. Twelve matches every step, so Dual Order **can** fork.

| Order | Lag mid (t=49) | Lag large (t=149) | Shape |
|---|---|---|---|
| LeastRecent | 45 | 137 | bushy |
| MostRecent | 0 | 0 | path-like |

Same graph. Same identity rewrite. LeastRecent looks bushy; MostRecent looks like a path. That fork is the schedule, not a change of spatial dimension.

## 4. Claim (negative)

**Dual Order on these lag/shell meters cannot establish unique spatial 3.**

More sharply: MostRecent path-time (lag 0, shell ratio 1) is evidence about the firing schedule, not about ambient dimension 3 of the rewrite.

This is compatible with — and weaker than — any later program that tries to prove observer-forced 3+1 by a different, locked gate. That other gate is out of scope for this note. This note does **not** claim that space is three-dimensional.

## 5. What would kill this note

A restamp of the **same** Dual Order protocol, same meters, same parked trio, mid and large windows, where MostRecent and LeastRecent recover the **same** non-degenerate class-versus-tree split at both windows. That would falsify “the schedule is the whole story” as stated here.

A MATCH-yes 1-like control that unique-3s under Dual Order would also force a rewrite of §3–4. Neither happened in the sealed runs.

## 6. Limits (say them out loud)

- Local sealed JSON only; no fresh Cloud seal claimed in this draft.  
- Three convenience histories plus two 1-like controls — not a survey of all rules.  
- No claim about multiway evolution beyond “one sequential thread is not the multiway object.”  
- No NFT mint. No uniqueness-of-3 theorem.

## 7. One sentence

**If your “dimension” flips when you only change oldest-versus-newest firing, you measured a clock, not space.**

---

### Internal pointers (strip or footnote for public)

Sealed sources: `local_causal_firing_lag_mostrecent.json`, `local_causal_shell_ratio_mostrecent.json`, `local_pathpush_dual_order.json`, `local_idedge_dual_order.json`, `DUAL_ORDER_CANNOT_UNIQUE3.md`. Pipeline: `PIPELINE_PUBLISHABLE.md` Lane A. HOLD. Never CLAIM_3.
