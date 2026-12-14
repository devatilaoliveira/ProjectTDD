# Validate agent access and set up the GitHub Projects board

The goal is to take one real setup issue from publication to the board and verify who can perform each action. This is part of the [Engineering Foundation Plan](foundation-plan.md).

## 1. Confirm the repository and who does what

Use [`devatilaoliveira/ProjectTDD`](https://github.com/devatilaoliveira/ProjectTDD). The GitHub connector successfully read this repository. Issue creation, commenting, board updates and sprint configuration still need write checks. The repository is public, so keep the setup issue limited to information you intend to publish.

| Action | Who handles it for the first run |
| --- | --- |
| Create the setup issue | The assistant as PM, using the GitHub connector once you authorize publication. |
| Read and comment on the issue | The assistant as PM or QA, using the same connector. The comment can start with the role name. |
| Create the board and move the first item | You, using the GitHub web interface. |
| Create and edit sprint options and assign issues | The assistant as PM, using an authorized Projects write connection. |
| Manage access, repository settings and merges | You, as repository owner. |

Repository access and project access can be managed separately. If a separate collaborator is added later, use the project's **Settings → Manage access** to grant the access needed for their work. [GitHub project access](https://docs.github.com/en/issues/planning-and-tracking-with-projects/managing-your-project/managing-access-to-your-projects)

## 2. Create the board

1. On GitHub, open your profile, go to **Projects → New project**, and choose **Board** under **Start from scratch**. Name it **ProjectTDD**. If the board already exists, open it and use it for the remaining steps.
2. In the project's settings, edit the **Status** options to **Todo**, **In Progress**, **In Review**, and **Done**. In the board view, set **Column field** to **Status** and show these four columns.
3. In a table view, use **Add field → New field → Single select** to add a field named **Sprint**. Each option represents one [milestone](../../role-play/milestone-schedule.md) with the same number. Use names such as **Sprint 1 — Scope agreement** and **Sprint 4 — Engineering foundation**. Assign the setup issue to **Sprint 4** because it contributes to the foundation. The single-select field keeps sprints date-free. GitHub's built-in *Iteration* field uses start dates and durations. [Single-select fields](https://docs.github.com/en/issues/planning-and-tracking-with-projects/understanding-fields/about-single-select-fields) · [Iteration fields](https://docs.github.com/en/graphql/reference/projects#projectv2iteration)

GitHub documents the [project setup](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/quickstart-for-projects) and [board columns](https://docs.github.com/en/issues/planning-and-tracking-with-projects/customizing-views-in-your-project/customizing-the-board-layout).

Keep the issue in **Todo** until you start work. Move it to **In Progress** while you work on it, **In Review** when it's ready to verify, and **Done** after the checks pass. Use the issue or pull request to discuss *Red–Green–Refactor* as you develop.

## 3. Test issue creation and move the card

1. In this chat, authorize the assistant to publish an issue titled **Validate agent access and set up the GitHub Projects board** in `devatilaoliveira/ProjectTDD`. Ask it to include the checklist below, read back the issue and post a short PM comment confirming the read check. Keep the issue URL.
2. Open that issue on GitHub. In the right sidebar, select **Projects → ProjectTDD**. On the board, set **Status** to **Todo**, then move it to **In Progress** when you start the checks. Once the results are ready to review, move it to **In Review** and reload to verify the new status persists. [Adding issues to a project](https://docs.github.com/en/issues/planning-and-tracking-with-projects/managing-items-in-your-project/adding-items-to-your-project)
3. Record the board URL and which identity successfully created, read, commented on and moved the issue. If a check fails, capture the failing action and report it as pending. Repeat the move through the authorized agent connection to verify its board access separately.

## 4. Verify that the PM can manage sprints

The current connector exposes repository issue actions. To validate sprint editing, use a separate Projects write connection. One option is the GitHub CLI with `gh auth login --scopes project`. Once authenticated, the Projects GraphQL API can edit the **Sprint** field with `updateProjectV2Field` and assign an issue with `updateProjectV2ItemFieldValue`. Field updates replace the option list, so read all existing options first and retain their IDs and values when updating an option. [Projects API authentication](https://docs.github.com/en/issues/planning-and-tracking-with-projects/automating-your-project/using-the-api-to-manage-projects#authentication) · [Projects GraphQL reference](https://docs.github.com/en/graphql/reference/projects#updateprojectv2field)

Ask the PM to create an agreed sprint option, assign the setup issue to **Sprint 4**, and edit the description of that option. Read it back and confirm that the issue still points to the same option and the other sprint options are intact. Record the result in the setup issue.

### Checklist for the issue

- [ ] The assistant creates the issue through the connector and reads it back.
- [ ] The assistant posts a PM comment and verifies it appears on the issue.
- [ ] The issue appears in the ProjectTDD board and its status persists after a move.
- [ ] The PM can move a card, create and edit sprint options, and assign the setup issue to Sprint 4.
- [ ] The issue records who can update tickets, move cards and manage sprints.

After all checks pass, move the setup card to **Done** and close the issue.

## 5. PowerShell command runbook

Use the GitHub connector for issue creation, read-back, comments and issue-body updates. Use the GitHub CLI for ProjectV2 operations. These are separate connections: confirm the GitHub App installation includes the target repository, but still test the connector's issue-write actions; repository selection alone does not guarantee write access. Confirm the CLI session has `repo` and `project` scopes. Never print or paste an auth token.

```powershell
$owner = "YOUR_GITHUB_LOGIN"
$repo = "YOUR_REPOSITORY"
$projectNumber = 1 # Set this from `gh project list`.
$issueNumber = 1 # Set this from the connector's issue response.
$issueUrl = "https://github.com/$owner/$repo/issues/$issueNumber"

gh auth status --hostname github.com
```

If the CLI is not authenticated or reports an invalid token, sign in again. If it is valid but lacks the `project` scope, refresh it. Verify the scopes afterward:

```powershell
gh auth login --hostname github.com --web --git-protocol https --scopes project
# Or, for a valid existing login that only needs the scope:
gh auth refresh --hostname github.com --scopes project
gh auth status --hostname github.com
```

Find the board, inspect its fields and items, and rename it if needed:

```powershell
gh project list --owner $owner --format json
gh project view $projectNumber --owner $owner --format json
gh project edit $projectNumber --owner $owner --title "ProjectTDD"
gh project field-list $projectNumber --owner $owner --format json
gh project item-list $projectNumber --owner $owner --limit 100 --field Status
```

If the issue is not already on the board, add it. Move its Status and reload the item list to verify persistence:

```powershell
gh project item-add $projectNumber --owner $owner --url $issueUrl
gh project item-edit $projectNumber --owner $owner --url $issueUrl --field Status --value "In Progress"
gh project item-list $projectNumber --owner $owner --limit 100 --field Status --field Sprint
```

Create the single-select Sprint field only if `field-list` shows that it is absent. The command returns the field ID and option IDs:

```powershell
gh project field-create $projectNumber --owner $owner --name Sprint --data-type SINGLE_SELECT --single-select-options "Sprint 1 — Scope agreement,Sprint 2 — Discovery & requirements,Sprint 3 — Product design,Sprint 4 — Engineering foundation,Sprint 5 — First product increment,Sprint 6 — Demo & customer feedback,Sprint 7 — Access validation & handover" --format json
```

Use the IDs returned by `project view`, `field-list`, and `item-list`; do not copy IDs from another project. Assign the issue by its item ID, project ID, Sprint field ID, and Sprint 4 option ID:

```powershell
$projectId = "PROJECT_NODE_ID"
$itemId = "PROJECT_ITEM_NODE_ID"
$sprintFieldId = "SPRINT_FIELD_NODE_ID"
$sprint4OptionId = "SPRINT_4_OPTION_ID"

gh project item-edit --id $itemId --project-id $projectId --field-id $sprintFieldId --single-select-option-id $sprint4OptionId --format json
```

Before changing a single-select option, read the complete option list, including IDs, names, descriptions and colors. This query is also used below to update the description while preserving the other options:

```powershell
$fieldQuery = 'query($fieldId: ID!) { node(id: $fieldId) { ... on ProjectV2SingleSelectField { id name options { id name description color } } } }'
$optionSnapshot = gh api graphql -f query=$fieldQuery -F fieldId=$sprintFieldId | ConvertFrom-Json
$optionSnapshot.data.node.options
```

To edit one description, modify only that option in the fetched list and send the full list back. `updateProjectV2Field` replaces the option list; keep every option's existing `id`, `name`, `description` and `color`. Its input uses `fieldId` and `singleSelectOptions`; it does **not** take `projectId`.

```powershell
$sprint4 = $optionSnapshot.data.node.options | Where-Object { $_.id -eq $sprint4OptionId }
if ($null -eq $sprint4) { throw "Sprint 4 option not found; stop and inspect the field." }
$sprint4.description = "Milestone 4 — engineering foundation, including initial architecture, environments, and a reproducible build."

$options = @($optionSnapshot.data.node.options | ForEach-Object {
    @{ id = $_.id; name = $_.name; description = $_.description; color = $_.color }
})
$mutation = 'mutation($input: UpdateProjectV2FieldInput!) { updateProjectV2Field(input: $input) { projectV2Field { ... on ProjectV2SingleSelectField { id name options { id name description color } } } } }'
$payload = @{
    query = $mutation
    variables = @{ input = @{ fieldId = $sprintFieldId; singleSelectOptions = $options } }
} | ConvertTo-Json -Depth 10
$payloadFile = Join-Path $env:TEMP ("sprint-field-update-" + [guid]::NewGuid().ToString("N") + ".json")
[System.IO.File]::WriteAllText($payloadFile, $payload, [System.Text.UTF8Encoding]::new($false))
try {
    gh api graphql --input $payloadFile
    $ghExitCode = $LASTEXITCODE
}
finally { Remove-Item -LiteralPath $payloadFile -ErrorAction SilentlyContinue }
if ($ghExitCode -ne 0) { exit $ghExitCode }
```

Read the field and item back after the mutation. Confirm every option ID and value is intact and that the issue's `optionId` still equals `$sprint4OptionId`:

```powershell
$verifyQuery = 'query($sprintFieldId: ID!, $itemId: ID!) { sprintField: node(id: $sprintFieldId) { ... on ProjectV2SingleSelectField { id name options { id name description color } } } setupItem: node(id: $itemId) { ... on ProjectV2Item { id fieldValues(first: 20) { nodes { ... on ProjectV2ItemFieldSingleSelectValue { name optionId description field { ... on ProjectV2SingleSelectField { id name } } } } } } } }'
gh api graphql -f query=$verifyQuery -F sprintFieldId=$sprintFieldId -F itemId=$itemId
gh project item-list $projectNumber --owner $owner --limit 100 --field Status --field Sprint
```

After all checks pass, set Status to **Done**, read the board back, and confirm the issue is closed. If the project does not close it automatically, close it with the issue connector or `gh issue close $issueNumber --repo "$owner/$repo" --reason completed`.
