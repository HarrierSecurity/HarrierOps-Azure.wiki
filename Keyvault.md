# `keyvault`

`keyvault` is the vault-boundary triage command for HarrierOps Azure.

Use it when you need to know which Key Vault deserves review first based on exposure, recovery
posture, and access-model clues instead of treating every vault as equally important.

## What This Command Answers

- Which vaults look most exposed or operationally risky?
- Which vault boundary deserves review before you think about individual secrets or keys?
- Which vault posture most changes the secret and trust story in the environment?

## Run It

```bash
ho-azure keyvault --output table
```

For saved structured output:

```bash
ho-azure keyvault --output json
```

## Example Table Output

| vault | public network | default action | private endpoint | purge protection | rbac mode |
| --- | --- | --- | --- | --- | --- |
| `kvlabopen01` | `Enabled` | `implicit allow (ACL omitted)` | `no` | `no` | `no` |
| `kvlabdeny01` | `Enabled` | `Deny` | `no` | `yes` | `yes` |
| `kvlabhybrid01` | `Enabled` | `Deny` | `yes` | `yes` | `yes` |

## When To Use It

- when the environment has multiple Key Vaults and you need to prioritize them
- when secret-management boundaries matter more than general resource counts
- before deciding whether a vault warrants deeper identity or trust review

## What To Look For

- public network reachability
- missing or weaker recovery posture such as absent purge protection
- older or more interesting authorization posture
- vaults whose combination of exposure and control cues makes them meaningfully different from the
  rest

## Why It Matters

Key Vault often sits on the path to the most consequential secrets, certificates, and keys.

The first question is usually not "what secret exists?" but "which vault boundary is weak or
reachable enough to matter first?" `keyvault` helps you rank those boundaries quickly so you do not
spread attention evenly across low-value and high-value vaults.

## What Should Stand Out First

- public network reachability or weaker visible filtering
- weaker recovery posture such as missing purge protection
- older or more interesting authorization posture
- the vaults whose boundary most changes what an operator should review next

## If You See..., Go Next To...

- If you see `public_network_access=Enabled` and no private endpoint, go next to `resource-trusts`
  because it shows whether that public secret boundary is part of a broader cross-service trust
  pattern.
- If you see a vault that looks high-consequence and still broadly reachable, go next to
  `permissions` because it shows which principals are most likely to control or reuse that vault
  access path.

## What To Do Next

- Treat the most reachable or weakly protected vaults as priority review targets.
- Compare vault posture against the identities most likely to control it.
- Use the vault boundary to decide whether the next question is about trust, privilege, or broader
  resource relationships.

## Loot Behavior

Loot currently keeps the top-ranked rows for this command. That ordering is useful, but it is not
yet a shipped semantic `high` / `medium` / `low` analyst contract unless the command explicitly
labels rows with a defended `priority` contract.

## Boundary

`keyvault` is a vault-posture and trust-boundary command.

It should rank the vaults that deserve follow-up first. It is not a secret-retrieval or child
object extraction command.
