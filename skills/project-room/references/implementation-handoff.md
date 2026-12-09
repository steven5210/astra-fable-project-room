# Prepare an implementation handoff

This is the standard preparation for implementation handoffs on both Project Room backends. The operator applies it automatically for a new assignment or substantive correction, including after a resume. Use the checks that bear on the task. For a small change, the affected behavior and the check that proves it can fit in one sentence.

Start from the room's agreed spec and current records. Send the engineer only the resulting task-specific instruction. Routine continuations use the actual delta or `Continue.` through the recorded backend. Planning and exact-spec review follow their existing procedures. The text below can also be copied into a standalone operator chat.

```text
Prepare the next authorized implementation handoff for [outcome or finding].
Use [agreed revision, current candidate and evidence location]. Read the existing
room records for the owner, delegates, tools, budget and required gates.

1. State what the user should observe and cite the requirement or primary
   source that establishes it. Trace one real path from input through the
   writer to the reader that makes the decision. Check the actual callable,
   return shape, fixture state and evidence available at decision time.
   If a missing fact changes the result, name it and continue independent work.

2. Give one owner the connected change and its proof. Split a second lane
   only if the writes, migrations, build outputs, fixtures, services and
   reviewer capacity allow it. Let Fable choose within the authorized model
   and effort settings. Fit the work to the available capacity, including
   handback. Keep coupled updates with one writer.

3. Name the normal entry point, a positive case, and the negative or recovery
   case that distinguishes the intended behavior. Where a regression is
   expected, identify the assertion that should fail and the control that
   should stay green. Check that the harness can compile, load the fixtures
   and run that assertion. Use a script for repeatable checks. If the task
   requires a fresh read before an edit, verify a completed read of unchanged
   bytes and use the available tool restrictions for the edit phase.

4. Ask for the changed source, exact command, observed results and retrievable
   full artifacts with digests in the existing report. Preserve failed attempts,
   skips, unexecuted checks and the next action. If a result reader failed, inspect the original
   output before repeating the suite. Reuse evidence only while its inputs,
   environment and affected behavior still match and the agreed gates allow it.

5. On completion, reconcile the receipt and advance the next authorized task.
   Prefer a completion event or the supported blocking sync. If delivery is
   uncertain, inspect its record before any new send. Distinguish quota,
   tool refusal, harness failure and an unresolved product decision. Give
   Fable the evidence and open decisions together for engineering judgment.
   Preserve final verification, independent acceptance and release authority.
```

**Example.** A correction says that a saved decision can use evidence that arrived too late. Give one worker the writer, the decision reader and the restart proof. Specify two otherwise identical cases with the evidence arriving immediately before and after the decision. Exercise the real write and read across restart. A second worker can independently compare the documented rule with the primary source if both workers can finish without sharing mutable fixtures. Passing a timestamp helper test alone leaves the write and read unverified.

The [AO operator card](ao-card.md) and [legacy guide](legacy.md) describe the operations supported by each backend.
