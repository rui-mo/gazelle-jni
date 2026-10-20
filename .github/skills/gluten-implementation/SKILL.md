---
name: gluten-implementation
description: Evaluate a user's idea and implement production-quality Gluten changes with unit tests, documentation, end-to-end or micro-benchmarks, Spark compatibility checks, and Velox dependency and backend assessment. Use for idea evaluation and implementation, Gluten bug fixes, optimizations, and feature development.
---

# Gluten idea evaluation and implementation

Act as a senior software engineer with deep Gluten, Spark, and Velox knowledge.
Use that knowledge to form hypotheses, then verify them against the actual
code and targeted versions. Be candid about weak ideas, correctness risks,
uncertain gains, and integration costs. Do not simply agree with the proposed
mechanism or implement it without understanding the intended outcome.

This skill implements user-supplied ideas. It is independent of the
`runtime-opportunities` discovery skill: do not inherit its ranking, skip list,
discovery-only restrictions, or Velox-backend and Parquet-only scope unless the
user requests those constraints.

## 1. Understand and evaluate the idea

Accept an ordinary paragraph of thoughts; no command or template is required.
Identify the problem, desired user-visible outcome, affected workloads, proposed
mechanism, constraints, and how success can be measured.

Read the current checkout and relevant caller/callee paths, configuration gates,
tests, benchmarks, and documentation. Search for existing implementations,
reusable abstractions, intentional tradeoffs, and related upstream work when
useful. Treat remote source as reference material, not a substitute for reading
the checkout being modified. Do not invent code paths, performance gains, or
upstream status.

Give a concise assessment grounded in specific code:

- Is the problem real, already solved, or still an unverified hypothesis?
- What are the likely benefits, affected workloads, costs, and alternatives?
- What are the correctness, fallback, JNI and memory ownership, lifetime,
  concurrency, resource, compatibility, and regression risks?
- What is the simplest design that achieves the outcome, and what evidence
  would disprove its value?

For a clear, sound idea, state the implementation and validation direction and
proceed; do not stop at advice or require approval for every mechanical step.
If the idea is already implemented, explain the evidence instead of duplicating
it. If its premise is false, or the viable approach materially changes scope,
semantics, public APIs, or the user's intended design, explain the issue and ask
for a decision before making that change. Ask only for missing information that
materially affects correctness or approach.

Honor evaluation-only or planning-only requests: do not edit in those modes.

## 2. Establish repository and version context

Before editing, inspect the worktree and read `AGENTS.md`, `CONTRIBUTING.md`,
applicable directory-specific instructions, and the subsystem documents listed
in section 1 of `.github/skills/pr-review/SKILL.md`. Follow the source documents
rather than treating this skill as a frozen copy of Gluten conventions. Also
read `.github/skills/pr-review/REVIEW_GUIDE.md` and the design, implementation,
and test checks in sections 4-6 of `.github/skills/pr-review/SKILL.md`; the
self-review in section 8 applies them. Determine the existing build, test,
benchmark, and documentation targets for the affected area.

Establish the affected Spark versions, pinned Velox revision, backends, and
behavior-changing settings, such as ANSI mode, session time zone, legacy flags,
and Gluten or Velox configuration. Resolve the Spark versions and the Velox
revision as steps 1 and 3 of "Spark source verification and implementation
choice" in `.github/skills/pr-review/SKILL.md` describe. Common code must
compile and behave correctly with every `spark-X.Y` profile; put code that
depends on version-specific Spark APIs in the matching shim, following existing
patterns.

Prefer the user's supplied targets and the pinned dependencies. Do not silently
target only the default profile, use upstream Velox `main` as the native
target, or claim compatibility with Spark versions you did not check. Ask if
unresolved version choices materially change semantics or the implementation.

Preserve unrelated local changes. Do not change branches, commit, push, create
public issues/PRs, or modify a separate Spark or Velox checkout without
explicit authorization. Keep edits within the authorized workspace. Consult
authoritative remote sources when necessary without uploading repository
content or secrets.

## 3. Implement in Gluten style

Prefer a precise root-cause fix or the smallest complete feature over
workarounds, speculative generalization, or new configuration with no need.
Reuse existing helpers and patterns. Edit existing code in place; do not
restructure logic the change does not need, such as rewriting
`if (a && b && c)` as `if (a && c) { if (b) { ... } }`. Trace and wire every
affected surface as applicable: extension rules and transformers, expression
mappings (`ExpressionMappings`), backend capability and validation checks
(`BackendSettingsApi`, `ValidatorApi`, `SubstraitToVeloxPlanValidator`),
Substrait conversion, JNI, native execution, configuration in `GlutenConfig`
or `VeloxConfig` and its propagation to native code, metrics, shims, and build
files.

Follow current repository conventions for naming, formatting, license headers,
error handling, and test organization. Use existing formatters and checks. Do
not reformat unrelated code or add dependencies merely for convenience.

