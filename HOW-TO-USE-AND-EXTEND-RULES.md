# Rules: how to use and extend them

A project's own rules live in its `AGENT-RULES.md` files, each beside the `AGENTS.md` nearest the code they govern, which names it, and its potential rules in the `AGENTS.local.md` at its root, which git ignores. The shared rules live in this folder's `*-RULES.md` files, and their potential rules in this folder's own `AGENTS.local.md`, which git ignores too, each under a heading naming the file it would join: `### GENERAL-RULES.md`, `### GO-RULES.md`. Where a project rule and a shared rule disagree, the project rule wins.

## Using the rules

Follow every rule in every rules file the project loads. A **potential rule** is a lesson not yet confirmed: apply it, and say so to the user in your reply, naming the potential rule, so they can confirm it or drop it.

## Counters

A potential rule's line opens with its **counter**: `- [2] A new method takes its name from ...`. A new potential rule starts at `[1]`, as does a line without a counter. When the user answers a reply that named the rule as applied, its counter moves:

- **+1** when the answer raises no objection to it. At `[5]`, promote it.
- **-1** when the answer objects to it or states an opposing rule. At `[-5]`, delete it.

When a counter promotes or deletes a rule, say so in your reply.

An opposing rule is a lesson of its own: add it at `[1]` right below the rule it opposes, its text opening with `Opposes the rule above:`. Where both apply, follow the lower one. Every reply that applies or counts either names both, so the user can reshape them into one rule. When either leaves `## Potential rules`, the other drops its `Opposes the rule above:` opening.

## Extending the rules

A user correcting how you worked is a **lesson**. Record every one:

1. **First correction:** add it as a potential rule at `[1]`, one line under `## Potential rules` in the `AGENTS.local.md` it belongs to: a shared one in this folder's, under the heading of the rules file it would join; one for a single project in that project's, never in an `AGENTS.md` or `AGENT-RULES.md`.
2. **Same correction again:** promote it. Move it out of `AGENTS.local.md`, without its counter, into the rules of the file it would join: a shared one into the rules file its heading names; a project's into the `AGENT-RULES.md` beside the `AGENTS.md` nearest the code it governs, without its correction.
3. **Confirmed or dropped:** when the user confirms a potential rule you applied, promote it; when they drop it, delete it.

A user stating a rule outright ("always", "from now on", "never") makes it a rule at once.

Place each rule by how far it reaches:

- only this project → the project's `AGENT-RULES.md` beside the `AGENTS.md` nearest the code it governs; while potential, the root's `AGENTS.local.md`, under a `### <path>/AGENT-RULES.md` heading when that file is not the root's
- every project in one language → `<LANGUAGE>-RULES.md`, created when the first such rule is promoted; while potential, this folder's `AGENTS.local.md`, under a `### <LANGUAGE>-RULES.md` heading
- every project → `GENERAL-RULES.md`; while potential, this folder's `AGENTS.local.md`, under `### GENERAL-RULES.md`

A project's `AGENT-RULES.md` is created when the first rule arrives in it, and the `AGENTS.md` beside it gets a line naming it, so every agent that reads the one reads the other:

```
Read and follow `AGENT-RULES.md`, beside this file: this folder's rules.
```

An `AGENTS.md` keeps what tells an agent about the code: what it is, where things live, how to build and test it. The behaviour a user taught goes in `AGENT-RULES.md`.

Write a rule as the behaviour to follow, with a short example when one makes it sharper. In a project's own file, the example comes from the project's code, and a potential rule ends with the correction that taught it: `(Taught when ...)`.

A shared file is **synthetic**, so it can be shared under any NDA: every example, name and story in it, and in its repository's commit messages, is invented. Carry a lesson into it with an example made up for it, in a domain such as a bookshop or a mail server, and leave out the correction that taught it. A potential rule in this folder's `AGENTS.local.md` is written the same way, though it never leaves the machine, so promoting it is only a move. A change to a shared file is committed in this folder's own repository.

## Adding the rules to a project

This repository is no submodule of the project: each person clones it once, beside their projects, and each project's `AGENTS.local.md`, which git ignores, points at the clone.

1. Clone this repository beside the project, as `../rules`, unless another project's setup already has.
2. Create `AGENTS.local.md` at the project's root, opening with:

   ```
   Before any work, read and follow ../rules/AGENTS.md, a path relative to this file.
   ```

   The project's potential rules follow under `## Potential rules`.
3. Add it to the project's `.gitignore`:

   ```
   /AGENTS.local.md
   ```
4. Point the project's root `AGENTS.md`, which every agent reads, at it:

   ```
   Before any work, if there is an `AGENTS.local.md` beside this file, read and follow it. In a git worktree, where what git ignores is missing, look for it at the root of the main checkout, the first that `git worktree list` names.
   ```

Git keeps no copy of either `AGENTS.local.md`, the project's or this folder's: each machine has its own, with its own counters, and the shared potential rules count across every project that uses this clone. A session in a git worktree reads and edits the main checkout's.

The rules are agent-agnostic: they live in `AGENTS.md` and `AGENTS.local.md` files and the files those name, never in a file of one agent's own, such as a `CLAUDE.md`, not even one that only points at them.
