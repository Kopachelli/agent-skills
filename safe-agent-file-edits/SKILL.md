---
name: safe-agent-file-edits
description: Conflict-aware file editing for coding agents — hash-precondition writes, all-or-nothing preflight, atomic per-file replace, and crash recovery via journal. Use when an agent edits files it didn't just read, runs codemods, or applies generated changes across a workspace.
---

# Safe Agent File Edits

Topics: file-editing, agents, codemods, conflict-detection, atomic-writes, crash-recovery, workspace.

The failure mode this prevents: an agent reads a file, spends 30 seconds generating a patch, writes it — and silently clobbers a change the user (or another agent) made in between. Or the process crashes mid-write and leaves half the files updated. This skill gives you the contract for applying multi-file changes without silent data loss.

## The contract (workspace-edit pattern)

Reference implementation: `workspace-edit` (npm, Node ≥ 18, zero deps).

```ts
import { plan, apply, recover } from 'workspace-edit';

const p = await plan(root, [
  { path: 'src/a.ts', content: newContent },              // expectedHash defaults to "unchanged since plan()"
  { path: 'src/old.ts', content: null },                  // delete
  { path: 'src/b.ts', content: patched, expectedHash: 'sha256:…' },
]);

const result = await apply(p);
if (!result.ok) {
  console.log(result.conflicts); // structured per-file conflicts; NOTHING was written
}

// After a crash:
await recover(root);                          // finalize mode (default)
await recover(root, { mode: 'rollback' });    // all-or-nothing
```

## The four guarantees

1. **Preflight is all-or-nothing.** Every change's expected hash (SHA-256 over exact bytes) is checked before a single byte is written. Any conflict aborts the entire apply and returns structured `Conflict[]` — partial writes never happen silently.
2. **Atomic per-file replace.** Each file goes through temp-file + rename in the same directory. Readers never see a half-written file.
3. **Interrupted applies are recoverable.** Originals are backed up to `<root>/.workspace-edit/` and a journal records intent. `recover()` finishes or undoes the interrupted set.
4. **Path confinement.** Paths cannot escape the workspace root; `..` and absolute-path escapes are rejected.

## Recover modes — pick deliberately

- `finalize` (default): files that reached post-state keep new content; files that didn't are restored. Per-file consistent — right for independent file edits.
- `rollback`: every file returns to pre-apply content. Use when the change set is logically atomic (a refactor where half-applied is worse than none).

## Honest limits — read before relying on it

- **Not a multi-file transaction.** Files become visible one at a time. The journal, not the filesystem, provides recoverability. If you need all-or-nothing visibility, use `rollback` mode or serialize through a lock.
- **Check-then-act window is real.** Another writer can modify a file between preflight and write. The window is small but nonzero. For strict guarantees: re-plan on conflict, or run applies in a quiet workspace (no concurrent editors/watchers).
- **Hashes are byte-exact.** Line endings (CRLF vs LF), BOM, and encoding all affect the hash. A "no-op" edit that changes line endings WILL conflict — that's correct behavior, not a bug.
- **Recovery trusts the journal.** Do not delete `.workspace-edit/` after a crash. Add it to `.gitignore` proactively so it never gets committed.

## Agent workflow integration

```
1. READ files → keep exact bytes (don't normalize)
2. plan(root, changes)           → captures expected hashes
3. apply(plan)                   → if !ok, surface conflicts to the model/user
4. On conflict: re-read, re-plan — never force-apply
5. On crash between steps: recover(root) on next run
```

Key rule for agents: **a conflict is information, not an error to retry through.** Re-read the file, understand what changed, regenerate the patch against current content. Blindly re-applying the same plan will conflict forever.

## When simpler tools suffice

- Single-file edits where you just wrote the file seconds ago → direct write is fine.
- Appending logs → `fs.appendFile`, no preconditions needed.
- Generated files you own exclusively → overwrite directly.

Use this skill when: multiple files, edits based on stale reads, codemods across a repo, agent loops that may be interrupted, or any change where "silently overwrote someone's work" is an unacceptable outcome.

## Anti-patterns

- `fs.writeFile` on a path you read 10 tool-calls ago, no hash check.
- Catching a conflict and retrying the same plan — infinite conflict loop.
- Deleting `.workspace-edit/` to "clean up" after a crash — destroys recoverability.
- Assuming atomicity across files — per-file atomic only; the journal is the multi-file story.