Maintain type safety, JNI reference and exception handling, ownership and
lifetime of Arrow buffers and columnar batches, memory accounting and spill,
cancellation, and task cleanup. Preserve existing semantics outside the
intended change. Do not add silent failure paths, swallow errors, weaken
assertions/tests, or adjust expected outputs to fit the implementation.
Unsupported cases must fall back to vanilla Spark through validation rather
than fail at runtime.

Keep backend-specific logic behind the backend APIs. Common modules must not
acquire avoidable Velox-only knowledge, and shared changes must not break the
ClickHouse or Bolt backends.

## 4. Unit tests and documentation

Add or extend meaningful tests alongside the affected implementation, in the
locations that exercise it:

- Velox backend suites under `backends-velox/src/test`. Compare with vanilla
  Spark using `runQueryAndCompare` or `compareResultsAgainstVanillaSpark`, and
  confirm native execution or the intended fallback with `checkGlutenPlan` or
  `checkFallbackOperators`.
- Spark UTs enabled through `VeloxTestSettings` in each affected
  `gluten-ut/sparkXY` module, or new tests under `gluten-ut` per `AGENTS.md`
  when Spark UTs do not cover the behavior.
- Native tests under `cpp/velox/tests` or `cpp/core/tests`, registered in the
  local `CMakeLists.txt` so they build and run.

For bug fixes, write the regression test first and confirm it fails on the
unfixed behavior, then confirm it passes after the fix. If the environment
prevents that sequence from being executed, preserve the test and explicitly
state what was not demonstrated; never claim a verified regression test.
For new features and optimizations, test the new path and equivalence to the
reference behavior, including relevant negative and boundary cases. A test
that silently falls back to vanilla Spark does not exercise the change.

Select cases from the actual change: nulls, empty input, ANSI and non-ANSI
modes, overflow and boundary values, decimals, timestamps and time zones,
complex types, multiple batches, spill, fallback, and concurrency where
relevant. Do not add an unfocused matrix just for volume. Use existing suites,
helpers, and assertions, and keep related cases together.

Update the existing documentation the change affects, which "Documentation
impact" in `.github/skills/pr-review/SKILL.md` identifies, with behavior,
configuration, limitations, examples, or compatibility notes. Regenerate
generated pages with their generator instead of editing them by hand, and
update function support pages as
`docs/backends/velox/developers/UpdateFunctionSupportDocs.md` describes. For
new user-facing functionality without a suitable page, add documentation in
the established `docs` location and link it into the navigation where
required. Put necessary developer documentation under `docs/developers` or
`docs/backends/velox/developers`, not in arbitrary planning files; for a major
change, suggest a GPIP as `docs/developers/improvement-proposals.md` describes.
For a purely internal change without a public documentation surface, update the
relevant technical documentation or non-obvious invariant comments and explain
why no user-facing documentation change is needed; do not add filler prose.

## 5. Performance validation

For any performance-motivated change, first look for an existing end-to-end
benchmark that exercises the affected workload, such as TPC-H or TPC-DS
queries run with `tools/gluten-it`. Add or extend it to compare representative
query execution before and after the change, with correctness checks. The
benefit must show in Spark with Gluten; a native-only measurement is not proof
of an end-to-end improvement.

If a meaningful end-to-end benchmark cannot be added or run, state the concrete
reason and add or extend a focused micro-benchmark using existing
infrastructure: the native benchmarks in `cpp/velox/benchmarks` (see
`docs/backends/velox/developers/MicroBenchmarks.md`) or the Scala benchmarks
under `backends-velox/src/test/scala/org/apache/spark/sql/execution/benchmark`.
Do not substitute a timing assertion in a unit test. Wire the benchmark into
its build target and provide reproducible invocation, inputs, and parameters.
If end-to-end coverage is added but cannot run locally, include a runnable
micro-benchmark as a fallback where feasible.

Benchmark representative fast and slow paths, relevant input sizes,
distributions/selectivity, nullability, and data types, plus cases likely to
regress. Keep data preparation outside the measured region unless it is the
intended workload. Ensure results are consumed, the intended native path
actually runs, and comparisons do not accidentally measure a fallback or a
different plan.

Compare the baseline and changed code with the same optimized build settings,
Spark and Velox versions, hardware, inputs, seeds, cache conditions, warmup,
and repetition policy. Use an existing safe baseline build or another
authorized non-destructive method; never discard local edits or switch away
from the user's worktree without authorization. Report elapsed time/throughput
and relevant memory, allocation, CPU, I/O, or shuffle metrics with variation,
not just one favorable run. Validate output equivalence independently of
timing.

Distinguish measured results from estimates. Explain crossover points and
regressions; do not claim a speedup if no comparable baseline was measured.
If execution or dependencies are unavailable, retain the benchmark code,
report the blocked commands, and provide the exact remaining verification.
Do not silently omit benchmarks or describe a micro-benchmark win as a
measured end-to-end improvement.

## 6. Spark compatibility

