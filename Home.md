# HarrierOps Azure Wiki

HarrierOps Azure is a Go CLI for attack-path-focused Azure reconnaissance, pivot analysis, and
management-plane cloud security workflows.
This wiki is the operator guide layer: quick starts, walkthroughs, examples, and interpretation
help.

Repo docs remain the source of truth for versioned behavior, output contracts, and roadmap
decisions.

## Start Here

- [Getting Started](Getting-Started)
- [Platform Notes](Platform-Notes)
- [Running Against The Proof Lab](Running-Against-The-Proof-Lab)
- [Understanding Output](Understanding-Output)
- [Command Guides](Command-Guides)

## Command Guide Coverage

Current command-guide coverage in the wiki:

- Core: [Inventory](Inventory)
- Identity: [Whoami](Whoami), [Principals](Principals), [Permissions](Permissions), [RBAC](RBAC),
  [Privesc](Privesc), [Role-Trusts](Role-Trusts), [Cross-Tenant](Cross-Tenant),
  [Lighthouse](Lighthouse), [Auth-Policies](Auth-Policies), [Managed-Identities](Managed-Identities)
- Config: [Arm-Deployments](Arm-Deployments), [Env-Vars](Env-Vars)
- Secrets: [Keyvault](Keyvault), [Tokens-Credentials](Tokens-Credentials)
- Storage: [Storage](Storage)
- Resource: [Automation](Automation), [Devops](Devops), [ACR](ACR), [API-Mgmt](API-Mgmt),
  [Databases](Databases), [Resource-Trusts](Resource-Trusts)
- Network: [DNS](DNS), [Endpoints](Endpoints), [Application-Gateway](Application-Gateway),
  [Network-Effective](Network-Effective), [Network-Ports](Network-Ports), [Nics](Nics)
- Compute: [Workloads](Workloads), [App-Services](App-Services), [Functions](Functions),
  [Container-Apps](Container-Apps), [Container-Instances](Container-Instances), [AKS](AKS),
  [VMs](VMs), [VMSS](VMSS), [Snapshots-Disks](Snapshots-Disks), `webjobs` (placeholder guide
  coming soon)
- Workflow: `azure-ml` (placeholder guide coming soon), `event-grid` (placeholder guide coming
  soon), `logic-apps` (placeholder guide coming soon)
- Orchestration: [Chains](Chains), [chains credential-path](Chains-Credential-Path),
  [chains deployment-path](Chains-Deployment-Path), [chains escalation-path](Chains-Escalation-Path),
  [chains compute-control](Chains-Compute-Control), `persistence` (placeholder overview coming
  soon), `persistence automation` (placeholder guide coming soon), `persistence app-service`
  (placeholder guide coming soon), `persistence azure-ml` (placeholder guide coming soon),
  `persistence functions` (placeholder guide coming soon), `persistence logic-apps` (placeholder
  guide coming soon), `persistence webjobs` (placeholder guide coming soon)

If you are new to HarrierOps Azure, start with [Command Guides](Command-Guides), then follow the
reading order from `inventory` into identity, config, secrets, storage, resource, network,
compute, and orchestration as the environment dictates.

## Common First Runs

Build the local binary:

```bash
go build -o ho-azure ./cmd/ho-azure
```

Run a quick identity sanity check:

```bash
ho-azure whoami --output table
```

Run a fast environment-shape check:

```bash
ho-azure inventory --output table
```

Run targeted follow-up when configuration, secrets, or data paths matter most:

```bash
ho-azure arm-deployments --output table
ho-azure env-vars --output table
ho-azure keyvault --output table
ho-azure tokens-credentials --output table
ho-azure storage --output table
```

Run resource and network follow-up when the interesting path is a named deployment surface,
service boundary, or ingress path:

```bash
ho-azure automation --output table
ho-azure devops --output table
ho-azure endpoints --output table
ho-azure application-gateway --output table
ho-azure network-effective --output table
```

Run compute follow-up when the important question is which workload, cluster, host, or offline disk
path matters first:

```bash
ho-azure workloads --output table
ho-azure app-services --output table
ho-azure functions --output table
ho-azure container-apps --output table
ho-azure container-instances --output table
ho-azure aks --output table
ho-azure vms --output table
```

Run orchestration follow-up when you want either a targeted grouped path or a broad transitional
path:

```bash
ho-azure chains credential-path --output table
ho-azure chains deployment-path --output table
ho-azure chains escalation-path --output table
ho-azure chains compute-control --output table
```

If you want the short version of platform differences before going deeper, start with
[Platform Notes](Platform-Notes).

## What Lives Where

- Wiki: walkthroughs, operator examples, practical investigation flow
- Repo docs: API mappings, output contracts, release process, roadmap
- CLI help: command-specific usage via `ho-azure <command> --help`

## Investigation Workflows

- [Axios - Post Exposure Azure Triage](Axios-Post-Exposure-Azure-Triage): a practical order for
  moving from scope confirmation into secrets, privilege, trust, and reachable workloads after a
  suspected exposure event
- [From EvilTokens to HarrierOps Azure: Why Token Theft Can Become Azure Control](From-EvilTokens-to-HarrierOps-Azure-Why-Token-Theft-Can-Become-Azure-Control):
  why EvilTokens-style token theft should be treated as an immediate Azure blast-radius question,
  and how HarrierOps Azure helps map the reachable identity, privilege, trust, and follow-on
  credential path from a live authenticated session

## Planned Wiki Areas

- [Command Guides](Command-Guides)
- FAQ / Known Limits
