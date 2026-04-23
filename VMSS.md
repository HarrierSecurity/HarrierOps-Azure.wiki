# `vmss`

`vmss` is the scale-set triage command for fleet-level exposure, identity, and operational cues.

Use it when you need to know which VMSS-backed workloads deserve review before you treat them like
ordinary standalone VMs.

## What This Command Answers

- Which scale sets matter first?
- Which grouped compute platforms combine exposure, identity, or wider operational consequence in a
  way that matters now?
- Which VMSS should change what you inspect next?

## Run It

```bash
ho-azure vmss --output table
```

For saved structured output:

```bash
ho-azure vmss --output json
```

## Example Table Output

| scale set | location | sku / capacity | orchestration | identity | frontend |
| --- | --- | --- | --- | --- | --- |
| `vmss-edge-01` | `eastus` | `Standard_D4s_v5; instances=6; zones=2` | `Uniform; upgrade=Rolling` | `SystemAssigned; ids=1` | `public-ip=1; nat-pools=1; lb-backends=1` |
| `vmss-batch-01` | `centralus` | `Standard_D2s_v5; instances=2` | `Flexible; upgrade=Manual` | `-` | `-` |

## When To Use It

- when one scale set may represent a broader application tier or reusable compute foothold
- when you need fleet-level context before drilling into individual hosts
- when public ingress or managed identity makes a scale set more important than any single VM

## What To Look For

- `public_ip_configuration_count` or `inbound_nat_pool_count` above zero
- managed identity on the scale set
- signs of broader operational centrality such as larger fleet size or workload relevance
- rows that imply the same path may exist across many instances, not just one host

## Why It Matters

Compromise of a scale set can matter at fleet scale.

A reachable or privileged scale set may support a larger application surface, wider token-minting
opportunity, or more durable persistence story than a single VM. `vmss` helps you prioritize those
fleet paths directly.

## What Should Stand Out First

- visible ingress or broader exposure
- managed identity or other strong Azure adjacency
- signs of operational centrality such as larger fleet size
- enough context to show why a fleet path matters more than one host

## If You See..., Go Next To...

- If you see a scale set with `public_ip_configuration_count` or `inbound_nat_pool_count` above
  zero, go next to [Network-Effective](Network-Effective) because it helps confirm how strong that
  fleet's visible ingress story really is.
- If you see a scale set with managed identity, go next to
  [Managed-Identities](Managed-Identities) because it shows whether that fleet is also an Azure
  token path.
- If you need host-level context behind a scale set that looks important, go next to [VMs](VMs)
  because it shows the compute assets HarrierOps Azure already surfaces around that workload family.

## What To Do Next

- Start with the fleets that combine exposure and Azure identity.
- Treat scale sets as platform paths that may repeat risk across many instances.
- Use this command to decide whether the next stop belongs in network posture, managed identity, or
  deeper host review.

## Loot Behavior

Loot currently keeps the top-ranked rows for this command. That ordering is useful, but it is not
yet a shipped semantic `high` / `medium` / `low` analyst contract unless the command explicitly
labels rows with a defended `priority` contract.

## Boundary

`vmss` is a fleet-level compute triage command.

It should rank the scale-set-backed workloads that most deserve follow-up first. It is not
per-instance forensics, guest inspection, or autoscale-policy deep analysis.
