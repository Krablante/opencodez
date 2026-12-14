# OpenCodez

OpenCodez is a small public fork of OpenCode. It preserves upstream behavior and
adds isolated runtime roots, managed System prompts, a default Codex-compatible
Responses wire mode for ChatGPT OAuth, fork-specific updates, safe project
discovery, and multiserver web operation.

## Runtime Roots

OpenCodez can run next to upstream OpenCode without sharing mutable state.

```text
~/.config/opencodez
~/.local/share/opencodez
~/.cache/opencodez
~/.local/state/opencodez
```

Upstream environment variables remain available for compatibility. Fork-owned
variables use the `OPENCODEZ_` prefix.

## Install and Update

Install from the public fork:

```bash
curl -fsSL https://raw.githubusercontent.com/Krablante/opencodez/main/install | bash
```

Update an installed binary from GitHub Releases:

```bash
opencodez update
```

On Unix, the updater uses `sudo` only when the current binary is installed in a
protected system path. Installations older than `1.17.20+opencodez.2` require
one bootstrap run with `sudo opencodez update`; later releases elevate only the
atomic replacement step automatically.

Release versions use the upstream base plus OpenCodez build metadata, for
example `1.18.33+opencodez.1`. The release tag and embedded binary version must
match exactly.

The canonical Unix installer detects OS, architecture, musl versus glibc, and
whether an x64 CPU needs the baseline build. The PowerShell installer applies
the same conservative x64 baseline decision. Production binaries embed their
complete target name, so self-update preserves an installed `baseline` or
`musl` flavor exactly; binaries predating that marker fall back to host
detection. `install.sh` is only a compatibility redirect to the canonical
installer and carries no second copy of the selection logic.

Installers and self-update execute the candidate before replacement and require
its version to match the release exactly in `X.Y.Z+opencodez.N` form. A `dev`,
local, beta, preview, branch, or plain upstream binary is never a valid
installed, deployed, canary, or operator artifact.

## System Prompt Library

The [System prompts guide](system-prompts.md) covers the responsive library,
read-only built-ins, independent copies, model/family assignments, reasoning
defaults, portable bundles, deletion and restoration, and updates without a
service restart. Open it through Settings → System prompts or the composer's
Manage prompts action.

OpenCodez has one managed prompt concept: System Prompt. Managed user data lives
in `~/.config/opencodez/prompts/library.json`; existing user Markdown sources live in:

```text
~/.config/opencodez/prompts/core/<name>.md
```

Bundled prompts are embedded in the binary. The selector combines them with
upstream OpenCode built-ins and custom files from this directory, using
user file > OpenCodez bundled > OpenCode builtin precedence. During migration
from the retired copy-once delivery mechanism, OpenCodez removes only files that
still match an old bundled content hash exactly. Edited files remain overrides.
That migration is deduplicated once per active config root. Model requests read
the selected file directly instead of rebuilding and sorting the complete
library. If a selected user file disappears or becomes unreadable, request
preparation fails visibly rather than silently substituting an upstream System
prompt; Web selection and refresh failures are also shown in the existing error
surface.

The same System selector is available in both generations of the Web/Desktop
prompt composer. New sessions carry the selected prompt in submission metadata;
existing sessions keep their server-side selection when models or layouts
change.

Session creation carries the same optional metadata through both the current
Protocol API and the App compatibility adapter, so a selection made before the
first message survives creation, reload, and later protocol upgrades.
Persisted session metadata is authoritative. The process keeps only the 256
most recently used selections as a short-lived UI bridge, removes stale entries
when metadata no longer contains a selection, and clears an entry when its
session is deleted.

The Web prompt control stays in the compact model-control row. In the TUI the
same selection is secondary status: it is rendered as `S: <name>`, omitted
below 72 terminal columns, and capped at 24 columns so the model, agent, and
workspace indicators keep priority. Only the System selector is exposed;
upstream command templates remain an internal slash-command payload.

Bundled Codex-derived prompts include:

```text
codex_gpt_5_2
codex_gpt_5_2_codex
codex_gpt_5_3_codex
codex_gpt_5_4
codex_gpt_5_4_mini
codex_gpt_5_6_luna_terra
codex_gpt_5_6_sol
codex_gpt_6_astra
codex_gpt_6_sol
codex_gpt_6_luna
codex_gpt_6_1_sol
codex_gpt_6_1_terra
codex_gpt_6_2_sol
codex_gpt_6_2_astra
codex_gpt_6_3_astra
```

The prompt library is reviewed against stable Codex `rust-v0.177.4`, using
`model_messages.instructions_template` from `codex-rs/models-manager/models.json`.
GPT-6.3 Astra has its own template.
GPT-6.2 Sol and Astra share one template. GPT-6.1 Terra shares GPT-6 Astra's
template; GPT-6 Sol, Luna, and GPT-6.1 Sol retain their distinct templates.
GPT-5.6 Luna, Terra, and Sol share one template and retain their selector names.
GPT-5.5's preset is retired. Saved references to the retired built-in resolve to
GPT-6.2 Sol without restoring a selectable GPT-5.5 item. Existing personal files
are preserved and retain precedence over bare legacy names.

GPT-5.2 and GPT-5.2 Codex retain their upstream file-based foundations.
GPT-5.4 retains its adapted template from the earlier catalog because it is
absent from the current catalog. GPT-5.4 Mini retains its last catalog template
from `rust-v0.153.4`, and
GPT-5.3 Codex retains its existing legacy asset because neither has a template
in the current catalog. Keeping these selectable assets preserves saved choices;
it does not imply that the provider still offers the corresponding models.

All Codex-derived presets identify the assistant as OpenCodez and follow its
actual tool schemas. File work uses the available file tools and patch/edit
tools, commands use `bash`, planning uses `todowrite`, and questions use
`question` when exposed. Skills, plugins, and MCP instructions depend on the
current catalog. Unsupported Codex Apps, orchestrator discovery, automatic
approval review, and execution wrappers are removed. Model-specific writing,
autonomy, and verification guidance remains intact, including GPT-6.2's
requirement to disclose blockers and unverified outcomes. No personality manager
or runtime prompt downloader is involved. Maintain assets and exports in
`default-prompts/`, model mappings in `core/src/opencodez/settings.ts`, and the
upstream builtin registry in `session/system.ts` together. The upstream
`gpt-astra` builtin remains separately selectable and is the provider fallback
for GPT-6 when no OpenCodez System is selected by configuration.

