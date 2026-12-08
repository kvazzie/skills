---
name: scaffold
description: Scaffold a minimal, legible project that shows how a library, SDK, API, or feature works in code. Use when the user wants to see how something is built or what its API looks like, rather than try it as a user.
---

# Scaffold

A **scaffold** is the smallest real project that answers one question about code: _what does this SDK's API look like_, _how does this feature fit together_, _what does an integration with X take_. The reader is the user, learning. The code is the deliverable, so it must be **legible**: the feature sits in plain sight, and everything else stays out of the way.

Running the result as a user (accounts, logins, start commands) belongs to `setup4me`. A scaffold only has to build and prove its code is real.

## 1. Pin the question

State in one sentence what the user wants to understand, and list the concepts that answer it (for a Telegram bot SDK: client setup, command handler, message reply, long polling vs webhook).

**Done when:** the question and its concept list are written at the top of the project's `README.md`.

## 2. Read current documentation

Fetch the primary documentation for every library involved (Context7 first, then official docs). Pin the versions you read about. When the docs offer several ways to do something, use the one they currently recommend and note the alternative in a comment.

**Done when:** every API call you plan to show traces to a doc page for the pinned version.

## 3. Choose the shape

- Use the ecosystem's standard layout and tooling: its package manager, manifest, and test runner. Prefer open standards over vendor-specific tooling.
- Put the project where the user says. Otherwise, create a directory named after the subject in the current working directory.
- Give each concept its own short file or clearly headed section, so a concept is visible without scrolling through plumbing.
- Add nothing the question doesn't need: no extra layers, frameworks, or configuration.

**Done when:** the file tree maps one-to-one onto the concept list, with plumbing in obviously secondary files.

## 4. Write it legibly

- Name things in the domain's words.
- Comment the _why_ of each interesting call, with a link to the doc page it comes from.
- Keep types and data shapes visible at the call site.
- Read secrets and per-user values from the environment. List each one in `.env.example` with a comment saying what it is. Commit `.env.example`; gitignore `.env`.
- Add a **Tour** to `README.md`: an ordered list of `path:line` links, one per concept, each saying what it shows. The Tour is the reading order.

**Done when:** every concept from step 1 has a Tour entry that points to the line where it happens.

## 5. Prove it is real

Install the dependencies and make the project build and typecheck. Exercise the code through a run that needs no external accounts: a test, a dry run, a local mock, or the SDK's own test mode. Code paths that need real credentials only have to compile; `setup4me` makes them runnable.

**Done when:** install, build, and the account-free run all pass. Report the commands you ran and their results.

## Report

Give the user the question, the Tour, the pinned versions, and the one command that runs the account-free check. If they will also want to try it hands-on, say that `setup4me` takes it from here.
