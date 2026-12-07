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

- **No effort, no web tools.** A model of this kit takes no effort (`LlmModel.Efforts()` is empty) and runs none of
  OpenAI's own web tools (`LlmModel.ServerTools()` is empty). A request's `Effort` is not sent, and the meter row keeps
  what the call asked (`ModelCall.Effort`); a request offering web search or web fetch is refused before anything is
  held, sent or metered.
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
  await Llm.Complete(RequestOf("How long do lentils take?"), new LlmCall { Model = "Writer" });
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
using Osysharp.Models.OpenAi;
using RecipeBox;

[Test(CacheKeys)]
void caching_by_model_from_the_price_list() {
  var openai = "https://api.openai.com";
  var sol = CachingOf("gpt-5.6-sol", openai);
  Assert.Equal(LlmCacheKind.Automatic, sol.Kind);
  Assert.Equal(1, sol.Lifetimes.Count);
  Assert.Equal(30, sol.Lifetimes[0].Minutes);
  Assert.Equal(1.25m, sol.Lifetimes[0].WriteFactor);
  Assert.Equal(1024, sol.MinimumTokens);
  Assert.Equal(0.1m, sol.ReadFactor);
  Assert.Equal(0.05m, CachingOf("gpt-6.1-terra", openai).ReadFactor);
  Assert.Equal(0.05m, CachingOf("gpt-6.2-astra", openai).ReadFactor);
  Assert.Equal(0.1m, CachingOf("gpt-6-astra", openai).ReadFactor);
  Assert.Equal(1.25m, CachingOf("gpt-6-luna", openai).Lifetimes[0].WriteFactor);
  var five = CachingOf("gpt-5-mini", openai);
  Assert.Equal(1m, five.Lifetimes[0].WriteFactor);
  Assert.Equal(0.1m, five.ReadFactor);
  Assert.Equal(1m, CachingOf("gpt-5.5", openai).Lifetimes[0].WriteFactor);
  Assert.Equal(0.25m, CachingOf("gpt-4.1-mini", openai).ReadFactor);
  Assert.Equal(0.5m, CachingOf("gpt-4o-2024-08-06", openai).ReadFactor);
  Assert.Equal(0.25m, CachingOf("o3", openai).ReadFactor);
  foreach (var unnamed in ["o3-mini", "o1", "o1-mini", "o4-mini", "o3-pro", "gpt-5.5-pro", "gpt-6", "gpt-7-sol"]) {
    Assert.Equal(LlmCacheKind.None, CachingOf(unnamed, openai).Kind);
  }
  Assert.Equal(LlmCacheKind.None, CachingOf("gpt-5.6-terra", "https://models.annex.example").Kind);
}
```

From [`tests/caching.test.osy`](tests/caching.test.osy).

## Learn more

- [The Osysharp.Models.OpenAi reference](https://osysharp.com/reference/agent/kit-openai/)
- [Osysharp.Models.OpenAi in the package catalogue](https://osysharp.com/packages/#osysharp-models-openai)
- [The Osy# reference](https://osysharp.com/reference/) — the language, the runtime and every kit
- [`llms-full.txt`](https://osysharp.com/llms-full.txt) — the whole reference and specification as one Markdown file, for a coding agent

## Licence

MIT — see [`LICENSE`](LICENSE).
