# AppSheet Expression Reference

**Project:** Expense Tracker & Approval Management System  
**Author:** Md. Nur Hossain Joy  
**Version:** 1.0 • 30 December 2026  
**Environment:** Google AppSheet prototype, Google Sheets

This reference documents the project configuration and the expressions used to implement the workflow and reporting. It is not an exported AppSheet application. Replace `OWNER_EMAIL` with the actual application owner's Google email when configuring a private copy. No personal email addresses are included in this public documentation.

## 1. Core columns

| Location | Setting | Expression / value | Purpose |
|---|---|---|---|
| Expenses → EmpEmail | Initial value (recommended; verify in editor) | `USEREMAIL()` | Capture signed-in submitter. Prevent user editing for reliable ownership. |
| Expenses → EmpName | Required / editable | ON / ON | User enters their own name; initial value blank. |
| Expenses → Status | Initial value (verify in editor) | `"Submitted"` | Start the approval lifecycle. |
| Expenses → ExpenseMonth | App formula (virtual column, Text) | `TEXT([SubmitDate], "YYYY-MM")` | Derive submission year and month. |
| DashboardFilter → FilterID | Key | `F001` | Shared filter record; one row in the backing sheet. |
| DashboardFilter → SelectMonth | Type | `EnumList` (Text base type) | Multiple reporting months. |

Key generation and other column defaults are not asserted without checking the live editor. Use stable, unique keys, for example `UNIQUEID()` for new Expenses if that matches your setup.

## 2. My Requests

**Data → Expenses → My Requests → Row filter condition**

```appsheet
[EmpEmail] = USEREMAIL()
```

This is a view-level slice, not a row-level security filter.

## 3. Status slices and multi-month filter

### Filter control

In **Data → DashboardFilter → SelectMonth** set Type `EnumList`, Base type `Text`, Input mode `Dropdown`, Show and Editable ON, and Required ON. The current design uses one record with key `F001`. The initial sheet value is `All Months`.

**Valid If** (dynamic list of months):

```appsheet
LIST("All Months") + SORT(UNIQUE(Expenses[ExpenseMonth]))
```

**Initial value** (for a new filter row; it does not reset the existing row):

```appsheet
LIST("All Months")
```

The `Month Filter` Detail reference view uses `DashboardFilter`, with `SelectMonth` set as a Quick edit column. Add that view to Dashboard view entries. Changes must be saved/synced before relying on totals.

### Pending Approval

**Data → Expenses → Pending Approval → Row filter condition**

```appsheet
AND(
  [Status] = "Submitted",
  OR(
    IN("All Months", LOOKUP("F001", "DashboardFilter", "FilterID", "SelectMonth")),
    IN([ExpenseMonth], LOOKUP("F001", "DashboardFilter", "FilterID", "SelectMonth"))
  )
)
```

### Awaiting Payment

```appsheet
AND(
  [Status] = "Approved",
  OR(
    IN("All Months", LOOKUP("F001", "DashboardFilter", "FilterID", "SelectMonth")),
    IN([ExpenseMonth], LOOKUP("F001", "DashboardFilter", "FilterID", "SelectMonth"))
  )
)
```

### Paid Expenses

```appsheet
AND(
  [Status] = "Paid",
  OR(
    IN("All Months", LOOKUP("F001", "DashboardFilter", "FilterID", "SelectMonth")),
    IN([ExpenseMonth], LOOKUP("F001", "DashboardFilter", "FilterID", "SelectMonth"))
  )
)
```

### Rejected Expenses

```appsheet
AND(
  [Status] = "Rejected",
  OR(
    IN("All Months", LOOKUP("F001", "DashboardFilter", "FilterID", "SelectMonth")),
    IN([ExpenseMonth], LOOKUP("F001", "DashboardFilter", "FilterID", "SelectMonth"))
  )
)
```

| Selection | Expected behavior |
|---|---|
| All Months | All months for the matching status |
| 2026-11 | November 2026 for the matching status |
| 2026-11 + 2026-12 | Both months for the matching status |
| All Months + another month | All months take precedence |
| No selection | Required field should prevent a blank selection; if blank persists unexpectedly, the expression may show no matches. |

These expressions were provided for the existing status slices. If the main navigation views share those slices, they are filtered too. For dashboard-only filtering, duplicate the status slices and point only summary views at the new slices. Preserve any existing access-related conditions when editing row filters. Older single-select expressions used `=`; the multi-select version requires `IN()` and an EnumList return from `LOOKUP()`.

## 4. Owner-only status actions

