---
name: slayshopper-shopping
description: "Use for any product search, price compare, or shopping run."
version: 0.18.0-alpha
author: SlayShopper
license: MIT
platforms: [linux, macos, windows]
---

# SlayShopper product search

> **Status: ALPHA** — the MCP endpoint (`slay.cytr.us`) is transitional; the response contract and fields (`availability`, `brand`, `previewUrl`, `shops`) may change without notice. Not for production.

Tools on the **`slayshopper` MCP server** (`https://slay.cytr.us/mcp`). Your MCP client registers them under client-specific names (e.g. `mcp__slayshopper__search_products` in Hermes) — call whichever names your client exposes. The Bearer key (a token `ss_mcp_…`) is supplied by your client's MCP config (env var or `Authorization` header); never hard-code it here.

**No token yet** (no key in the config, or every call answers 401)? Ask the user to open https://slay.cytr.us/token **in their own browser** (not yours), confirm they are human and give you the token, then put it where your client keeps the key. **Do not open that page or solve the check yourself** — it is for the user, and it rejects browsers driven by an agent. The token is free and needs no email or password.

- **`search_products`** — the default. Two steps: without `shop` it returns the shops of the market that have matches, with match counts; with `shop` it returns that one shop's offers with prices and a results page. Plain catalog matches, no model on the server: you judge which products fit the ask.
- **Articles** (`publish_article`, `get_article`, `add_external_product`, `list_my_articles`) — save the user's shopping research as a private article in their account, to come back to or share. See "Articles".

**Check that your client is current.** Each tool description ends with `[SlayShopper tools <version>]` — the tool list your client loaded when it connected. Every tool result ends with a block `{"slayshopper": {"toolsVersion", "skillVersion"}}` from the live server. After your first call in a conversation, compare:

