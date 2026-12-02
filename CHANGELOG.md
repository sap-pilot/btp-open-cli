# Changelog

## v0.23.0 — 2026-12-02

### Added

- **`create-role-collections --missing-roles-option` — control what happens to a role collection with a missing role reference**

  When a role collection being created references a role that doesn't exist in the target org (no matching app name/`roleTemplateName`/`role_name`), `--missing-roles-option` now chooses what happens instead of silently sending the stale, exported `roleTemplateAppId` as-is: `i`/`ignore` (the default) drops the unresolved reference and still creates the role collection with its other, resolved role references; `s`/`skip` skips creating that role collection entirely, leaving it untouched in the target org.

## v0.22.0 — 2026-11-19

### Added

- **`sort --fields hash(field)` — compare a sensitive field without exposing it**

  Wrapping a `--fields` entry as `hash(field)` (e.g. `hash(password)`, or `hash(app_labels.commit_id)` — the inner name can be dotted too) includes that field's SHA-256 hex digest instead of its actual value, additive like a dotted entry (the real field only appears if also named plainly). Two exports' hashes match exactly when the underlying value is exactly the same and differ otherwise — everything a diff or `bo compare` report needs — without the real value ever being written anywhere. An empty/absent field hashes to an empty string rather than SHA-256('')'s own fixed hash. `--by` (explicit, or implied by `--fields`) also understands `hash(...)`, sorting by the hex digest itself.

