# Workflows and automation concepts

**Design specification only:** these automations have not been verified as enabled in Airtable.

## 1 — Vendor confirmation reminder
**Trigger:** Market date is approaching and participation is Invited or Unconfirmed.  
**Actions:** Queue a reminder to the relevant authorized coordinator; optionally notify the vendor through approved channels.  
**Guardrail:** Do not send messages from a public prototype. Only use opted-in, authorized contacts.

## 2 — Booth conflict detection
**Trigger:** A new booth assignment or an assignment update.  
**Actions:** Find other active assignments for the same booth and market date. Flag conflicts for human review rather than silently overwriting.

## 3 — Attendance tracking
**Trigger:** Coordinator updates participation status.  
**Actions:** Update the appropriate view and summary rollups. Preserve historical status and avoid inventing attendance.

## 4 — Weekly operations summary
**Trigger:** Authorized coordinator requests a weekly report.  
**Actions:** Group market dates, vendor confirmations, cancellations, and booth occupancy. Show raw denominators alongside percentages.

## Testing scenarios
- A vendor attends two dates at the same location: records should stay separate.
- Two vendors are assigned one booth on one date: conflict is flagged.
- A vendor cancels: attendance totals update while history remains intact.
- No confirmed vendors: attendance rate is shown as N/A rather than fabricated.
- A market has zero booths: dashboard handles zero safely.

## Future AI option
An AI assistant could **summarize permitted, non-sensitive records** for an authorized coordinator, but it should never autonomously send vendor communications or change participation records without approval.
