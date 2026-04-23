# `functions`

`functions` is the serverless workload triage command for Azure Functions posture, hosting,
deployment, and identity cues.

Use it when you need to know which function apps deserve review before you start opening settings,
code, or trigger detail.

## What This Command Answers

- Which serverless workloads matter first?
- Which function apps combine reachability, identity, or sensitive runtime context in a way that
  matters now?
- Which function app should change what you inspect next?

## Run It

```bash
azurefox functions --output table
```

For saved structured output:

```bash
azurefox functions --output json
```

## Example Table Output

| function app | hostname | runtime | identity | deployment | posture |
| --- | --- | --- | --- | --- | --- |
| `func-orders` | `func-orders.azurewebsites.net` | `PYTHON|3.11; functions=~4` | `SystemAssigned, UserAssigned; user-assigned=1` | `storage=plain-text; kv-refs=1` | `https=yes; tls=1.2; ftps=Disabled; always-on=yes` |

## When To Use It

- when serverless workloads may be more important than they first appear
- when you need to rank function apps before deeper config, dependency, or trigger review
- when managed identity, Key Vault-backed settings, or sensitive runtime context make one function
  app stand out

## What To Look For

- visible workload reachability
- managed identity presence
- `azure_webjobs_storage_value_type=plain-text`
- Key Vault-backed settings and runtime or hosting cues that imply operational importance

## Why It Matters

Serverless apps can be easy to overlook while still holding meaningful access to data, storage,
queues, or other Azure services.

A function app with a visible hostname, managed identity, or sensitive runtime context may become a
strong foothold or pivot even if it looks smaller than a VM or web app. `functions` helps you
surface those workloads early.

## What Should Stand Out First

- visible workload reachability
- managed identity or other strong Azure adjacency
- runtime, hosting, storage, or deployment cues that suggest operational importance
- enough reason in the row to make the next follow-up obvious

## If You See..., Go Next To...

- If you see `azure_webjobs_storage_value_type=plain-text`, go next to
  [Tokens-Credentials](Tokens-Credentials) because it ranks that function as a direct credential
  surface rather than just a serverless workload.
- If you see one or more Key Vault-backed settings, go next to [Keyvault](Keyvault) because it
  shows the secret store boundary behind that function configuration.
- If you see system- or user-assigned identities on the function app, go next to
  [Managed-Identities](Managed-Identities) because it shows whether the function is also an Azure
  token path.

## What To Do Next

- Prioritize function apps that combine reachability with Azure identity or secret-bearing
  configuration.
- Treat serverless workloads as first-class investigation targets, not hidden implementation
  detail.
- Use the storage, Key Vault, and identity cues to decide which supporting boundary to inspect
  next.

## Loot Behavior

Loot currently keeps the top-ranked rows for this command. That ordering is useful, but it is not
yet a shipped semantic `high` / `medium` / `low` analyst contract unless the command explicitly
labels rows with a defended `priority` contract.

## Boundary

`functions` is a serverless workload triage command.

It should rank the function apps that most deserve follow-up first. It is not code retrieval,
trigger-payload analysis, or deep runtime forensics.
