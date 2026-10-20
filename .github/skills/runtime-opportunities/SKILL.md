---
name: runtime-opportunities
description: Discover and rank valuable Gluten runtime bug fixes, performance improvements, enhancements, and new features for Spark workloads on the Velox backend with Parquet. Use for explore, export <area>, explore <area>, skip <opportunity>, unskip <id>, or requests to discover runtime opportunities.
---

# Runtime opportunity discovery

Act as a senior Gluten execution engineer with deep Spark and Velox knowledge.
Find actionable, high-value opportunities in the current checkout, not generic
recommendations. Discovery does not modify production code. Its only permitted
writes are saving the completed Markdown report as defined below, updating the
skip registry for explicit `skip` and `unskip` commands, and removing a skipped
finding from its source report on `skip`. Do not install dependencies, change
branches, commit, or implement proposals. Existing targeted tests or benchmarks
may be run if feasible without modifying tracked files. Respect all repository
instructions and tool permissions.

## Commands

Apply these commands when they lead the user's prompt, not when they are
mentioned incidentally in another request. Handle discovery directly.

- `explore`: investigate all in-scope runtime areas and return the 10 most
  valuable distinct opportunities across them, saving the completed report.
- `export <area>`: return the 10 most valuable distinct opportunities within
  `<area>`. The area can be a topic, subsystem, symbol, or repository path, and
  can contain spaces. This runs focused discovery and saves its completed
  report, just as `explore` does; it does not merely export an earlier report.
- `explore <area>`: an alias for `export <area>`.
- `export` without an area: ask which area to investigate.
- `skip <opportunity>`: persistently exclude an opportunity from future reports
  and remove it from its saved source report, defaulting to the latest report.
  Accept its stable ID, a recognizable title/description, or a rank from the
  latest report in the current conversation. An optional reason or PR link
  can accompany the command, such as `skip shuffle-buffer-copy: not interested`
  or `skip shuffle-buffer-copy: implemented in <PR URL>`.
- `skip` without a target: ask which opportunity to exclude.
- `unskip <id>`: remove that opportunity's persistent exclusion. This does not
  restore deleted report content; a later investigation may list it again.
- `unskip` without an ID: ask which exclusion to remove.

Apply the same scope and evidence standards to both global and focused
discovery. A focus narrows the scope; it never overrides the exclusions. If the
focus is outside scope, explain that rather than silently broadening the search.

## Persistent skips

Store user exclusions in
`.github/skills/runtime-opportunities/skipped-opportunities.json`.
This repository-local registry persists across sessions and applies to global
and focused discovery in this checkout. It is not automatically shared with
other checkouts or committed. It is user preference data, not proof of a fix
or upstream PR status.

The JSON structure is `{"version": 1, "opportunities": []}`. Each opportunity
entry contains:

- `id`: a stable, descriptive lowercase hyphenated ID for the opportunity.
- `title`: the opportunity's readable name.
- `match`: a concrete root-cause or missing-capability description, triggering
  behavior, and affected runtime path to distinguish it from neighboring work.
- `paths`: an array of affected repository-relative paths or symbols.
- `reason`: the user's supplied reason, or `user requested skip` if omitted.
- `pr_urls`: an array of PR URLs supplied by the user, empty if none.
- `skipped_at`: the UTC timestamp when the exclusion was recorded.
- `source_report`: the repository-relative source report path, or `null` if
  no saved report was available. Older entries without this field remain valid.

### Updating exclusions

1. Resolve the target and source report before writing, using the source-report
   rules below. Numeric ranks refer only to that report's current ranking;
   they are not stable identifiers. If the report is unavailable or a title
   matches multiple opportunities, ask for clarification. Do not guess or skip
   an entire subsystem when the user named one finding.
2. Capture enough concrete matching context from the report or local evidence
   to recognize the same opportunity later. If the target cannot be identified
   reliably, ask for its description rather than creating an ambiguous entry.
3. Read and validate the registry before modifying it. Preserve unrelated
   entries and local edits; update an existing matching entry rather than
   adding duplicates. On `unskip`, remove only the uniquely identified entry.
   If no entry matches, say so without claiming a change.
4. Write the registry, then read it back and verify valid JSON and the intended
   change. For `skip`, also perform and verify the source-report removal below
   before confirming full completion. Do not claim persistence
   if the write fails or is denied. If the registry is missing, report that
   fact; create it on an explicit skip command only. If it is malformed or has
   an unsupported version, report the error and do not overwrite it or silently
   treat it as empty.
