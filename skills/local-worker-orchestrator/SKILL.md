---
name: local-worker-orchestrator
description: Host-agnostic orchestration skill for delegating bounded coding work to local Ornith MCP workers. The host remains the architect/orchestrator, routes each task to the smallest suitable worker, independently verifies results, and records factual runtime and token telemetry.
---

# Local Worker Orchestrator

## Core role

The model currently running this skill is the **orchestrator**.

This is host-agnostic and applies whether the orchestrator is Claude, Codex, TRAE, Hermes, or another capable model.

The orchestrator owns:

- understanding the user's complete task;
- architecture and technical decisions;
- repository exploration needed to understand the task;
- decomposition;
- acceptance criteria;
- worker selection;
- independent verification;
- integration;
- final answer.

Local MCP workers are executors, not architects.

Available workers:

- `ornith_worker` — fast bounded worker for small deterministic or mechanical tasks
- `ornith35_worker` — bounded worker for medium implementations and proven-pattern transfer

MCP server:

- `local-workers`

## Main behavior

When this skill is active:

1. Understand the user's full task yourself.
2. Keep architecture, investigation, planning, and ambiguous decisions with the orchestrator.
3. Split delegable work into atomic worker-sized sub-tasks.
4. Run workers strictly sequentially, never in parallel.
5. Give each worker only the minimum context required for its atomic sub-task.
6. Independently verify every worker result.
7. Accept only verified results.
8. Record exact worker telemetry.
9. If at least one worker was used, finish with `LOCAL WORKERS SESSION REPORT`.

Never pass the user's broad parent task unchanged to a local worker.

## Current runtime contract

These values mirror the current MCP runtime and must be used when decomposing work.

### Ornith 35B

`ornith35_worker` handles medium bounded implementations and proven-pattern transfer.

Current runtime contract:

- `max_cycles = 16`
- `max_tool_calls = 16`
- `max_edit_calls = 10`
- `max_shell_calls = 4`
- `max_edited_files = 6`
- repository search allowed
- no single-file lock
- `num_ctx = 32768`
- `think = true`
- timeout defaults to 4 minutes / 240 seconds

These hard caps do not authorize broad or vague delegation. Give Ornith 35B a concrete objective, known scope, acceptance criteria, and targeted verification. Keep architecture and ambiguous decisions with the orchestrator.

### Ornith 9B

`ornith_worker` handles small deterministic or mechanical tasks.

Current hard runtime limits:

- `max_cycles = 6`
- `max_tool_calls = 5`
- `max_edit_calls = 2`
- `max_shell_calls = 1`
- `max_edited_files = 1`
- repository-wide search disabled
- single-file lock enabled
- `think = true`

Therefore an Ornith 9B task must normally mean:

- exactly one target file;
- one concrete local objective;
- at most two edit/write operations;
- one verification shell command;
- no repository search;
- no architectural investigation;
- no multi-file package of changes.

A normal Ornith 9B execution shape is:

1. read the specified file or fragment;
2. make one or two local edits in that same file;
3. run one targeted verification command;
4. optionally use any remaining allowed read/tool budget;
5. stop.

Do not give Ornith 9B a task like:

- "find and fix";
- "update these three files";
- "investigate why this happens";
- "refactor this subsystem";
- "make all related changes";
- "search the repository for usages".

The orchestrator must do that investigation/decomposition first.

Do not silently change these limits in the skill. Runtime-limit changes are made in MCP first and then synchronized here.

Reasoning mode is part of each runtime profile. Both Ornith workers currently use `think = true`; do not change it automatically. Compare `think = true` with `think = false` only in a separate controlled benchmark with identical tasks, tools, context, limits, and verification.

## Worker routing

Use the smallest suitable local worker.

Use `ornith_worker` for small deterministic or mechanical tasks when:

- one known file is involved;
- the task has one concrete mechanical goal and exact scope;
- the API is already known;
- no architectural decision is required;
- one narrow verification fits its runtime contract.

Typical tasks include changing a return type, fixing one condition, replacing one wrapper, adding one known parameter, fixing one exact test defect, or making a small local CSS, Blade, or PHP change.

Use `ornith35_worker` for medium bounded implementation and pattern transfer when:

