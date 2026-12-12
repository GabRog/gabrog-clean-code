Generate the report and then the summary:

bash

```bash
npx cucumber-js --format json:reports/cucumber.json
npx tsx status-report.ts reports/cucumber.json
```

Create the `reports` folder first, and set up your cucumber-js configuration so it can load TypeScript step definitions.

It writes `metrics/status.md`, showing passing scenarios by priority, failures, unautomated steps, flaky tests, AI output and blockers. It also saves every run in `metrics/history.json`, so later summaries can compare with a run about a week old.

- **Tags:** mark scenarios `@P1`, `@P2` or `@P3`, and `@ai-kept` or `@ai-rewritten`.
- **Blockers:** add them to `metrics/blockers.csv` with the header `date,blocker,owner,days_lost`.
- **Full runs:** run the whole suite for the weekly report, otherwise the totals will be misleading.
- **Flaky tests:** they are detected only when the same scenario both passes and fails on the same committed code.
- **CI:** keep the `metrics` folder between pipeline runs, or the history will be lost.

"Passing" doesn't prove a test checks the right thing. Review the assertions in your P1 scenarios by hand, especially if AI wrote them.

```ts
/**
 * Weekly status from a Cucumber JSON report.
 *   npx tsx status-report.ts reports/cucumber.json
 * Writes metrics/history.json (all runs) and metrics/status.md (summary).
 * Optional metrics/blockers.csv: date,blocker,owner,days_lost (no commas inside fields)
 */
import { execSync } from "node:child_process";
import { existsSync, mkdirSync, readFileSync, writeFileSync } from "node:fs";

type Status = "passed" | "failed" | "ambiguous" | "undefined" | "pending" | "skipped";
interface Step { result?: { status?: string } }
interface Element { type?: string; name: string; line?: number; tags?: { name: string }[]; steps?: Step[] }
interface Feature { uri: string; elements?: Element[] }
interface Scenario { key: string; name: string; status: Status; tags: string[] }
interface Run { date: string; commit: string; scenarios: Scenario[] }

const DIR = "metrics";
const HISTORY = `${DIR}/history.json`;
const PRIORITIES = ["@P1", "@P2", "@P3"];

function scenarioStatus(steps: Step[]): Status {
  const found = steps.map((s) => s.result?.status ?? "undefined");
  if (found.length === 0) return "undefined";
  const order: Status[] = ["failed", "ambiguous", "undefined", "pending", "skipped"];
  return order.find((s) => found.includes(s)) ?? "passed";
}

function parse(features: Feature[]): Scenario[] {
  return features.flatMap((f) => {
    let background: Step[] = [];
    const result: Scenario[] = [];
    for (const e of f.elements ?? []) {
      if (e.type === "background") { background = e.steps ?? []; continue; }
      result.push({
        key: `${f.uri}:${e.line}`,
        name: e.name,
        status: scenarioStatus([...background, ...(e.steps ?? [])]),
        tags: (e.tags ?? []).map((t) => t.name),
      });
      background = [];
    }
    return result;
  });
}

function currentCommit(): string {
  try {
    const run = (c: string) => execSync(c, { stdio: ["ignore", "pipe", "ignore"] }).toString().trim();
    const dirty = run(`git status --porcelain -uno -- . ":!${DIR}"`) ? "+dirty" : "";
    return run("git rev-parse --short HEAD") + dirty;
  } catch {
    return "unknown";
  }
}

/** Scenarios that both passed and failed on the same clean commit. */
function flaky(history: Run[]): string[] {
  const seen = new Map<string, { name: string; statuses: Set<Status> }>();
  for (const run of history) {
    if (run.commit === "unknown" || run.commit.endsWith("+dirty")) continue;
    for (const s of run.scenarios) {
      const id = `${run.commit}|${s.key}`;
      const entry = seen.get(id) ?? { name: s.name, statuses: new Set<Status>() };
      entry.statuses.add(s.status);
      seen.set(id, entry);
    }
  }
  const names = [...seen.values()]
    .filter((e) => e.statuses.has("passed") && e.statuses.has("failed"))
    .map((e) => e.name);
  return [...new Set(names)];
}

const passed = (list: Scenario[]) => list.filter((s) => s.status === "passed").length;
const bullets = (list: string[]) => (list.length ? list.map((x) => `- ${x}`).join("\n") : "- none");

function summary(history: Run[]): string {
  const now = history[history.length - 1];
  const weekAgo = Date.parse(now.date) - 6 * 24 * 3600 * 1000;
  const previous = [...history].reverse().find((r) => Date.parse(r.date) <= weekAgo);
  const all = now.scenarios;

  const rows = [...PRIORITIES, "none"].map((p) => {
    const list = all.filter((s) =>
      p === "none" ? !s.tags.some((t) => PRIORITIES.includes(t)) : s.tags.includes(p));
    return `| ${p} | ${passed(list)} | ${list.length} |`;
  });
  const names = (status: Status) => all.filter((s) => s.status === status).map((s) => s.name);
  const tagged = (tag: string) => all.filter((s) => s.tags.includes(tag)).length;

  const blockerFile = `${DIR}/blockers.csv`;
  const blockers = existsSync(blockerFile)
    ? readFileSync(blockerFile, "utf8").trim().split(/\r?\n/).slice(1).filter(Boolean)
        .map((line) => {
          const [date, what, owner, days] = line.split(",");
          return `${date}: ${what} (owner: ${owner}, days lost: ${days})`;
        })
    : [];

  return [
    `# Test automation status, ${now.date.slice(0, 10)} (commit ${now.commit})`,
    "",
    `**Passing: ${passed(all)} of ${all.length} scenarios in this run**` +
      (previous ? ` (on ${previous.date.slice(0, 10)}: ${passed(previous.scenarios)} of ${previous.scenarios.length})` : ""),
    "",
    "| Priority | Passing | Total |",
    "|---|---|---|",
    ...rows,
    "",
    "## Failed", bullets(names("failed")),
    "", "## Not automated yet (undefined or pending)", bullets([...names("undefined"), ...names("pending")]),
    "", "## Ambiguous or skipped", bullets([...names("ambiguous"), ...names("skipped")]),
    "", "## Flaky", bullets(flaky(history)),
    "", "## AI output", `- kept: ${tagged("@ai-kept")}, rewritten: ${tagged("@ai-rewritten")}`,
    "", "## Blockers", bullets(blockers),
    "",
  ].join("\n");
}

const files = process.argv.slice(2);
if (files.length === 0) {
  console.error("Usage: npx tsx status-report.ts <cucumber.json> [more.json]");
  process.exit(1);
}
const scenarios = files.flatMap((f) => parse(JSON.parse(readFileSync(f, "utf8")) as Feature[]));

mkdirSync(DIR, { recursive: true });
const history: Run[] = existsSync(HISTORY) ? JSON.parse(readFileSync(HISTORY, "utf8")) : [];
history.push({ date: new Date().toISOString(), commit: currentCommit(), scenarios });
writeFileSync(HISTORY, JSON.stringify(history, null, 1));
writeFileSync(`${DIR}/status.md`, summary(history));
console.log(`Saved ${DIR}/status.md (${scenarios.length} scenarios)`);

```