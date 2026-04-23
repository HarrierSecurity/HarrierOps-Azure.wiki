# `chains escalation-path`

`chains escalation-path` is the HarrierOps Azure family for defended current-foothold escalation stories.

Use it when you already have a foothold and the next question is "what stronger control path is
actually visible from here?" rather than "which identity relationships exist in the tenant?"

## What This Command Gives You

- a stack-ranked queue of the strongest visible escalation stories from the current foothold
- one grouped row that ties together the foothold, stronger outcome, confidence boundary, and next
  review
- faster separation between direct current-control rows and trust-expansion rows
- a shorter path from `privesc` triage into the exact identity or control boundary that matters now

## Run It

```bash
ho-azure chains escalation-path --output table
```

For saved structured output:

```bash
ho-azure chains escalation-path --output json
```

## Example Table Output

Representative `escalation-path` rows should read like defended path stories, not generic
relationship lists:

| priority | urgency | starting foothold | path type | stronger outcome | confidence boundary | next review | why care |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `high` | `pivot-now` | `ho-azure-lab-sp (current foothold)` | `current foothold direct control` | Current foothold already holds high-impact RBAC on visible scope. | HarrierOps Azure can already see the proven current-identity control path and the stronger Azure consequence. It still does not choose the exact abuse route for you from this row alone. | Check Privesc and Permissions for the exact assignment boundary, then confirm the strongest direct abuse path in RBAC. | This is not a speculative lead. The current foothold already sits on meaningful Azure control. |
| `medium` | `review-soon` | `automation-runner (current foothold)` | `trust expansion` | `build-sp` holds Owner on `rg-prod-apps`. | Current foothold can change the authentication material Azure accepts for the stronger identity, and HarrierOps Azure can confirm that stronger identity already holds high-impact RBAC. HarrierOps Azure does not prove successful conversion into usable downstream identity access from this row alone. | Check Role-Trusts for the exact transform, then confirm the stronger principal in Permissions. | This row names a real control transform from the current foothold into a stronger identity path, not just a nearby trust relationship. |

## When To Use It

- when `privesc` shows promising leads and you want the shorter defended story
- when the current foothold matters more than tenant-wide identity inventory
- when direct RBAC control and trust-backed expansion should be separated instead of mixed together
- when you want the next validating command immediately instead of reconstructing the escalation
  path by hand

## What To Look For

- `path type` first, because `current foothold direct control` should outrank weaker trust-adjacent
  stories
- `stronger outcome`, because that is the control or identity consequence you care about next
- `confidence boundary`, because the family should say what is proven and what still is not
- `next review`, because it should point straight at the validating command
- `why care`, because a good escalation row should explain the exact transform or direct-control
  reason that makes the path matter

## Why It Matters

The hard part of escalation triage is often not spotting a relationship. It is deciding whether the
current foothold can actually become stronger control, or whether the operator is still looking at
enriched posture instead of a real path.

`chains escalation-path` matters because it shortens that decision. It keeps direct current-control
stories at the top, keeps trust-expansion rows only when the transform is explicit enough to
defend, and pushes relationship-only leads back toward the flat commands that still own them.

## What Should Stand Out First

- `current foothold direct control` rows first, because those are already rooted in visible current
  Azure control
- trust-expansion rows next only when the transform is explicit, such as credential control or
  federated-trust control on the stronger identity path
- rows whose stronger outcome is already concrete and high-consequence
- rows with short, plain-language confidence boundaries that say exactly what is still not proven
- rows that give a defender an obvious cut point instead of vague relationship language

If the row cannot explain how the current foothold becomes or controls the stronger identity, it is
not yet a strong `escalation-path` row.

## If You See..., Go Next To...

- If you see `current foothold direct control`, go next to [Privesc](Privesc),
  [Permissions](Permissions), and [RBAC](RBAC) because those commands show the exact current
  control evidence behind the grouped row.
- If you see `trust expansion`, go next to [Role-Trusts](Role-Trusts) because that command holds
  the exact identity-control edge the family is relying on.
- If the stronger outcome names a principal rather than a scope, go next to [Permissions](Permissions)
  to confirm the stronger identity's visible Azure control.
- If the confidence boundary says conversion into usable access is still unproven, treat that as a
  stop sign and validate the trust-control edge before you treat the row as a finished escalation.

## What Counts As A Real Escalation Row

This family should stay strict about what makes a row worthy of grouped escalation space:

- direct-control rows are valid when the current foothold already holds the stronger Azure control
- trust-expansion rows are valid only when the transform is explicit enough to name how the
  foothold could control or become the stronger identity
- relationship-only rows should stay in [Privesc](Privesc) or [Role-Trusts](Role-Trusts), not rise
  into `chains escalation-path`
- generic verbs like `modify` are too vague when they hide the real identity-control primitive

The quick rule from the chaining notes is simple: no transform, no chain row.

## Why This Family Comes First

The first live chaining set is supposed to shorten the most practical operator questions.

`escalation-path` earns its place because HarrierOps Azure already has strong source material in
`privesc`, `permissions`, and `role-trusts`, but those commands are still easier to read one at a
time than as one defended escalation story. This family exists to do that stitching without hiding
the proof boundary.

## What To Do Next

- Start with direct current-foothold control before you spend time on trust-backed paths.
- Use the stronger outcome to decide whether the next review belongs in RBAC, Permissions, or
  Role-Trusts.
- Treat relationship-only or transform-free wording as a cue to fall back to the flat command.
- Keep the confidence boundary visible while you validate the path; do not collapse "real lead" and
  "finished proof" into the same thing.

## Loot Behavior

Loot for this family keeps `priority=high` rows when present because `chains escalation-path`
ships a defended row-level `priority` field in JSON. That is semantic-high-band loot selection,
not just a top-ranked cutoff.

## Boundary

`chains escalation-path` can claim that visible evidence suggests a current-foothold escalation
story and can name what stronger control or trust consequence is in view.

It cannot claim exploit success, guaranteed identity conversion, or multi-hop control without
deeper evidence.
