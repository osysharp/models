# Osysharp.Models.Anthropic — the Anthropic Messages API as a model client

The class that talks to Anthropic, **written in Osy#**. Name it on the models it serves and every `Llm.Complete`,
`Llm.Stream`, `Llm.Extract<T>` and `Llm.Decide<T>` call to those models goes through it. Osysharp.Llm names no provider
anywhere.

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
  use Osysharp.Models.Anthropic@1 { egress "api.anthropic.com"; }
}
```

```osy
// config.osy
using Osysharp.Llm;
using Osysharp.Models.Anthropic;

app.Secrets = [ new Secret("Anthropic") ];

app.Llm = new LlmSetup {
  Models = [
    new LlmModel { Name = "Fast", Client = new AnthropicClient { ApiKey = Secret.Anthropic }, Model = "claude-haiku-5-5",
                   Price = new LlmPrice { Input = 0.10m, Output = 0.50m } },
    new LlmModel { Name = "Strong", Client = new AnthropicClient { ApiKey = Secret.Anthropic }, Model = "claude-opus-5-5",
                   Price = new LlmPrice { Input = 4, Output = 20 } },
  ],
  Default = "Fast",
};
```

Then `osy secret set Anthropic`, and call it: `await Llm.Complete("Summarise this: " + note)`. Which model serves which call is
a separate decision — see [`Osysharp.LlmRouter`](../llm-router) and [`Osysharp.Llm`](../llm).

## Settings

| | |
|---|---|
| `ApiKey` | your Anthropic key. Declared here so the app names its own secret; this package never learns which. |
| `BaseUrl` | the API root. Anthropic's own unless you are pointed at a proxy that speaks the same wire. |
| `MaxTokens` | what to ask for when the request does not say. Anthropic REQUIRES a number, so there is always one. |
| `NativeStructuredOutput` | `true` (the default): Anthropic holds the model to the schema itself. `false`: the schema goes into the system prompt and the model is asked to follow it — for a schema Anthropic's own check refuses (a `maxLength`, a `minimum`, a class that contains itself). |
| `MostContinuations` | how many times a turn Anthropic paused (`pause_turn`, a long run of its own tools) is continued before the answer stands as it is. 10. |

A request's web search and web fetch (`LlmRequest.ServerTools`) go out as Anthropic's own tools, and its effort
(`LlmRequest.Effort`) as `output_config.effort` with adaptive thinking. Anthropic's own blocks — a search, what it
found, the model's thinking with its signature — come back whole and go back as they came; see
[`Osysharp.Llm`](../llm) and `osy docs agent-llm-calls#web-tools`.

## What it does, and what it deliberately does not

