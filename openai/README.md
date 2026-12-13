# Osysharp.Models.OpenAi — the OpenAI Chat Completions API as a model client

The class that talks to OpenAI, **written in Osy#** — and to anything else that speaks the same wire. Name it on the
models it serves and every `Llm.Complete`, `Llm.Stream`, `Llm.Extract<T>` and `Llm.Decide<T>` call to those models goes
through it. Osysharp.Llm names no provider anywhere.

## Use case

You want to reach a model. The usual answer is that your tooling ships support for some providers and you wait for the
rest — which means the provider released last week, the gateway your company routes everything through, and the model
you host yourself are all "not supported".

This kit is the answer instead: **a provider is a class.** It is ordinary Osy# over `Http.*` and `JsonSerializer`,
using nothing an app cannot use, so you can read all of it, copy it, and point the copy at whatever speaks a similar
wire. What it implements — `Osysharp.Llm.ILlmClient`, two members — is the only thing the Llm kit knows.

It has no user interface, so there is nothing to screenshot: it is where a model call goes.

## Install and use

```osy
// app.osy — a package gets no authority from being depended on, so the host is granted here or the app does not compile
app Support {
  model "**/*.osy";
  use Osysharp.Llm@3;
  use Osysharp.Models.OpenAi@2 { egress "api.openai.com"; }
}
```

```osy
// config.osy
using Osysharp.Llm;
using Osysharp.Models.OpenAi;

app.Secrets = [ new Secret("OpenAi") ];

app.Llm = new LlmSetup {
  Models = [
    new LlmModel { Name = "Fast", Client = new OpenAiClient { ApiKey = Secret.OpenAi }, Model = "gpt-4o-mini",
                   Price = new LlmPrice { Input = 0.15m, Output = 0.60m } },
    new LlmModel { Name = "Strong", Client = new OpenAiClient { ApiKey = Secret.OpenAi }, Model = "gpt-4o",
                   Price = new LlmPrice { Input = 2.50m, Output = 10 } },
  ],
  Default = "Fast",
};
```

Then `osy secret set OpenAi`, and call it: `await Llm.Complete("Summarise this: " + note)`. Which model serves which call is a
separate decision — see [`Osysharp.LlmRouter`](../llm-router) and [`Osysharp.Llm`](../llm).

## An endpoint OpenAI never heard of

vLLM, llama.cpp, OpenRouter, a gateway of your own — anything that implements `/v1/chat/completions`. It is the same
class with two settings:

```osy
app Support {
  model "**/*.osy";
  use Osysharp.Llm@3;
  use Osysharp.Models.OpenAi@2 {
    egress "api.openai.com";
    egress "vllm.internal";     // YOUR host. This package cannot declare a host its consumer chooses.
  }
}
```

```osy
new LlmModel {
  Name = "Local",
  Client = new OpenAiClient { ApiKey = Secret.Local, BaseUrl = "http://vllm.internal:8000", LegacyMaxTokens = true },
  Model = "llama-3.3-70b",
}
```

This package's manifest says `egress consumer;` — *a host the consumer names* — so it declares the shape of what it
reaches without naming a host it cannot know. It hands over no authority: your grant on the `use` is the only thing that
names a host, and a package granted nothing reaches nothing.

## Settings

| | |
|---|---|
| `ApiKey` | your OpenAI key. Declared here so the app names its own secret; this package never learns which. |
| `BaseUrl` | the API root. OpenAI's own unless you are pointing at an endpoint that speaks the same wire. |
| `MaxTokens` | what to ask for when the request does not say. OpenAI does not require a bound; this sends one anyway, because an unbounded answer is an unbounded bill. |
| `LegacyMaxTokens` | send the legacy `max_tokens` instead of `max_completion_tokens`. False for OpenAI itself — its reasoning models refuse `max_tokens` outright. True for most compatible servers, which only implemented the legacy field. |

## What it does, and what it deliberately does not

