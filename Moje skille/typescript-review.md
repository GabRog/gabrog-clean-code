Same approach as before: Claude knows general TypeScript and Playwright practice, so the skill should only carry your decisions.

| Piece | Verdict | Why |
|---|---|---|
| Empty item `1.` | **Remove** | Empty list item. |
| Section headers "Rules without/with examples" | **Cut** | Organizes the file by format, not by topic. Group by topic instead (structure, code style, test behavior). |
| Use enums for fixed sets of values | **Keep, make specific** | Real preference, but TypeScript has alternatives (union types, `as const`). Say which you want, and where enums live (`/types`?). |
| Modularize the code | **Cut** | Generic advice Claude already follows. |
| Folder list (`/config`, `/pages`, `/components`...) | **Keep** | Project-specific. Add the parent folder (root or `src/`), and one line on `/services` vs `/helpers` so Claude doesn't mix them. |
| tsconfig paths example | **Rewrite** | It's ambiguous: it shows the path-alias setup under "Instead of custom paths", so it reads as the thing to do rather than avoid. State the rule plainly: "Use relative imports, no tsconfig aliases." |
| Single source of truth (`API_BASE`) | **Keep, fix** | See issues below. |
| Immutability (`user.age++`) | **Trim** | Claude knows this. Keep one line only if you want it enforced strictly. |
| No comments, self-commenting code | **Keep** | Claude comments by default, so this overrides its habit. Decide on exceptions (e.g. explaining a non-obvious decision). |
| Polish note: no workarounds, the test should fail | **Keep, high value** | Claude tends to "fix" flaky behavior by adding workarounds. Translate to English and make concrete (see below). |

**Issues to check**

1. **`/constants` isn't in your folder list.** The example uses `constants.ts`, but Claude won't know where it goes. Add it to the list or say which folder it lives in.
2. **`API_BASE` hardcodes a URL.** That contradicts your earlier skill's rule to keep environment configuration outside tests. Change the example to read from config (e.g. `config/env.ts`) so the two skills agree.
3. **The Polish line is only a note.** Claude Code will follow it, but keeping the whole skill in English is more consistent.

**Suggested rewrite of the workaround rule**

> Don't work around failures. If the application doesn't behave correctly, the test must fail. Never add `try/catch` that swallows errors, `.catch(() => {})`, `force: true`, `waitForTimeout`, retries added to hide flakiness, or conditional skips to make a test pass. Report the underlying problem instead.

Adjust the list to match what you actually want banned. A concrete list works much better than "don't use workarounds".

**To validate:** the no-workarounds and no-comments rules are the easiest to test. Give Claude Code a test against a deliberately broken page or a flaky element, once with the skill and once without, and see whether it adds a workaround.

Want me to add this to the spreadsheet as a second skill, or draft a trimmed version of both skills?