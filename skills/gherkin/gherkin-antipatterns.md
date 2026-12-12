---
name: gherkin-antipatterns
description: Judgement rules for Cucumber anti-patterns in Gherkin scenarios (incidental details, examples that only restate a rule, when to split multiple When/Then, anonymous actors, empty feature descriptions, redundant scenarios and outlines). Use together with gherkin-review whenever .feature files or BDD scenarios are reviewed or written.
---

# Gherkin anti-patterns

A companion to `gherkin-review`, covering only what needs extra judgement. Its core principle applies: never invent business behaviour.

Outcomes: **Fix** (apply), **Ask** (questions file), **Suggest** (list under "Suggestions, not applied" in the review report).

## Incidental details

A detail is incidental if changing or removing it could not change the expected outcome or the reader's understanding of the rule. The scenario's purpose is the yardstick: in a balance check, the password is noise.

- **Fix:** remove it or fold it into a higher-level step (`Given Matt is signed in`). This is the one exception to keeping concrete values unchanged. List what was removed under step definitions to update, since automation may need the value.
- **Ask:** if the detail might matter (age, role, country, date, amount near a limit).

## A rule dressed up as an example

`When I withdraw some money / Then the balance is the original minus the amount` looks precise but has no example. **Ask** for concrete starting values, action and result. Don't make up numbers. The rule itself can move to the feature or `Rule` description if the file already states it.

## Splitting multiple When / Then

Count business rules, not keywords.

| Case | Action |
|---|---|
| Outcomes that must happen together (cash dispensed **and** account debited) | Keep together. Splitting loses the guarantee. |
| Outcomes from independent rules (refund, stock update, warehouse notice) | Fix: one scenario per rule |
| Unclear whether one can happen without the other | Ask |
| Different actors doing the same kind of thing to create one event | Keep |
| Two unrelated events joined by `And` | Fix if each has its own stated outcome, otherwise Ask |

## Anonymous actors

"I", "the user" or "user1" hides who is acting when the system has several roles. **Fix** only if the file makes the role clear; otherwise **Ask** who it is. A role matters more than a name. **Suggest** personas, don't invent them.

## Names and descriptions

- A name that narrates the journey ("Sign up, log in, check balance, log out") signals an unfocused scenario. A good name completes "the one where ..." ("the account is overdrawn").
- A boilerplate "As a / I want / so that" that only repeats the feature name adds nothing. **Suggest** listing the business rules there instead. **Fix** by adding a rule only if it is already stated in the file; a rule inferred from examples is an **Ask**.
- Open questions or uncertainties already written in a description are not clutter. Carry them into the questions file.

## Value of scenarios

Never delete for these reasons; **Suggest** only.

- Several outline rows that exercise the same case, especially in slow UI-driven tests.
- A trivial scenario already covered by another. Name the one that covers it.

## Final check

For each corrected scenario: could someone outside the domain say what behaviour it describes? If not, find what is missing and Fix or Ask.

If many scenarios show UI scripting, placeholder data and vague outcomes, they were probably written after the code or without one of the business, development or testing viewpoints. **Suggest** a joint example workshop, once, without assigning blame.