**По-русски.** Встроенные пресеты сверены со стабильным Codex `0.177.4` и
адаптированы под инструменты OpenCodez. GPT-6.2 Sol и Astra используют общий
исходный шаблон, а GPT-6.1 Terra — шаблон GPT-6 Astra. Старый встроенный пресет
GPT-5.5 убран из списка; сохранённые обращения к нему используют GPT-6.2 Sol.
Личные файлы сохраняются. Навыки, плагины и MCP используются по фактическому
набору инструментов текущей установки.

## Model Defaults

**Settings → Model context** manages personal working windows, absolute
automatic-compaction thresholds, and automatic-compaction choices for models and
families. The [model context guide](model-context.md) covers mobile editing,
effective limits, inheritance, portable JSON, and changes without a restart.
Personal values live in `models/context.json`, separately from prompt data and
legacy configuration. They also apply to non-ChatGPT providers through the
existing local-compaction mechanism.

OpenCodez selects these System prompts by default for OpenAI Responses GPT
models:

```text
gpt-5.2 -> codex_gpt_5_2
gpt-5.2-codex -> codex_gpt_5_2_codex
gpt-5.3-codex -> codex_gpt_5_3_codex
gpt-5.3-codex-spark -> codex_gpt_5_3_codex
gpt-5.4 -> codex_gpt_5_4
gpt-5.4-mini -> codex_gpt_5_4_mini
gpt-5.6-luna -> codex_gpt_5_6_luna_terra
gpt-5.6-terra -> codex_gpt_5_6_luna_terra
gpt-5.6-sol -> codex_gpt_5_6_sol
gpt-6-astra -> codex_gpt_6_astra
gpt-6-sol -> codex_gpt_6_sol
gpt-6-luna -> codex_gpt_6_luna
gpt-6.1-sol -> codex_gpt_6_1_sol
gpt-6.1-terra -> codex_gpt_6_1_terra
gpt-6.2-sol -> codex_gpt_6_2_sol
gpt-6.2-astra -> codex_gpt_6_2_astra
gpt-6.3-astra -> codex_gpt_6_3_astra
```

Users can override defaults in `~/.config/opencodez/opencode.jsonc`:

A configured System string remains an all-model choice. Explicit user model and
family mappings take precedence, while a mapping's `default` is a fallback and
no longer masks new bundled model assignments. New library rules remain separate
from that config and can explicitly return a target to its built-in choice.
A saved manual session choice remains authoritative. Updating the binary never
rewrites personal prompts or assignments.

```jsonc
{
  "opencodez": {
    "responses": {
      "wire": "codex",
      "context_window": 872000,
      "compaction": {
        "threshold": 0.9,
        "token_limit": 300000,
      },
      "system": {
        "default": "codex_gpt_6_2_sol",
        "gpt-5.6-luna": "codex_gpt_5_6_luna_terra",
        "gpt-5.6-terra": "codex_gpt_5_6_luna_terra",
        "gpt-5.6-sol": "codex_gpt_5_6_sol",
        "gpt-6.1-sol": "codex_gpt_6_1_sol",
      },
    },
  },
}
```

## Responses Wire Mode

ChatGPT OAuth sessions can use the stateful Responses WebSocket protocol aligned
with Codex `rust-v0.153.4`, with response lifecycle and empty-delta continuation
behavior updated against `rust-v0.163.0`. The first request in a fresh transport chain sends the
full conversation. Later compatible requests send only new input items together
with `previous_response_id` when the conversation prefix and model settings
still match. This continuation can cross a logical user-turn boundary, while
the turn-scoped `x-codex-turn-state` routing token is reset. A reconnect,
cancelled request, incompatible history, or relevant request-setting change starts a
new full chain without requiring a different local session.

The default is `codex`. Set `opencodez.responses.wire` to `legacy` to restore the
previous OpenCode request lifecycle: unchanged full request bodies, upstream
retry and partial-output handling, and local text-summary compaction. Production
builds use authenticated HTTP in this mode unless the pre-existing experimental
full-request WebSocket transport is explicitly enabled; local, dev, and beta
builds enable that experiment by default. The setting applies only to OpenAI
models authenticated through ChatGPT OAuth.
OpenAI API-key access, alternate OpenAI model adapters, and other providers
bypass Codex lowering, catalog accounting, turn state, and retry rollback.
Start a new CLI process or restart a long-running server after changing the
value so its provider adapter is rebuilt with one unambiguous mode.

In `codex` mode, the authenticated Codex `/models` catalog is the live source
for model context, automatic-compaction limits, `comp_hash`, and Responses Lite
support. Catalog requests send the numeric client version because the endpoint
rejects the OpenCodez version suffix. OpenCodez caches one account-scoped catalog
for five minutes, deduplicates concurrent
refreshes, and marks it stale whenever a Responses stream reports a different
`x-models-etag`. A request without verified account identity can use its fresh
catalog response but never stores it for reuse. A failed account-scoped refresh
uses known fallback profiles for one minute instead of blocking model access;
an uncached failure applies that fallback only to its current request.

When a model advertises Responses Lite, OpenCodez applies the Codex Lite shape at
the authenticated fetch boundary. Ordinary functions and custom tools are
grouped into the `functions` namespace inside an `additional_tools` developer
item, base instructions become a developer message, top-level instructions are
empty, parallel tool calls are disabled, reasoning context is `all_turns`, and
image `detail` fields are removed. The two synthetic prefix items use stable
thread-scoped UUIDv5 identifiers derived from their visible payload, preserving
identity across retries and resume without persistent state. HTTP carries the
Lite header and WebSocket requests carry the matching client-metadata marker.
Both transports receive `x-codex-routing-hint` with the model and optional
service tier. Legacy wire mode bypasses this transformation.