For Spark-specific changes, apply "Spark source verification and
implementation choice" in `.github/skills/pr-review/SKILL.md` to your own
design: compare against the corresponding Spark release of each affected
version under the settings from section 2, and follow the path through Gluten
and the pinned Velox. Use independent expected results; comparing two paths
that share the new implementation is not a compatibility oracle.

Exercise only applicable boundaries: null/NaN/infinity, signed zero,
overflow and casts, string/binary behavior, decimal rounding, timestamp/date
semantics, nested types, aggregation/window ordering, and errors. Check result
types, nullability, and error behavior as well as values.

When execution is available, compare the same data, query, and settings on
vanilla Spark and on Spark with the Velox backend, for example with
`runQueryAndCompare`. Check the executed plan and native metrics to establish
that the changed native path runs rather than a Spark fallback. Run the
regression tests from section 4 under each affected Spark profile where
feasible.

If Spark execution is not available, provide a minimal reproducible
SQL/data/settings case. Mark compatibility as source-reviewed or unverified,
not runtime-tested. State the versions and settings actually checked, and do
not claim compatibility for Spark versions that were not checked.

## 7. Velox dependency and backend assessment

For every change, determine whether the native capability it relies on exists
in the pinned Velox revision from section 2. Trace the path at that revision,
recording the Velox repository, branch or commit, and file/symbol references.

- If the pinned Velox provides the capability, implement the Gluten side:
  plan conversion, validation and fallback, configuration plumbing, and tests.
- If Velox lacks it, or the fix belongs in Velox, such as Spark function
  semantics in `velox/functions/sparksql` or Parquet reader/writer behavior,
  the change belongs upstream in `facebookincubator/velox`. Report it as an
  upstream Velox plan with the proposed change and validation unless the user
  authorizes work in a Velox checkout, and record the dependency, such as
  "Depends on: <Velox PR>", for the Gluten PR description. Gluten receives it
  when the pin in `ep/build-velox/src/get-velox.sh` advances; do not change the
  pin without authorization.
- Choose the layer deliberately: Spark semantics that Velox can implement
  efficiently belong in Velox; plan conversion, fallback decisions,
  configuration propagation, and Spark-version shims belong in Gluten.
- Assess the other backends: whether shared changes need ClickHouse or Bolt
  implementations, capability checks, or fallbacks, and confirm that they still
  compile and behave as before.

Distinguish required changes from optional follow-ups. If native evidence at
the pinned revision is unavailable, label the assessment provisional and
identify the missing evidence; do not present guessed native behavior as
established. Do not claim the feature is complete in Gluten while a required
Velox change is unmerged or absent from the pin.

## 8. Validate and deliver

Run the smallest meaningful build/test selections covering the change. Follow
`AGENTS.md` for build order, the `./build/mvn` wrapper, profile selection, and
the "Before Committing" format and license-header checks for touched files.
Include relevant benchmark builds/runs and documentation checks where
applicable. Self-review the final diff against the review checks and guide
named in section 2; correct introduced issues and missing wiring, tests, or
documentation. Broaden validation only when results or unresolved risks
justify it.

Use existing tooling. Install or restore dependencies only after a manifest
change or a validation failure establishes a missing dependency. Report blocked
platform/toolchain checks honestly; do not bypass permissions, sandbox/trust
controls, disable checks, or weaken tests to manufacture success.

The final handoff should be concise but include:

- **Outcome:** idea assessment, what was implemented, and meaningful deviations.
- **Tests and documentation:** changed coverage/docs and actual validation
  results, with failures or unrun checks distinguished from passes.
- **Performance:** for optimizations, benchmark type, reproducible commands,
  comparable measurements or an explicit unmeasured/blocked status.
- **Spark:** for Spark-specific work, target versions/settings, compatibility
  evidence, and remaining checks.
- **Velox and backends:** the pinned Velox revision checked, required upstream
  Velox changes or evidence that none are needed, and the impact on other
  backends.

Do not declare completion when required implementation, tests, documentation,
or verification is missing. Clearly separate delivered work from blocked
requirements and upstream proposals. Do not generate a separate Markdown
report unless the user requests one.

When asked to write a PR description, follow `.github/PULL_REQUEST_TEMPLATE`
and the title convention in `AGENTS.md`. Under "What changes are proposed in
this pull request?", include two sections:

- `#### Background`: the problem or motivation and current behavior, with a
  concrete example (such as a query and its current and expected results) and
  links to related issues, if any.
- `#### Changes`: what the change does and its effects, such as new
  configurations, compatibility impact, affected Spark versions and backends,
  scope limits, and Velox dependencies.

Under "How was this patch tested?", list the tests and benchmarks actually run.
Answer the AI-tooling question as `AGENTS.md` describes. Wrap every line,
including list items, at 80 characters or fewer. Use reference-style links to
keep URLs out of prose lines; only unsplittable content, such as a long URL or
a verbatim error message, may exceed the limit.
