# Osysharp.Models.OpenAi — changes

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