Fast aliases supplied by the model catalog keep the base model id and use
`service_tier: "priority"`. ChatGPT's Codex backend also requires the Codex
product originator for accelerated routing, so the OAuth adapter supplies it at
the existing authenticated fetch boundary. No extra request, entitlement probe,
warning, or UI state is involved. The response may still report
`service_tier: "default"`; paired Standard/Fast latency checks are the reliable
product-level validation.

The ChatGPT OAuth catalog hides Flex aliases because the backend rejects that
tier. It also hides Ultrafast aliases because the request SDK in this OpenCode
base cannot encode that tier. Standard and Fast remain available; API-key
catalog filtering is unchanged.

In Codex wire mode, an omitted `service_tier` uses the authenticated model
profile's `default_service_tier`, frozen with the other turn settings. The
bundled GPT-6 Sol and Luna fallback profiles default to `priority`, matching
Codex `rust-v0.170.0`. GPT-6.1 Sol, GPT-6.1 Terra, and GPT-6.2 Sol have a
500k default working window. GPT-6.2 Astra and GPT-6.3 Astra default to 272k. Their maximum is
872k, with `comp_hash: "3000"`, Responses Lite, and no default service tier.
An explicit request tier, including `default` or `auto`, wins. HTTP, WebSocket,
routing hints, and remote compaction use the same lowered
value. This adds no probe, entitlement check, warning, or persistent store;
legacy mode and API-key requests do not inherit it.

OpenCodez automatically sends a full request after a reconnect, cancelled
request, terminal incomplete response, context compaction, history edit, relevant model-setting change, or
failed compatibility check. A new logical user turn alone resets sticky routing
but does not invalidate an otherwise compatible continuation.
The existing HTTP fallback also receives the original full request rather than
an incremental body.

The WebSocket `response.create` envelope keeps the same `stream: true` field as
Codex, and the handshake identifies the conversation thread through
`x-client-request-id`. These values are supplied at the transport boundary so
HTTP request shaping and other providers remain unchanged.

Within one tool-driven turn, OpenCodez captures the Codex
`x-codex-turn-state` sticky-routing token from response metadata or HTTP
fallback headers, plus WebSocket upgrade headers when the runtime exposes them,
and returns it in subsequent sampling and remote-compaction requests. Bun's
client exposes neither rejected-upgrade status nor headers, so standalone
binaries switch an opaque non-101 handshake directly to HTTP for that request
and wait one minute before probing WebSocket again. Exact 426 responses and a
WebSocket close code 1009 and a fully exhausted retry cycle remain session-sticky
HTTP fallbacks. A 1009 switches the current request immediately instead of
spending the remaining WebSocket retry budget. This
keeps transient authentication and server failures recoverable without adding a
second socket stack or repeatedly probing an unsupported endpoint. The
logical turn ID survives synthetic compaction markers and is intentionally
cleared only when the next real user turn begins. The compatible WebSocket may
remain reusable, and `previous_response_id` may cross that boundary when strict
prefix and request-property checks succeed. If the server can no longer resolve
a `previous_response_id`, the transport internally opens a fresh socket and
retries that request once with the complete canonical input. Service metadata
before the error does not block recovery; the retry window closes only after
model output begins.

OpenCode persists streaming deltas immediately, unlike Codex's completed-item
history. In Codex wire mode, each sampling attempt therefore journals the IDs of
the text, reasoning, and step parts it creates. A retry first removes those
incomplete parts through the normal session event path, then replays the frozen
request; clients see retry state without an orphaned fragment or duplicated
answer. A tool call is the irreversible boundary for replaying the same provider
request, so an external side effect cannot run twice. If the tool result is
already durable when a transient stream failure arrives, OpenCodez marks that
assistant step as tool-driven and lets the normal session loop build the next
request from updated history. An unfinished or interrupted tool still stops the
turn rather than guessing whether its side effect completed. Other providers
keep the upstream partial-output behavior. Sampling follows Codex's finite
transport cycle: the initial WebSocket request plus five retries, one switch to
HTTP, then the initial HTTP request plus five retries. Retryable terminal error
frames consume the same WebSocket budget as connection failures. The terminal
error is surfaced after at most twelve network requests. A confirmed or
retry-exhausted HTTP fallback remains sticky for that session-and-account entry
until the session is removed or the bounded pool evicts it, avoiding periodic
WebSocket reprobes after a known transport failure.

### Response lifecycle / Жизненный цикл ответа

The SDK and native Responses parsers preserve `commentary`, `partial_answer`,
and `final_answer` phases in text metadata and replay them in history. A partial
answer may precede more reasoning or tool calls. For Codex OAuth, a completed
response with `end_turn: false`, or `response.incomplete` with reason
`interrupted`, requests another model turn through the existing session loop.
A server-controlled interruption keeps a compatible WebSocket continuation;
the user's Stop action still cancels the request and invalidates it.

Other incomplete responses, including `max_output_tokens`, `content_filter`,
and missing or unknown reasons, stop with a non-retryable error. Received text,
reasoning, token usage, and cost remain stored. They trigger neither automatic
compaction nor model fallback. Their usage counts toward cost but does not
replace the last completed context baseline for compaction decisions. An
incomplete compact preserves its reported usage and leaves the active compacted
state unchanged; it never installs a partial result or retries on another model.
An interrupted compact also stops safely, allowing an explicit later retry.

Continuation accepts an empty delta when the full current input exactly matches
the previous request plus its output. It sends `input: []` with
`previous_response_id`. Debug logs named `continuation unavailable` report only
a bounded reason: missing previous response/id, invalid input, changed model,
tools, instructions, reasoning or other settings, shortened input, or mismatched
history. They never contain request content. Reconnect and HTTP fallback still
send the full current working context. These policies apply only to Codex OAuth;
API-key, legacy-wire, and other-provider lifecycle behavior is unchanged.