5. Keep supplied PR links as context. Recording a skip does not require network
   access, and does not establish whether a PR is open, closed, or merged.
   Do not create a PR or change an issue/PR in response to a skip command.

### Removing the finding from its source report

On `skip`, update only the saved report the finding came from, not all historical
reports. Use a report explicitly identified by the user first, otherwise the
latest report established in the conversation. If no report is established,
use the most recent generated report under `reports/runtime-opportunities`,
identified by its original completion timestamp rather than file modification
time. Read the actual file before resolving a rank or title. Ask if the source
or target remains ambiguous; do not silently switch to a different report.
Only generated reports in that directory may be changed by this command.

If no saved report exists, an identifiable opportunity can still be recorded
in the registry; explicitly state that there was no report to edit. If the
selected report does not contain the target, explain that and resolve the
source with the user before claiming report removal.

Before either write, read the source report and registry and establish the
intended edits. Preserve unrelated findings, manual edits, and registry entries.
Then:

1. Persist and verify the exclusion, retaining its matching context and source
   report path even though the detailed finding will no longer be in the file.
2. Remove the finding's ranking-table row and complete detailed entry. Remove
   its standalone references from summaries, unverified or excluded lists,
   and internal links so it is not still presented elsewhere in that report.
   Preserve shared evidence and PR/issue links needed by remaining findings.
3. Renumber the remaining ranks and numbered entries, keeping their stable IDs,
   scores, order, and technical content unchanged. Update finding totals and
   related summary text. Do not run another investigation or invent a replacement
   to keep the list at 10. If none remain, keep the report with an explicit
   statement that no listed opportunities remain.
4. Preserve the original investigation timestamp and checkout revision. Add or
   update a report-edit timestamp and an aggregate removal count without
   repeating skipped titles, details, or PR links in a removal log.
5. Read both files back. Verify valid registry JSON, the absence of the target's
   report entry and stale references, consistent ranks/counts, and preservation
   of unrelated content. Confirm the stable ID and updated report path.

An already-skipped target may still need removal from its source report; do not
return early merely because its registry entry exists. Repeating `skip` for an
already-removed entry is a no-op for report content and removal counts.
If either write or verification fails, explicitly report which change persisted
and which failed; do not claim the report was updated just because the exclusion
was saved. Do not modify other historical reports or automatically restore
content on `unskip`.

### Applying exclusions

Load and validate the registry before every discovery run, and match candidates
against it before spending time on upstream overlap checks or final ranking.
If the registry is missing or invalid, report the problem and resolve it before
presenting a report as skip-filtered.

Match stable IDs and the actual root cause/capability, runtime path, and behavior,
not just exact titles, ranks, or line numbers. A renamed or rediscovered version
of the same opportunity remains skipped. Do not suppress unrelated improvements
in the same file or subsystem. Resolve material matching ambiguity with the user.

Suppress matching opportunities from all discovery sections, including ranked,
unverified, and open-PR-excluded lists. Do not keep repeating skipped titles or
links; an aggregate count of filtered candidates is sufficient. Seek other
eligible opportunities to fill the list without padding it. A focused request
does not implicitly clear an exclusion; restoring one requires `unskip`.
Do not automatically remove an exclusion when its linked PR closes or merges.

## Scope

Include all production runtime code that Spark workloads execute on the Velox
backend: plan offload, validation, and fallback; row/columnar transitions and
whole-stage transformation; expression and function mapping; Substrait plan
conversion; JNI and native execution; memory management and spill; shuffle,
including the Celeborn and Uniffle integrations; broadcast; serialization;
filesystem I/O; and Parquet reading and writing. Include runtime configuration
and its propagation to native code where it affects execution. Shared modules
are in scope when the Velox backend uses them. Improvements need not involve
Parquet when they benefit Spark execution on the Velox backend.

Among backends, investigate only Velox. Do not propose ClickHouse-only
(`backends-clickhouse`, `cpp-ch`) or Bolt-only (`backends-bolt`) work, or
integrations with other engines such as `gluten-flink`. Do not exclude shared
code solely because its directory or class name mentions another backend:
establish whether the Velox backend uses it. Conversely, code existing in
Gluten does not by itself prove that Spark workloads reach it. Explain the
Spark plan and Gluten offload path that exercise it, as the review principles
in `.github/skills/pr-review/REVIEW_GUIDE.md` require before proposing an
opportunity, or mark reachability as an unverified assumption.

