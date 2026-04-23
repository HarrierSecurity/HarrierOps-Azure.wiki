# `container-apps`

`container-apps` is the managed-container triage command for Azure Container Apps posture,
ingress, revision, environment, and identity cues.

Use it when you need to know which Container Apps deserve review before you start opening config,
token, or workload-detail follow-up.

## What This Command Answers

- Which Container Apps matter first?
- Which apps combine public reachability, managed identity, or stronger operational importance in a
  way that matters now?
- Which Container App should change what you inspect next?

## Run It

```bash
azurefox container-apps --output table
```

For saved structured output:

```bash
azurefox container-apps --output json
```

## Example Table Output

| container app | environment | hostname | ingress | identity | revisions | why it matters |
| --- | --- | --- | --- | --- | --- | --- |
| `aca-orders` | `aca-env-prod` | `aca-orders.wittyfield.eastus.azurecontainerapps.io` | `external; port 8080; auto` | `SystemAssigned` | `Single; ready aca-orders--x1` | Container App `aca-orders` publishes a visible hostname and uses managed identity. |
| `aca-internal-jobs` | `aca-env-internal` | `-` | `internal; port 8080; http` | `SystemAssigned, UserAssigned; user-assigned=1` | `Multiple; ready aca-internal-jobs--x2` | Internal-only ingress, but the app still carries managed identity context and a visible ready revision. |

## When To Use It

- when managed container workloads may matter more than they first appear
- when you need to rank Container Apps before deeper config, token, or workload review
- when managed identity, ingress, or revision posture makes one app stand out from quieter peers

## What To Look For

- externally reachable apps first
- visible hostnames that make the next validation path obvious
- managed identity presence
- environment and revision cues that suggest the app matters operationally

## Why It Matters

Container Apps often sit at a meaningful point between ingress and identity.

A publicly reachable Container App with managed identity can matter much more immediately than a
quiet internal app with no Azure identity context. `container-apps` helps you surface those
workloads before they disappear inside generic inventory or broader workload joins.

## What Should Stand Out First

- apps with external ingress first
- managed-identity-backed apps near the top inside that exposed group
- visible hostnames before quieter rows without obvious entry cues
- revision and environment context that explains why the app matters operationally

## If You See..., Go Next To...

- If you see external ingress and managed identity on the same app, go next to
  [Tokens-Credentials](Tokens-Credentials) because it shows whether that workload already surfaces a
  managed-identity token path.
- If you see managed identity on an app that looks important, go next to
  [Managed-Identities](Managed-Identities) because it shows the identity object and attachment
  context behind that workload.
- If you see a public hostname and want the shared compute picture, go next to
  [Workloads](Workloads) because it shows how that Container App sits next to other exposed and
  identity-bearing workloads.
- If the app looks operationally important and likely holds runtime configuration value, go next to
  [Env-Vars](Env-Vars) because it shows whether the same app also exposes secret-bearing or
  trust-shaping configuration.

## What To Do Next

- Start with the apps that combine ingress and managed identity.
- Treat Container Apps as first-class compute review targets, not background platform detail.
- Use the hostname, identity, and revision cues to decide whether the next question belongs in
  workloads, tokens, identities, or configuration.

## Loot Behavior

Loot currently keeps the top-ranked rows for this command. That ordering is useful, but it is not
yet a shipped semantic `high` / `medium` / `low` analyst contract unless the command explicitly
labels rows with a defended `priority` contract.

## Boundary

`container-apps` is a managed-container workload triage command.

It should rank the Container Apps that most deserve follow-up first. It is not deep revision
forensics, workload content retrieval, or exploit validation.
