**The main risk is committing to "test automation" before anyone has defined what that means.** 
## Why you might not deliver

Likelihood is my estimate from what you've described.

| Risk                                                                | Likelihood | Impact   | What to do                                          |
| ------------------------------------------------------------------- | ---------- | -------- | --------------------------------------------------- |
| Scope is undefined ("automate everything")                          | High       | High     | Agree in writing on a prioritised subset            |
| Gherkin is vague, too detailed or UI-driven                         | High       | High     | Review it in week 1 and reject what can't be tested |
| Scenarios don't match the real application                          | High       | High     | Run the critical ones manually first                |
| No environment, access or test data                                 | Medium     | Critical | Make these preconditions with named owners          |
| Application is hard to automate (unstable UI, no API, CAPTCHA, MFA) | Medium     | High     | Do a technical spike in week 1                      |
| Behaviour is still changing                                         | Medium     | High     | Automate only stable features                       |
| Nobody can answer domain questions                                  | Medium     | High     | Get a named business contact                        |
| You are the only person on it                                       | High       | High     | Get a backup and a developer contact                |

## What happens if it isn't delivered

- **Release:** it may be delayed, or go out with regression checked only by hand or not at all.
- **Cost:** defects are found later, and manual testing effort continues.
- **Trust:** the Gherkin stops being living documentation, because nothing shows whether it's still true.
- **Partial delivery:** a flaky suite can be worse than a small one, since people start ignoring failures.

## Questions for management

| Question                                                 | Mistake a bad answer reveals                        |
| -------------------------------------------------------- | --------------------------------------------------- |
| Who wrote the scenarios, and who took part?              | Written in isolation                                |
| Were they written before or after the code?              | Documentation of the build, not of agreed behaviour |
| Has the business reviewed and approved them?             | No shared understanding                             |
| When were they last checked against the application?     | Outdated documentation                              |
| Who updates them when requirements change?               | No ownership                                        |
| Why is automation starting only now, and separately?     | Testing treated as a final handoff                  |
| What decision will the results support?                  | Automation without a goal                           |
| Which business processes must be covered in six weeks?   | No priorities                                       |
| How was the six-week estimate made, and by whom?         | Deadline set without analysing the work             |
| Is there a stable test environment with resettable data? | Testability not planned                             |
| Can developers add test IDs or APIs?                     | Automation left out of the design                   |
| Who maintains the suite after delivery?                  | Treated as a one-off project                        |

Ask these as "so we can plan", not "who got this wrong". You'll get more honest answers.

## What I would promise

Don't promise full coverage yet. In **week 1**, review the Gherkin, get access and automate one scenario end to end. Then commit to a scope. In **weeks 2–5**, automate the highest-risk flows and run them in CI. Keep **week 6** for stabilisation and handover.

When reviewing the files, treat the articles' limits (such as 5–7 steps per scenario) as warning signs rather than strict rules. The more important test is whether each scenario describes one clear behaviour with a verifiable result. Also, your second and third documents are the same article, so they count as one source.

### What to track, and how

| What                                | How                                                       | Automated?         |
| ----------------------------------- | --------------------------------------------------------- | ------------------ |
| Scenarios passed, failed, undefined | Cucumber JSON report saved by CI                          | Yes                |
| Flaky tests                         | Compare results of repeated runs on the same code         | Yes, with a script |
| Progress over time                  | Script that adds each run's totals to a CSV or chart      | Yes                |
| Your changes                        | Git commits tagged with scenario IDs                      | Mostly             |
| AI output kept or rewritten         | A tag per scenario, such as `@ai-kept` or `@ai-rewritten` | Partly             |
| Blockers and waiting time           | Short log: date, blocker, owner, days lost                | No                 |
| Decisions                           | Follow-up email after each meeting                        | No                 |

Git commits don't measure hours worked, so note time roughly, in half days. Spend no more than 10 minutes a day on this.

### Safety nets

1. **Written scope:** agree what "done" means for P1, and treat the rest as optional.
2. **Early checkpoint:** around 23 December, say whether the plan is realistic, with evidence.
3. **Weekly report:** send done, next, blocked and decisions needed, even when the news is bad.
4. **Change rule:** if something is added, something else moves out or the date changes.
5. **Fallback:** if automation slips, offer a manual checklist for critical flows.
6. **Your own cover:** check your contract, notice period and probation terms. If your job seems at risk, get legal advice (in Poland, PIP offers free employment-law advice).

### Questions for management before you start

1. What is the minimum result you'd consider a success?
2. Who decides priorities and accepts the work?
3. What happens if we see that the date won't be met?
4. Which can change if needed: scope, date or people?
5. Who answers my questions about the application, and how quickly?
6. Who helps with environment and access problems?
7. When will I get the Gherkin files, access and tools?
8. What other duties will I have during these six weeks?
9. Is learning the application included in the estimate?
10. How will this work be used in evaluating me?

You could open with: _"I want this to succeed, so I'd like to agree on a few things early and flag risks while we can still act on them."_