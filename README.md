# btp-open-cli

Open-source CLI for SAP BTP — bulk-manage users, apps and services across multiple Cloud Foundry subaccounts and regions

## Why btp-open-cli?

- **Open source, fully improvable.** Many BTP/CF CLIs exist but their source code is closed — you can use them but you cannot adapt them when they fall short. `btp-open-cli` is fully open: every command, every API call, every output format is visible and changeable.

- **Built for bulk operations across regions.** Most existing tools target a single subaccount or space at a time. `btp-open-cli` treats your entire BTP landscape as the unit of work — commands span all subaccounts and spaces across multiple regions in one invocation.

- **Vibe-code your own commands.** The codebase is intentionally readable and consistent. Adding a new command or tweaking an existing one is a short conversation with an AI coding assistant — no build toolchain expertise required.

- **AI-agent ready.** Every command is a self-contained, scriptable binary with structured output (TOON, JSON, CSV). Commands can be wired directly into AI agents and automation pipelines today, and will continue to work as agentic tooling matures.

![btp-open-cli vs other BTP/CF CLIs](./doc/img/btp-cli-comparison-v2.png)

## Installation

### Option A — Download pre-built binary (recommended)

Pre-built binaries for every platform are attached to each [release](https://github.com/sap-pilot/btp-open-cli/releases/latest).

#### Windows

Open PowerShell and run:

```powershell
Invoke-WebRequest -Uri "https://github.com/sap-pilot/btp-open-cli/releases/latest/download/bo-windows-amd64.exe" -OutFile "bo.exe"
```

Start using the CLI:

```powershell
.\bo.exe login --regions us10,us20
```

#### Linux

```bash
wget -O bo https://github.com/sap-pilot/btp-open-cli/releases/latest/download/bo-linux-amd64
chmod +x ./bo
./bo login --regions us10,us20
```

#### macOS (Apple Silicon)

```bash
wget -O bo https://github.com/sap-pilot/btp-open-cli/releases/latest/download/bo-darwin-arm64
chmod +x ./bo
./bo login --regions us10,us20
```

> **macOS Gatekeeper:** if macOS blocks the binary, run `xattr -d com.apple.quarantine ./bo` to remove the quarantine flag, then retry.

Move the binary to your PATH (optional, Linux/macOS):

```bash
mv bo ~/.local/bin/
```

### Option B — Build from source

Requires Go 1.22+. Install Go on Ubuntu:

```bash
wget https://go.dev/dl/go1.22.5.linux-amd64.tar.gz
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.22.5.linux-amd64.tar.gz
echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.bashrc
source ~/.bashrc
go version
```

Clone and compile:

```bash
git clone https://github.com/sap-pilot/btp-open-cli.git
cd btp-open-cli
go build -o bo
mv bo ~/.local/bin/   # optional
```

## Built-in Commands

### Common

| Command | Description |
|---|---|
| [`login`](#login) | Authenticate against one or more SAP BTP Cloud Foundry regions |
| [`logoff`](#logoff) | Clear all stored OAuth tokens and cached credentials |
| [`orgs`](#orgs) | Interactively select the default org scope for this session |
| [`update`](#update) | Update the `bo` binary in place from a specific or the latest GitHub release |
| [`version`](#version) | Print the current version |

### CF Org

| Command | Description |
|---|---|
| [`org-spaces`](#org-spaces) | List all accessible CF organizations and their spaces |
| [`spaces`](#spaces) | List spaces in the currently selected or specified orgs |
| [`org-users`](#org-users) | List users across all accessible CF organizations |
| [`org-space-users`](#org-space-users) | List users at both organization and space level |
| [`create-org-space-users`](#create-org-space-users) | Add users with org and space roles from a CSV file |
| [`delete-org-space-users`](#delete-org-space-users) | Remove users from every space and org across all accessible CF orgs |
| [`apps`](#apps) | List Cloud Foundry applications across all accessible organizations and spaces |
| [`update-apps-env`](#update-apps-env) | Create/update apps' user-provided environment variables from a `bo apps --include-env` export |
| [`html5-apps`](#html5-apps) | List HTML5 application metadata from HTML5 Application Repository service instances |
| [`service-credentials`](#service-credentials) | Extract VCAP_SERVICES credentials from matching apps across orgs as a flat JSON array |
| [`create-ups`](#create-ups) | Create or update user-provided services from a service-credentials.json file, broadcast across orgs |
| [`service-instances`](#service-instances) | List service instances across orgs and spaces, optionally including user-provided credentials |
| [`service-keys`](#service-keys) | List service keys across orgs and spaces, optionally including credentials |
| [`create-service-keys`](#create-service-keys) | Create or update service keys for matching service instances across orgs and spaces |
| [`delete-service-instances`](#delete-service-instances) | Delete service instances (and their bindings/keys) matching name patterns, across orgs and spaces |
| [`delete-service-keys`](#delete-service-keys) | Delete service keys matching name patterns, across orgs and spaces |
| [`start-apps`](#start-apps) | Start apps matching name patterns, across orgs and spaces |
| [`stop-apps`](#stop-apps) | Stop apps matching name patterns, across orgs and spaces |
| [`restart-apps`](#restart-apps) | Restart apps matching name patterns, across orgs and spaces, optionally with a zero-downtime `--strategy` |
| [`restage-apps`](#restage-apps) | Restage apps matching name patterns, across orgs and spaces, optionally with a zero-downtime `--strategy` |

### XSUAA Users

| Command | Description |
|---|---|
| [`users`](#users) | List XSUAA users across all accessible CF organizations |
| [`create-users`](#create-users) | Create XSUAA users and assign role collections |
| [`delete-users`](#delete-users) | Delete XSUAA users across all accessible CF organizations |
| [`roles`](#roles) | Export XSUAA roles (with attributes) across all accessible CF organizations |
| [`create-roles`](#create-roles) | Create XSUAA roles from an exported roles file |
| [`update-roles`](#update-roles) | Update XSUAA roles from an exported roles file |
| [`delete-roles`](#delete-roles) | Delete XSUAA roles by name pattern, or from an exported roles file |
| [`role-collections`](#role-collections) | List XSUAA role collections across all accessible CF organizations |
| [`create-role-collections`](#create-role-collections) | Create XSUAA role collections from an exported role-collections file |
| [`update-role-collections`](#update-role-collections) | Update XSUAA role collections from an exported role-collections file |
| [`delete-role-collections`](#delete-role-collections) | Delete XSUAA role collections by name pattern, or from an exported role-collections file |

### Destination

| Command | Description |
|---|---|
| [`subaccount-destinations`](#subaccount-destinations) | List subaccount-level destinations via the destination service |
| [`create-subaccount-destinations`](#create-subaccount-destinations) | Create subaccount-level destinations via the destination service |
| [`update-subaccount-destinations`](#update-subaccount-destinations) | Update subaccount-level destinations via the destination service |
| [`delete-subaccount-destinations`](#delete-subaccount-destinations) | Delete subaccount-level destinations via the destination service |
| [`space-destinations`](#space-destinations) | List instance-level destinations for a CF space, or every accessible space if `--space` is omitted |
| [`create-space-destinations`](#create-space-destinations) | Create instance-level destinations in all destination service instances of a CF space |
| [`update-space-destinations`](#update-space-destinations) | Update instance-level destinations in all destination service instances of a CF space |
| [`delete-space-destinations`](#delete-space-destinations) | Delete named instance-level destinations from all destination service instances of a CF space |
| [`destinations`](#destinations) | List both subaccount-level and instance-level destinations for the target orgs |

### Subaccount Automation

| Command | Description |
|---|---|
| [`describe-subaccount`](#describe-subaccount) | Describe a single BTP subaccount: CIS metadata, spaces, destinations, role collections |

### Utilities

| Command | Description |
|---|---|
| [`clear-logs`](#clear-logs) | Delete all local log files under `~/.bo/log/` |
| [`compare`](#compare) | Compare two (or more paired) CSV/JSON files into a single side-by-side HTML diff report |
| [`completion`](#completion) | Generate shell autocompletion script (bash, zsh, fish, PowerShell) |
| [`count-lines`](#count-lines) | Count total lines of source code files within a folder |
| [`reorg-wiki-attachments`](#reorg-wiki-attachments) | Reorganize wiki attachment files from a flat folder into per-page subdirectories |
| [`sort`](#sort) | Sort the rows of CSV/JSON file(s) on disk, in place or to a new file |

### `login`

Authenticate against one or more SAP BTP Cloud Foundry regions.

```bash
# Interactive password login (single region)
bo login --region us10

# Interactive password login (multiple regions)
bo login --regions us10,us20,eu10

# Non-interactive login for CI/CD (e.g. GitHub Actions)
bo login --regions us10,us20,eu10 -u user@example.com -p secret

# SSO passcode login
bo login --sso --regions us10,us20,eu10
```

Regions are persisted — subsequent commands reuse them if `--regions` is not specified.

#### Automatic token refresh

OAuth access tokens expire after a few hours. When any command receives an HTTP 401 from the CF API, `bo` automatically attempts to recover without interrupting the operation:

1. **Silent refresh** — tries the stored OAuth refresh token to obtain a new access token without any prompts. If this succeeds the command continues transparently.
2. **Interactive re-authentication** — if the refresh token is also expired or invalid, `bo` prints a message and prompts for credentials using the same method as the last login:
   - Password login: prompts for email and password
   - SSO login: shows the passcode URL and prompts for a new one-time passcode
3. If re-authentication succeeds the command resumes; if it fails (or you press Ctrl-C) the affected region is skipped with a warning.

All interactive prompts — email, password, SSO passcode, and `[y/N]` confirmations — respect **Ctrl-C** and exit cleanly.

### `logoff`

Clear all stored OAuth tokens and cached service credentials (regions are preserved for the next login).

```bash
bo logoff
```

Clears: CF region tokens, XSUAA access tokens, destination service access tokens. Regions are preserved so the next `bo login` reuses the same region list.

### `orgs`

Interactively select which accessible CF orgs should be the **default scope** for
org-aware commands (`spaces`, `org-users`, `org-space-users`, `apps`,
`service-credentials`, `create-ups`, `service-instances`, `service-keys`,
`create-service-keys`, `delete-service-instances`, `delete-service-keys`,
`start-apps`, `stop-apps`, `restart-apps`, `restage-apps`, `users`, `role-collections`,
`subaccount-destinations` and its create/update/delete variants, and
`describe-subaccount`) when they're run
without `--org` or `--orgs`.

Each org is numbered (`01`, `02`, ... — widening to 3 digits past 99 orgs).
Controls: up/down to move the highlight, space to toggle the highlighted org,
type an org's number to jump to and toggle it directly, `a` to select every
org, `c` to clear the selection, enter to confirm — or just confirm the
highlighted org if nothing was checked — and Esc, `q`, or Ctrl-C to abort.
Aborting doesn't change anything: whatever default org scope was already in
effect is reported the same way a confirmed selection would be (same
`--format`), rather than an error. When the list is longer than fits on
screen, it scrolls to fit the terminal's actual height instead of leaving
duplicate rows behind — PageUp/PageDown (besides up/down past either edge of
what's visible) scroll a full screen at a time, and a status line reports
which entries are currently shown.

**The selection applies only to the current login session.** It's saved to
`~/.bo/credentials.json`, but running `bo login` or `bo logoff` clears it — you'll
need to run `bo orgs` again (or pass `--org`/`--orgs` directly) after your next login.
Running `bo orgs` again within the same session pre-checks whatever is currently
selected in the picker, so you can tweak the scope instead of starting over —
only `bo login`/`bo logoff` clear it.

If an org-aware command is run with no `--org`/`--orgs` and no default scope has
been set yet, it prints an error telling you to run `bo orgs` first.

**`--select <pattern>` picks matching orgs and sets the default scope with no
prompt at all — meant for batch scripts.** Unlike `--all` (which still checks
for a TTY before it would otherwise show the picker), `--select` never
touches the terminal. `pattern` is a comma-separated, case-insensitive
keyword list — same convention as `--include`/`--exclude` — but matched
against both `org_name` *and* `org_id`, so a script can target an exact org
by GUID as reliably as by name substring. It's applied after
`--include`/`--exclude` filtering, takes precedence over `--all` when both
are given, and errors out if nothing matches rather than silently clearing
the scope.

**`--output`/`-o` writes to a file and skips the picker entirely.** Rather than
writing the *selected* scope, passing `--output` makes `bo orgs` print the
full list of accessible orgs (after `--include`/`--exclude` filtering)
straight to that file, with no prompting and no waiting for input — both
`--all` and `--select` are ignored in this mode, and the default org scope
is left untouched.
`--format` is only valid together with `--output`, since without a file the
command's output is the interactive picker itself, not a listing one of
these formats could represent. If `--format` is not explicitly given, it is
auto-detected from `--output`'s extension: `.json` selects `json`, `.csv`
selects `csv`, `.toon` selects `toon` — otherwise the default `toon` applies.
Pass `--format` explicitly to override the extension.

```bash
# Interactively pick the default org scope for this session
bo orgs

# Select every accessible org without prompting
bo orgs --all

# Narrow the picker (or --all selection) to orgs whose name contains any of
# these comma-separated, case-insensitive keywords
bo orgs --include prod,staging
bo orgs --exclude sandbox,test

# Specific regions
bo orgs --regions us10,us20,eu10

# Batch-script friendly: switch the default org scope non-interactively by
# name or org_id, no TTY required, selection echoed to stdout
bo orgs --select prod-org
bo orgs --select <org-guid>

# Non-interactive: dump every accessible org straight to a file, skipping
# the picker — shell '>' doesn't work here since the interactive picker
# also writes to stdout. --format is auto-detected from the .csv extension
# here, so it could also be omitted
bo orgs --output my-orgs.csv --format csv

# Narrow the dumped list to prod orgs and save as a reusable --orgs CSV
bo orgs --include prod --format csv -o prod-orgs.csv
bo create-org-space-users users.csv --orgs prod-orgs.csv
```

Default TOON output (the full list of accessible orgs, fields ordered to match the picker):
```
regions:
  - region: us10
    orgs:
      - org_name: my-org
        org_id: <org-guid>
```

The `--format csv` output (`region,org_name,org_id`) is compatible with the `--orgs` and `--excludeOrgs` flags accepted by `create-org-space-users`, `delete-org-space-users`, `spaces`, `org-users`, `org-space-users`, `apps`, `service-credentials`, `create-ups`, `service-instances`, `service-keys`, `create-service-keys`, `delete-service-instances`, `delete-service-keys`, `start-apps`, `stop-apps`, `restart-apps`, `restage-apps`, `users`, `role-collections`, `subaccount-destinations` (and its create/update/delete variants), and `describe-subaccount` — those flags identify columns by name, so either column order parses correctly.

### `org-spaces`

List all accessible CF organizations and their spaces.

```bash
# TOON output (default)
bo org-spaces

# JSON output
bo org-spaces --format json

# CSV output (region,org_id,org_name,space_id,space_name)
bo org-spaces --format csv

# Specific regions
bo org-spaces --regions us10,us20,eu10

# Only show spaces where org_name or space_name contains any of these
# comma-separated, case-insensitive keywords
bo org-spaces --include prod,staging

# Exclude spaces where org_name or space_name contains any of these keywords
bo org-spaces --exclude sandbox,test

# Limit output to just these columns, in this order, for any --format
# (switches json/toon to the flat {rows:[...]} view too)
bo org-spaces --fields org_name,space_name

# Sort by one or more columns, in priority order (":desc" for descending)
bo org-spaces --sort-by org_name,space_name
```

TOON output format:
```
regions:
  - region: us10
    orgs:
      - org_id: <org-guid>
        org_name: my-org
        spaces:
          - space_id: <space-guid>
            space_name: dev
          - space_id: <space-guid>
            space_name: prod
```

CSV columns: `region,org_id,org_name,space_id,space_name` — one row per space; `region`, `org_id`, and `org_name` are repeated for every space in the same org. Orgs with no spaces are omitted from the CSV output. `json`/`toon` normally nest `regions`/`orgs`/`spaces` instead, but switch to that same flat `{"rows": [...]}` view whenever `--fields` or `--sort-by` is given.

Use `--fields <column,...>` (case-insensitive, comma-separated, any of the columns above) to limit output to just those columns, in the order given. Omit it to get every column.

Use `--sort-by <column,...>` to sort rows by one or more of those same columns, in priority order, each optionally suffixed with `:desc` for descending (`:asc` is the default). Omit it to keep the default order: sorted by `space_name` within each org.

### `spaces`

List spaces in the **currently selected or specified orgs**, rather than every accessible org — the org-scoped counterpart to `org-spaces`.

If neither `--org` nor `--orgs` is given, the default org scope selected via [`bo orgs`](#orgs) is used.

```bash
# Spaces in the default org scope (TOON output)
bo spaces

# JSON or CSV output
bo spaces --format json
bo spaces --format csv

# Restrict to specific orgs
bo spaces --org <org-guid>
bo spaces --orgs target-orgs.csv

# Only show spaces where org_name or space_name contains any of these
# comma-separated, case-insensitive keywords
bo spaces --include prod,staging
bo spaces --exclude sandbox,test

# Write output to a file instead of stdout; --format is auto-detected from
# -o's extension (.json, .csv, .toon) when not explicitly given — this
# writes CSV without needing --format csv
bo spaces -o spaces.csv

# Limit output to just these columns, in this order, for any --format
# (switches json/toon to the flat {rows:[...]} view too)
bo spaces --fields org_name,space_name

# Sort by one or more columns, in priority order (":desc" for descending)
bo spaces --sort-by org_name,space_name
```

TOON output format (same shape as `org-spaces`):
```
regions:
  - region: us10
    orgs:
      - org_id: <org-guid>
        org_name: my-org
        spaces:
          - space_id: <space-guid>
            space_name: dev
          - space_id: <space-guid>
            space_name: prod
```

CSV columns: `region,org_id,org_name,space_id,space_name`. `json`/`toon` normally nest `regions`/`orgs`/`spaces` instead, but switch to that same flat `{"rows": [...]}` view whenever `--fields` or `--sort-by` is given.

Use `--fields <column,...>` (case-insensitive, comma-separated, any of the columns above) to limit output to just those columns, in the order given. Omit it to get every column.

Use `--sort-by <column,...>` to sort rows by one or more of those same columns, in priority order, each optionally suffixed with `:desc` for descending (`:asc` is the default). Omit it to keep the default order: sorted by `space_name` within each org.

### `org-users`

List all users across every accessible CF organization.

If neither `--org` nor `--orgs` is given, the default org scope selected via
[`bo orgs`](#orgs) is used; if no default scope has been set either, run `bo orgs`
first or pass `--org`/`--orgs` directly.

```bash
# Default TOON output (uses the default scope from `bo orgs`)
bo org-users

# JSON output
bo org-users --format json

# CSV output
bo org-users --format csv

# Only include users where id, name, origin, or roles contain any of these
# comma-separated, case-insensitive keywords
bo org-users --include manager,auditor

# Exclude users where id, name, origin, or roles contain any of these keywords
bo org-users --exclude sap.default,sap.ids

# Restrict to a single org by GUID
bo org-users --org <org-guid>

# Include only specific orgs (CSV: region,org_id,org_name)
bo org-users --orgs target-orgs.csv

# Specific regions
bo org-users --regions us10,us20,eu10

# Write output to a file instead of stdout; --format is auto-detected from
# the extension (.json, .csv, .toon) when not explicitly given
bo org-users --output org-users.csv

# Limit output to just these columns, in this order, for any --format
# (switches json/toon to the flat {rows:[...]} view too)
bo org-users --fields cfuser_name,cfuser_roles

# Sort by one or more columns, in priority order (":desc" for descending)
bo org-users --sort-by cfuser_name
```

`csv` is always a flat list, one row per user, with columns: `region,org_id,org_name,cfuser_id,cfuser_name,cfuser_origin,cfuser_roles`. `json`/`toon` normally nest `regions`/`orgs`/`cfusers` instead, but switch to that same flat `{"rows": [...]}` view whenever `--fields` or `--sort-by` is given.

Use `--fields <column,...>` (case-insensitive, comma-separated, any of the columns above) to limit output to just those columns, in the order given. Omit it to get every column.

Use `--sort-by <column,...>` to sort rows by one or more of those same columns, in priority order, each optionally suffixed with `:desc` for descending (`:asc` is the default). Omit it to keep users in their natural (API) order.

### `org-space-users`

List users at both the organization and space level.

The `--format uar.csv` option produces a User Access Review export: one row per org/space membership, columns `Space/Org ID,Space/Org Name,Group Type,Member,Role`. `Group Type` is `Organization` or `Space`; `Role` lists all roles the member holds at that scope, comma-separated.

If neither `--org` nor `--orgs` is given, the default org scope selected via
[`bo orgs`](#orgs) is used; if no default scope has been set either, run `bo orgs`
first or pass `--org`/`--orgs` directly.

```bash
# Default TOON output (uses the default scope from `bo orgs`)
bo org-space-users

# JSON output
bo org-space-users --format json

# CSV output
bo org-space-users --format csv

# User Access Review CSV: one row per org/space membership
# (columns: Space/Org ID,Space/Org Name,Group Type,Member,Role)
bo org-space-users --format uar.csv

# Only include users where id, name, origin, or roles contain any of these
# comma-separated, case-insensitive keywords
bo org-space-users --include manager,auditor

# Exclude users where id, name, origin, or roles contain any of these keywords
bo org-space-users --exclude sap.default,sap.ids

# Restrict to a single org by GUID
bo org-space-users --org <org-guid>

# Include only specific orgs (CSV: region,org_id,org_name)
bo org-space-users --orgs target-orgs.csv

# Specific regions
bo org-space-users --regions us10,us20,eu10

# Write output to a file instead of stdout; --format is auto-detected from
# the extension (.json, .csv, .toon — uar.csv is never auto-detected, pass
# --format uar.csv explicitly) when not explicitly given
bo org-space-users --output org-space-users.csv

# Limit output to just these columns, in this order, for any --format
# (switches json/toon to the flat {rows:[...]} view too; ignored for uar.csv)
bo org-space-users --fields space_name,cfuser_name,cfuser_roles

# Sort by one or more columns, in priority order (":desc" for descending;
# ignored for uar.csv)
bo org-space-users --sort-by space_name,cfuser_name
```

`csv` is always a flat list, one row per user, with columns: `region,org_id,org_name,space_id,space_name,cfuser_id,cfuser_name,cfuser_origin,cfuser_roles` (`space_id`/`space_name` are empty for org-level users). `json`/`toon` normally nest `regions`/`orgs`/`spaces` instead, but switch to that same flat `{"rows": [...]}` view whenever `--fields` or `--sort-by` is given.

Use `--fields <column,...>` (case-insensitive, comma-separated, any of the columns above) to limit output to just those columns, in the order given. Omit it to get every column. Ignored for `uar.csv`, whose columns are fixed.

Use `--sort-by <column,...>` to sort rows by one or more of those same columns, in priority order, each optionally suffixed with `:desc` for descending (`:asc` is the default). Omit it to keep users in their natural (API) order. Ignored for `uar.csv`.

### `create-org-space-users`

Add users to CF organizations and spaces from a CSV file. Two CSV formats are accepted:

**Simple 3-column format** (broadcast — no targeting info; the command discovers all accessible orgs and spaces):

```
cfuser_name,cfuser_origin,cfuser_roles
alice@example.com,sap.ids,organization_manager;organization_user;space_developer
```

**Full 9-column format** (produced by `bo org-space-users --format csv`; enables precise per-row targeting):

```
region,org_id,org_name,space_id,space_name,cfuser_id,cfuser_name,cfuser_origin,cfuser_roles
eu20,739543ac-...,my-org,,,u1,alice@example.com,sap.ids,organization_manager;organization_user
eu20,739543ac-...,my-org,71202847-...,dev,,alice@example.com,sap.ids,space_developer;space_manager
```

**Broadcast semantics** — empty columns in the 9-column format (or using the 3-column format) trigger automatic discovery:

| Empty column | Behaviour |
|---|---|
| `region` | Target all active CF regions stored in credentials |
| `org_id` | Discover and target all accessible CF orgs (filtered by `--orgs` / `--excludeOrgs`) |
| `space_id` + `space_name` | Target all spaces in each resolved org (if `cfuser_roles` includes `space_*` roles) |
| `space_id` only | Match spaces by `space_name` across each resolved org |

Roles are split by prefix: `organization_*` roles are applied at the org level; `space_*` roles are applied at the space level.

```bash
# Apply all rows (shows TOON preview, prompts y/N)
bo create-org-space-users org-space-users.csv

# Skip confirmation prompt
bo create-org-space-users org-space-users.csv -y

# Filter by org (CSV: region,org_id,org_name)
bo create-org-space-users org-space-users.csv --orgs target-orgs.csv

# Exclude specific orgs (CSV: region,org_id,org_name)
bo create-org-space-users org-space-users.csv --excludeOrgs prod-orgs.csv

# Only process rows for specific regions (also restricts broadcast rows)
bo create-org-space-users org-space-users.csv --regions eu20,us10

# Skip users where cfuser_name, cfuser_origin, or cfuser_roles contain any of
# these comma-separated, case-insensitive keywords
bo create-org-space-users org-space-users.csv --exclude sap.ids,sap.default -y

# Only include users where cfuser_name, cfuser_origin, or cfuser_roles contain
# any of these keywords
bo create-org-space-users org-space-users.csv --include sap.custom,sap.ids -y
```

Without `-y`, a TOON preview of all targeted users and scopes is shown before any changes are made.

### `delete-org-space-users`

Remove users from CF organizations and spaces from a CSV file. Two CSV formats are accepted:

**Simple 3-column format** (broadcast — the command discovers all accessible orgs and spaces):

```
cfuser_name,cfuser_origin,cfuser_roles
alice@example.com,sap.ids,organization_manager;space_developer
```

**Full 9-column format** (produced by `bo org-space-users --format csv`; enables precise per-row targeting):

```
region,org_id,org_name,space_id,space_name,cfuser_id,cfuser_name,cfuser_origin,cfuser_roles
eu20,739543ac-...,my-org,,,u1,alice@example.com,sap.ids,organization_manager;organization_user
eu20,739543ac-...,my-org,71202847-...,dev,,alice@example.com,sap.ids,space_developer;space_manager
```

**Broadcast semantics** — same as `create-org-space-users` (empty columns trigger discovery). The `cfuser_roles` column determines which levels to target: `organization_*` → org-level deletion; `space_*` → space-level deletion. **All** roles the user holds at each targeted scope are removed, not only those listed in `cfuser_roles`.

When `cfuser_id` is non-empty, the stored GUID is used directly and the CF user lookup is skipped (faster for large operations).

Space-level removals are performed first. If org-level rows are also present, a 5-second pause follows before org roles are removed (to allow CF's async role processing to settle).

```bash
# Preview roles to be removed, then confirm (y/N)
bo delete-org-space-users org-space-users.csv

# Skip confirmation prompt
bo delete-org-space-users org-space-users.csv -y

# Only process rows for specific regions (also restricts broadcast rows)
bo delete-org-space-users org-space-users.csv --regions eu20,us10

# Skip users where cfuser_name, cfuser_origin, or cfuser_roles contain any of
# these comma-separated, case-insensitive keywords
bo delete-org-space-users org-space-users.csv --exclude sap.ids,sap.default -y

# Only include users where cfuser_name, cfuser_origin, or cfuser_roles contain
# any of these keywords
bo delete-org-space-users org-space-users.csv --include sap.custom,sap.ids -y
```

Without `-y`, a TOON preview of all targeted users and scopes is shown before any changes are made.

### `users`

List users from the XSUAA (Authorization and Trust Management) `apiaccess` service across all accessible CF organizations.

For each organization the command searches all spaces for any `xsuaa` service instance with the `apiaccess` plan and uses the first available service key to obtain an access token. If no instance or key is found, a prompt prints CF CLI instructions to create them manually; press Enter to retry, type 's' to skip the org, or Ctrl-C to abort. Use `--no-prompt` to skip silently instead.

Only the access token is cached in `~/.bo/credentials.json` — service key credentials (clientId, clientSecret) are fetched on demand and never stored locally.

The `--format uar.csv` option produces a User Access Review export: one row per role collection membership, so a user assigned to N role collections produces N rows with the other fields duplicated across them. Role collections with no members still get one row, with `N/A` in Role Collection Members and Origin. Rows are sorted by Role Collection name. This format fetches each org's full role collection inventory (for descriptions) in addition to its users, and ignores `--fields`/`--sort-by` since its columns are fixed.

`csv` is always a flat list, one row per user, with columns: `region,org_id,org_name,user_id,user_externalId,user_origin,user_name,email,lastLogonTime,groups`. `json`/`toon` normally nest `regions`/`orgs`/`users` instead, but switch to that same flat `{"rows": [...]}` view whenever `--fields` or `--sort-by` is given.

Use `--fields <column,...>` (case-insensitive, comma-separated, any of the columns above) to limit output to just those columns, in the order given. Omit it to get every column.

Use `--sort-by <column,...>` to sort rows by one or more of those same columns, in priority order, each optionally suffixed with `:desc` for descending (`:asc` is the default). Omit it to keep users in their natural (API) order.

If neither `--org` nor `--orgs` is given, the default org scope selected via
[`bo orgs`](#orgs) is used; if no default scope has been set either, run `bo orgs`
first or pass `--org`/`--orgs` directly.

```bash
# List XSUAA users across all orgs in the default scope from `bo orgs`
bo users

# JSON output
bo users --format json

# CSV output
bo users --format csv

# User Access Review CSV: one row per role collection membership
# (columns: Role Collection,Description,Role Collection Members,Origin,Subaccount ID)
bo users --format uar.csv

# Skip interactive prompts for orgs with no service instance or key
bo users --no-prompt

# Scope to specific regions
bo users --regions us10,us20,eu10

# Fetch users from a single org by GUID
bo users --org <org-guid>

# Include only specific orgs (CSV: region,org_id,org_name)
bo users --orgs target-orgs.csv

# Exclude orgs such as production environments (CSV: region,org_id,org_name)
bo users --excludeOrgs prod-orgs.csv

# Only include users where any user field contains any of these
# comma-separated, case-insensitive keywords
bo users --include sap.ids,sap.custom

# Exclude users where any user field contains any of these keywords
bo users --exclude sap.default,uaa

# Limit output to just these columns, in this order, for any --format
bo users --fields user_id,user_name,email,user_origin

# Sort by one or more columns, in priority order (":desc" for descending)
bo users --sort-by user_name

# Combine filtering and field selection
bo users --include "sap.ids" --fields user_name,email --regions us10,us20

# Write output to a file instead of stdout; --format is auto-detected from
# the extension (.json, .csv, .toon — uar.csv is never auto-detected, pass
# --format uar.csv explicitly) when not explicitly given
bo users --output users.csv
```

Default TOON output:
```
regions:
  - region: us10
    orgs:
      - org_id: <org-guid>
        org_name: my-org
        users:
          - user_id: <user-id>
            user_externalId: user@example.com
            user_origin: sap.ids
            user_name: user@example.com
            email: user@example.com
            lastLogonTime: 2026-01-15T08:30:00Z
            groups: <group-values>
```

CSV columns: `region,org_id,org_name,user_id,user_externalId,user_origin,user_name,email,lastLogonTime,groups`

### `create-users`

Create users in the XSUAA (Authorization and Trust Management) `apiaccess` service and assign them to role collections.

```
bo create-users <users.csv> [-y]
```

The CSV must contain at least the columns `region`, `org_id`, `user_origin`, `user_name`, `email`, and `groups`; extra columns are ignored. The `groups` column is semicolon-separated role collection names. The output of `bo users --format csv` can be passed directly:

```bash
bo users --org {orgId} --include sap.default --format csv > default-users.csv
sed -i 's/sap.default/sap.custom/g' default-users.csv
bo create-users default-users.csv
```

Minimum CSV format:
```
region,org_id,user_origin,user_name,email,groups
eu20,<org-guid>,sap.custom,alice@example.com,alice@example.com,Role A;Role B
```

For each org, XSUAA tokens are resolved via the `xsuaa`/`apiaccess` service key. Users are created via the SCIM API; if a user already exists (HTTP 409), creation is skipped and role collection assignment still proceeds.

```bash
# Preview users to be created, then confirm (y/N)
bo create-users users.csv

# Skip confirmation prompt
bo create-users users.csv -y

# Skip users where user_name, email, or groups contain any of these
# comma-separated, case-insensitive keywords
bo create-users users.csv --exclude sap.ids,sap.default -y

# Only include users where user_name, email, or groups contain any of these keywords
bo create-users users.csv --include sap.custom,sap.ids -y
```

Preview output format (TOON):
```
Users to be created:
regions:
  - region: eu20
    orgs:
      - org_id: <org-guid>
        org_name: my-org
        users:
          - user_origin: sap.custom
            user_name: alice@example.com
            email: alice@example.com
            groups: Role A;Role B
```

Execution output:
```
Creating users...
  + [eu20] my-org / alice@example.com
    + role collection: Role A
    + role collection: Role B
  ~ [eu20] my-org / bob@example.com (already exists)
    + role collection: Role A
```

### `delete-users`

Delete users from the XSUAA (Authorization and Trust Management) `apiaccess` service.

```
bo delete-users <users.csv> [-y]
```

The CSV must contain at least the columns `region`, `org_id`, and `user_id`; extra columns are ignored. This makes the output of `bo users --format csv` directly usable as input:

```bash
bo users --format csv > users.csv
bo delete-users users.csv
```

Minimum CSV format:
```
region,org_id,user_id
eu20,<org-guid>,<xsuaa-user-id>
```

Users are deleted by XSUAA user GUID scoped to the given org. CF API URLs and org filters are derived from the CSV — only orgs referenced in the CSV have their XSUAA tokens resolved. If no `xsuaa`/`apiaccess` service instance or key is found for an org, a prompt prints CF CLI instructions to create them manually.

Only the access token is cached in `~/.bo/credentials.json` — service key credentials are never stored locally.

```bash
# Preview users to be deleted, then confirm (y/N)
bo delete-users users.csv

# Skip confirmation prompt
bo delete-users users.csv -y

# Skip users where user_id, user_name, email, or groups contain any of these
# comma-separated, case-insensitive keywords
bo delete-users users.csv --exclude alice@example.com,bob@example.com -y

# Only include users where user_id, user_name, email, or groups contain any of these keywords
bo delete-users users.csv --include sap.custom,sap.ids -y
```

Preview output format (TOON):
```
Users to be deleted:
regions:
  - region: us10
    orgs:
      - org_id: <org-guid>
        org_name: my-org
        users:
          - user_id: <xsuaa-user-id>
```

Without `-y`, the preview is shown and `Proceed with user deletion? [y/N]` is prompted before any changes are made.

### `roles`

Export roles, including their attribute lists, from the XSUAA Authorization API across all accessible CF organizations.

```
bo roles [role_name_pattern] [flags]
```

`<role_name_pattern>` is optional — a comma-separated, `!`-negatable glob/substring pattern list (same syntax as `delete-service-keys`); omitted or `*` includes every role, otherwise only roles matching the pattern are included in the output.

For each organization the command searches all spaces for any `xsuaa` service instance with the `apiaccess` plan and uses the first available service key to obtain an access token. If no instance or key is found, a prompt prints CF CLI instructions to create them manually; press Enter to retry, type 's' to skip the org, or Ctrl-C to abort. Use `--no-prompt` to skip silently instead.

Only the access token is cached in `~/.bo/credentials.json` — service key credentials are never stored locally.

If neither `--org` nor `--orgs` is given, the default org scope selected via
[`bo orgs`](#orgs) is used; if no default scope has been set either, run `bo orgs`
first or pass `--org`/`--orgs` directly.

```bash
# Export roles across all orgs in the default scope from `bo orgs`
bo roles

# Only export roles whose name matches this pattern
bo roles "Custom_*"

# Fetch roles from a single org by name or GUID
bo roles --org <org-name-or-guid>

# Include only specific orgs (CSV: region,org_id,org_name)
bo roles --orgs target-orgs.csv

# JSON output
bo roles --format json

# Write output to a file, ready to feed into create-roles/update-roles/delete-roles
# (--format json is implied here by the .json extension — see below)
bo roles --output roles.json

# csv is always a flat list, one row per role
bo roles --format csv

# Limit output to just these columns, in this order, for any --format
# (switches json/toon to the flat {rows:[...]} view too — not suitable for
# feeding back into create-roles/update-roles/delete-roles)
bo roles --fields role_name,appName,description

# Sort by one or more columns, in priority order (":desc" for descending)
bo roles --sort-by appName,role_name

# Only include roles where roleTemplateAppId, roleTemplateName, role_name,
# appName, or description contain any of these comma-separated keywords
bo roles --include "Custom_Role"
bo roles --exclude sap.default
```

`--format` defaults to `toon`, but is auto-detected from `--output`/`-o`'s extension when `--format` isn't explicitly given: `.json` selects `json`, `.csv` selects `csv`, `.toon` selects `toon` — pass `--format` explicitly to override.

`csv` columns: `region,org_id,org_name,roleTemplateAppId,roleTemplateName,role_name,appName,description,isReadOnly,attributeList` (the role's attribute list, JSON-encoded, empty when it has none). `json`/`toon` normally nest `regions`/`orgs`/`roles` instead (the shape the other `bo *-roles` commands read back in) — use `--fields <column,...>` (case-insensitive, comma-separated, any of those columns, in the order given) or `--sort-by <column,...>` (each optionally suffixed with `:desc`) to switch them to that same flat `{"rows": [...]}` view instead; omit both to keep the default nested order (sorted by `roleTemplateAppId` then `roleTemplateName`).

Use `--include`/`--exclude` to narrow results further: each accepts a comma-separated list of keywords, and a role matches if `roleTemplateAppId`, `roleTemplateName`, `role_name`, `appName`, or `description` contains any of them (case-insensitive).

Output format (TOON):
```
regions:
  - region: us10
    orgs:
      - org_id: <org-guid>
        org_name: my-org
        roles:
          - roleTemplateAppId: custom!t1
            roleTemplateName: Custom_Role_Template
            role_name: Custom Cost Center Viewer
            appName: custom
            description: Restricted to specific cost centers
            isReadOnly: false
            attributeList:
              - attributeName: costcenter
                attributeValues: ["1000", "2000"]
```

### `create-roles`

Create roles in the XSUAA (Authorization and Trust Management) `apiaccess` service.

```
bo create-roles [role_name_pattern] --roles <roles.json> [-y]
```

`<roles.json>` (or `.toon`) is a JSON or TOON document in the same shape `bo roles` writes — `regions -> orgs -> roles`, each role carrying `roleTemplateAppId`, `roleTemplateName`, `role_name`, `description`, and an optional `attributeList`. It can be produced by `bo roles --format json`/`bo roles --format toon`, or hand-authored. Only the orgs referenced in the file have their XSUAA tokens resolved.

`<role_name_pattern>` is optional — a comma-separated, `!`-negatable glob/substring pattern list (same syntax as `delete-service-keys`); omitted or `*` includes every role in the file, otherwise only roles matching the pattern are created.

The orgs actually targeted depend on whether a default org scope is currently selected via [`bo orgs`](#orgs): if one is, every role in the file is created within those org(s) instead of the file's own — discarding the file's own org assignment entirely, so the file can double as a role template to apply against any subaccount just by changing your `bo orgs` selection. If no default org scope is selected, each role's own org (exactly as specified in the file) is used. Either way, each role's `roleTemplateAppId` is automatically re-resolved against the target org's own role templates (matching by app name, ignoring the subaccount-specific suffix after `!`, and `roleTemplateName`), since the exported `appId`'s suffix only applies to the subaccount it came from. Without `-y`, the confirmation preview names the `bo orgs` org(s) being targeted and notes that pressing Ctrl-C, then running `bo orgs` to pick different org(s) (or `bo orgs` then 'c' to clear the selection, so the file's own orgs are used instead), is how to redirect it.

If a role with the same identity already exists (HTTP 409), creation is skipped for it.

```bash
# Export, edit, then create
bo roles --org <org-guid> -o roles.json
# ... edit roles.json to add/adjust entries ...
bo create-roles --roles roles.json

# Skip confirmation prompt
bo create-roles --roles roles.json -y

# Only create roles in the file whose name matches this pattern
bo create-roles "Custom_*" --roles roles.json -y

# Replicate a role exported from one subaccount into whichever subaccount
# is currently selected via `bo orgs` — no need to edit roles.json's org
# fields; -y retargets automatically and re-resolves roleTemplateAppId
bo orgs  # select the destination subaccount
bo create-roles --roles roles.json -y
```

Without `-y`, a TOON preview of all roles to be created is shown and `Proceed with role creation? [y/N]` is prompted before any changes are made.

### `update-roles`

Update roles' description and `attributeList` in the XSUAA `apiaccess` service.

```
bo update-roles [role_name_pattern] --roles <roles.json> [-y]
```

Same file shape and optional `<role_name_pattern>` as `create-roles` (omitted or `*` updates every role in the file; otherwise only matching roles), including the same [`bo orgs`](#orgs) org-targeting behavior described there. Each role is matched against the server by `roleTemplateAppId` + `roleTemplateName` + `role_name`. If a referenced role doesn't exist (HTTP 404), it is skipped with a warning — run `bo create-roles` first.

```bash
bo roles --org <org-guid> -o roles.json
# ... edit roles.json (e.g. change an attributeList) ...
bo update-roles --roles roles.json -y

# Only update roles in the file whose name matches this pattern
bo update-roles "Custom_*" --roles roles.json -y
```

### `delete-roles`

Delete roles from the XSUAA `apiaccess` service, either by name pattern across discovered orgs, or from an exported roles file.

```
bo delete-roles <role_name_pattern> [flags]
bo delete-roles [role_name_pattern] --roles <roles.json> [-y]
```

Without `--roles`, `<role_name_pattern>` is required and roles are discovered the same way as `bo roles` (across `--org`/`--orgs`/`--excludeOrgs` or the `bo orgs` default scope) — same glob/substring/`!`-negation pattern syntax as `delete-service-keys`. With `--roles <file>` (same shape as `create-roles`), roles are matched by name from the (filtered) file — `--org`/`--orgs`/`--excludeOrgs`/`--regions` are ignored — and `<role_name_pattern>` becomes optional (default `*`), still narrowing the file's roles by name. The orgs actually targeted depend on whether a default org scope is currently selected via [`bo orgs`](#orgs): if one is, every role in the file is deleted from those org(s) instead of the file's own — discarding the file's own org assignment entirely. If no default org scope is selected, each role's own org (exactly as specified in the file) is used. Either way, each role's `roleTemplateAppId` is automatically re-resolved against the target org's own role templates (matching by app name, ignoring the subaccount-specific suffix after `!`, and `roleTemplateName`).

⚠️ This is destructive and cannot be undone.

```bash
# Discover and delete by pattern
bo delete-roles "Custom_*" -y

# Delete exactly the roles listed in an exported file
bo roles --org <org-guid> -o roles.json
bo delete-roles --roles roles.json -y

# Delete only a subset of the file's roles
bo delete-roles "Custom Role A" --roles roles.json -y
```

Without `-y`, a TOON preview of all roles to be deleted is shown and `This cannot be undone. Proceed? [y/N]` is prompted before any changes are made.

### `role-collections`

List XSUAA role collections (with their role references) across all accessible CF organizations. To export roles themselves (not role collections), use [`roles`](#roles) instead.

```
bo role-collections [role_collection_name_pattern] [flags]
```

`<role_collection_name_pattern>` is optional — a comma-separated, `!`-negatable glob/substring pattern list (same syntax as `delete-service-keys`); omitted or `*` includes every role collection, otherwise only role collections matching the pattern are included in the output.

For each organization the command searches all spaces for any `xsuaa` service instance with the `apiaccess` plan and uses the first available service key to obtain an access token. If no instance or key is found, a prompt prints CF CLI instructions to create them manually; press Enter to retry, type 's' to skip the org, or Ctrl-C to abort. Use `--no-prompt` to skip silently instead.

Only the access token is cached in `~/.bo/credentials.json` — service key credentials are never stored locally.

If neither `--org` nor `--orgs` is given, the default org scope selected via
[`bo orgs`](#orgs) is used; if no default scope has been set either, run `bo orgs`
first or pass `--org`/`--orgs` directly.

```bash
# List role collections across all orgs in the default scope from `bo orgs`
bo role-collections

# Only list role collections whose name matches this pattern
bo role-collections "Custom_*"

# Skip interactive prompts for orgs with no service instance or key
bo role-collections --no-prompt

# Scope to specific regions
bo role-collections --regions us10,us20,eu10

# Fetch role collections from a single org by name or GUID
bo role-collections --org <org-name-or-guid>

# Include only specific orgs (CSV: region,org_id,org_name)
bo role-collections --orgs target-orgs.csv

# Exclude orgs such as production environments (CSV: region,org_id,org_name)
bo role-collections --excludeOrgs prod-orgs.csv

# JSON output
bo role-collections --format json

# Write output to a file instead of stdout (--format json is implied by the .json extension)
bo role-collections --output role-collections.json

# csv is always a flat list, one row per role reference
bo role-collections --format csv

# Limit output to just these columns, in this order, for any --format
# (switches json/toon to the flat {rows:[...]} view too)
bo role-collections --fields rolecollection_name,role_name

# Sort by one or more columns, in priority order (":desc" for descending)
bo role-collections --sort-by rolecollection_name,role_name

# Only include rows where rolecollection_name, rolecollection_description,
# role_template_app_id, role_template_name, role_name, or role_description
# contain any of these comma-separated keywords
bo role-collections --include "BTP Admin"
bo role-collections --exclude temp
```

`--format` defaults to `toon`, but is auto-detected from `--output`/`-o`'s extension when `--format` isn't explicitly given: `.json` selects `json`, `.csv` selects `csv`, `.toon` selects `toon` — pass `--format` explicitly to override.

`csv` columns: `region,org_id,org_name,rolecollection_name,rolecollection_description,rolecollection_isReadOnly,role_template_app_id,role_template_name,role_name,role_description` (a role collection with no role references still gets one row, with the `role_*` columns empty). `json`/`toon` normally nest `regions`/`orgs`/`roleCollections`/`roleReferences` instead — use `--fields <column,...>` (case-insensitive, comma-separated, any of those columns, in the order given) or `--sort-by <column,...>` (each optionally suffixed with `:desc`) to switch them to that same flat `{"rows": [...]}` view instead; omit both to keep the default nested order (role collections sorted by name).

Use `--include`/`--exclude` to narrow results further: each accepts a comma-separated list of keywords, and a row (one role reference, or the role collection itself if it has none) matches if `rolecollection_name`, `rolecollection_description`, `role_template_app_id`, `role_template_name`, `role_name`, or `role_description` contains any of them (case-insensitive). A role collection is dropped entirely once it has no matching row left.

Output format (TOON):
```
regions:
  - region: us10
    orgs:
      - org_id: <org-guid>
        org_name: my-org
        roleCollections:
          - rolecollection_name: Subaccount Administrator
            description: Administrative access to the subaccount
            isReadOnly: true
            roleReferences:
              - roleTemplateAppId: xsuaa!t1
                roleTemplateName: xsuaa_admin
                role_name: User and Role Administrator
                description: Manage authorizations, trusted identity providers, and users.
```

### `create-role-collections`

Create role collections (with their role references) in the XSUAA `apiaccess` service.

```
bo create-role-collections [role_collection_name_pattern] --role-collections <role-collections.json> [--missing-roles-option i|ignore|s|skip] [-y]
```

`<role-collections.json>` (or `.toon`) is a JSON or TOON document in the same shape `bo role-collections` writes — `regions -> orgs -> roleCollections` (its `roles` field, if present, is ignored). It can be produced by `bo role-collections --format json`/`--format toon`, or hand-authored. Only the orgs referenced in the file have their XSUAA tokens resolved.

`<role_collection_name_pattern>` is optional — a comma-separated, `!`-negatable glob/substring pattern list (same syntax as `delete-service-keys`); omitted or `*` includes every role collection in the file, otherwise only matching ones are created.

The orgs actually targeted depend on whether a default org scope is currently selected via [`bo orgs`](#orgs): if one is, every role collection in the file is created within those org(s) instead of the file's own — discarding the file's own org assignment entirely, so the file can double as a template to apply against any subaccount just by changing your `bo orgs` selection. If no default org scope is selected, each role collection's own org (exactly as specified in the file) is used. Either way, each role reference's `roleTemplateAppId` is automatically re-resolved against an existing role in the target org (matching by app name, ignoring the subaccount-specific suffix after `!`, `roleTemplateName`, and `role_name`) — since a role collection can only reference a role that already exists there (create it first with `bo create-roles` if needed).

If a role collection with the same name already exists (HTTP 409), creation is skipped for it.

If a role collection's role reference can't be matched to an existing role in the target org, `--missing-roles-option` controls what happens to it: `i`/`ignore` (the default) drops the unresolved reference and still creates the role collection with its other, resolved roles; `s`/`skip` skips creating that role collection entirely instead.

```bash
bo role-collections --org <org-guid> -o role-collections.json
# ... edit role-collections.json ...
bo create-role-collections --role-collections role-collections.json -y

# Only create role collections in the file whose name matches this pattern
bo create-role-collections "Custom_*" --role-collections role-collections.json -y

# Skip creating a role collection outright if any of its role references is missing in the target org
bo create-role-collections --role-collections role-collections.json --missing-roles-option skip -y
```

Without `-y`, a TOON preview of all role collections to be created is shown and confirmation is required before any changes are made.

### `update-role-collections`

Update role collections in the XSUAA `apiaccess` service.

```
bo update-role-collections [role_collection_name_pattern] --role-collections <role-collections.json> [-y]
```

Same file shape and optional `<role_collection_name_pattern>` as `create-role-collections` (omitted or `*` updates every role collection in the file; otherwise only matching ones), including the same [`bo orgs`](#orgs) org-targeting behavior described there. Each role collection is matched by name, and the update **fully replaces** its description and `roleReferences` with what the file specifies — a role reference present on the server but absent from the file is removed. If a referenced role collection doesn't exist (HTTP 404), it is skipped with a warning — run `bo create-role-collections` first.

```bash
bo role-collections --org <org-guid> -o role-collections.json
# ... edit role-collections.json (e.g. add/remove a roleReferences entry) ...
bo update-role-collections --role-collections role-collections.json -y

# Only update role collections in the file whose name matches this pattern
bo update-role-collections "Custom_*" --role-collections role-collections.json -y
```

### `delete-role-collections`

Delete role collections from the XSUAA `apiaccess` service, either by name pattern across discovered orgs, or from an exported role-collections file.

```
bo delete-role-collections <role_collection_name_pattern> [flags]
bo delete-role-collections [role_collection_name_pattern] --role-collections <role-collections.json> [-y]
```

Without `--role-collections`, `<role_collection_name_pattern>` is required and role collections are discovered the same way as `bo role-collections` (across `--org`/`--orgs`/`--excludeOrgs` or the `bo orgs` default scope). With `--role-collections <file>` (same shape as `create-role-collections`), role collections are matched by name from the (filtered) file — `--org`/`--orgs`/`--excludeOrgs`/`--regions` are ignored — and the name pattern becomes optional (default `*`). The orgs actually targeted depend on whether a default org scope is currently selected via [`bo orgs`](#orgs): if one is, every role collection in the file is deleted from those org(s) instead of the file's own — discarding the file's own org assignment entirely. If no default org scope is selected, each role collection's own org (exactly as specified in the file) is used. Either way, each role reference's `roleTemplateAppId` is automatically re-resolved against an existing role in the target org (matching by app name, ignoring the subaccount-specific suffix after `!`, `roleTemplateName`, and `role_name`).

⚠️ This is destructive and cannot be undone.

```bash
# Discover and delete by pattern
bo delete-role-collections "Temp_*" -y

# Delete exactly the role collections listed in an exported file
bo role-collections --org <org-guid> -o role-collections.json
bo delete-role-collections --role-collections role-collections.json -y
```

Without `-y`, a TOON preview of all role collections to be deleted is shown and confirmation is required before any changes are made.

### `describe-subaccount`

Describe a single BTP subaccount in detail: CIS account metadata, subaccount-level destinations (passwords redacted), and XSUAA role collections.

The `--org` value is matched by exact GUID or case-insensitive substring on the org name. The CIS `central-viewer` service key is auto-discovered once from any accessible org/space and cached; subsequent runs reuse the cached credentials.

By default the CF org GUID is used as the BTP subaccount ID in the CIS API call. Use `--subaccount` to specify a different subaccount GUID when the CF org GUID and BTP subaccount GUID differ — this only works with a single target org.

If `--org` is not given, the default org scope selected via [`bo orgs`](#orgs) is
used; if no default scope has been set either, run `bo orgs` first or pass
`--org`/`--orgs` directly. With more than one target org, `--format json`/`toon`
returns a list of per-org results instead of a single object.

**Prerequisites:**
- A `cis` service instance with plan `central-viewer` and at least one service key must exist in any accessible org/space. If not found, the command prints instructions and exits.
- An `xsuaa` service instance with the `apiaccess` plan and at least one service key must exist in any space of the target org (same requirement as `users` and `role-collections`). If not found, a prompt prints CF CLI instructions; use `--no-prompt` to skip silently.

```bash
# Describe a subaccount by org name (TOON output)
bo describe-subaccount --org my-org-name

# Describe a subaccount by org GUID
bo describe-subaccount --org <org-guid>

# Override the BTP subaccount GUID used in the CIS API call
bo describe-subaccount --org my-org-name --subaccount <btp-subaccount-guid>

# JSON output
bo describe-subaccount --org my-org-name --format json

# Skip interactive prompts if no XSUAA service instance or key is found
bo describe-subaccount --org my-org-name --no-prompt

# Scope region search
bo describe-subaccount --org my-org-name --regions us10,us20,eu10

# Describe every org in the default scope selected via `bo orgs`
bo describe-subaccount

# Write output to a file instead of stdout; --format is auto-detected from
# the .json extension here, so --format json could be omitted
bo describe-subaccount --org my-org-name --output subaccount.json --format json
```

Output format (TOON):
```
subaccount:
  guid: <subaccount-guid>
  displayName: My Org
  globalAccountGUID: <global-account-guid>
  subdomain: my-org-subdomain
  region: eu10
  state: OK
  betaEnabled: false
  usedForProduction: NOT_USED_FOR_PRODUCTION
  createdDate: 2024-03-01T10:00:00Z
  modifiedDate: 2026-05-01T08:00:00Z
spaces:
  - space_id: <space-guid>
    space_name: dev
    services:
      - id: <instance-guid>
        name: my-xsuaa
        service: xsuaa
        plan: apiaccess
        state: succeeded
      - id: <instance-guid>
        name: my-destination
        service: destination
        plan: lite
        state: succeeded
destinations:
  - name: my-destination
    properties:
      - key: Authentication
        value: NoAuthentication
      - key: ProxyType
        value: Internet
      - key: Type
        value: HTTP
      - key: URL
        value: https://target.example.com
rolecollections:
  - rolecollection_name: Subaccount Administrator
    description: Administrative access to the subaccount
    isReadOnly: true
    roleReferences:
      - roleTemplateAppId: xsuaa!t1
        roleTemplateName: xsuaa_admin
        role_name: User and Role Administrator
```

### `space-destinations`

List all instance-level destinations across every destination service instance found in a given CF space — or, with `--space` omitted, across **every accessible space**.

The first available service key of each destination service instance is used to obtain an access token. Service key credentials (clientId, clientSecret) are fetched on demand from CF and never stored locally — only the access token (plus tokenURL and URI) is cached in `~/.bo/credentials.json` and reused on subsequent calls (refreshed automatically when within 60 seconds of expiry). A destination service instance found with no service key is governed by `--no-key-option` (see below).

```bash
# List destinations for one space — default output: every property (TOON)
bo space-destinations --space <space-guid>

# Omit --space to scan every accessible space across every org instead
bo space-destinations

# JSON output
bo space-destinations --space <space-guid> --format json

# CSV output
bo space-destinations --space <space-guid> --format csv

# Only include destinations where any property contains any of these
# comma-separated keywords (substring, case-insensitive)
bo space-destinations --space <space-guid> --include MDG

# --include/--exclude accept a glob pattern per keyword (* matches any
# sequence of characters) instead of a plain substring
bo space-destinations --space <space-guid> --include "API*PP"

# Exclude destinations where any property contains any of these keywords
bo space-destinations --space <space-guid> --exclude sandbox,test

# Scope region search
bo space-destinations --space <space-guid> --regions us10,us20,eu10

# Write output to a file instead of stdout; --format is auto-detected from
# the extension (.json, .csv, .toon) when not explicitly given
bo space-destinations -o all-space-destinations.csv

# Limit output to just these columns, in this order, for any --format
bo space-destinations --fields space_name,Name,URL

# Sort by one or more columns, in priority order (":desc" for descending)
bo space-destinations --sort-by space_name,Name

# Apply one choice to every destination service instance found with no
# service key, instead of being asked interactively each time (default)
bo space-destinations --no-key-option skip       # warn and move on
bo space-destinations --no-key-option create     # auto-create 'bo-dest-key', keep it
bo space-destinations --no-key-option transient  # auto-create 'bo-dest-key', use it, delete it
bo space-destinations --no-key-option abort      # stop the command on the first one

# Skip the interactive prompt above without passing --no-key-option —
# defaults straight to skip instead
bo space-destinations -y
```

Every destination property is included exactly as the destination service API responds — nothing is redacted, including sensitive fields such as `Password`, `ClientSecret`, and `ProxyPassword`. **This is sensitive output** — prefer `--output` to a file over printing to a shared terminal, and remember it still gets written in full to `~/.bo/log/bo_YYYY-MM-DD.log` like every other command's output.

Default TOON output — `org_id`/`org_name` identify the space's org, and each destination carries its own `destination_service_id`/`destination_service_name` since destinations are flattened directly under their space rather than grouped by instance:
```
org_id: <org-guid>
org_name: my-org
spaces:
  - space_id: <space-guid>
    space_name: dev
    destinations:
      - Name: API_S4_HTTP_PP
        URL: http://qr1:443
        sap-client: "100"
        Authentication: NoAuthentication
        Type: HTTP
        destination_service_id: <instance-guid>
        destination_service_name: my-dest-service
```

With `--space` omitted and more than one org turns up a result, `--format json` returns a plain JSON array of these per-org objects instead of a single one, and `--format toon` wraps them as `{orgs: [...]}` — same convention as [`subaccount-destinations`](#subaccount-destinations). Orgs/spaces with no matching destinations are left out of this all-spaces result entirely; with `--space` given, that one target space is always included in the result, even when it has no destinations.

`--format csv` gives a flat CSV, one row per destination: `org_id`, `org_name`, `space_id`, and `space_name` lead, followed by every property key that appears anywhere in the result set (sorted alphabetically, already including `destination_service_id`/`destination_service_name`), so the column set reflects whatever destinations were actually returned.

Use `--fields <column,...>` (comma-separated, in the order given — `org_id`, `org_name`, `space_id`, `space_name`, or any destination property name exactly as the API casing has it, e.g. `Name` not `name`) to limit output to just those columns instead — switches `json`/`toon` to that same flat `{"rows": [...]}` view too (map keys in that JSON/TOON view marshal in their own alphabetical order regardless of `--fields`' order; only CSV's column order follows it exactly).

Use `--sort-by <column,...>` to sort rows by one or more of those same columns (any name accepted, matched the same way), each optionally suffixed with `:desc` for descending (`:asc` is the default) — also switches `json`/`toon` to the flat view. Omit it to keep the default order: sorted by `Name` within each space.

`--no-key-option <s/skip|c/create|t/transient|a/abort>` governs what happens to a destination service instance found with no service key: `skip` warns and moves on; `create` automatically creates a `bo-dest-key` service key on the instance and keeps it; `transient` does the same but deletes that key again once it's no longer needed for this run; `abort` stops the whole command the first time it happens. **Omitting this flag asks interactively instead of defaulting to a fixed choice:** each time such an instance is found, you're prompted `s/skip, c/create, t/transient, or a/abort?` — a blank answer (just Enter) means `skip`. Pass `-y` to skip this prompt and go straight to `skip` instead — `-y` has no effect when `--no-key-option` is explicitly given.

⚠️ **Omitting `--space` scans every accessible space across every org** — on a large foundation this can be slow, and will interactively prompt (once per instance, see above, unless `--no-key-option`/`-y` is given) for every destination service instance with no service key, unless you narrow scope with `--regions` or target a specific space with `--space`.

### `create-space-destinations`

Create instance-level destinations in every destination service instance within a given CF space.

Reads a JSON array of destination objects from `--destinations` and POSTs them (`POST /v1/instanceDestinations`) to each destination service instance in the space. Credential handling (fetch key on demand, cache only the token) and the no-key interactive prompt work the same way as `space-destinations`.

```bash
bo create-space-destinations --space <space-guid> --destinations ./destinations.json

# Scope region search
bo create-space-destinations --space <space-guid> --destinations ./destinations.json --regions us10,us20,eu10
```

The JSON file format (`--destinations`):
```json
[
  {
    "Name": "API_S4_HTTP_PP",
    "Type": "HTTP",
    "URL": "http://qr1:443",
    "Authentication": "PrincipalPropagation",
    "ProxyType": "OnPremise",
    "sap-client": "100"
  }
]
```

### `update-space-destinations`

Update (overwrite) instance-level destinations in every destination service instance within a given CF space.

Reads a JSON array from `--destinations` and PUTs them (`PUT /v1/instanceDestinations`) to each destination service instance. Existing destinations with matching names are overwritten; others are left unchanged.

```bash
bo update-space-destinations --space <space-guid> --destinations ./destinations.json

# Scope region search
bo update-space-destinations --space <space-guid> --destinations ./destinations.json --regions us10,us20,eu10
```

The `--destinations` JSON format is the same as `create-space-destinations`.

### `delete-space-destinations`

Delete named instance-level destinations from every destination service instance within a given CF space.

Reads the `Name` field from each entry in the `--destinations` JSON array and issues a `DELETE /v1/instanceDestinations/{name}` for each name against every destination service instance in the space. Non-existent destinations are silently ignored (idempotent).

```bash
bo delete-space-destinations --space <space-guid> --destinations ./destinations.json

# Scope region search
bo delete-space-destinations --space <space-guid> --destinations ./destinations.json --regions us10,us20,eu10
```

Only the `Name` field is read from the JSON file; all other properties are ignored.

### `destinations`

List both subaccount-level and instance-level destinations for the target org(s) in one combined result — the view [`subaccount-destinations`](#subaccount-destinations) and [`space-destinations`](#space-destinations) each give separately.

For each target org: subaccount-level destinations are fetched via any destination service instance found in the org, and instance-level destinations are fetched from every destination service instance in every space of the org (or just the spaces named by `--spaces`). Every destination property is included exactly as the destination service API responds — nothing is redacted, including sensitive fields such as `Password`, `ClientSecret`, and `ProxyPassword`. **This is sensitive output** — prefer `--output` to a file over printing to a shared terminal, and remember it still gets written in full to `~/.bo/log/bo_YYYY-MM-DD.log` like every other command's output.

If neither `--org` nor `--orgs` is given, the default org scope selected via [`bo orgs`](#orgs) is used.

```bash
# Combined destinations for the default org scope — TOON output
bo destinations

# A specific org, JSON or CSV output
bo destinations --org <org-guid-or-name> --format json
bo destinations --org <org-guid-or-name> --format csv

# Narrow instance-level destinations to specific spaces (doesn't affect
# subaccount-level destinations, which aren't tied to any space)
bo destinations --org <org-guid-or-name> --spaces dev,qa

# Only include destinations where any property contains any of these
# comma-separated keywords (substring, or glob if a keyword has * ? [)
bo destinations --org <org-guid-or-name> --include MDG
bo destinations --org <org-guid-or-name> --exclude sandbox,test

# Limit output to just these columns, in this order, for any --format
bo destinations --org <org-guid-or-name> --fields space_name,instance_name,Name,URL

# Sort by one or more columns, in priority order (":desc" for descending)
bo destinations --org <org-guid-or-name> --sort-by space_name,Name

# Write output to a file instead of stdout; --format is auto-detected from
# -o's extension (.json, .csv, .toon) when not explicitly given
bo destinations --org <org-guid-or-name> --output dests.csv

# Apply one choice to every destination service instance found with no
# service key, instead of being asked interactively each time (default)
bo destinations --org <org-guid-or-name> --no-key-option skip       # warn and move on
bo destinations --org <org-guid-or-name> --no-key-option create     # auto-create 'bo-dest-key', keep it
bo destinations --org <org-guid-or-name> --no-key-option transient  # auto-create 'bo-dest-key', use it, delete it
bo destinations --org <org-guid-or-name> --no-key-option abort      # stop the command on the first one

# Skip the interactive prompt above without passing --no-key-option —
# defaults straight to skip instead
bo destinations --org <org-guid-or-name> -y
```

The result is a flat list, one row per destination: `org_id`, `org_name`, `space_id`, `space_name`, `instance_id`, and `instance_name` lead (`space_id`/`space_name`/`instance_id`/`instance_name` are empty for a subaccount-level destination, since it isn't tied to any one space or instance), followed — for `--format csv` — by every property key that appears anywhere in the result set, sorted alphabetically. `json`/`toon` output the same flat `{"rows": [...]}` list, each row an object carrying only its own properties plus the leading columns.

CSV example (one subaccount-level row, one instance-level row):
```
org_id,org_name,space_id,space_name,instance_id,instance_name,Name,URL,...
<org-guid>,my-org,,,,,API_S4_HTTP_PP,http://qr1:443,...
<org-guid>,my-org,<space-guid>,dev,<instance-guid>,my-dest-service,API_MDG_HTTP_PP,http://qrg:443,...
```

Use `--fields <column,...>` (comma-separated, in the order given — any of the leading columns above, or any destination property name exactly as the API casing has it, e.g. `Name` not `name`) to limit output to just those columns. Omit it to get every column.

Use `--sort-by <column,...>` to sort rows by one or more of those same columns (any name accepted, matched the same way), each optionally suffixed with `:desc` for descending (`:asc` is the default). Omit it to keep the default order: sorted by `org_name`, then `space_name` (subaccount-level rows sort first, having an empty `space_name`), then `Name`.

`--no-key-option <s/skip|c/create|t/transient|a/abort>` governs what happens to a destination service instance found with no service key: `skip` warns and moves on; `create` automatically creates a `bo-dest-key` service key on the instance and keeps it; `transient` does the same but deletes that key again once it's no longer needed for this run; `abort` stops the whole command the first time it happens. **Omitting this flag asks interactively instead of defaulting to a fixed choice:** each time such an instance is found, you're prompted `s/skip, c/create, t/transient, or a/abort?` — a blank answer (just Enter) means `skip`. Pass `-y` to skip this prompt and go straight to `skip` instead — `-y` has no effect when `--no-key-option` is explicitly given. `--no-prompt` is the separate, unrelated case of an org having no destination service instance at all: with it, that fails immediately instead of prompting to create one.

### `subaccount-destinations`

List all subaccount-level destinations using any destination service instance found in the target org.

Unlike `space-destinations` (which queries instance-level destinations scoped to one CF space), `subaccount-destinations` calls `GET /destination-configuration/v1/subaccountDestinations` — destinations that are defined at the BTP subaccount/org level and available to all spaces within it. Any destination service instance found in any space of the target org is used to connect; only one instance is needed.

Service key credentials (clientId, clientSecret) are fetched from CF on demand and never stored locally — only the access token (plus tokenURL and URI) is cached in `~/.bo/credentials.json` and reused until it expires or `bo logoff` is run. If no destination service instance at all is found in the org, a prompt offers to create one and retry; use `--no-prompt` to fail immediately instead. A found instance with no service key is instead governed by `--no-key-option` (see below) — an independent setting from `--no-prompt`.

If neither `--org` nor `--orgs` is given, the default org scope selected via
[`bo orgs`](#orgs) is used; if no default scope has been set either, run `bo orgs`
first or pass `--org`/`--orgs` directly. With more than one target org,
`--format json`/`toon` returns a list of per-org results instead of a single object.

```bash
# List subaccount destinations (every property) — TOON output
bo subaccount-destinations --org <org-guid-or-name>

# Every org in the default scope selected via `bo orgs`
bo subaccount-destinations

# JSON output
bo subaccount-destinations --org <org-guid-or-name> --format json

# CSV output
bo subaccount-destinations --org <org-guid-or-name> --format csv

# Only include destinations where any property contains any of these
# comma-separated keywords (substring, case-insensitive)
bo subaccount-destinations --org <org-guid-or-name> --include MDG

# --include/--exclude accept a glob pattern per keyword
bo subaccount-destinations --org <org-guid-or-name> --include "API*PP"

# Exclude destinations where any property contains any of these keywords
bo subaccount-destinations --org <org-guid-or-name> --exclude sandbox,test

# Skip interactive prompts if no destination service instance or key is found
bo subaccount-destinations --org <org-guid-or-name> --no-prompt

# Scope region search
bo subaccount-destinations --org <org-guid-or-name> --regions us10,us20,eu10

# Include specific orgs (CSV: region,org_id,org_name)
bo subaccount-destinations --orgs target-orgs.csv

# Write output to a file instead of stdout; --format is auto-detected from
# -o's extension (.json, .csv, .toon) when not explicitly given
bo subaccount-destinations --org <org-guid-or-name> --output dests.json --format json

# Limit output to just these columns, in this order, for any --format
bo subaccount-destinations --org <org-guid-or-name> --fields Name,URL

# Sort by one or more columns, in priority order (":desc" for descending)
bo subaccount-destinations --org <org-guid-or-name> --sort-by Name:desc

# Apply one choice to every destination service instance found with no
# service key, instead of being asked interactively each time (default)
bo subaccount-destinations --org <org-guid-or-name> --no-key-option skip       # warn and move on
bo subaccount-destinations --org <org-guid-or-name> --no-key-option create     # auto-create 'bo-dest-key', keep it
bo subaccount-destinations --org <org-guid-or-name> --no-key-option transient  # auto-create 'bo-dest-key', use it, delete it
bo subaccount-destinations --org <org-guid-or-name> --no-key-option abort      # stop the command on the first one

# Skip the interactive prompt above without passing --no-key-option —
# defaults straight to skip instead
bo subaccount-destinations --org <org-guid-or-name> -y
```

Every destination property is included exactly as the destination service API responds — nothing is redacted, including sensitive fields such as `Password`, `ClientSecret`, and `ProxyPassword`. **This is sensitive output** — prefer `--output` to a file over printing to a shared terminal, and remember it still gets written in full to `~/.bo/log/bo_YYYY-MM-DD.log` like every other command's output.

Default TOON output:
```
org_id: <org-guid>
org_name: my-org
destinations:
  - Name: API_S4_HTTP_PP
    URL: http://qr1:443
    sap-client: "100"
    Authentication: NoAuthentication
    Type: HTTP
```

`--format csv` gives a flat CSV, one row per destination: `org_id` and `org_name` lead, followed by every property key that appears anywhere in the result set (sorted alphabetically), so the column set reflects whatever destinations were actually returned.

Use `--fields <column,...>` (comma-separated, in the order given — `org_id`, `org_name`, or any destination property name exactly as the API casing has it, e.g. `Name` not `name`) to limit output to just those columns instead — switches `json`/`toon` to that same flat `{"rows": [...]}` view too (map keys in that JSON/TOON view marshal in their own alphabetical order regardless of `--fields`' order; only CSV's column order follows it exactly).

Use `--sort-by <column,...>` to sort rows by one or more of those same columns (any name accepted, matched the same way), each optionally suffixed with `:desc` for descending (`:asc` is the default) — also switches `json`/`toon` to the flat view. Omit it to keep the default order: sorted by `Name` within each org.

`--no-key-option <s/skip|c/create|t/transient|a/abort>` governs what happens to a destination service instance found with no service key: `skip` warns and moves on; `create` automatically creates a `bo-dest-key` service key on the instance and keeps it; `transient` does the same but deletes that key again once it's no longer needed for this run; `abort` stops the whole command the first time it happens. **Omitting this flag asks interactively instead of defaulting to a fixed choice:** each time such an instance is found, you're prompted `s/skip, c/create, t/transient, or a/abort?` — a blank answer (just Enter) means `skip`. Pass `-y` to skip this prompt and go straight to `skip` instead — `-y` has no effect when `--no-key-option` is explicitly given, and has no effect on `--no-prompt` either (a separate setting for the unrelated "no destination service instance at all in the org" case).

### `create-subaccount-destinations`

Create subaccount-level destinations using any destination service instance found in the target org.

Reads a JSON array of destination objects from `--destinations` and POSTs them (`POST /v1/subaccountDestinations`) via a destination service instance found in any space of the target org. Credential handling (fetch key on demand, cache only the token) and the no-key interactive prompt work the same way as `subaccount-destinations`.

If neither `--org` nor `--orgs` is given, the default org scope selected via
[`bo orgs`](#orgs) is used; if no default scope has been set either, run `bo orgs`
first or pass `--org`/`--orgs` directly. **The same destinations file is applied to
every target org** — with more than one org in scope, double-check the scope
(`bo orgs` or `--org`) before running.

```bash
bo create-subaccount-destinations --org <org-guid-or-name> --destinations ./destinations.json

# Skip interactive prompts
bo create-subaccount-destinations --org <org-guid-or-name> --destinations ./destinations.json --no-prompt

# Scope region search
bo create-subaccount-destinations --org <org-guid-or-name> --destinations ./destinations.json --regions us10,us20,eu10

# Apply to specific orgs (CSV: region,org_id,org_name)
bo create-subaccount-destinations --orgs target-orgs.csv --destinations ./destinations.json
```

The JSON file format (`--destinations`):
```json
[
  {
    "Name": "API_S4_HTTP_PP",
    "Type": "HTTP",
    "URL": "http://qr1:443",
    "Authentication": "PrincipalPropagation",
    "ProxyType": "OnPremise",
    "sap-client": "100"
  }
]
```

### `update-subaccount-destinations`

Update (overwrite) subaccount-level destinations using any destination service instance found in the target org.

Reads a JSON array from `--destinations` and PUTs them (`PUT /v1/subaccountDestinations`) via a destination service instance in the org. Existing destinations with matching names are overwritten; others are left unchanged.

If neither `--org` nor `--orgs` is given, the default org scope selected via
[`bo orgs`](#orgs) is used; if no default scope has been set either, run `bo orgs`
first or pass `--org`/`--orgs` directly. **The same destinations file is applied to
every target org** — with more than one org in scope, double-check the scope
(`bo orgs` or `--org`) before running.

```bash
bo update-subaccount-destinations --org <org-guid-or-name> --destinations ./destinations.json

# Skip interactive prompts
bo update-subaccount-destinations --org <org-guid-or-name> --destinations ./destinations.json --no-prompt

# Scope region search
bo update-subaccount-destinations --org <org-guid-or-name> --destinations ./destinations.json --regions us10,us20,eu10

# Apply to specific orgs (CSV: region,org_id,org_name)
bo update-subaccount-destinations --orgs target-orgs.csv --destinations ./destinations.json
```

The `--destinations` JSON format is the same as `create-subaccount-destinations`.

### `delete-subaccount-destinations`

Delete named subaccount-level destinations using any destination service instance found in the target org.

Reads the `Name` field from each entry in the `--destinations` JSON array and issues `DELETE /v1/subaccountDestinations/{name}` for each. Non-existent destinations are silently ignored (idempotent).

If neither `--org` nor `--orgs` is given, the default org scope selected via
[`bo orgs`](#orgs) is used; if no default scope has been set either, run `bo orgs`
first or pass `--org`/`--orgs` directly. **The same destination names are deleted
from every target org** — with more than one org in scope, double-check the scope
(`bo orgs` or `--org`) before running.

```bash
bo delete-subaccount-destinations --org <org-guid-or-name> --destinations ./destinations.json

# Skip interactive prompts
bo delete-subaccount-destinations --org <org-guid-or-name> --destinations ./destinations.json --no-prompt

# Scope region search
bo delete-subaccount-destinations --org <org-guid-or-name> --destinations ./destinations.json --regions us10,us20,eu10

# Apply to specific orgs (CSV: region,org_id,org_name)
bo delete-subaccount-destinations --orgs target-orgs.csv --destinations ./destinations.json
```

Only the `Name` field is read from the JSON file; all other properties are ignored.

### `apps`

List Cloud Foundry applications across all accessible organizations and spaces.

For each region the command fetches organizations, spaces, apps, and web process metrics in parallel, then assembles the result.

If neither `--org` nor `--orgs` is given, the default org scope selected via
[`bo orgs`](#orgs) is used; if no default scope has been set either, run `bo orgs`
first or pass `--org`/`--orgs` directly.

Use `--spaces` to narrow down to specific space names: a comma-separated
list of exact (case-insensitive) space names; omit it to search every
accessible space in each target org. A given name matches every space with
that name across every org in scope — if two different orgs each have a
space called `dev`, both are included, not just the first one found.

```bash
# List all apps in the default scope from `bo orgs` (TOON output)
bo apps

# JSON output
bo apps --format json

# CSV output (flat, one row per app)
bo apps --format csv

# Scope to specific regions
bo apps --regions us10,us20,eu10

# Scope to a single org by GUID
bo apps --org <org-guid>

# Include only specific orgs (CSV: region,org_id,org_name)
bo apps --orgs target-orgs.csv

# Exclude orgs such as production environments (CSV: region,org_id,org_name)
bo apps --excludeOrgs prod-orgs.csv

# Only apps in spaces named "dev", across every org in scope
bo apps --spaces dev

# Only include apps where any listed field contains any of these
# comma-separated, case-insensitive keywords
bo apps --include myapp
bo apps --include STARTED,STOPPED

# Exclude apps where any listed field contains any of these keywords
bo apps --exclude STOPPED

# Combine flags
bo apps --regions us10,us20 --orgs my-orgs.csv --format csv --include STARTED

# Write output to a file instead of stdout (--format csv is implied by the .csv extension)
bo apps --output apps.csv

# Likewise, .json is auto-detected as --format json
bo apps --output apps.json

# Also fetch each app's own user-provided environment variables (app_env) —
# feed the result straight into `bo update-apps-env` to replay it elsewhere
bo apps --include-env --format json -o apps-env.json

# Also fetch each app's current CF metadata labels (app_labels), fetched
# directly per app rather than reused from the apps listing itself
bo apps --include-labels --format json
```

`--format` defaults to `toon`, but is auto-detected from `--output`/`-o`'s extension when `--format` isn't explicitly given: `.csv` selects `csv`, `.json` selects `json`, `.toon` selects `toon` — pass `--format` explicitly to override.

Output format (TOON):
```
regions:
  - region: us10
    orgs:
      - org_id: <org-guid>
        org_name: my-org
        spaces:
          - space_id: <space-guid>
            space_name: dev
            apps:
              - mta_id: my-mta
                app_id: <app-guid>
                app_name: my-app
                app_state: STARTED
                app_created_at: 2026-01-10T12:00:00Z
                app_updated_at: 2026-05-01T08:00:00Z
                process_instances: 2
                process_memory_in_mb: 512
                process_disk_in_mb: 1024
```

CSV columns: `region_id,org_id,org_name,space_id,space_name,app_mta_id,app_id,app_name,app_state,app_created_at,app_updated_at,process_instances,process_memory_in_mb,process_disk_in_mb,app_total_memory_mb,app_env,app_labels`

The `--include`/`--exclude` flags match case-insensitively against: `mta_id`, `app_id`, `app_name`, `app_state`, `app_created_at`, `app_updated_at`, and `process_memory_in_mb`.

`--include-env` adds an `app_env` field (object in JSON/TOON, a JSON-encoded string in the `app_env` CSV column) with each app's own user-provided environment variables — the ones `cf set-env`/`bo update-apps-env` manage, not `VCAP_SERVICES` or any other derived/system environment. It costs one extra API call per app and requires at least Space Developer access to each app's space; a per-app failure is reported as a warning on stderr rather than aborting the command, and that app is simply left without `app_env`. Secret/password/key-named variables are included in full, never masked or skipped — they're exactly what `bo update-apps-env` needs to recreate on a target app. The only variable always excluded is `DEPLOY_ATTRIBUTES`, injected by deploy tooling rather than set by a user and not meaningful to replay onto another org/space. This is sensitive output — see "Handling commands that output secrets" in the skill doc, and treat it the same as `service-credentials`' output below.

`--include-labels` adds an `app_labels` field (object in JSON/TOON, a JSON-encoded string in the `app_labels` CSV column) with each app's current CF metadata labels (`cf.App.Metadata.Labels`), fetched via one extra API call per app (`GET /v3/apps/:guid`) rather than reused from the apps listing itself — a label set moments earlier (e.g. via `cf set-label`) isn't always reflected yet in that listing on every CF platform, even though a direct per-app read already sees it. A per-app fetch failure is reported as a warning on stderr rather than aborting the command, and that app is simply left without `app_labels`. This is not sensitive output, unlike `--include-env`.

### `update-apps-env`

Create/update apps' own user-provided environment variables (the ones `cf set-env` manages) from a JSON or TOON file in the same `regions -> orgs -> spaces -> apps` shape `bo apps --include-env` writes (or hand-authored with the same shape and an `app_env` object per app).

```bash
bo update-apps-env apps-env.json [-y]
```

```bash
# Export, edit app_env as needed, then replay
bo apps --org <org-guid> --include-env --format json -o apps-env.json
bo update-apps-env apps-env.json -y
```

For every app that has an `app_env`, the target space is located by exact name (case-insensitive) within the target org, and the target app is then located by exact name (case-insensitive) within that space — never by the file's own `app_id`/`space_id`/`org_id`, which belong to wherever the file was exported from and would almost certainly be wrong for a different org. The update itself is a key-level merge via the CF API: existing environment variable keys not present in the file's `app_env` are left untouched. `DEPLOY_ATTRIBUTES`, if present in the file, is always skipped (same as `bo apps --include-env` itself never including it) rather than written to the target app. An app whose target org has no matching space, or whose target space has no matching app, is skipped with a warning on stderr rather than aborting the run.

As with `update-roles`/`update-role-collections`, the **source org/space recorded in the file and the target org this command writes to are not necessarily the same**: if a default org scope is currently selected via [`bo orgs`](#orgs), every app in the file is retargeted onto those org(s) instead of the file's own, discarding the file's own org assignment entirely. If no default org scope is selected, each app's own org (exactly as specified in the file) is used.

Without `-y`, a preview table (region, org, space, app, env) is shown and `[y/N]` confirmation is required before anything is changed. Any environment variable whose name (case-insensitive) ends in `KEY`, `SECRET`, `PASSWORD`, or `PASSWD` has its value masked as `********` in that preview — never shown in plain text — though the real value is always what's actually sent to the CF API.

Updating an app's environment variables does not by itself make a running instance pick up the new values — restart or restage it afterwards (see [`restart-apps`](#restart-apps)/[`restage-apps`](#restage-apps)).

### `html5-apps`

List the applications stored in every accessible HTML5 Application Repository Service (`html5-apps-repo`) app-host service instance, across one or more regions and organizations.

This follows the same discovery flow as the [SAP/cf-html5-apps-repo-cli-plugin](https://github.com/SAP/cf-html5-apps-repo-cli-plugin) CF CLI plugin's `cf html5-list`: for each space, every `html5-apps-repo`/`app-host` plan service instance is found — its CF service-instance GUID is itself the `app_host_id` the API expects, so app-host and app-runtime instances are never bound to each other, only correlated at request time — and an OAuth2 client_credentials token is obtained from any one `html5-apps-repo`/`app-runtime` plan instance's service key in that same space (creating one interactively if none exists). `GET {app-runtime uri}/applications/metadata` is then called once per app-host instance, with that instance's GUID passed in the `x-app-host-id` header, to list its applications. The result is a flat list, one row per application.

If neither `--org` nor `--orgs` is given, the default org scope selected via [`bo orgs`](#orgs) is used. Use `--spaces` to further narrow to specific space names or GUIDs.

```bash
# List applications across the default org scope (TOON output)
bo html5-apps

# JSON / CSV output
bo html5-apps --format json
bo html5-apps --format csv

# Scope to specific regions/orgs/spaces
bo html5-apps --regions us10,eu10
bo html5-apps --org <org-guid-or-name>
bo html5-apps --orgs target-orgs.csv
bo html5-apps --spaces dev,qa

# Only include rows where any listed field contains any of these keywords
bo html5-apps --include myapp

# Write output to a file (--format auto-detected from the extension)
bo html5-apps --output html5-apps.csv

# Limit output to just these columns, in this order, for any --format
bo html5-apps --fields application_name,application_version,space_name

# Sort by one or more columns, in priority order (":desc" for descending)
bo html5-apps --sort-by space_name:desc,application_name

# See the raw applications/metadata response for each app host, before parsing
bo html5-apps --debug

# Apply one choice to every html5-apps-repo/app-runtime instance found with
# no service key, instead of being asked interactively each time (default)
bo html5-apps --no-key-option skip         # warn and move on
bo html5-apps --no-key-option create       # auto-create 'bo-html5-key', keep it
bo html5-apps --no-key-option transient    # auto-create 'bo-html5-key', use it, delete it
bo html5-apps --no-key-option abort        # stop the command on the first one

# Apply one choice to every space with no html5-apps-repo/app-runtime
# service instance at all, instead of being asked interactively (default)
bo html5-apps --no-runtime-option skip         # warn and skip that space's app-hosts
bo html5-apps --no-runtime-option create       # auto-create instance 'bo-html5-app-runtime' + a key, keep both
bo html5-apps --no-runtime-option transient    # auto-create both, use them, delete both
bo html5-apps --no-runtime-option abort        # stop the command on the first one

# Skip the interactive prompt above without passing --no-key-option/
# --no-runtime-option — defaults both straight to skip instead
bo html5-apps -y

# Discover app_host_id from destinations instead of enumerating app-host
# instances directly: scans subaccount- and instance-level destinations in
# the targeted orgs/spaces for ones carrying both an "app_host_id" and a
# "sap.cloud.service" property, then queries each via a real
# html5-apps-repo/app-runtime service key (same as the plugin's own
# -d/--destination flag — never the destination's own credentials)
bo html5-apps --from-destinations --org <org-guid-or-name>

# Skip interactive destination-resolution prompts under --from-destinations
bo html5-apps --from-destinations --org <org-guid-or-name> --no-prompt
```

Columns (every field the `applications/metadata` API itself returns, confirmed via `--debug` against a live service, plus `region`): `region,application_id,application_name,application_version,application_type,sap_cloud_service,ui_technology,public,is_default,changed_on,created_on,organization_id,organization_name,space_id,space_name,subaccount_id,zone_id,subdomain,global_account_id,instance_name,app_host_id,deploy_id,content_provider,destination_instance_name,destination_instance_id,destination_name`.

Use `--fields <column,...>` (case-insensitive, comma-separated, any of the columns above) to limit output to just those columns, in the order given — applies to every `--format` the same way, not just CSV. Omit it to get every column.

Use `--sort-by <column,...>` to sort rows by one or more of those same columns, in priority order (ties on the first are broken by the next, and so on); suffix a column with `:desc` for descending (`:asc` is the default). Omit it to keep the default order: `region,organization_name,space_name,instance_name,application_name` (all ascending).

The `--include`/`--exclude` flags match case-insensitively against: `organization_name`, `space_name`, `instance_name`, `destination_instance_name`, `destination_name`, `application_name`, and `application_version` — regardless of what `--fields` selects for the output itself.

`--debug` prints each `applications/metadata` request's raw JSON response body to stderr before it's parsed — useful to check for any field the API starts returning beyond the ones listed above.

With `--from-destinations`, `instance_name` and `app_host_id` still come straight from the `applications/metadata` API response itself, same as without it — the destination's own `app_host_id` property is only used to select which app host to query; the actual metadata call always authenticates with a real `html5-apps-repo`/`app-runtime` service key, found in the same space for an instance-level destination or in any space in the org for a subaccount-level one, never with the destination's own `clientId`/`clientSecret`/`uri`. This also means a destination pointing at a design-time-only (`-dt`) `html5-apps-repo` host is no longer a problem, since the destination's own `uri` is never called. When `--spaces` narrows scope, subaccount-level destinations are skipped entirely — they aren't tied to any one space, so scanning them would otherwise pull in app hosts outside the spaces asked for — and only those spaces' instance-level destinations are queried. `--excludeOrgs` is ignored (destination discovery is per-org, not per-filtered-org-list) — use `--org`/`--orgs` to scope it instead.

`--from-destinations` also populates three destination-identifying columns, empty otherwise: `destination_name` is always the matching destination's own `Name`; `destination_instance_name`/`destination_instance_id` additionally identify the destination service instance it was found in when the destination is instance-level — a subaccount-level destination leaves both empty, since there's no single instance to attribute it to.

`--no-key-option <s/skip|c/create|t/transient|a/abort>` governs what happens to an html5-apps-repo/app-runtime instance that exists but has no service key, once per such instance hit during the run: `skip` warns and moves on; `create` automatically creates a `bo-html5-key` service key on the instance (the same thing `cf create-service-key <instance> bo-html5-key` does) and keeps it; `transient` does the same but deletes that key again once it's no longer needed for this run; `abort` stops the whole command the first time it happens.

`--no-runtime-option <s/skip|c/create|t/transient|a/abort>` governs the separate case of a space with no html5-apps-repo/app-runtime service instance at all: `skip` warns and skips that space's app-host(s); `create` provisions a new app-runtime service instance (named `bo-html5-app-runtime`) plus a service key on it, keeping both; `transient` does the same but deletes both again once they're no longer needed for this run; `abort` stops the whole command the first time it happens.

**Omitting either flag asks interactively instead of defaulting to a fixed choice:** each time an instance with no key (`--no-key-option`) or a space with no app-runtime instance at all (`--no-runtime-option`) is hit, you're prompted `s/skip, c/create, t/transient, or a/abort?` — a blank answer (just Enter) means `skip`. Pass `-y` to skip this prompt and go straight to `skip` for whichever of the two flags wasn't explicitly given — `-y` has no effect on a flag that *was* explicitly passed, explicit always wins. Both flags govern the html5-apps-repo/app-runtime service-key/instance decision in both discovery paths; `--no-prompt` is the equivalent for the separate destination-resolution prompts encountered under `--from-destinations` (reading destinations themselves, not the app-runtime key/instance used to query them — there, only skip-or-prompt is supported, and `-y` has no effect on it).

### `service-credentials`

Look through apps across one or more regions and orgs, fetch each matching app's bound service credentials from `VCAP_SERVICES` (via its system environment variables), and output them as a flat JSON array — one entry per service binding, with `org` and `space` added into each entry.

If neither `--org` nor `--orgs` is given, the default org scope selected via [`bo orgs`](#orgs) is used.

```bash
# Every service binding across the default org scope
bo service-credentials

# Narrow to specific spaces (comma-separated, exact name match)
bo service-credentials --spaces prod,prod-dr

# Narrow to apps by name pattern (comma-separated; glob if it contains * ? [, else substring)
bo service-credentials --apps "*-srv,*-app"

# Only hana and xsuaa service bindings
bo service-credentials --services hana,xsuaa

# Combine, and write to a file instead of stdout
bo service-credentials --org <org-guid> --spaces prod --apps "*-srv" --services hana -o hana-creds.json
```

Sample output:

```json
[
  {
    "org": "my-org",
    "space": "prod",
    "label": "hana",
    "name": "FI-EMPMaintain-hdi",
    "tags": ["hana", "database", "relational"],
    "instance_guid": "847d683e-e6d5-4d61-8e69-23242ea65404",
    "credentials": { "host": "...", "password": "...", "...": "..." }
  }
]
```

Fetching an app's environment requires at least Space Developer access to the space it's in; apps that can't be read are reported as warnings on stderr and skipped rather than aborting the whole command.

### `create-ups`

Create (or update) user-provided services from a `service-credentials.json` (or `create-service-keys` output) file in a target space in one or more target orgs.

```
bo create-ups <service-credentials.json> [--space <space-name>] [--tags <csv>] [-y]
```

If neither `--org` nor `--orgs` is given, the default org scope selected via [`bo orgs`](#orgs) is used, same as `apps`/`service-credentials`.

`--space`, if given, names one target space (matched by exact name, case-insensitive) broadcast across every target org — every filtered service in the file is created in every target org's matching space, and the file's own `space` field is then ignored for targeting. If `--space` is omitted, each entry is instead targeted at the space named in **its own** `space` field in the input file, so a single file can spread its entries across several different spaces at once. **Review (and correct) each entry's `space` field in the file before running without `--space`** — a name that doesn't match any accessible space in scope is silently skipped, not an error, so a typo there means that entry quietly isn't created anywhere. Either way, an entry is only created in a given target org if that org actually has the matching space.

`--tags`, if given, is a comma-separated list applied as the tags on every created/updated service, overriding each entry's own `tags` field. Omit it to use each entry's own tags as-is.

```bash
# Create every service in the file, in the "prod" space of every org in the default scope
bo create-ups hana-creds.json --space prod

# Only the hana services, with "-ups" appended to each service's name
bo create-ups hana-creds.json --space prod --include hana --postfix -ups

# No --space: each entry goes to the space named in its own "space" field
bo create-ups hana-creds.json --postfix -ups --tags hana,database,relational

# Skip confirmation prompts (for scripts)
bo create-ups hana-creds.json --space prod -y
```

Before creating anything, a preview table is shown:

```
Services to create/update:
ORG      SPACE  SERVICE-NAME            LABEL  PLAN
org-one  prod   FI-EMPMaintain-hdi-ups  hana   hdi-shared
org-two  prod   FI-EMPMaintain-hdi-ups  hana   hdi-shared

2 to create, 0 to update (already exist).

Proceed? [y/N]
```

Confirmation is required unless `-y`/`--yes` is given — declining it aborts the whole command. If a service with the same (post-`--postfix`) name already exists in its target space, it's listed separately and a second, independent confirmation to overwrite it is required, also skipped by `-y`. Declining *that* one doesn't abort anything — it just skips the existing (overwrite) services and still creates whichever ones are brand new.

`--include`/`--exclude` each accept a comma-separated list of keywords and match against each service's `label` or `name` (case-insensitive substring).

### `service-instances`

List every service instance (managed or user-provided) across one or more regions, organizations, and spaces, nested as `region -> org -> space -> service_instances`.

```
bo service-instances [flags]
```

If neither `--org` nor `--orgs` is given, the default org scope selected via [`bo orgs`](#orgs) is used, same as the other `cf-org` commands. `--spaces`/`--space` narrows to specific space names (comma-separated, exact, case-insensitive) within each target org — the two are combined if both are given; omit both to search every accessible space in scope. `--service-instances` narrows to specific instance names: comma-separated patterns, e.g. `*-hdi,*-db` — each is a glob (via `filepath.Match`) if it contains `* ? [`, otherwise a case-insensitive substring; omit it to match every service instance in scope.

```bash
# List every service instance in the default org scope
bo service-instances

# Narrow to specific orgs, a specific space, and instance names
bo service-instances --orgs target-orgs.csv --spaces prod --service-instances "*-hdi,*-db"

# Include user-provided instances' credentials, writing to a file instead of stdout;
# --format is auto-detected from the .json extension here, so --format json could be omitted
bo service-instances --full -o instances.json --format json
```

Output formats (`--format`), auto-detected from `-o`'s extension (`.json`, `.csv`, `.toon`) when `--format` isn't explicitly given:

| Format | Description |
|---|---|
| `toon` (default) | Token-Oriented Object Notation — compact, human-readable |
| `json` | JSON document, same nesting as the TOON output |
| `csv` | Flat rows, one per service instance — `region,org_id,org_name,space_id,space_name,instance_guid,instance_name,type,label,plan,tags,created_at,updated_at,last_operation_type,last_operation_state` (plus a trailing `credentials` JSON column when `--full` is given) |

Without `--full`, only service instance metadata is included — `instance_guid`, `instance_name`, `type`, `label`, `plan`, `tags`, `created_at`, `updated_at`, `last_operation_type`, `last_operation_state`. (The CF API doesn't expose a "created by" user on this resource, so that field isn't included.) With `--full`, each **user-provided** instance's credentials are also fetched and included — managed instances have no credentials of their own (only their service keys do, see [`service-keys`](#service-keys)), so `credentials` is simply left empty for those:

```
orgs[1]:
  - org_name: my-org
    spaces[1]:
      - space_name: prod
        service_instances[1]{instance_guid,instance_name,type,label,plan,tags,created_at,updated_at,last_operation_type,last_operation_state,credentials}:
          <guid-1>,my-ups,user-provided,,,"hana",2026-01-01T00:00:00Z,2026-01-01T00:00:00Z,create,succeeded,{"host":"...","password":"..."}
```

⚠️ **`--full` outputs live secrets** (each user-provided instance's credentials) — prefer `--output` to a file over printing to a shared terminal, and remember it still gets written in full to `~/.bo/log/bo_YYYY-MM-DD.log` like every other command's output.

### `service-keys`

List every service key (a service credential binding of type `key`, as opposed to an app binding) across one or more regions, organizations, and spaces, nested as `region -> org -> space -> service_instance -> service_keys`.

```
bo service-keys [flags]
```

If neither `--org` nor `--orgs` is given, the default org scope selected via [`bo orgs`](#orgs) is used, same as the other `cf-org` commands. `--spaces`/`--space` narrows to specific space names (comma-separated, exact, case-insensitive) within each target org — the two are combined if both are given; omit both to search every accessible space in scope. `--service-instances` and `--service-keys` each narrow to specific names: comma-separated patterns, e.g. `*-hdi,*-db` or `btp*,temp*` — each is a glob (via `filepath.Match`) if it contains `* ? [`, otherwise a case-insensitive substring; omit either to match everything at that level.

```bash
# List every service key in the default org scope
bo service-keys

# Narrow to specific orgs, a specific space, and key names
bo service-keys --orgs target-orgs.csv --spaces prod --service-keys "btp*"

# Include credentials, writing to a file instead of stdout;
# --format is auto-detected from the .json extension here, so --format json could be omitted
bo service-keys --full -o keys.json --format json

# Limit output to just these columns, in this order, for any --format
# (switches json/toon to the flat {rows:[...]} view too)
bo service-keys --fields org_name,space_name,instance_name,key_name

# Sort by one or more columns, in priority order (":desc" for descending)
bo service-keys --sort-by key_name

# Only include keys where region, org_name, space_name, instance_name,
# label, plan, or key_name contain any of these comma-separated keywords
bo service-keys --include prod
bo service-keys --exclude sandbox,test
```

Output formats (`--format`), auto-detected from `-o`'s extension (`.json`, `.csv`, `.toon`) when `--format` isn't explicitly given:

| Format | Description |
|---|---|
| `toon` (default) | Token-Oriented Object Notation — compact, human-readable |
| `json` | JSON document, same nesting as the TOON output |
| `csv` | Flat rows, one per service key — `region,org_id,org_name,space_id,space_name,instance_guid,instance_name,label,plan,key_guid,key_name,created_at,updated_at,last_operation_type,last_operation_state,credentials` (the last column, the key's credentials JSON-encoded, is always present but only populated when `--full` is given) |

Without `--full`, only service key metadata is included — `key_guid`, `key_name`, `created_at`, `updated_at`, `last_operation_type`, `last_operation_state`. (The CF API doesn't expose a "created by" user on this resource, so that field isn't included.) With `--full`, each key's credentials are also fetched and included:

Use `--fields <column,...>` (case-insensitive, comma-separated, any of the columns in the CSV row above) to limit output to just those columns, in the order given — switches `json`/`toon` to that same flat `{"rows": [...]}` view too. Omit it to get every column, in the normal nested structure shown below.

Use `--sort-by <column,...>` to sort rows by one or more of those same columns, each optionally suffixed with `:desc` for descending (`:asc` is the default) — also switches `json`/`toon` to the flat view. Omit it to keep the default order: sorted by `region`, `org_name`, `space_name`, `instance_name`, then `key_name`.

Use `--include`/`--exclude` to narrow results further: each accepts a comma-separated list of keywords, and a key matches if `region`, `org_name`, `space_name`, `instance_name`, `label`, `plan`, or `key_name` contains any of them (case-insensitive). Filtering happens before `--full` fetches credentials, so excluded keys never trigger that extra API call.

```
orgs[1]:
  - org_name: my-org
    spaces[1]:
      - space_name: prod
        service_instances[1]{instance_guid,instance_name,label,plan,service_keys}:
          <guid-1>,my-hdi,hana,hdi-shared,[1]{key_guid,key_name,created_at,updated_at,last_operation_type,last_operation_state,credentials}:
            <key-guid-1>,btp-key,2026-01-01T00:00:00Z,2026-01-01T00:00:00Z,create,succeeded,{"host":"...","password":"..."}
```

⚠️ **`--full` outputs live secrets** (each service key's credentials) — prefer `--output` to a file over printing to a shared terminal, and remember it still gets written in full to `~/.bo/log/bo_YYYY-MM-DD.log` like every other command's output.

### `create-service-keys`

Create a service key of a given name for every managed service instance matching `--service-instances`, across target orgs and spaces, and write each created/updated (or, when skipped as already-existing, left-as-is) key's credentials out as JSON.

```
bo create-service-keys <service_key_name> [flags]
```

If neither `--org` nor `--orgs` is given, the default org scope selected via [`bo orgs`](#orgs) is used, same as `apps`/`service-credentials`/`create-ups`. `--spaces` narrows to specific space names (comma-separated, exact, case-insensitive) within each target org; omit it to search every accessible space in scope. `--service-instances`/`-s` narrows to specific service instance names: comma-separated patterns, e.g. `*-hdi,*-db` — each is a glob (via `filepath.Match`) if it contains `* ? [`, otherwise a case-insensitive substring; omit it to match every managed service instance in scope.

```bash
# Create "mykey" for every *-hdi/*-db instance in the default org scope,
# writing credentials to a file
bo create-service-keys mykey --service-instances "*-hdi,*-db" -o keys.json

# Narrow to specific orgs and a specific space
bo create-service-keys mykey --orgs target-orgs.csv --spaces prod

# Non-interactive (for scripts) — existing keys of the same name are updated
bo create-service-keys mykey -y

# Non-interactive, but never touch an instance that already has this key
bo create-service-keys mykey --create-new-keys-only
```

Without `-y`, a preview in TOON format is shown first:

```
Service keys to create/update:
orgs[1]:
  - org_name: my-org
    spaces[1]:
      - space_name: prod
        service_instances[2]{instance_guid,instance_name,label,plan,service_key_name,status}:
          <guid-1>,my-hdi,hana,hdi-shared,mykey,create
          <guid-2>,my-db,postgresql-db,v9.6-dev,mykey,update

1 to create, 1 to update (already exist).
```

If any matched instance already has a key with that name, you're asked to resolve it: `[u]pdate` existing (delete and recreate it), `[c]reate` new keys only (skip the conflicting ones — the same choice as `--create-new-keys-only`), or `[a]bort` the whole run. If there are no naming conflicts at all, a plain `Proceed? [y/N]` confirmation is shown instead. `-y` without `--create-new-keys-only` resolves a conflict as `update` automatically, with no prompt.

When `[c]reate`/`--create-new-keys-only` applies, the instances that already had a key of that name are left untouched (not deleted, not recreated) — but their existing key's credentials are still fetched and included in the output, so the resulting JSON remains a complete record of every matched instance's key, old and new alike. The final summary line reports them separately, e.g. `Done: 1 created, 0 updated, 0 failed, 1 existing key(s) included in output unchanged.`

Each created/updated key's credentials are fetched and written as a flat JSON array to `--output`/`-o` (or stdout if omitted):

```json
[
  {
    "org": "my-org",
    "space": "prod",
    "instance_name": "my-hdi",
    "instance_guid": "<guid-1>",
    "label": "hana",
    "plan": "hdi-shared",
    "tags": ["hana"],
    "binding_guid": "<binding-guid-1>",
    "binding_name": "mykey",
    "credentials": { "host": "...", "password": "...", "...": "..." }
  }
]
```

⚠️ **This outputs live secrets** (the service key's credentials) in plain JSON — prefer `--output` to a file over printing to a shared terminal, and remember it still gets written in full to `~/.bo/log/bo_YYYY-MM-DD.log` like every other command's output.

### `delete-service-instances`

Delete every service instance (managed or user-provided) whose name matches a comma-separated list of patterns, across target orgs and spaces — deleting each matched instance's existing service credential bindings and keys first, since CF refuses to delete an instance that still has any.

```
bo delete-service-instances <service_instance_name_patterns> [flags]
```

If neither `--org` nor `--orgs` is given, the default org scope selected via [`bo orgs`](#orgs) is used, same as `apps`/`service-credentials`/`create-ups`/`create-service-keys`. `--spaces`/`--space` narrows to specific space names (comma-separated, exact, case-insensitive) within each target org — the two are combined if both are given; omit both to search every accessible space in scope. `<service_instance_name_patterns>` is a required, comma-separated list of patterns, e.g. `*-ups,tmp-*` — each is a glob (via `filepath.Match`) if it contains `* ? [`, otherwise a case-insensitive substring.

```bash
# Delete every instance ending in "-ups" or starting with "tmp-" in the default org scope
bo delete-service-instances "*-ups,tmp-*"

# Narrow to specific orgs and a specific space
bo delete-service-instances "*-ups" --orgs target-orgs.csv --spaces prod

# Non-interactive (for scripts)
bo delete-service-instances "*-ups" -y
```

⚠️ **This is destructive and cannot be undone.** Without `-y`, every matched instance is shown in a TOON preview (`org -> space -> service_instances`), including how many existing bindings/keys will be deleted along with it:

```
Service instances to delete:
orgs[1]:
  - org_name: my-org
    spaces[1]:
      - space_name: prod
        service_instances[1]{instance_guid,instance_name,type,label,plan,bindings_to_delete}:
          <guid-1>,my-hdi-ups,user-provided,,,0

1 service instance(s) to delete, 0 existing binding(s)/key(s) to delete along with them.

This cannot be undone. Proceed? [y/N]
```

`-y` skips this confirmation entirely — only pass it once a human has seen the preview (or the org/space/pattern scope is otherwise known to be deliberate).

### `delete-service-keys`

Delete every service key (a service credential binding of type `key`, as opposed to an app binding) whose name matches a comma-separated list of patterns, across target orgs and spaces.

```
bo delete-service-keys <service_key_name_patterns> [flags]
```

If neither `--org` nor `--orgs` is given, the default org scope selected via [`bo orgs`](#orgs) is used, same as the other `cf-org` commands. `--spaces`/`--space` narrows to specific space names (comma-separated, exact, case-insensitive) within each target org — the two are combined if both are given; omit both to search every accessible space in scope. `<service_key_name_patterns>` is a required, comma-separated list of patterns, e.g. `btp*,temp*` or `*` (matches every key name) — each is a glob (via `filepath.Match`) if it contains `* ? [`, otherwise a case-insensitive substring. Prefix a pattern with `!` to reverse it: `!btp*` selects every key name that does *not* match `btp*`. A key is selected if any pattern in the list — negated or not — matches its name.

```bash
# Delete every key named "btp*" or "temp*" in the default org scope
bo delete-service-keys "btp*,temp*"

# Delete every key EXCEPT those named "btp*"
bo delete-service-keys "!btp*"

# Narrow to specific orgs and a specific space
bo delete-service-keys "btp*" --orgs target-orgs.csv --spaces prod

# Non-interactive (for scripts)
bo delete-service-keys "btp*" -y
```

⚠️ **This is destructive and cannot be undone.** Without `-y`, every matched key is shown in a TOON preview (`org -> space -> service_instance -> service_keys`):

```
Service keys to delete:
orgs[1]:
  - org_name: my-org
    spaces[1]:
      - space_name: prod
        service_instances[1]{instance_guid,instance_name,service_keys}:
          <guid-1>,my-hdi,[1]{key_guid,key_name}:
            <key-guid-1>,btp-key

1 service key(s) to delete.

This cannot be undone. Proceed? [y/N]
```

`-y` skips this confirmation entirely — only pass it once a human has seen the preview (or the org/space/pattern scope is otherwise known to be deliberate).

### `start-apps`

Start every app whose name matches a comma-separated list of patterns, across target orgs and spaces.

```
bo start-apps [app_name_patterns] [flags]
```

If neither `--org` nor `--orgs` is given, the default org scope selected via [`bo orgs`](#orgs) is used, same as the other `cf-org` commands. `--spaces`/`--space` narrows to specific space names (comma-separated, exact, case-insensitive) within each target org — the two are combined if both are given; omit both to search every accessible space in scope. `<app_name_patterns>` is a comma-separated list of patterns, e.g. `web-*,worker-*` or `*` (matches every app name) — each is a glob (via `filepath.Match`) if it contains `* ? [`, otherwise a case-insensitive substring. Prefix a pattern with `!` to reverse it, same as [`delete-service-keys`](#delete-service-keys). It's required unless `--apps` is given (see below), in which case it defaults to `*`.

```bash
# Start every app named "web-*" or "worker-*" in the default org scope
bo start-apps "web-*,worker-*"

# Narrow to specific orgs and a specific space
bo start-apps "web-*" --orgs target-orgs.csv --spaces prod

# Non-interactive (for scripts)
bo start-apps "web-*" -y
```

**`--apps <file>` targets specific apps directly, bypassing org/space discovery entirely.** `<file>` is a CSV with the columns `region_id`, `org_name`, `space_id`, `space_name`, `app_id`, `app_name` — exactly what [`bo apps --format csv`](#apps) writes, so the straightforward way to build one is to run that command with whatever `--include`/`--exclude` filter picks out the apps you want and reuse its output here. When `--apps` is given, `<app_name_patterns>` becomes optional (default `*`, every CSV row) and still further narrows the CSV's rows by `app_name`; `--org`, `--orgs`, `--excludeOrgs`, `--spaces`, `--space`, and `--regions` are all ignored (with a warning on stderr if any of them were also passed), since each CSV row already names its own exact region/org/space/app. The orgs actually acted on depend on whether a default org scope is currently selected via [`bo orgs`](#orgs): if one is, the CSV is filtered down to just the rows whose org is in that scope. If no default org scope is selected, every row in the CSV is used. Without `-y`, the confirmation preview names the `bo orgs` org(s) being used to filter and notes that pressing Ctrl-C, then running `bo orgs` to pick different org(s) (or `bo orgs` then 'c' to clear the selection, so every row in the CSV is used instead), is how to redirect it.

```bash
# Snapshot every currently-STARTED app account-wide, then restart exactly
# those apps later (e.g. after a maintenance window) — see restart-apps/
# restage-apps below for the matching use case
bo apps --include STARTED --format csv -o started-apps.csv
bo start-apps --apps started-apps.csv -y

# Further narrow the CSV to just the FI-* apps within it
bo start-apps "FI-*" --apps started-apps.csv -y
```

Without `-y`, every matched app is shown in a TOON preview (`org -> space -> apps`, including each app's current state) and a plain `Proceed? [y/N]` confirmation is required:

```
Apps to start:
orgs[1]:
  - org_name: my-org
    spaces[1]:
      - space_name: prod
        apps[1]{app_guid,app_name,state}:
          <guid-1>,web-1,STOPPED

1 app(s) to start.

Proceed? [y/N]
```

`-y` skips this confirmation entirely.

### `stop-apps`

Stop every app whose name matches a comma-separated list of patterns, across target orgs and spaces. Same flags (including `--apps <file>` to target specific apps directly instead), pattern syntax (including `!`-negation), and TOON preview shape as [`start-apps`](#start-apps), just in reverse.

```
bo stop-apps [app_name_patterns] [flags]
```

```bash
# Stop every app named "web-*" or "worker-*" in the default org scope
bo stop-apps "web-*,worker-*"

# Narrow to specific orgs and a specific space
bo stop-apps "web-*" --orgs target-orgs.csv --spaces prod

# Non-interactive (for scripts)
bo stop-apps "web-*" -y
```

### `restart-apps`

Restart every app whose name matches a comma-separated list of patterns, across target orgs and spaces. Same flags (including `--apps <file>` to target specific apps directly instead), pattern syntax (including `!`-negation), and TOON preview shape as [`start-apps`](#start-apps), plus `--strategy`.

```
bo restart-apps [app_name_patterns] [flags]
```

By default (`--strategy null`, or omitting the flag) a restart is an immediate stop+start via CF's classic "restart" action — it causes downtime. `--strategy rolling` or `--strategy canary` instead restarts with zero downtime, by creating a [CF v3 Deployment](https://v3-apidocs.cloudfoundry.org/#deployments) of the app's current droplet with that strategy; canary is marked experimental by CF itself and requires a reasonably recent CF API version.

```bash
# Restart every app named "web-*" or "worker-*" in the default org scope (causes downtime)
bo restart-apps "web-*,worker-*"

# Zero-downtime restart via a rolling deployment
bo restart-apps "web-*" --strategy rolling

# Narrow to specific orgs and a specific space, non-interactive
bo restart-apps "web-*" --orgs target-orgs.csv --spaces prod --strategy rolling -y

# Restart only the apps that were already STARTED (e.g. after a planned
# downtime window), targeted directly from a bo-apps-produced CSV
bo apps --include STARTED --format csv -o started-apps.csv
bo restart-apps --apps started-apps.csv --strategy rolling -y
```

### `restage-apps`

Restage every app whose name matches a comma-separated list of patterns, across target orgs and spaces. Same flags (including `--apps <file>` to target specific apps directly instead), pattern syntax (including `!`-negation), and TOON preview shape as [`start-apps`](#start-apps), plus `--strategy`.

```
bo restage-apps [app_name_patterns] [flags]
```

By default (`--strategy null`, or omitting the flag) a restage rebuilds a droplet from the app's current package and redeploys it via CF's classic "restage" action — it causes downtime. `--strategy rolling` or `--strategy canary` builds the new droplet the same way but rolls it out with zero downtime instead: it fetches the app's current package, creates a [build](https://v3-apidocs.cloudfoundry.org/#builds), polls it until staging finishes, then deploys the resulting droplet via a [CF v3 Deployment](https://v3-apidocs.cloudfoundry.org/#deployments) with that strategy — canary is marked experimental by CF itself and requires a reasonably recent CF API version. CF's v3 API has no single-call equivalent of the classic restage action once a strategy is involved, so this takes noticeably longer per app than the other bulk app commands (it waits for a real build to finish staging).

```bash
# Restage every app named "web-*" or "worker-*" in the default org scope (causes downtime)
bo restage-apps "web-*,worker-*"

# Zero-downtime restage via a rolling deployment
bo restage-apps "web-*" --strategy rolling

# Narrow to specific orgs and a specific space, non-interactive
bo restage-apps "web-*" --orgs target-orgs.csv --spaces prod --strategy canary -y

# Restage only the apps that were already STARTED beforehand, targeted
# directly from a bo-apps-produced CSV
bo apps --include STARTED --format csv -o started-apps.csv
bo restage-apps --apps started-apps.csv -y
```

### `reorg-wiki-attachments`

Reorganize Azure DevOps (or any similar) wiki attachments by moving files out of the flat `.attachments/` folder and placing them next to the wiki page that first references them. Meaningless filenames are renamed to `{wiki-page-name}-image-N.ext`.

```bash
bo reorg-wiki-attachments /path/to/wiki
```

The command:
1. Inventories all files in `/path/to/wiki/.attachments/`
2. Scans every `.md` file in the wiki tree (alphabetical order)
3. For each `/.attachments/filename` reference found in a page:
   - Moves the file to the same folder as that wiki page
   - Renames it to `{wiki-page-name}-image-N.ext` if the original name is meaningless (starts with `image` or `==image`, or is a UUID/GUID)
   - Updates the reference in the `.md` file to a relative path
4. Runs a second pass to update cross-page references pointing to moved files
5. Prints a CSV summary of all moves: `old_path,new_path`

```
Attachments found in .attachments/: 12
Wiki pages found:              8

  moved: .attachments/image.png
      -> design/overview-image-1.png
  moved: .attachments/ab12cd34-ef56-7890-ab12-cd34ef567890.png
      -> design/overview-image-2.png
  moved: .attachments/architecture-diagram.pdf
      -> design/architecture-diagram.pdf

old_path,new_path
.attachments/ab12cd34-ef56-7890-ab12-cd34ef567890.png,design/overview-image-2.png
.attachments/architecture-diagram.pdf,design/architecture-diagram.pdf
.attachments/image.png,design/overview-image-1.png
```

Cross-page references (a page referencing an attachment owned by another page) are updated to the correct relative path (e.g. `../design/architecture-diagram.pdf`). Collision-safe: if the target filename already exists, `-2`, `-3`, … is appended before the extension.

### `count-lines`

Count the total number of lines in source code files within a folder, broken down by file extension.

```bash
# Count the current folder
bo count-lines

# Count a specific folder
bo count-lines internal
```

```
EXTENSION  FILES  LINES
---------  -----  -----
.go           66  13866
.md            3   1931
.yml           1     81
.sh            1     17
---------  -----  -----
TOTAL         71  15895
```

- The `.git` directory is always skipped.
- If a `.gitignore` file is present at the root of the folder, its rules are honoured and matching files and directories are excluded. A common subset of the gitignore syntax is supported: comments, negation with `!`, directory-only patterns, anchored patterns, and the `*`, `?` and `**` wildcards.
- Only files with a recognised source code extension (`.go`, `.py`, `.ts`, `.java`, `.rs`, `.md`, `.yaml`, …) or a well-known name (`Makefile`, `Dockerfile`, …) are counted; everything else is ignored.
- Machine-generated lock files (`package-lock.json`) are always ignored, even though `.json` is otherwise a counted extension.
- A trailing line without a newline is counted; a completely empty file counts as zero lines.

### `clear-logs`

Delete all daily log files stored under `~/.bo/log/`.

```bash
# Show count and confirm before deleting
bo clear-logs

# Skip confirmation prompt
bo clear-logs -y
```

### `sort`

Sorts the rows of one or more CSV or JSON files already on disk — e.g. a file a previous `bo` command wrote with `--output` — rather than talking to BTP/CF at all. Each `file_pattern` argument is a shell-style glob (`*`, `?`, `[...]`) or a literal path, expanded independently and combined (duplicates removed); a pattern matching nothing is only a warning, as long as at least one file is matched overall. The file extension (`.csv` or `.json`) selects how each matched file is read and written; anything else is an error.

A CSV file's header row supplies its column names. A JSON file must decode to either a flat array of objects (`[{...}, {...}, ...]`) or a single-key object wrapping one (e.g. `{"rows": [...]}`, the shape several `bo` commands themselves write) — that wrapping key, if any, is kept on write. A bare JSON array of plain values (not objects) is sorted directly; `--by`/`--fields` don't apply to it.

```bash
# Sort a CSV in place by every column (no --by given), confirming first
bo sort users.csv

# Sort several files matched by glob, skipping the overwrite confirmation
bo sort "exports/*.csv" -y

# Sort by one or more fields, in priority order ("desc" for descending)
bo sort orgs.json --by region,org_name:desc

# Keep only these fields, dropping every other leaf field — also sorts by
# them (org_id, then org_name), since no --by was given
bo sort orgs.json --fields org_id,org_name

# Write the sorted result to a different file instead of overwriting the input
# (only valid with exactly one matching file)
bo sort orgs.csv -o orgs.sorted.csv

# A dotted field name reaches into a nested field: app_labels is a
# JSON-encoded object/string (e.g. from `bo apps --include-labels`) — this
# keeps/sorts by just the commit_id inside it
bo apps --include-labels --format csv -o apps.csv
bo sort --fields=app_name,app_labels.commit_id apps.csv -o apps.sorted.csv

# A field's own content can also be sorted into a canonical order, so a
# tags list or label object written in a different internal order on each
# side doesn't show up as a diff by itself
bo sort --sort-nested-fields=tags,app_labels apps.csv -o apps.sorted.csv

# Compare a sensitive field (password/client_secret) across two exports
# without ever writing its actual value anywhere — only its SHA-256 hash
bo sort --fields 'name,user,hash(password),hash(client_secret)' destinations.json --output destinations-sorted.json
```

Use `--by`/`-b <field[:desc],...>` to sort by one or more fields, in priority order (ties on the first are broken by the next, and so on); suffix a field with `:desc` for descending (`:asc` is the default). Field names are matched exactly (case-sensitive) and aren't validated — a field absent from one file's data just compares as empty there, with no error, so one invocation can cover several files with different columns/fields. Omit `--by` to sort implicitly instead: by `--fields`' own fields, in the order given, if `--fields` was also given (narrowing down to specific columns and then sorting by exactly those is the common case) — otherwise by every available field, ascending, in that format's natural order: a CSV file's header order, or — since JSON object keys carry no reliable order once decoded — alphabetical for JSON (the same convention `bo` already uses elsewhere for dynamic, schema-less rows, e.g. [`destinations`](#destinations)). Each field's values are compared numerically when both sides parse as a number, otherwise as plain text.

Use `--fields`/`-f <field,...>` to keep only those leaf fields in the output, dropping every other leaf field. For CSV, every column is a leaf field, so this is a plain column selector. For JSON, a "leaf" field is one that only ever holds a plain value (string/number/bool/null) across the rows read — a nested object or array is never a leaf field and is always kept regardless of `--fields`, since `--fields` only ever selects among leaf fields. A CSV column `--fields` names that a row doesn't actually have renders as an empty cell; for JSON, naming a field that doesn't exist (or isn't a leaf) in a given row simply has no effect on that row. Omit `--fields` to keep every field. `--fields`' given order is only honored by CSV output (its header is exactly the fields given, in that order) — a JSON object's keys always come out alphabetical, since `encoding/json` doesn't preserve (or accept) any other key order for a map; this is unrelated to `--by`, which sorts rows (not fields) and is unaffected by `--fields` either way.

**A field name containing a dot** (e.g. `app_labels.commit_id`, matching the `app_labels` field [`bo apps --include-labels`](#apps) writes) **reaches into a nested field**, for both `--fields` and `--by`: the named parent (`app_labels`) is read, and if its value is a JSON object — either already one, or a string holding one, exactly how a CSV cell or a JSON-encoded field would carry it — the remaining segment (`commit_id`) is looked up as a key within it; several dots chain this one segment at a time. The moment some segment's value isn't a JSON object (or a JSON-object-holding string), resolution stops there and that segment's own whole value is used as-is instead — so `app_labels.commit_id` against a plain, non-JSON `app_labels` value just means `app_labels` itself, the same as if no dot had been given. For `--fields`, a dotted entry adds its own new field under that exact literal name alongside whatever the plain rule above already decided — it never replaces or drops the named parent field (e.g. `app_labels` itself still comes through whole, per the "non-leaf fields are always kept" rule above, for JSON/TOON output).

**Wrap a `--fields` entry as `hash(field)`** (e.g. `hash(password)`, or `hash(app_labels.commit_id)` — the inner name can be dotted too) **to include that field's SHA-256 hex digest instead of its actual value** — a one-way fingerprint, not the value itself, with no way to recover the original from it. This lets a sensitive field (a password, client secret, etc.) still be included and compared across two exports — the hash matches exactly when the underlying value is exactly the same, and differs otherwise, which is everything a diff needs — without ever writing the real value anywhere, including into a [`bo compare`](#compare) report. Exactly like a dotted entry, `hash(...)` is purely additive: it adds a new field literally named `hash(password)` (not `password`) alongside whatever the plain rule above already decided, so the real `password` column/field only appears if you separately name it too. An empty/absent field hashes to an empty string rather than SHA-256('')'s own fixed hash, so a value that's genuinely missing doesn't render as if something were there. `--by` (given explicitly, or implied by `--fields` per the next paragraph) also understands `hash(...)`: it sorts by the hex digest itself, which still never exposes the real value but does group rows sharing the same underlying secret next to each other.

**Use `--sort-nested-fields <field,...>` to sort a field's own content into a canonical order** — not the rows themselves (that's `--by`), but what's *inside* the named field's value, so two otherwise-equivalent files that only differ in some list's or object's internal ordering (e.g. tags written in a different order, or a JSON object whose keys happened to be assembled in a different order upstream) don't show up as a diff. Each name is a plain, top-level field (no dotted paths). Its content is handled by shape: a JSON array is sorted element by element (recursing into any nested arrays/objects first); a JSON object has every one of its values recursed into the same way (its own keys need no sorting — re-encoding a JSON object already always emits its keys alphabetically); anything else is treated as a plain delimited list and sorted as such — `,` whenever the value contains one, otherwise `;` if that's what it uses instead (e.g. a tags field written `a;b;c` to sidestep a CSV column's own comma), rejoined with that same delimiter. This works whether the field holds that content natively (a JSON input file's own array/object) or as a JSON-encoded string (e.g. a CSV cell, or a JSON field whose value is itself a JSON-encoded string, both exactly the `app_labels` shape [`bo apps --include-labels`](#apps) writes) — either way the result is written back in the same shape it was found. A field absent from a given row, or whose content is a scalar or otherwise isn't a list/object at all, is left unchanged. List/array elements are compared the same numeric-aware-else-text way `--by` compares field values.

Without `--output`/`-o`, every matched file is sorted and overwritten in place: unless `-y` is given, a confirmation listing every file about to be overwritten is required first. `--output` instead writes the sorted result to a different file, and only accepts exactly one matched input file (so it's unambiguous which file the output came from).

### `compare`

Compares `file_A` against `file_B` and renders the result as a single, self-contained HTML report — a side-by-side, VS Code-style diff view, the same idea as `diff`/VS Code's own compare view. It's a plain line-by-line text diff: each file is just its sequence of lines, never otherwise parsed or interpreted, so it works identically whether the files are CSV, JSON, or anything else — the natural next step after [`bo sort`](#sort) has put two exports into the same comparable order, replacing the "open both in VS Code" step of [doc/compare-subaccounts.md](doc/compare-subaccounts.md) with a report you can save, email, or view without an editor.

```bash
# Compare two sorted exports into a single HTML report
bo compare us10-pre-apps-sorted.csv us20-pre-apps-sorted.csv -o apps-diff.html

# Several pairs in one report: file_A's Nth file is paired with file_B's
# Nth file — each pair compared and rendered independently
bo compare us10-pre-apps-sorted.csv,us10-pre-dest-sorted.json us20-pre-apps-sorted.csv,us20-pre-dest-sorted.json -o diff.html
```

`--output`/`-o` is required — there's no useful plain-text/stdout form of an HTML page. `file_A`/`file_B` can each be a comma-separated list of several files instead of just one, as long as both lists are the same length; they're paired up by position, each pair compared and rendered independently, for comparing more than one set of exports in a single report.

The page opens with a summary table, one row per pair (linking down to that pair's own section), reporting:

| Column | Meaning |
|---|---|
| Identical | lines equal on both sides |
| Added | lines only in `file_B` |
| Deleted | lines only in `file_A` |
| Updated | lines present on both sides but changed |
| Identical % | Identical / `file_A`'s own total line count |

A changed block (some lines replaced by some other lines) is paired up line-for-line as "updated" to the shorter side's length; if the two sides' line counts differ, the excess on the longer side is still counted as plain added/deleted rather than updated. Below the summary, each pair gets its own collapsible section (open by default, click the header to collapse) with the full side-by-side diff: line numbers and content for `file_A` on the left, `file_B` on the right, color-coded to match the summary (added green, deleted red, updated dark red, identical uncolored).

The rendered file is entirely self-contained (inline CSS, no external resources or scripts), so it opens and reads correctly offline, on any machine, with no other files alongside it.

### `update`

Update the `bo` binary in place from a GitHub release.

```bash
# Check for the latest release and update if a newer version is available
bo update

# Skip confirmation prompt
bo update -y

# List every available release (including pre-releases) to choose from
bo update --list

# Download a specific release (skips the GitHub API version check) — also
# how to downgrade to an older version
bo update v0.9

# Specific release, no prompt
bo update v0.9 -y
```

When no release is specified, the command fetches the latest release from GitHub, compares it to the running version, and exits cleanly if already up to date. When a release tag is given (e.g. `v0.9`), the binary is downloaded directly from `releases/download/{release}/` without calling the GitHub API or comparing versions — the same mechanism works to downgrade to an older release, not just upgrade.

`--list`/`-l` prints every published release (tag, publish date, and whether it's a pre-release or your currently running version) so you can pick a version before running `bo update <tag>`:

```
$ bo update --list
Running version: 0.15.0

TAG          PUBLISHED    NOTES
v0.15.0      2026-09-18   current
v0.14.0      2026-09-09
v0.13.0      2026-07-09
...

Run 'bo update <tag>' to update or downgrade to a specific release, e.g. 'bo update v0.15.0'.
Full list: https://github.com/sap-pilot/btp-open-cli/releases
```

The platform-matching binary (`bo-{os}-{arch}`) is always used. Replacement strategy:

- **Linux / macOS** — downloads to a temp file in the same directory, then atomically renames it over the current binary.
- **Windows** — renames `bo.exe` to `bo-{version}.exe` first (Windows cannot overwrite a running executable), then downloads the new release as `bo.exe`.

### `version`

Print version information.

```bash
bo version
```

### `completion`

Generate a shell autocompletion script and print it to stdout.

```bash
# bash
bo completion bash > /etc/bash_completion.d/bo

# zsh
bo completion zsh > "${fpath[1]}/_bo"

# fish
bo completion fish > ~/.config/fish/completions/bo.fish

# PowerShell
bo completion powershell | Out-String | Invoke-Expression
```

Run `bo completion <shell> --help` for shell-specific installation instructions.

## Global flags

| Flag | Description |
|------|-------------|
| `-v`, `--verbose` | Enable debug/verbose output |
| `--color` | Color console output: `auto` (default), `always`, or `never` — see [Colorized toon/csv output](#colorized-tooncsv-output) |
| `-h`, `--help` | Show help |

`apps`, `users`, `role-collections`, `roles`, `subaccount-destinations`, `space-destinations`, `service-keys`, `org-users`, `org-space-users`, `org-spaces`, `spaces`, `html5-apps`, and `orgs` all share the same `--include`/`--exclude`/`--fields`/`--sort-by` flags (`orgs` only has `--include`/`--exclude`), added uniformly across them. Their `--help` output breaks the usual two sections into three: the command's own flags under `Flags:`, those shared flags pulled into their own `Common Flags:` section just above `Global Flags:`, and `--help` itself grouped into `Global Flags:` alongside `--color`/`--verbose` rather than sitting in `Flags:`. Every other command keeps cobra's normal two-section `Flags:`/`Global Flags:` layout.

### Colorized toon/csv output

`spaces`, `apps`, `service-instances`, `service-keys`, `role-collections`, `users`, `org-users`, and `org-space-users` colorize each column of their `toon` and `csv` (including `uar.csv`) output — one color per column, cycling across the row, à la the "rainbow csv" editor plugins — so wide rows stay easy to scan by eye. For `toon` output this colors both the compact tabular array headers (`spaces[2]{space_id,space_name}:`) and the comma-separated rows beneath them; plain `key: value` lines are left as-is.

`--color` controls when:

- **`auto` (default)** — colored whenever *something* indicates a terminal or terminal-like view is involved: an interactive local terminal, an SSH session (including a one-off `ssh host 'bo ...'` run without `-t`, via `SSH_TTY`), or VS Code's integrated terminal/Tasks/Debug Console — including over a Remote-SSH/tunnel connection, via `TERM_PROGRAM=vscode`. These are session-level signals, not per-destination checks, so **redirecting (`> file`) or piping (`| less`) still gets colored** when run inside an SSH session or VS Code, even though the immediate destination isn't a terminal itself. Color is skipped when none of those signals are present (e.g. output captured by another program via `$(...)`, or a CI pipeline), when `NO_COLOR` is set, or when `--output`/`-o` is used.
- **`always`** — colored unconditionally, including when writing to `--output`/`-o` or a pipe.
- **`never`** — never colored, overriding every other signal.

To guarantee plain, machine-readable output regardless of environment, pass `--color never`, or write to a file with `--output`/`-o` (plain unless `--color always` is also given).

## Environment variables

| Variable | Description |
|----------|-------------|
| `HTTPS_PROXY` | Route all HTTPS requests through a proxy (e.g. `http://127.0.0.1:8080`) |
| `HTTPS_PROXY_INSECURE` | Set to `true` to skip TLS verification — required when using mitmproxy |
| `NO_COLOR` | Set to any non-empty value to disable toon/csv column coloring in `--color auto` mode (same effect as `--color never`) |

## Command history and logs

Every `bo` invocation appends its full output to a daily log file under `~/.bo/log/`:

```
~/.bo/log/bo_YYYY-MM-DD.log
```

Each entry is separated by a header line that includes the timestamp and the exact command that was run:

```
=== 2026-05-18 14:30:00 bo org-users --regions us10,us20 ===
... command output ...

=== 2026-05-18 14:31:05 bo users --include sap.ids ===
... command output ...
```

The `~/.bo/log/` folder is created automatically on first use. Use it to review what was run, audit changes, or retrieve previous command output.

## Debugging with mitmproxy

[mitmproxy](https://mitmproxy.org) lets you inspect every HTTP request and response the CLI makes, which is useful for understanding the CF API or troubleshooting errors.

### Install mitmproxy (macOS)

```bash
brew install mitmproxy
```

### Install mitmproxy (Ubuntu)

```bash
pip3 install mitmproxy
```

### Intercept traffic

```bash
# Terminal 1 — start the proxy with a web UI at http://127.0.0.1:8081
mitmweb --listen-port 8080

# Terminal 2 — run any bo command through the proxy
HTTPS_PROXY=http://127.0.0.1:8080 HTTPS_PROXY_INSECURE=true bo org-users
HTTPS_PROXY=http://127.0.0.1:8080 HTTPS_PROXY_INSECURE=true bo login --regions us10,us20
```

Open `http://127.0.0.1:8081` in a browser to browse captured requests interactively.

> **Note:** `HTTPS_PROXY_INSECURE=true` disables TLS certificate verification so mitmproxy's intercepted certificate is accepted. Do not use this in production.

## Custom Command Development

`btp-open-cli` is designed to be forked and extended. The `cmd/custom/` package is the dedicated home for commands that belong to your fork — they live alongside the built-in commands, build into the same binary, and are completely invisible to upstream merges.

### How it works

All commands — built-in and custom — are registered with Cobra's root command via `cmd.RegisterCommand`. Custom commands go in `cmd/custom/`, which is a plain Go package imported by `main.go` via a blank import:

```go
import (
    "btp-open-cli/cmd"
    _ "btp-open-cli/cmd/custom" // loads any custom commands
)
```

### Adding a custom command

1. **Copy the template** that ships with the repo:

```bash
cp cmd/custom/example_custom_command.go.template cmd/custom/hello.go
```

2. **Edit the new file.** The only rule: call `cmd.RegisterCommand(...)` inside `init()`.

```go
package custom

import (
    "fmt"

    "btp-open-cli/cmd"

    "github.com/spf13/cobra"
)

func init() {
    cmd.RegisterCommand(&cobra.Command{
        Use:   "hello",
        Short: "Say hello (example custom command)",
        RunE: func(c *cobra.Command, args []string) error {
            fmt.Fprintln(c.OutOrStdout(), "Hello from a custom command!")
            return nil
        },
    })
}
```

3. **Build and run:**

```bash
go build -o bo .
./bo hello
# Hello from a custom command!
```

Your new command appears alongside all built-in commands in `./bo --help`.

### Pulling upstream changes

Because your custom files live in `cmd/custom/` and upstream only ever touches `cmd/*.go` (never `cmd/custom/`), a `git pull upstream main` will never conflict with your custom commands. Add new features, bump versions, pick up bug fixes — your commands are untouched.

### Running tests

After adding custom code, run the full test suite to confirm nothing is broken:

```bash
go test ./...
```

To run only the command-layer tests:

```bash
go test ./cmd/...
```

All tests use mocked REST API servers — no real BTP credentials or network access required.

### Tips for vibe-coding new commands

- Look at any existing command file in `cmd/` as a reference — they all follow the same pattern: one `*Cmd` variable, one `init()` that calls `rootCmd.AddCommand` (or here, `cmd.RegisterCommand`), flags declared in `init()`.
- The `--format`, `--include`/`--exclude`, `--regions`, and `--org` flags are implemented consistently across commands — copy the pattern from the closest existing command.
- For commands that need to access CF orgs, spaces, or service instances, the helpers in `cmd/` (e.g. `resolveOrgDestClient`, `makeTokenRefresher`) are available since your file is in the same module.
- Run `go vet ./...` after adding a command to catch any import or signature issues before building.

## Using `bo` as an agent skill

This repo ships [`skills/btp-open-cli/SKILL.md`](skills/btp-open-cli/SKILL.md),
a packaged skill that teaches an AI coding agent (Claude Code, Codex, Grok, or
similar) how to drive `bo` for bulk BTP administration — inventory/audit
tasks freely, plus guardrails for write commands (`create-users`,
`delete-users`, `create-org-space-users`, `delete-org-space-users`,
`create-/update-/delete-subaccount-destinations`) so an agent previews
changes, scopes orgs explicitly, and never adds `-y`/skips a confirmation
prompt on its own initiative.

The skill also knows how to fetch the `bo` binary itself if it's missing —
once installed, the agent detects your OS/arch and downloads the matching
pre-built binary from the [latest
release](https://github.com/sap-pilot/btp-open-cli/releases/latest) on its
own, rather than asking you to clone and compile the repo (or download it by
hand). Prefer to do it yourself instead? See [Installation](#installation)
above.

### Install

**Option A — `agent-skills-cli` (recommended, no repo checkout needed)**

```bash
npx agent-skills-cli add sap-pilot/btp-open-cli
```

Fetches `skills/btp-open-cli/SKILL.md` straight from this repo on GitHub and
installs it into your agent's skills folder — no need to clone
`btp-open-cli` just to pick up the skill.

**Option B — Claude Code, manual copy from a local clone**

Copy (or symlink, to track updates) the skill directory into your skills
folder. User-level makes it available in any project:

```bash
mkdir -p ~/.claude/skills
cp -r skills/btp-open-cli ~/.claude/skills/btp-open-cli
```

Or project-scoped, into a specific repo's `.claude/skills/`:

```bash
mkdir -p .claude/skills
cp -r /path/to/btp-open-cli/skills/btp-open-cli .claude/skills/btp-open-cli
```

**Codex, Grok, or other agents without a confirmed native skill format** —
the file's content (guardrails, commands, examples) is plain markdown with no
Claude Code–specific syntax, so any agent that can read a file and run shell
commands can follow it; there's just no auto-discovery to rely on. Point the
agent at the file directly, or fold its contents into whatever
instructions/system-prompt file it reads (e.g. `AGENTS.md`):

```bash
cat skills/btp-open-cli/SKILL.md >> AGENTS.md
```

### Use

Once installed, just describe the task — the agent loads the skill based on
its `description` (org/user/role-collection/destination administration via
`bo`) and follows the guardrails automatically:

```
> Export a User Access Review CSV for every prod org and summarize who has
  the "Subaccount Viewer" role.

> Bulk-create the users in new-hires.csv, but show me the preview first and
  wait for my go-ahead before actually creating anything.

> Compare destinations between our staging and prod subaccounts and tell me
  what's different — don't change anything.
```

Because the write-command guardrails are explicit in the skill (preview
first, never self-approve `-y`, treat the destination write commands as
irreversible since they have no confirmation step), an agent following it
will show you a plan and a preview before it runs anything that changes BTP
state, and will scope every command to the orgs you actually mean rather than
relying on a stale `bo orgs` session default.

## More help

Run `bo <command> --help` for full flag descriptions and usage examples for any command:

```bash
# Common
bo login --help
bo logoff --help
bo orgs --help
bo update --help
bo version --help

# CF Org
bo org-spaces --help
bo org-users --help
bo org-space-users --help
bo create-org-space-users --help
bo delete-org-space-users --help
bo apps --help

# XSUAA Users
bo users --help
bo delete-users --help
bo role-collections --help

# Destination
bo subaccount-destinations --help
bo create-subaccount-destinations --help
bo update-subaccount-destinations --help
bo delete-subaccount-destinations --help
bo space-destinations --help
bo create-space-destinations --help
bo update-space-destinations --help
bo delete-space-destinations --help

# Subaccount Automation
bo describe-subaccount --help

# Utilities
bo clear-logs --help
bo completion --help
bo count-lines --help
bo reorg-wiki-attachments --help
```
