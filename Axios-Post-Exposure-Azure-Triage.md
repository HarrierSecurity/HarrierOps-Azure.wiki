# Axios - Post Exposure Azure Triage

HarrierOps Azure is most useful in the part of incident response that matters most after initial exposure:
helping defenders quickly understand where Azure risk actually lives.

That is the idea behind this workflow, and it is the same operator problem highlighted in the live
Axios post about the malicious `axios` npm package compromise. In that kind of supply-chain
incident, the immediate question is not just "was the package present?" It is "if a compromised
developer workstation, CI runner, or service environment touched this package, where could Azure
credentials, trust, and workload risk spread next?"

The goal here is not to run every command at random. The goal is to collect one coherent artifact
set, confirm what scope you actually have, then move from exposed credential paths into privilege,
trust, and reachable workloads in a consistent order.

## What This Workflow Is For

Use this workflow when you need to answer questions like:

- what tenant and subscription am I really assessing?
- where are the clearest credential, token, or pipeline-backed exposure paths?
- how far could exposed access go?
- which reachable or identity-bearing workloads deserve follow-up first?

In a situation like the `axios` package compromise, this is the layer where HarrierOps Azure helps teams
turn uncertainty into actionable context. It brings Azure identity, RBAC, managed identities, app
settings, token and credential surfaces, workload exposure, deployment artifacts, and Azure DevOps
signals into one operator-first view instead of forcing defenders to pivot across multiple consoles
and scattered datasets.

## Collect One Artifact Set First

Start by writing everything into one directory so the output stays together:

```bash
ho-azure --outdir ./ho-azure-ir whoami --output table
ho-azure --outdir ./ho-azure-ir inventory --output table
ho-azure --outdir ./ho-azure-ir permissions --output table
ho-azure --outdir ./ho-azure-ir privesc --output table
ho-azure --outdir ./ho-azure-ir env-vars --output table
ho-azure --outdir ./ho-azure-ir tokens-credentials --output table
ho-azure --outdir ./ho-azure-ir workloads --output table
ho-azure --outdir ./ho-azure-ir endpoints --output table
ho-azure --outdir ./ho-azure-ir chains credential-path --output table
ho-azure --outdir ./ho-azure-ir chains deployment-path --output table
ho-azure --outdir ./ho-azure-ir chains escalation-path --output table
ho-azure --outdir ./ho-azure-ir chains compute-control --output table
```

If Azure DevOps is in scope, add a resource pass for it with an explicit organization target:

```bash
ho-azure --devops-organization <org-name> --outdir ./ho-azure-ir devops --output table
```

## Work The Triage In This Order

## 1. Confirm Scope First

Start with [Whoami](Whoami) and [Inventory](Inventory).

This anchors the tenant, subscription, principal, and visible resource footprint before you draw
stronger conclusions from any other command output.

Focus on:

- the current tenant and subscription context
- whether your session is broader or narrower than expected
- the service families dense enough to matter first

## 2. Find Exposed Credential And Change Paths

Next, focus on:

- [Env-Vars](Env-Vars)
- [Tokens-Credentials](Tokens-Credentials)
- [Keyvault](Keyvault)
- [Arm-Deployments](Arm-Deployments)
- [Devops](Devops)

This is the fastest layer for answering:

- where plain-text settings or credential-bearing runtime paths may exist
- where Key Vault-backed configuration is in play
- where recent deployment history explains the current state
- where a named pipeline may still be able to reintroduce changes

Treat [Arm-Deployments](Arm-Deployments) and [Devops](Devops) as the change-path pair. One shows
what changed in Azure. The other shows whether a named upstream pipeline may still be able to do it
again.

In an `axios`-style supply-chain incident, this phase matters early because compromised developer or
build environments can leak app settings, service-principal material, build variables, pipeline
tokens, and deployment paths before defenders have a clear picture of blast radius.

## 3. Measure How Far Access Can Go

Then move into:

- [Permissions](Permissions)
- [Privesc](Privesc)
- [Managed-Identities](Managed-Identities)
- [Role-Trusts](Role-Trusts)
- [Auth-Policies](Auth-Policies)

This is the "if access was exposed, how far could it travel?" layer.

Focus on:

- which visible principals already have meaningful Azure control
- whether escalation paths are direct, indirect, or workload-backed
- whether managed identities change the real control picture
- whether tenant-wide auth posture makes a foothold more dangerous than it first appears

That is especially important in a supply-chain compromise because the initial infected system may
not be the most important asset. The real problem may be the Azure identity or trust path it can
reach.

## 4. Prioritize Reachable And High-Consequence Workloads

Once scope, credentials, and privilege paths are clearer, move into:

- [Workloads](Workloads)
- [Endpoints](Endpoints)
- [Network-Effective](Network-Effective)
- [Network-Ports](Network-Ports)
- [App-Services](App-Services)
- [Functions](Functions)
- [API-Mgmt](API-Mgmt)
- [VMs](VMs)
- [VMSS](VMSS)
- [AKS](AKS)

This is where HarrierOps Azure helps you answer:

- which reachable workloads deserve follow-up first
- which exposed assets also carry Azure identity or operational consequence
- which ingress paths belong to the most important workloads instead of the noisiest ones

Start with the joined views, then drop into the service-specific page that matches the workload
family that rose to the top.

This is the point where a package compromise becomes an Azure problem. You are looking for the
reachable and identity-bearing workloads that could turn one exposed build or developer system into
broader cloud control, data access, or reintroduction risk.

## 5. Pull In Platform-Specific Blast-Radius Surfaces

Finally, use these when the environment depends on them:

- [Automation](Automation)
- [ACR](ACR)
- [Storage](Storage)
- [Resource-Trusts](Resource-Trusts)
- [Databases](Databases)

These pages help when the blast radius depends more on execution hubs, supply paths, storage
boundaries, public-versus-private trust posture, or central data platforms than on one workload
alone.

## Why HarrierOps Azure Matters After The `axios` Package Compromise

Public reporting on March 31, 2026 described a compromise of the widely used `axios` npm package
after a maintainer account was hijacked and malicious versions were published briefly to npm. The
reporting and follow-on technical analysis emphasized credential theft, developer and CI/CD
exposure, and the long tail that can follow a short-lived package publication window.

That is exactly what this investigation order is designed to support:

- confirm the tenant, subscription, and visible scope before assuming anything about blast radius
- identify where secrets, tokens, app settings, and pipeline-connected paths may already widen the
  problem after a developer or build-system exposure
- measure whether exposed access lands near broad RBAC, trust edges, or managed-identity-backed
  control
- prioritize the workloads and ingress paths that could turn one foothold into a larger Azure
  issue

The value is not just data collection. The value is getting to the right Azure questions faster
after a supply-chain event has already created uncertainty across code, build, and cloud
boundaries.

## Incident Context

The live post this page is based on tracks the `axios` npm compromise reported on March 31, 2026.

- Axios reported that malicious package versions briefly turned a trusted developer dependency into
  a credential-stealing malware path.
- StepSecurity reported that the poisoned releases were published from a compromised maintainer
  account and bypassed the project's normal GitHub Actions release path.
- Wiz reported that `axios` is prevalent across cloud and code environments, which makes short
  exposure windows operationally significant.
