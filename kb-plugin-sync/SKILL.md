---
name: kb-plugin-sync
description: Compare active Firstup plugins in OpenCode and Codex, check version drift, and reconcile only approved changes.
disable-model-invocation: true
---

# Firstup plugin sync

Use this skill on demand to compare the active Firstup plugin sets in OpenCode and Codex and, when asked, reconcile them. OpenCode's active Firstup set is the default target. Do not change plugin installations, sources, or versions until the user approves the exact actions.

## Procedure

1. **Read both active sets.** Run:

   ```sh
   opencode plugin list
   codex plugin marketplace list --json
   codex plugin list --marketplace firstup-tools --available --json
   ```

   - In OpenCode, include only active plugin IDs beginning `firstup.`; drop that prefix to get the marketplace plugin name. Ignore all external plugins.
   - In Codex, include only `firstup-tools` entries with both `installed: true` and `enabled: true`. Report installed-but-disabled entries separately. Do not count plugins that are merely available in the catalog.
   - Confirm `firstup-tools` is present in Codex's marketplace list. If the CLI reports that the source is managed, preserve that source. Never try to replace or remove it to resolve a source mismatch.
   - If a command fails or either active list cannot be read, report the exact failure and stop before proposing installation changes.

2. **Check versions and sources.**

   - For OpenCode entries, use the source path from `opencode plugin list`. If it points into a marketplace checkout, read that plugin's `package.json` for its version and inspect the checkout's branch and working-tree status. If it is a package source, use the version reported by OpenCode.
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

5. **Verify.** Re-run both plugin listings and compare the active sets again. Report the final set, remaining intentional differences, version mismatches, and any failed operation. Codex needs a new session to expose newly installed skills. OpenCode watches config changes; use `/reload` if its active listing has not updated.

## Refreshing plugin content

Plugin-set reconciliation does not itself update source content.

- Codex checks configured Git marketplaces on app-server startup. For an explicit refresh, ask first, then run `codex plugin marketplace upgrade firstup-tools` and verify with `codex plugin list --marketplace firstup-tools`. The managed marketplace source is owned by enterprise configuration; do not edit or replace it.
- OpenCode's Firstup plugins load from the local source paths shown by `opencode plugin list`. Report that checkout's branch, status, and package versions. Do not fetch, switch branches, merge, or pull over a dirty or non-main checkout without explicit approval. Codex and OpenCode may therefore show different versions until the OpenCode source checkout is safely updated.
