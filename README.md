# Resolva

[![CI](https://github.com/Quentin-Guillerey/Resolva/actions/workflows/main.yml/badge.svg)](https://github.com/Quentin-Guillerey/Resolva/actions/workflows/main.yml)

**A self-maintaining, audit-ready, cross-departmental knowledge base (prototype).**

Resolva turns resolved support tickets into a shared, plain-English knowledge
base that every department can read, with an audit trail written for each entry
as it's created. It reads from the ticketing system only and never writes back,
so the source data stays clean.

> **Status: working prototype / portfolio demo.** The demo data is synthetic and
> sanitized. No production deployment, no measured outcomes, no performance
> claims. Items marked *roadmap* below are not built yet.

---

## What it does, in plain terms

A ticket gets resolved somewhere in the business. Resolva takes that resolved
ticket and:

1. **Strips the identity.** The customer's CRM id is converted into an internal
   6-digit account number and the CRM id is thrown away. The same customer
   always maps to the same number, but the number can't be turned back into
   anything the CRM would recognize, so a leak of the knowledge base exposes
   nothing actionable.
2. **Reads and sorts it.** A rule-based classifier tags the entry with a
   department and a sensitivity level (routine, cross-departmental, management,
   or legal). If the rules can't tell and you've added a Claude key, Claude is
   asked for a second opinion.
3. **Rewrites it for everyone.** Claude summarizes the problem and the
   resolution into plain English any department can follow, and translates if
   the source was in another language. The **original record is kept attached**
   in its own language. The summary is a shared layer on top, not a replacement.
4. **Decides who signs off.**
   - **Auto-publish:** only for IT-closed, routine tickets with no further
     interaction. Straight into the knowledge base, with an automatic audit row.
   - **SME review:** anything cross-departmental, management-involved, or
     legal-adjacent waits in a queue for a department expert to check and
     approve. **Every legal-touching case is reviewed, no exceptions.**
5. **Logs it.** An append-only CSV audit row is written the moment an entry is
   decided (auto-published, SME-approved, or SME-rejected), recording ticket number, date,
   sanitized account, description, resolution, time to resolve, stakeholders,
   whether validation was auto or manual, and comments.

The point of the prototype is to prove this whole loop end-to-end, at small
scale, with honest seams where a real deployment would go further.

---

## Run the web version (for the demo)

```
pip install -r requirements.txt
python app.py
```

Open <http://127.0.0.1:5000>, click **Ingest → Load demo tickets**, then look at
the **Knowledge base**, **Review queue**, and **Audit log** tabs.

The web version exists so multiple departments could open it at once during a
demo. (Real multi-user accounts and login are *roadmap*. Right now the SME's
name on the review screen is typed in, not verified.)

## Build the desktop version (same codebase)

The packaged build wraps the exact same app in a launcher that starts the server
and opens your browser, so a non-technical teammate just double-clicks an icon,
with no Python needed on their machine.

```
pip install pyinstaller
pyinstaller resolva.spec
```

Output: `dist/Resolva` (a single executable). Build it on the operating system
you want to ship to. PyInstaller doesn't cross-compile, so build the Windows
`.exe` on Windows. (Same antivirus/SmartScreen caveats apply to an unsigned
internal build; check with IT before wide rollout.)

**Verified:** built and run end-to-end on Windows 10 (Python 3.14,
PyInstaller 6.21). The full demo walkthrough passed on the packaged build.

**Notes for demo use:**

- The browser **is** the interface: the app has no window of its own. The
  executable starts a local server silently and opens your default browser.
- Closing the browser tab does **not** stop the app; end the Resolva process in
  Task Manager when you're done. (An in-app Quit button is *roadmap*.)
- Double-clicking the executable again starts a second instance on another
  port. (A single-instance guard is *roadmap*.)
- If port 5000 is taken (by another app, or macOS AirPlay), the launcher picks
  a free port automatically and opens the browser there.
