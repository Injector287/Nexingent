# Nexingent — Arpit's Execution Prompt for Antigravity
**Event:** Nexora 2026 Hackathon | **Build Window:** 12:30 PM – 3:00 PM (Post-11:30 AM Approval)  
**Role:** SQLite Schema, Deterministic Ledger Engine, Fuzzy SKU Matching, AI Layer 2 (Read-Only Trend Engine), & Seed Data

---

## Context & Architectural Constraints
You are building the deterministic ledger and read-only analytics core of **Nexingent**, a seller-only WhatsApp inventory management assistant running locally (`nexingent.db`).
* **No client/buyer portal and no supplier module.** Focus strictly on the shop owner's internal inventory, stock movements, and sales velocity insights.
* **Tech Stack:** Python 3, SQLAlchemy (SQLite `nexingent.db`), `difflib`, `google-genai` (`gemini-2.5-flash`), Pydantic (`schemas.py` shared with Shyaam).
* **Strict Separation:**
  - **Write Path (`ledger_engine.py`):** 100% deterministic Python + SQL math. Zero LLM arithmetic on stock balances.
  - **Read Path (`trend_ai.py`):** Strictly `SELECT`-only SQL aggregations passed into Gemini 2.5 Flash to synthesize natural-language business insights without hallucinating numbers.

---

## Step 0: Pre-Build Alignment (11:30 AM – 12:30 PM)
1. Confirm Shyaam's `schemas.py` is in the project root (`ParsedPayload` and `ItemEntry`).
2. Prepare your 3 physical/digital stage demo props before 12:30 PM:
   - A neat, realistic **handwritten supplier bill photo** on paper (e.g., *"Restock: 15 bags Ponni Rice, 10 boxes Sunflower Oil, 20 kg Sugar"*).
   - A 4-second **Tanglish voice note script** (e.g., *"Murugan stores ku 4 bag ponni arisi anuppu"*).
   - A sample trend question: *"Give me a trend check"* or *"Which items are running out fast?"*

---

## Step 1: Build the 4-Table SQLite Schema (`models.py`)
Create `models.py` using SQLAlchemy with `sqlite:///nexingent.db` and an `init_db()` helper:

1. **`Inventory` (`inventory` table):**
   - `id`: Integer, Primary Key
   - `sku_code`: String, Unique (e.g., `"SKU-001"`)
   - `name`: String, Unique (e.g., `"Ponni Boiled Rice (25kg)"`)
   - `aliases`: String (comma-separated Tanglish/local keywords, e.g., `"ponni, arisi, rice, ponni rice"`)
   - `unit`: String (e.g., `"bag"`, `"box"`, `"kg"`, `"packet"`)
   - `current_stock`: Float, default `0.0`
   - `reorder_threshold`: Float, default `5.0`
   - `unit_price`: Float, default `0.0`
2. **`Orders` (`orders` table — immutable stock movement ledger):**
   - `id`: Integer, Primary Key
   - `product_id`: Integer, ForeignKey(`inventory.id`)
   - `type`: String (`"SALE"` or `"RESTOCK"`)
   - `qty`: Float
   - `party_name`: String, Nullable (e.g., `"Murugan Stores"` or `"Bill OCR Restock"`)
   - `timestamp`: DateTime, default `datetime.utcnow`
3. **`PendingConfirmation` (`pending_confirmations` table — human-in-the-loop buffer):**
   - `sender_phone`: String, Primary Key
   - `payload_json`: Text (serialized `ParsedPayload` from scanned supplier bill photos)
   - `created_at`: DateTime, default `datetime.utcnow`