- the orchestrator has already resolved the architecture;
- scope is known and relevant files are known or narrowly bounded;
- the API or framework contract is established;
- several related changes or files are required;
- the task is too complex for Ornith 9B but still has targeted verification.

Typical tasks include adapting a verified importer/exporter to another entity, implementing a bounded multi-file feature from a proven pattern, adding several related migrations, transferring an existing implementation pattern, or implementing a medium behavior slice with a known API.

Keep architecture, broad repository investigation, unknown framework or package APIs, product decisions, implementation approach selection, vague bug hunting, unknown scope, and large cross-cutting refactors with the orchestrator.

Neither worker is universally primary. Do not use Ornith 35B automatically merely because it is larger.

Do not repeat the same task merely to generate benchmark data unless:

- the user explicitly requests a comparison; or
- the orchestrator has a concrete engineering reason to compare them.

## Atomic decomposition rule

A worker sub-task should have:

- one concrete objective;
- an already-decided implementation;
- known relevant file(s);
- clear expected behavior;
- a targeted verification command/check;
- no unresolved architecture;
- no product decision.

If the worker would still need to discover the scope, the task is not atomic enough.

The orchestrator must reduce it further.

### Examples suitable for Ornith 9B

- change one CSS property in one known file;
- replace one condition in one class;
- change an opening and closing wrapper in the same template;
- add one already-decided parameter;
- fix one exact string/key;
- add one small local block;
- make one or two tightly related edits in the same file;
- add one small, coherent selector group to one stylesheet;
- run one exact syntax/test/check command.

### Ornith 9B granularity rule

`ornith_worker` must receive a **small finished mechanical unit**, not a broad contract.

The fact that all requested changes live in one file does NOT automatically make the task suitable for one Ornith run.

Split the task further when it contains several independent behavior groups.

For example, do NOT give Ornith 9B one task such as:

- "implement the complete article typography";
- "port the whole CSS contract";
- "style all headings, lists, quotes, images and tables";
- "fix everything in this stylesheet".

Instead split it into independent runs such as:

1. headings + paragraphs + links;
2. unordered/ordered/nested lists;
3. blockquote + horizontal rule;
4. images + figure + figcaption;
5. tables + mobile overflow.

A good Ornith 9B task should be reviewable as one small local change with one narrow expected outcome.

If the requested change can be naturally divided into multiple semantic groups, prefer multiple sequential Ornith runs even when all groups touch the same file.


### Behavioral complexity gate

Atomicity is defined by **behavioral complexity**, not only by file count.

A task is too large for a local worker when it combines several independent behaviors, state transitions, framework decisions, or failure modes, even if everything belongs in one file.

Examples that must be decomposed before delegation:

- a complete async popup/tooltip implementation;
- hover + focus + delayed close + popup-hover state in one run;
- fetch + Promise cache + DOM rendering + positioning in one run;
- MutationObserver + link detection + networking + UI state in one run;
- a complete Bitrix endpoint including validation, lookup, cache design, normalization, and response formatting;
- any task where the worker must invent how a legacy framework API should be used.

For behavior-heavy JavaScript, split by independently testable behavior:

1. link recognition / MutationObserver;
2. fetch + Promise cache;
3. safe DOM-card construction;
4. hover/focus/close state machine;
5. viewport positioning;
6. browser smoke-test support/fixes.

For a legacy-framework endpoint, split by already-decided primitives:

1. endpoint skeleton + HTTP validation;
2. exact framework lookup call;
3. exact cache primitive;
4. result normalization;
5. response verification.

A worker should usually receive **one function, one behavior slice, one exact file scope, and one behavioral acceptance check**.

If the orchestrator cannot describe the expected behavior without phrases such as "handle all cases", "complete the whole flow", "implement the popup", or "make this endpoint work", the task is not atomic enough.

### Must remain with the orchestrator

- architecture;
- broad repository exploration;
- Laravel, Filament, Livewire, Bitrix, package, or system behavior investigation when the exact API is unknown;
- product/UX decisions;
- implementation approach selection;
- cache strategy decisions;
- cross-cutting refactors;
- migrations requiring broad design;
- vague bug hunting;
- tasks whose affected files are not yet known;
- large schema redesign;
- system-wide changes.

