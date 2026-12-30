---
name: humble-backlog-refiner
description: "Scheduled/batch skill that scans the HBNXT Jira backlog for unrefined tickets, refines each with humble-ticket, writes it back keeping the original body and open gaps, and labels it so it isn't re-scanned. Use when invoked by a scheduled routine for backlog grooming, or when asked to \"scan the backlog\", \"refine the backlog\" or \"run humble-ticket on the backlog\". Not for one-off ticket requests - use humble-ticket directly."
---

# Humble Backlog Refiner

Batch/unattended version of `humble-ticket`. Where that skill handles one ticket in a conversation, this skill sweeps the HBNXT backlog and refines every unrefined ticket in place. It is designed to be triggered by a scheduled routine with no human in the loop.

Depends on **humble-ticket** for the ticket format, research, story points and priority. This skill does not redefine those; it calls them. Load `humble-ticket` before processing the first ticket.

---

## Constants

| Key | Value |
|-----|-------|
| Jira Project | `HBNXT` |
| Cloud ID | `5af7c600-2e1d-4df1-a80d-05b311a13b08` |
| Scanned-marker label | `dug-ticket-refined` |
| Backlog JQL | `project = HBNXT AND status = "Screening" AND issuetype in (Bug, Task) AND (labels is EMPTY OR labels != "dug-ticket-refined") AND assignee = "david_schroeder@ign.com" ORDER BY created ASC` |

---

## Step 1 - Find unrefined backlog tickets

Run the Backlog JQL above via `Atlassian:searchJiraIssuesUsingJql` (fields: `summary, description, issuetype, labels, priority, status`, `maxResults: 100`).

- If it returns zero tickets, report "no tickets to action" and stop.
- The `assignee` clause scopes this run to David's tickets only. This skill does not groom the full team backlog. To run it for a different owner, update the assignee value rather than removing the clause.
- The `labels != "dug-ticket-refined"` clause is the only thing preventing re-scans. Don't add a second tracking mechanism (no local state file, no session memory). To re-scan a ticket, remove the label in Jira.

## Step 2 - Capture the original body verbatim

Before any rewrite, save the ticket's current `description` exactly as-is. It is preserved at the top of the new body (Step 4), so nothing the reporter wrote is lost even if the rewrite is wrong.

## Step 3 - Refine the ticket with humble-ticket

Treat each ticket as an **existing** ticket in `humble-ticket`: apply its Rules, its Bug checklist, Step 3 (research), the priority and story point guidance in Step 4, and the templates in Step 5. These batch overrides apply:

- **Never ask a question.** There is no one to answer. Write `Not stated - confirm` for gaps, list them in Step 4, and continue with the best-supported draft.
- **Keep the issue type.** Use the template for the ticket's current type.
- **Set priority and story points.** This skill explicitly asks for both, even though `humble-ticket` leaves them alone on existing tickets. State the reason for priority 0, 1 or 2 in the ticket.
- **Leave Team, Assignee, sprint, parent epic and issue links unchanged.** List any suggested epic or related ticket under Actions needed.
- **Don't merge or close duplicates.** List a suspected duplicate under Actions needed with its key.

## Step 4 - Assemble the new ticket body

Structure, top to bottom:

```
## Original ticket (unmodified)

<the exact body captured in Step 2>

----

## Actions needed / gaps to fill

- <each Not stated - confirm item>
- <any ambiguous priority or story point call>
- <discrepancies that need a decision>
- <suspected duplicates, related tickets, suggested epic>
- <sources that couldn't be checked>
- If there is nothing to list: "No gaps - refined ticket is ready as drafted."

----

## Refined ticket

<the ticket written to the humble-ticket Step 5 template, with its headings one level down>
```

Keep all three sections, in this order. The original section stays verbatim; `humble-ticket`'s redaction and tidying rules apply to the other two.

## Step 5 - Write back to Jira

For each processed ticket:

1. `Atlassian:editJiraIssue` with `contentFormat: "markdown"`: set `description` to the Step 4 body, `priority` using the IDs in `humble-ticket` Step 4, and story points (`customfield_14097`).
2. Add the label `dug-ticket-refined` (append; don't remove existing labels).
3. If a write fails (permissions, field rejected), skip that ticket and leave it unlabeled so it's retried next run. Don't label it anyway.

## Step 6 - Report

List each ticket with its key, link, priority, points and open items, plus any ticket skipped and why.

---

## Scheduling this skill

This skill is meant to be invoked by a scheduled routine, not run ad hoc. Single-ticket requests go through `humble-ticket` directly.

When setting up the schedule, point it at this skill by name with no ticket-specific input. Step 1's JQL is the only input it needs.