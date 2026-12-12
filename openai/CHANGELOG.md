# Osysharp.Models.OpenAi — changes

## 2.1.0
On Osysharp.Llm 4.9; osy 0.29.1 or later.
- Web search (`LlmServerToolKind.WebSearch`) on the models whose OpenAI page lists it: gpt-4.1, gpt-4o, o3, o4-mini and
  the gpt-5 and gpt-6 families, a dated snapshot as its model. Not gpt-4o-mini, gpt-4.1-mini, gpt-4.1-nano, o3-mini or
  o1, and nothing from another endpoint. Web fetch is refused on every model, as before.
- A request offering web search, or going on from an answer holding OpenAI's own blocks (`Thinking`, `ServerToolUse`,
  `ServerToolResult`), goes to the Responses API (`POST /v1/responses`) with `store: false` and `max_tool_calls`; every
  other request goes to Chat Completions exactly as before.
- The organization's list of domains goes out as `filters.allowed_domains`, the app's blocked domains alone as
  `filters.blocked_domains`. `SendsServerTools` passes a model over when OpenAI cannot hold the list as written: more
  than 100 entries, an entry with a path, or a list of domains to keep to on any model but gpt-4o and gpt-4.1.
- The answer's reasoning, searches and citations come back as the provider's blocks, streamed too; each search is
  metered at the price book's `WebSearch`. What goes back on a following turn is checked and rebuilt from the keys
  OpenAI makes; a block the app made up is refused `ArgumentException` before anything is sent.

## 2.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `OpenAiChatRequest` → `OpenAiClient.ChatRequest` (a class)
  - `OpenAiChatResponse` → `OpenAiClient.ChatResponse` (a class)
  - `OpenAiChoice` → `OpenAiClient.Choice` (a class)
  - `OpenAiPromptTokensDetails` → `OpenAiClient.PromptTokensDetails` (a class)
  - `OpenAiResponseMessage` → `OpenAiClient.ResponseMessage` (a class)
  - `OpenAiStreamChunk` → `OpenAiClient.StreamChunk` (a class)
  - `OpenAiStreamOptions` → `OpenAiClient.StreamOptions` (a class)
  - `OpenAiToolCall` → `OpenAiClient.ToolCall` (a class)
  - `OpenAiToolCallFunction` → `OpenAiClient.ToolCallFunction` (a class)
  - `OpenAiUsage` → `OpenAiClient.Usage` (a class)
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Models.OpenAi@2;`, then the calls above.

## 1.5.0
On Osysharp.Llm 4.3.
- Each model says its input window (`ILlmClient.InputWindowOf`, what `InputWindowOf(model)` answers when neither the
  price book nor the app says one), from its own page on OpenAI's site: its "Maximum input tokens" where the page gives
  one (922,000 on GPT-6.x and GPT-5.6; 272,000 on GPT-5, 5-mini, 5-nano, 5.4-mini and 5.4-nano), else its context
  window (1,050,000 on GPT-5.5 and 5.4; 1,047,576 on GPT-4.1; 400,000 on GPT-5.2 and 5.1; 200,000 on o3, o4-mini,
  o3-mini and o1; 128,000 on GPT-4o). A dated snapshot answers as its model; any other model, and a client pointed at
  another endpoint (`BaseUrl`), say none.
