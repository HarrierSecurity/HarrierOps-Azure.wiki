# Getting Started

This page is the fastest path from install to a believable first HarrierOps Azure run.

## 1. Install

For most users, the normal install is a local source build:

```bash
go build -o ho-azure ./cmd/azurefox
```

If you prefer to run directly from source without creating a local binary first:

```bash
go run ./cmd/azurefox help
```

## 2. Authenticate

HarrierOps Azure checks credentials in this order:

1. Azure CLI credential
2. Environment/service principal credential

Browser-based Azure CLI example:

```bash
az login
az account set --subscription <subscription-id>
```

Service principal example:

```bash
# macOS/Linux
export AZURE_TENANT_ID=<tenant-id>
export AZURE_CLIENT_ID=<client-id>
export AZURE_CLIENT_SECRET=<client-secret>
```

```powershell
# Windows PowerShell
$env:AZURE_TENANT_ID="<tenant-id>"
$env:AZURE_CLIENT_ID="<client-id>"
$env:AZURE_CLIENT_SECRET="<client-secret>"
```

## 3. Pick An Output Directory

By default, HarrierOps Azure writes artifacts into your current directory.
For ad hoc runs, it is usually cleaner to pass `--outdir` explicitly:

```bash
ho-azure --outdir ./ho-azure-demo whoami --output table
```

Relative paths like `./ho-azure-demo` are a simple cross-platform default. If you already have a
preferred temp or working directory, use that instead.

## 4. Run Your First Commands

Check who HarrierOps Azure sees you as:

```bash
ho-azure --outdir ./ho-azure-demo whoami --output table
```

Take a broader inventory pass:

```bash
ho-azure --outdir ./ho-azure-demo inventory --output table
```

Run a grouped identity-focused follow-up:

```bash
ho-azure --outdir ./ho-azure-demo permissions --output table
ho-azure --outdir ./ho-azure-demo privesc --output table
ho-azure --outdir ./ho-azure-demo chains escalation-path --output table
```

## 5. Ask For Help

HarrierOps Azure supports generic and scoped help:

```bash
go run ./cmd/azurefox help
ho-azure help
ho-azure help permissions
ho-azure whoami --help
```

## Where To Go Next

- Use [Understanding Output](Understanding-Output) to learn where artifacts land and how to read
  them
- Use [Running Against The Proof Lab](Running-Against-The-Proof-Lab) if you want a disposable
  environment for demos and validation
