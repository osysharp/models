# Osysharp.Models.Gemini — the Google Gemini API as a model client

The class that talks to Gemini, **written in Osy#**. Name it on the models it serves and every `Llm.Complete`,
`Llm.Stream`, `Llm.Extract<T>` and `Llm.Decide<T>` call to those models goes through it. Osysharp.Llm names no provider
anywhere.

## Use case

You want to reach a model. The usual answer is that your tooling ships support for some providers and you wait for the
rest — which means the provider released last week, the gateway your company routes everything through, and the model
you host yourself are all "not supported".

This kit is the answer instead: **a provider is a class.** It is ordinary Osy# over `Http.*` and `JsonSerializer`,
using nothing an app cannot use, so you can read all of it and copy it. What it implements —
`Osysharp.Llm.ILlmClient`, two members — is the only thing the Llm kit knows.

It is also the kit that shows the contract is not Anthropic's shape with other names on it. Gemini diverges more than
any of the three, and all of it stays inside this class:

| Gemini | the contract |
|---|---|
| roles are `user` / `model` | `"user"` / `"assistant"` |
| the system prompt is a separate `system_instruction` | a `SystemPrompt` / `SystemSegments` on the request |
| the model id travels in the URL **path** | a `Model` on the request |
| a tool result is keyed by the function's **name** — there are no call ids | a `ToolUseId` pairing a call with its result |
| a whole function call arrives in one part, with no argument deltas | `ToolUseStart` → `ToolInputDelta` → `ToolUseEnd` |

It has no user interface, so there is nothing to screenshot: it is where a model call goes.

## Install and use

```osy
// app.osy — a package gets no authority from being depended on, so the host is granted here or the app does not compile
app Support {
  model "**/*.osy";
  use Osysharp.Llm@3;
  use Osysharp.Models.Gemini@2 { egress "generativelanguage.googleapis.com"; }
}
```

```osy
// config.osy
using Osysharp.Llm;
using Osysharp.Models.Gemini;

app.Secrets = [ new Secret("Gemini") ];

app.Llm = new LlmSetup {
  Models = [
    new LlmModel { Name = "Fast", Client = new GeminiClient { ApiKey = Secret.Gemini }, Model = "gemini-2.5-flash",
                   Price = new LlmPrice { Input = 0.30m, Output = 2.50m } },
    new LlmModel { Name = "Strong", Client = new GeminiClient { ApiKey = Secret.Gemini }, Model = "gemini-2.5-pro",
                   Price = new LlmPrice { Input = 1.25m, Output = 10 } },
  ],
  Default = "Fast",
};
```

Then `osy secret set Gemini`, and call it: `await Llm.Complete("Summarise this: " + note)`. Which model serves which call is a
separate decision — see [`Osysharp.LlmRouter`](../llm-router) and [`Osysharp.Llm`](../llm).

## Settings

| | |
|---|---|
| `ApiKey` | your Gemini key. Declared here so the app names its own secret; this package never learns which. |
| `BaseUrl` | the API root. Google's own unless you are pointed at a proxy that speaks the same wire. |
| `ApiVersion` | `v1beta` (the default) carries the tool surface this kit uses; `v1` is the stable subset. |
| `MaxTokens` | what to ask for when the request does not say. Gemini does not require a bound; this sends one anyway, because an unbounded answer is an unbounded bill. |

## What it does, and what it deliberately does not

- **No effort.** A model of this kit takes no effort (`LlmModel.Efforts()` is empty). A request's `Effort` is not sent,
  and the meter row keeps what the call asked (`ModelCall.Effort`).
- **Google Search on Gemini 2.5 Flash-Lite, and only where no list of domains is in force.** `LlmModel.ServerTools()`
  lists web search for `gemini-2.5-flash-lite` and nothing for any other model; no model lists web fetch. A request
  offering web search goes out with Gemini's `googleSearch` tool alone. Gemini's tool takes no list of domains, so the
  model is passed over before anything is held or sent when the organization keeps a list, when the app names domains to
  keep to or to block, when the request also offers the app's own tools, or when it asks for a typed value. Gemini 3
  and later are left out because Google bills each search the model chooses, with no bound a request can set.
  - The answer comes back as the search (`ServerToolUse`, its queries as `InputJson`), what it found
    (`ServerToolResult`), and the words, with the pages they cite as `CitationsJson`. A streamed answer sends the search
    and the citations once its words are written, and the whole answer in `MessageComplete.Content`.
  - Each request sent with the search is metered as one search at the price book's `WebSearch`, since Google bills a
    grounded prompt once. What the search brought into the prompt (`toolUsePromptTokenCount`) is metered as input.
  - On a following turn the earlier answer goes back as its words alone: Gemini has no place for the search. A search
    block Gemini did not make is refused before anything is sent.
  - **Show the search suggestions.** Google's terms for grounding require an app to show the search suggestions beside a
    grounded answer. `GeminiClient.SearchSuggestions(response.Content)` returns them as the HTML and CSS Google rendered,
    or "" when the answer was not grounded.
