# Nexingent — Shyaam's Execution Prompt for Antigravity
**Event:** Nexora 2026 Hackathon | **Build Window:** 12:30 PM – 3:00 PM (Post-11:30 AM Approval)  
**Role:** Transport, Webhook Idempotency, WhatsApp Cloud API, & AI Layer 1 (Multimodal Ingestion)

---

## Context & Architectural Constraints
You are building the ingestion and messaging layer of **Nexingent**, a seller-only WhatsApp inventory management assistant running locally on Windows (`localhost:5000`) exposed via `ngrok`.
* **No client/buyer portal and no supplier module.** Purely seller-side stock operations and analytics.
* **Tech Stack:** Python 3, Flask, `google-genai` (`gemini-2.5-flash`), Pydantic, `requests`, `python-dotenv`, SQLAlchemy (SQLite `nexingent.db`).
* **Strict Separation:** AI Layer 1 **never** performs arithmetic or writes to the database. It strictly translates unstructured WhatsApp inputs (English/Tanglish text, `.ogg` voice notes, `.jpg` supplier bill photos) into a validated JSON contract consumed by Arpit's deterministic ledger engine (`ledger_engine.py`) and read-only trend engine (`trend_ai.py`).

---

## Step 0: Pre-Build Environment Check (11:30 AM – 12:30 PM)
Before executing code generation, verify these items exist in the workspace root:
1. `.env` containing:
   - `GEMINI_API_KEY=<your_key>`
   - `WHATSAPP_TOKEN=<fresh_24hr_meta_token>`
   - `PHONE_NUMBER_ID=1408593162346450`
   - `VERIFY_TOKEN=nexora2026`
2. `ngrok http 5000` running in a dedicated terminal with its HTTPS URL registered in Meta App Dashboard -> WhatsApp -> Configuration (`<ngrok_url>/webhook`) and subscribed to the `messages` field.

---

## Step 1: Lock the Shared JSON Contract (`schemas.py`)
Create `schemas.py` using Pydantic v2 so both Shyaam's AI parser and Arpit's database engine share an exact data structure:

- `ItemEntry`:
  - `raw_name: str` (exact item phrase extracted from user input, e.g., `"ponni arisi"`)
  - `qty: float` (numeric quantity)
  - `unit: str` (normalized unit, e.g., `"bag"`, `"kg"`, `"box"`, `"unit"`)
  - `unit_price: float | None = None`
- `ParsedPayload`:
  - `intent: Literal["SALE", "RESTOCK", "QUERY_STOCK", "QUERY_TRENDS", "CONFIRM_PENDING"]`
  - `party_name: str | None = None`
  - `requires_confirmation: bool = False`
  - `items: list[ItemEntry] = []`
  - `raw_query: str = ""` (preserves original question for `QUERY_TRENDS`)

**Verification:** Import `ParsedPayload` in Python and verify `.model_json_schema()` runs cleanly without errors.

---

## Step 2: Build WhatsApp Cloud API Client (`whatsapp_client.py`)
Implement three clean functions using `requests` against `https://graph.facebook.com/v26.0`:

1. `download_media(media_id: str) -> tuple[bytes, str]`:
   - `GET /{media_id}` with `Authorization: Bearer {WHATSAPP_TOKEN}` to retrieve the temporary download `url` and `mime_type`.
   - Immediately `GET` the binary content from that `url` using the same Bearer header and return `(file_bytes, mime_type)`.
2. `send_text_message(to_phone: str, body: str) -> dict`:
   - `POST /{PHONE_NUMBER_ID}/messages` with payload `{"messaging_product": "whatsapp", "to": to_phone, "type": "text", "text": {"body": body}}`.
3. `send_confirm_buttons(to_phone: str, summary_text: str) -> dict`:
   - `POST /{PHONE_NUMBER_ID}/messages` sending an interactive button message with `summary_text` and two reply buttons:
     - ID: `CONFIRM_YES`, Title: `✅ Confirm`
     - ID: `CONFIRM_NO`, Title: `❌ Cancel`

**Verification:** Run a 1-line test call sending `"Nexingent online"` to your whitelisted personal WhatsApp number.

---

## Step 3: Build AI Layer 1 — Multimodal Ingestion (`ai_ingestion.py`)
Implement `analyze_message(input_type: str, text_body: str = "", media_bytes: bytes | None = None, mime_type: str = "") -> ParsedPayload` using the `google-genai` SDK (`client = genai.Client()`):

1. **System Instruction:**
   > "You are an Indian retail inventory parser for a Chennai shopkeeper. Extract the seller's intent and line items from English, Tamil, or Tanglish text, voice notes, or supplier bill photos. Map outgoing/sold/sent items to SALE, incoming/bought/restocked items to RESTOCK, stock level checks to QUERY_STOCK, and sales velocity/analytics/forecast questions to QUERY_TRENDS. Never compute stock balances."