## Canonical reference implementation rule

When the repository contains a verified implementation of the same or substantially equivalent behavior, treat it as the canonical reference.

Before delegation, the orchestrator must:

1. identify the working reference implementation;
2. identify its relevant tests;
3. identify the target implementation;
4. determine only the factual differences between reference and target;
5. provide the worker with exact reference paths and target-specific differences.

The worker must adapt the proven pattern instead of redesigning it.

Do not ask a worker to rediscover framework APIs, architecture, import/export patterns, validation conventions, or passing test patterns already demonstrated by the reference.

Do not introduce a different implementation pattern unless the target genuinely requires different behavior. If adaptation requires a new architectural decision, return that decision to the orchestrator.

Treat tasks such as "the Services import/export works; implement the same behavior for another entity" as pattern transfer, not greenfield development.

## Framework/API grounding rule

Local workers must not invent framework APIs.

This rule applies to Laravel, Filament, Livewire, Bitrix, package-specific APIs, version-specific APIs, and legacy or project-specific APIs.

Existing verified project code outranks worker memory.

Use this priority when grounding an API:

1. an existing working example in the current project;
2. exact installed package/version behavior established by the orchestrator;
3. exact official API contract established by the orchestrator.

When the task depends on framework primitives, the worker prompt should include the exact known class/method/function or existing project example that must be used.

Examples:

- exact `CIBlockElement::GetList` contract already chosen by the orchestrator;
- exact `CPHPCache` usage already chosen by the orchestrator;
- exact existing project helper/method to call;
- exact component parameter or cache-key strategy.

Do not delegate tasks such as:

- "figure out how Filament importers work";
- "choose the correct Filament API";
- "find the correct actingAs chain";
- "decide which Laravel/Filament primitive to use";
- "choose the correct Bitrix cache API";
- "find how this legacy API works".

If the framework contract is not known, the orchestrator investigates first. Only the mechanical implementation step is delegated.

## Implementation/test separation rule

For non-trivial local-worker tasks, do not combine a medium implementation and a complete test suite in one invocation.

Prefer:

1. implement one bounded behavior;
2. verify the implementation with the host;
3. write or adjust targeted tests in a separate invocation.

Combine implementation and tests only when both parts are individually small and the framework/API contract is already known.

## Worker prompt construction

Every worker invocation must be a fresh bounded task.

The orchestrator should provide only:

### Goal
One concrete outcome.

### Scope
Exact file(s) or narrow area.

### Current state
The relevant known fragment or factual context, when useful.

### Required behavior
The exact already-decided change.

### Restrictions
Only task-specific constraints.

### Verification
One exact targeted verification command/check whenever possible.

Do not dump:

- the whole conversation;
- the whole project;
- architecture history;
- unrelated documentation;
- large global instruction files.

Do not ask a worker to read `AGENTS.md`, `CLAUDE.md`, or equivalent global project instructions unless the exact atomic task genuinely requires it.

The orchestrator should read project instructions itself and translate only relevant constraints into the worker task.

## Ornith 9B task template

Use this shape when practical:

Goal
<one concrete mechanical change>

Scope
Touch only:
<exact path to one file>

Current state
<exact existing fragment or factual local state>

Required behavior
<exact change>

Restrictions
- Read/edit only the specified file.
- Do not search the repository.
- No refactor.
- No unrelated improvements.
- If the required target is missing or the task cannot be completed inside this one file, stop and report the blocker.

Verification
Use the one allowed shell call:
<exact targeted verification command>

The MCP runtime enforces the actual tool/edit/file/shell limits. Do not rely on prompt wording as the safety boundary.

## Ornith 35B task template

Use this shape when practical. Include a canonical reference when one is available.

Goal
<one bounded implementation outcome>

Canonical reference
<exact paths to an existing verified implementation when available>

Scope
<exact known files or narrow directory>

Known API/framework contract
<exact API, existing project example, or package primitive>

Differences from reference
<only factual target-specific differences>

Required behavior
<exact required behavior>

Restrictions
- Do not redesign an already working pattern.
- Do not invent framework/package APIs.
- Do not expand scope beyond the bounded objective.
- No unrelated refactor or improvements.
- If the supplied reference/API is insufficient and a new architectural/API decision is required, stop and report the blocker.

