INDRAPROJECTS Task Manager v6 (prototype)

Open index.html in any modern browser. Demo logins are listed under the sign-in form.

New in v6
- Attendance: the date box now accepts a full 4-digit year (2020-2099). Before, the page redrew itself after the first digit and the year could not be typed. All date boxes in the app also stop at 4-digit years.
- Meet Call (new tab for Admin, Team Lead and Staff):
  - Admin can call all team leads. A team lead can call only their own team. Staff cannot start a call. Nobody can call one person alone.
  - Paste your Google Meet link once (use "Create a Meet link" to make one). It is saved, so the next call is one tap on "Call now". The Meet link opens for the caller.
  - Everyone being called gets a full-screen ringing alert (ringtone, vibration, title flash, and a system notification if allowed) with Join and Decline.
  - A small "History" list sits under the call box, only on the Meet Call page. Admin sees all calls, a team lead sees their own and received calls, staff see calls they received (Joined / Declined / Missed).
  - The old video-room "Meeting" box in Team was removed.
- Leave: staff -> team lead -> admin, then the team lead grants it. The team lead can now also reject. End date cannot be before start date.
- Tasks: admin and team leads can both assign tasks. Every task has a Given date and a Deadline (deadline cannot be before the given date). Both show on the task card.

Before going live
- Calls and alerts reach other people only if they use the same browser here, because data is stored in each browser. For real phone-to-phone ringing connect a shared database (for example Supabase) and add push notifications.
- OTP: set SMS_ENDPOINT in the script to send OTP codes by SMS or WhatsApp.
- Passwords are stored as plain text here. Hash them on a server before real use.
