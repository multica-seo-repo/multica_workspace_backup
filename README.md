# Multica Workspace Backup

Public, versioned backups of Multica workspace General Rules, agent system prompts, explicitly selected workspace settings, and approved squad snapshots for [multica-seo-repo](https://github.com/multica-seo-repo). Published content is publicly readable; include only material approved for public sharing.

The [Multica skills catalog](https://github.com/multica-seo-repo/multica-skills-management) links independent skill repositories. Workspace configuration is backed up here.

## Layout

```text
config-map.json
schemas/config-map.schema.json
workspaces/
  <workspace-id>/
    general-rules.md
    settings.json
    agents/
      <agent-id>--<agent-name-slug>/
        <agent-name-slug>_system-prompt.md
        metadata.json
    squads/
      <squad-id>/
        squad.json
```

Create workspace, agent, and squad directories after confirming source IDs, snapshots, and destination bindings.

## Bindings

[config-map.json](config-map.json) is the authoritative source-to-path mapping. Its format is defined by [schemas/config-map.schema.json](schemas/config-map.schema.json).

- Identify a source by `workspace_id` and `kind`, plus `agent_id` for an agent prompt or `squad_id` for a squad. Squad bindings set `agent_id` to `null`.
- Supported kinds are `agent_prompt`, `workspace_rules`, `workspace_settings`, and `squad`.
- Paths are relative to this repository. Never store personal machine paths or allow traversal outside the repository.
- A verified standing authorization may cover creating or repairing a binding. Resolve ambiguous ownership or destinations with a human before publishing.
- GitHub repository ID `1442434679` identifies this destination.
- JSON Schema checks structure. The publishing implementation must also reject duplicate source bindings, conflicting destination paths, and paths that escape the checkout after resolution. For a squad binding, the workspace and squad IDs in the path must match its source IDs.

## Publishing

1. Verify the saved Multica record and preserve its exact snapshot. For a squad baseline or update, read back the squad and its membership records. Verify that the member-authored approval covers the public destination, the five allowed fields, and the requested version.
2. Use an automatic handover only after that mechanism has been verified in the actual workspace. Otherwise, preserve the handover details and ask the user to trigger the GitHub Agent manually. The Governor does not wait for publishing.
3. The GitHub Agent verifies runtime authentication, repository access, the confirmed binding, and the snapshot. If human login or access setup is needed, it gives precise instructions and preserves the pending sync.
4. Compare the snapshot with the remote baseline. Validate the approved file scope and exclude secrets. Resolve conflicts with the human or authorized editor; do not overwrite concurrent changes.
5. Commit, push, verify the published file checksums against the source manifest, and record the repository, commit SHA, source snapshot reference, and sync status on the original or linked sync issue. An already-synced snapshot needs no new commit.

This repository does not create or deploy a GitHub Agent, schedule an auto-check, or automatically import GitHub edits into Multica.

## Backup scope

- `general-rules.md`: the approved workspace General Rules snapshot.
- `system-prompt.md`: the full verified prompt of the identified agent.
- `metadata.json`: non-secret identity and selected portable metadata needed to interpret the prompt.
- `settings.json`: only explicitly selected, readable settings. Record the export scope and exclusions with the backup; a partial settings export is not a complete workspace backup.

- `squad.json` contains exactly `workspace_id`, `squad_id`, `name`, `leader_id`, and `agent_member_ids`. Include only agent memberships, deduplicate and sort the IDs, and verify that the listed leader matches the agent with the leader role. Pause if the squad and membership records disagree.

Do not commit tokens, passwords, SSH private keys, runtime credentials, or secret-bearing environment/MCP configuration. Credentials remain in the runtime's credential storage.

## Retry and restore

- Preserve the exact snapshot and completed-stage records after failure. Inspect the remote before retrying and resume only incomplete steps.
- Missing mapping, authentication, or human approval is a pending state, not successful backup.
- Retrieve an historical version for review, obtain the required human approval, and restore through the Governor or existing authorized editor. Publish the verified restored content as a new commit.
- Governor self-prompt changes and General Rules changes retain their existing approval and editing restrictions.
- Do not delete repositories, force-push, rewrite history, or perform a destructive reset to recover a failed sync.
