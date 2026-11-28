# How We Work

This is the playbook for every feature built in this repository. Every agent reads this file before starting work. If an instruction here conflicts with a request, stop and ask the owner.

## 1. The pipeline

Each feature moves through six steps, in this order:

| # | Role | Produces | Writes only in |
|---|------|----------|----------------|
| 1 | **BA** (Business Analyst) | Vision and scope, user stories with `REQ-xxx` IDs and acceptance criteria | `docs/ba/` |
| 2 | **UX** (User Experience) | User flows (`FLOW-xxx`) showing how a user moves through each story | `docs/ux/` |
| 3 | **UI** (User Interface) | Screen specs (`SCR-xxx`) and a **clickable Next.js prototype that uses mock data only** | `docs/ui/`, `prototype/` |
| 4 | **Architect** | Architecture decision records (`ADR-xxx`): stack, data model, APIs, integrations | `docs/architecture/` |
| 5 | **Developer** | Production application code and unit tests that implement the approved REQs | `app/` and its test folders |
| 6 | **QA** (Quality Assurance) | Test cases (`TC-xxx`), test runs and defect reports | `docs/qa/` |

The prototype is for agreeing on look and behaviour. It never calls real services or databases, and production code never imports from `prototype/`.

## 2. Rules

1. **One feature at a time.** A feature is not started until the previous one has passed QA, or the owner explicitly parks it.
2. **Owner approval after every step.** When a role finishes, it stops, summarises what it produced, and waits. The next role starts only after the owner approves. "Approved" means the owner merged that step's pull request (see section 5).
3. **Stay in your lane.** Each role writes only in its own folders (table above). If you find a problem in another role's work, report it to the owner. Don't fix it yourself.
4. **Nothing is invented downstream.** If a needed requirement is missing, stop and ask the owner to send it back to the BA. Don't make it up.
5. **Use the templates** in `templates/`. Copy a template, then fill it in. Don't delete sections; write "N/A" with a reason instead.

## 3. IDs and traceability

| Prefix | Meaning | Created by | Example |
|--------|---------|-----------|---------|
| `F-xxx` | Feature | BA | `F-001` Sign-in |
| `REQ-xxx` | Requirement (one user story) | BA | `REQ-001` |
| `FLOW-xxx` | User flow | UX | `FLOW-001` |
| `SCR-xxx` | Screen | UI | `SCR-001` |
| `ADR-xxx` | Architecture decision | Architect | `ADR-001` |
| `TC-xxx` | Test case | QA | `TC-001` |

- IDs are three digits and never reused, even if an item is deleted.
- Every artifact lists the `REQ-xxx` IDs it covers.
- Code and tests reference REQ IDs in comments or test names, for example `test("REQ-001: rejects empty password")`.
- `docs/traceability.md` (from `templates/traceability-matrix.md`) links each REQ to its flows, screens, ADRs, code and tests. **This is the one shared file.** Each role edits only its own column, and the BA adds the rows.
- A feature is **done** only when every REQ row has at least one TC that has passed.

## 4. Folder layout

```
HOW-WE-WORK.md          this playbook
templates/              blank templates (do not fill in place)
docs/
  ba/vision-and-scope.md
  ba/stories/REQ-xxx-<slug>.md
  ux/flows/FLOW-xxx-<slug>.md
  ui/screens/SCR-xxx-<slug>.md
  architecture/adr/ADR-xxx-<slug>.md
  qa/test-cases/TC-xxx-<slug>.md
  traceability.md
prototype/              Next.js clickable prototype (mock data only)
app/                    production application
```

## 5. Git rules

- **Never commit or push to `main`.** `main` changes only when the owner merges a pull request on GitHub.
- Before starting, update `main` and branch from it:
  ```
  git switch main
  git pull
  git switch -c <role>/<feature-id>-<short-name>
  ```
  For example: `ba/F-001-sign-in`, `ux/F-001-sign-in`, `dev/F-001-sign-in`. Housekeeping uses `chore/<name>`.
- Keep branches short: one role, one feature step.
- Commit with a clear message that names the IDs, for example `BA: add REQ-001..REQ-004 for F-001 sign-in`.
- Push the branch (`git push -u origin <branch>`) and tell the owner it is ready for a pull request. **Agents never merge pull requests.** The owner reviews and merges on GitHub.
- After the merge, delete the branch on GitHub and locally (`git branch -d <branch>`).

## 6. Hand-off message

Every role ends its step with this message, then stops:

```
STEP COMPLETE: <Role> for <F-xxx>
Branch: <branch name> (pushed)
Produced: <list of files>
Covers: <REQ IDs>
Open questions: <list, or "none">
Next step after approval: <next role>
Waiting for your approval.
```
