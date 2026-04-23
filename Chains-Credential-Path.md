# `chains credential-path`

`chains credential-path` is the first shipped chain family in HarrierOps Azure.

Use it when a workload, configuration surface, artifact, or nearby service exposes a usable or
near-usable credential clue and you want the shortest honest path to the likely downstream target.

## What This Command Gives You

- a stack-ranked queue of the strongest credential-driven Azure paths
- one chained row instead of scattered clues across multiple command exports
- the likely downstream target, current confidence, and next command to inspect
- faster triage when you need the answer now, not after manual correlation

## Run It

```bash
ho-azure chains credential-path --output table
```

For saved structured output:

```bash
ho-azure chains credential-path --output json
```

## Example Table Output

| priority | urgency | asset | setting | target | target resolution | visible targets | next review | confidence boundary |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `high` | `review-soon` | `func-orders` | `PAYMENT_API_KEY` | `keyvault` | `named match` | `kvlabopen01` | Check vault access path and referenced secret use. | Your current identity can read this secret. |
| `medium` | `review-soon` | `app-public-api` | `DB_PASSWORD` | `database` | `narrowed candidates` | `sql-public-legacy` | Current env-vars and token surfaces do not name the exact database target. | HarrierOps Azure narrowed this to `1` visible database candidate, but the loaded evidence does not name the exact target, so this setting is not confirmed to reach it. |
| `low` | `bookmark` | `func-orders` | `AzureWebJobsStorage` | `storage` | `narrowed candidates` | `stlabpub01`, `stlabpriv01` | Current env-vars and token surfaces do not name the exact storage target. | HarrierOps Azure narrowed this to `2` visible storage candidates, but the loaded evidence does not name the exact target, so this setting is not confirmed to reach it. |

## When To Use It

- when app settings, tokens, or other configuration clues suggest a usable credential path
- when you want HarrierOps Azure to narrow the likely downstream target instead of reading several flat
  commands separately
- when the next question is "what service should I inspect now?" rather than "what secret clue
  exists?"
- when you want a prioritized attack-path view instead of a loose set of secret-related findings

## What To Look For

- `urgency`, because the family now separates rows that deserve immediate review from ones that can
  wait
- `target_resolution` such as `named match`, `narrowed candidates`, or `visibility blocked`
- the source workload or config surface where the clue was found
- the likely target service family or named target
- the `next review` guidance that tells you what command should validate the path
- the `confidence boundary`, because the family should say whether HarrierOps Azure proved a readable
  secret, only narrowed visible candidates, or still cannot name the exact downstream target
- the top rows first, because they should already look like the clearest, highest-consequence
  credential paths

## Why It Matters

HarrierOps Azure is an attack-path-oriented tool, and credential issues are some of the fastest ways one
foothold can become broader Azure access.

The hard part is usually not spotting the clue. The hard part is deciding which downstream service
to inspect next and which credential-shaped finding is most likely to widen control, data access,
or reintroduction risk.

`chains credential-path` earns its place by shortening that decision. It gives you a more direct
path from a visible credential clue to the next likely service boundary without pretending the path
is fully confirmed when current scope cannot prove that yet.

That is the real value of chaining here. HarrierOps Azure is no longer leaving the operator with a
credential clue in one export and a separate service inventory somewhere else. It joins the
evidence into one easier-to-read tabular row, attempts to locate the downstream resource, and puts
the issue plus its current confidence boundary at the front of the review queue.

## What Should Stand Out First

- exact named target matches first
- rows that point toward the clearest and highest-consequence Azure path
- narrowed candidate sets after that
- blocked-visibility rows below concrete target matches
- rows whose next command and reason are obvious on first read

The page should read like a priority queue, not a flat clue list. The strongest credential paths
should rise first because they already look more direct, more actionable, or more dangerous than
the surrounding rows.

## If You See..., Go Next To...

- If you see `target_resolution = named match` for a Key Vault-backed setting, go next to
  [Keyvault](Keyvault) because it shows the visible vault boundary behind that reference.
- If the confidence boundary says your current identity can already read the secret, treat that as
  an immediate validation path through [Keyvault](Keyvault) rather than a generic follow-up clue.
- If you see a credential-shaped database row, go next to [Databases](Databases) because it
  confirms the server inventory, endpoint naming, and visible database context behind the path
  clue.
- If you see `visibility blocked`, go next to the affected flat command because that command is the
  shortest place to confirm the permission gap before you trust any target story.

## Resolution Labels

The current `target_resolution` field is meant to stay short and operator-first:

- `named match`: HarrierOps Azure can match the clue to one visible target
- `narrowed candidates`: HarrierOps Azure cannot name the exact target, but it can reduce the review set
- `tenant-wide candidates`: the likely target family is visible, but still broad
- `visibility blocked`: the clue is visible, but current scope is not enough to name a target
- `service hint only`: the service family is implied, but no target inventory is visible
- `named target not visible`: the clue names a target that is not visible in current inventory

The trimmed sample family output currently ends with:

`Takeaway: 3 visible credential paths; 1 high, 1 medium, 1 low, 2 review-soon, 1 bookmark, 1 database, 1 keyvault, 1 storage.`

That takeaway line is useful because it reminds you this family is already grouping and ranking the
credential paths for you before you start drilling into each row.

## Why This Family Comes First

The command-chaining notes treat `credential-path` as the first live family because it maps cleanly
to real cloud attack-path problems and already matches HarrierOps Azure's strongest evidence surfaces.

It is also a strong fit for the product because HarrierOps Azure already does the hard upstream work:

- finding credential-bearing clues in configuration and workload context
- narrowing the likely downstream Azure service boundary
- stack-ranking the output so the most serious paths rise before weaker or less-confirmed rows
- turning those joins into a concrete chained path row instead of leaving the relationship as a
  theoretical follow-on the operator has to reconstruct manually

The supporting reasoning is consistent with:

- [MITRE ATT&CK Cloud Matrix](https://attack.mitre.org/matrices/enterprise/cloud/)
- [OWASP Non-Human Identities Top 10](https://owasp.org/www-project-non-human-identities-top-10/)
- [Microsoft Defender for Cloud attack paths](https://learn.microsoft.com/en-us/azure/defender-for-cloud/concept-attack-path)

## What To Do Next

- Start with the top rows first because they are meant to be your first credential-path queue.
- Prefer named targets before narrowed candidates.
- Treat blocked visibility as a real boundary, not a reason to guess harder.
- Use this family to choose the next flat command, then confirm the target or permission story
  there.

## Loot Behavior

Loot for this family keeps `priority=high` rows when present because `chains credential-path`
ships a defended row-level `priority` field in JSON. That is semantic-high-band loot selection,
not just a top-ranked cutoff.

## Boundary

`chains credential-path` is a grouped path surface.

It should show the shortest honest route from a visible credential clue to the next likely service
boundary. It is not credential validation, secret retrieval, or confirmed target access proof, but
it is meant to turn a previously scattered path into a concrete, reviewable chained finding.
