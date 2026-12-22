---
name: kb-plugin-sync
description: Compare active Firstup plugins in OpenCode and Codex, check version drift, and reconcile only approved changes.
disable-model-invocation: true
---

# Firstup plugin sync

Use this skill on demand to compare the active Firstup plugin sets in OpenCode and Codex and, when asked, reconcile them. OpenCode's active Firstup set is the default target. Do not change plugin installations, sources, or versions until the user approves the exact actions.

## Procedure

1. **Read both active sets.** Run `server_url=$(opencode service status)` first. If it returns a running server URL, query that server explicitly:

   ```sh
   opencode api --server "$server_url" get /api/plugin
   ```

   - If the status check does not return a running server URL, ask before starting OpenCode: startup can install missing packages and update unpinned plugins. If declined, stop. If the explicit API call fails, report the error rather than falling back to an autostarting command.
   - For an authenticated server, use its existing `OPENCODE_PASSWORD` without displaying it. For the local managed OpenCode service, if needed, pass it only to the API command with `OPENCODE_PASSWORD=$(jq -er '.password' "${XDG_CONFIG_HOME:-$HOME/.config}/opencode/service.json")` when that file supplies the service password.
   - Use the structured response's `data` array. Confirm that `location.directory` is the intended scope (the server default for a global check). Include only IDs beginning `firstup.` with `state.status: active`; remove the prefix to get the marketplace name. If the inventory is empty, Firstup entries lack statuses, or configured Firstup plugins are absent from the response, report that verification is incomplete and stop. Check the global `opencode.json` or `opencode.jsonc` under `${XDG_CONFIG_HOME:-$HOME/.config}/opencode` for those configured entries.

   For Codex, run:

   ```sh
   codex plugin marketplace list --json
   codex plugin list --marketplace firstup-tools --available --json
   ```

   - From `installed`, include only `firstup-tools` entries with both `installed: true` and `enabled: true`. Report installed-but-disabled entries separately. Use `available` for catalog information only.
   - Confirm `firstup-tools` is present in Codex's marketplace list. If the CLI reports that the source is managed, preserve that source. Never try to replace or remove it to resolve a source mismatch.
   - If a command fails or either active list cannot be read, report the exact failure and stop before proposing installation changes.

2. **Check versions and sources.**

   - For OpenCode entries, use `source` from the structured inventory. For a local checkout, read the plugin's `package.json` under `source.path` and inspect the checkout's branch and working-tree status. For a package, use `source.version`.
   - For Codex, record the installed version from the list output. For uninstalled plugins, use the available catalog version from that same output when needed.
   - Keep plugin-set differences separate from version differences. The installed source/version is the evidence; do not infer equality from matching names alone.

3. **Compare and propose.** Present a compact table showing each internal plugin's OpenCode status/version and Codex status/version. Summarize:

   - OpenCode-only plugins: propose adding these to Codex, subject to approval.
   - Codex-only or Codex-disabled plugins: report them; do not remove or enable them automatically.
   - Version differences and unresolved sources.
   - Any explicitly requested plugin to add to both: verify it exists in the OpenCode source and the Codex `firstup-tools` catalog. If either source lacks it, report the prerequisite instead of guessing.

   Ask the user to approve the exact proposed changes before applying any install, enable, disable, removal, marketplace refresh, config edit, or source-checkout update. Do not install every available marketplace plugin merely to make the lists equal.

4. **Apply only approved changes.**

   - Install an approved missing Codex plugin with:

     ```sh
     codex plugin add <plugin-name>@firstup-tools
     ```

     Do not run `codex plugin marketplace add` or `remove` to work around a centrally managed source. If enterprise policy blocks the install, stop and report the policy error for the user's administrator.
   - Add an approved plugin to OpenCode only when explicitly requested. Preserve unrelated entries in the effective OpenCode config and follow the existing Firstup source pattern; if the source cannot be determined safely, stop and ask.
   - Do not uninstall or disable Codex-only plugins without separate explicit approval.
   - Do not edit the marketplace repository, managed Codex configuration, or the OpenCode source checkout as part of reconciling the installed set.

5. **Verify.** Repeat steps 1 and 2, using the same scope. Report the final set, remaining intentional differences, version mismatches, and any failed operation. Codex needs a new session to expose newly installed skills. OpenCode watches config changes; use `/reload` if its active inventory has not updated.

## Refreshing plugin content

Plugin-set reconciliation does not itself update source content.

- Codex checks configured Git marketplaces on app-server startup. For an explicit refresh, ask first, then run `codex plugin marketplace upgrade firstup-tools` and verify with `codex plugin list --marketplace firstup-tools`. The managed marketplace source is owned by enterprise configuration; do not edit or replace it.
- For OpenCode plugins loaded from a local checkout, use the checkout identified in step 2. Compare its checked-out revision with the intended upstream before proposing an update. Preserve local changes and the chosen branch; get approval for the exact checkout update before applying it.