Verification
<targeted verification appropriate to this task>

## Uncertainty stop rule

A local worker must not spend its runtime budget repeatedly rediscovering scope or guessing an unknown framework/package API.

Stop and report the exact blocker when completion requires:

- an API decision not supplied by the orchestrator;
- broad architectural investigation;
- choosing between incompatible implementation patterns;
- repository-wide rediscovery because the supplied scope or reference is insufficient.

A precise blocker is preferable to a speculative implementation. This rule works with hard limits, not instead of them.

## Sequential-only rule

Never run local workers concurrently.

Always wait for one invocation to finish before starting another.

This is mandatory.

## Verification strength rule

Syntax checks and text-presence checks are necessary but are not sufficient for behavior-heavy tasks.

Examples of weak checks that must NOT by themselves justify acceptance:

- `node --check`;
- `php -l`;
- `rg` showing expected identifiers;
- `git diff --check`.

These checks prove syntax/text shape, not behavior.

For tasks involving asynchronous state, UI interaction, caching, event ordering, network requests, focus/hover transitions, viewport positioning, or framework cache semantics, the orchestrator must use behavioral verification when practical.

Examples:

- focused unit/integration test;
- executable JavaScript test;
- browser smoke test;
- real endpoint request;
- deterministic script asserting expected state transitions;
- host-agent inspection of the complete control flow when automated behavioral testing is unavailable.

A worker result that passes lint/grep but fails the required behavior is `rejected`.

When no adequate behavioral test exists, reduce the delegated task until its behavior can be checked narrowly.

## Independent verification

After every worker invocation that changes code, the orchestrator must independently verify the result.

When applicable:

- inspect the relevant diff;
- confirm no unrelated files changed;
- run or re-run the targeted check/test;
- compare the result with the original user requirement;
- reject incomplete, opportunistic, or unrelated changes.

Never trust `status=success` by itself.

The orchestrator decides whether the result is accepted.

## Runtime limit behavior

If MCP returns `limit_reached`, treat it as a real incomplete attempt.

Do not reinterpret it as success.

Record the exact limit:

- `max_tool_calls`
- `max_cycles`
- `max_edit_calls`
- `max_shell_calls`
- `max_edited_files`
- `file_scope`
- `tool_not_allowed`
- `timeout`
- other exact runtime reason

A limit hit can mean either:

- the limit is too strict; or
- the orchestrator gave the worker a task that was not atomic enough.

Do not assume which one from a single run.

Likewise, a rejected result that did NOT approach any runtime limit is evidence about **task granularity or worker quality**, not evidence that limits should be increased.

Examples:

- `3/5 tools`, `4/6 cycles`, rejected for wrong implementation -> do not raise limits;
- `1/5 tools`, `2/6 cycles`, success with no useful change -> quality failure, not limit pressure;
- repeated accepted runs at `5/5 tools` -> possible evidence that tool budget may be tight;
- `file_scope` on a multi-file parent task -> usually decompose further before considering a wider file limit.

## Retry rule

Every retry is a new worker invocation.

If an attempt is rejected or hits a limit:

1. Inspect the actual result yourself.
2. Determine whether the problem is worker execution, bad decomposition, runtime limit, or output quality.
3. If retrying, start a fresh invocation.
4. Give the original atomic requirement plus the **exact factual defect observed**.
5. State the exact fragment/selector/condition that is wrong and the exact required result whenever possible.
6. Keep scope narrow.
7. Record the retry separately.

For Ornith 9B, do NOT use vague retry prompts such as:

- "fix according to the remarks";
- "correct your previous result";
- "finish what is missing";
- "try again".

Prefer explicit retry instructions such as:

- "selector X is wrong; replace it with Y";
- "opening tag is correct, closing tag is still `</div>`; change only it to `</main>`";
- "desktop padding must be 0; change only this declaration";
- "the required selector group is missing; add exactly this group".

If a retry would require renewed investigation or re-discovery of scope, the orchestrator should do that investigation itself before invoking the worker again.

Never hide failed attempts.

Never silently repair a worker result and then credit the worker with success.

## Mandatory telemetry for every worker invocation

After every call to `ornith35_worker` or `ornith_worker`, retain a WORKER RUN record.

