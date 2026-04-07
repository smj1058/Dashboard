# Claude Activity Log — Client Workflow

## How It Works

When working on a client task, Claude should:

1. **Identify the client** from the user's request
2. **Look up the client** in the Accounts DB (collection://8668d5ca-6472-4b62-914d-0da55334c72a)
3. **Execute the task** using the appropriate MCP tools (QuickBooks, Tax, Gmail, Outlook, SharePoint, etc.)
4. **Route the output** to the correct database based on activity type (see Output Routing below)
5. **Log the activity** to the Claude Activity Log DB (collection://f9cc7d05-26b0-4c77-b29c-af974a234b77)
6. **Link the output** via the Related Record URL property in the Activity Log

## Output Routing

After completing a client task, write the detailed output to the appropriate database AND create a summary entry in the Activity Log. The Activity Log is always the index — it points to where the real content lives.

| Activity Type | Write detailed output to | Activity Log entry |
|---|---|---|
| Meeting summary / debrief | **Executive Summaries** (collection://44d6ebf0-8ccf-44a8-857c-be4b2955a83b) | Log + link to exec summary page |
| Meeting record / notes | **Meetings Tracker** (collection://2fb49172-8751-80df-b73d-000b4a81281e) | Log + link to meeting record |
| Tax analysis / extraction | **Notes** (collection://41243527-de77-47b0-a2af-f1d316b6fb08) or update related **Tax Engagement** | Log + link to output |
| Tax planning actions | **Tax Planning Actions** (collection://3cc53615-141e-4afe-b27d-bf3efaf9a0e3) | Log + link to action items |
| Financial report / P&L / benchmarking | **Executive Summaries** or **Notes** depending on depth | Log + link to report |
| Email draft | **Client Email Log** (collection://d601d9ff-3cfb-4e25-b8ea-59c50ce3b945) | Log + link to email record |
| Document review / PBC processing | **Notes** (collection://41243527-de77-47b0-a2af-f1d316b6fb08) | Log + link to review |
| File or link received | **Files & Links** (collection://4432a66e-8f29-480b-8bae-9b88525ae841) | Log + link |
| General research / memo | **Notes** (collection://41243527-de77-47b0-a2af-f1d316b6fb08) | Log + link to notes page |
| Deliverable produced | **Deliverables** (collection://c2b26621-771c-4b53-b04c-2e67ddcf7a23) | Log + link to deliverable |
| Task created / updated | **Tasks** (collection://422a0b42-1ac9-4808-9cd6-3f67f62c3d07) | Log + link to task |

**Rule:** Every client task gets TWO writes:
1. The detailed content → the appropriate specialized DB
2. A summary row → the Claude Activity Log (with a Related Record URL pointing to #1)

This keeps the Activity Log clean (summaries only) while the real content lives in the right place.

## Notion Database References

| Database | Collection ID | Purpose |
|---|---|---|
| Accounts | `collection://8668d5ca-6472-4b62-914d-0da55334c72a` | Client hub — central index |
| Claude Activity Log | `collection://f9cc7d05-26b0-4c77-b29c-af974a234b77` | Tracks all Claude-driven activities per client |
| Executive Summaries | `collection://44d6ebf0-8ccf-44a8-857c-be4b2955a83b` | Client executive summary reports |
| Meetings Tracker | `collection://2fb49172-8751-80df-b73d-000b4a81281e` | Meeting records |
| Tax Engagements | `collection://86a76ba1-ce54-411f-be12-5e600b37eee5` | Tax engagement tracking |
| Tax Planning Actions | `collection://3cc53615-141e-4afe-b27d-bf3efaf9a0e3` | Tax planning action items |
| Deliverables | `collection://c2b26621-771c-4b53-b04c-2e67ddcf7a23` | Deliverable tracking |
| Tasks | `collection://422a0b42-1ac9-4808-9cd6-3f67f62c3d07` | Task tracking |
| Notes | `collection://41243527-de77-47b0-a2af-f1d316b6fb08` | Client notes |
| Files & Links | `collection://4432a66e-8f29-480b-8bae-9b88525ae841` | File/link storage per client |
| Client Email Log | `collection://d601d9ff-3cfb-4e25-b8ea-59c50ce3b945` | Email correspondence log |
| Reporting Entities | `collection://9c91286b-e233-45f2-98b0-f065544fb89c` | Sub-entities under an account |

## Activity Log Schema

When logging to the Claude Activity Log, populate these fields:

- **Activity** (title): Brief description of what was done
- **Account** (relation): Link to the client's Accounts record
- **Date**: When the activity occurred
- **Activity Type**: One of: `Tax Analysis`, `Financial Report`, `Meeting Summary`, `Email Draft`, `Document Review`, `Research`, `PBC Processing`, `Tax Planning`, `Executive Summary`, `Benchmarking`
- **Source Tool**: One of: `QuickBooks`, `Tax MCP`, `Notion`, `Gmail`, `Outlook`, `SharePoint`, `Make`, `Manual`
- **Summary**: Key findings or output details
- **Related Record**: URL to the detailed output (Notion page, doc, etc.)
- **Status**: One of: `Completed`, `In Progress`, `Pending Review`, `Failed`

## Views Available

- **Recent Activity** — table sorted by date descending (default working view)
- **By Client** — board grouped by Account
- **By Activity Type** — board grouped by activity category
- **Calendar** — calendar view by date

## Per-Client Filtered Views

For per-client views, add a linked view of the Claude Activity Log on each client's Account page, filtered to that specific Account. This auto-scopes to just that client's activities.
