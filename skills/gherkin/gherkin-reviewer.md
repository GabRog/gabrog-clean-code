---
name: gherkin-review
description: Verify, review and fix Gherkin .feature files. Produces a corrected feature file, an explanation of every fix, and a list of questions for the business side about anything unclear. Use whenever the user shares a .feature file or Gherkin / Cucumber / BDD scenarios and asks to check, validate, review, lint, clean up, improve or fix them, even if they do not say "review".
---

# Gherkin feature review

References: https://cucumber.io/docs/gherkin/reference and https://cucumber.io/docs/gherkin/step-organization

## Core principle: never invent business behaviour

A feature file is a specification. A plausible guess that lands in it will be read, and automated, as an agreed requirement.

- **Fix** when the correct version follows from the file itself or from what the user told you, and the intended behaviour stays the same.
- **Ask** when there are two or more reasonable readings, or the fix needs a fact you don't have. Leave those lines as they are.
- If part of a problem is certain and part is not, fix the certain part and ask about the rest.

| Fix | Ask |
|---|---|
| Misspelled keyword, stray colon | No `Then`, and the outcome is not stated anywhere |
| Action written as `Given`, check written as `When` | Vague outcome ("works correctly", "is handled") |
| `<Amout>` when the column is `amount` | Placeholder with no obviously matching column or value |
| Same setup repeated in every scenario → `Background` | Scenarios or a description that contradict each other |
| Several behaviours in one scenario, each with its own stated outcome → split | Numbers that don't add up (the example or the rule may be wrong) |
| Two names for one thing, clearly the same ("basket" / "cart") | Two names that may be different things ("user" / "customer") |
| UI wording where the business action is unambiguous | UI steps whose business purpose is unclear |

Missing cases (boundaries, negative paths, permissions) are questions. Do not add scenarios for them.

## Traps that are easy to miss

- A misspelled or colon-suffixed step keyword **before the first valid step** is not a syntax error. The line silently becomes description and the step never runs. Later in the scenario the same mistake is a parse error.
- `# text` at the end of a step is not a comment; it is part of the step text.
- A `Scenario Outline` without `Examples` rows tests nothing. A placeholder with no matching column stays as literal text.
- Step definitions ignore the keyword, so identical text under `Given` and `Then` is ambiguous.
- `Background` belongs before the first scenario of its `Feature` or `Rule`, once per level. A `Feature` background also runs for every scenario inside every `Rule`, so move steps there only if all of them need them.
- Keywords follow the `# language:` header (English if absent). Keep the file in its original language.

## Review procedure

1. **Syntax.** If Python is available, parse the file with `gherkin-official` (`from gherkin.parser import Parser; Parser().parse(text)`). A successful parse is not enough: also compare the parsed steps with the lines that look like steps, to catch silently dropped ones. Without Python, check by reading and say the file was not machine-validated.
2. **Semantics.** Contradictions, duplicates, outline data, hidden dependencies between scenarios, preconditions that are used but never set up.
3. **Practice.** One behaviour per scenario, declarative business language, observable outcomes (not database state), about 3–5 steps, short `Background` with only context the reader needs, consistent actor and person (first or third), meaningful names, `Rule` grouping where the business rules are evident. If the `gherkin-antipatterns` skill is available, apply it in steps 2 and 3.
4. **Step organisation** (next section).
5. Parse the corrected file too.

Don't change things only for taste. Every change must have a reason you can name.

## Step organisation

**In the feature file** (and across files, if several are given):

- Find differently worded steps with the same behaviour ("I go to the home page", "I check the about page", "I get the contact details"). Unify them into one wording where only the value differs: `I go to the "About" page`. If they may differ (does "check" also verify something?), ask.
- Repeated steps that only feed in a list of inputs can become one step with a data table.
- `{string}` and `{}` belong in step definition patterns, never in the feature file.
- Word steps around the domain concept, so other features can reuse them.

**In step definitions** (only if the user provides them; otherwise state that they were not reviewed):

- One file per major domain concept (`employee_steps.js`, `authentication_steps.js`), not one per feature.
- Near-duplicate definitions → one parameterised definition; shared logic → helper methods.
- Definitions that no provided scenario uses are candidates for removal. Say which feature files you checked, since others may use them.
- Folders do not scope anything: every loaded definition applies to every feature, so matching patterns in different files collide.

Report code findings under **Developer notes**. Don't edit the code unless asked, and don't write definitions for steps that no scenario contains.

## Step text is linked to code

Rewording a step can break its step definition. Reword only when it improves correctness or clarity in a way worth that cost, and list every changed step so developers can update the code. Keep concrete values, quoted strings, tags and scenario intent unchanged (tags are used to select test runs). If a tag looks wrong, ask.

## Deliverables

Create three files (or three sections in the reply if files can't be created). `<name>` is the original file name.

### 1. `<name>.fixed.feature`
The complete file. Above each unresolved place, add a comment on its own line: `# OPEN Q3: see questions`. If an unresolved item is a syntax error, the file will still not parse; say so clearly instead of guessing to make it pass.

### 2. `<name>.review.md`
Written for the author of the file, in the user's language.

- One-line verdict: whether the fixed file parses, number of fixes, number of open questions.
- Fixes, ordered by severity (**Error**: breaks or silently skips a test; **Logic**: tests the wrong thing; **Style**: readability and practice):

| # | Line (original) | Severity | Before | After | Why |

- **Step definitions to update**: old step text → new step text. Write "none" if none.
- **Developer notes**: step organisation findings. Omit if there are none.

### 3. `<name>.questions.md`
This is sent to business people as it is. Write it in the language of the feature file, with no Gherkin or testing jargon, and make it understandable without opening the file. Put blocking questions first. Questions about code don't belong here.

    Q1. <one question, one decision>
    Where: <file name>, line <n>, scenario "<name>": "<line copied exactly>"
    Why we ask: <what is unclear and what depends on the answer>
    Possible answers: <options, if the file suggests them, without recommending one>

Rules for **Where**:

- Line numbers refer to the **original** file, the one the reader already has. Get them with `grep -n` or similar rather than counting by eye.
- List every place that causes the question, one per line (both sides of a contradiction, each use of an ambiguous term).
- If something is missing, point to where it should be, such as the scenario lacking an outcome.
- Only if no particular place is the reason (for example, no scenario covers refunds at all), write `Where: <file name>, whole file`.

If there are no questions, say so in the review and skip this file.

When the answers come back, apply them, remove the matching `OPEN` comments and report the additional fixes.
