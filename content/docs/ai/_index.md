---
title: AI text generation
type: docs
prev: docs/payments/
next: docs/localization/
weight: 135
sidebar:
  open: true
---

Use `lemmego/ai` to call a text model through one provider-neutral client. The
framework includes OpenAI, Anthropic, Google, and DeepSeek adapters. Supported
operations vary by provider; the shared API covers single completions,
streaming, structured answers, and bounded tool calls.

## Install and register a provider

Add the package and create a provider during application startup. The API key
is required; the base URL defaults to OpenAI and can point to a compatible
service that implements Chat Completions.

```sh
go get lemmego.org/ai
```

```go
import (
    "context"
    "encoding/json"
    "errors"
    "lemmego.org/ai"
    "lemmego.org/ai/openai"
    "lemmego.org/app"
    "lemmego.org/config"
    aiprovider "lemmego.org/ai/provider"
)

func AIProvider() app.Provider {
    text, err := openai.New(openai.Config{
        APIKey:  config.MustEnv("AI_API_KEY", ""),
        BaseURL: config.MustEnv("AI_BASE_URL", ""),
    })
    if err != nil {
        return app.ProviderFunc(func(*app.ProviderContext) error { return err })
    }
    return &aiprovider.Provider{
        Default:   "openai",
        Providers: map[string]ai.Provider{"openai": text},
    }
}
```

Register that provider with the rest of your application providers. The
`ai/openai` adapter requires HTTPS except for localhost, and rejects endpoint
URLs with credentials, query parameters, or fragments.

For DeepSeek, use the dedicated adapter to configure thinking mode and
reasoning effort:

```go
import "lemmego.org/ai/deepseek"

text, err := deepseek.New(deepseek.Config{
    APIKey:          config.MustEnv("DEEPSEEK_API_KEY", ""),
    Thinking:        deepseek.ThinkingDisabled,
    ReasoningEffort: deepseek.ReasoningEffortHigh,
})
if err != nil {
    return err
}

providers := map[string]ai.Provider{"deepseek": text}
```

Register it with `aiprovider.Provider`, then choose `Provider: "deepseek"` and
a DeepSeek model ID such as `deepseek-v4-flash` on each request. DeepSeek JSON
mode does not enforce arbitrary JSON Schemas, so validate decoded output in
your application.

## Generate a response

Choose a model on each request. The client has no default model because model
choice and cost belong to the feature making the request.

```go
client, err := aiprovider.Require(c.App())
if err != nil {
    return err
}

response, err := client.Generate(c.Request().Context(), ai.Request{
    Model:        "gpt-4o-mini",
    Instructions: "Summarise the feedback in one sentence.",
    Messages:     []ai.Message{{Role: ai.RoleUser, Content: body}},
})
if err != nil {
    return err
}
answer := response.Content
```

Use `Generate` when your code will handle any returned tool calls itself. Use
`Run` to let the client execute the tools attached to the request, or `Stream`
to receive text deltas as they arrive. A stream callback runs on the request's
goroutine; return an error from it to stop the run.

## Give the model a bounded tool

The schema tells the model the argument shape. The validation function remains
the authority, and runs before your callback executes. Treat every argument as
untrusted input and scope database lookups to the authenticated user and
tenant.

```go
type lookupFeedback struct {
    Slug string `json:"slug"`
}

tool, err := ai.NewTool(
    "find_feedback",
    "Look up one feedback post by slug.",
    json.RawMessage(`{"type":"object","properties":{"slug":{"type":"string"}},"required":["slug"],"additionalProperties":false}`),
    func(input lookupFeedback) error {
        if input.Slug == "" {
            return errors.New("slug is required")
        }
        return nil
    },
    func(ctx context.Context, input lookupFeedback) (string, error) {
        return findFeedback(ctx, input.Slug)
    },
)
if err != nil {
    return err
}

response, err := client.Run(ctx, ai.Request{
    Model:    "gpt-4o-mini",
    Messages: []ai.Message{{Role: ai.RoleUser, Content: question}},
    Tools:    []ai.Tool{tool},
}, 4)
```

Arguments are decoded strictly: unknown fields and trailing JSON values are
rejected. A tool's error ends the run with that error. Return a normal result
when a lookup finds no record; absence is useful information for the model,
not an execution failure.

`Run` and `Stream` stop at the requested maximum rounds. Zero uses the default
of 10, and the client caps the limit at 25 unless configured with a lower
ceiling. This bounds provider calls and prevents a request from starting an
unlimited paid loop.

## Ask for structured JSON

Set `Request.Output` with a JSON Schema and decode the response to a Go type.
The OpenAI adapter sends strict JSON Schema mode, which requires every
property in `required` and `additionalProperties: false`.

```go
response, err := client.Generate(ctx, ai.Request{
    Model:    "gpt-4o-mini",
    Messages: messages,
    Output: &ai.OutputSchema{
        Name:   "rewrite",
        Schema: json.RawMessage(`{"type":"object","properties":{"title":{"type":"string"},"body":{"type":"string"}},"required":["title","body"],"additionalProperties":false}`),
    },
})
if err != nil {
    return err
}
result, err := ai.DecodeOutput[rewrite](response)
```

## Limits

- Embeddings, image generation, and audio are not included. Text, streaming,
  tool-calling, and structured-output support varies by adapter.
- The client does not retry failed provider calls. Retry in the calling
  feature only when it knows the request is safe to repeat.
- `MaxTokens` caps generated output; the package does not count input tokens
  before sending a request.

## Next steps

- [Broadcast](/docs/broadcast/) — deliver streamed updates over a private
  channel.
- [Multi-tenancy](/docs/tenancy/) — scope tools and model data to a tenant.
- [Observability](/docs/observe/) — inspect what a request did.
