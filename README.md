
# mm-cancel-flow-task-rahul (v6)

Implements **full A + B flows** per the latest Figma screenshots and text:
- Start from **Profile → Manage Subscription → Cancel Migrate Mate**.
- **Left branch (Yes, I’ve found a job)**: Congrats → Feedback (min 25) → Visa (Yes/No + input) → Completion (with/without Mihailo card).
- **Right branch (Not yet)**:
  - **Variant A**: Usage → Reasons → Completion.
  - **Variant B**: Offer → (Accept → Great choice) OR (Decline → Usage → Reasons). Green **Get 50% off** bar is present on later steps.
- Deterministic A/B: crypto RNG once, persisted to `localStorage:mm_downsell_variant`. Force with `?variant=A|B` for testing.
- Supabase API: persists `pending_cancellation` and inserts a `cancellations` row including `downsell_variant`, `accepted_downsell`, `reason`, `created_at`, and supporting fields.

## Run
1) Create `.env.local` with:
```
NEXT_PUBLIC_SUPABASE_URL=YOUR_SUPABASE_URL
NEXT_PUBLIC_SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_KEY
SUPABASE_SERVICE_ROLE_KEY=YOUR_SUPABASE_SERVICE_ROLE_KEY
MOCK_USER_ID=550e8400-e29b-41d4-a716-446655440001
```
2) `npm install`
3) `npm run dev` → open `http://localhost:3000`


---

## QA / Force a Variant (so you always see the OFFER screen)
Add to `.env.local` to override deterministic split while testing:

```
# Force the right-side flow to show the OFFER step
NEXT_PUBLIC_FORCE_VARIANT=B
```

You can also use a URL param at runtime:
- `?variant=A` or `?variant=B`