2. **Multimodal Input Assembly:**
   - If `input_type == "text"`: pass `[text_body]` into `contents`.
   - If `input_type in ["audio", "image"]`: wrap `media_bytes` via `types.Part.from_bytes(data=media_bytes, mime_type=mime_type)` and pass it into `contents`.
3. **Structured Output Enforcement:**
   - Call `client.models.generate_content(model="gemini-2.5-flash", contents=contents, config=types.GenerateContentConfig(system_instruction=SYSTEM_PROMPT, response_mime_type="application/json", response_schema=ParsedPayload, temperature=0.1))`.
   - Validate via `payload = ParsedPayload.model_validate_json(response.text)`.
4. **Human-in-the-Loop Safety Override:**
   - Explicitly set `if input_type == "image": payload.requires_confirmation = True` in Python so scanned supplier bills always pause for seller confirmation before mutating inventory.

**Verification:** Test `analyze_message("text", "Murugan stores ku 5 bag ponni arisi anuppu")` and confirm it outputs `intent="SALE"`, `party_name="Murugan Stores"`, `qty=5.0`.

---

## Step 4: Build Flask Webhook, Idempotency Guard & Router (`app.py`)
Create `app.py` running on port `5000` with the following routes and guards:

1. **`GET /webhook` (Meta Verification):**
   - Check `request.args.get("hub.mode") == "subscribe"` and `request.args.get("hub.verify_token") == VERIFY_TOKEN`; return `request.args.get("hub.challenge"), 200` (or `403` on mismatch).
2. **`POST /webhook` (Inbound Events):**
   - Ignore payloads containing `"statuses"` (delivery/read receipts) and return `"OK", 200`.
   - Extract `message = value["messages"][0]`, `wamid = message["id"]`, `sender = message["from"]`, and `msg_type = message["type"]`.
   - **Idempotency Check:** Query `Processed_Messages` (via Arpit's DB session) for `wamid`. If found, immediately return `"DUPLICATE", 200`. Otherwise insert `wamid` and commit before processing.
   - **Route Input:**
     - If `msg_type == "interactive"`: check button ID (`CONFIRM_YES` -> `ParsedPayload(intent="CONFIRM_PENDING")`; `CONFIRM_NO` -> clear pending confirmation and reply `"❌ Cancelled."`).
     - If `msg_type == "text"`: call `analyze_message("text", text_body=message["text"]["body"])`.
     - If `msg_type in ["audio", "image"]`: download bytes via `download_media(message[msg_type]["id"])` and call `analyze_message(msg_type, media_bytes=..., mime_type=...)`.
   - **Dispatch to Arpit's Engines:**
     - `SALE`, `RESTOCK`, `CONFIRM_PENDING`, `QUERY_STOCK` -> call `reply_text, needs_buttons = ledger_engine.handle_payload(sender, payload)`.
     - `QUERY_TRENDS` -> call `reply_text = trend_ai.generate_trend_report(payload.raw_query)`; set `needs_buttons = False`.
   - **Reply:** Call `send_confirm_buttons(sender, reply_text)` if `needs_buttons` is `True`, else `send_text_message(sender, reply_text)`. Return `"OK", 200`.

---

## Step 5: Build Local Fallback Web Simulator (`GET/POST /simulator`)
In case auditorium Wi-Fi or cellular data drops during the 3:00 PM stage demo, add a lightweight `/simulator` route in `app.py` (clean WhatsApp-styled HTML chat UI) that accepts text or file uploads and calls the exact same `analyze_message()` -> `ledger_engine` / `trend_ai` pipeline locally without needing Meta webhooks.

---

## Step 6: Integration & Demo Freeze Checklist (1:45 PM – 2:45 PM)
1. Wire Arpit's `models.py`, `ledger_engine.py`, `trend_ai.py`, and run `python seed_db.py` to populate 10 SKUs + 14 days of historical ledger entries.
2. Execute 4 live end-to-end tests from WhatsApp:
   - Tanglish `SALE` message -> verifies stock deduction + velocity low-stock alert.
   - Voice note `SALE` -> verifies audio transcription + deduction.
   - Handwritten supplier bill `image` -> verifies **✅ Confirm / ❌ Cancel** buttons -> tap **✅ Confirm** -> verifies stock increase.
   - `"Give me a trend check"` -> verifies AI Layer 2 read-only velocity & dead-stock insights.
3. Back up `nexingent.db` as `seed_snapshot.db` at **2:40 PM** so stock can be reset cleanly before presenting to judges.