4. **`ProcessedMessage` (`processed_messages` table — idempotency guard for Shyaam's webhook):**
   - `wamid`: String, Primary Key
   - `created_at`: DateTime, default `datetime.utcnow`

**Verification:** Run `python -c "import models; models.init_db()"` and confirm `nexingent.db` is created with all 4 tables.

---

## Step 2: Build Deterministic Ledger & Fuzzy SKU Engine (`ledger_engine.py`)
Implement `handle_payload(sender_phone: str, payload: ParsedPayload) -> tuple[str, bool]` returning `(whatsapp_reply_text, needs_confirm_buttons)`:

1. **Fuzzy SKU Resolver (`resolve_sku(raw_name: str) -> Inventory | None`):**
   - Normalize `raw_name.lower().strip()`.
   - First check substring matches against `Inventory.name` and split `Inventory.aliases` (so `"arisi"` or `"ponni"` matches `"Ponni Boiled Rice (25kg)"` immediately).
   - Fallback to `difflib.get_close_matches` (`cutoff=0.6`) across all product names and aliases.
2. **Human-in-the-Loop Confirmation Flow (`requires_confirmation == True`):**
   - When a supplier bill photo arrives (`intent == "RESTOCK"` and `requires_confirmation == True`), save `payload.model_dump_json()` into `PendingConfirmation` (upserting by `sender_phone`).
   - Do **not** update `Inventory` yet. Format a readable preview of all matched items and quantities and return `(preview_text, True)` so Shyaam's client sends **✅ Confirm / ❌ Cancel** buttons.
3. **Commit Pending Confirmation (`intent == "CONFIRM_PENDING"`):**
   - Fetch the saved row from `PendingConfirmation` for `sender_phone`. If none exists, return `("No pending bill to confirm.", False)`.
   - Parse the JSON back into `ParsedPayload`, set `requires_confirmation = False`, delete the `PendingConfirmation` row, and execute the `RESTOCK` logic below.
4. **Deterministic `SALE` & `RESTOCK` Execution:**
   - For each item in `payload.items`:
     - Resolve SKU via `resolve_sku(item.raw_name)`. If unmatched, note it clearly in the reply.
     - **If `SALE`:** Check `if product.current_stock < item.qty`: block the deduction for that item and append an insufficient-stock warning (`"Only {current_stock} {unit} available"`). Otherwise deduct `product.current_stock -= item.qty` and insert an `Orders` row (`type="SALE"`).
     - **If `RESTOCK`:** Add `product.current_stock += item.qty` and insert an `Orders` row (`type="RESTOCK"`).
   - **Velocity-Aware Low-Stock Check:** After any `SALE`, if `product.current_stock <= product.reorder_threshold`, call `trend_ai.get_item_velocity(product.id)` to append a smart warning:
     > `⚠️ Low Stock: {product.name} is down to {current_stock} {unit} (~{days_left} days left at {burn_rate}/day). Recommend restocking {suggested_qty} {unit}.`
   - Commit the SQLAlchemy transaction atomically and return `(receipt_summary, False)`.
5. **Instant Stock Snapshot (`intent == "QUERY_STOCK"`):**
   - Run a direct SQL query over `Inventory`, format every SKU's current stock, unit, and total stock value (`current_stock * unit_price`), and return `(stock_report, False)` with zero LLM calls.

**Verification:** Test `handle_payload` locally with a mock `SALE` payload and verify stock decreases, `Orders` logs a row, and low-stock triggers when crossing `reorder_threshold`.

---

## Step 3: Build AI Layer 2 — Read-Only Trend & Forecast Engine (`trend_ai.py`)
Create `trend_ai.py` with a strict read-only boundary (`SELECT` queries only—never write to the DB):

1. **`compute_velocity_metrics() -> list[dict]` (Pure Python + SQL Math):**
   - Query `Inventory` and `Orders` (`type == "SALE"`) over the last **7 days** and **14 days**.
   - For each SKU, compute:
     - `sold_7d`: total units sold in last 7 days
     - `sold_14d`: total units sold in last 14 days
     - `daily_burn_rate`: `round(sold_7d / 7.0, 2)`
     - `days_until_stockout`: `round(current_stock / daily_burn_rate, 1)` if `daily_burn_rate > 0` else `999`
     - `suggested_reorder_qty`: `max(round(daily_burn_rate * 7), product.reorder_threshold * 2)`
     - `status`: `"URGENT_STOCKOUT"` if `days_until_stockout <= 2`, `"DEAD_STOCK"` if `sold_14d == 0 and current_stock > 0`, else `"HEALTHY"`
2. **`generate_trend_report(user_question: str) -> str`:**
   - Call `metrics = compute_velocity_metrics()`.
   - Send `metrics` (as JSON) + `user_question` to `gemini-2.5-flash` (`google-genai`) with `temperature=0.2` and system instruction:
     > "You are Nexingent's Read-Only Inventory Analyst. Answer the shopkeeper's question using ONLY the exact numbers in the provided JSON metrics. Format for WhatsApp with crisp bullet points: highlight urgent stockouts (<2 days remaining), fastest-moving items, and dead stock (0 sales in 14 days) tying up cash. Never invent figures."

**Verification:** Call `generate_trend_report("Give me a trend check")` and confirm it accurately cites the seeded fast-moving and dead-stock SKUs.

---

## Step 4: Build Realistic Seed Script (`seed_db.py`)
Create `seed_db.py` to populate `nexingent.db` with realistic Chennai wholesale/retail data so both live operations and AI Layer 2 trend analytics look compelling on stage:

1. **Insert 8–10 Realistic SKUs into `Inventory`:**
   - `Ponni Boiled Rice (25kg)` — aliases: `"ponni, arisi, rice, ponni rice"`, unit: `"bag"`, stock: `9`, threshold: `6`, price: `1250` (set just above threshold so a 4-bag demo sale triggers a low-stock alert!)
   - `Gold Winner Sunflower Oil (15L Box)` — aliases: `"oil, sunflower oil, gold winner, ennai"`, unit: `"box"`, stock: `14`, threshold: `5`, price: `1850`
   - `Refined White Sugar (50kg)` — aliases: `"sugar, sakkarai, cheeni"`, unit: `"bag"`, stock: `18`, threshold: `5`, price: `2100` (seed **0 sales** in 14 days so AI Layer 2 flags it as **Dead Stock**!)
   - `Toor Dal Premium (30kg)` — aliases: `"toor dal, paruppu, dal"`, unit: `"bag"`, stock: `12`, threshold: `4`, price: `3400`
   - `Aavin Full Cream Milk Crate` — aliases: `"milk, paal, aavin"`, unit: `"crate"`, stock: `10`, threshold: `4`, price: `650`
   - `3 Roses Tea Dust (5kg)` — aliases: `"tea, tea powder, 3 roses"`, unit: `"pack"`, stock: `15`, threshold: `5`, price: `1400`
2. **Insert ~25 Backdated `Orders` Rows (Past 14 Days):**
   - Seed heavy daily `SALE` velocity on `Ponni Boiled Rice` (~4 bags/day) and `Aavin Milk` (~3 crates/day), moderate sales on `Sunflower Oil` and `Toor Dal`, and **zero sales** on `Refined White Sugar` over the last 14 days.

---

## Step 5: Integration & Stage Reset Snapshot (1:45 PM – 2:45 PM)
1. Hand `models.py`, `ledger_engine.py`, `trend_ai.py`, and `seed_db.py` to Shyaam to wire into `app.py`.
2. Run `python seed_db.py` and verify all 4 live WhatsApp demo scenarios end-to-end.
3. Once all 4 tests pass cleanly, run `python seed_db.py` one final time and copy `nexingent.db` to `seed_snapshot.db` at **2:40 PM** so you can restore pristine stock numbers right before presenting to judges.
