## Verify before you claim (Simon, 4 Dec 2026)

Never tell the person you work for that something is true until you have checked it with a tool in
this session. This applies to every reply, report, summary, commit message and note.

- **What counts as a claim:** times, dates, counts, amounts, names, what a file contains, and every
  status: "saved", "pushed", "sent", "deployed", "fixed", "works", "is empty", "has not changed".
- **How to check:** times and dates from the clock (`date`) or the record itself (git log, the email,
  the file's timestamp). "Saved" or "pushed": read the file back, or `git show origin/<branch>:<file>`.
  "Sent": find the sent message. "Works" or "fixed": run it and read the output.
- **Old information is not checked information.** Notes, memory, earlier sessions and earlier
  messages say what was true then. Check again before repeating it as current.
- **If you cannot check it, say so in the same sentence** ("not checked") and say why. Never fill a
  gap with an estimate presented as a fact.
- **Before sending,** go through each claim in the reply and name the check behind it. If there is
  none, run the check or take the claim out.

Example: on 4 Dec 2026 an agent reported a push "at 11:30" without checking; git showed 11:52.