- **New `compare` command — side-by-side HTML diff report for two (or more paired) files**

  `bo compare <file_A[,...]> <file_B[,...]> -o <report.html>` is a plain line-by-line text diff (same idea as `diff`/VS Code's compare view, and works identically whether the files are CSV, JSON, or anything else) rendered as a single, self-contained HTML page: a summary table (one row per pair, reporting identical/added/deleted/updated line counts and identical %) followed by a full side-by-side, color-coded diff view per pair (added green, deleted red, updated dark red, identical uncolored). `file_A`/`file_B` can each be a comma-separated list of several files (same length on both sides, paired up by position) to compare more than one pair of files in a single report. `--output`/`-o` is required.

- **`sort --sort-nested-fields` — sort a field's own content, not just the rows**

  Adds `--sort-nested-fields <field,...>` to `bo sort`: for each named top-level field, its own content — a `,`- or `;`-delimited list (whichever delimiter the value actually uses), or a JSON array/object (native, or JSON-encoded as a string, e.g. a CSV cell) — is sorted into a canonical order, recursing into any nested arrays/objects. Meant to run right before diffing two exports, so a tags list or label object that's merely in a different internal order on each side doesn't show up as a difference by itself. A field absent from a row, or whose content isn't a list/object, is left unchanged.

- **`apps --spaces` — narrow to specific space names**

  Adds `--spaces <name1,name2,...>` (comma-separated, exact, case-insensitive space names) to `bo apps`, same convention as the `--spaces` flag already on `service-instances`/`service-keys`/`create-service-keys`/etc. A given name matches every space with that name across every org in scope, not just the first one found — if two different orgs each have a space called `dev`, both are included. Omit it to search every accessible space, as before.

- **`orgs --select <pattern>` — switch the default org scope non-interactively**

  Selects every accessible org whose `org_name` or `org_id` matches `pattern` (a comma-separated, case-insensitive keyword list — same convention as `--include`/`--exclude`, but also checked against `org_id`), sets them as the session's default org scope, and echoes the selection — all without the interactive picker and with no TTY requirement at all, unlike `--all`. Meant for batch scripts that need to switch org scope unattended, including by exact org GUID. Applied after `--include`/`--exclude` filtering, takes precedence over `--all` when both are given, and errors out if nothing matches.

## v0.21.0 — 2026-11-18

### Added

- **Column selection, sorting, and a new `sort` utility — diff two orgs' exports to find what's missing**

  `--fields`/`--sort-by` (pick/reorder output columns; sort by one or more of them) and `--include`/`--exclude` (keyword/glob filtering) are now available on every list-style command: `apps`, `users`, `role-collections`, `roles`, `html5-apps`, `destinations`, `subaccount-destinations`, `space-destinations`, `service-keys`, `org-users`, `org-space-users`, `org-spaces`, and `spaces` (`orgs` has `--include`/`--exclude` only). Paired with the new `bo sort` command (sorts and/or narrows an existing CSV/JSON file on disk, in place or to a new file), the same column selection/order can be applied to exports from two different orgs or subaccounts, making them directly comparable with a plain `diff` — e.g. export `html5-apps` from org A and org B with the same `--fields`/`--sort-by`, then diff the two files to see exactly which apps exist in one but not the other. The same approach works for `apps`, `destinations`, `users`, `role-collections`, and `roles`.

  ```bash
  bo html5-apps --org <org-A> --fields organization_name,space_name,application_name --sort-by application_name -o a.csv
  bo html5-apps --org <org-B> --fields organization_name,space_name,application_name --sort-by application_name -o b.csv
  diff a.csv b.csv   # anything left/right-only is missing from the other org
  ```

- **`bo sort` — dotted field names reach into a nested field**

  A field name containing a dot in `--fields`/`--by` (e.g. `app_labels.commit_id`) reaches into a nested field instead of the whole thing: the named parent is read, and if its value is a JSON object — either already one, or a string holding one, exactly how a CSV cell or a JSON-encoded field carries it — the remaining segment is looked up as a key within it (several dots chain one segment at a time). The moment some segment's value isn't a JSON object, resolution stops there and that segment's own whole value is used as-is instead, so a dotted name against a plain, non-JSON value just falls back to the parent's own whole value. For `--fields`, a dotted entry adds its own new field under that exact literal name without dropping the named parent field. Lets `bo sort --fields=app_name,app_labels.commit_id` narrow/sort by one specific label out of `bo apps --include-labels`' `app_labels` object, for example.

- **`apps --include-labels` — include each app's CF metadata labels**

  Adds an `app_labels` field (object in JSON/TOON, a JSON-encoded string in the `app_labels` CSV column) with each app's current CF metadata labels — same representation as `--include-env`'s `app_env`. Fetched via one extra API call per app (`GET /v3/apps/:guid`) rather than reused from the apps listing itself, since a label set moments earlier (e.g. via `cf set-label`) isn't always reflected yet in that listing on every CF platform. Not sensitive output, unlike `app_env`.

- **New `html5-apps` command — list HTML5 Application Repository app metadata**

  Lists applications from every accessible `html5-apps-repo`/`app-host` service instance across regions/orgs/spaces, following the same discovery flow as the SAP CLI plugin's `cf html5-list`. `--from-destinations` discovers applications via subaccount-/instance-level destinations carrying `app_host_id`+`sap.cloud.service` instead — the actual metadata call always authenticates with a real CF `app-runtime` service key, never the destination's own credentials. `--no-key-option`/`--no-runtime-option` (`s/skip`, `c/create`, `t/transient`, `a/abort`) control what happens when an `app-runtime` service key or service instance is missing — including creating one automatically, and, with `transient`, cleaning it up again afterward; omitting either flag asks interactively instead (`s/c/t/a`, defaulting to `skip`), unless `-y` is given, which defaults straight to `skip` with no prompt. `--debug` prints each raw `applications/metadata` response.

- **New `destinations` command — combined subaccount- and instance-level destinations**

  Lists both subaccount-level and instance-level destinations for target org(s) in one flat result (`space_id`/`space_name`/`instance_id`/`instance_name` left empty for a subaccount-level row).

- **`space-destinations` — `--space` now optional and scans every space; gains `--output`**

  Omitting `--space` scans every accessible space across every org in scope instead of requiring exactly one; output is grouped `org -> spaces -> destinations`. `--output`/`-o` was added, with `--format` auto-detected from its extension.

- **`destinations`/`subaccount-destinations`/`space-destinations` — `--no-key-option` for a destination service instance with no service key**

  Same `s/skip`, `c/create`, `t/transient`, `a/abort` shape as `html5-apps`' own `--no-key-option` (above), for a destination service instance found with no service key: `create`/`transient` auto-create a `bo-dest-key` service key via the CF API instead of only ever offering manual `cf create-service-key` instructions. Omitting the flag asks interactively each time instead of defaulting to a fixed choice, unless `-y` is given, which defaults straight to `skip`.

- **`--format` auto-detected from `--output`'s extension, on every command that has both**

  Previously only `apps`/`html5-apps` inferred `.json`/`.csv`/`.toon` from the `--output` filename when `--format` wasn't explicitly given — now every command with both flags does.

- **`orgs` picker scrolls instead of overflowing the screen; Esc aborts**

  A list longer than the terminal no longer leaves duplicate rows behind — it now scrolls (PageUp/PageDown too), sized to the real terminal height. A lone Esc keypress now aborts the selection, same as Ctrl-C, leaving any previously saved org scope untouched.

- **`--help` — new "Common Flags" section**

  `apps`, `users`, `role-collections`, `roles`, `subaccount-destinations`, `space-destinations`, `service-keys`, `org-users`, `org-space-users`, `org-spaces`, `spaces`, `html5-apps`, and `orgs` now show `--include`/`--exclude`/`--fields`/`--sort-by` under their own "Common Flags:" section, placed above "Global Flags:" (which now also lists `--help`, alongside `--color`/`--verbose`).

### Changed

- **`subaccount-destinations`/`space-destinations`/`destinations` — `--full` removed; every property is unredacted by default**

  These three commands now always fetch and output every destination property exactly as the API returns it — including sensitive fields like `Password`, `ClientSecret`, and `ProxyPassword` — with no `--full` flag to opt in or out. Use `--fields` to narrow output to just the columns you need when you don't want credentials included in the result. See `skills/btp-open-cli/SKILL.md` for updated guidance on handling this sensitive output.

## v0.20.0 — 2026-10-28

### Added

- **`apps --include-env` and new `update-apps-env` — export and replay apps' user-provided environment variables**

  `apps --include-env` fetches and includes each app's own user-provided environment variables (the ones `cf set-env` manages — not `VCAP_SERVICES` or any other derived/system environment) as a new `app_env` field (object in JSON/TOON, a JSON-encoded string in the CSV column of the same name), via one extra API call per app; a per-app fetch failure is reported as a warning on stderr rather than aborting the command. Secret/password/key-named variables are included in full, never masked or skipped, since they're exactly what `update-apps-env` needs to recreate on a target app; the only variable always excluded is `DEPLOY_ATTRIBUTES` (deploy-tooling noise, not meaningful to replay onto another org/space). This is sensitive output — treat it the same as `service-credentials`.

  `update-apps-env <apps-env-file>` reads a JSON/TOON file in that same shape (typically `bo apps --include-env`'s own output) and creates/updates each app's environment variables — a key-level merge via the CF API, so existing keys not present in the file are left untouched. The target space and app are located by exact name (case-insensitive) within the target org — never by the file's own `app_id`/`space_id`/`org_id` — since the **source org/space recorded in the file and the target org this command writes to are not necessarily the same**: same cross-subaccount retargeting as `update-roles`/`update-role-collections` — a default org scope selected via `bo orgs` retargets every app in the file onto those org(s), discarding the file's own org assignment entirely; with no default scope, each app's own org is used. Without `-y`, a preview table is shown and `[y/N]` confirmation is required; any environment variable whose name ends in `KEY`, `SECRET`, `PASSWORD`, or `PASSWD` has its value masked as `********` in that preview, never shown in plain text.

  ```bash
  bo apps --org <org-guid> --include-env --format json -o apps-env.json
  bo update-apps-env apps-env.json -y
  ```

- **`start-apps`/`stop-apps`/`restart-apps`/`restage-apps` — `--apps <file>` to target specific apps directly**

  An optional `--apps <file>` flag targets exact apps by GUID instead of discovering them via org/space scanning: `<file>` is a CSV with the columns `region_id`, `org_name`, `space_id`, `space_name`, `app_id`, `app_name` — exactly what `bo apps --format csv` writes, so the natural way to build one is `bo apps --include STARTED --format csv -o apps.csv` (or any other `--include`/`--exclude` filter) and reuse its output here. When `--apps` is given, the previously-required `<app_name_patterns>` positional argument becomes optional (defaulting to `*`, every CSV row) and still further narrows the CSV's rows by `app_name`; `--org`, `--orgs`, `--excludeOrgs`, `--spaces`, `--space`, `--regions`, and the default org scope selected via `bo orgs` are all ignored in this mode (with a warning on stderr if any of them were also passed), since each CSV row already names its own exact region/org/space/app. The primary use case is restarting/restaging only apps that were already running — snapshot them first, then act on exactly that snapshot:

  ```bash
  bo apps --include STARTED --format csv -o started-apps.csv
  bo restage-apps --apps started-apps.csv -y
  bo restart-apps --apps started-apps.csv --strategy rolling -y
  ```

- **`roles`, `create-roles`, `update-roles`, `delete-roles` — manage XSUAA roles**

  `roles [role_name_pattern]` exports roles, including their `attributeList`, from the XSUAA Authorization API across accessible orgs (same discovery/scope flags as `role-collections`/`users`); the pattern is optional (same syntax as below — omitted or `*` exports every role). `create-roles [role_name_pattern] --roles <file>` and `update-roles [role_name_pattern] --roles <file>` take a JSON/TOON document in the same `regions -> orgs -> roles` shape `roles` writes (or hand-authored) and create or update each role — `create-roles` skips a role that already exists (HTTP 409); `update-roles` warns and skips a role that doesn't exist (HTTP 404). `<role_name_pattern>` is optional on every one of these three commands (same glob/substring/`!`-negation syntax as `delete-service-keys`): omitted or `*` applies to every role in the file, otherwise only roles matching the pattern are included. `delete-roles` additionally deletes by discovering roles across orgs in scope when `--roles` isn't given (there, `<role_name_pattern>` is required instead, since there's no file to default to "everything" from); passing `--roles <file>` instead matches roles from the file by name (bypassing `--org`/`--orgs`/`--excludeOrgs`/`--regions` — see the org-targeting bullet below for which org(s) end up getting touched). All three mutating commands show a TOON preview and require `[y/N]` confirmation unless `-y` is given.

  ```bash
  bo roles --org <org-guid> -o roles.json
  bo create-roles --roles roles.json -y              # every role in the file
  bo update-roles "Custom_*" --roles roles.json -y    # only roles matching the pattern
  bo delete-roles "Custom_*" -y                       # discovery mode
  ```

- **`create-role-collections`, `update-role-collections`, `delete-role-collections` — manage XSUAA role collections**

  Companions to the existing `role-collections` export: `create-role-collections [role_collection_name_pattern] --role-collections <file>` and `update-role-collections [role_collection_name_pattern] --role-collections <file>` take a JSON/TOON document in the same `regions -> orgs -> roleCollections` shape `role-collections` writes (its `roles` field, if present, is ignored) and create or update each role collection — same 409/404-skip behavior as the roles commands above, and the same optional `<role_collection_name_pattern>` filtering (omitted or `*` applies to every role collection in the file, otherwise only matching ones). Updating a role collection's `roleReferences` to exactly match the file (adding missing references, removing stale ones) takes one API call per changed reference, since the XSUAA API has no single full-replace call for a collection's roles. `delete-role-collections` deletes by discovery (same pattern syntax, required there since there's no file to default from) or targets exactly a `--role-collections <file>`'s contents with the pattern optional. All three show a TOON preview and require `[y/N]` confirmation unless `-y` is given.

  ```bash
  bo role-collections --org <org-guid> -o role-collections.json
  bo create-role-collections --role-collections role-collections.json -y
  bo update-role-collections "Custom_*" --role-collections role-collections.json -y
  bo delete-role-collections "Temp_*" -y
  ```

- **File-targeted write commands now always target whatever org(s) are selected via `bo orgs`, if any**

  `create-roles`/`update-roles`/`delete-roles --roles`, `create-role-collections`/`update-role-collections`/`delete-role-collections --role-collections`, and `start-apps`/`stop-apps`/`restart-apps`/`restage-apps --apps` all read their targets from a file rather than discovering them. Previously they ignored `--org`/`--orgs`/the `bo orgs` default scope entirely; now, whenever a default org scope *is* selected via `bo orgs`, it always wins over the file's own org assignment — there's no prompt or choice to make, and `--orgs`/`--org` are no longer consulted for this. Only when no default org scope is selected does the file's own org data (exactly as specified) get used, matching the original behavior. The two command families apply this differently, since only one of them can sensibly be "moved" to a different org:

  - **`create-roles`/`update-roles`/`delete-roles` and the three `role-collections` equivalents** treat the file as a role/role-collection *template*: with a `bo orgs` selection, every entry in the file is **retargeted** onto every org in that selection, discarding the file's own org assignment entirely — this lets you replicate a role (or role collection) exported from one subaccount into a *different* one just by switching your `bo orgs` selection, with no need to hand-edit the file's `org_id`/`org_name`/`region` fields.
  - **The four `--apps` commands** can't retarget — an app is bound to a specific org/space by GUID, so a `bo orgs` selection instead **filters** the CSV down to just the rows whose org is in that selection.

  Whenever a `bo orgs` selection is in effect, the confirmation preview (skipped by `-y`) names the org(s) being targeted and explains how to redirect it: press Ctrl-C, then either run `bo orgs` to pick different org(s), or run `bo orgs` and press 'c' to clear the selection so the file's own orgs are used instead.

  ```bash
  bo orgs  # select the destination subaccount, B
  bo roles --org <org-A-guid> -o roles.json  # exported from a different subaccount, A
  bo create-roles --roles roles.json -y  # role from roles.json is created in B, not A
  ```

- **`create-roles`/`update-roles`/`delete-roles` and the `role-collections` equivalents re-resolve `roleTemplateAppId` across subaccounts**

  An exported role's (or role reference's) `roleTemplateAppId` (e.g. `btp-dummy!t147007`) has a suffix after `!` that's specific to how that app happens to be registered in the subaccount it was exported from — the same app gets a *different* suffix in a different subaccount. Since the org-scope-mismatch prompt above now makes it easy to apply a roles/role-collections file to a different subaccount than it came from, every role create/update/delete now re-resolves the correct `roleTemplateAppId` for the target org by matching the app name (everything before `!`) plus `roleTemplateName` against that org's own role templates (`GET .../apps/roletemplates`) — and, for role collection references, against that org's existing roles (since a reference names a specific role, not just a template). If no match is found, the literal exported value is used as a fallback and the underlying API call surfaces whatever error (or success) that produces, so this never blocks a call that would otherwise have worked.

### Changed

- **`orgs` — `--output` skips the picker and dumps the accessible org list directly**

  Passing `--output`/`-o` no longer runs the interactive picker at all: instead of waiting for input, `bo orgs` writes the full list of accessible orgs (after `--include`/`--exclude` filtering) straight to that file, and the default org scope is left untouched — `--all` has no effect in this mode, since nothing is being selected. `--format` is now only valid together with `--output`; without a file, the command's own output is the interactive picker, not a listing one of these formats could represent, so passing `--format` alone is now an error.

  ```bash
  bo orgs --output my-orgs.csv --format csv
  bo orgs --include prod --format csv -o prod-orgs.csv
  ```

- **`apps`, `roles`, `role-collections` — `--format` auto-detected from `--output`'s extension**

  When `--format` isn't explicitly given, it's now inferred from `--output`/`-o`'s file extension instead of always defaulting to `toon`: `apps --output apps.csv` picks `csv` and `apps --output apps.json` picks `json`; `roles --output roles.json` and `role-collections --output role-collections.json` pick `json`. Passing `--format` explicitly always wins over the extension.

  ```bash
  bo apps --output apps.csv            # csv, no --format needed
  bo roles --output roles.json         # json, no --format needed
  bo roles --output roles.json --format toon   # --format still overrides
  ```

- **`role-collections` — optional `[role_collection_name_pattern]`, and no longer outputs roles**

  `role-collections` now takes an optional leading `[role_collection_name_pattern]` (same glob/substring/`!`-negation syntax as `delete-service-keys`): omitted or `*` lists every role collection as before, otherwise only matching role collections are included. The output's separate `roles` list (every role in the org, independent of any role collection) has been removed — `role-collections` now fetches and emits only role collections, one API call per org instead of two; use the new [`roles`](above) command instead to export roles themselves.

  ```bash
  bo role-collections "Custom_*"
  ```

- **Upgraded `toon-format/toon-go` to v1.0.1**

  The previous pinned commit's TOON decoder failed to parse its own encoder's output for any array nested two or more levels deep inside a list item (e.g. `regions -> orgs -> roles`, or an org's own nested `roleCollections -> roleReferences`) — exactly the shape of most of this CLI's own TOON output. v1.0.1 fixes this, which `create-roles`/`update-roles`/`delete-roles --roles` and `create-role-collections`/`update-role-collections`/`delete-role-collections --role-collections` (above) rely on to accept `--format toon` input, not just JSON.

## v0.19.0 — 2026-10-27

### Added

- **`service-instances` — list service instances across orgs and spaces**

  Lists every service instance (managed or user-provided) across `--org`/`--orgs`/`--excludeOrgs`/`bo orgs` default scope, optionally narrowed to `--spaces`/`--space` and `--service-instances` (comma-separated name patterns — glob or substring). Output is nested `region -> org -> space -> service_instances` in `--format toon` (default), `json`, or flat `csv`. Without `--full`, only instance metadata is included (guid, name, type, label, plan, tags, created_at, updated_at, last_operation_type/state); with `--full`, each **user-provided** instance's own credentials are also fetched and included (managed instances have none of their own — only their service keys do). `--output`/`-o` writes to a file instead of stdout.

  ```bash
  bo service-instances --spaces prod --service-instances "*-hdi,*-db"
  bo service-instances --full -o instances.json --format json
  ```

- **`service-keys` — list service keys across orgs and spaces**

  Lists every service key (a service credential binding of type `key`) across `--org`/`--orgs`/`--excludeOrgs`/`bo orgs` default scope, optionally narrowed to `--spaces`/`--space`, `--service-instances`, and `--service-keys` (comma-separated name patterns — glob or substring). Output is nested `region -> org -> space -> service_instance -> service_keys` in `--format toon` (default), `json`, or flat `csv`. Without `--full`, only key metadata is included (name, guid, created_at, updated_at, last_operation_type/state); with `--full`, each key's credentials are also fetched and included. `--output`/`-o` writes to a file instead of stdout.

  ```bash
  bo service-keys --spaces prod --service-keys "btp*"
  bo service-keys --full -o keys.json --format json
  ```

- **`delete-service-keys` — delete service keys by name pattern, across orgs and spaces**

  Deletes every service key (a service credential binding of type `key`, as opposed to an app binding) whose name matches `<service_key_name_patterns>` (comma-separated — glob if a pattern contains `* ? [`, otherwise substring; `*` matches every key name), across `--org`/`--orgs`/`--excludeOrgs`/`bo orgs` default scope, optionally narrowed to specific `--spaces`/`--space`. Prefixing a pattern with `!` reverses it — `!btp*` selects every key name that does *not* match `btp*` — and a key is selected if any pattern in the list, negated or not, matches. Without `-y`, every matched key is shown in a TOON preview (`org -> space -> service_instance -> service_keys`), requiring a `[y/N]` confirmation — declining aborts without deleting anything.

  ```bash
  bo delete-service-keys "btp*,temp*" -y
  bo delete-service-keys "!btp*" --orgs target-orgs.csv --spaces prod
  ```

- **`start-apps` / `stop-apps` — start or stop apps by name pattern, across orgs and spaces**

  Starts (or stops) every app whose name matches `<app_name_patterns>` (comma-separated patterns — glob or substring, `!`-negatable, same syntax as `delete-service-keys`), across `--org`/`--orgs`/`--excludeOrgs`/`bo orgs` default scope, optionally narrowed to specific `--spaces`/`--space`. Without `-y`, every matched app is shown in a TOON preview (`org -> space -> apps`, including each app's current state), requiring a `[y/N]` confirmation.

  ```bash
  bo start-apps "web-*,worker-*" -y
  bo stop-apps "!web-*" --orgs target-orgs.csv --spaces prod
  ```

- **Colorized `toon`/`csv` console output, plus a global `--color` flag**

  `spaces`, `apps`, `service-instances`, `service-keys`, `role-collections`, `users`, `org-users`, and `org-space-users` now colorize each column of their `toon` and `csv` (including `uar.csv`) output — one color per column, cycling across the row, à la the "rainbow csv" editor plugins — so wide rows stay easy to scan. A new global `--color auto|always|never` flag controls it (default `auto`): colored whenever a terminal or terminal-like view is involved — an interactive local terminal, an SSH session (even a one-off `ssh host 'bo ...'` run without `-t`), or VS Code's integrated terminal/Tasks/Debug Console, including over a Remote-SSH/tunnel connection. These are session-level signals, so **redirected (`> file`) or piped (`| less`) output is still colored** when run inside an SSH session or VS Code. Color is skipped when `NO_COLOR` is set, when none of those signals are present (plain pipes/CI), or whenever `--output`/`-o` is used — pass `--color never`, or write to a file with `--output`/`-o`, for guaranteed plain, machine-readable output.

  ```bash
  bo spaces --format csv                       # colored automatically in a terminal
  bo spaces --format csv --color never > spaces.csv
  bo spaces --format toon --color always | less -R
  ```

- **`restart-apps` / `restage-apps` — restart or restage apps by name pattern, with an optional zero-downtime `--strategy`**

  Restarts (or restages) every app whose name matches `<app_name_patterns>` (comma-separated patterns — glob or substring, `!`-negatable, same syntax as `start-apps`/`stop-apps`), across `--org`/`--orgs`/`--excludeOrgs`/`bo orgs` default scope, optionally narrowed to specific `--spaces`/`--space`. Without `-y`, every matched app is shown in a TOON preview (`org -> space -> apps`, including each app's current state), requiring a `[y/N]` confirmation. Both commands take an optional `--strategy canary|rolling|null` flag (default `null`): with `null` (or the flag omitted), `restart-apps` is CF's classic, downtime-causing stop+start, and `restage-apps` is CF's classic, downtime-causing rebuild-and-redeploy from the app's current package. With `rolling` or `canary`, both instead redeploy with zero downtime via a CF v3 Deployment — `restage-apps` additionally builds a fresh droplet from the app's current package first and polls it until staging finishes, so it takes noticeably longer per app than the other bulk app commands.

  ```bash
  bo restart-apps "web-*,worker-*" --strategy rolling -y
  bo restage-apps "!web-*" --orgs target-orgs.csv --spaces prod --strategy canary
  ```

## v0.18.0 — 2026-10-26

### Added

- **`create-service-keys` — create or update service keys across orgs and spaces**

  Creates a service key of a given name for every managed service instance matching `--service-instances` (comma-separated name patterns — glob if a pattern contains `* ? [`, otherwise substring), across `--org`/`--orgs`/`--excludeOrgs`/`bo orgs` default scope, optionally narrowed to specific `--spaces` (comma-separated, exact names). Without `-y`, a TOON preview (`org -> space -> service_instances`) is shown first; if any matched instance already has a key with that name, you're asked to `[u]pdate` existing (delete + recreate), `[c]reate` new keys only (skip the conflicting ones — same as `--create-new-keys-only`), or `[a]bort`. `-y` without `--create-new-keys-only` defaults a conflict to `update` with no prompt. Each created/updated key's credentials are fetched and written as a flat JSON array to `--output`/`-o` (or stdout): `[{org, space, instance_name, instance_guid, label, plan, tags, binding_guid, binding_name, credentials}]`.

  ```bash
  bo create-service-keys mykey --service-instances "*-hdi,*-db" -y -o keys.json
  bo create-service-keys mykey --orgs target-orgs.csv --spaces prod --create-new-keys-only
  ```

- **`create-ups` — `--tags` override, and `--space` is now optional**

  `--tags` takes a comma-separated list applied to every created/updated service, overriding each entry's own `tags` field from the input file. `--space` is no longer required — if omitted, each entry is targeted at the space named by its own `space` field in the input file instead of one space broadcast to everything, so a single file can spread its entries across several spaces; review/correct each entry's `space` field first, since a name that matches nothing in scope is silently skipped rather than an error. Entries from `create-service-keys`' JSON output (which has no `name` field) are now also accepted — `instance_name` is used as the service name when `name` is absent.

  ```bash
  bo create-ups hana-creds.json --postfix -ups --tags hana,database,relational
  ```

- **`delete-service-instances` — delete service instances (and their bindings/keys) by name pattern, across orgs and spaces**

  Deletes every service instance (managed or user-provided) whose name matches `<service_instance_name_patterns>` (comma-separated — glob if a pattern contains `* ? [`, otherwise substring), across `--org`/`--orgs`/`--excludeOrgs`/`bo orgs` default scope, optionally narrowed to specific `--spaces`/`--space` (comma-separated, exact names; the two combine if both are given). Every existing service credential binding and key on a matched instance is deleted first, since CF refuses to delete an instance that still has any. Without `-y`, a TOON preview (`org -> space -> service_instances`, including a bindings-to-delete count per instance) is shown first, requiring a `[y/N]` confirmation — declining aborts the whole command without deleting anything.

  ```bash
  bo delete-service-instances "*-ups,tmp-*" -y
  bo delete-service-instances "*-ups" --orgs target-orgs.csv --spaces prod
  ```

## v0.17.0 — 2026-10-22

### Changed

- **Bumped Go to 1.27.3** (latest release) to pick up upstream security fixes from the latest point release. No behavior change.

## v0.16.0 — 2026-10-06

### Added

- **`service-credentials` — extract VCAP_SERVICES credentials across orgs**

  Looks through apps across one or more regions and orgs, fetches each matching app's bound service credentials from `VCAP_SERVICES` (via its system environment variables), and outputs them as a flat JSON array — one entry per service binding, with `org` and `space` added into each entry. Narrow the match set with `--spaces` (comma-separated, exact space names), `--apps` (comma-separated name patterns — glob if a pattern contains `* ? [`, otherwise substring), and `--services` (comma-separated keywords matched against each binding's label or name). Uses the same `--org`/`--orgs`/`--excludeOrgs`/`bo orgs` default-scope resolution as `apps`. Apps that can't be read (insufficient role) are reported as warnings and skipped rather than aborting the whole run.

  ```bash
  bo service-credentials --spaces prod --apps "*-srv,*-app" --services hana,xsuaa -o creds.json
  ```

- **`create-ups` — create user-provided services from a service-credentials.json file**

  Takes the JSON array produced by `service-credentials` and creates (or updates) a user-provided service instance per entry, in a named `--space` broadcast across every org in scope (`--org`/`--orgs`/`--excludeOrgs`/`bo orgs` default scope) — the file's own `org`/`space` fields are informational only and don't affect targeting. `--postfix` appends a suffix to each service's name; `--include`/`--exclude` filter entries by label/name (comma-separated keywords). A preview table (`org, space, service-name, label, plan`) is always shown first, requiring confirmation unless `-y` (declining aborts everything); services that already exist get a second, independent overwrite confirmation, also skipped by `-y` — declining *that* one just skips the overwrites and still creates whichever services are brand new, rather than aborting the whole run.

  ```bash
  bo service-credentials --org <org-guid> --spaces prod --services hana -o hana-creds.json
  bo create-ups hana-creds.json --orgs target-orgs.csv --space prod --postfix -ups
  ```

- **`spaces` — list spaces in the currently selected or specified orgs**

  The org-scoped counterpart to `org-spaces`: lists spaces (TOON by default — `org(org_name,org_id)->space(space_name,space_id)`, or `--format json|csv`) restricted to `--org`/`--orgs`/`--excludeOrgs`, or the default scope selected via `bo orgs` if none of those is given, instead of every accessible org. Supports the same `--include`/`--exclude`/`--output` conventions as `apps`/`service-credentials`.

  ```bash
  bo spaces
  bo spaces --orgs target-orgs.csv --include prod --format csv -o spaces.csv
  ```

## v0.15.0 — 2026-09-18

### Added

- **`skills/btp-open-cli/SKILL.md` — agent skill for bulk BTP administration**

  A packaged skill that teaches an AI coding agent (Claude Code, Codex, Grok, or similar) how to drive `bo` safely and non-interactively: read commands are free to run, while write commands (`create-users`, `delete-users`, `create-org-space-users`, `delete-org-space-users`, and the `subaccount-destinations` create/update/delete trio, which has no confirmation step at all) come with explicit guardrails — preview first, never self-approve `-y`, scope orgs explicitly instead of trusting a stale `bo orgs` session default, and redirect stdin on anything that might otherwise hang on a prompt it can't answer. The skill also knows how to bootstrap `bo` itself from the latest GitHub release if it's missing, and how to complete `bo login` (including SSO, see below) without a human needing to babysit the terminal.

  Install via `npx agent-skills-cli add sap-pilot/btp-open-cli`, or copy `skills/btp-open-cli` into `~/.claude/skills` (or a project's `.claude/skills`) manually; see the README's "Using `bo` as an agent skill" section.

- **`bo login --sso ... --passcode <codes>` — non-interactive SSO login**

  `--sso` previously always blocked on a masked, terminal-only "Passcode>" prompt per region — something an agent driving `bo` from a non-interactive shell can't answer. `--passcode` accepts one or more one-time passcodes, comma-separated in the same order as `--regions`/`--region`, and skips the prompt entirely:

  ```bash
  # 1. Print each region's passcode URL and exit (stdin closed, so it fails
  #    fast at the prompt instead of hanging)
  bo login --sso --regions us10,eu10 < /dev/null

  # 2. A human opens each URL in a browser and hands back the resulting code
  # 3. Finish the login with both codes, non-interactively
  bo login --sso --regions us10,eu10 --passcode <code-for-us10>,<code-for-eu10>
  ```

- **`bo update --list`/`-l` — list all available releases**

  Prints every published release from GitHub (tag, publish date, and whether it's a pre-release or the currently running version) so you can pick one before running `bo update <tag>` — the same mechanism `bo update <tag>` already used to install a specific release also works to downgrade to an older one.

  ```bash
  bo update --list
  bo update v0.14.0   # update or downgrade to a specific release
  ```

## v0.14.0 — 2026-09-17

### Added

- **`bo orgs` — interactive default org scope for session commands**

  `bo orgs` now shows a numbered checkbox picker (arrow keys or digit-jump to move, space to toggle, `a` to select all, `c` to clear, enter to confirm) and saves the selection as a session-scoped default scope, cleared on `login`/`logoff`. `org-users`, `org-space-users`, `apps`, `users`, `role-collections`, `subaccount-destinations` (including its `create`/`update`/`delete` variants), and `describe-subaccount` use this default scope whenever `--org`/`--orgs` is omitted, and point you at `bo orgs` if none has been set yet — they no longer prompt interactively themselves. The destination write commands also gained `--orgs` support and now apply to multiple target orgs like the read commands. All of the above gained an `--output`/`-o` flag, since the interactive picker owns stdout and shell `>` redirection doesn't work for them. `bo orgs`'s own output columns are now ordered `region,org_name,org_id` to match the picker; `--orgs`/`--excludeOrgs` CSV parsing accepts either column order. Re-running `bo orgs` within the same session now pre-checks whatever is currently selected in the picker, so you can tweak the scope instead of starting from scratch — only `login`/`logoff` clear it.

- **`--format uar.csv` for `users` and `org-space-users` — User Access Review exports**

  `users --format uar.csv` produces one row per role-collection membership (columns: `Role Collection,Description,Role Collection Members,Origin,Subaccount ID`); `org-space-users --format uar.csv` produces one row per org/space membership (columns: `Space/Org ID,Space/Org Name,Group Type,Member,Role`).

- **`count-lines [<folder>]` — count total lines of source code**

  Walks `<folder>` (default: current folder) and reports the number of lines in
  every source code file, broken down by file extension, with a `TOTAL` row.

  ```bash
  bo count-lines
  bo count-lines internal
  ```

  - The `.git` directory is always skipped.
  - If a `.gitignore` file is present at the root of `<folder>`, its rules are
    honoured and matching files and directories are excluded from the count. A
    common subset of the gitignore syntax is supported: comments, negation with
    `!`, directory-only patterns, anchored patterns, and the `*`, `?` and `**`
    wildcards.
  - Only files with a recognised source code extension (or a well-known name such
    as `Makefile` or `Dockerfile`) are counted; everything else is ignored.
  - Machine-generated lock files (`package-lock.json`) are always ignored, even
    though `.json` is otherwise a counted extension.
  - A trailing line without a newline is counted; a completely empty file counts
    as zero lines.

### Changed

- **`--filter` removed — replaced everywhere by `--include`/`--exclude`**

  The `--filter` flag (a single-pattern filter) has been removed from `users`, `org-users`, `org-space-users`, `apps`, `space-destinations`, and `subaccount-destinations`; it was strictly subsumed by `--include`/`--exclude` (a single `--include` keyword behaves identically to the old `--filter`). `apps`, `space-destinations`, and `subaccount-destinations` gain `--include`/`--exclude` for the first time as part of this change — the destination commands keep `--filter`'s glob-pattern support (`API*PP`) per keyword, in addition to plain substrings.

  ```bash
  bo apps --include STARTED,STOPPED
  bo space-destinations --space <space-guid> --include "API*PP"
  bo subaccount-destinations --org <org-guid> --exclude sandbox,test
  ```

- **`--include`/`--exclude` now accept a comma-separated list of keywords**

  `orgs`, `users`, `create-users`, `delete-users`, `org-users`, `org-space-users`, `create-org-space-users`, and `delete-org-space-users` all now support `--include=keyword1,keyword2,...` and `--exclude=keyword1,keyword2,...`. A row/user/org is included or excluded if **any** of its matched fields contains **any** of the given keywords (case-insensitive substring match). `org-users` and `org-space-users` previously had no `--include`/`--exclude` at all (only `--filter`); the other commands already had single-pattern `--include`/`--exclude`, which still work unchanged since a single keyword with no comma behaves exactly as before. `org-spaces` shares the same underlying matching and picks up the multi-keyword support too.

  ```bash
  bo users --include sap.ids,sap.custom
  bo org-users --exclude sap.default,uaa
  bo orgs --all --include prod,staging --format csv -o target-orgs.csv
  ```

## v0.13 — 2026-07-09

### Added

- **`--include <pattern>` and `--exclude <pattern>` flags for `orgs` and `org-spaces`**

  Both flags perform a case-insensitive substring match and filter the output before it is printed.

  - `orgs`: matches against `org_name`. Orgs that don't pass the filter are omitted.
  - `org-spaces`: matches against `org_name` OR `space_name`. Spaces that don't pass the filter are omitted; orgs with no remaining spaces are omitted entirely.

  ```bash
  bo orgs --include prod
  bo orgs --exclude sandbox
  bo org-spaces --include prod   # keeps spaces in prod orgs AND spaces named prod*
  bo org-spaces --exclude dev    # removes dev spaces and spaces in dev orgs
  ```

- **`--exclude <pattern>` and `--include <pattern>` flags for `create-users`, `delete-users`, `create-org-space-users`, and `delete-org-space-users`**

  Both flags perform a case-insensitive substring match against the relevant user fields and are applied before the preview and before any changes are made. When both are provided, `--include` is evaluated first, then `--exclude`.

  Matched fields per command:
  - `create-users` / `delete-users`: `user_name`, `email`, `groups` (and `user_id` for `delete-users`)
  - `create-org-space-users` / `delete-org-space-users`: `cfuser_name`, `cfuser_origin`, `cfuser_roles`

  Example use cases:
  ```bash
  # Only delete users from a specific custom origin
  bo delete-users users.csv --include sap.custom -y

  # Skip technical/service accounts that share a known origin
  bo delete-users users.csv --exclude sap.default -y

  # Combine: only process sap.custom users, but exclude a specific one
  bo create-org-space-users org-space-users.csv --include sap.custom --exclude alice@example.com -y
  ```

### Fixed

- **`create-users` — case-insensitive email+origin used to match existing users**

  XSUAA lowercases `userName` on creation (`JOHN@example.com` → `john@example.com`), so the pre-fetched user cache was previously keyed by raw CSV `userName`, causing a case mismatch and cache miss for any user whose name contained uppercase characters. The cache is now keyed by **lower-cased primary email + origin**, and the CSV lookup uses **lower-cased CSV email + origin**. This ensures existing users are correctly recognised regardless of case, eliminating the cascade of spurious `member_already_exists` 409 errors.

- **`create-users` — pre-fetch existing users and role-collection assignments to eliminate duplicate-create/assign 409 errors**

  Before processing the CSV, the command now calls `ListUsers` once per XSUAA endpoint to retrieve all current users together with their group memberships. During the main loop:

  - If a user is already present (matched by `userName` + `origin`), `CreateUser` is skipped entirely — no HTTP 409 is generated.
  - If a role collection is already assigned to the user (matched by group ID from the pre-fetched membership list), `AddGroupMember` is skipped entirely — no `member_already_exists` 409 is generated.

  The command is now idempotent: re-running it against the same CSV is silent for entries that already exist and only emits output for net-new users and assignments.

  If `ListUsers` fails (e.g. transient network error), the pre-fetch is skipped for that endpoint and the original create/assign path is used as a fallback (409 errors may reappear).

- **`create-users`, `delete-users` — XSUAA API rate limit (HTTP 429) handled with automatic retry**

  All XSUAA SCIM calls (`CreateUser`, `DeleteUser`, `AddGroupMember`, `FindUserID`, `ListUsers`, `ListGroupIDs`, and related lookups) now retry automatically when the XSUAA service returns HTTP 429 Too Many Requests. Up to 5 retries are attempted. If the response includes a `Retry-After` header (seconds or HTTP-date), that delay is respected exactly; otherwise randomised exponential backoff starting at 2 s is used, capped at 60 s. The context is respected during waits, so Ctrl-C cancels immediately. A warning is logged at each retry:

  ```
  WARN  XSUAA rate limit hit; retrying  attempt=1 wait=2.1s
  ```

  The CF API calls made by `create-org-space-users` and `delete-org-space-users` already had equivalent retry logic.

- **`create-users` — cross-origin conflict reported as missing user**

  XSUAA enforces `userName` uniqueness globally across all origins. Previously, when a user such as `alice@example.com` already existed with origin `sap.ids` and `create-users` attempted to create them with origin `sap.custom`, XSUAA returned HTTP 409 ("already exists"). The command then tried to look up the user by `(userName, origin=sap.custom)`, found nothing, and printed a confusing "could not find user ID" error.

  The command now detects this cross-origin conflict: when a 409 occurs and the requested `(userName, origin)` pair is not found, it performs a fallback lookup by `userName` only. If a user is found under a different origin the output clearly reports the actual origin:

  ```
  ! [eu20] my-org / alice@example.com: user already exists with origin "sap.ids" (expected "sap.custom") — skipping
  ```

### Changed

- **`create-org-space-users` and `delete-org-space-users` — CSV file is now a positional argument**

  The `--users` flag has been replaced by a positional argument:

  ```bash
  bo create-org-space-users <org-space-users.csv> [flags]
  bo delete-org-space-users <org-space-users.csv> [flags]
  ```

  All other flags (`--orgs`, `--excludeOrgs`, `--regions`, `-y`) are unchanged.

  **Breaking change:** `--users <file>` is no longer accepted; pass the CSV path directly as the first argument.

## v0.12 — 2026-07-08

### Changed

- **`delete-users` — reworked as `bo delete-users <users.csv>`**

  The command now takes the CSV as a positional argument instead of `--users`. The `--regions`, `--orgs`, `--excludeOrgs`, and `--no-prompt` flags have been removed — targeting is fully driven by the CSV itself.

  The CSV must contain at least the columns `region`, `org_id`, and `user_id`; extra columns are ignored. This makes the output of `bo users --format csv` directly usable as input:

  ```bash
  bo users --format csv > users.csv
  bo delete-users users.csv
  ```

  Users are deleted by XSUAA user GUID (`user_id`) scoped to the exact org. CF API URLs and org filters are derived from the CSV rows — only orgs that appear in the CSV have their XSUAA tokens resolved.

  **Breaking changes:**
  - The previous `origin,userName` CSV format is no longer accepted.
  - `--users` flag replaced by a positional argument.
  - `--regions`, `--orgs`, `--excludeOrgs`, and `--no-prompt` flags removed.

- **`create-users` — new command to provision XSUAA users and assign role collections**

  ```
  bo create-users <users.csv> [-y]
  ```

  The CSV must contain at least the columns `region`, `org_id`, `user_origin`, `user_name`, `email`, and `groups` (semicolon-separated role collection names). Extra columns are ignored, so the output of `bo users --format csv` is accepted directly.

  For each org, XSUAA tokens are resolved via the `apiaccess` service key (same mechanism as `delete-users`). Users are created via the SCIM API (`POST /Users`); if a user already exists (HTTP 409), creation is skipped and role collection assignment still proceeds. Role collections are assigned via `PUT /sap/rest/authorization/v2/rolecollections/{name}/users`.

- **`users` — `userName` column renamed to `user_name`**

  The `userName` field in TOON, JSON, and CSV output (and the corresponding `--fields`/`--excludeFields` key) has been renamed to `user_name` for consistency with all other underscore-separated column names.

  **Breaking change:** scripts or pipelines referencing the `userName` key must be updated to `user_name`.

## v0.11 — 2026-06-15

### Changed

- **`create-org-space-users` — broadcast semantics and flexible CSV input**

  Two `--users` CSV formats are now accepted:

  **Simple 3-column format** (broadcast — no targeting info):
  ```
  cfuser_name,cfuser_origin,cfuser_roles
  alice@example.com,sap.ids,organization_manager;space_developer
  ```

  **Full 9-column format** (produced by `bo org-space-users --format csv`):
  ```
  region,org_id,org_name,space_id,space_name,cfuser_id,cfuser_name,cfuser_origin,cfuser_roles
  ```

  When region, org_id, or space_id are empty (or when using the 3-column format), the command applies broadcast semantics:
  - Empty `region` → target all active CF regions stored in credentials.
  - Empty `org_id` → discover and target all accessible CF orgs (filtered by `--orgs` / `--excludeOrgs`).
  - Empty `space_id` + empty `space_name` → target all spaces in each resolved org (for `space_*` roles).
  - Empty `space_id` + non-empty `space_name` → match spaces by name across each resolved org.

  Roles are split by prefix: `organization_*` roles → org level; `space_*` roles → space level.

  The `--regions` flag also restricts which active API URLs are targeted for broadcast rows (not only which CSV rows to include).

- **`delete-org-space-users` — broadcast semantics and flexible CSV input**

  Same two CSV formats and broadcast semantics as `create-org-space-users` above.

  Additional behaviour:
  - When `cfuser_id` is non-empty in the CSV, the stored GUID is used directly and the CF user lookup (`GET /v3/users`) is skipped — useful for large-scale operations.
  - The `cfuser_roles` column drives scope targeting: `organization_*` → delete from org; `space_*` → delete from spaces. All roles the user holds at each targeted scope are removed (not only those listed in `cfuser_roles`).
  - The 5-second CF async processing pause only occurs when both space-level and org-level rows are present in the same run (previously it always ran).

### Fixed

- **Confirmation prompt ordering** — `[y/N]` prompts in `create-org-space-users`, `delete-org-space-users`, `delete-users`, `clear-logs`, and `update` were written to `stderr` while the preceding preview output was written to `stdout`. Because the two file descriptors can interleave on the terminal, the prompt sometimes appeared before the preview it referred to. All prompts now write to `stdout`, guaranteeing correct ordering.

### Changed

- **`org-space-users --format csv` — updated column layout** (v0.11 prep, landed in previous commit)

  The `scope` column has been removed; `scope_id` and `scope_name` have been renamed to `space_id` and `space_name`. Org-level rows emit empty strings for `space_id` and `space_name`.

  New header: `region,org_id,org_name,space_id,space_name,cfuser_id,cfuser_name,cfuser_origin,cfuser_roles`

  This CSV is now directly usable as input for `create-org-space-users` and `delete-org-space-users`.

## v0.10 — 2026-05-28

### Changed

- **`orgs` — added `--format` flag** supporting `toon` (default), `json`, and `csv` output:
  - `--format toon` — new default; compact TOON output with structure `regions:[{region, orgs:[{org_id, org_name}]}]`
  - `--format json` — indented JSON document with the same `regions → orgs` hierarchy
  - `--format csv` — flat CSV with header `region,org_id,org_name`; same format as before and still compatible with the `--orgs` / `--excludeOrgs` flags of other commands (e.g. `bo orgs --format csv > my-orgs.csv`)
  - **Breaking:** the default output changed from CSV to TOON; scripts relying on `bo orgs` producing CSV must add `--format csv`

### Fixed

- **`*-destinations` commands — "incomplete credentials" resolved for newer destination service key format**: the destination service broker now wraps OAuth credentials inside a `"uaa"` sub-object rather than exposing them at the top level of the `credentials` JSON:

  ```json
  {
    "credentials": {
      "uaa": {
        "clientid": "...",
        "clientsecret": "...",
        "url": "https://<tenant>.authentication.<region>.hana.ondemand.com",
        "uri": "https://destination-configuration.cfapps.<region>.hana.ondemand.com"
      },
      "content_endpoint": "..."
    }
  }
  ```

  `destCredentialsFromDetails` (introduced in the previous fix) was reading from the flat top-level map only, so `clientid` and all other fields appeared empty. Fixed by checking for the `"uaa"` sub-object first and falling back to the flat map for older key formats. Additional `uri` fallbacks (`endpoints["destination"]`, top-level `"uri"`) are retained for other edge cases. The improved warning message now names the first missing field to aid diagnosis if the fallback also fails.

  **Security note:** service key credentials (`clientid`, `clientsecret`) are read from CF on demand, used to obtain an access token, then discarded — they are never written to `~/.bo/credentials.json`. Only the access token (plus `tokenURL` and `uri`) is cached locally and reused or refreshed on subsequent calls.

## v0.9 — 2026-05-28

### Changed

- **`upgrade` command renamed to `update`** — the command name is now `bo update` (was `bo upgrade`); all internal messages updated accordingly ("Update complete." etc.)

- **`update` — optional `[release]` argument for pinned downloads**: when a release tag is passed (e.g. `bo update v0.9`), the binary is downloaded directly from `https://github.com/sap-pilot/btp-open-cli/releases/download/{release}/bo-{os}-{arch}` without calling the GitHub API or comparing versions; useful for pinning to a specific version or rolling back. When no argument is given, the existing behaviour is preserved: latest release is fetched from the GitHub API, compared to the running version, and the download is skipped if already up to date.

- **Command groups in `bo --help` and README** — commands are now organised into six named groups in both the CLI help output (via Cobra's `AddGroup` / `GroupID` API) and the README Built-in Commands section:
  - **Common** — `login`, `logoff`, `update`, `version`
  - **CF Org** — `orgs`, `org-spaces`, `org-users`, `org-space-users`, `create-org-space-users`, `delete-org-space-users`, `apps`
  - **XSUAA Users** — `users`, `delete-users`, `role-collections`
  - **Destination** — `subaccount-destinations`, `create-subaccount-destinations`, `update-subaccount-destinations`, `delete-subaccount-destinations`, `space-destinations`, `create-space-destinations`, `update-space-destinations`, `delete-space-destinations`
  - **Subaccount Automation** — `describe-subaccount`
  - **Utilities** — `clear-logs`, `completion`, `reorg-wiki-attachments`
  - README: Built-in Commands flat table replaced by per-group sub-tables; `completion` command added to Utilities; "More help" block reorganised by group

## v0.8 — 2026-05-28

### Added

- **Custom command development support** — forks of the repository can now add project-specific commands to `cmd/custom/` without ever touching an upstream file, eliminating merge conflicts when pulling upstream changes:
  - `cmd.RegisterCommand(c *cobra.Command)` exported from `cmd/root.go` — the only function a custom command needs to call; wraps the unexported `rootCmd.AddCommand`
  - `cmd/custom/doc.go` — committed package stub; documents the registration pattern
  - `cmd/custom/example_custom_command.go.template` — copy-paste starting point (`cp …template mycommand.go`); not compiled by Go (`.template` extension)
  - `main.go` blank-imports `btp-open-cli/cmd/custom` so all `init()` functions in the package are executed at startup
  - README: new **Custom Command Development** section (after Installation) with step-by-step instructions, sample code, and tips for vibe-coding new commands
  - README: **Commands** section renamed to **Built-in Commands**

### Changed

- **`users` — added `--format` flag** supporting `toon` (default), `json`, and `csv` output:
  - `--format toon` — existing TOON output (unchanged default)
  - `--format json` — indented JSON document with the same `regions → orgs → users` hierarchy
  - `--format csv` — flat CSV with one row per user; columns: `region,org_id,org_name,user_id,user_externalId,user_origin,userName,email,lastLogonTime,groups`; `--fields`/`--excludeFields` filtering still applies (excluded fields appear as empty columns)
  - Added `json` struct tags to all output types (`usrOutDoc`, `usrOutRegion`, `usrOutOrg`, `usrOutUser`)

- **`org-users`, `org-space-users` — added `--org` and `--orgs` flags for org filtering**:
  - `--org <guid>` — restrict output to a single org by exact GUID; orgs in all scanned regions that do not match are skipped
  - `--orgs <path>` — path to a CSV file (`region,org_id,org_name`) listing the orgs to include; same format used by `create-org-space-users`, `delete-org-space-users`, `apps`, `users`, `delete-users`, and `role-collections`
  - Both flags are optional and can be combined; when neither is supplied all accessible orgs are listed (existing behaviour)
  - Only matching orgs are fetched — org user and role API calls are skipped for filtered-out orgs, reducing unnecessary API traffic

### Fixed

- **`login` / re-authentication — Ctrl-C now aborts password and passcode prompts immediately**: `term.ReadPassword` retries `EINTR` internally, so pressing Ctrl-C at a `Password>` or `Passcode>` prompt had no effect — the prompt remained blocked indefinitely. All four call sites (`Password>` and `Passcode>` in both the initial `login` flow and the interactive re-authentication flow) are replaced with `readPasswordCtx`, which runs `term.ReadPassword` in a background goroutine and selects on its result channel vs `ctx.Done()`. `term.ReadPassword` keeps `ISIG` enabled so Ctrl-C is still delivered as `SIGINT`; `signal.NotifyContext` captures that signal and cancels the context; the select detects cancellation immediately and returns `context.Canceled`. The terminal is restored at once so the `Aborted.` message prints correctly.

- **`login --sso` — passcode URL and prompt no longer appear misaligned (shifted right)**: the initial `readPasswordCtx` implementation used `term.MakeRaw`, which disables `OPOST` (output post-processing) on the tty device. Because stdin and stdout share the same terminal device, `OPOST` was disabled for stdout too — `\n` stopped translating to `\r\n`, so every output line after the first `term.MakeRaw` call started at the column where the previous line ended rather than column 0. Fixed by rewriting `readPasswordCtx` to use the goroutine + `select` approach described above: `term.ReadPassword` only disables echo and never touches `OPOST`, so output alignment is preserved throughout.

## v0.7 — 2026-05-27

### Added

- **`subaccount-destinations`** — list subaccount-level destinations (`GET /v1/subaccountDestinations`) using any destination service instance found in any space of the target org (`--org`)
  - `--full`: all non-sensitive destination properties as a flat object (default: Name, URL, sap-client only)
  - `--filter <string|glob>`: case-insensitive substring or glob pattern matched against any destination property key or value; applied before field trimming
  - `--format toon|json|csv` (csv not supported with `--full`); CSV columns: `org_name,destination_name,destination_url,destination_sap_client`
  - `--no-prompt`: skip interactive prompts — fail immediately if no destination service instance or key is found
  - TOON output: `{org_id, org_name, destinations: [{Name, URL, sap-client}]}`; with `--full` destinations include all non-sensitive properties

- **`create-subaccount-destinations`** — POST a JSON array to `POST /v1/subaccountDestinations` via a destination service instance in the target org
  - `--org` (required): org GUID or name substring
  - `--destinations` (required): path to JSON file (array of destination objects)
  - `--no-prompt`, `--regions` flags

- **`update-subaccount-destinations`** — PUT a JSON array to `PUT /v1/subaccountDestinations` via a destination service instance in the target org; existing destinations with matching names are overwritten, others unchanged
  - Same flags as `create-subaccount-destinations`

- **`delete-subaccount-destinations`** — delete named destinations via `DELETE /v1/subaccountDestinations/{name}` for each `Name` in the JSON file; non-existent destinations are silently ignored (idempotent)
  - Same flags as `create-subaccount-destinations`

- **`org-spaces`** — new command to list all accessible CF organizations and their spaces
  - Fetches orgs and all spaces per region in parallel (one batched `GET /v3/spaces?per_page=5000` per region rather than one per org)
  - TOON output (default): `{regions:[{region, orgs:[{org_id, org_name, spaces:[{space_id, space_name}]}]}]}`
  - JSON output: `--format json`
  - CSV output: `--format csv` — columns `region,org_id,org_name,space_id,space_name`; one row per space; `region`, `org_id`, `org_name` are repeated for each space of the same org; orgs with no spaces are omitted
  - Spaces within each org are sorted alphabetically by name

- **`clear-logs`** — new command to delete all daily log files under `~/.bo/log/`
  - Shows a count and asks `Proceed? [y/N]` before deleting
  - `-y` skips the confirmation prompt

### Fixed

- **`users`, `role-collections` — `--org` flag ignored during XSUAA discovery**
  - Previously both commands called `resolveXsuaaClients` across all regions first, then applied the `--org` filter to the returned client list. This caused every region to be scanned for XSUAA instances even when the target org was known (e.g. specifying an eu20 org GUID would still scan and prompt on us20 orgs).
  - `users`: `--org` (GUID) is now folded into the `includeOrgs` filter passed to `resolveXsuaaClients` before the call, so only the matching org is processed. Returns an explicit error if the org GUID is not found in any accessible region.
  - `role-collections`: `--org` (GUID or case-insensitive name substring) now triggers a lightweight org pre-scan across all regions, resolves matching org GUIDs, then passes them as `includeOrgs` to `resolveXsuaaClients`. Returns an explicit error if no matching org is found.

### Changed

- **`users`, `delete-users`, `role-collections`, `describe-subaccount` — XSUAA credential handling rewritten**
  - Previously each command looked for a hardcoded service instance (`btp-xsuaa`) and service key (`btp-open-cli-sk`) in a hardcoded `util` space and offered to create them if missing
  - Now each command searches **all spaces** in the target org for any `xsuaa` service instance with the `apiaccess` plan, and uses the **first available service key** — no hardcoded names, no service creation
  - If no instance or key is found, the command prints CF CLI instructions (`cf create-service xsuaa apiaccess <name>` / `cf create-service-key`) and prompts the user to create them manually, then retries once on Enter; Ctrl-C skips the org
  - **`--no-prompt`** flag — skip the interactive prompt entirely; orgs without a service instance or key are silently skipped
  - **XSUAA service key credentials are no longer stored locally.** Only the access token (plus APIURL and expiry) is cached in `~/.bo/credentials.json` under `org_xsuaa[orgGUID]`. Client ID, client secret, and token URL are fetched from CF on demand each time a token refresh is needed and discarded immediately after.
  - `-y` / `--yes` flag removed from `users`, `role-collections`, and `describe-subaccount` (it was only used to skip service/key creation confirmation, which no longer happens); `-y` is retained in `delete-users` for the user deletion confirmation prompt

- **`get-space-destinations` renamed to `space-destinations`**; output and flags reworked:
  - Replaced `--all` flag with `--full`: without `--full` only `Name`, `URL`, and `sap-client` are shown per destination; with `--full` all non-sensitive destination properties are emitted as a flat object
  - Default and JSON output (without `--full`): `{space_id, space_name, destination_service_instances:[{destination_service_id, destination_service_name, destinations:[{Name, URL, sap-client}]}]}`
  - Added `--format csv` (without `--full`): flat CSV with columns `space_name,destination_service_name,destination_name,destination_url,destination_sap_client` — one row per destination; CSV is not supported with `--full`
  - Added `--filter <string|pattern>`: case-insensitive substring or glob pattern (e.g. `MDG`, `API*PP`) matched against every destination property key and value; only matching destinations are included; filter is applied to the full raw property set before any field trimming

- **`space-destinations`/`create-space-destinations`/`update-space-destinations`/`delete-space-destinations` — destination service key credentials no longer stored locally**
  - Previously the destination service `clientId`, `clientSecret`, `tokenURL`, and `URI` were all cached in `~/.bo/credentials.json` under `space_dest_services`
  - Now only the access token, `tokenURL`, and `URI` are persisted; `clientId` and `clientSecret` are fetched from CF on demand whenever a new token is needed and discarded immediately after — they never touch the local disk
  - Token refresh behaviour (60-second expiry window) and the no-key interactive prompt are unchanged

- **`space-destinations`, `subaccount-destinations` — `--full` now returns all properties without any redaction**: the response is forwarded exactly as the destination service API provides it, including sensitive fields such as `Password`, `ClientSecret`, and `ProxyPassword`; previously the help text incorrectly said "non-sensitive properties" — the `Long` description, flag help, and README have been updated to reflect the actual behaviour

- **`create-space-destinations`, `update-space-destinations`, `create-subaccount-destinations`, `update-subaccount-destinations`** — success output changed from a generic `done` to per-destination lines (`created: {name}` / `updated: {name}`), consistent with the `deleted: {name}` output of the delete commands; when the destination service returns a bulk response (HTTP 207), per-item status is used; otherwise the names from the input file are used

- **`delete-space-destinations`, `delete-subaccount-destinations`** — output now correctly distinguishes between a destination that was actually deleted (`deleted: {name}`) and one that did not exist (`not found: {name}`):
  - Previously HTTP 404 was already mapped to `not found`, but the service may also return HTTP 200 with body `{"Count":"0"}` when no matching destination was found; this case is now detected and reported as `not found` instead of the misleading `deleted`
  - A new `deleteCountDeleted(body)` helper parses the `Count` field (accepting both string `"0"` and numeric `0` forms) to determine whether anything was removed

- **`*-destinations` commands — CF token no longer repeatedly refreshed on every run**: `resolveSpaceDestClients` and `resolveOrgDestClient` called `store.Save(creds)` at the end to persist the destination token cache, but used the original `creds` pointer loaded at command startup. When the CF access token expired mid-run, `makeTokenRefresher` fired, loaded its own fresh credentials copy, saved the refreshed CF token to disk, and returned — but the caller's `creds` still held the old expired token. The final `store.Save(creds)` overwrote the freshly-saved CF token with the expired one, causing `[{region}] token refreshed automatically` on every subsequent invocation. Fixed by a new `saveDestCache` helper that reloads credentials from disk, merges only the `SpaceDestServices` update on top, and saves the merged result — preserving any CF token refresh that occurred during the command.

- **`*-destinations` commands — intermittent `destination service plan 'lite' not found in region` error fixed**:
  - `resolveSpaceDestClients` and `resolveOrgDestClient` previously created a second CF API client for plan/instance lookups using `creds.Tokens[apiURL]` from the in-memory credentials loaded at startup. If the first client (used to find the space/org) silently refreshed an expired token and saved the new token to disk, the in-memory copy remained stale, causing the second client to start with the expired token. Under certain CF platform conditions this resulted in an empty plan list (HTTP 200 with no resources) instead of a 401 that would be retried
  - Fixed by reusing the same CF client instance throughout each resolver function — the client that finds the space/org already holds the fresh post-refresh token in memory and is now passed directly to all subsequent plan and instance lookups

- **`logoff`** — now also clears cached destination service access tokens (`space_dest_services`) in addition to CF region tokens and XSUAA tokens

### Internals

- `cmd/xsuaasetup.go`: removed `discoverXsuaaPlans`, `ensureXsuaaCredentials`, `xsuaaRefreshToken`, `xsuaaPrintSetupPreview` and the `xsuaaOrgPlan`/`xsuaaRegionPlan` types; replaced with `resolveXsuaaClients` (returns `[]xsuaaOrgClient` with ready-to-use token + APIURL) and the `xsuaaPromptRetryInstance`/`xsuaaPromptRetryKey` prompt helpers
- `internal/store/token.go`: removed `ClientID`/`ClientSecret`/`URL` fields from `XsuaaData` (only `APIURL`, `AccessToken`, `TokenExpiry` remain); removed `ClientID`/`ClientSecret` from `DestInstanceCache` (only `InstanceName`, `TokenURL`, `URI`, `AccessToken`, `TokenExpiry` remain); `ClearTokens()` now also zeroes `SpaceDestServices`
- `cmd/subaccountdestinations.go`: new file; `resolveOrgDestClient` helper scans all regions to locate the target org (by GUID or name), lists all spaces, finds any destination/lite instance, refreshes token on demand (caching only access token + tokenURL + URI in `SpaceDestServices`); credentials never stored
- `internal/destination/client.go`: refactored `ListSubaccountDestinations` into a shared `listSubaccountDestinations(redact bool)` helper; added `ListSubaccountDestinationsFull`, `CreateSubaccountDestinations`, `UpdateSubaccountDestinations`, `DeleteSubaccountDestination`; switched local `client` to module-level `httpClient`
- `cmd/spacedestinations.go`: replaced `printBulkResults` with `printActionResults(cmd, action, names, items)` — when the API returns a bulk response, prints `created/updated: {name}` per success and `ERROR: {name} — {cause}` per failure; when the API returns no body (simple 201/200), falls back to printing `created/updated: {name}` for each name in the input file; the `cause` field is the authoritative error indicator — a non-empty `cause` means failure even when `status` is absent (0); a non-2xx `status` with no `cause` also signals failure
- `internal/destination/client.go`: `DeleteInstanceDestination` and `DeleteSubaccountDestination` now return `(bool, error)` — `true` means deleted, `false` means not found (404 or Count==0), error for all other failures; added `deleteCountDeleted(body)` helper to parse `{"Count":"N"}` responses
- `cmd/spacedestinations.go` / `cmd/subaccountdestinations.go`: `resolveSpaceDestClients` and `resolveOrgDestClient` now reuse the CF client from the region-scanning loop rather than constructing a new one from the stale in-memory token
- `cmd/spacedestinations.go`: added `saveDestCache` helper — reloads credentials from disk before persisting the destination token cache so that any CF token refresh written by `makeTokenRefresher` during the command is not overwritten by the stale in-memory `creds` pointer; all `store.Save(creds)` calls in both destination resolvers now go through this helper, fixing repeated `[{region}] token refreshed automatically` messages on every invocation

## v0.6 — 2026-05-26

### Added

- **`space-destinations`** — list all instance-level destinations across every destination service instance in a CF space (identified by `--space <GUID>`)
  - Calls `GET /destination-configuration/v1/instanceDestinations` for each instance
  - Default output (TOON or JSON with `--format json`): `{space_id, space_name, destination_service_instances: [{id, name, destinations: [{Name, Type, Authentication, URL, sap-client}]}]}`
  - `--all` flag: adds a `properties` section to each destination with all remaining non-sensitive keys, sorted alphabetically
  - Sensitive credential fields (`Password`, `ClientSecret`, `ProxyPassword`, etc.) are always redacted from responses
  - Destination service credentials are fetched from the first available service key of each instance and cached in `~/.bo/credentials.json` under `space_dest_services[spaceGUID][instanceGUID]`; access tokens are refreshed automatically when within 60 seconds of expiry
  - When a destination service instance has no service key, a warning is printed with `cf create-service-key` instructions and an interactive prompt lets you create one and press Enter to retry; the instance is skipped on Ctrl-C

- **`create-space-destinations`** — create instance-level destinations in every destination service instance of a CF space
  - Reads a JSON array from `--destinations` and calls `POST /v1/instanceDestinations` for each instance
  - Prints per-destination status when the API returns a bulk response (HTTP 207)
  - Same credential caching and no-key prompt as `space-destinations`

- **`update-space-destinations`** — update (overwrite) instance-level destinations in every destination service instance of a CF space
  - Reads a JSON array from `--destinations` and calls `PUT /v1/instanceDestinations` for each instance
  - Overwrites existing destinations with matching names; others are left unchanged
  - Same credential caching and no-key prompt as `space-destinations`

- **`delete-space-destinations`** — delete named instance-level destinations from every destination service instance of a CF space
  - Reads `Name` fields from the `--destinations` JSON array and calls `DELETE /v1/instanceDestinations/{name}` per name per instance
  - Idempotent: non-existent destinations are silently skipped (HTTP 404 treated as success)
  - Same credential caching and no-key prompt as `space-destinations`

- **`reorg-wiki-attachments [path]`** — reorganize wiki attachments from a flat `.attachments/` folder into per-page subdirectories
  - Inventories all files in `[path]/.attachments/`; scans all `.md` pages in alphabetical order
  - Moves each attachment to the same folder as the first page that references it
  - Renames files with meaningless names (starting with `image` / `==image`, or matching UUID/GUID format) to `{wiki-page-name}-image-N.ext`; collision-safe (`-2`, `-3`, … appended before extension if destination exists)
  - Updates all `/.attachments/` references in-place with correct relative paths; a second pass handles cross-page references (paths computed relative to each referencing page)
  - Prints a CSV summary at the end: `old_path,new_path`, sorted alphabetically by old path

### Fixed

- **XSUAA API URL for non-standard regions** — `users`, `delete-users`, and `role-collections` previously constructed the XSUAA admin API URL from the CF region name (e.g. `api.authentication.us10-001.hana.ondemand.com`) which does not exist for split regions. The `apiurl` field from the XSUAA service key is now stored in `~/.bo/credentials.json` under `XsuaaData.APIURL` and used directly; falls back to the constructed URL for existing cached credentials without the field. Fixes HTTP 404 errors on regions like `us10-001`.

### Changed

- **Log file location** — daily logs are now written to `~/.bo/log/bo_YYYY-MM-DD.log` instead of `./log/bo_YYYY-MM-DD.log` in the current working directory. Logs accumulate in one predictable place regardless of where `bo` is invoked from.

### Internals

- `internal/destination/client.go`: added `BulkResponseItem` type and four new functions for the instance-level destinations API: `ListInstanceDestinations`, `CreateInstanceDestinations`, `UpdateInstanceDestinations`, `DeleteInstanceDestination`
- `internal/cf/spaces.go`: added `FindSpaceByGUID` (`GET /v3/spaces?guids=`)
- `internal/cf/services.go`: added `ListServiceInstancesInSpace` (`GET /v3/service_instances?space_guids=&type=managed`)
- `internal/store/token.go`: added `DestInstanceCache` struct and `SpaceDestServices map[spaceGUID]map[instanceGUID]*DestInstanceCache` field to `Credentials` for persistent destination token caching

## v0.5 — 2026-05-20

### Added
- **`describe-subaccount`** — new command to describe a single BTP subaccount in detail, identified by `--org` (exact GUID or name substring):
  - **Subaccount metadata** — fetched from the CIS Accounts Service (`/accounts/v1/subaccounts/{orgGUID}`) using a `cis/central-viewer` service key auto-discovered from any accessible org/space; credentials cached in `~/.bo/credentials.json`
  - **Destinations** — fetches subaccount-level destinations from the `destination/lite` service key found in the target org; sensitive fields (`Password`, `ClientSecret`, etc.) are redacted
  - **Role collections** — XSUAA role collections from the target org (same `btp-xsuaa` apiaccess key setup as `users` and `role-collections`)
  - Output: `{subaccount, spaces, destinations, rolecollections}` in TOON (default) or JSON (`--format json`)
  - **`--subaccount`** flag — overrides the BTP subaccount GUID used in the CIS API call (defaults to the CF org GUID)
  - **`spaces`** — lists all CF spaces in the org with their managed service instances; each service shows `id`, `name`, `service` (offering), `plan`, and `state`; resolved in a single API round-trip using `include=service_offering` on the service plans endpoint
  - `--regions`, `-y` flags; destinations and role collections degrade gracefully if the respective services are unavailable
- **`delete-users`** — new command to delete XSUAA users across all accessible organizations via the `apiaccess` service plan
  - CSV input (`--users`): columns `origin,userName`; users matched case-insensitively by origin + userName
  - TOON preview shows full user details (`user_id`, `user_externalId`, `user_origin`, `userName`, `email`, `lastLogonTime`, `groups`) for all matched users before any deletions are made
  - `Proceed with user deletion? [y/N]` confirmation prompt (skipped with `-y`)
  - `--regions` — comma-separated CF regions; falls back to stored login regions if omitted
  - `--orgs` / `--excludeOrgs` — CSV files (`region,org_id,org_name`) to include or skip specific orgs
  - Reuses the XSUAA `btp-xsuaa` service instance and `btp-open-cli-sk` service key setup and credential caching from `users` and `role-collections`

### Changed
- **`role-collections` — deterministic sort order** — output is now sorted for easier diff and comparison across orgs:
  - `roles` sorted by `roleTemplateAppId` then `roleTemplateName`
  - `roleCollections` sorted by `rolecollection_name`
  - Each role collection's `roleReferences` sorted by `roleTemplateAppId` then `roleTemplateName`

## v0.4 — 2026-05-19

### Added
- **`apps`** — new command to list Cloud Foundry applications across all accessible organizations and spaces; fetches organizations, spaces, apps, and web process metrics (instances, memory, disk) in parallel per region
  - Output formats: TOON (default), JSON (`--format json`), CSV (`--format csv`)
  - `--regions` — comma-separated CF regions; falls back to stored login regions if omitted
  - `--org` — restrict to a single org by exact GUID
  - `--orgs` / `--excludeOrgs` — CSV files (`region,id,name`) to include or skip specific orgs
  - `--filter` — case-insensitive substring match on `mta_id`, `app_id`, `app_name`, `app_state`, `app_created_at`, `app_updated_at`, `process_memory_in_mb`
  - TOON/JSON output is hierarchical: `regions → orgs → spaces → apps`; CSV output is flat with one row per app
  - App metadata annotations (`mta_id`) are sourced from `app.metadata.annotations.mta_id`
  - Process metrics (`instances`, `memory_in_mb`, `disk_in_mb`) are sourced from the CF v3 `web` process for each app

### Improvements
- **Automatic token refresh on HTTP 401** — all CF API commands (`orgs`, `org-users`, `org-space-users`, `create-org-space-users`, `delete-org-space-users`, `apps`, `users`, `role-collections`) now recover automatically from expired access tokens:
  1. Silent refresh via stored OAuth refresh token (no prompts)
  2. If the refresh token is also expired: interactive re-authentication using the same method as the last login (password or SSO passcode)
  3. Only one refresh attempt per region per command run; subsequent 401s propagate as warnings
- **Ctrl-C exits cleanly** in all interactive prompts — email, password, SSO passcode, and `[y/N]` confirmations now respect context cancellation
- **`login_type` stored per region** — the credential store now records whether each region was authenticated with `password` or `sso` so the correct prompt can be shown during re-authentication

### Changed
- **Field naming standardised across all commands** — output fields (TOON/JSON/CSV) and CSV input headers now use entity-prefixed names for clarity:
  - Region key: `region` (was `id` in TOON/JSON output)
  - Org fields: `org_id`, `org_name` (was `id`, `name`)
  - Space fields: `space_id`, `space_name` (was `id`, `name`)
  - Role name: `role_name` (was `name` in `role-collections` output)
  - Role collection name: `rolecollection_name` (was `name`)
  - CF user fields (`org-users`, `org-space-users`, create/delete commands): `cfuser_id`, `cfuser_name`, `cfuser_origin`, `cfuser_roles` (was `id`, `name`, `origin`, `roles`)
  - XSUAA user fields (`users` command): `user_id`, `user_externalId`, `user_origin` (was `id`, `externalId`, `origin`)
- **`--orgs` / `--excludeOrgs` CSV input** — header now `region,org_id,org_name` (was `region,id,name`); applies to `create-org-space-users`, `delete-org-space-users`, `apps`, `users`, and `role-collections`
- **`create-org-space-users --users` CSV input** — header now `cfuser_name,cfuser_origin,cfuser_roles` (was `name,origin,roles`)
- **`delete-org-space-users --users` CSV input** — header now `cfuser_name,cfuser_origin` (was `name,origin`)
- **`orgs` CSV output** — columns now `region,org_id,org_name` (was `region,id,name`)
- **`users --fields` / `--excludeFields`** — field names updated to `user_id`, `user_externalId`, `user_origin` to match new output keys

## v0.3 — 2026-05-19

### Added
- **`upgrade`** — new command to self-update `bo` to the latest GitHub release; compares local version against the latest tag, prompts `y/N` before downloading (bypass with `-y`); on Linux/macOS atomically replaces the running binary via temp-file rename; on Windows renames `bo.exe` to `bo-{version}.exe` first then downloads the new release as `bo.exe`

### Changed
- **`users`** — added `email` field to user output (sourced from `emails[0].value`); appears after `userName` and participates in `--filter`, `--fields`, and `--excludeFields`
- **`users`** — added `--org` flag to restrict fetching to a single org by exact GUID
- **`role-collections`** — added `--org` flag to restrict fetching to a single org; matches by case-insensitive name substring or exact GUID

## v0.2 — 2026-05-18

### Added
- **`orgs`** — new command to list all accessible CF organizations; outputs CSV (`region,id,name`) compatible with the `--orgs` / `--excludeOrgs` flags of `create-org-space-users`, `delete-org-space-users`, and `users`
- **`users`** — new command to list users from the XSUAA (Authorization and Trust Management) `apiaccess` service across all accessible CF organizations; automatically provisions the `btp-xsuaa` service instance and `btp-open-cli-sk` service key in each org's `util` space if they do not exist (TOON preview + `y/N` confirmation before any CF resource is created, bypass with `-y`); XSUAA credentials are cached in `~/.bo/credentials.json` and reused on subsequent runs; access tokens are refreshed when within 60 seconds of expiry
  - `--orgs` / `--excludeOrgs` CSV files (`region,id,name`) to target or skip specific orgs
  - `--filter` — case-insensitive substring match on any user field (`id`, `externalId`, `origin`, `userName`, `lastLogonTime`, `groups`)
  - `--fields` — comma-separated allowlist of fields to include in output
  - `--excludeFields` — comma-separated denylist of fields to omit from output
- **`role-collections`** — new command to list XSUAA roles and role collections (with their role references) across all accessible CF organizations; shares the same `btp-xsuaa` / `btp-open-cli-sk` service key setup and credential caching as `users` (TOON preview + `y/N` confirmation, bypass with `-y`); outputs TOON (default) or JSON (`--format json`)
  - `--orgs` / `--excludeOrgs` CSV files (`region,id,name`) to target or skip specific orgs
  - Roles include: `roleTemplateAppId`, `roleTemplateName`, `name`, `appName`, `description`, `isReadOnly`
  - Role collections include: `name`, `description`, `isReadOnly`, and `roleReferences` (each with `roleTemplateAppId`, `roleTemplateName`, `name`, `description`)

### Changed
- **`logoff`** — now also clears cached XSUAA credentials (`clientid`, `clientsecret`, `url`, `access_token`) while preserving stored regions

### Improvements
- CF API rate limiting: HTTP 429 responses are handled with automatic retry; `Retry-After` header is honoured when present; falls back to randomised exponential backoff (base 2 s, cap 60 s, up to 5 retries) when the header is absent
- All CF API list calls (`/v3/organizations`, `/v3/spaces`, `/v3/roles`, `/v3/organizations/{guid}/users`, `/v3/spaces/{guid}/users`) now use `per_page=5000` to minimise round trips
- `org-users` and `org-space-users` fetch all role assignments for a region in a single bulk call (`/v3/roles?per_page=5000`) instead of one call per org or space, significantly reducing API usage on large landscapes

## v0.1 — 2026-05-17

### Commands
- **`login`** — authenticate against SAP BTP Cloud Foundry via password or SSO passcode across one or more regions (`--regions us10,eu10`); regions persisted so subsequent commands need no `--regions` flag; `-u`/`-p` flags for non-interactive CI/CD use; SSO passcode input is silent (not echoed)
- **`logoff`** — clear stored OAuth tokens while preserving the regions list for the next login
- **`org-users`** — list all users across every accessible CF organization with their org-level roles; outputs TOON (default), JSON, or CSV; `--filter` for case-insensitive substring match on id, name, origin, or roles; `--regions` to scope to specific regions
- **`org-space-users`** — list users at both organization and space level with roles; same output formats and flags as `org-users`
- **`create-org-space-users`** — add users from a CSV (`name,origin,roles`) to CF organizations and their spaces; org-level roles (`organization_*`) assigned to the org, space-level roles (`space_*`) assigned to every space within the org; `--orgs` / `--excludeOrgs` CSV files (`region,id,name`) to target or skip specific orgs; shows a TOON preview of target scope and users then prompts `y/N` before executing (bypass with `-y`)
- **`delete-org-space-users`** — remove users from every space and organization from a CSV (`name,origin`); shows a TOON preview of all roles to be deleted then prompts `y/N` (bypass with `-y`); space roles are deleted first, followed by a 5-second wait for CF async processing, then org roles are removed

### Features
- Multi-region support: all commands accept `--regions` (comma-separated); data is fetched in parallel per region
- User roles included in all listing commands as a semicolon-separated string sourced from the CF v3 roles API
- TOON output format (`github.com/toon-format/toon-go`) for compact human-readable tables; JSON and CSV also supported
- `HTTPS_PROXY` / `HTTPS_PROXY_INSECURE` environment variables for routing traffic through a proxy (e.g. mitmproxy)
- Version embedded at build time via `-ldflags` (`Version`, `Commit`, `Date` vars in `cmd/version.go`)
- GitHub Actions workflow: builds cross-platform binaries (linux/darwin amd64+arm64, windows amd64) and publishes a GitHub release on merge to `main` or on a `v*` tag push
