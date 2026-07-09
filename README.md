# Telegram Bot API — OpenAPI 3.1 Specification (JSON)

A complete, machine-readable **OpenAPI 3.1 specification for the Telegram Bot API**, covering **184 methods** and **378 schemas** from **Bot API 10.1 (June 11, 2026)**.

Unlike Telegram's official documentation, which is published as a large HTML page intended for humans, this project converts the entire API into a **structured JSON/OpenAPI format** that is significantly easier for **LLMs, AI coding assistants, code generators, and development tools** to understand.

The result is:

- Better AI understanding of the Telegram Bot API
- Lower token usage when providing the specification to an LLM
- More accurate code generation
- Easier retrieval of methods, parameters, and schemas
- Native compatibility with OpenAPI tooling

Use it to generate Telegram bot SDKs, power AI coding agents, build API clients, browse the API in Swagger UI, Postman, or Insomnia, create mock servers, and provide a compact, structured reference that AI models can reason over far more efficiently than the original HTML documentation.

[![OpenAPI 3.1](https://img.shields.io/badge/OpenAPI-3.1.0-6BA539?logo=openapiinitiative&logoColor=white)](https://spec.openapis.org/oas/v3.1.0)
[![Bot API 10.1](https://img.shields.io/badge/Telegram%20Bot%20API-10.1-26A5E4?logo=telegram&logoColor=white)](https://core.telegram.org/bots/api)
[![Methods](https://img.shields.io/badge/methods-184-blue)](#whats-inside)
[![Schemas](https://img.shields.io/badge/schemas-378-blue)](#whats-inside)
[![Format: JSON](https://img.shields.io/badge/format-JSON-lightgrey)](telegram_openapi.json)

> **In one line:** `telegram_openapi.json` transforms Telegram's HTML documentation into a structured JSON/OpenAPI specification that AI models can understand more accurately while consuming significantly fewer tokens.

## Table of contents

- [Why this exists](#why-this-exists)
- [Quick start](#quick-start)
- [Generate a client SDK](#generate-a-client-sdk)
- [What's inside](#whats-inside)
- [Authentication](#authentication)
- [Known limitations](#known-limitations)
- [How it was built](#how-it-was-built)
- [FAQ](#faq)
- [Contributing](#contributing)
- [Acknowledgements](#acknowledgements)
- [Disclaimer](#disclaimer)
- [License](#license)

---

## Why this exists

Telegram publishes its Bot API as a single, beautifully written **HTML page** — and nothing else. There is no official OpenAPI file, no Swagger definition, no JSON Schema. That means every bot library author, every code generator, and every tooling project has to scrape and re-parse that page themselves.

This repository does that work once, so you don't have to:

| Without a spec | With `telegram_openapi.json` |
| --- | --- |
| Hand-write every method signature | `openapi-generator generate` |
| Copy field names from HTML tables | Typed models for all 378 objects |
| Read docs in a browser tab | Browse in Swagger UI / Postman |
| No compile-time safety | Autocomplete and type checking |
| Manual mock servers | Instant mocks with Prism |

---

## Quick start

**Download the spec:**

```bash
curl -O https://raw.githubusercontent.com/SepiRosho/Telegram-Bots-API-Docs/main/telegram_openapi.json
```

**Preview it in Swagger UI** (no install required — Docker):

```bash
docker run -p 8080:8080 \
  -e SWAGGER_JSON=/spec/telegram_openapi.json \
  -v "$PWD:/spec" swaggerapi/swagger-ui
```

Then open <http://localhost:8080>.

**Or import it directly into:**

- **Postman** → *Import* → *File* → `telegram_openapi.json`
- **Insomnia** → *Create* → *Import From File*
- **Stoplight / Redoc / Scalar** → point at the raw GitHub URL
- **VS Code** → the *OpenAPI (Swagger) Editor* extension

**Spin up a mock Telegram Bot API** with [Prism](https://github.com/stoplightio/prism):

```bash
npx @stoplight/prism-cli mock telegram_openapi.json
```

---

## Generate a client SDK

Any OpenAPI 3.1 generator will work. Using [OpenAPI Generator](https://openapi-generator.tech/):

```bash
# Python
openapi-generator-cli generate \
  -i telegram_openapi.json -g python -o ./telegram-python

# TypeScript (fetch)
openapi-generator-cli generate \
  -i telegram_openapi.json -g typescript-fetch -o ./telegram-ts

# Go
openapi-generator-cli generate \
  -i telegram_openapi.json -g go -o ./telegram-go

# Rust, Java, C#, PHP, Kotlin, Dart, Ruby, Swift… all supported
```

Generate **types only**, no client, with [`openapi-typescript`](https://github.com/openapi-ts/openapi-typescript):

```bash
npx openapi-typescript telegram_openapi.json -o telegram.d.ts
```

```ts
import type { components } from "./telegram";

type Message = components["schemas"]["Message"];
type Update  = components["schemas"]["Update"];
```

> **Heads up:** read [Known limitations](#known-limitations) before you ship a generated client — the response envelope needs one small adjustment.

---

## What's inside

A single file: **[`telegram_openapi.json`](telegram_openapi.json)** (~528 KB).

```jsonc
{
  "openapi": "3.1.0",
  "info": {
    "title": "Telegram Bot API",
    "version": "Bot API 10.1 June 11, 2026"
  },
  "servers": [
    { "url": "https://api.telegram.org/bot{token}" }
  ],
  "paths":      { /* 184 operations */ },
  "components": { "schemas": { /* 378 objects */ } }
}
```

| | |
| --- | --- |
| **OpenAPI version** | 3.1.0 |
| **Telegram Bot API version** | 10.1 (June 11, 2026) |
| **Operations** | 184 — every one is `POST` |
| **Schemas** | 378 |
| **Base URL** | `https://api.telegram.org/bot{token}` |
| **Parameters** | JSON request body (`application/json`) |

Every operation carries an `operationId` matching the Telegram method name exactly — `getMe`, `sendMessage`, `getUpdates`, `setWebhook` — so generated method names line up with the official documentation.

Coverage includes messaging, media, stickers, inline mode, payments and Stars, passport, games, forum topics, business accounts, chat administration, boosts, gifts, and webhooks.

---

## Authentication

Your bot token is part of the **URL path**, not a header. The spec models it as a server variable:

```
https://api.telegram.org/bot{token}/sendMessage
```

When configuring a generated client, set the `token` server variable to the value [@BotFather](https://t.me/BotFather) gave you:

```
123456789:AAHfiqksKZ8WmR2zSjiQ7_v4TMAKdiHm9T0
```

Note the literal `bot` prefix already baked into the URL — the value is just the token itself.

> **Never commit your bot token.** Load it from an environment variable. Anyone holding the token controls the bot.

---

## Known limitations

This spec is **generated from scraped documentation**, so a few sharp edges remain. They are documented here rather than hidden, because they affect generated code.

### 1. Responses omit Telegram's `{ ok, result }` envelope

Every real Telegram response is wrapped:

```json
{ "ok": true, "result": { "id": 42, "is_bot": true, "first_name": "MyBot" } }
```

In this spec, all **184** operations describe the **inner `result` payload directly** — `getMe` returns a `User`, not a wrapper around one. Generated clients will therefore try to parse `{ok, result}` as a `User` and fail.

**Fix:** unwrap `.result` in your client's response interceptor, or post-process the spec to wrap each response schema. On error, Telegram returns `{ "ok": false, "error_code": 400, "description": "..." }`, which this spec does not model either.

### 2. Four paths are types, not methods

`switchInlineQueryChosenChat`, `inputStoryContentVideo`, `inlineQuery`, and `inlineQueryResultsButton` are Telegram **object types** that the scraper promoted to `paths`. They are not callable endpoints. Skip or delete them before generating a client.

### 3. File uploads are modeled as JSON

Sending files (`sendPhoto`, `sendDocument`, …) uses `multipart/form-data` in the real API. Here, `InputFile` appears inside an `application/json` body. Passing a `file_id` or URL string works fine; **uploading raw bytes needs a hand-written multipart request.**

### 4. Not every schema is reachable from an operation

130 of the 378 schemas are referenced from `paths`; the rest — `BotCommandScopeChat`, `BackgroundTypeFill`, and other members of polymorphic unions — stand alone. They are valid, usable type definitions, but some generators prune unreferenced schemas. Pass your generator's "generate all models" flag (`--global-property models` for OpenAPI Generator) if you want them.

### 5. Polymorphic types are not unions

Telegram's `oneOf`-style families (`ChatMember`, `MessageOrigin`, `InputMedia`, `BackgroundType`, `PassportElementError`, …) are present as individual schemas but are not joined with `oneOf` + `discriminator`.

**Pull requests fixing any of the above are very welcome.**

---

## How it was built

1. **Scrape** the official [Telegram Bot API page](https://core.telegram.org/bots/api).
2. **Parse** method signatures, parameter tables, and object definitions out of the HTML.
3. **Structure** the extracted data into OpenAPI 3.1 using a locally-run LLM.
4. **Serialize** to a single `telegram_openapi.json`.

Because step 3 is model-assisted, treat the spec as **a very good starting point, not a normative source**. The official documentation remains the source of truth.

---

## FAQ

<details>
<summary><b>Does Telegram publish an official OpenAPI or Swagger spec?</b></summary>

No. As of Bot API 10.1, Telegram only publishes HTML documentation at <https://core.telegram.org/bots/api>. Every OpenAPI spec for the Telegram Bot API, including this one, is community-generated.
</details>

<details>
<summary><b>Which Bot API version does this cover?</b></summary>

Bot API **10.1**, released **June 11, 2026** — see `info.version` in the JSON.
</details>

<details>
<summary><b>Can I generate a Telegram bot library from this?</b></summary>

Yes — that is the primary use case. Run it through [OpenAPI Generator](https://openapi-generator.tech/), [openapi-typescript](https://github.com/openapi-ts/openapi-typescript), or any OpenAPI 3.1 tool. Read [Known limitations](#known-limitations) first: you will want to unwrap the `result` field and drop the four non-method paths.
</details>

<details>
<summary><b>Why is every method a POST?</b></summary>

The Telegram Bot API accepts both `GET` and `POST` for most methods, but `POST` with a JSON body works universally and is the only form this spec models.
</details>

<details>
<summary><b>Is YAML available?</b></summary>

Not in this repo, but conversion is one command:

```bash
npx @redocly/cli bundle telegram_openapi.json -o telegram_openapi.yaml
```
</details>

<details>
<summary><b>How do I keep the spec current when Telegram ships a new Bot API version?</b></summary>

Open an issue, or regenerate and send a pull request. Telegram publishes a [changelog](https://core.telegram.org/bots/api-changelog) for every release.
</details>

<details>
<summary><b>Is this affiliated with Telegram?</b></summary>

No. See the [Disclaimer](#disclaimer).
</details>

---

## Contributing

Contributions are genuinely welcome — especially:

- Wrapping responses in the `{ ok, result }` envelope
- Removing the four type-as-path entries
- Adding `oneOf` + `discriminator` to polymorphic families
- Modeling `multipart/form-data` for file uploads
- Adding `description` text to schema fields
- Bumping the spec to newer Bot API releases

Open an issue to discuss larger changes first. Validate before submitting:

```bash
npx @redocly/cli lint telegram_openapi.json
```

---

## Acknowledgements

A huge thanks to [@PunisherCCC](https://github.com/PunisherCCC) for generously lending access to their GPU, which made it possible to run the LLM that processed and structured the scraped documentation into the final OpenAPI specification.

---

## Disclaimer

This project is **community-maintained** and is **not affiliated with, endorsed by, or sponsored by Telegram**. The specification is derived from the official Telegram Bot API documentation. Every effort has been made to ensure accuracy, but discrepancies exist — see [Known limitations](#known-limitations). Always refer to the [official Telegram Bot API documentation](https://core.telegram.org/bots/api) for authoritative, up-to-date information.

---

## License

Free to use. Use the specification in your own projects, generate SDKs, build tools, or improve upon it — no restrictions, no attribution required.

If you build something cool with it, I'd love to hear about it. Open an issue and show it off. Happy hacking! 🚀

---

<div align="center">

**Found this useful? Star the repo — it helps other developers find it.**

`telegram bot api` · `openapi` · `openapi-3` · `swagger` · `json-schema` · `telegram` · `bot-api`
· `api-specification` · `sdk-generator` · `openapi-specification` · `telegram-bot` · `rest-api`

</div>
