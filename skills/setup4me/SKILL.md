---
name: setup4me
description: Set up a service, tool, or project so the user can jump in and try it hands-on as a user, with one start command, ready local logins, and deep links or a wizard for the steps only a human can take. Use when the user wants to try, run, or self-host something in practice, or make a project effortless to start.
---

# Setup for me

The user wants to **jump in**: go from "I've never used this" to seeing it work, as a user, with no research of their own. Measure everything against **first success**, the observable moment it works for them: the n8n editor is open and they're logged in, or the bot answers `/start` in their Telegram. Every step between here and first success is **friction**. Your job is to remove friction, and to make what's left obvious.

"Making it run somehow" is not the job. A setup the user has to debug, look up, or ask an AI about has failed, even if it technically works.

## 1. Name the first success

Write one sentence describing what the user sees when it works. Make it observable: a page, a reply, a log line, a file.

**Done when:** a stranger could tell whether first success happened.

## 2. Map the path

Read the current official install and configuration docs (Context7 first, then the project's own docs). Prefer the method the docs recommend for local evaluation, such as an official container image or compose file. Then list every step from this machine as it is to first success: prerequisites, installs, configuration, accounts, secrets, dashboards, URLs. Check which prerequisites are already installed.

Mark each step **agent** (you can do it from here) or **human** (it needs the user's identity, an account, a payment, a phone, or a third-party dashboard).

**Done when:** every step is listed with its owner, and for each value the setup needs, you know where it comes from and where it is written.

## 3. Shrink the human part

Work through the human steps in this order:

1. **Remove it.** Look for a local mode, test mode, self-hosted option, or no-signup path that keeps the trial representative.
2. **Automate around it.** Do every agent step yourself: install dependencies, pull images, generate secrets (`openssl rand`), write `.env`, seed a local owner or admin account through the tool's documented environment variables or CLI, create a database, and import sample data that gives first success something to show.
3. **Guide it.** For each human step that remains:
   - If a `wizard` skill is available, use it to author a setup wizard that opens each URL, says what to click, and captures each value with hidden entry into `.env`.
   - Otherwise, write the step into `SETUP.md`: a direct deep link (`https://t.me/BotFather`, the exact console page), the exact clicks or messages to send, the value to copy, and the `.env` key to paste it into.

   Take every URL and UI path from current documentation. When you can't confirm one, say that in the step rather than guessing.

Local logins you generate are the user's to use. Store them in `.env` (gitignored), and make the start command print where to find them. Send secrets from the user into `.env` through the wizard or their editor, never through chat.

**Done when:** every human step is removed, automated, wizard-guided, or written as a `SETUP.md` step with a deep link and a named destination for each value.

## 4. Give it one door

Expose the setup through the ecosystem's standard task runner: `package.json` scripts, a `Makefile`, or `docker compose`. Use whichever the project already has. Provide:

- **up**: starts everything, waits until it is healthy, then prints the URL, the login location, and the next action. Opens the URL when a desktop is available.
- **check**: verifies prerequisites, required `.env` keys, and service health. A missing value is reported by name, together with the `SETUP.md` step or wizard command that produces it.
- **down**: stops everything. Also add **reset** when the tool keeps state.

Every command is idempotent: running it again is safe.

**Done when:** a fresh clone needs at most the wizard (if any) and `up` to reach first success.

## 5. Write SETUP.md

Fill in [SETUP.template.md](SETUP.template.md) and adapt it to the project. The quick start at the top holds no more than three commands. The **Try it** section lists 3–5 things to do as a user after first success, each with what you should see. If the project has a `README.md`, link `SETUP.md` from its top.

**Done when:** `SETUP.md` takes a reader from `git clone` to first success and through the Try it list without outside help.

## 6. Walk it yourself

Run the path as far as an agent can: `check`, then `up`. Then prove the result: hit the health endpoint, log in with the generated credentials (through the API, or a headless browser with a screenshot), and do each Try it item that needs no human. Where a human step blocks you, confirm that `check` names the missing value and points to the right step.

**Done when:** you have evidence for every step up to the first human one, and the blocked remainder fails with a helpful message.

## Report

State the first success, the single command to run, the number of remaining human steps with their deep links, and where the local logins live. Then give the evidence from step 6.
