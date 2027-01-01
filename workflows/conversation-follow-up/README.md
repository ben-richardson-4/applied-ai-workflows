# Conversation Follow-Up

**Status:** In pilot with the team · **Workflow:** 109 active nodes · **Runs:** hourly, 7 AM to 9 PM

Important email threads go quiet, and it is hard to remember who owes whom a reply. This system reads the team's email, works out which threads need a follow-up and when, and writes a draft in the sender's own style. Everything appears on a live dashboard, and a person reviews and sends every message.

The pilot covers business development. It already saves teammates hours on outreach and follow-ups, based on my estimate from team use. Deal and admin follow-ups come next, on the same workflow.

![Follow-up dashboard with two open follow-ups, each showing what is outstanding, a due date, a collapsed draft, and controls to snooze, reassign, delete or never suggest.](screenshots/follow-up-dashboard.png)

*The team's follow-up dashboard. Names, firms and details in this image are fictional.*

## How it works

```mermaid
%%{init: {"look": "classic"}}%%
flowchart TD
  A[New message in a thread] --> B[Rules filter out noise and excluded threads]
  B --> C[Decision model classifies the thread]
  C -->|Confident| T[Type of thread]
  C -->|Not confident enough, or complex| D[LLM reads the thread]
  D --> T
  T -->|Business development: in pilot| F{Follow-up needed?}
  T -.->|Deal and admin: after the pilot| F
  F -->|Later| W[WAITING]
  W -->|Due date arrives| O[OPEN: draft ready on the dashboard]
  F -->|Now| O
  F -->|No| K[CLOSED until a new message arrives]
  O -->|Snooze| W
  O -->|Delete| K
  O -->|Never suggest| X[EXCLUDED even if new messages arrive]
  O -->|Person reviews and sends| A
  K -.->|New message| A
```

1. **Scan.** Each hour, the system reads new messages across the team's mailboxes and groups them into threads. Rules remove automated mail, calendar responses and internal-only threads.
2. **Decide.** A decision model (Jev, from TypeSafe AI) answers fixed-choice questions: what type of thread is this, whose turn is it, and is a follow-up needed? Vendor pitches and other unrelated threads are closed here. If it is not confident enough, or the thread is complex, an LLM reads the thread instead. That can be Claude or an open-weight model served through Ollama, depending on a setting in the configuration workbook.
3. **Schedule.** Code assigns an owner, a due date and a priority. Follow-ups that are not due yet wait.
4. **Draft.** When a follow-up is due, an LLM writes a draft in the owner's style.
5. **Act.** The follow-up opens on the dashboard, where the owner can review the draft, snooze, reassign or dismiss it. Nothing is sent automatically.

## Key design decisions

### One workflow for every type of follow-up

I built the plumbing to assist autonomously with every type of follow-up in our business, and it can be extended to other businesses and types of email. Each type, such as business development, deal or admin, shares the same scanning, classification, scheduling, drafting and dashboard.

Adding a new type mainly comes down to two decisions: what its categories are, and how long to wait before following up in each one. For deal emails, the categories could combine the stage of the deal with the counterparty on the thread:

| Deal stage | Counterparty |
| --- | --- |
| Submission, underwriting, binding or issuance | The client, the client's counsel or the underwriter |

Each combination can have its own timing. For example, an underwriter's question at binding may need a faster follow-up than a client check-in at submission.

Wait times, priorities, exclusions and the decision model's questions live in the configuration workbook, an Excel file. The team can change them without touching the workflow.

### The right tool for each decision

I matched each step to a tool by weighing its strengths, consistency and cost.

| Tool | What it handles | Why |
| --- | --- | --- |
| **Code** | Filtering, ownership, due dates, status | It is deterministic: the same input always gives the same result, at no model cost |
| **Decision model** | Clear, fixed-choice questions. It can handle about 70% of new messages | It costs a fraction of a cent per run, so most messages do not need a more expensive LLM. It also returns a confidence score, so code can tell when not to trust it |
| **LLM** | Complex threads, and drafting. For example, someone writes that they will get back to us on a specific date | These need reading and judgment. A decision model with predefined questions can flag that a date was mentioned, but an LLM can extract the exact date |

Model answers are never used blindly. The LLM must reply in a fixed structure, and code checks the people, owner and dates before anything is saved.

### Memory of every follow-up

An LLM does not remember past runs, so the system keeps its own record. For each follow-up, a data table stores who is involved, whose turn it is, what is outstanding, the owner, the status, the due date and the draft. Each run picks up where the last one stopped.

Sometimes one thread contains separate discussions, such as two people who each need a different answer. The system tracks a separate follow-up for each, so closing one does not lose the other.

### A lifecycle, not a one-time reminder

- **Waiting** follow-ups open on their due date, even if no new message arrives. If someone says "try me in January," that date replaces the usual wait.
- **Closed** threads are not forgotten. A new message sends the thread back through the full decision process.
- **Excluded** threads stay out. "Never suggest" blocks follow-ups on that thread even when new messages arrive, unless someone turns it off.
- **Sending a follow-up restarts the cycle.** The system sees the sent message and decides when to check again.

### People stay in control

The dashboard is where the team reviews and manages follow-ups. The next hourly run carries out each choice:

| Action | What happens |
| --- | --- |
| **Snooze** | The follow-up leaves the dashboard and reopens on the date you choose |
| **Reassign** | The follow-up moves to a teammate, with a new draft in their style |
| **Delete** | The follow-up closes, but a new message can bring the thread back |
| **Never suggest** | The thread is excluded, even if new messages arrive |

### Drafts that sound like the sender

Each teammate has a voice guide and a bank of their own past emails. Code identifies the situation, such as a first nudge or a reply after a meeting, and picks matching examples. The LLM writes only the body, while code adds the greeting, sign-off and signature. If a fact is missing, the model is told to leave a marked placeholder instead of guessing.

### Tested before the team relied on it

I first ran the system in shadow mode, where it recorded what it would have done in a review workbook without acting. I compare the decision model's answers with the LLM's on the same threads, and I have tested cloud and self-hosted models side by side. Confidence thresholds and the choice of model are settings, so I can adjust them as the pilot teaches us more.
