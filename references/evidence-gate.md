# Evidence gate

Use this gate before substantive product decomposition. The goal is not to demand perfect coverage; it is to prevent confident architecture claims from fragments.

## Evidence hierarchy

Prefer primary behavioral evidence:

1. observable product interaction and resulting state or asset;
2. source code, API schema, database schema, task/log output, or test behavior;
3. user-provided screenshots or recordings that preserve sequence;
4. official documentation describing current behavior;
5. marketing pages only as claims, never as proof of implementation.

Do not use third-party commentary to fill product mechanics unless the user explicitly requests market research. Keep it separate from reverse-engineering evidence.

## Minimum evidence gate

Substantive decomposition may begin only when all three conditions are met.

### A. A primary source exists

At least one of:

- a screenshot or recording set showing the target flow;
- a reachable product URL or workspace;
- relevant source code;
- exported logs, schemas, or history that directly represent product behavior.

### B. The requested scope is observable

For a journey or workflow, evidence should cover:

- entry/input;
- at least one decision or confirmation;
- an execution or transformation;
- a visible result or status;
- at least one modification, failure, interruption, or explicit evidence that it was not observed.

For architecture, evidence should additionally expose at least two of:

- module or service boundaries;
- model/tool configuration;
- task/state behavior;
- data objects/assets and relationships;
- API/code/log evidence.

### C. Evidence can be ordered or related

At least one of:

- timestamps/message order;
- screenshot numbering;
- source call graph;
- task IDs/state transitions;
- asset dependency lines;
- before/after states.

If ordering is impossible, limit the output to a static surface inventory and state that end-to-end flow is unknown.

## Completeness score

Score each dimension 0–2:

| Dimension | 0 | 1 | 2 |
|---|---|---|---|
| Entry and inputs | absent | partial | complete enough to reproduce |
| Core interactions | absent | sampled | ordered main flow |
| Decisions/confirmations | absent | labels only | conditions and outcomes visible |
| Results/assets | claims only | some results | results verified in assets/state |
| Errors/recovery | absent | error or recovery only | trigger, message, and next action |
| History/version | absent | current snapshot | versions/diffs/references visible |
| Technical evidence | none | inferred from UI | code/API/log/schema visible |
| Model evidence | none | model role implied | names/config/constraints/results visible |
| Data evidence | none | objects visible | IDs/versions/relations/state visible |

Interpretation:

- **0–5:** stop and request evidence.
- **6–10:** limited surface/journey analysis only; architecture is mostly unknown.
- **11–14:** normal product decomposition with explicit gaps.
- **15–18:** deep reverse engineering is reasonable.

The score never converts inference into fact. It only controls depth.

## Evidence inventory schema

Assign stable IDs such as `E001`:

| Field | Meaning |
|---|---|
| Evidence ID | stable identifier used throughout report |
| Source | screenshot, URL/page, file, code path, log, schema |
| Order/time | chronological order or version |
| Observable text | exact short text, button, status, error, function, field |
| Action | what user/system visibly did |
| Result/state | asset or state change |
| Supports | claims or diagram nodes this evidence supports |
| Limitation | crop, missing history, unreadable value, contradictory state |

Quote only the shortest text necessary. Do not transcribe secrets or unrelated personal data.

## Stop conditions and user request

Stop and ask for the smallest missing item when:

- no primary product evidence exists;
- the supplied screenshots omit the requested flow;
- a URL requires login and no signed-in session is available;
- the target product or version cannot be identified;
- evidence is too cropped or low-resolution to read;
- source code lacks the feature in scope;
- completing the task would require mutation outside the user's authorization.

Use a concrete request, for example:

> 当前证据只能看到结果页，无法还原输入与确认门。请补充从首次进入到提交任务的连续截图，或提供可只读访问的产品 URL。

Do not produce a speculative full report while waiting. A short HTML evidence-gap report is acceptable when the user requires an artifact immediately.

## Read-only browsing rules

- Start from the earliest visible history and preserve chronological order.
- It is safe to expand messages, scroll, change read-only tabs or categories, open existing details/history, and preview existing assets when allowed.
- Do not send, regenerate, publish, delete, purchase, recharge, change permissions, or accept a cost-bearing action without separate authorization.
- If authentication or takeover is needed, hand the browser to the user and wait.
- Never inspect browser storage, cookies, tokens, passwords, or autofill data.

## Contradiction protocol

When two surfaces disagree:

1. record both facts with evidence IDs;
2. identify each surface: chat, task, canvas, asset index, preview, log, database, or API;
3. do not declare either authoritative without primary evidence;
4. mark the claim `CONFLICT` and explain user impact;
5. infer possible architecture causes only as `【合理推断】`;
6. propose a resolution mechanism only as `【建议设计】`.