- **Prompt caching.** A breakpoint goes on the last tool when the request asks for it (`CacheTools`), on a system segment
  that asks for one (`LlmSystemSegment.CacheBreakpoint`), and on the last cacheable block of a message marked
  `LlmMessage.CacheBreakpoint` (text, image, document, tool call or tool result; never a thinking block or one of the
  provider's own). The end of each cacheable stability tier of the system prompt carries one too, in a slot the request
  leaves, when what it covers — the tools first, then the system prompt up to there — is at least the model's own
  minimum: 512 tokens on the newest models, up to 4096 on some older ones (Anthropic's prompt-caching table). Anthropic
  accepts a breakpoint below the minimum and caches nothing there. Each lasts five minutes, Anthropic's default
  (`{"type":"ephemeral"}`), or an hour (`LlmCacheLifetime.OneHour`, sent as `"ttl":"1h"`); the Llm kit refuses a request
  whose hour-long breakpoints do not all come before its five-minute ones. Usage reports the hour's writes apart
  (`cache_creation.ephemeral_1h_input_tokens`), and the meter prices them at `LlmPrice.CacheWriteHour`. All are hints on
  the request — a provider without prompt caching ignores them correctly — and this one honours them. Anthropic takes at
  most four breakpoints a request; the Llm kit refuses more, and the agents kit keeps its work inside that.
- **Structured output.** When the request carries a schema (`LlmRequest.OutputSchemaJson`, which `Llm.Extract<T>` and
  `Llm.Decide<T>` set), it goes out as `output_config.format` of type `json_schema`. The answer comes back as one text
  block whose text is the JSON.
- **Tool choice.** `LlmRequest.ToolChoice` is sent as `tool_choice`: `Any` is `{"type":"any"}`, `None` is
  `{"type":"none"}`, `Named` is `{"type":"tool","name":…}`; `Auto` sends nothing, which is Anthropic's default. The
  newest Anthropic models refuse a forced call (`Any`, `Named`) with a 400; that reaches the caller as the provider's
  failure (`ExternalServiceException`), so ask those models with `Auto` and say in the prompt which tool to use.
- **It does not choose a model.** `request.Model` arrives already decided by the app's router. A provider that
  second-guessed the decision would make every routing policy advisory.
- **It does not police spend.** The budget reservation, the meter row and the cost all come from the token counts
  reported here, so it reports what Anthropic reported, never an estimate.
- **Sampling parameters are dropped for models that removed them** (`temperature`, `top_p`). The list of models that
  still accept them is an ALLOWLIST, not a denylist, and the direction is the point: the set is closed and shrinking,
  while new models keep arriving without them. A denylist is wrong the day a model ships, and wrong in the worst
  direction — every call 400s.

## Source

`model/AnthropicClient.osy` is the client; `model/AnthropicWire.osy` is the request body as a typed class plus
Anthropic's response JSON, with `[ExternalName]` on each field so the class names stay Osy#'s and the wire stays
Anthropic's.

## Tested

`kits/anthropic/tests` is a ferry line's desk that answers travellers. Nothing is sent to Anthropic: `Http.Post.Stub`
stands in for it, so each test reads the exact request that would have gone out and decides what comes back. Five tests
cover: the address, key header and body of a plain question (and what is absent from it), with the answer read back and
the meter's tokens and cost; a typed value asked for through `output_config.format`, and through the system prompt with
`NativeStructuredOutput = false`; a tool call read back, with `tool_choice` as sent for `Auto`, `Any`, `None` and
`Named`; and a 529 answer surfacing as the provider's failure and landing on the meter as a failed call.
`tests/caching.test.osy` covers where the cache breakpoints go and how long they last: a short system prompt after a
long tool list, a segment's own breakpoint, `"ttl":"1h"` on the tools, a segment and a message, lifetimes in the wrong
order refused before anything is sent, and an hour's write priced and reserved at its rate.

```
osy test kits/anthropic/tests
```

## Examples

Taken from this package's own tests, which compile and run on every release.

```osy
using Osysharp.Llm;
using Osysharp.Http;
using FerryDesk;

[Test(Desk)]
void a_question_goes_out_in_anthropics_shape_and_its_answer_and_usage_come_back() {
  Http.Post.Stub((url, body, headers) => {
    new Sent { Url = url, Body = body, Key = headers["x-api-key"] };
    return Says("The 14:10 from Visby.", 2000, 400);
  });
  Assert.Equal("The 14:10 from Visby.", Answer("When is the next ferry from Visby?"));

  var sent = Sent.Single();
  Assert.Equal("https://api.anthropic.com/v1/messages", sent.Url);
  Assert.Equal("sk-ant-test", sent.Key);
  // The provider's own id for the model, the question as a user turn, and a max_tokens — which Anthropic requires.
  Assert.Contains("\"model\":\"claude-haiku-5-5\"", sent.Body);
  Assert.Contains("\"role\":\"user\"", sent.Body);
  Assert.Contains("When is the next ferry from Visby?", sent.Body);
  Assert.Contains("\"max_tokens\":", sent.Body);
  // Nothing that was not asked for: no tool choice, no output format, no sampling on a model that removed it.
  Assert.DoesNotContain("tool_choice", sent.Body);
  Assert.DoesNotContain("output_config", sent.Body);
  Assert.DoesNotContain("temperature", sent.Body);

  // Anthropic's own counts are what the meter prices: 2000 at $0.10 a million and 400 at $0.50.
  var row = ModelCall.Single();
  Assert.Equal(2000, row.InputTokens);
  Assert.Equal(400, row.OutputTokens);
  Assert.Equal(400, row.CostMicros);
}
```

From [`tests/anthropic.test.osy`](tests/anthropic.test.osy).

```osy
using Osysharp.Llm;
using Osysharp.Http;
using FerryDesk;

[Test(CachingDesk)]
void a_short_system_prompt_after_a_long_tool_list_carries_its_breakpoint() {
  Http.Post.Stub((url, body, headers) => {
    new Sent { Body = body, Seq = Sent.Count() };
    return SaysAfterWriting("The 14:10.", 0, 0);
  });
  var standing = Standing(400);
  await Llm.Complete(DeskRequest(standing, true), new LlmCall());
  await Llm.Complete(DeskRequest(standing, false), new LlmCall());
  var bodies = Bodies();

  Assert.Contains("{\"type\":\"text\",\"text\":" + JsonSerializer.Serialize(standing) + ",\"cache_control\":{\"type\":\"ephemeral\"}}", bodies[0]);
  Assert.DoesNotContain("cache_control", bodies[1]);
}
```

From [`tests/caching.test.osy`](tests/caching.test.osy).

```osy
using Osysharp.Llm;
using Osysharp.Http;
using FerryDesk;

[Test(Desk)]
void a_typed_value_is_asked_for_as_anthropics_own_output_format_and_read_from_the_text_block() {
  Http.Post.Stub((url, body, headers) => {
    new Sent { Body = body, Seq = Sent.Count() };
    return Says("{\"From\":\"Visby\",\"To\":\"Nynäshamn\",\"Passengers\":2,\"WithCar\":true}", 900, 60);
  });
  var crossing = ReadCrossing("Two of us and the car, Visby to Nynäshamn on Friday.", "Desk");
  Assert.Equal("Visby", crossing.From);
  Assert.Equal("Nynäshamn", crossing.To);
  Assert.Equal(2, crossing.Passengers);
  Assert.True(crossing.WithCar);

  var body = Sent.Single().Body;
  Assert.Contains("\"output_config\":{\"format\":{\"type\":\"json_schema\",\"schema\":{", body);
  Assert.Contains("\"Passengers\"", body);
  Assert.Contains("Whether they bring a car.", body);
}
```

From [`tests/anthropic.test.osy`](tests/anthropic.test.osy).

## Learn more

- [The Osysharp.Models.Anthropic reference](https://osysharp.com/reference/agent/kit-anthropic/)
- [Osysharp.Models.Anthropic in the package catalogue](https://osysharp.com/packages/#osysharp-models-anthropic)
- [The Osy# reference](https://osysharp.com/reference/) — the language, the runtime and every kit
- [`llms-full.txt`](https://osysharp.com/llms-full.txt) — the whole reference and specification as one Markdown file, for a coding agent

## Licence

MIT — see [`LICENSE`](LICENSE).