- **Structured output.** When the request carries a schema (`LlmRequest.OutputSchemaJson`, which `Llm.Extract<T>` and
  `Llm.Decide<T>` set), it goes out as `generationConfig.responseMimeType` (`application/json`) with
  `generationConfig.responseJsonSchema`. The answer comes back as the candidate's text, which is the JSON.
- **Tool choice.** `LlmRequest.ToolChoice` is sent as `toolConfig.functionCallingConfig`: `Any` is mode `ANY`, `None` is
  mode `NONE`, and `Named` is mode `ANY` with `allowedFunctionNames` holding the one function; `Auto` sends nothing.
- **A tool call wins over the finish reason.** Gemini answers `STOP` on a turn that asked for a tool, so reading the
  reason alone would tell the caller the model was finished while its answer is a tool call waiting to be run.
- **A tool result is wrapped when it must be.** Gemini requires an object at `functionResponse.response`: an object is
  passed through, an array is wrapped under `result`, and anything that is not JSON — a number, a sentence — is
  wrapped as a JSON string, which is the honest reading of it.
- **The cached prefix is not charged twice.** Gemini counts cached tokens INSIDE `promptTokenCount`, so the kit reports
  `promptTokenCount − cachedContentTokenCount` as input and the cached count beside it.
- **It does not choose a model.** `request.Model` arrives already decided by the app's router. A provider that
  second-guessed the decision would make every routing policy advisory.
- **It does not police spend.** The budget reservation, the meter row and the cost all come from the token counts
  reported here, so it reports what Gemini reported, never an estimate.
- **Prompt caching by order.** Gemini caches a prompt's prefix by itself (implicit caching, from Gemini 2.5), and the
  Llm kit refuses a request whose pieces are not most stable first, so the system segments join in that order and
  nothing about the cache is sent. `LlmModel.Caching()` says it from Google's price list: automatic, no write charge, a
  read at 0.1 of input (0.05 on Gemini 4), and the shortest prefix that caches — 2,048 tokens on Gemini 2.5, 4,096 on
  3.x and 4. Any other model declares nothing and is priced at the conservative rates.