SDK и встроенный клиент Responses сохраняют фазы `commentary`, `partial_answer`
и `final_answer` в метаданных текста и передают их обратно с историей. После
частичного ответа модель может продолжить рассуждение или вызвать инструменты.
В Codex OAuth признак `end_turn: false` и неполный ответ с причиной `interrupted`
запускают следующий запрос через обычный цикл сессии. Управляемое сервером
прерывание сохраняет совместимый WebSocket continuation. Кнопка Stop отменяет
запрос и сбрасывает continuation.

Другие неполные ответы, включая выходной лимит, фильтр содержимого и неизвестную
или отсутствующую причину, завершаются ошибкой без автоматического повтора,
compact или смены модели. Полученный текст, рассуждение, токены и стоимость
сохраняются. Расход учитывается в стоимости, но не заменяет последнее завершённое
состояние контекста при решении о compact. Неполный compact сохраняет известный
расход и прежнее рабочее состояние; частичный результат не устанавливается.
Прерванный compact тоже останавливается, после чего его можно повторить явно.

Если текущий контекст точно совпадает с предыдущим запросом и его ответом,
continuation отправляет пустой `input` с `previous_response_id`. Debug-сообщение
`continuation unavailable` содержит только короткую причину: нет предыдущего
ответа или его id, некорректный input, изменились настройки, история сократилась
или перестала совпадать. Содержимое запросов в этот лог не попадает. После
переподключения и при HTTP fallback отправляется полный текущий рабочий контекст.
Эти правила жизненного цикла относятся только к Codex OAuth.

Maintenance: the pinned `@ai-sdk/openai` patch changes parsing and exposes
`endTurn`/`incompleteReason` metadata; it does not decide session policy.
`attempt.ts` owns Codex outcome classification, `processor.ts` persists output
and usage before surfacing terminal errors, and `continuation.ts` owns prefix
compatibility. Keep the SDK source, ESM/CJS bundles, and declarations aligned
when refreshing the patch. Regression coverage lives in the Responses lifecycle,
processor, remote-compaction, and native Responses provider tests.

Для поддержки: патч SDK отвечает за разбор и метаданные, `attempt.ts` — за
классификацию результата Codex, `processor.ts` — за сохранение ответа и расхода
до показа ошибки, `continuation.ts` — за совместимость истории. При обновлении
патча нужно согласованно менять исходники SDK, ESM/CJS и декларации типов.
Поведение защищают тесты жизненного цикла Responses, процессора сессии,
удалённого compact и встроенного клиента Responses.

Continuation state is keyed by both the local session and the ChatGPT account.
Changing accounts therefore opens a fresh chain and sends one full request
instead of reusing account-scoped response or reasoning IDs. When the login does
not expose a ChatGPT account id, OpenCodez uses the standard OAuth subject only
as an internal affinity fallback; it is never substituted into the provider's
`ChatGPT-Account-Id` header. Durable encrypted compaction is session history,
not continuation state: it remains in that full request after a login change,
as it does in Codex.

The model catalog profile is also turn-scoped. The bounded turn-settings journal
freezes the active account affinity, base API model, `comp_hash`, context limits,
Responses Lite capability, and the server reasoning-accounting signal. An ETag
refresh updates the account catalog in the background but affects only the next
logical user turn. ETags from both normal response metadata and the WebSocket
upgrade enter the same deduplicated refresh barrier. The next turn settles that
barrier before checking for a `comp_hash` transition and freezing its profile,
so it cannot make the transition decision from stale catalog data. This prevents
a long tool loop from changing wire shape or rejecting its own compacted state
halfway through execution. A login change during an active turn is rejected
before another account-scoped request can be sent; sending the next user message
starts a fresh account lane and retains any durable encrypted compaction state.

### History Revert and Branching

Session history remains canonical in the local OpenCode database. A staged
revert records only the target message and optional part; unrevert removes that
marker without changing stored messages. Sending a replacement prompt commits
the revert, removes the selected message and its later tail from the active
branch, and then creates the replacement user/assistant pair.

History boundaries use persisted creation order with message IDs only as a
same-timestamp tie-breaker. Revert, fork, prompt-loop, App/TUI rendering, and
OpenCodez remote-compaction boundaries therefore remain chronological for
long-lived and imported sessions even when their raw IDs are not monotonic.

The shortened or edited input cannot match the previous Responses prefix, so
Codex wire deliberately omits `previous_response_id` and sends one full request
to start a new server-side branch. Later requests inside that active turn resume
incremental continuation normally. After a process restart, the in-memory continuation is
gone and the same local branch is reconstructed in another safe full request.
Forking a session copies message history under new IDs; reverting the fork does
not modify its original session.

### Server-Side Compaction

