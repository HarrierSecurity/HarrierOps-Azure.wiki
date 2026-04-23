# `inventory`

`inventory` is the fastest orientation command in HarrierOps Azure.

Use it when you need to understand what kind of Azure environment you landed in before you decide
which service family deserves attention first.

## What This Command Answers

- What is this subscription mostly made of?
- Which service families are dense enough to matter first?
- Does the environment look compute-heavy, storage-heavy, app-heavy, or comparatively sparse?

## Run It

```bash
ho-azure inventory --output table
```

For a saved structured artifact:

```bash
ho-azure inventory --output json
```

## Example Table Output

| resource groups | resources | top type | issues |
| --- | --- | --- | --- |
| `4` | `30` | `Microsoft.ContainerService/managedClusters` | `0` |

## When To Use It

- at the start of a new subscription review
- before diving into a specific service command
- any time you need a fast environment-shape check instead of detailed per-resource analysis

## What To Look For

- total resource and resource-group counts
- the most common resource types
- service families that dominate the environment
- density patterns that tell you where meaningful attack surface is likely concentrated

## Why It Matters

Good prioritization starts with knowing where the estate is actually dense.

If the environment is heavy in storage, app platforms, networking, or identity-bearing services,
that changes which HarrierOps Azure commands are likely to pay off first. `inventory` gives you that shape
up front so you do not waste time opening the wrong corner of the subscription first.

## What Should Stand Out First

- total resource and resource-group counts
- the most common resource types and service families
- density patterns that make the next command choice obvious
- enough summary to route the investigation without turning this into a per-resource report

## If You See..., Go Next To...

- If `top_resource_types` is heavy on `Microsoft.Storage/storageAccounts`, go next to `storage`
  because it ranks the accounts whose exposure and auth posture matter first.
- If `top_resource_types` is heavy on `Microsoft.Compute/virtualMachines` or
  `Microsoft.Network/networkInterfaces`, go next to `workloads` and `network-effective` because
  they show which compute assets are exposed enough to inspect first.
- If `top_resource_types` is heavy on `Microsoft.ContainerService/managedClusters`, go next to
  `aks` because it shows which clusters carry the most important identity and ingress cues.

## What To Do Next

- Pivot into the service family that dominates the current environment.
- Treat `inventory` as a routing command, not the end of the investigation.
- Use it to decide whether your next stop should be `storage`, `workloads`, `network-effective`,
  `aks`, or another service-specific command family.

## Boundary

`inventory` is an orientation command.

It should show the shape of the environment clearly enough to drive prioritization. It is not a
deep per-resource inventory or a service-specific exposure analysis.