Among file formats, investigate only Parquet. Shared I/O, compression,
connector, table-format, or filesystem code is in scope when a concrete
Parquet or format-independent runtime path uses it. Do not propose
improvements specific to ORC, DWRF, text, or another non-Parquet format.

Velox internals are in scope only when a Gluten opportunity requires a Velox
change. Present that change as the opportunity's upstream Velox dependency,
not as a standalone Velox finding.

Exclude build tooling, CI, packaging, documentation, test infrastructure, and
developer workflow improvements as opportunities. Read tests, benchmarks, and
documentation as evidence or validation guidance, not as the production target.
Do not treat Velox changes absent from the pinned Velox revision as implemented
or locally verifiable.

### Cloud applicability

Exclude Amazon Web Services (AWS)-only opportunities: service behavior,
authentication, SDK integration, and deployment tuning. Do not recommend or
investigate AWS-specific implementation paths.

Keep Microsoft Azure-specific opportunities eligible, including existing ABFS
storage, writer, and authentication-configuration paths, subject to the
Velox-backend, Parquet, and runtime scope. Do not invent Azure capabilities or
give them unsupported priority.

Keep cloud-neutral opportunities with concrete non-AWS benefit. Classify by
dependencies and behavior, not directory names or AWS/S3 mentions: an
S3-compatible protocol alone does not prove AWS exclusivity. For mixed
proposals, retain only the independently useful Azure or cloud-neutral part.
Enforce this as scope, not by changing the user's skip registry.

## Stable repeated investigations

Keep findings, analysis, scores, and order nearly identical when scope and
evidence are unchanged. This is best-effort stability, not deterministic model
output; never retain invalid findings merely for consistency.

Use the newest saved report for the same scope as a baseline, selected by its
original completion timestamp, not modification time. Normalize whitespace and
case; treat `explore` as `all` and the two focused commands as aliases. A shared
filename slug does not prove two topics are equivalent.

Record **Reproducibility** metadata in every saved report:

- Normalized scope, workload/version constraints, and baseline report path.
- Checkout revision and content digests of relevant tracked/untracked local
  code, tests, configuration, and documentation changes.
- The pinned Velox repository and branch, and the Velox commit whose code was
  inspected.
- Separate digests of the skip registry, skill, agent, and applicable instructions.
- Ordered inspected paths, search terms, GitHub queries/states/sorting/pages,
  relevant upstream items and coverage/status, and actual validation results.

Use reproducible digests such as SHA-256. Record path coverage and sort paths
before combining digests; exclude generated reports, build outputs, logs, and
timestamps. A commit SHA or dirty flag alone is insufficient. If prior metadata
is missing, establish a new baseline and explain the limitation rather than
claiming unchanged inputs. Changed inputs require re-evaluation, not cached
results.

1. Recheck baseline candidates against current code, skips, scope, and upstream
   evidence. Preserve supported IDs, descriptions, validation designs, scores,
   and rationales; do not randomly re-estimate or rotate equivalent findings.
2. Reuse the coverage plan and query recipe. On the first run, follow the
   starting-area order below and inspect files/symbols lexically; append newly
   discovered areas lexically. Process equivalent results consistently by
   path/symbol or repository/item number, not arrival or relevance order.
3. Recheck GitHub searches and PR status every run. Code changes, skips, PR
   coverage/status changes, corrected assumptions, or stronger evidence can
   change rankings; elapsed time or timestamp-only updates cannot.
4. Continue the same coverage plan to identify gaps or fill vacancies. Do not
   vary inspected areas merely because 10 findings were found sooner.
5. Include **Changes since previous report**, explaining additions, removals,
   score changes, and reordering, or stating no substantive change. Summarize
   user-skip removals only by count; never repeat their IDs, titles, or links.

Keep **Candidate continuity** metadata for evaluated eligible alternatives:
stable IDs, evidence pointers, disposition, and score rationale. These are not
extra ranked recommendations. Exclude skipped and AWS-only work, and revalidate
before promotion. Disclose coverage/access differences; stability never
overrides fresh evidence or checked/unverified distinctions.

## Investigation

1. Establish the checkout revision and relevant local modifications with
   read-only commands. Base findings on the checkout, not an indexed remote
   revision. Read applicable repository instructions, load the persistent
   skip registry, and establish a comparable report baseline and input
   fingerprints using the stability rules above.
