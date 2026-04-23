# `automation`

`automation` is the Azure Automation triage command for execution hubs, runbooks, schedules,
webhooks, Hybrid Runbook Workers, and secure-asset concentration.

Use it when you need to know which Automation account most changes execution, persistence, or
cross-boundary control in the environment.

## What This Command Answers

- Which Automation accounts deserve review first?
- Which ones look like active execution hubs instead of quiet background assets?
- Which accounts combine identity, webhook, worker reach, and secure-asset concentration in a way
  that changes risk quickly?

## Run It

```bash
azurefox automation --output table
```

For saved structured output:

```bash
azurefox automation --output json
```

## Example Table Output

| automation account | identity | execution | triggers | workers | assets |
| --- | --- | --- | --- | --- | --- |
| `aa-hybrid-prod` | `SystemAssigned` | `published=6/7; job-schedules=5` | `schedules=4; webhooks=2` | `groups=1` | `cred=2; cert=1; conn=2; vars=5 (4 enc)` |
| `aa-lab-quiet` | `none` | `published=1/2; job-schedules=1` | `schedules=1; webhooks=0` | `groups=0` | `cred=0; cert=0; conn=1; vars=2 (1 enc)` |

## When To Use It

- when Azure Automation may be acting as a recurring execution or persistence surface
- when you need to distinguish active automation hubs from quieter accounts
- when managed identity, webhook start paths, or Hybrid Worker reach matter more than generic
  workload inventory

## What To Look For

- Automation accounts with managed identity
- webhook-backed runbooks and stronger schedule density
- Hybrid Runbook Worker group presence
- concentrations of credentials, certificates, connections, variables, or encrypted variables

## Why It Matters

Azure Automation can centralize execution, identity, and shared secure assets in one place.

A quiet-looking Automation account may still hold a privileged managed identity, a remotely
triggerable runbook surface, worker reach into non-Azure environments, or many secure assets that
other automation paths depend on. `automation` helps you rank those accounts before you spend time
on less consequential automation surfaces.

## What Should Stand Out First

- Hybrid Runbook Worker presence
- managed identity presence
- webhook-backed execution
- higher runbook, schedule, and secure-asset concentration

## If You See..., Go Next To...

- If you see a top-ranked Automation account with managed identity, go next to
  [Permissions](Permissions) because it confirms what that execution hub can do in Azure.
- If you see webhook-backed or worker-backed execution, go next to [Role-Trusts](Role-Trusts)
  because indirect control over the backing identity or app path becomes more important.
- If secure assets or Key Vault-like dependency cues look central to the account, go next to
  [Keyvault](Keyvault) because it shows the secret-management boundary behind that automation path.

## What To Do Next

- Start with the Automation accounts that combine identity, worker reach, and trigger surface.
- Treat active execution hubs as more important than dormant inventory.
- Use this page to decide whether the next question is about identity control, secret backing, or
  the broader execution path itself.

## Loot Behavior

Loot currently keeps the top-ranked rows for this command. That ordering is useful, but it is not
yet a shipped semantic `high` / `medium` / `low` analyst contract unless the command explicitly
labels rows with a defended `priority` contract.

## Boundary

`automation` is an account-level posture and execution-shape command.

It should identify the Automation accounts that most deserve review next. It is not runbook export,
secret retrieval, or job-content forensics.
