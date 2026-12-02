# Osysharp.Models.Gemini — changes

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