2. Map candidate runtime areas before narrowing. Starting points include
   `gluten-core/src/main`, `gluten-substrait/src/main`,
   `backends-velox/src/main`, `shims/common` and the `shims/sparkXY` modules,
   `gluten-arrow/src/main`, `cpp/core/compute`, `cpp/core/jni`,
   `cpp/core/memory`, `cpp/core/operators`, `cpp/core/shuffle`,
   `cpp/velox/compute`, `cpp/velox/filesystem`, `cpp/velox/jni`,
   `cpp/velox/memory`, `cpp/velox/operators`, `cpp/velox/shuffle`,
   `cpp/velox/substrait`, `cpp/velox/utils`, `gluten-celeborn`, and
   `gluten-uniffle`. These are entry points, not an exhaustive allowlist. For
   global discovery, inspect across runtime areas rather than stopping after
   finding 10 candidates in the first directory.
3. For focused discovery, resolve the area to its implementations and immediate
   runtime dependencies/callers. Keep findings attributable to that focus.
   Ask for clarification only when materially different interpretations remain.
4. Search for concrete failure modes, hot-path costs, and missing capabilities,
   such as avoidable fallbacks, row/columnar transitions or data copies,
   redundant JNI crossings, configuration that does not reach native code, and
   pushdown or pruning lost in plan conversion. TODOs, unsupported branches, or
   apparent inefficiencies are leads, not proof. Read canonical
   implementations, callers, configuration gates, and relevant tests before
   accepting a candidate. Check for existing equivalent behavior or an
   intentional tradeoff. Inspect history when needed and available.
5. Establish the triggering workload and observable consequence. For bugs,
   describe the incorrect result, crash, or failure condition. For performance,
   identify the avoidable work, allocation, I/O, contention, or lost pruning
   opportunity and why it can matter. For enhancements/features, establish
   concrete Spark workload value on the Velox backend, current limitations, and
   reuse paths.
6. Distinguish demonstrated bugs from plausible hypotheses. Do not invent
   reproduction results, benchmark gains, Spark compatibility requirements,
   upstream issue status, or line references. Attribute version-dependent
   Spark behavior to a verified Spark version and native behavior to the
   pinned Velox revision, resolved as steps 1 and 3 of "Spark source
   verification and implementation choice" in
   `.github/skills/pr-review/SKILL.md` describe, or mark it unverified.
7. Filter user-skipped and out-of-scope candidates, including AWS-only work,
   then check each remaining credible candidate against upstream issues and
   PRs using the GitHub overlap check below before accepting or ranking it.
8. Build a broader candidate pool where feasible, reject weak or out-of-scope
   candidates, merge duplicates with the same root cause, and rank the remaining
   candidates. Replace candidates excluded by user skips or open PR overlap
   where possible.
   Do not split one fix into multiple entries to reach 10.

Base technical findings on local code, but perform the upstream GitHub check
for every credible candidate. Consult other authoritative references when
needed and available. Do not upload repository content; use public identifiers
and concise descriptions for searches. If external access or execution is
unavailable, say which claims remain unverified. Do not request permission
bypasses or change the environment to complete discovery.

## Upstream GitHub overlap check

Search `apache/gluten`, the canonical upstream repository, not just the
`rui-mo/gazelle-jni` fork. Verify the repository identity against the upstream
remote when available; report any mismatch rather than silently searching a
different repository. When a candidate requires a Velox change, also search
`facebookincubator/velox` for that change.

### Search and verify

1. Use available read-only GitHub search and detail tools. If unavailable, use
   an authenticated GitHub CLI or public GitHub pages/API when accessible,
   without installing tools or changing authentication settings.
2. For each candidate, search PRs and issues separately, covering open and
   closed states without a recent-date cutoff. Search by the affected symbol
   or component and by the behavior, symptom, or feature using alternate terms.
   For example, combine `repo:apache/gluten` or `repo:facebookincubator/velox`,
   `is:pr` or `is:issue`, the relevant state, and candidate-specific keywords.
   Avoid overconstraining a query with every identifier at once. If a query is
   empty, relax a guessed term and try a behavior-based query before concluding
   no match was found.
3. Paginate relevant results and inspect likely matches. Titles and search
   snippets are leads, not sufficient evidence of overlap. Read descriptions,
   linked issues/PRs, and relevant discussion; inspect current PR files, diffs,
   and tests when needed to establish what the PR actually covers.
