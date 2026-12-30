# Accessibility scan tickets (Level Access)

From the scan row, capture:

- **Rule ID and WCAG criterion** (for example, SC 4.1.2). Cite both in the Summary.
- **Instance count.** State it, including any "+X more", and require the fix to be verified across all instances in the ACs.
- **Pages affected.** Name the page tested and list the others as needing a cross-check.

Writing the ticket:

- Describe realistic fix options instead of prescribing one. For example: remove the interactive role if the element is decorative, or add the missing `aria-value*` attributes if it must stay interactive.
- If a similar issue exists on another page, link it and add an AC that the fix is consistent with it.
- When asked to combine findings for one page, use the title "[Page] accessibility issues" and Issue 1, Issue 2 subsections.

Rules seen often on this project:

| Rule | Issue |
|---|---|
| 1044 | Separator missing `aria-value*` |
| 242 | Link accessible name isn't unique |
| 107 | Insufficient text contrast |
