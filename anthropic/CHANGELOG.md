# Osysharp.Models.Anthropic — changes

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