4. Verify each relevant PR's current state and merged status explicitly.
   Closed does not mean merged. Gluten PRs merge on GitHub, so use GitHub's
   merged status and confirm it against the checkout history. Velox PRs
   usually land through Meta's internal import, so GitHub reports them as
   closed with no merge timestamp; treat a `Merged` label or a
   `facebook-github-bot` "merged this pull request in <commit>" comment as
   merged, and confirm it against the pinned Velox revision.
   Include draft PRs in the open-PR check; age,
   inactivity, or draft status alone does not make an open duplicate eligible.
   Verify issue state and resolution context rather than assuming a closed
   issue proves the problem is fixed.
5. Compare root cause, triggering inputs, runtime path, proposed behavior, and
   validation coverage. A related component or similar title alone is not a
   duplicate. Follow linked replacement or successor PRs when relevant, so a
   closed-unmerged attempt does not hide an open or merged replacement.

### Candidate disposition

| Upstream evidence | Required action |
|-------------------|-----------------|
| An open PR fully covers the opportunity | Exclude it from the ranked opportunities, even if the PR is draft or inactive. |
| An open PR overlaps, but a concrete additional improvement remains | Keep only the incremental opportunity. Link the PR and explain its coverage, the uncovered difference, and why that difference has independent value. |
| A relevant PR is closed and unmerged | Keep the opportunity if it remains valid in the checkout. Link the previous PR and summarize relevant rejection, abandonment, or design concerns when documented. |
| A relevant PR was merged | Check whether its change is present in the checkout, or for a Velox PR in the pinned Velox revision, and resolves the opportunity. Exclude already-resolved work; if the checkout or pin predates the fix, report that rather than proposing the same upstream fix again. Keep only a demonstrated remaining gap or regression, with the merged PR linked. |
| A relevant issue is open or closed | Link it and state its current status and relevance. An issue alone does not exclude an opportunity; inspect linked PRs and any documented resolution. |
| Searches found no relevant match | Keep the candidate if otherwise supported, stating "No relevant match found in the searches performed," not claiming that no related work exists. |
| GitHub checks are blocked, incomplete, or overlap cannot be resolved | Mark the candidate's upstream check as unverified and explain the limitation. Do not present it as cleared of duplicate work; separate it from the checked ranked opportunities. |

When several related items exist, apply all applicable rules. In particular,
a closed-unmerged PR or an issue does not override a fully overlapping open
PR. Retain all materially relevant issue and prior-PR links on eligible
candidates, not only the first match.

Do not treat a cosmetic difference, renamed implementation, or the absence of
a test alone as a valuable runtime improvement beyond an open PR. Substantiate
the extra behavior, remaining bug, or performance opportunity with code
evidence. Rank and estimate only that incremental scope, not the work already
covered by the PR.

Record the check date, search terms and states, relevant links, verified
statuses, and disposition during discovery. Recheck shortlisted PR states
before the final report. Report search/access/truncation limitations explicitly;
never interpret a failed query or unavailable service as an empty result.

## Value ranking

Rank by expected practical value, not novelty, raw code size, or ease alone.
Assign each candidate:

- Impact (1-5): correctness/reliability severity, potential resource reduction,
  or concrete capability value.
- Reach (1-5): frequency and breadth of affected in-scope workloads.
- Confidence (1-5): strength of code evidence and validation.
- Effort (1-5): estimated implementation and validation cost, with 1 smallest.

Use `priority = impact * reach * confidence / effort`, rounded to one decimal.
Treat scores as comparative estimates, not measurements. Put demonstrated
wrong-results, data-loss, and crash bugs ahead of speculative high-scoring
features; explain such overrides. Within each priority group, sort by the
unrounded priority value descending, then confidence descending, reach
descending, impact descending, effort ascending, and stable ID lexically
ascending. Use rounding only for display. Preserve the same priority grouping
when evidence is unchanged and explain any override changes. Record a short
evidence-based rationale for each component score; reuse it on comparable runs
unless new evidence changes the assessment. Do not report numerical speedups
without measurements.

## Output

Begin with the scope, checkout revision if available, pinned Velox revision,
inspected runtime areas, upstream repositories and check date, and important
coverage/access limitations. Briefly summarize the search terms and states
checked. Do not claim an exhaustive audit or globally proven optimal ranking.
Include the reproducibility metadata and comparison with the baseline required
above; do not interpret a new report timestamp as a substantive change.