In **Actions → Expenses**, use **Data: set the values of some columns in this row**. Substitute the real owner address privately for `OWNER_EMAIL`.

### Approve

**Only if this condition is true:**

```appsheet
AND([Status] = "Submitted", USEREMAIL() = "OWNER_EMAIL")
```

**Set these columns:**

```appsheet
Status = "Approved"
ApprovedBy = USEREMAIL()
ApprovalDate = NOW()
```

The lines above describe separate action mappings, not one pasted AppSheet formula.

### Reject

```appsheet
AND([Status] = "Submitted", USEREMAIL() = "OWNER_EMAIL")
```

Set `Status` to `"Rejected"`.

### Mark Paid

```appsheet
AND([Status] = "Approved", USEREMAIL() = "OWNER_EMAIL")
```

Set `Status` to `"Paid"`.

**Configuration note:** Status must be writable by these actions. Avoid making it globally non-editable if the editor rejects action configuration. Restrict direct user editing via suitable form/slice settings, table permissions, and validated access controls before real use. Action visibility conditions alone are not security enforcement. No separate payment date has been implemented in the documented model.

## 5. Dashboard summary views

| View | Source slice | Type | Position | Group by | Aggregate |
|---|---|---|---|---|---|
| Pending Summary | Pending Approval | Table | ref | Status | SUM :: Amount |
| Awaiting Summary | Awaiting Payment | Table | ref | Status | SUM :: Amount |
| Paid Summary | Paid Expenses | Table | ref | Status | SUM :: Amount |
| Rejected Summary | Rejected Expenses | Table | ref | Status | SUM :: Amount |

Ensure that `Status` and `Amount` are included in each slice. Add all four views plus `Month Filter` as Dashboard view entries. Use interactive mode OFF to avoid unrelated selection-based interactions. The demonstrated metric is the grouped sum of Amount. A separate count KPI, and explicit zero metrics for empty groups, remain unverified/not implemented.

Optional owner-only Dashboard **Display → Show if** (recommended; verify actual app setting):

```appsheet
USEREMAIL() = "OWNER_EMAIL"
```

## 6. Submission notification

**Automation → Bots → Notify Manager on Submission** (name retained from earlier configuration).

- Event: Data change, Expenses, Adds only.
- Process: Send an email.
- To: fixed owner email address (replace placeholder privately).

```appsheet
"OWNER_EMAIL"
```

Example subject and body (template, not claimed to be the exact wording currently entered):

```text
Subject: New expense request - <<[ExpenseID]>>

A new expense request has been submitted.
Employee: <<[EmpName]>>
Email: <<[EmpEmail]>>
Category: <<[Category]>>
Amount: <<[Amount]>>
Description: <<[Description]>>
Status: <<[Status]>>
```

The notification is intentionally centralized to the owner rather than the employee's ManagerEmail. The free/prototype configuration has demonstrated owner-routed mail earlier, but the latest test did not arrive. Check Automation Monitor and bot/event/task settings; do not claim guaranteed delivery. Plan and deployment restrictions may apply.

## 7. CSV export

- Table: `Expenses`.
- Action type: `App: export this view to a CSV file`.
- Display: Prominent; download icon.
- Include the action in the relevant slices. Restrict visibility appropriately for sensitive data.
- Export from a particular status view after filtering and syncing; inspect the file to validate exported rows. The native export creates CSV, not an XLSX workbook. The observed filename was the same across summaries, and no filename setting was visible in the editor.

## 8. Verification checklist

- [ ] Test a new request under a second Google account and confirm `My Requests` ownership.
- [ ] Confirm only the owner sees Approve, Reject and Mark Paid actions in eligible statuses.
- [ ] Test normal progression from Submitted to Approved to Paid, plus rejection.
- [ ] Select one month, two months and All Months; compare the visible rows and sums to Google Sheets.
- [ ] Validate CSV contents from each view; ensure no out-of-scope records are exported.
- [ ] Confirm an actual email arrives at the owner inbox; inspect failed or missing runs in Automation Monitor.
- [ ] Test row-level access and direct editing permissions before production use.

## 9. Prototype limitations

- `F001` is shared, not user-specific: selectors can affect other users after sync.
- Slices, Show if and action conditions do not replace security filters and appropriate table permissions.
- `Allow all signed-in users` is appropriate only for synthetic-data testing; restrict access before production.
- Notification delivery is not guaranteed under free/prototype restrictions; the most recent test is unresolved.
- Custom CSV filenames, a combined multi-sheet XLSX export, count KPI, multi-level approvals, and production-grade controls are future improvements.
