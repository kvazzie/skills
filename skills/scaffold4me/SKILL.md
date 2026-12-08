---
name: scaffold4me
description: Build something both legible in code and hands-on to try, then connect what the user does as a user to the code that handles it, with a fast loop for experiments.
disable-model-invocation: true
---

# Scaffold for me

The user wants both views of one thing: how it is built (`scaffold`) and how it feels to use (`setup4me`). This workflow runs both and adds what neither gives alone: a **trace** from each user action to the code that handles it, and a fast **experiment loop** for changing the code and seeing the effect.

## Load the parts

Use the `scaffold` and `setup4me` skills. If either is unavailable, load it for this run:

```bash
npx skills use kvazzie/skills@scaffold
npx skills use kvazzie/skills@setup4me
```

## 1. Settle both targets up front

Before writing code, fix the scaffold's question and its concept list, and setup4me's first success. Make sure the concept list covers everything first success exercises. A scaffold that answers the question but can't reach first success fails here.

**Done when:** the question, the concepts, and the first success are stated together, and each part of the first success maps to a concept.

## 2. Scaffold, then set up

Run `scaffold` to completion, then run `setup4me` on the project it produced. Each skill's own completion criteria apply unchanged.

**Done when:** both skills' criteria are met for the same project.

## 3. Trace

Extend the **Try it** list in `SETUP.md`. Give each user action a `path:line` link to the code that handles it, and link back to the matching README Tour entry. The reader should be able to do something, see the result, and jump to the line responsible.

**Done when:** every Try it action has a trace link, and every link points to the line that actually runs for that action.

## 4. Experiment loop

Make changes quick to see. Use the ecosystem's watch or hot-reload mode when one exists, and expose it as a **dev** command next to `up`. Add a **poke** command that triggers the feature without the UI when the feature has a programmatic entry point, such as an HTTP request, a webhook payload, or a CLI call.

Then add an **Experiments** section to `SETUP.md` with 2–3 small edits, each naming the file to change, the change, and what the user should see. Pick edits that show the concepts from step 1 in motion.

**Done when:** you have made each experiment edit yourself, observed the predicted effect through dev or poke, and reverted the edit.

## Report

Give the scaffold report and the setup4me report together, then the dev and poke commands and the list of experiments.