Automatic and manual compaction use Codex Remote Compaction V2 for ChatGPT
OAuth. OpenCodez sends a normal streamed `/responses` request through the same
transport as sampling and appends exactly one `compaction_trigger` input item.
The server must complete the stream with exactly one opaque compaction item.
This is the default ChatGPT wire implementation in Codex `rust-v0.153.4`; the
public [OpenAI compaction guide](https://developers.openai.com/api/docs/guides/compaction)
documents the related public API through `context_management` and standalone
`/responses/compact`, not this Codex-specific trigger. OpenCodez does not ask the
model for a local text summary.

The returned compaction item and at most 64,000 estimated tokens of newest
retained user messages are stored in the session's compaction part. Later model
requests discard the pre-compaction model-visible history, prepend this bounded
state to the new tail, and use the normal Responses transport. This survives
process restart and WebSocket reconnect without a second state store. The
original session history remains available locally for audit, but is no longer
sent to the model.

Remote compaction participates in `opencodez.responses.wire`: `codex` mode can
reuse the session/account WebSocket and incremental chain, while explicit
`legacy` mode creates the same local text summary as upstream OpenCode. A
session that already contains durable opaque OpenAI compaction state remains a
narrow compatibility exception: it continues that state over authenticated HTTP
instead of silently discarding context. Other providers always keep upstream
OpenCode local compaction. Switching opaque state to an incompatible provider
produces a clear error. Remote API failures are surfaced directly and never
fall back to a local summary.

For OpenAI Zero Data Retention credentials, remote compaction uses `store:
false`: encrypted reasoning state is included inline and non-persisted `rs_*`
IDs are not sent as item references. Replay always keeps the current request's
System prefix first, then inserts the bounded persisted state before the new
tail. Remote errors remain session-visible and never silently fall back to local
summarization.

Automatic compaction records whether pressure occurred before or during the
active turn. Pre-turn compaction keeps the pending user message outside the
compact request and replays it once after success without replacing media
attachments. The completed marker stores the exact replayed message ID rather
than comparing message content. If that replay still exceeds the provider
context, OpenCodez stops with a clear size error instead of repeating compact
and replay. Mid-turn
compaction sends the complete active turn to OpenAI,
including the current user request, assistant work, tool calls, and tool results.
The returned opaque state therefore contains the work already completed, and the
same loop continues without replaying the original task or adding a synthetic
continuation message. Both paths start a safe full Responses request after the
history replacement; later compatible turns can resume incremental continuation.

The post-sampling trigger also follows Codex: crossing the token limit starts
automatic compaction only when the model requires another sampling request,
such as after a tool call. A completed final answer is not compacted merely
because its final usage crossed the threshold. If the provider reports overflow
after emitting durable reasoning, text, or tool work, that partial turn is
treated as mid-turn and is included rather than discarded. Before a follow-up
request, OpenCodez also adds newly completed tool-output size to the provider's
last usage. A large result can therefore start mid-turn compaction before the
provider rejects the next request; if rejection still occurs, the durable
assistant/tool progress keeps recovery in the same mid-turn phase. This
preflight recognizes both persisted OpenCode `FilePart` image attachments and
their lowered Responses `input_image` form. Inline image data therefore uses the
same media estimate at both boundaries. For newly read PDFs, OpenCodez uses the
provider's token accounting for the document and excludes its base64 bytes from
the preflight token estimate. Retained user history still counts PDF bytes toward
its local budget.

The active runner freezes the prepared effective System, transformed options,
model profile, and model-visible tool schemas used for sampling. Mid-turn compact
reuses those controls with the current history, including newly completed tool
work. Manual compaction and restart recovery reconstruct the same context through
the shared preparation boundary. The compact request carries the Codex capability
and turn profile through the authenticated adapter, so it uses the same Responses
Lite shaping, WebSocket continuation, and HTTP fallback as sampling. System
instructions appear once and assistant phases are preserved. Images and inline
PDFs from user messages and tool results stay native Responses inputs, including
PDFs already present in saved sessions. An already consumed sampling handoff is
never replayed.

**По-русски.** OpenCodez передаёт серверу сжатия вложенные PDF и документы из
результатов `read`, в том числе в ранее сохранённых сессиях. Он берёт
расход токенов PDF у провайдера, а размер base64 учитывает при ограничении
объёма истории, которая переносится после сжатия.

If user steering arrives around compaction, it remains pending until after the
first mandatory post-compact continuation. A successful compact replaces the
model-visible window with bounded retained user messages and the new opaque
state. Reconnect and restart rebuild that window plus its new tail, without
restoring the original archive.

Local byte-based estimates are diagnostic, not a reason to reject a compact
request or discard tool results before sending it. In particular, the serialized
length of encrypted reasoning does not measure its model token cost. OpenCodez
first sends the complete active compact input. If OpenAI reports context overflow,
it bounds eligible tool outputs and retries once. That reduction uses a 90% input
window target, separate from an earlier automatic-compaction threshold. It never
locally rejects the retry merely because the estimate still exceeds that target.
A second overflow remains a provider error. Every tool result in the active
parallel-output batch keeps its images and PDFs during reduction. User messages, tool
calls, and opaque state are preserved. The saved compacted working window is
replaced only after a completed compaction response.

The effective profile comes from shared request preparation, including configured
working windows and persisted active-turn settings. The payload builder does not
independently resolve the catalog. Without a context override, fallback profiles
use a `272000` context and a `244800` trigger. Transient failures still use at most
two retries per transport within one 20-minute cancellable operation. A valid
server `Retry-After` replaces the local delay, and Stop cancels the operation.

The `prepared remote compaction` log records the model, phase, diagnostic input
estimate, and reduction target. A separate retry log identifies confirmed provider
overflow and the number of bounded outputs. Neither log contains conversation
content.

Remote output follows pinned Codex V2 semantics: additional stream output items
are ignored, exactly one completed opaque compaction item is installed as-is,
and newest user messages are retained within the bounded budget. Current System
instructions are regenerated for each request instead of being owned by opaque
state; assistant, reasoning, and tool artifacts are not retained beside it. New
compaction state also records the source API model and the model catalog's
`comp_hash`. Standard, Fast, Pro, and base-model aliases sharing that hash remain
compatible. A login change keeps the encrypted item but starts a fresh full
request, so no response or reasoning ID crosses the account boundary. When the
known hash changes between logical turns, or the current model has a smaller
effective context window that cannot fit the active token state, OpenCodez
performs one remote pre-turn transition through the same compaction state machine
before sampling. This also applies when the history has never been compacted
before. The pending user message remains outside the compact request and is
replayed once afterward. The transition first uses the previous turn's model and
falls back once to the current model when the previous model is unavailable or
cannot complete the request. Its durable marker records whether the cause was a
hash change or model downshift, plus the target model and available target hash,
so restart recovery follows the same path. A bounded 32-entry journal in session
metadata preserves the recent model boundary across restart and normal history
edits without another state store. Older sessions without that journal can still
derive cross-model transitions from their durable user-model history; existing
opaque state remains protected by its persisted model and hash.

Codex reports whether server usage already includes retained encrypted
reasoning through `x-reasoning-included`. OpenCodez preserves that signal from
HTTP responses and WebSocket upgrade metadata in the active turn journal, then
resets it at the next user boundary. When it is absent, older encrypted
reasoning before the current user boundary is estimated with Codex's
base64-aware formula and added only to the compaction decision. Provider usage
and durable message accounting are not rewritten.

If the provider itself reports context overflow while automatic compaction is
enabled, that error is treated as an internal recovery trigger rather than
surfaced as a failed user turn. Manual compaction still stops after writing the
compacted state and waits for the next user message. A manual `/compact` uses
the model currently selected by the caller, even when the previous user turn
used another model. The UI renders the completed divider only after the remote
operation succeeds; a failed request remains an error rather than appearing as
a successful compaction.

#### Compaction Policy

Personal model/family settings from the context menu take precedence over the
configuration defaults below. Their resolved values are captured for the active
turn, including its compaction and replay. An exact alias rule overrides a
base-model rule, which overrides a family rule; missing fields inherit. The
menu shows the effective ceiling and threshold before saving.

`opencodez.responses.context_window` optionally requests a positive ChatGPT
OAuth working window. OpenCodez applies it only through the authenticated model
profile and clamps it to that profile's `max_context_window`; a model with no
larger advertised ceiling cannot be enlarged. The effective value is frozen in
the existing turn journal, so config or catalog changes cannot alter a running
tool loop.

The effective working window is not necessarily the provider's total context
size: input/output limits and the authenticated catalog can advertise different
ceilings. For example, an effective `872000` working window has a default 90%
trigger of `784800`. Requesting a million tokens does not bypass a smaller
advertised ceiling. The turn journal records the profile actually used.

`opencodez.responses.compaction.threshold` controls the fraction of the
effective ChatGPT Responses context at which compaction runs. That context is
the smaller of the provider input limit and the effective model profile's
working window. The threshold defaults to `0.9`, matching
Codex, and accepts values greater than `0` and no greater than `0.9`. This
permits earlier compaction without allowing a less safe threshold than Codex.

Optional `opencodez.responses.compaction.token_limit` is a positive integer and
acts like Codex's absolute `model_auto_compact_token_limit`. The effective limit
is:

```text
min(effective_input_window * threshold, catalog_auto_compact_limit when set, token_limit when set, usable_input_limit)
```

For the fallback GPT-5.6 and GPT-6 profiles, the default trigger is `244800`
tokens. Setting `threshold` to `0.8` moves it to `217600`; setting `token_limit`
to `200000` lowers it further to `200000`.

The catalog's automatic-compaction limit is already a trigger, not another
context window: it caps the result without being multiplied by the threshold
again. The tool-output reduction target is separate: after a provider-reported
overflow, it uses 90% of the effective input window regardless of an earlier
configured trigger. Lowering `token_limit` starts compaction sooner without
shrinking the window available to its request. The provider decides whether the
request fits; a local byte estimate does not impose another input ceiling.

The trigger compares the last provider usage plus estimates for context not yet
accounted for, including newly completed tool results and retained reasoning
when the server has not included it. This can cross the configured threshold
even when the last displayed provider usage is below it; the local request-size
estimate used to bound tool outputs is a separate calculation.

The accounting scope is the full active context, which is the Codex default.
The advanced Codex `body_after_prefix` scope is intentionally not exposed
because OpenCode does not maintain Codex's carried-prefix token counter and an
approximation would make compaction timing unstable.

### Custom Responses Architecture

The fork-specific implementation stays inside the existing OpenAI plugin and
OpenCodez config boundary:

- `packages/core/src/v1/config/opencodez.ts` defines the public wire,
  context-window request, and compaction policy, while
  `packages/core/src/opencodez/settings.ts` owns the `codex` and 90% defaults
  without embedding live model metadata.
- `packages/opencode/src/plugin/openai/codex.ts` enables the mode only when a
  request-scoped capability marker confirms ChatGPT OAuth and the official
  OpenAI adapter. It consumes that marker, supplies the Codex product originator
  required by Fast routing, lowers the authenticated request once, and leaves
  API-key access, alternate adapters, and other providers unchanged.
- `packages/opencode/src/opencodez/codex-responses/` is the complete
  ChatGPT-OAuth subsystem. It has no background worker or second durable store,
  and no other provider imports it.
- `protocol.ts` creates one canonical Codex metadata snapshot for each request:
  installation, session/thread, logical turn, compacted window, request kind,
  and compaction phase. It places that snapshot in
  `client_metadata["x-codex-turn-metadata"]` and derives the compatible HTTP/WS
  projections from the same value. Server control metadata stays on the stream;
  only turn state mutates the active transport lane and only model ETag mutates
  the matching account catalog.
- `catalog.ts` owns an eight-account least-recently-used catalog map. Each
  account has an independent five-minute cache, in-flight refresh, and short
  scheduling barrier for upgrade-header ETags; a missing verified identity uses
  an uncached request and cannot create reusable state. It also owns the
  per-profile `max_context_window` clamp and derives the 90% compaction limit
  when a supported model accepts a configured working window.
- `request.ts` is the single raw request boundary for metadata, Responses Lite
  shaping, deterministic Lite prefix identifiers, routing hints,
  persisted-state injection, and removal of the internal continuation marker.
- `continuation.ts` owns prefix matching, response item normalization,
  `previous_response_id`, and continuation invalidation. Continuation is reused
  across compatible requests and logical user turns; the sticky routing token
  has a shorter turn-scoped lifetime, while the transport connection has a
  longer independent lifetime.
- `compact.ts` builds the canonical V2 trigger request with the existing
  Responses lowering and prepared effective model profile, bounds tool output
  only after provider overflow, requires exactly one completed
  `compaction`/`compaction_summary` item with encrypted content, and installs
  bounded retained user context.
- `compaction.ts` finds persisted compaction items without writing a second
  state store, keeps the bounded turn-settings journal and frozen catalog
  profile, and checks model/backend-snapshot compatibility. A random one-shot
  handoff moves durable context across the AI SDK request boundary; it expires
  after one minute and the process retains at most 128 handoffs. Direct mid-turn
  continuation uses one internal non-network marker to satisfy the AI SDK's non-empty prompt
  validation; the request adapter removes it before network I/O.
- `session-compaction.ts` owns the complete fork-specific remote-compaction
  lifecycle: turn-profile journaling, transition detection, overflow accounting,
  remote request preparation and retry, opaque-state persistence, and pending
  input recovery. The upstream `session/compaction.ts` keeps local summary and
  common marker behavior and delegates the remote branch through this one seam.
- `attempt.ts` owns request kinds, bounded retry policy, and the lightweight
  sampling-attempt journal. It records only part IDs, permits rollback before a
  tool-call side-effect barrier, resumes from durable tool results without
  replaying their side effects, and prevents nested WebSocket-plus-HTTP retry
  multiplication.
- `transport.ts` owns one continuation per session-and-account lane, the
  turn-scoped sticky-routing token, finite fallback state, and the single
  full-request recovery for an unavailable previous response. A 426 upgrade
  response selects HTTP immediately; an opaque rejected upgrade uses a one-minute
  HTTP cooldown; retryable terminal frames consume the same fallback budget as
  broken connections; a 401 returns to the OAuth owner for one token refresh and
  one safe pre-output replay. Codex-mode handshakes carry the thread request id,
  expose model-catalog ETags to the refresh barrier, and WebSocket frames retain
  the explicit streaming flag. A new logical user turn resets sticky routing
  without discarding compatible continuation or a healthy socket.
- `packages/opencode/src/session/model-context.ts` is the shared preparation
  boundary for effective System context, transformed history, and model-visible
  tools used by both sampling and compact requests. The active runner retains
  the prepared request controls through a pending mid-turn compact without a
  second storage layer.
- `packages/opencode/src/session/prompt.ts` owns the explicit follow-up and
  durable-output decision. Shared marker creation, local summarization, and
  auto-continue stay in `packages/opencode/src/session/compaction.ts`; the
  fork-owned remote module owns pre-turn replay, previous-model-first hash
  transitions with one current-model fallback, complete mid-turn history, and
  the pending-input boundary through the first post-compact continuation.
- The transport pool retains at most 256 session entries; transport fallback
  remains sticky until explicit removal or bounded eviction.
  Continuation resets on reconnect, login change, abort, failure, or concurrent
  HTTP fallback; sticky routing is accepted from metadata events, HTTP response
  headers, and WebSocket upgrade headers on runtimes that expose them, then
  resets independently at the next logical user turn. WebSocket handshake
  metadata also carries the server reasoning-accounting signal back to the
  normal AI SDK response boundary.
- `packages/opencode/src/plugin/openai/ws.ts` remains the low-level WebSocket to
  SSE adapter, distinguishes service events from model output for safe recovery,
  and exposes raw response events to the continuation state.

The shared provider and `packages/llm` abstractions are unchanged, keeping this
custom layer small and easy to rebase onto future OpenCode versions.

The Web/Desktop System control is similarly isolated in
`packages/app/src/components/opencodez-prompt-control.tsx`. Both composer
generations inject that one control at the model-control seam and pass its
session metadata through the normal session creation call. The control reuses
upstream localization keys and layout direction, so adding an upstream locale
or changing right-to-left behavior does not create a parallel OpenCodez
translation surface.

The wire capability is decided per request from four facts: provider id
`openai`, the official `@ai-sdk/openai` model adapter, OAuth authentication,
and `opencodez.responses.wire: "codex"`. Request preparation sends that decision
through one private marker to the authenticated OpenAI fetch adapter, which
consumes it before network I/O and fails closed when it is absent. Session
continuation, retry rollback, Codex-only unknown-finish recovery, catalog
accounting, and new remote compaction all use the same decision. This is a hard
isolation boundary rather than a transport hint: API-key OpenAI, compatible
third-party adapters, other providers, and explicit `legacy` mode retain the
upstream request shape and lifecycle. The sole exception is already-persisted
opaque OpenAI compaction state, which is completed over authenticated HTTP so a
mode change cannot discard durable context.

Pinned Codex also contains WebSocket prewarming, which is a latency optimization
rather than a correctness requirement. OpenCodez keeps its existing lazy,
session-affine pool to avoid an idle connection and additional lifecycle state.
Remote Compaction V2 uses the same `/responses` transport and
`compaction_trigger` contract as pinned Codex while adapting installed history
to OpenCode's durable session model. Persisted opaque state follows the
`comp_hash` published by the authenticated Codex model catalog, while reusable
transport and catalog state remain account-scoped. Responses carry the catalog
ETag, so a backend-snapshot change schedules one deduplicated refresh without a
service restart. Known profiles remain only as a short-lived fallback for
catalog outages; maintainers update those profiles when adding a supported base
model, not for routine backend metadata changes.

A pre-output 401 performs one deduplicated OAuth refresh. OpenCodez replays the
already lowered request only when the refreshed account affinity is unchanged;
if identity changed, the failed attempt returns normally and the next request is
rebuilt from canonical session state under the new account.

Remote compaction retry timing follows the same bounded policy as sampling but
prefers a valid server `Retry-After` value over local exponential backoff. This
keeps overload recovery cooperative without adding another scheduler or queue.

## Session Behavior

An inherited System choice follows the active model. Switching from Luna to Sol
therefore changes the effective prompt automatically. A manual `/system` choice
belongs to the session and remains active across model changes.

Choosing `None` explicitly disables the selectable System prompt for the
session.

## Commands

```text
/system
/system <name>
/system none
```

`/system` opens the System selector when no name is provided. The web composer
exposes the same `S: <id>` control.

## Web Operation

`OPENCODE_WEB_SERVERS_JSON` can seed managed server connections in the web app.
Valid user-stored servers remain authoritative and environment entries fill only
missing URLs.

The v2 composer keeps Agent, System, Model, Variant, and Send controls in one
bounded row. Controls shrink and truncate on narrow/mobile layouts while
desktop spacing remains unchanged; Agent, System, and Variant become icon-only
below the `sm` breakpoint so the Model stays readable and the Send action never
leaves the composer.

Browser drafts persist attachments in IndexedDB. Secure origins use SHA-256
content IDs, preserving byte-level duplicate detection. Browsers do not expose
`crypto.subtle` to ordinary LAN HTTP origins, so those origins use random
128-bit IDs from `crypto.getRandomValues` instead. This keeps clipboard paste,
drag-and-drop, and file-picker attachments operational without a hashing
dependency, an additional file scan, or an HTTPS deployment requirement.
Byte-level duplicate detection is unavailable on insecure origins; attachment
persistence and submission behavior are otherwise unchanged.

OpenCodez can embed the built web UI as one packed binary asset. Runtime delivery
unpacks it in memory, applies SPA fallback, preserves MIME types, serves
compressed variants, and emits `Vary: Accept-Encoding`. A versioned on-disk UI
cache remains available when configured.

## Project Safety

Non-git projects remain scoped to the selected directory. Explicit filesystem
roots clamp to the user home directory, and background file indexing is
disabled by default.

`OPENCODE_DISABLE_FFF=1` selects a no-op file-search layer. It starts neither
FFF nor the upstream `rg --files` fallback and retains no background path list.
Consequently Web/TUI fuzzy file suggestions return no entries, but direct
directory listing, file reads, drag-and-drop, and explicit agent `glob`/`grep`
tools continue to work. Set `OPENCODE_DISABLE_FFF=0` to opt into upstream FFF;
when FFF is unavailable, upstream's ripgrep fallback remains available for that
explicit opt-in mode.

The directory picker may browse ancestors and unrelated folders. File listing
applies project ignore rules only to descendants of that project; external
folders are not passed to the gitignore matcher. This keeps explicit browsing
working without widening the project identity or starting a background scan.

## Implementation Map

```text
packages/core/src/opencodez/settings.ts
packages/core/src/opencodez/context-policy.ts
packages/core/src/opencodez/prompt-policy.ts
packages/core/src/opencodez/session.ts
packages/core/src/opencodez/slash.ts
packages/core/src/filesystem/search.ts
packages/opencode/src/opencodez/prompt-library.ts
packages/opencode/src/opencodez/context-settings.ts
packages/opencode/src/opencodez/prompt-store.ts
packages/opencode/src/opencodez/default-prompts/
packages/opencode/src/plugin/openai/codex.ts
packages/opencode/src/opencodez/codex-responses/attempt.ts
packages/opencode/src/opencodez/codex-responses/capability.ts
packages/opencode/src/opencodez/codex-responses/catalog.ts
packages/opencode/src/opencodez/codex-responses/compact.ts
packages/opencode/src/opencodez/codex-responses/compaction.ts
packages/opencode/src/opencodez/codex-responses/continuation.ts
packages/opencode/src/opencodez/codex-responses/protocol.ts
packages/opencode/src/opencodez/codex-responses/request.ts
packages/opencode/src/opencodez/codex-responses/session-compaction.ts
packages/opencode/src/opencodez/codex-responses/transport.ts
packages/opencode/src/plugin/openai/ws.ts
packages/opencode/src/session/llm/request.ts
packages/opencode/src/server/routes/instance/httpapi/groups/opencodez.ts
packages/opencode/src/server/routes/instance/httpapi/handlers/opencodez.ts
packages/schema/src/opencodez-prompts.ts
packages/schema/src/opencodez-context.ts
packages/app/src/opencodez/
packages/tui/src/component/opencodez-dialogs.tsx
packages/app/src/components/prompt-input.tsx
packages/app/src/utils/draft-store.ts
packages/session-ui/src/v2/components/prompt-input/attachments.ts
packages/session-ui/src/v2/components/prompt-input/interaction.ts
packages/session-ui/src/v2/components/prompt-input/index.tsx
```

The OpenAPI document and JavaScript SDK are generated from the server contract.

## Release Verification

A release update should merge the upstream release tag rather than copy its
tree. Keep the OpenCodez release assets, binary identity, updater, runtime
roots, System control, project-safety guards, and Codex Responses subsystem as
the protected fork boundary. When upstream changes a shared composer, retain
its current draft, attachment, localization, accessibility, and directionality
behavior first, then reconnect the isolated System control at the existing
model-control seam. Generated Protocol, OpenAPI, and SDK files must come from
their normal generators rather than manual edits.

The current OpenCode base is `v1.18.33`. Prompt provenance (`rust-v0.170.0`)
is separate from the Responses protocol baseline (`rust-v0.153.4` with the
documented catalog-tier addition). Updating prompts does not claim complete
parity with every new Codex subsystem. In particular, the fork does not import
Codex Guardian, daemon, workspace-routing, or post-final compaction machinery.

GitHub hosts source and ready release archives. This fork has no Actions
workflows, PR/issue bots, scheduled automation, or required status checks.
Run relevant package typechecks, generated-client drift checks, and targeted
tests on the build host. Build all targets with `OPENCODEZ_BUILD=1`,
`OPENCODE_CHANNEL=latest`, and the complete `OPENCODE_VERSION`. Package each
binary with its own SHA-256 file, check archive contents, and verify runtime
behavior against the final production artifact. Publish the verified archives
with `gh release` at the exact source commit.

**По-русски.** Проверки и сборка выполняются на сборочном сервере. GitHub
хранит исходники и готовые релизы; Actions, боты PR/issues, задания по
расписанию и обязательные статусные проверки в форке отключены.

A release should confirm the mapped System prompts, both Responses wire modes,
strict legacy local-compaction and partial-output parity, non-OpenAI provider
isolation, default and configured compaction thresholds, one streamed V2
compaction trigger with exactly one opaque result, logical-turn sticky routing, exact per-transport
retry budgets, partial-attempt rollback before the tool side-effect barrier,
compatible cross-turn incremental requests with safe full-request resets, frozen
same-turn catalog behavior, provider-isolated post-turn compaction,
chronological prompt, revert, fork, and remote-compaction boundaries,
reasoning-aware usage accounting, oversized-replay failure, both `comp_hash` and
model-downshift transitions, cooperative compaction retry delay, remote state
persistence across restart, generated SDK, one production Linux build, embedded
web UI startup, and desktop/mobile System selector behavior. The public release
must contain all platform archives
plus one SHA-256 file per archive.
