# kvazzie/skills

Personal agent skills for repository conventions, response formatting, and trying new things quickly.

## Skills

### `response-formatting`

The central skill for response formatting. Its description asks agents to apply it to every response. It separates incidental asides and explanations of instructions and limitations from the main response with a Markdown blockquote. It is available for automatic invocation in supporting agents, but selection depends on the agent and is not guaranteed.

### `test-conventions-gate`

An automatically invoked guard for permanent tests. It activates when an agent needs to add a test but the repository does not make the intended test types, runner, layout, naming, style, dependencies, or commands clear. The skill records the evidence for that ambiguity and hands the setup work to a fresh session instead of inventing a convention or hiding a test under `scripts/`.

### `establish-testing`

The explicit workflow used by the fresh session. It researches the repository, interviews the user, installs the agreed test infrastructure, writes `TESTING.md`, adds a short pointer to the applicable `AGENTS.md`, verifies the setup, and returns a small handoff to the original session.

### `scaffold`

An automatically invoked skill for seeing how something works in code. It builds the smallest real project that answers one question, such as what an SDK's API looks like. The project uses current documentation and pinned versions, and its README carries a Tour of `path:line` links in reading order. It proves the code is real with a build and a run that needs no external accounts.

### `setup4me`

An automatically invoked skill for trying something hands-on as a user, such as a self-hosted service or a bot. It works backward from the first success (for example, "the editor is open and you're logged in"), automates every step an agent can take, generates local logins, and puts the start under one command with `check` and `down`. For the remaining steps that need a human, it uses the `wizard` skill when one is installed; otherwise it writes `SETUP.md` steps with deep links. It walks the path itself before reporting.

### `scaffold4me`

The explicit workflow for wanting both views. It runs `scaffold` and then `setup4me` on the same project. It then traces each user action to the line of code that handles it, and adds a fast experiment loop: a `dev` watch command, a `poke` command, and a few small edits to try.

### `semantic-diff`

An automatically invoked skill for reporting a change-set as a semantic pseudo-diff: before/after state grouped by project area, for a reader who treats the implementation as a black box. It fires when the user asks what changed, after implementing or fixing something, and in handoffs or review summaries for someone who was not present for the before-state. It is not literal `git diff` output, code review, or a changelog.

## Install

List the skills:

```bash
npx skills add kvazzie/skills --list
```

Install the skills:

```bash
npx skills add kvazzie/skills \
  --skill response-formatting \
  --skill test-conventions-gate \
  --skill establish-testing \
  --skill scaffold \
  --skill setup4me \
  --skill scaffold4me \
  --skill semantic-diff
```

Use the setup workflow once without installing it:

```bash
npx skills use kvazzie/skills@establish-testing
```

The workflow uses Matt Pocock's `grilling` skill for the interview and `handoff` when a portable file is needed for manual transfer. When either dependency is unavailable locally, the agent loads it for one run with `npx skills use mattpocock/skills@<skill>`.

## Testing setup flow

1. An agent reaches `test-conventions-gate` while working on a test.
2. The skill explains why the repository does not yet provide a safe, unambiguous convention.
3. When the environment supports it, the agent starts a fresh interactive session with the handoff text after the user chooses the current working tree or a new worktree. Otherwise, it creates a portable handoff file for the user to start the session.
4. The fresh session invokes `establish-testing`, settles the decisions with the user, and updates the repository.
5. It returns the handoff text directly to the original session when the environment supports delivery, or creates a portable handoff file for the user to bring back. For a separate worktree, the changes must also be transferred to the original working tree.

The original session may continue production work when the task does not require test-first development. It must leave tests and test infrastructure alone until the setup session finishes.

## Try-it flow

- To see how something is built: `scaffold`.
- To use something as a user: `setup4me`.
- To do both and connect them: `/scaffold4me`, which loads the other two, from `kvazzie/skills` if they are not installed.

## License

MIT