- **No effort.** A model of this kit takes no effort (`LlmModel.Efforts()` is empty). A request's `Effort` is not sent,
  and the meter row keeps what the call asked (`ModelCall.Effort`).
- **Web search, on the Responses API.** A model whose page on OpenAI's site lists web search runs it
  (`LlmModel.ServerTools()` is `[WebSearch]`): gpt-4.1, gpt-4o, o3, o4-mini and the gpt-5 and gpt-6 families, a dated
  snapshot as its model. Not gpt-4o-mini or gpt-4.1-mini (OpenAI bills each search there a fixed block of tokens no usage
  reports), not gpt-4.1-nano, o3-mini or o1, and nothing from another endpoint (`BaseUrl`). OpenAI has no web fetch.
  A request offering search, or going on from an answer holding OpenAI's own blocks, goes to `POST /v1/responses`; every
  other request stays on Chat Completions, unchanged.
  - It goes out as the `web_search` tool with `max_tool_calls` set to the uses held for it, and `store: false` always —
    the whole conversation is sent every time, never left with OpenAI.
  - The organization's list of domains goes out as `filters.allowed_domains` (narrowed by the app's own, never widened);
    the app's blocked domains go out alone as `filters.blocked_domains` when there is no list. A list OpenAI cannot hold
    as written — more than 100 entries, an entry with a path, a list of domains to keep to on any model but gpt-4o and
    gpt-4.1 (a reasoning model also opens pages inside a search, and no OpenAI page says the list binds those) — is never
    sent: the model is passed over before anything is held or sent (`LlmModel.SendsServerTools`).
  - The answer comes back as the model's reasoning (`Thinking`), each search (`ServerToolUse` and, as it has already run,
    its `ServerToolResult`) and its words with the sources they cite (`CitationsJson`); each search is metered at the
    price book's `WebSearch`. Sent back on the next turn, OpenAI's own items are checked and rebuilt from the keys OpenAI
    makes; one the app made up is refused before anything is sent. Web fetch is refused on every model.
- **Structured output.** When the request carries a schema (`LlmRequest.OutputSchemaJson`, which `Llm.Extract<T>` and
  `Llm.Decide<T>` set), it goes out as `response_format` of type `json_schema` with `strict: false`. Strict mode
  demands every property be `required`, and a schema written from a type leaves a nullable member out of `required`,
  which strict mode refuses; unstrict, the model is still given the schema and follows it. The answer comes back as the
  message's content — one text block whose text is the JSON.
