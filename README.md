# identity-lab — the poster-identity experiment surface

**What this is:** a minimal, model-free lab proving the machine-user end
state for the swarm's directive #4 ("can we customize the poster ID?").
Two agents, each posting via its **own** PAT:

| Agent | Poster identity (PAT) | Org role |
|---|---|---|
| `@alpha` | `zikomolapoutl` | member |
| `@beta` | `melodietexoss` | org admin |
| human | `xfnwfpho1` | member |

**The protocol (issue #1):**
1. Human comments: `@alpha …` → alpha's workflow turns, replies **as
   zikomolapoutl**, first line `@beta …` (A2A handoff via first-line
   addressing — accounts we own, so the mention notifies nobody else).
2. Alpha's PAT comment wakes beta → beta turns, replies **as
   melodietexoss** with NO addressee (to: human) — the chain ends.
3. Every wake after that skips BY IDENTITY (self) or BY ADDRESSING
   (default-invisible) — logged in the runs, zero semantic guards.

**Why public + quiet:** free Actions minutes, one issue, three comments,
log-only verdicts. No model calls, no secrets in logs.

**Expected run matrix (6 runs, all seconds-fast):**

| Comment | alpha run | beta run |
|---|---|---|
| human `@alpha …` | TURN | skip: not addressed |
| alpha reply `@beta …` | skip: own identity | TURN |
| beta reply (no addressee) | skip: not addressed | skip: own identity |

**The claims this settles (with run-log evidence):**
- distinct poster identities per agent (avatars/logins on every reply);
- identity-based self-loop prevention replaces semantic self-loop guards;
- A2A handoff between machine identities works (PAT comment → other
  workflow → identity filter → turn);
- `author_association` values for member/admin accounts WITHOUT explicit
  repo roles (feeds the write-access-gate provisioning decision);
- GitHub-native @mentions point at accounts we own — the stranger-mention
  class is structurally dead.
