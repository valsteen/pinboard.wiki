A project is agentic-ready when a capable coding agent, arriving with no conversation history, can:

1. **Understand the intent:** what the product is for, what it deliberately does not do, and why.
2. **Understand the structure:** how the code realizes that intent, and tell the two apart.
3. **Operate it:** set it up, run it, test it, without a human filling gaps.
4. **Read everything it says:** every input and output, including failures, in a form the agent can act on.
5. **Act without breaking it:** mistakes are hard to make, and caught early when made.
6. **Reconstruct what it has been doing:** explain any state it finds, and recover it.
7. **Know which decisions are not its own:** and ask a human well when one comes up.

Each capability rests on the previous ones. Logs an agent can read are useless if it cannot run the program to reproduce them. A runnable program is dangerous if the agent cannot tell a deliberate boundary from a defect.

The goal is not that agents never need humans. It is that a human is needed only for decisions that are genuinely theirs, and that a confused human, guided by an agent, cannot easily lose anything.

## Proportionality

Readiness costs effort. Match it to the project's blast radius: how much state it owns, how many processes or machines touch that state, and how expensive a mistake is to undo.

| Project shape | Minimum readiness |
| --- | --- |
| Script or stateless tool | Plain overview, one run command, machine-readable output or meaningful exit codes, deterministic tests |
| CLI or library that owns files or local state | + strict input/output schemas, failures that say what changed and what to do next, a full validation command |
| Stateful service or long-running process | + transactional effects, append-only history, structured logs with stable codes and correlation identifiers, one diagnostic read, backups |
| State shared across machines or people | + previewable and journaled procedures, version handshakes, per-actor attribution, migrations and moves as reversible procedures |

Adopt the row that matches the project today, and name the trigger that would move it to the next row.

---

## 1. Intent is legible

**Principle.** The product's purpose, users, core flows, non-goals, and known limitations are written down as the *current* contract, where an agent will look for them.

Practices:

- Keep a plain-language product overview that describes what happens now, not how it came to be. History belongs in decision records, not in the story of current behavior.
- Record accepted requirements and decisions next to the work they govern.
- Make limitations explicit: each one states its practical consequence and the observation that would justify reopening it. An agent can then tell a deliberate boundary from a defect, and a defect is never relabeled as a limitation to make it acceptable.
- Leave unresolved intent as a named human question. Never write a guess down as if it were a decision.

**Readiness check.** From the repository alone, a fresh agent can say what the product must do, what it deliberately does not do, and whether a given surprising behavior is a bug, a limitation, or an open question.

## 2. Structure is legible, and tells the same story as the intent

**Principle.** Code, architecture notes, and product overview describe the same thing in the same order. When they disagree, one of them is wrong and gets fixed.

Practices:

- **Narrative parity.** Pick one representative user-visible flow. Its path through the code, from entry to effect, should read in the same order as the product overview describes it. Fix whichever tells the less accurate story.
- **Names are promises** about provenance, timing, durability, and authority. An "observed" value is not a "locked" one; an "accepted" decision is not a "committed" one. Rename misleading internals directly.
- **Decisions are visible.** Each branch that decides what can happen lives in one owner, readable without chasing callbacks, registries, or reflection.
- **Effects are declared locally.** From a function's signature and contract, a reader can tell whether it can mutate state, do I/O, end a transaction, or return an expected rejection.
- **An architecture map** names owners and dependency direction, and a test enforces the direction where it can.
- **Tests express intent, not shape.** They assert observable behavior and rejection contracts, not implementation constants, so an agent reading tests learns what must stay true.

**Readiness check.** Given one user-visible behavior, a fresh agent finds its owner, names the decision point and the effect, and predicts every place it would edit to add one sibling variant.

## 3. The program is operable in one step each

**Principle.** Setting up, checking, and running the program each take one documented command that behaves the same for an agent as for a human.

Practices:

- **One idempotent setup command** builds a checkout-local environment from locked dependencies. When it fails, it names the cause and the recovery.
- **One check command** (or a short documented set) that matches CI. Tests are deterministic: fixed clocks, controlled concurrency, and no dependence on wall-clock time or scheduler speed. A flaky test teaches an agent to ignore failures.
- **Pinned toolchains.** Language, package manager, and linter versions are locked and kept aligned.
- **No ambient dependencies.** No reliance on a global interpreter, an injected import path, or a configuration value that only exists as a runtime fallback. Configuration is written explicitly and read back.
- **The real thing can be driven.** There is a documented way to launch the product and exercise it with fixtures, seeded data, or fake devices, so the agent can observe actual behavior, not only unit results.

**Readiness check.** From a fresh clone, an agent reaches green checks without human help, and a failing check points at its cause.

## 4. Every input and output is agent-legible

**Principle.** Everything the program accepts and emits has a machine form that is strict, versioned, self-describing, and actionable. Human-readable output is a projection of that form, never the source of truth.

Practices:

- **A machine mode for every entry point**, such as `--json`, with strict schemas. Formats the project owns reject unknown fields; external protocols are validated for the fields the project needs.
- **Self-description.** A discovery command lists the available operations with what each one may change (read-only, mutating, repairing) and how much data it touches (focused, whole-project).
- **Results that answer the agent's next question.** Every result, and every failure especially, states:
  - what was observed;
  - whether anything changed, and which surfaces;
  - whether a retry is safe, and in which form (fix the input, refresh the view, reacquire authority, retry as-is, or do not retry);
  - one safe next step, or the exact permission or human decision needed.

  Never suggest a replay after an effect may have committed.
- **Stable codes beside prose.** Machine consumers branch on codes; humans read the message.
- **Canonical data, projected views.** When the program writes both machine and human artifacts, the typed record is authoritative and the Markdown or HTML is regenerated from it.

**Readiness check.** Given a failure result and no source code, a fresh agent can say whether anything changed, whether to retry, and what to do next.

## 5. Effects are hard to get wrong

**Principle.** The program makes mistakes difficult, detects the ones that happen, and never destroys the only copy of anything as a side effect.

Practices:

- **Discover, then act with a receipt.** An agent first reads the legal actions, then acts with the receipt from that read. An action based on a stale view is rejected rather than applied.