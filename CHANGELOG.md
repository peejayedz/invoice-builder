# Invoice Builder changelog

Every update to the Invoice Builder page is listed here, newest first. The version number also shows at the top left of the page.

## v1.31.2 — 2026-12-02

- Fix: when the app stays open for days, a new invoice you haven't saved yet now moves to today's date and number when you come back to it, open New invoice or save. Before, it could keep the day you first opened it (e.g. Nov 27).
- If you pick the issue date yourself under Invoice details, that date is kept. Saved invoices keep their dates.

## v1.31.1 — 2026-12-01

- Custom due date: in Payment terms choose Pick a due date, then pick the date. It starts one week after the issue date.
- The invoice shows that date as the due date, and Overdue, days late, the Invoices list and emails use it.
- A due date before the issue date is flagged, and the invoice stays On receipt until you fix it. Due on receipt and Net 7/15/30 work as before.

## v1.31.0 — 2026-12-01

- Weekend work: Add weeks lists the Saturday and Sunday of each week, and the weekend right after the last week you billed. Tick a weekend day you worked and type the hours.
- Weekend hours are charged at the hourly rate (it starts with the rate on the client's last invoice). Each weekend day is its own line on the invoice, e.g. Weekend work: Sat, Nov 28, 2026, with the hours, rate and amount.
- Weekend days you already billed are greyed out, and a ticked weekend day needs its hours before it's added.
- Fix: on the phone the Add weeks title no longer gets covered when you scroll the box.

## v1.30.2 — 2026-11-25

- Account history fix: a week that was billed again on a later invoice is now charged only once, so the running balance matches what's really owed.
- A Western Union payment that was split across two invoices shows as one line (one date, one MTCN) in the account history.
- Older invoices without an invoice number show by their date instead (for example Sep 10 invoice) in the list, on the invoice and in the account history.
- Note to client is off for each new invoice. Tick Show a note on this invoice to add one.
- On the phone the app opens on Invoices with the Open filter, so you see what's still owed first.

## v1.30.1 — 2026-11-25

- Account history has more choices: last month, 2, 3, 6 or 12 months, this year, since a date you pick, or from the start.
- In the account history each payment is its own line with the date it was paid, how it was paid and, for Western Union, the MTCN. You can turn the payment details off per invoice.
- Record payment: choosing Western Union asks for the 10-digit MTCN and won't save without it. It's shown as 123-456-7890 on the invoice, in the account history and in Export for accountant.
- Record payment starts with the method the client used last time (for example Western Union for Scott).
- Record payment is shorter: the fee and pesos boxes are gone. Enter the amount you received. Fees and pesos on older payments are kept.
- Weeks billed again from an older invoice are grouped under one heading on the invoice instead of repeating 'unpaid from' on every line.

## v1.30.0 — 2026-11-25

- Fix for totals counted twice: when an older invoice's unpaid weeks are billed again on a later invoice for the same client, they're now linked automatically (like Bill on a later invoice), so Outstanding and the client's Owed count them once. Undo on the older invoice if a link is wrong.
- Click (or tap) the invoice preview to enlarge it. It opens full screen with zoom in and out, Download PDF, and ✕ or Esc to close.
- Works on the Invoices tab, on New invoice, on the phone and in dark mode.

## v1.29.1 — 2026-11-25

- On the phone, step 1 of New invoice now fills the screen, with the saved clients picker on its own line.
- Your saved clients are listed under the form; tap one to fill in their details.

## v1.29.0 — 2026-11-24

- New look on the computer, matching the phone: a cleaner top bar with the app icon, Invoices and Settings in the middle, and + New invoice on the right.
- Invoices: the green Outstanding card, search, filter buttons and a clean list on the left; the open invoice on the right with the amount and status first, Record payment, Email and a ••• menu for everything else, the payments, and the PDF beside them.
- See totals and aging shows the totals, what's owed by how late, totals by client and Export for accountant in place of the list.
- New invoice: one page in order (Client, Work, More options) with the total and Save invoice always in view on the right, above the preview.
- The phone layout is unchanged.

## v1.28.0 — 2026-11-24

- New phone layout: a clean bottom bar with Invoices, a big + for a new invoice, and Settings.
- The Invoices screen on your phone shows one Outstanding card, a search box, quick filters and a simple list. Totals and aging open when you tap See totals.
- Tap an invoice to open it on its own screen: amount and status first, Record payment and Email, the payments, then the PDF. Less-used actions are under •••.
- New invoice on the phone is three short steps: Client, Work and Review, with one big button at the bottom.
- New app icon: a coin and an invoice on green. Reinstall or re-add the app to see it on your Home Screen and Dock.
- The desktop layout is unchanged.

## v1.27.0 — 2026-11-24

- Search for a client on the Invoices tab to see their summary: invoiced, paid, still owed and their last payment (or credit).
- The summary lists each invoice that's still owed, with the weeks it covers. Click one to open it.
- If the same weeks are still owed on more than one open invoice, the summary warns you and tells you how to link them, so they're only counted once.
- Before an email goes out, a popup shows who it's going to, the subject, the attached PDF and the amount, so you can confirm or go back. Scheduled emails show the send time.
- After sending, a popup confirms the email was sent (or scheduled), with the time. If it fails, a popup says so and nothing goes to the client.

## v1.26.1 — 2026-11-24

- Partly paid invoices are no longer marked Overdue. They show Partly paid with the balance left, even after the due date.
- The late count on the Invoices tab and the Overdue total only count invoices with no payment yet. Partly paid balances have their own colour in What's owed, and there's a Partly paid filter.
- Unpaid weeks from a partly paid invoice are still offered when you make the client's next invoice.

## v1.26.0 — 2026-11-20

- Install the Invoice Builder as an app on your MacBook and iPhone: its own icon ("Invoices"), its own window, and the same invoices synced through GitHub.
- Settings → Install as an app shows the steps: Safari File → Add to Dock or Chrome Install app on the Mac, and Share → Add to Home Screen on the iPhone. Chrome and Edge also get a one-click Install app button.
- The app keeps a copy of the page so it opens even on a weak connection, and always checks for the newest version first. Your invoices still come from GitHub; when it can't be reached, Invoices opens read-only.
- Each installed copy asks for your password once, then remembers the device.

## v1.25.0 — 2026-11-20

- New On the invoice section. Account history is off unless you turn it on for an invoice: Last 3 months or From the start adds every week billed and every payment received, with the running balance, at the end of the invoice. The last balance is the amount due.
- The account history is saved with the invoice, so the Invoices tab shows exactly what the client received.
- See the client's account: the same weekly table, for you, under On the invoice.
- Hourly work can show Hours and rate (as before), Hours only, or Amounts only for fixed-rate work.
- Unpaid weeks billed again on a new invoice now say where they came from, e.g. Week of Oct 19 – 23, 2026 — unpaid from 2611-002.

## v1.24.0 — 2026-11-20

- Add weeks: one button that starts the day after you last billed the client, lists every week with a checkbox, and only ever adds. Weeks you already billed are greyed out.
- Short weeks (a holiday, or dates starting midweek) are charged per day worked, or as a full week if you choose.
- Rows billed by the hour show the sum (e.g. 10 hrs × $8.00/hr) and warn when the hourly rate is missing. Clear all work asks first.
- Fixed: removing an unpaid week you added from an older invoice no longer marks that invoice as moved. Only what is actually on the new invoice is moved, so the money is never lost from Outstanding.
- Only overdue invoices are offered for billing again, not ones that are still within their payment terms.
- Overdue status with days late, an Overdue total and a breakdown of what is owed by how late it is.
- Record payment: choose Wise, Western Union or Other, add the reference or MTCN, the fee and the pesos that landed. Dates before the invoice or in the future are refused, and extra money is kept as client credit.
- Sent invoices are locked: changes are saved as revisions and you can view the version the client received.
- Void with a reason replaces Delete, so every invoice number stays on record. Mark as unpaid is gone; delete single payments instead.
- Totals by client now add up (Invoiced = Paid + Outstanding), with a check line under the totals.
- Export for accountant: invoices and payments as spreadsheet (CSV) files for the period you picked.
- New Settings tab for your details, payment details, email sending and templates. Create shows only what you need for an invoice; the buttons are now New invoice and Save invoice.
- If GitHub can't be reached, the Invoices tab opens read-only instead of staying locked.

## v1.23.1 — 2026-11-09

- Carried invoices now show how much was paid on them, e.g. "$200.00 paid" above "$600.00 moved to 2611-004-2" in the list, and in the line under the invoice number.
- Each payment shows which weeks it covers, e.g. Covers Aug 31 – Sep 11, 2026 (2 weeks). Payments go to the earliest weeks first, so a carried balance and what's still owed show their weeks too. Record payment previews the weeks before you save.

## v1.23.0 — 2026-11-09

- Schedule an invoice email: in the Email box, tick Send later and pick the date and time. Your Google script sends it from your Gmail with the PDF attached at that time, even if your computer is off.
- Scheduled emails show on the invoice with Change and Cancel. Once sent, the invoice records it like any other email; if Gmail refuses, the invoice says so.
- Updating an invoice that's scheduled sends the new PDF instead. Deleting it cancels the email. Sending now replaces a scheduled email.
- Email sending has a one-time Update your Google script step and a Check script button. The private key and Web app URL stay the same.
- Partly paid invoices now show exactly as you sent them (e.g. $700 Total due). Tick Show the balance due version to see the amount paid and the balance; Download PDF and Email then use that version for a reminder.

## v1.22.0 — 2026-11-09

- Carry balance forward: when unpaid weeks are billed again on a later invoice, mark the old invoice as Carried forward. Its balance is then counted once, on the later invoice, so Total invoiced and Outstanding are correct.
- Carried invoices show a Carried badge and "moved to" the later invoice; the later invoice notes what it includes. Undo is there if you need it.
- When you start a new invoice for a client who still owes money, the Work items section offers to add the unpaid weeks. Payments cover the earliest weeks first, so only the unpaid ones are added. Creating the invoice links the two automatically.
- New Carried forward filter on the Invoices tab. Deleting an invoice that holds carried weeks warns that the old balance will show as owed again.

## v1.21.0 — 2026-11-04

- Password screen lockout: after 5 wrong passwords you wait 1 minute before trying again, with a live countdown.
- Each wrong password after a wait locks it for longer: 5 minutes, then 15 minutes, then 1 hour.
- It shows how many tries are left, and the count resets after the right password or a day with no wrong tries.
- The lockout works per browser, so it slows down guessing; your strong password is still what protects your records.

## v1.20.1 — 2026-11-04

- Invoice numbers now come from the issue date: year, month and day, for example 2611-003 for November 3, 2026. A second invoice with the same issue date gets 2611-003-2. Invoices you already created keep their numbers.
- After you create an invoice, the form shows a note that it's already created, with a Start new invoice button, so you don't update it by mistake.
- Opening the page on a later day starts a new invoice automatically with today's date and the next number. Drafts you haven't created yet also move to today's date.
- Updating an invoice you already created now says so in the confirmation and points to Start new invoice.
- Open to edit no longer resets your email setup, templates or which sections are open.

## v1.20.0 — 2026-11-02

- Partial payments: Record payment on any invoice to enter the amount you received, the date and an optional note. Add more payments as they come in.
- Invoices now show Unpaid, Partly paid (with how much is still owed) or Paid. Filter by Still owed, Unpaid, Partly paid or Paid.
- Totals show Received and Outstanding instead of Paid and Unpaid, so an $800 invoice with $200 paid counts $200 received and $600 outstanding. Received follows the date the money arrived.
- Each invoice lists its payments with a progress bar. Delete a payment you entered by mistake (it asks first).
- The PDF of a partly paid invoice shows the amount paid and the balance due, ready to send as a reminder.
- Invoices you already marked as paid count as paid in full.

## v1.19.1 — 2026-10-30

- If your GitHub token expires or stops working, the sync box now asks for a new token right there, so you can reconnect without leaving the page.
- Before asking, it checks whether another computer already saved a newer token in your records and uses that.
- Connection errors offer Try again plus a link to connect with a new token.

## v1.19.0 — 2026-10-30

- Invoices only opens after a successful GitHub sync. If this device isn't connected, a box asks for your GitHub token first; if GitHub can't be reached, it explains and offers Try again.
- Create invoice also syncs first, so a new invoice always gets the right number and is saved to GitHub.
- Turning off GitHub sync now asks for confirmation.

## v1.18.0 — 2026-10-28

- Email templates: two ready-made ones, Short (my usual) matching the message you already send, and Detailed with payment info. Pick one in the email box and the subject and message fill in.
- Placeholders like {client_first_name} and {period} fill in the client's name and the dates covered, e.g. July 27 - September 18, 2026.
- Email templates section to edit, add or delete templates, choose the default, and preview with the current invoice. Built-in templates can be reset to their original wording.
- Save as template in the email box keeps a message you wrote for next time.
- Templates sync through GitHub, so every computer has the same ones.

## v1.17.1 — 2026-10-28

- Create invoice only saves the invoice; it no longer downloads the PDF. Use Download PDF (top bar, Invoices tab, or the email box) when you need the file.
- Email via Gmail now starts with a Download PDF step so the file is ready to attach. Send now (automatic) still attaches the PDF for you.

## v1.17.0 — 2026-10-28

- Automatic email sending: after a one-time setup with a free Google Apps Script in your own Google account, Send now emails the invoice from your Gmail with the PDF attached. No Gmail tab, no manual attaching.
- Email sending section with step-by-step setup, a ready-to-copy script with a private key, and a Send test email button.
- The setup is saved with your encrypted records, so every computer can send once it's connected.
- Without the setup, Email still opens Gmail in your browser like before.

## v1.16.1 — 2026-10-28

- The invoice number field is labelled Auto-generated.

## v1.16.0 — 2026-10-28

- Confirmation before creating or updating an invoice, showing the number, client, email, dates, items and total.
- Confirmation before deleting an invoice or a saved client, and before starting the next invoice.
- Email an invoice from the page: set To and CC, edit the subject and message, then Open in Gmail sends it from your Gmail. Attach the downloaded PDF there.
- Each invoice records when and to whom it was emailed.
- CC emails field under Bill to, saved with each client.
- Every section of the form can be hidden or shown; hidden sections show a one-line summary. Show all / Hide all at the top. Your choice is remembered.

## v1.15.1 — 2026-10-28

- Invoice numbers are always automatic; the Auto checkbox and manual typing are removed.
- Before giving a new invoice its number, the page checks GitHub for invoices made on other computers, so two computers never use the same number.
- Each new invoice is saved to GitHub right away, before the PDF downloads.

## v1.15.0 — 2026-10-28

- New invoice number format: year, month and a running number, for example 2610-001 (October 2026, first invoice). The count starts again at 001 each month.
- The next free number is worked out from your saved invoices, so it's the same on every computer. Numbers of deleted invoices aren't reused.
- Warning before an invoice with a number that's already used replaces the old one.
- After Create invoice the number stays on that invoice; Start next invoice moves to the next number.
- Invoices you already sent keep their old numbers.

## v1.14.0 — 2026-10-28

- Invoices tab: filter by date with a calendar picker (From and To), plus quick periods: this month, last month, last 30 days, this quarter, this year and last year.
- Totals, the per-client breakdown and the invoice list all follow the selected dates.
- Average invoice amount replaces the This year box (use the This year period instead).

## v1.13.0 — 2026-10-28

- Invoices tab: totals for all invoices (total invoiced, paid, unpaid, number of invoices) and a per-client breakdown.
- Totals are saved with your records in GitHub, so every computer shows the same numbers.
- Version number and this What's new list at the top left of every page.
- Today's date and live time in Philippine time (12-hour clock) at the top right.
- CHANGELOG.md in the GitHub repo records every update.

## v1.12.0 — 2026-10-28

- Invoices and saved clients load from GitHub every time you unlock the page, even on a new computer or after the browser clears its data.
- The GitHub connection is stored inside your encrypted records, so you only connect once.
- The page asks the browser to keep its saved data.

## v1.11.0 — 2026-10-27

- Fill from a date range: adds every week (Mon–Fri) or every weekday between two dates.
- Form order now matches the invoice: Invoice, Bill to, Work items.
- Messages appear at the bottom of the screen and fade out.
- Warning when items have hours but no hourly rate.
- Bonus or discount moved into its own section.
- Short notes sit beside the totals, so an 8-week invoice fits on one page.

## v1.10.0 — 2026-10-27

- GitHub sync: invoices and saved clients are saved to the repo, encrypted with your page password.

## v1.9.0 — 2026-10-27

- Invoices tab with search, paid/unpaid filter and a preview of each invoice exactly as it was sent.

## v1.8.0 — 2026-10-27

- Create invoice button saves a record and downloads the PDF.
- Invoice history with paid/unpaid status, re-download, open to edit and delete.

## v1.7.1 — 2026-10-27

- Your name, address, phone and email are filled in by default.

## v1.7.0 — 2026-10-26

- Clearer invoice layout with labelled From and Bill to sections.
- How to pay (Wise) section with account holder, bank name, account and routing numbers.
- Option to hide the full bank details.

## v1.6.0 — 2026-10-26

- Password lock on the GitHub page, with Remember this device and a Lock button.

## v1.5.0 — 2026-10-26

- Bank details pre-filled; removed the Pay via line.

## v1.4.0 — 2026-10-26

- Work items can be a week, a single day, or a description with no date.
- Saved clients.

## v1.3.0 — 2026-10-26

- GitHub Pages version with backup and restore of your details.

## v1.2.0 — 2026-10-26

- Hours are optional: bill a flat amount per week instead.

## v1.1.0 — 2026-10-26

- Invoice numbers are created automatically from the issue date and client initials.

## v1.0.0 — 2026-10-26

- First version: invoice form, live preview and PDF download.
