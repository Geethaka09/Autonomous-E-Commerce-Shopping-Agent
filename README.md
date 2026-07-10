# 🍛 Recipe → Kapruka Shopping List (Telegram Bot)

An n8n workflow that turns a **YouTube cooking video link** sent over Telegram
into a ready-to-buy **shopping list** with live product links and prices from
[Kapruka](https://www.kapruka.com). Built for Sri Lankan home-cooking recipes —
it understands romanized Sinhala/Tamil ingredient words.

Send a YouTube link to your Telegram bot → get back a tidy list of ingredients,
each linked to a matching Kapruka product with its price and an estimated total.

---

## ✨ What it does

1. You send a YouTube recipe URL to the Telegram bot.
2. The video's audio (MP3) is extracted.
3. The audio is transcribed **and translated to English** with Groq Whisper.
4. An LLM extracts only the real food ingredients (handling noisy,
   machine-translated, or romanized native words like *lunu*, *miris*, *kaha*,
   *karapincha*, *pol*, *kukul mas*).
5. Each ingredient is searched on Kapruka via its MCP server.
6. Results are assembled into a formatted Telegram message with product links,
   prices, an estimated total, and a "not found" section.

---

## 🧰 Technologies used

| Layer | Technology | Purpose |
|-------|------------|---------|
| Automation platform | **n8n** | Orchestrates the whole flow |
| Messaging | **Telegram Bot API** | Input (YouTube link) and output (shopping list) |
| Audio extraction | **RapidAPI – youtube-mp36** | Converts a YouTube video to an MP3 download link |
| Speech-to-text | **Groq API – Whisper (`whisper-large-v3`)** | Transcribes + translates the audio to English |
| Ingredient extraction | **Groq API – LLM (`llama-3.1-8b-instant`)** | Pulls a clean JSON list of ingredients |
| Product search | **Kapruka MCP server** (`https://mcp.kapruka.com/mcp`) | Finds matching grocery products & prices |
| Glue logic | **n8n Code nodes (JavaScript)** | Parsing, de-duplication, message formatting |

---

## 🔗 Node-by-node flow

```text
Telegram Trigger
   |
   v
Edit Fields              -> capture the message text as `url`
   |
   v
Get MP3 Link             -> RapidAPI youtube-mp36: extract video id -> MP3 link
   |
   v
Is Link Ready? (IF)
   |
   +-- TRUE --> Download Audio (MP3 file)
   |               |
   |               v
   |            Groq Whisper (HTTP)   -> audio -> English transcript
   |               |
   |               v
   |            Groq LLM (HTTP)       -> transcript -> JSON ingredient array
   |               |
   |               v
   |            Split Ingredients     -> one item per unique ingredient
   |               |
   |               v
   |            Search Kapruka (MCP)  -> search each ingredient
   |               |
   |               v
   |            Attach Ingredient     -> keep ingredient + raw results
   |               |
   |               v
   |            Aggregate             -> collect all results into one item
   |               |
   |               v
   |            Build Message (Code)  -> format the shopping-list text
   |               |
   |               v
   |            Send Message          -> reply to the user on Telegram
   |
   +-- FALSE -> Wait For Conversion (5s) -> loop back to Get MP3 Link
```

The **IF -> Wait -> loop** handles the fact that the MP3 conversion isn't
instant: if the link isn't ready yet, it waits 5 seconds and retries.

## 🔑 Credentials you need

Create these in **n8n → Credentials** before running:

| Credential type | Used by | Where to get it |
|-----------------|---------|-----------------|
| **Telegram API** | Telegram Trigger, Send Message | Create a bot via [@BotFather](https://t.me/BotFather) and copy the token |
| **Header Auth** (`X-RapidAPI-Key`) | Get MP3 Link | Subscribe to [youtube-mp36 on RapidAPI](https://rapidapi.com) and copy your RapidAPI key |
| **Groq API** | Whisper + LLM requests | Get a key at [console.groq.com](https://console.groq.com) |

> The Kapruka MCP server is used with `authentication: none`, so no credential
> is required for it.

---

## 🛠️ How to recreate it

### Option A — Import the JSON (fastest)
1. In n8n, open the workflows list → **Import from File** (or **⋯ menu →
   Import**).
2. Select the exported `My workflow.json`.
3. Open each node that shows a credential warning and select/create the matching
   credential (Telegram, RapidAPI Header Auth, Groq).
4. Activate the workflow.

### Option B — Build it from scratch
1. **Telegram Trigger** — set `updates` to `message`, attach your Telegram
   credential.
2. **Set node ("Edit Fields")** — add a field `url` =
   `{{ $json.message.text }}`.
3. **HTTP Request ("Get MP3 Link")** —
   - `GET https://youtube-mp36.p.rapidapi.com/dl`
   - Generic Header Auth credential (`X-RapidAPI-Key`)
   - Header: `X-RapidAPI-Host: youtube-mp36.p.rapidapi.com`
   - Query `id` = the extracted YouTube video id (from `watch?v=` or a short
     `youtu.be/` URL)
   - Enable **Retry on Fail**.
4. **IF node ("Is Link Ready")** — condition: `{{ $json.link }}` **is not
   empty**.
   - **False** → **Wait** node (5 seconds) → wire back into **Get MP3 Link**.
5. **HTTP Request ("Download Audio")** — `GET {{ $json.link }}`, response
   format **File**.
6. **HTTP Request ("Groq Whisper")** —
   - `POST https://api.groq.com/openai/v1/audio/translations`
   - Groq predefined credential
   - Body: `multipart-form-data` with binary `file` (field `data`),
     `model=whisper-large-v3`, `temperature=0`, and a `prompt` describing a Sri
     Lankan recipe.
7. **HTTP Request ("Groq LLM")** —
   - `POST https://api.groq.com/openai/v1/chat/completions`
   - JSON body using `llama-3.1-8b-instant`, `temperature=0`, and a prompt that
     asks for **only** a strict JSON array of English ingredient names (with the
     romanized-word glossary).
8. **Code ("Split Ingredients")** — parse the JSON array, de-duplicate, and
   emit one item per ingredient (`{ ingredient }`).
9. **MCP Client ("Search Kapruka")** —
   - Transport: **HTTP Streamable**, endpoint `https://mcp.kapruka.com/mcp`,
     auth **none**
   - Tool: `kapruka_search_products`
   - JSON input: `{{ JSON.stringify({ params: { q: $json.ingredient } }) }}`
   - Set **On Error → Continue** so one miss doesn't stop the batch.
10. **Set ("Attach Ingredient")** — keep `ingredient` and stringified
    `results`.
11. **Aggregate** — aggregate all item data into a single item.
12. **Code ("Build Message")** — parse each result, match product name / price /
    URL, add emoji icons, compute an estimated total, and build the HTML message
    text (Found / Not found sections).
13. **Telegram ("Send Message")** —
    - `chatId` = `{{ $('Telegram Trigger').item.json.message.chat.id }}`
    - `text` = `{{ $json.messageText }}`
    - `parse_mode: HTML`, disable link previews.

---

## ▶️ Usage

1. Activate the workflow in n8n.
2. Open your Telegram bot and send a YouTube cooking-video link, e.g.
   `https://www.youtube.com/watch?v=XXXXXXXXXXX`.
3. Wait a few seconds — the bot replies with your Kapruka shopping list.

---

## ⚠️ Notes & limitations

- **RapidAPI conversion** can take a few seconds; the retry loop handles this,
  but very long videos may need a longer wait.
- **Transcription quality** depends on the video's audio; noisy audio may miss
  or misread ingredients.
- **Kapruka matches** are best-effort — items not on Kapruka appear under
  "Not found", and the estimated total only counts matched products.
- Regional/API availability of RapidAPI, Groq, and the Kapruka MCP server may
  change over time.

---

*Built with [n8n](https://n8n.io).*