- **No explicit context caching** (Gemini's `cachedContent` API). The implicit cache is read and reported; managing a
  cache resource is a separate feature with its own lifetime, and it is not something a provider should do behind an
  app's back.

## Source

`model/GeminiClient.osy` is the client; `model/GeminiClient.osy` is the request body as a typed class plus Gemini's
response JSON, with `[ExternalName]` on each field so the class names stay Osy#'s and the wire stays Google's.

## Tested

`kits/gemini/tests` is a plant nursery that answers growers. Nothing is sent to Google: `Http.Post.Stub` stands in for
it, so each test reads the exact request that would have gone out and decides what comes back. Four tests cover: the
address (model in the path, key in a header), system instruction and body of a plain question, with the answer read
back and the meter pricing the cached prefix apart from the fresh prompt; a typed value asked for through
`responseMimeType` and `responseJsonSchema`; a tool call read back as one, with `toolConfig` as sent for each choice;
and a 503 answer surfacing as the provider's failure and landing on the meter as a failed call. `search.test.osy` covers
Google Search grounding: the search sent and its answer read back cited and metered, whole and streamed; the model passed
over under a list of domains, beside the app's tools or with a schema; and what goes back on a following turn.

```
osy test kits/gemini/tests
```

## Examples

Taken from this package's own tests, which compile and run on every release.

```osy
using Osysharp.Llm;
using Osysharp.Models.Gemini;
using PlantNursery;

[Test]
void caching_by_family() {
  var flash = CachingOf("gemini-2.5-flash");
  Assert.Equal(LlmCacheKind.Automatic, flash.Kind);
  Assert.Equal(0, flash.Lifetimes.Count);
  Assert.Equal(2048, flash.MinimumTokens);
  Assert.Equal(0.1m, flash.ReadFactor);
  Assert.Equal(2048, CachingOf("models/gemini-2.5-pro").MinimumTokens);
  Assert.Equal(4096, CachingOf("gemini-3-pro").MinimumTokens);
  Assert.Equal(0.1m, CachingOf("gemini-3.1-flash").ReadFactor);
  var four = CachingOf("gemini-4-carbon");
  Assert.Equal(4096, four.MinimumTokens);
  Assert.Equal(0.05m, four.ReadFactor);
  // A model Google's price list does not name a cache price for: nothing declared, priced conservatively.
  Assert.Equal(LlmCacheKind.None, CachingOf("gemini-2.0-flash").Kind);
  Assert.Equal(1m, CachingOf("gemini-2.0-flash").ReadFactor);
}
```

From [`tests/caching.test.osy`](tests/caching.test.osy).

```osy
using Osysharp.Llm;
using Osysharp.Http;
using PlantNursery;
using Osysharp.Models.Gemini;

[Test(Keys)]
void a_question_goes_out_in_geminis_shape_and_its_answer_and_usage_come_back() {
  Http.Post.Stub((url, body, headers) => {
    new Sent { Url = url, Body = body, Key = headers["x-goog-api-key"] };
    return Says("Once a week.", 5000, 1000, 200);
  });
  Assert.Equal("Once a week.", Answer("How often do I water a fig?"));

  var sent = Sent.Single();
  // The model travels in the address, and the key in a header — never in the address.
  Assert.Equal("https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent", sent.Url);
  Assert.Equal("g-test", sent.Key);
  Assert.DoesNotContain("\"model\"", sent.Body);
  // The system prompt is its own object, and the question a user turn.
  Assert.Contains("\"system_instruction\":{\"parts\":[{\"text\":\"You advise growers.\"}]}", sent.Body);
  Assert.Contains("How often do I water a fig?", sent.Body);
  Assert.DoesNotContain("toolConfig", sent.Body);
  Assert.DoesNotContain("responseMimeType", sent.Body);

  // Google counts the cached prefix inside the prompt; the meter is told them apart:
  // 4000 fresh at $0.30 a million, 1000 cached at $0.03, 200 out at $2.50 — 1200 + 30 + 500.
  var row = ModelCall.Single();
  Assert.Equal(4000, row.InputTokens);
  Assert.Equal(1000, row.CacheReadTokens);
  Assert.Equal(200, row.OutputTokens);
  Assert.Equal(1730, row.CostMicros);
}
```

From [`tests/gemini.test.osy`](tests/gemini.test.osy).

```osy
using Osysharp.Llm;
using Osysharp.Http;
using PlantNursery;
using Osysharp.Models.Gemini;

[Test(Searching)]
void under_a_domain_list_a_gemini_web_search_is_refused_before_anything_is_sent() {
  AnsweringGrounded();

  LlmServerTool.WebDomainsInForce.Stub(() => "gardens.example");
  Assert.Equal("Osysharp.Llm.LlmRouteDenied", RefusedOn(LookUp("How often do I water a fig?", [], []), "Searcher"));
  LlmServerTool.WebDomainsInForce.Stub(() => "");
  Assert.Equal("Osysharp.Llm.LlmRouteDenied", RefusedOn(LookUp("How often do I water a fig?", ["gardens.example"], []), "Searcher"));
  Assert.Equal("Osysharp.Llm.LlmRouteDenied", RefusedOn(LookUp("How often do I water a fig?", [], ["spam.example"]), "Searcher"));
  Assert.Equal(0, Sent.Count());
  Assert.Equal(0, ModelCall.Count());

  Assert.Equal("served", RefusedOn(LookUp("How often do I water a fig?", [], []), "Searcher"));
  Assert.Equal(1, Sent.Count());
}
```

From [`tests/search.test.osy`](tests/search.test.osy).

## Learn more

- [The Osysharp.Models.Gemini reference](https://osysharp.com/reference/agent/kit-gemini/)
- [Osysharp.Models.Gemini in the package catalogue](https://osysharp.com/packages/#osysharp-models-gemini)
- [The Osy# reference](https://osysharp.com/reference/) — the language, the runtime and every kit
- [`llms-full.txt`](https://osysharp.com/llms-full.txt) — the whole reference and specification as one Markdown file, for a coding agent

## Licence

MIT — see [`LICENSE`](LICENSE).
