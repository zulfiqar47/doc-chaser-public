# doc-chaser

**An AI agent that chases clients for missing documents, so accountants don't have to.**

Accountants and bookkeepers (solo or small firms) lose hours every week chasing
clients (sole traders, landlords, individuals, small companies) for bank statements,
receipts and tax forms. doc-chaser keeps a checklist for each client, drafts polite
reminders naming exactly what's missing, and tracks uploads as they arrive.

**A human approves every email before it is sent.** The AI drafts; people decide.

## How it works (Version 1)
_This is the Version 1 design. The Build progress table below shows what is built so far._
1. Each client has a document checklist.
2. The agent spots what's missing and drafts a reminder.
3. A staff member approves it on the staff console. Nothing is sent before that.
4. The client gets a secure upload link. No login, no password.
5. Uploads are ticked off automatically; staff see who is still missing what.

## Version plan
| Version | What it adds |
|---|---|
| V1 · chase and track | Checklists, approved reminder emails, upload page, "still missing" screen |
| V2 · smarter checking | Checks each upload is the right document, sorts files, WhatsApp/SMS reminders |
| V3 · self-running | Connects to Xero, QuickBooks and TaxDome; staff approve only key actions |

## Safety by design
_Design goals. Each one becomes real, with tests, at the stage shown in Build progress._
- Secrets never touch the code or GitHub (blocked by `.gitignore` and a secret scanner on every commit).
- The AI can only use 8 approved tools. Code, not the AI, decides permissions.
- Every send needs human approval, tied to the exact action, with a 24-hour expiry and an audit log.
- One firm's data never mixes with another's: every record carries a client ID, proven by tests.
- Every AI call is cost-checked before it runs and logged after.
- Made-up sample data only in this project.

## Build progress
Built stage by stage from a 13-stage engineering roadmap. Each stage adds proof to this repo.

| Stage | What                                      | Status |
|---|-------------------------------------------|---|
| 0 | Repos, secret protection, pinned packages | In progress |
| 1 | Settings and data shapes                  | Next |
| 2 | AI client with cost ledger                | |
| 3 | Approved tool list                        | |
| 4 | Agent loop                                | |
| 5 | Human approval                            | |
| 6 | Database                                  | |
| 7 | API, live deploy, staff console           | |
| 9 | Email channel                             | |
| 10 | Attack testing (25+ attacks)              | |
| 11 | Automatic quality gates                   | |
| 12 | Monitoring                                | |
| 13 | Demo videos and final reports..           | |

## What you'll find here as it grows
Architecture diagrams, test and coverage reports, a cost report, a security summary
and short demo videos. The source code is kept in a private repository.