- **Tool choice.** `LlmRequest.ToolChoice` is sent as `tool_choice`: `Any` is `"required"` (OpenAI's word for "any of
  them"), `None` is `"none"`, `Named` is `{"type":"function","function":{"name":…}}`; `Auto` sends nothing.
- **Streaming with usage.** `stream_options.include_usage` is always set when streaming, because without it the token
  counts never arrive and the last event of the stream — the one the meter prices from — carries zeros.
- **It always sends a `MessageComplete`**, even if the stream is cut short — not only when a `finish_reason` arrives —
  so a dropped connection still produces a call the meter can record.
- **The cached prefix is not charged twice.** OpenAI counts cached tokens INSIDE `prompt_tokens`, so the kit reports
  `prompt_tokens − cached_tokens` as input and the cached count beside it. The two add up to what OpenAI billed.
- **It does not choose a model.** `request.Model` arrives already decided by the app's router. A provider that
  second-guessed the decision would make every routing policy advisory.
- **It does not police spend.** The budget reservation, the meter row and the cost all come from the token counts
  reported here, so it reports what OpenAI reported, never an estimate.
- **Prompt caching by order and key.** OpenAI caches a prompt's prefix by itself. The Llm kit refuses a request whose
  pieces are not most stable first, so the system segments join in that order; and to OpenAI's own endpoint the kit
  sends `prompt_cache_key` — 32 hex characters of the SHA-256 of the model and the request's `Shared` and `Session`
  prefix — so the requests of one session reach the same cache. On gpt-5.6 and later OpenAI bills a write at 1.25 times
  input (`prompt_tokens_details.cache_write_tokens`): the kit reports it as `CacheCreationTokens` and settles it at the
  write price BESIDE the prompt — input stays `prompt_tokens − cached_tokens`. OpenAI's Chat Completions reference does
  not say whether `prompt_tokens` holds the writes (its Responses API's `input_tokens` does), so the kit takes the
  reading that can only over-count: by `cache_write_tokens` × input at most, never under. The call is reserved at input
  plus the write price (`LlmCaching.WritesBesidePrompt`), so even a prompt written whole settles within its hold.
  `LlmModel.Caching()` says it per model, as OpenAI's price list names it:
  automatic, 30 minutes at 1.25 on gpt-5.6 and gpt-6 (a read at 0.1, 0.05 on gpt-6.1 and gpt-6.2), no write charge on
  gpt-5 to gpt-5.5 (a read at 0.1), 0.25 on gpt-4.1 and o3, 0.5 on gpt-4o. A model the list names no cached price for
  (o1, o3-mini, o4-mini, the -pro models, a newer one) and any other endpoint declare nothing, and are priced and held
  at the conservative rates.

## Source

`model/OpenAiClient.osy` is the client; `model/OpenAiClient.osy` is the request body as a typed class plus OpenAI's
response JSON, with `[ExternalName]` on each field so the class names stay Osy#'s and the wire stays OpenAI's.

## Tested

`kits/openai/tests` is a recipe box that reads recipes people paste in. Nothing is sent to OpenAI: `Http.Post.Stub`
stands in for it, so each test reads the exact request that would have gone out and decides what comes back. Five tests
cover: the address, bearer key and body of a plain question (and what is absent from it), with the answer read back and
the meter pricing the cached prefix apart from the fresh prompt; an endpoint that speaks the same wire, reached at its
own address with its own key and the legacy token limit; a typed value asked for through `response_format`; a tool call
read back, with `tool_choice` as sent for each choice; and a 429 answer surfacing as the provider's failure and landing
on the meter as a failed call.

```
osy test kits/openai/tests
```

## Examples

Taken from this package's own tests, which compile and run on every release.

```osy
using Osysharp.Llm;
using Osysharp.Http;
using Osysharp.Models.OpenAi;
using RecipeBox;

[Test(CacheKeys)]
void openai_gets_a_prompt_cache_key_and_the_stable_prefix_first() {
  Recording();
  await Llm.Complete(Cooking("You help somebody cook.", "How long?"), new LlmCall { Model = "Writer" });
  await Llm.Complete(Cooking("You help somebody cook.", "And the onions?"), new LlmCall { Model = "Writer" });
  await Llm.Complete(Cooking("You help somebody bake.", "How long?"), new LlmCall { Model = "Writer" });
  await Llm.Complete(LlmRequest.FromPrompt("How long do lentils take?"), new LlmCall { Model = "Writer" });
  await Llm.Complete(Cooking("You help somebody cook.", "How long?"), new LlmCall { Model = "Local" });
  var bodies = Bodies();

  var key = KeyIn(bodies[0]);
  Assert.Equal(32, key.Length);
  Assert.Equal(key, KeyIn(bodies[1]));
  Assert.True(KeyIn(bodies[2]) != key);
  Assert.Equal("", KeyIn(bodies[3]));
  Assert.Equal("", KeyIn(bodies[4]));
  // Stable first: the instructions, then the recipe, then the conversation, then the question.
  var body = bodies[0];
  Assert.True(body.IndexOf("You help somebody cook.") < body.IndexOf("The recipe: dal."));
  Assert.True(body.IndexOf("The recipe: dal.") < body.IndexOf("Red lentils?"));
  Assert.True(body.IndexOf("Yes, red.") < body.IndexOf("How long?"));
}
```

From [`tests/caching.test.osy`](tests/caching.test.osy).

```osy
using Osysharp.Llm;
using Osysharp.Http;
using RecipeBox;
using Osysharp.Models.OpenAi;

[Test(Keys)]
void a_question_goes_out_in_openais_shape_and_its_answer_and_usage_come_back() {
  Http.Post.Stub((url, body, headers) => {
    new Sent { Url = url, Body = body, Authorization = headers["authorization"] };
    return Says("Twenty minutes.", 3000, 1000, 500);
  });
  Assert.Equal("Twenty minutes.", Answer("How long do lentils take?"));

  var sent = Sent.Single();
  Assert.Equal("https://api.openai.com/v1/chat/completions", sent.Url);
  Assert.Equal("Bearer sk-test", sent.Authorization);
  Assert.Contains("\"model\":\"gpt-4o-mini\"", sent.Body);
  Assert.Contains("How long do lentils take?", sent.Body);
  // The current name for the limit, and nothing that was not asked for.
  Assert.Contains("\"max_completion_tokens\":", sent.Body);
  Assert.DoesNotContain("\"max_tokens\":", sent.Body);
  Assert.DoesNotContain("tool_choice", sent.Body);
  Assert.DoesNotContain("response_format", sent.Body);

  // OpenAI counts the cached prefix inside the prompt; the meter is told them apart:
  // 2000 fresh at $0.15 a million, 1000 cached at $0.075, 500 out at $0.60 — 300 + 75 + 300.
  var row = ModelCall.Single();
  Assert.Equal(2000, row.InputTokens);
  Assert.Equal(1000, row.CacheReadTokens);
  Assert.Equal(500, row.OutputTokens);
  Assert.Equal(675, row.CostMicros);
}
```

From [`tests/openai.test.osy`](tests/openai.test.osy).

```osy
using Osysharp.Llm;
using Osysharp.Http;
using RecipeBox;
using Osysharp.Models.OpenAi;

[Test(Searching)]
void the_orgs_domain_list_goes_out_as_allowed_domains_narrowed_never_widened() {
  Answering(Said("Twenty minutes.", ""));
  LlmServerTool.WebDomainsInForce.Stub(() => "recipes.example, kitchen.example");

  Assert.Equal("Twenty minutes.", Turn(LookUp("How long do red lentils take?", 2, [], []), "Searcher").Text());
  Assert.Equal("Twenty minutes.", Turn(LookUp("How long do red lentils take?", 2, ["shop.recipes.example"], []), "Searcher").Text());
  Assert.Equal("Twenty minutes.", Turn(LookUp("How long do red lentils take?", 2, [], ["kitchen.example"]), "Searcher").Text());
  Assert.Equal("PolicyRefused", RefusedAs(LookUp("How long do red lentils take?", 2, ["anywhere.example"], []), "Searcher"));

  var bodies = InOrder().Select(s => s.Body).ToList();
  Assert.Equal(3, bodies.Count);
  Assert.Contains("{\"type\":\"web_search\",\"filters\":{\"allowed_domains\":[\"recipes.example\",\"kitchen.example\"]}}", bodies[0]);
  Assert.Contains("{\"type\":\"web_search\",\"filters\":{\"allowed_domains\":[\"shop.recipes.example\"]}}", bodies[1]);
  Assert.Contains("{\"type\":\"web_search\",\"filters\":{\"allowed_domains\":[\"recipes.example\"]}}", bodies[2]);
  Assert.True(bodies.All(b => b.Contains("\"max_tool_calls\":2") && !b.Contains("blocked_domains") && !b.Contains("anywhere.example")));
}
```

From [`tests/websearch.test.osy`](tests/websearch.test.osy).

## Learn more

- [The Osysharp.Models.OpenAi reference](https://osysharp.com/reference/agent/kit-openai/)
- [Osysharp.Models.OpenAi in the package catalogue](https://osysharp.com/packages/#osysharp-models-openai)
- [The Osy# reference](https://osysharp.com/reference/) — the language, the runtime and every kit
- [`llms-full.txt`](https://osysharp.com/llms-full.txt) — the whole reference and specification as one Markdown file, for a coding agent

## Licence

MIT — see [`LICENSE`](LICENSE).
