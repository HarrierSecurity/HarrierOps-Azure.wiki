# `whoami`

`whoami` is the first command to run in any HarrierOps Azure session.

It confirms which identity, tenant, subscription, and credential context HarrierOps Azure is actually
using before you trust any later output.

## What This Command Answers

- Which principal is HarrierOps Azure using right now?
- Which tenant and subscription am I operating in?
- Does the current session scope look broader or narrower than expected?
- Does anything about the credential source or active context look surprising?

## Run It

```bash
ho-azure whoami --output table
```

If you want a saved structured artifact for later review:

```bash
ho-azure whoami --output json
```

## Example Table Output

| subscription | principal | type | token | scope |
| --- | --- | --- | --- | --- |
| `ho-azure-lab-sub` | `ho-azure-lab-sp` | `ServicePrincipal` | `fixture` | `ho-azure-lab-sub` |

## When To Use It

- at the start of every new session
- after `az login`
- after switching subscriptions
- after changing environment-based credentials
- any time later results do not match what you expected to see

## What To Look For

- the current principal and principal type
- active tenant and subscription
- token source or session context
- scope cues that show how broad the current session is
- mismatches between the context you expected and the context HarrierOps Azure is actually using

## Why It Matters

Most bad Azure analysis starts with a bad starting assumption.

If you are in the wrong tenant, the wrong subscription, or the wrong credential context, every
later table can still be accurate while leading you to the wrong conclusion. `whoami` gives you a
fast truth check so you do not build the rest of the investigation on the wrong session.

## What Should Stand Out First

- the current principal, tenant, and subscription
- how broad the active scope appears to be
- the token source or session context when HarrierOps Azure can read it
- any mismatch between expected and active context

## If You See..., Go Next To...

- If you see `principal_type=ServicePrincipal`, go next to [Permissions](Permissions) because it
  shows whether this session already carries high-impact Azure roles.
- If you see `scope_type=subscription`, go next to [Inventory](Inventory) because it shows which
  service families dominate that scope before you choose a deeper lane.

## What To Do Next

- If the context is wrong, fix the session first and rerun `whoami`.
- If the context is right, move into [Principals](Principals) and [Permissions](Permissions) to
  understand who matters in the visible scope.
- If the current identity already looks powerful, move quickly into [Privesc](Privesc) and
  [RBAC](RBAC).

## Boundary

`whoami` is a context command.

It should confirm ground truth for the current session. It is not a token dump, claims-analysis
surface, or a full privilege review.
