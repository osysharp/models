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
  use Osysharp.Models.Anthropic@2 { egress "api.anthropic.com"; }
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
(`LlmRequest.Effort`) as `output_config.effort` with adaptive thinking. Each model says which efforts it takes
(`LlmModel.Efforts()`) and whether it thinks (`LlmModel.Thinks()`), from Anthropic's table by the model's family, so a
dated or cloud-platform id answers as its family: every current model takes all five; Opus 4.6 and Sonnet 4.6 have no
`XHigh`; Opus 4.5 goes up to `High` and is sent no thinking; Sonnet 4.5, Haiku 4.5 and older take none. An effort a model
does not take goes out as the highest below it that it does, or not at all. Each model also says which of Anthropic's web
tools it runs (`LlmModel.ServerTools()`), from Anthropic's supported-model lists by family: both on every Claude 5
model, Opus 4.5 to 4.8, Sonnet 4.5 and 4.6 and Haiku 4.5; none on older models or an Amazon Bedrock id; web search alone
on a Google Cloud id (`…@date`). A request offering a tool a model does not run is never sent to it. Anthropic's own
blocks — a search, what it found, the model's thinking with its signature — come back whole and go back as they came,
also on a later request that no longer offers the tool; a search Anthropic left waiting keeps its tool offered. See
[`Osysharp.Llm`](../llm) and `osy docs agent-llm-calls#web-tools`.

## What it does, and what it deliberately does not

- **Prompt caching, placed from the levels.** Every piece of a request says how long it is reused
  (`LlmCacheStability`: `Shared`, `Session`, `Turn`), and this kit places Anthropic's `cache_control` marks from that:
  an hour (`"ttl":"1h"`) at the end of the `Shared` content and at the end of the `Session` content, an hour where the
  system meets a conversation that goes on at the same level, and five minutes (`{"type":"ephemeral"}`) on the last
  block when tools are offered and the model may call one — the round, so a tool loop reads its earlier rounds from the
  cache. At most four marks, every hour before the five minutes, never on a thinking block or another block Anthropic
  made: a mark goes on the last block that can take one. `LlmModel.Caching()` says it: explicit marks, five minutes at
  1.25 and an hour at 2 times input, a read at 0.1 (0.05 on Opus 5.5 and Sonnet 5.5, 0.025 on Fable 5.1, 5.2 and Mythos
  5.1, 5.2), and the shortest prefix that caches by the model's family — 512 tokens on the newest models, up to 4096 on
  some older ones (Anthropic's prompt-caching table, so `claude-opus-4-20250514` and a cloud platform's
  `…claude-haiku-4-5-20251001-v1:0` get their own). A mark over less is accepted and caches nothing. Usage reports the
  hour's writes apart (`cache_creation.ephemeral_1h_input_tokens`), and the meter prices them at
  `LlmPrice.CacheWriteHour`; usage that does not break the writes down is priced as an hour's when the request sent a
  mark lasting an hour, so a call is never settled below what Anthropic may bill. A one-off system prompt is `Shared`
  too and pays the hour's write once: say `Turn` on it when nothing will ask it again.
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

`model/AnthropicClient.osy` is the client; `model/AnthropicClient.osy` is the request body as a typed class plus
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
order refused before anything is sent, a tier's end that would break the order left off, the minimum of a dated and a
cloud platform's model id, and an hour's write priced and reserved at its rate. `tests/cache-prices.test.osy` covers
writes reported without how long they last (whole and streamed) and a write with no price of its own.

```
osy test kits/anthropic/tests
```

## Examples

Taken from this package's own tests, which compile and run on every release.

```osy
using Osysharp.Llm;
using Osysharp.Http;
using Osysharp.Models.Anthropic;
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

[Test(PricedDesk)]
void writes_reported_without_how_long_they_last_are_settled_at_the_hours_rate_when_an_hour_was_sent() {
  // Dollars a million: input 1, output 5, read 0.10, a five-minute write 1.25, an hour's 2.
  ModelPrice.Set("Desk", 1m, 5m, 0.1m, 1.25m, null, 0, 0, 2m);
  UnitOfWork.Commit();
  Http.Post.Stub((url, body, headers) => WroteWithoutSayingHowLong(3000));

  var hour = await Llm.Complete(Marked(true), new LlmCall());
  Assert.Equal(3000, hour.Response.CacheCreationHourTokens);
  var hourRow = ModelCall.Single(c => c.Call == hour.Call);
  Assert.Equal(3000, hourRow.CacheWriteHourTokens);
  Assert.Equal(6150, hourRow.CostMicros);                     // 100 × 1 + 10 × 5 + 3000 × 2

  var five = await Llm.Complete(Marked(false), new LlmCall());
  var fiveRow = ModelCall.Single(c => c.Call == five.Call);
  Assert.Equal(0, fiveRow.CacheWriteHourTokens);
  Assert.Equal(3900, fiveRow.CostMicros);                     // 100 × 1 + 10 × 5 + 3000 × 1.25

  Http.StreamEvents.Stub((url, body, headers) => StreamedWithoutSayingHowLong(3000));
  var streamed = StreamedTurn(Marked(true));
  Assert.Equal(3000, streamed.CacheCreationHourTokens);
}
```

From [`tests/cache-prices.test.osy`](tests/cache-prices.test.osy).

```osy
using Osysharp.Llm;
using Osysharp.Http;
using Osysharp.Models.Anthropic;
using FerryDesk;

[Test(CachingDesk)]
void the_designer_conversation_gets_four_marks_with_their_lifetimes() {
  Recording();
  await Llm.Complete(DesignerTurn(), new LlmCall());
  var body = Bodies()[0];

  Assert.Contains(Text("You design ferry timetables.") + Hour(), body);
  Assert.Contains(Text("The product: the Gotland line.") + "}", body);
  Assert.Contains(Text("The design: two sailings a day.") + Hour(), body);
  Assert.Contains(Text("At 23:00?") + "}", body);
  Assert.Contains(Text("Added the 23:00.") + Hour(), body);
  Assert.Contains(Text("And on Sundays?") + FiveMinutes(), body);
  Assert.Equal(4, Marks(body));
  Assert.Equal(3, HourMarks(body));
  Assert.True(body.IndexOf("\"ttl\":\"1h\"", body.IndexOf("And on Sundays?")) < 0);
}
```

From [`tests/caching.test.osy`](tests/caching.test.osy).

## Learn more

- [The Osysharp.Models.Anthropic reference](https://osysharp.com/reference/agent/kit-anthropic/)
- [Osysharp.Models.Anthropic in the package catalogue](https://osysharp.com/packages/#osysharp-models-anthropic)
- [The Osy# reference](https://osysharp.com/reference/) — the language, the runtime and every kit
- [`llms-full.txt`](https://osysharp.com/llms-full.txt) — the whole reference and specification as one Markdown file, for a coding agent

## Licence

MIT — see [`LICENSE`](LICENSE).
