# Osysharp.Models.Anthropic — changes

## 2.2.0
- An answer's usage and a stream's closing delta are read whole, with the fields Anthropic sends today:
  `AnthropicClient.Usage` gains `ServiceTier`, `InferenceGeo`, `Speed` and `OutputTokensDetails`, and
  `AnthropicClient.StreamDelta` gains `StopSequence`, `StopDetails` and `Container`. Every call no longer writes a
  warning that the body carries fields nothing declares. The meter still prices from the token counts alone.

## 2.1.1
- An answer that used web search or web fetch goes back in the next round as it came: a fetched page whose text holds
  brackets or braces is no longer refused. A provider block the app wrote that points Anthropic at a URL or a file is
  still refused.

## 2.1.0
On Osysharp.Llm 4.8.
- A request asking for its thinking shown (`LlmRequest.ThinkingShown`) goes out, on a model that thinks, with adaptive
  thinking and `display` beside it: `"summarized"` or `"omitted"`. With no effort said, asking for it turns adaptive
  thinking on. A model that does not think is sent no thinking, whatever is asked.
- Streamed with `Summarized`, each `thinking_delta` reaches the caller as a `ThinkingDelta` in the order it came, before
  the block ends; the whole block, with its signature, still follows as a `ProviderBlock`.
- A request that asks for nothing goes out and streams exactly as before.

## 2.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `AnthropicBlock` → `AnthropicClient.Block` (a class)
  - `AnthropicCacheCreation` → `AnthropicClient.CacheCreation` (a class)
  - `AnthropicMessageRequest` → `AnthropicClient.MessageRequest` (a class)
  - `AnthropicMessageResponse` → `AnthropicClient.MessageResponse` (a class)
  - `AnthropicRawMessageResponse` → `AnthropicClient.RawMessageResponse` (a class)
  - `AnthropicRawStreamEvent` → `AnthropicClient.RawStreamEvent` (a class)
  - `AnthropicServerToolUsage` → `AnthropicClient.ServerToolUsage` (a class)
  - `AnthropicStreamDelta` → `AnthropicClient.StreamDelta` (a class)
  - `AnthropicStreamEvent` → `AnthropicClient.StreamEvent` (a class)
  - `AnthropicStreamMessage` → `AnthropicClient.StreamMessage` (a class)
  - `AnthropicUsage` → `AnthropicClient.Usage` (a class)
- No longer public, so a project cannot name them: the classes `AnthropicMarks`, `AnthropicPlace` and `AnthropicSentBlock`. They are `AnthropicClient`'s own now.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Models.Anthropic@2;`, then the calls above.

## 1.13.0
On Osysharp.Llm 4.3.
- Each model says its input window (`ILlmClient.InputWindowOf`, what `InputWindowOf(model)` answers when neither the
  price book nor the app says one), by its family from Anthropic's models table: 1,000,000 tokens on Fable 5.x, Mythos
  5.x and Mythos Preview, Opus 5.5, 5, 4.8, 4.7 and 4.6, Sonnet 5.5, 5 and 4.6, Haiku 5.5; 200,000 on Opus 4.5, 4.1 and
  4, Sonnet 4.5 and 4, Haiku 4.5. None on Claude 3 (no page gives each model its own figure), nor for an id in Amazon
  Bedrock's or Google Cloud's form.
- A provider tool result goes back only as the type it was read as (its `ToolName`), so a result the Llm kit did not
  count for a call never answers that call at Anthropic.

## 1.12.0
On Osysharp.Llm 4.3.
- Each model says which files it reads (`LlmModel.Files()`), by its family: a picture and a PDF on every Claude model
  since Claude 3.5; a picture alone on Claude 3 (Opus, Sonnet, Haiku). A PDF is never sent to a model that reads none.

## 1.11.0
On Osysharp.Llm 4.2.
- A web fetch goes out with `max_content_tokens`: the bound the Llm kit reserves each use at
  (`LlmServerTool.MaxContentTokens`, 5000 when not said), so a page longer than that is cut there.
- A provider tool call that goes back goes out only under the name and the id the Llm kit judged it by
  (`LlmContentBlock.ToolName`, `ToolUseId`), and a provider tool result only under the id it was read as answering: a
  block whose own JSON names another tool or carries another id is refused before anything is sent.

## 1.10.0
On Osysharp.Llm 4.1.
- Each model says which of Anthropic's web tools it runs (`LlmModel.ServerTools()`), from Anthropic's supported-model
  lists by the model's family, so a dated snapshot answers as its family: web search and web fetch on every Claude 5
  model, Mythos Preview, Opus 4.8, 4.7, 4.6 and 4.5, Sonnet 4.6 and 4.5 and Haiku 4.5; none on Opus 4.1, Opus 4,
  Sonnet 4, Claude 3 or a model not yet on the list. An Amazon Bedrock id runs none; a Google Cloud id (`…@date`) runs
  web search alone, sent as the first web search version, the only one offered there.
- A request offering a tool the model does not run is not sent to it (Osysharp.Llm 4.1); before, it was sent.
- `tool_choice: none` goes out when a request declares only Anthropic's own tools and lets the model begin none — a
  call that goes on with a search the model left waiting.

## 1.9.0
On Osysharp.Llm 4.
- The kit places the cache marks from each piece's level: an hour at the end of the `Shared` content and at the end
  of the `Session` content, an hour where the system meets a conversation at the same level, and five minutes on the
  round when tools are offered and the model may call one. At most four, every hour before the five minutes, never on
  a thinking block. The request asks for none of them.
- `CachingOf(model)`: explicit marks, five minutes at 1.25 and an hour at 2 times input, the family's minimum, and a
  read at 0.1 — 0.05 on Opus 5.5 and Sonnet 5.5, 0.025 on Fable 5.1, 5.2 and Mythos 5.1, 5.2.
- A one-off system prompt is `Shared` and pays the hour's write once; say `Turn` on it when nothing will ask it again.

## 1.8.0
- Each model says which efforts it takes and whether it thinks (`LlmModel.Efforts()`, `LlmModel.Thinks()`; Osysharp.Llm
  3.14), from Anthropic's table by the model's family, so a dated snapshot or a cloud platform's id answers as its
  family: every current model takes `Low` to `Max` with adaptive thinking; Opus 4.6 and Sonnet 4.6 have no `XHigh`; Opus
  4.5 takes `Low` to `High` and thinks only with a token budget, which this client does not send; Sonnet 4.5, Haiku 4.5
  and older take none. A model newer than the table takes all five.
- A request's effort goes out only as the model takes it: an effort it lacks is sent as the nearest lower one it takes,
  and a model that takes none is sent no effort and no thinking (Anthropic refused the request before). Adaptive
  thinking is sent only to a model that has it.
- Needs Osysharp.Llm 3.14.
