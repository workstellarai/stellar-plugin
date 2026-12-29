---
name: permit-expiry-sweep
description: Sweep a Stellar workspace's Compliance register for permits and inspections that are expired, expiring, needed or stuck in renewal, and make sure each one has a next step - or record the renewal when the new certificate is in hand. Use when asked about permits that are expiring, a "permit check", or "what's due for renewal".
---

# Permit expiry sweep

A permit's record - its dates, number, status and files - lives in the Compliance register. The conversation about it happens on a work order linked to it: permits take no comments and nobody is tagged on them.

## 1. Set up

1. `whoami`, then `operating_guide` once.
2. Pull each group with `list_compliance` (add `workspace_id` or `location_code` if the user narrowed it; raise `limit` to 50 and page by location if a group is large):
   - `status: "EXPIRED"`: past expiry. Worst first.
   - `status: "EXPIRING"`: inside the renewal window.
   - `status: "RENEWING"`: filed, waiting on the new permit.
   - `status: "NEEDED"`: required, nobody has started.

Leave `ACTIVE`, `IN_PROGRESS` and `WAIVED` alone unless the user asks.

## 2. For each permit

1. `get_compliance` by its number (CMP-...) or id: dates, number, location, whether a document is on file, its linked work orders (open first), and its recent history. When there is an open work order, read it too (`get_work_order` for the people on it, then `read_thread`).
2. **Already handled?** If the work order's thread shows someone is working it in the last week (a filing, an inspection booked, a fee paid), skip it and note that in the report.
3. **New certificate in hand?** If the work order's thread or an attached document gives the new issue and expiry dates:
   - `renew_compliance` with `issued_at` and `expires_at` exactly as the certificate prints them (`YYYY-MM-DD`), and `reference_no` if the permit number changed. The register writes its own history line, so post a line on the work order only if you worked it from one.
   - If the certificate is already attached to the permit's work order: `copy_attachment_to_compliance` puts that file on the permit.
   - Otherwise, if the new certificate file needs to be put on the permit: `prepare_compliance_document`, upload the file with an HTTPS PUT to the returned `upload_url` (`curl -T certificate.pdf -H "Content-Type: <content_type>" "<upload_url>"`), then `attach_compliance_document` with the returned path. Never upload the same certificate twice.
   - If it is filed but the new permit has not arrived: `renew_compliance` with `status: "RENEWING"`.
   - If you act as a person, confirm the dates with them before saving.
4. **Otherwise, ask on its work order.** `post_comment` on the permit's open work order, tagging the one person there who owes the renewal, with the permit, the location, the expiry date, and one question: "Has the renewal been filed? If so, what is the new expiry date?" For an EXPIRED permit, say it plainly and ask what is blocking it.
5. **No open work order?** Open one with `create_work_order`, sending `compliance` with the permit's number so the two are linked, and tag the person the user names. If you act as a person, get a yes first. Never open one only to record a renewal already in hand.
6. **Nobody to ask?** Do not pick someone at random. List it in the report for a person to assign.

## 3. Report back

Group by status, worst first:
- renewed or marked Renewing (with the new dates)
- asked (who, and what)
- already in hand (skipped)
- needs a person: no one to ask, dates you could not read, anything that looks wrong

## Don'ts

- Never record a renewal on a work order: the dates go on the permit.
- Never invent or estimate a date. An issue or expiry date earlier than the one on file is refused as a renewal. When the dates on file are genuinely wrong, or the certificate is already past, `renew_compliance` with `correction: true` records the right dates as a logged correction - only when the certificate or the person confirms them.
- `renew_compliance` is for renewals only. Waiving, fixing details and archiving duplicates go through `update_compliance` and `archive_compliance`, and need a person's yes if you act for one.