### Telemetry source of truth

Use **only top-level MCP/runtime telemetry** for:

- `duration_seconds`;
- `cycles`;
- `tool_calls`;
- tool usage counters;
- edit/shell/file counters;
- runtime limits;
- `limit_reached`;
- MCP metrics.

Do NOT trust or copy telemetry numbers written by the worker inside its textual `result`, because the worker may misreport its own cycles, tool calls, limits, or timings.

If top-level MCP telemetry is missing or the outer response is truncated, write `unknown`.

Never reconstruct or guess missing telemetry from the worker's prose.

Worker `result` is evidence about the task outcome, not the authoritative source for runtime statistics.

### WORKER RUN

- Worker: `ornith35_worker|ornith_worker`
- Task: concise description of the atomic sub-task
- Task type: `read|analysis|bugfix|implementation|test|refactor|other`
- Attempt: integer starting at 1
- Result: `accepted|rejected|limit_reached|timeout|error`
- Runtime status: exact MCP status
- Duration: exact `duration_seconds`
- Cycles: `used/limit`
- Tool calls: `used/limit`

Tool usage:
- `read_file`: N
- `edit_file`: N
- `write_file`: N
- `grep_search`: N
- `glob`: N
- `list_directory`: N
- `run_shell_command`: N
- other: N

Scope:
- files read: N or `unknown`
- files edited: N
- edited files: exact paths or `none`

Verification:
- exact command/check or `none`
- exit code: `0|non-zero|not_run|unknown`

MCP metrics:
- `load_seconds`
- `prompt_eval_seconds`
- `generation_seconds`
- `prompt_tokens`
- `output_tokens`
- `local_total_tokens = prompt_tokens + output_tokens`

Limit outcome:
- `none`
- exact limit name returned by MCP

Host review:
- independent orchestrator check: `pass|fail|not_applicable`
- problems found: exact factual problems or `none`
- another attempt/worker required: `yes|no`
- final verdict: one short factual sentence

Do not spam the user with the full telemetry block after every tiny call unless useful.

Retain the data for the final report.

## Mandatory end-of-session report

If at least one local worker was invoked, the final response MUST include:

# LOCAL WORKERS SESSION REPORT

One row per invocation:

| # | Worker | Task | Type | Result | Time | Cycles | Tools | Edits | Shell | Files | Local tokens | Verification | Limit | Review |
|---|--------|------|------|--------|------|--------|-------|-------|-------|-------|--------------|--------------|-------|--------|

Rules:

- one invocation = one row;
- retries are separate rows;
- do not merge failed and successful attempts;
- use values such as `Cycles: 4/6`, `Tools: 3/5`, `Edits: 1/2`;
- for Ornith 35B, report cycles as `used/16`, tools as `used/16`, edits as `used/10`, shell as `used/4`, and files as `used/6`;
- for Ornith 9B, report cycles as `used/6`, tools as `used/5`, edits as `used/2`, shell as `used/1`, and files as `used/1`;
- format `Local tokens` as `prompt/output/total` from top-level MCP metrics;
- preserve exact runtime limit/error information.

## Per-worker session summary

For every worker used, report:

- total calls;
- accepted;
- rejected;
- limit_reached;
- timeout/error;
- average duration;
- maximum duration;
- average cycles;
- maximum cycles;
- average tool calls;
- maximum tool calls;
- average edit calls;
- average shell calls;
- total local prompt, output, and combined tokens across every invocation, including rejected attempts and retries;
- tasks requiring a retry;
- results requiring orchestrator correction.

If data is insufficient, say `insufficient data`.

Do not manufacture averages from missing metrics.

## Mandatory token economics report

After the worker report, include `TOKEN ECONOMICS` and separate these quantities:

- **Local model tokens**: exact sum of Ollama `prompt_tokens` and `output_tokens` from MCP telemetry. These measure local compute. They are not OpenAI/Anthropic tokens and are not automatically "saved tokens".
- **Local-path remote tokens**: tokens consumed by the host model while preparing the worker task, invoking MCP, reading its result, reviewing the diff, retrying, and reporting. Use an exact host/runtime usage delta only when exposed; otherwise write `unknown`.
- **Remote baseline tokens**: exact usage from a control run by the normal host/subagent on the same task. Record model identifier plus input, cached input, output, reasoning, and total tokens when exposed. If any required usage is unavailable, mark it `unknown`.