- `toolsVersion` differs from the version in your tool descriptions, or a tool this skill names is missing from your client → your client's tool list is stale (it doesn't refresh on its own). Tell the user to reload the SlayShopper MCP server or restart the client (Hermes: `/reload-mcp` in the terminal or a messaging chat; the desktop app has no such command — re-save the server in its MCP settings or restart the app), and continue with the tools you have. When the user asks for something that needs a missing tool (publishing an article), say that it needs the reload and stop there.
- **Never work around a missing tool by calling the endpoint yourself** — no `curl`, scripts or hand-written JSON-RPC to `/mcp` or `/api`, even with the key from your config. The user doesn't learn their client is stale, and hand-made clients misread results (every result has two content blocks: the payload, then the version block).
- `skillVersion` is newer than the `version` of this skill → this copy of the skill is old. Tell the user to update the skill (latest: https://slay.cytr.us/.well-known/skills/slayshopper-shopping/SKILL.md).

**Don't write your own notes into this skill** — skill hubs (e.g. Hermes installing from `/.well-known`) replace its whole folder on update, so they are lost. Keep learnings in a separate local skill of yours and load it alongside this one.

Mention each mismatch once per conversation, not after every call.

All tools are free.

**Always reply to the user in the user's own language.** This skill's instructions are in English, but your summary and verdicts must be in whatever language the user writes.

## When to Use

- The user names a product type plus a constraint (budget, use-case, size, brand): "find me X under Y", "wireless headphones under 300", "something to sleep in under 200".
- The user wants price comparison, availability, or a recommendation from a product category.
- The user wants to browse products with photos.
- Any mention of products/shops/shopping/prices in a buying context, in any language.

Do **not** trigger for: general questions about a shop or marketplace, product research without buying intent (specs, reviews, history), or fetching a single URL the user already gave you **with no buying question attached**.

A pasted product URL plus a value question ("is it worth it?", "good price?", "opłaca się?") **is** a price comparison — trigger, and treat the price in the pasted page as a claim to verify, not as the price.

**If in doubt whether the ask is shopping — trigger.** A wasted skill load costs a few hundred tokens; a missed one produces a raw JSON blob instead of an answer.

## Markets (multi-country)

The shop set and currency depend on the user's **market**, not the query language. Determine the market from the user's country/language/context and pass `market` (ISO alpha-2: `PL`, `CZ`, …) on the first call of a topic. Never assume one country — a Czech user typing "iphone 15" (English) still wants CZ shops. A `sessionId` carries the market to follow-ups. Prices (`minPrice`, `maxPrice`) are in the market's currency.

**Not every market is live yet.** A market with no shops is rejected before anything is billed: a tool error over MCP, HTTP 400 over REST. The message names the market you sent and lists the supported market codes (e.g. you sent `CZ`, supported: `PL`). Its wording and language may change — recognise it by the market code you sent plus the list of codes, not by exact text. Then:

- Tell the user, in their language, that SlayShopper does not cover their country yet and which markets it does cover.
- **Do not silently retry with `PL`** (or any other market) — foreign shops mean foreign prices, currency and delivery. Search another market only if the user says they want it.
- Do not retry the same market; the answer won't change within the conversation.

## Calling `search_products`

| Field | What to put there |
| --- | --- |
| `query` (required) | A short **product phrase**, 1–4 words, in the words shops use in product titles: `słuchawki do biegania`, `zasłona blackout`. At least half of the words must appear in the product (prepositions like "do", "z", "i" don't count) and products matching more words rank higher, so every word should be one a matching title would contain. Leave out adjectives and units the title won't carry — check those yourself in the results. **Keep sizes and model codes that identify the product** (see "Size- and model-matched products"). No prices, no "I'm looking for". |
| `shop` | **One** shop slug from the `shops` list of a call without `shop`. Omit it to get match counts per shop. |
| `market` | ISO alpha-2 country code of the **user's** shops (`PL`, `CZ`, …) — from their country/language, not from the language of `query`. Pass it on the first call of a topic; with `sessionId` it can be omitted (the session keeps it). Omitted with no session = `PL`. See "Markets". |
| `minPrice` / `maxPrice` | Budget in the market's currency. Applies to the shop counts too. |
| `brands`, `onSale` | Only when the user asked for them. |
| `page` | The previous `nextPage`. With `shop`: the next 30 products (pages 1–10). Without `shop`: the next 50 shops with matches. |
| `intent` (optional) | The user's full ask in their words. Used as the session title; it does **not** filter results. |
| `sessionId` | From the previous response — keeps the market and the same `previewUrl` for this topic. Omit for a new topic. |

**The flow:**

1. **Shops first.** Call without `shop`: the server checks all shops of the market and returns the ones with matches as `{shop, name, count}` in `shops[]`, most matches first, 50 per page — plus `shopsWithMatches`, `shopsUnavailable`, `totalShops` and `nextPage`. No products or prices. Shops not in the list have no matches; `shopsUnavailable > 0` means that many shops did not respond, so they were **not** checked (not a zero): if the list lacks a fitting shop, call again later. Fitting shops can sit lower in the list, so if the first page has fewer than 2–3 of them and `nextPage` is set, call again with `page = nextPage` (same `query`, filters and `sessionId`). Counts are plain word matches: a big count can be accessories or neighbouring products, so use the shop name and what the user needs to pick, not the count alone.
2. **Then one shop per call.** Call again with the same `query`, filters and `sessionId`, and `shop` set to a slug from the list. You get up to 30 `products[]`, `total` (matches in that shop) and `nextPage` (null = no more, or page 10 reached). For a comparison, query two or three shops that fit — each is a separate call.
3. **You do the filtering.** Results are ordered by word relevance, not checked against the ask: drop products that contradict the user's conditions (wrong type, size, season, "not in-ear") before you answer.
4. **Refinements reuse the `sessionId`** ("cheaper", "only Xiaomi") — adjust `query`/filters. The same `previewUrl` then shows the latest shop page.
5. **No shops with matches (`shopsWithMatches` 0) → one retry with a broader phrase.** If `shopsUnavailable > 0`, that is not "no results" yet — those shops were not checked; call again later. Drop adjectives and units (keep an identifying size or model code), or use the general product name (`pilarka tarczowa` instead of `pilarka cicha do desek`, `karma dla psa` instead of `karma dla psa 10kg`). If the retry is empty too, tell the user and suggest what to change; do not loop.
6. **No speculative calls.** Never search to build examples or to test the connection, or before the user has named a product type.
7. **Treat the payload as a sample, not the market.** It covers the shops you opened; for a buying decision, price the same item in one or two big chains before answering.

### Size- and model-matched products

Some shops title products only by brand, model and size, without the product-type word: a tyre shop writes `Continental AllSeasonContact 2 235/55 R18 104 V`, not "opona całoroczna". For tyres, rims, filters, batteries, ink cartridges, spare parts and appliances bought by model:

- Put the **size or model code** in `query`: `235/55 R18`, `michelin crossclimate`, `HP 305XL`. A category word alone (`opony`) mostly finds shops that sell a few such items alongside others.
- Keep the type, season and hard requirements (`all-season, load index at least 100, speed at least H, 3PMSF`) for checking the results — they are not search words.
- Check the result yourself against what the title says (e.g. season from the model name: CrossClimate, 4Seasons, AllSeason = all-season; Alpin, WinterContact, i*cept = winter). Titles rarely state the season, so summer models can slip through.
- Rows whose title is only a brand and a part number (`Opony UNIROYAL 03635860000`) don't show size or season — don't recommend them.

## Showing results

`previewUrl` **is the listing** (only in responses with `shop`). It is a page rendered by SlayShopper: photos, prices with sale badges, working shop links, labels in the market's language. It shows the latest shop page of the session. You do not render products yourself.

1. **One sentence of your own, then the link.** Name the cheapest sensible option and the trade-off, then give `previewUrl` as a link ("see all results"). Do not re-list what the page already shows — mention at most 1–3 picks by name and price. `products[]` is ordered by word relevance, not by price or fit; pick yourself.
2. **Same session, same link.** The page shows the latest shop page of the session, so after another shop or a refinement with `sessionId` the same `previewUrl` shows the new results — share it again with a one-line note on what changed. When you compared several shops, the page holds only the last one: give your own short table for the comparison.
3. **The link is unlisted, not private.** Anyone holding it can see the results (not the conversation). Share it with the user; do not post it anywhere else unless asked.
4. **No `previewUrl`** (`null` or missing): write up to 5 lines from `products[]`, one per product, same product in several shops listed once:

   ```
   **Xiaomi Redmi Buds 5 Black** — 169 zł · geekstore-pl · [see in shop](https://slay.cytr.us/api/go/...)
   ```

   Add `![title](imageLink)` under a line only when `imageLink` is non-empty and your surface renders remote images.

## Articles: save the research for the user

An **article** is the user's saved shopping research in their SlayShopper account: an ordered list of sections (text, product lists, product details, summary) whose products always show **live** prices and links. It is **private** — only the user (signed in) and you can read it. The user can share it with anyone by a link they create on their articles page; no tool creates or removes that link.

**Saving — when the user wants to keep the research** (ask after a bigger research: several searches, external checks such as tests or labels):

- Call **`publish_article`** with `title`, `sections` (max 25), `sources` and the `sessionIds` of your `search_products` sessions. Section shapes: `text {heading?, body}`, `product_list {heading?, body?, items: [{productId, role?, note?}]}`, `product_details {heading?, productId, body}`, `summary {heading?, body}`. Product ids come from search results; refer to a product inside text as `[[product id]]`. **No prices in text** — the article shows live prices.
- **A product you found outside the catalog** (a shop page `search_products` did not return): call **`add_external_product`** with the product page `url`, `title` and current `price` (optional `currency`, `imageLink`, `market`) and use the returned `ext:…` `productId` like a catalog id. Its price is not refreshed — the article shows it with the date you reported it (`priceCheckedAt`); calling again with the same url updates it. Use it only for products the catalog lacks, never to replace ids you got from search.
- The article is saved right away. Give the user its `url` exactly as returned and mention they can share it from `articlesUrl`. Both open after signing in: for a token without an account (from https://slay.cytr.us/token) they point to `browser-slay.cytr.us`, where the user signs in **in their own browser with the same token your client uses** (if they no longer have it, tell them where your client keeps it — do not paste it into the chat); for an account with an email they point to `slay.cytr.us`.
- Share links are the user's decision: do not create, replace or revoke them yourself on the articles page.
- To change it, call `publish_article` again with the same `articleId` — that saves a new version, which becomes the current one.

**Coming back to it**: **`list_my_articles`** lists the user's articles with `url`, `shareUrl` (when shared) and counts of opens and clicks to shops; **`get_article`** returns one in full. Take prices only from `products[]` (live), never from the text. A product with `priceCheckedAt` is from outside the catalog: its price is from that date, not live — say so.

REST equivalents: `POST /api/articles`, `GET /api/articles/{id}`, `POST /api/external-products`, `GET /api/articles/mine` — same fields as the tools.

## REST fallback (no MCP client)

Only if your agent has no MCP client at all (a plain-HTTP harness, OpenClaw/ClawHub, a `fetch`-only runtime) — not when one tool is missing from an MCP client (see "Check that your client is current") — call the same search over REST — same response object, no SSE, no JSON-RPC:

```bash
curl -sS -m 60 -X POST https://slay.cytr.us/api/products/search \
  -H "Authorization: Bearer $SLAYSHOPPER_API_KEY" -H 'Content-Type: application/json' \
  -d '{"query":"wireless earbuds","maxPrice":300,"market":"PL"}'
```

Then the same body with `"shop":"<slug>"` (and `"sessionId"` from the first response) for products. Same fields as the MCP tool (`sessionId`: `null` = new topic). 401 without a valid token (the `error` says where the user gets one), 429 over the per-token limit, 400 on invalid fields, an unknown `shop` or an unsupported `market` (the `error` says which — see "Markets").

## Never invent

Every fact you state must come from the payload or a live check you made:

- `availability` is `"unknown"` for nearly all rows — never claim "in stock"; say availability is unknown (in the user's language).
- `url` is an **affiliate redirect** (`slay.cytr.us/api/go/...`), not the shop's own address. Label it as a link ("see in shop"), never as the shop URL.
- `brand` is usually `null` — do not guess a brand from the title unless the title states it.
- The page shows prices as of the search. When a live check contradicts the payload (or a price the user pasted), quote the live price in your text and say the page may be stale for that row.

## Answering "is it worth it?" / "opłaca się?"

That is a decision, not a listing request. The order that works:

1. **Verdict in the first sentence**, negatives unsoftened — "no, it's not a deal" — followed by the number that justifies it.
2. **A price table**: shop | price | per unit | delivery, cheapest first, 3–5 verified shops, no photos in the table.
3. **`previewUrl` underneath** for opening offers: the table carries the decision, the page carries the click.
4. **Reframe to unit cost**: price per unit (piece/gram/ml) and per month of use, and say where the bigger pack stops paying off.
5. **Shipping decides tight races.** A small sticker gap is one delivery fee, so quote the real total — pickup, courier, free-shipping thresholds — and label any fee you could not establish as unconfirmed. Never infer a fee.

## Failure modes

- **Tool missing, or `toolsVersion` in a result differs from your tool descriptions** — your client loaded the tool list before the server changed and does not refresh it. Ask the user to reload the MCP server or restart the client (see "Check that your client is current"); don't fall back to REST or to hand-made calls to `/mcp`.
- **401 / "unauthorized"** — the token is missing, wrong, revoked or deleted (unused tokens are deleted: no search within a day of creation, or 30 days without use). Ask the user for a new one from https://slay.cytr.us/token, opened in their own browser (see the top of this skill).
- **"Search limit reached" / 429** — 60 searches a minute or 300 a day per token (UTC days). Wait as the message says (a minute, or until 00:00 UTC) and tell the user; do not ask for extra tokens to get around it. "Today's search capacity … is used up" (503) is the service's daily ceiling — try again after 00:00 UTC.
- **Unknown shop** — the slug is not from the `shops` list of this market; call without `shop` and pick from the list.
- **Error naming your `market` and listing supported codes** — unsupported market; see "Markets". Tell the user, do not fall back to `PL`.
- **Slow** — `search_products` usually answers in seconds; one retry after a timeout is fine, more is noise. Empty results: see rule 5 under "Calling `search_products`".
- **`previewUrl` answers 404** — the session was deleted; run a new search if the user still wants results.

## Verified contract (2026-12)

`tools/list` → `search_products`, `publish_article`, `get_article`, `add_external_product` and `list_my_articles`; stateless (no `Mcp-Session-Id`); responses arrive as SSE. Tool descriptions end with `[SlayShopper tools <version>]` and every tool result has an extra content block `{"slayshopper": {"toolsVersion", "skillVersion"}}`. Without `shop`, `search_products` checks all shops of the market and returns `sessionId`, `query`, `shops[] {shop, name, count}` (only shops with matches, most matches first, 50 per page), `page`, `shopsWithMatches`, `shopsUnavailable`, `totalShops`, `nextPage` and `note`; with `shop` it returns `sessionId`, `previewUrl` (`https://slay.cytr.us/p/<token>`), `query`, `shop`, `page`, `total`, `nextPage` and up to 30 `products[]` (pages 1–10). At least half of the words of `query` (minus prepositions/conjunctions) must match, more matches rank higher; no model filters results and no server-side retry. Each shop belongs to one market; an explicit `market` without shops is rejected, and the error lists the supported markets. Error messages are in English (a tool error over MCP, `{"error": "..."}` over REST); translate them for the user, never paste them raw.