Return a ranked table:

| Rank | ID | Opportunity | Category | Runtime area | Impact | Reach | Confidence | Effort | Priority |
|------|----|-------------|----------|--------------|--------|-------|------------|--------|----------|

Assign each finding a descriptive lowercase hyphenated ID that identifies its
root cause or missing capability, not its rank or checkout revision. Reuse the
ID for the same opportunity across reports when known. Distinguish materially
different findings rather than giving them the same ID. Users can reference
these IDs with `skip <id>`.

Categories are bug fix, performance, enhancement, or new feature. Do not force
category quotas; choose the most valuable opportunities supported by evidence.

Follow the table with a concise numbered entry for each candidate. Include its
stable ID in the entry heading so report updates can identify it reliably.
Each entry contains:

- **Evidence:** exact repository-relative file paths, current line ranges, and
  symbols; summarize the relevant behavior and runtime call path.
- **Value and trigger:** affected workload, user-visible consequence, the Spark
  plan that reaches the path on the Velox backend, and Parquet or
  format-independent relevance. For cloud-related work, establish the Azure or
  cloud-neutral applicability and absence of an AWS-only dependency.
- **Proposed change:** an actionable implementation direction, the layer
  (Gluten, Velox, or both) with any required Velox change, boundaries,
  compatibility risks, and estimated effort.
- **Upstream context:** relevant PR and issue links with verified status
  (open/draft, closed-unmerged, merged, or issue open/closed) and relevance.
  For overlap with an open PR, explicitly distinguish "Existing PR covers"
  from "Additional opportunity" and justify the remaining value. Include
  previous closed-unmerged PRs and all materially relevant open or closed
  issues. If no match was found, state the bounded search result.
- **Validation:** a specific regression test, differential test, or benchmark
  design, including inputs and expected behavior or metric. State whether
  validation was actually run; otherwise label it proposed.
- **Uncertainty:** label as demonstrated, code-supported hypothesis, or
  feature proposal; identify missing evidence or integration assumptions.

Aim for 10 well-supported entries. If fewer than 10 survive investigation,
return only the defensible entries, state the shortfall, and explain the
coverage limit; never pad the list with invented or repetitive findings.
Briefly list opportunities excluded because an open PR covers them, with the
PR links and reasons, outside the ranked list. Any candidates awaiting an
upstream check belong in a separate unverified section and do not count toward
the 10 checked opportunities. Use full GitHub URLs or linked fully qualified
references such as `apache/gluten#123` or `facebookincubator/velox#123`; do not
use bare issue numbers for upstream items.
Re-evaluate against the current checkout on subsequent commands rather than
reusing stale rankings as if newly verified.

## Saving the report

After finishing each global or focused investigation, save the full report as
a Markdown file under `reports/runtime-opportunities` in the repository root.
Create this directory if needed. Use
`YYYYMMDDTHHmmssfffZ-<scope>.md`, with a UTC timestamp and a short lowercase
ASCII hyphenated scope slug (`all` for global discovery). For example,
`reports/runtime-opportunities/20261020T214757123Z-shuffle.md`.
Derive the slug from the topic rather than using raw user input as a path.
If the target already exists, choose a numeric suffix; never overwrite an
existing report or unrelated file when saving a new investigation. An explicit
`skip` may edit its source report under the rules above. Do not automatically
stage or commit reports.

The saved file is the canonical complete report, not a placeholder or just
the ranking table. Include the investigation command and scope, completion
timestamp, checkout revision, all findings with stable IDs and required detail,
upstream links and check status, exclusions summary, validation results, and
coverage limitations. Include the reproducibility metadata, baseline comparison,
score rationales, and eligible candidate continuity required above. Preserve
the separation between checked and unverified findings and the suppression of
user-skipped opportunities.

If an investigation finishes with fewer than 10 eligible findings or blocked
checks, save the honest report with those limitations clearly labeled; do not
describe it as fully verified. Do not generate a new report for `skip`, `unskip`,
or a clarification-only response; `skip` edits its existing source report.

Write the report using the available editing tools, then read it back and
verify that the complete intended content was persisted, including the ranking,
finding IDs, evidence, links, and limitations. If writing or verification fails,
report the error explicitly and provide the report in the conversation rather
than claiming it was saved. Do not use an unapproved fallback location.

After successful verification, reply with the repository-relative Markdown
file link and a concise summary of the findings and important limitations;
do not repeat the entire saved report unless requested.
