# Osysharp.Models.Gemini — changes

## 2.1.0
On Osysharp.Llm 4.9; osy 0.29.1 or later.
- Web search (`LlmServerToolKind.WebSearch`) on `gemini-2.5-flash-lite`, with or without the `models/` prefix, sent as
  Gemini's `googleSearch` tool. No other model lists it, and no model lists web fetch.
- `SendsServerTools` passes the model over under any list of domains (the organization's, or the app's own to keep to
  or to block), beside the app's own tools, or with a schema for the answer, since `googleSearch` takes no list.
- The answer's search, what it found and the cited words come back as the provider's own blocks, streamed too. Each
  request sent with the search is metered as one search at the price book's `WebSearch`, and `toolUsePromptTokenCount`
  as input. On a following turn the search goes back as nothing and the words as plain text; a search block the app
  made up is refused `ArgumentException` before anything is sent.
- `GeminiClient.SearchSuggestions(content)` returns the search suggestions Google's terms require an app to show.

## 2.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `GeminiAnswer` → `GeminiClient.Answer` (a class)
  - `GeminiCandidate` → `GeminiClient.Candidate` (a class)
  - `GeminiContent` → `GeminiClient.Content` (a class)
  - `GeminiFunctionCall` → `GeminiClient.FunctionCall` (a class)
  - `GeminiGenerationConfig` → `GeminiClient.GenerationConfig` (a class)
  - `GeminiPart` → `GeminiClient.Part` (a class)
  - `GeminiRequest` → `GeminiClient.Request` (a class)
  - `GeminiUsage` → `GeminiClient.Usage` (a class)
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Models.Gemini@2;`, then the calls above.

## 1.5.0
On Osysharp.Llm 4.3.
- Each model says its input window (`ILlmClient.InputWindowOf`, what `InputWindowOf(model)` answers when neither the
  price book nor the app says one), from its own page in Google's docs: 1,048,576 tokens on Gemini 2.5 (Pro, Flash,
  Flash-Lite), 2.0 Flash, the 3.x models and Gemini 4 (Carbon, Argon, Neon, Hydrogen — whose 1,048,576 is input and
  output together). Gemini 1.5 and 1.0, Gemma, an embedding model and any model not listed say none.
