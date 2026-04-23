# Command Guides

These pages turn HarrierOps Azure command intent into operator-facing guidance.

They are written to answer four practical questions quickly:

- what the command is for
- when to run it
- what to look for in the output
- what to do next if the command finds something important

The current command-guide pass covers `core`, `identity`, `config`, `secrets`, `storage`,
`resource`, `network`, `compute`, and `orchestration` because those sections usually establish
orientation, privilege context, configuration shape, trust boundaries, ingress posture, workload
consequence, and the first high-value data and secret paths earliest.

## Core Command Guides

- [inventory](Inventory)

## Identity Command Guides

- [whoami](Whoami)
- [rbac](RBAC)
- [principals](Principals)
- [permissions](Permissions)
- [privesc](Privesc)
- [role-trusts](Role-Trusts)
- [cross-tenant](Cross-Tenant)
- [lighthouse](Lighthouse)
- [auth-policies](Auth-Policies)
- [managed-identities](Managed-Identities)

## Config Command Guides

- [arm-deployments](Arm-Deployments)
- [env-vars](Env-Vars)

## Secrets Command Guides

- [keyvault](Keyvault)
- [tokens-credentials](Tokens-Credentials)

## Storage Command Guides

- [storage](Storage)

## Resource Command Guides

- [automation](Automation)
- [devops](Devops)
- [acr](ACR)
- [api-mgmt](API-Mgmt)
- [databases](Databases)
- [resource-trusts](Resource-Trusts)

## Network Command Guides

- [dns](DNS)
- [endpoints](Endpoints)
- [application-gateway](Application-Gateway)
- [network-effective](Network-Effective)
- [network-ports](Network-Ports)
- [nics](Nics)

## Compute Command Guides

- [workloads](Workloads)
- [app-services](App-Services)
- [functions](Functions)
- [container-apps](Container-Apps)
- [container-instances](Container-Instances)
- [aks](AKS)
- [vms](VMs)
- [vmss](VMSS)
- [snapshots-disks](Snapshots-Disks)

## Orchestration Command Guides

### Chain Families

- [chains](Chains)
- [chains credential-path](Chains-Credential-Path)
- [chains deployment-path](Chains-Deployment-Path)
- [chains escalation-path](Chains-Escalation-Path)
- [chains compute-control](Chains-Compute-Control)

## Planned Buckets

These category buckets are reserved now so the wiki can scale without constant sidebar reshuffling:

- investigations: targeted workflows and future generic workflows

## Recommended Reading Order

Start with:

1. [inventory](Inventory)
2. [whoami](Whoami)
3. [principals](Principals)
4. [permissions](Permissions)

Then pivot based on what you learn:

- use [RBAC](RBAC) when you need the underlying assignment evidence
- use [Privesc](Privesc) when you want the most credible escalation paths first
- use [Role Trusts](Role-Trusts) when indirect control matters more than direct RBAC
- use [Cross-Tenant](Cross-Tenant) when the real control boundary may extend into another tenant
- use [Auth Policies](Auth-Policies) when tenant-wide identity posture may change how risky a
  finding really is
- use [Managed Identities](Managed-Identities) when workload-linked Azure identities look more
  important than human accounts
- use [Lighthouse](Lighthouse) when outside-tenant delegated management may change the real control
  picture
- use [ARM Deployments](Arm-Deployments) when recent infrastructure changes explain the current
  environment better than static inventory alone
- use [Env Vars](Env-Vars) when workload configuration may reveal the next trust, secret, or
  dependency path
- use [Keyvault](Keyvault) when secret-management boundaries look more important than general
  resource counts
- use [Tokens Credentials](Tokens-Credentials) when you need the shortest path to likely
  credential-bearing workloads
- use [Storage](Storage) when exposed or weakly protected data stores may matter more than workload
  posture
- use [Automation](Automation) or [Devops](Devops) when the interesting path is already a named
  execution or deployment surface rather than a single workload
- use [API-Mgmt](API-Mgmt), [Databases](Databases), or [ACR](ACR) when service-level trust or
  software-supply posture matters more than generic inventory
- use [Endpoints](Endpoints) when you need the fastest ingress-first view of what looks externally
  reachable
- use [Application-Gateway](Application-Gateway) when the shared ingress tier matters more than any
  one public hostname
- use [Network-Effective](Network-Effective) when you need the combined network picture instead of
  any one endpoint or rule table
- use [Workloads](Workloads) when you want the fastest joined workload view across exposure and
  identity
- use [App-Services](App-Services), [Functions](Functions), [Container Apps](Container-Apps),
  [Container Instances](Container-Instances), [AKS](AKS), [VMs](VMs), or [VMSS](VMSS) when one
  compute family now matters more than the cross-service overview
- use [Snapshots-Disks](Snapshots-Disks) when the more useful follow-up path may be an offline
  disk or snapshot behind the live workload
- use [Chains](Chains) when one honest grouped path story is more useful than reading several flat
  command outputs separately
- use [chains credential-path](Chains-Credential-Path) when the key problem is a visible
  credential clue and you need the shortest route to the likely downstream target
- use [chains deployment-path](Chains-Deployment-Path) when the important question is whether a
  deployment or automation surface can already change Azure now
- use [chains escalation-path](Chains-Escalation-Path) when you need the shortest defended story
  from the current foothold to stronger Azure control
- use [chains compute-control](Chains-Compute-Control) when a token-capable workload foothold may
  already map to stronger Azure control through its attached identity

## Practical Pattern

For a fast identity pass:

```bash
ho-azure inventory --output table
ho-azure whoami --output table
ho-azure principals --output table
ho-azure permissions --output table
ho-azure privesc --output table
```

For a quick secrets-oriented follow-up:

```bash
ho-azure keyvault --output table
ho-azure tokens-credentials --output table
```

For configuration and data-surface follow-up:

```bash
ho-azure arm-deployments --output table
ho-azure env-vars --output table
ho-azure storage --output table
```

For resource and network follow-up:

```bash
ho-azure automation --output table
ho-azure --devops-organization <org-name> devops --output table
ho-azure endpoints --output table
ho-azure application-gateway --output table
ho-azure network-effective --output table
```

For compute follow-up:

```bash
ho-azure workloads --output table
ho-azure app-services --output table
ho-azure functions --output table
ho-azure container-apps --output table
ho-azure container-instances --output table
ho-azure aks --output table
ho-azure vms --output table
```

For orchestration follow-up:

```bash
ho-azure chains credential-path --output table
ho-azure chains deployment-path --output table
ho-azure chains escalation-path --output table
ho-azure chains compute-control --output table
```

That gives you wider artifact packages, but the command guides below are still the best place to
understand what each command is actually telling you.
