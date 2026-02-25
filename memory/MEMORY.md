# Memory

## Project: Supabase Inventory System
- **CWD**: `/Users/macbook/supabase`
- **Supabase project**: `qxrnvhuclddendeydeun`
- **CLI auth**: `SUPABASE_ACCESS_TOKEN=sbp_47b3e1a3483ae603e681e57faf0ccd3f66e9b9d8`
- **Push migrations**: run `supabase db push` from `/Users/macbook` (NOT from `/Users/macbook/supabase`)
- **Stack**: TypeScript + React (inline styles, no Tailwind) + Supabase PostgreSQL
- **Design**: dark theme `#070812`, primary purple `#8B5CF6`, font Space Grotesk — see `src/styles/design-tokens.ts`
- **Tests**: Vitest — `npx vitest run` (17 tests in `src/utils/voice-text-parser.test.ts`)

## Architecture
- **Ledger pattern**: `inventory_transactions` is append-only (INSERT only via RLS)
- **Balance cache**: `inventory_balance` updated by `update_inventory_balance()` DB function (FOR UPDATE + advisory lock)
- **Atomic writes**: always use `write_ledger_entry()` RPC — never INSERT + RPC separately
- **Order deduction**: use `order-inventory-service.ts` (non-blocking, returns low-stock warnings)

## Key files
```
src/types/inventory.types.ts          — all domain types
src/services/
  product-service.ts
  inventory-balance-service.ts
  inventory-transaction-service.ts    — adjustInventory only; writeLedgerEntry uses write_ledger_entry RPC
  purchase-receipt-service.ts
  order-inventory-service.ts          — deductInventoryForOrder, restoreInventoryForCancelledOrder
src/components/
  voice-input.tsx                     — Web Speech API, vi-VN, confidence display
  purchase-form.tsx                   — VoiceInput integration, voiceTexts[] tracking
src/utils/voice-text-parser.ts        — Fuse.js fuzzy match, parsePrice/ngàn/k/triệu
migrations/                           — 11 SQL files (000001–000011)
```

## RLS pattern
- All 5 tables use `auth.jwt() ->> 'tenant_id'` for multi-tenant isolation
- INSERT requires `WITH CHECK` (not just `USING`) — fixed in migration 000008

## Bugs fixed (migration 000006–000011)
1. void used `IN`+negative qty → now `OUT`+positive
2. avg_cost formula with negative stock → use incoming unit_cost when qty≤0
3. RLS missing `WITH CHECK` on INSERT for 4 tables
4. writeLedgerEntry was 2 network calls → now single `write_ledger_entry` RPC
5. Duplicate `deductInventoryForOrder` in transaction service → removed
6. First-insert race in balance → `pg_advisory_xact_lock` added
7. `reference_type='void'` for order cancel → now `'order_cancel'`
8. Empty receipt confirm → guard added in `process_purchase_receipt`
9. Spread order in writeLedgerEntry → resolved by DB function refactor
10. `noMatch` stayed true after manual product select → added `!selProduct` check
11. Low-stock threshold hardcoded 5 → `p_low_stock_threshold NUMERIC DEFAULT 5`
12. No pre-void stock warning → `RAISE NOTICE` added