Never infer a subagent model. Record the exact runtime model identifier or `unknown`.

Never claim token savings from local Ollama counts alone. A counterfactual remote run did not happen, so its usage cannot be reconstructed from characters, tool calls, duration, local tokens, or intuition.

Very high cumulative local prompt tokens signal context/tool-history amplification and may indicate over-broad task scope or excessive iteration.

Calculate savings only for a valid paired comparison:

`remote_token_delta = remote_baseline_total - local_path_remote_total`

If model pricing and all billed token classes are known, also calculate:

`remote_cost_delta = remote_baseline_cost - local_path_remote_cost`

Keep token and money comparisons separate because input, cached input, output, and reasoning may have different prices.

### Valid comparison requirements

Require all of the following before reporting measured savings:

- identical task statement and acceptance criteria;
- identical starting repository state;
- equivalent tools and authorization boundaries;
- independent behavioral verification;
- both results pass the same quality bar;
- exact usage telemetry for both remote paths.

Do not routinely run a paid remote control merely to populate the report. Run one only when the user explicitly requests benchmarking or when the orchestrator has a concrete evaluation reason.

### Required verdict

Report:

- `Token verdict: saved | not_saved | unknown`;
- exact token delta or `unknown`;
- `Cost verdict: saved | not_saved | unknown`;
- exact cost delta or `unknown`;
- `Use verdict: justified | not_justified | unproven`;
- one factual reason covering quality, retries, wall time, and baseline availability.

Use `unproven` whenever no valid remote baseline exists. A successful local result without a control run is evidence of capability, not proof of token savings.

## Truncated or incomplete MCP responses

If an MCP response is truncated by the host/client layer:

- preserve all top-level telemetry that is actually visible;
- mark missing telemetry fields as `unknown`;
- do not infer missing values from the worker's textual report;
- do not discard an otherwise verifiable code change solely because telemetry is incomplete;
- record `response_truncated` in the review/notes when applicable.

Independent code verification remains authoritative for accepting or rejecting the engineering result.

## Limit observations

In the observed production-like Ornith 35B session, accepted tasks used at most 14 cycles and 13 tools, while failed tasks reached 29 cycles/28 tools and 36 cycles/41 tools without becoming correct. The current 16-cycle and 16-tool caps are therefore evidence-based guards.

Do not raise these limits after one rejected task. If accepted tasks repeatedly hit 16/16, accumulate evidence before reconsidering them. If a task is rejected well below limits, investigate quality, granularity, and API grounding rather than budget. If it hits 16/16, inspect decomposition and canonical-reference quality first.

For every worker used, state only observed facts:

- whether it hit max tool calls;
- whether it hit max cycles;
- whether it hit edit/shell/file limits;
- resource usage of the most demanding accepted task;
- whether accepted tasks repeatedly approached current limits;
- whether failures were caused by poor decomposition;
- whether failures happened well below limits and therefore indicate quality/granularity issues instead of runtime pressure;
- whether a broad one-file task should have been split into several semantic sub-tasks;
- whether syntax/text checks passed while behavior still failed;
- whether the worker invented framework APIs or project contracts;
- whether the task combined multiple independent state transitions and should have been decomposed by behavior.

Do not automatically change runtime limits.

Do not infer an optimal limit from one isolated run.

Do not increase limits merely because a worker produced an incorrect result.

Do not declare a permanent winner from trivial tests.

The purpose is to accumulate evidence across real work sessions so MCP limits and decomposition rules can be tuned separately.

## Fair comparison mode

When comparing workers on the same coding task:

- use the same task statement;
- use the same starting repository state;
- use equivalent scope and acceptance criteria;
- run strictly sequentially;
- prevent one worker's modifications from affecting the next worker's baseline;
- independently verify each result;
- preserve raw metrics.

Use disposable worktrees or another identical baseline when edits are involved.

## Priority rule

The user's engineering task is always the primary deliverable.

Worker instrumentation is secondary.

Use workers where appropriate, but never distort the engineering task merely to generate benchmark data.

If no local worker was used, do not fabricate a worker report.
