# Milestone 1 — GitHub Access and Project Board Validation

## Participants

- Participant, repository owner and GitHub connection administrator
- PM, Aurora's Software

## Decisions

- Use a selectively installed GitHub App with access to `devatilaoliveira/ProjectTDD`.
- Name the existing project **ProjectTDD** and use one date-free Sprint option per milestone.
- Assign the setup issue to Sprint 4 — Engineering foundation.

## Verified results

- The GitHub connector created [issue #1](https://github.com/devatilaoliveira/ProjectTDD/issues/1), read its title and body back, posted the PM comment, and confirmed the comment appeared on the issue. The `devatilaoliveira` account also edited the issue body.
- The project is named **ProjectTDD**: <https://github.com/users/devatilaoliveira/projects/1>.
- The board has the statuses `Todo`, `In Progress`, `In Review`, and `Done`. Issue #1 was found in `Todo`, moved to `In Progress`, and read back with that status.
- Using GitHub CLI with the `project` scope, `devatilaoliveira` created the **Sprint** single-select field with seven milestone options, assigned issue #1 to Sprint 4, and edited that option's description.
- A GraphQL read-back confirmed issue #1 still points to option ID `363f2df6` (`Sprint 4 — Engineering foundation`). The other option IDs, names, colors, and descriptions remained intact.
- The card was moved to `Done`; a board read-back confirmed `Done` and Sprint 4. Issue #1 was read back as closed with reason `completed`.

## Next steps

- Resume with the Tech Lead's opening lesson and product discovery in Milestone 2.
