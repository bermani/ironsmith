# `bermani/ironsmith:engine-perf` — Fork Notes

**Base commit:** upstream `5a27ee385` (synced with upstream `main` through `b6b7af6e2` via merge commit `839147956`)  
**Scope:** Engine, core, compiler-grammar, runtime feature forwarding, and Criterion benchmarks (`crates/ironsmith-{core,engine,compiler-grammar,runtime}/`).

---

## Summary of Changes vs Upstream `5a27ee385`

### Correctness & Safety Fixes
- **Custom-card lookup fast path & mana-cancel callback** (`31a41d51c`): Adds a fast path for linked-face/custom-card lookups in `cards/registry_impl.rs` and invokes `DecisionMaker::on_action_cancelled` when mana payment is canceled in `game_loop/priority_mana.rs` (with unit tests).
- **Additional Oracle phrasing variants** (`d77bf9e71`): Expands `crates/ironsmith-compiler-grammar/` coverage for ETB static value shapes, extremum filters, copy shapes, graveyard permission facts, cast-restriction lines, and event-amount replacements.
- **Static condition recursion guard** (`a3d7fd89a`): Canonicalizes `ConditionPredicateEvaluationGuard` keys with `static_condition_is_active_with_iterated_player` so self-referential conditions cannot bounce infinitely between static checks and generated continuous effects.
- **Cooperative turn deadline guards** (`33b6d65dd`, `8549c8666`): Adds thread-local `TURN_DEADLINE` / `ScopedTurnDeadline` / `with_scoped_deadline` helpers (zero syscalls and never interrupts gameplay when unset) and checks them across game-loop, trigger-drain, SBA, legal-action, and mana-payment planner loops.
- **Bounded generic/X mana pip expansion** (`33b6d65dd`): Adds `MAX_EXPANDED_GENERIC_PIPS = 4096` and fallible `try_unit_payment_pips` / `try_expand_mana_cost_to_pips` / `try_mana_cost_with_locked_x_and_generic_reduction` paths so arbitrarily large X announcements fail cleanly with `ActionCancelled` instead of triggering unbounded allocation/OOM.
- **Zone-change replacement kind agreement & Layer 7a P/T CDA recursion fix** (`27cc1b8a8`):
  - Extracts `event_kind_includes_zone_change` in `replacement.rs` and uses it consistently in both `IndexedReplacementEffects::candidates_for` and `events/processing/mod.rs` so indexed lookup and trait matching always agree (and unrelated event kinds skip zone-change matchers).
  - Breaks exponential mutual recursion between P/T characteristic-defining abilities in `continuous/value_context.rs` via a pure zone/owner count fast path and `non_pt_effects_for_count` projection.
  - Tightens `baseline_scope` in `continuous/layer_resolution.rs` for `EffectSourceType::Resolution { locked_targets }`, `filter.specific`, `filter.source`, and `filter.any_of`, and reuses evaluated power when `toughness == power` for `PtSublayer::CharacteristicDefining`.
- **Updated unit tests** (`42437b056`): Aligns `replacement::tests::event_kind_candidates_follow_every_effect_list_write` with `event_kind_includes_zone_change` and `game_state::tests::replacement_sources_follow_text_changes_and_independent_forks` with `can_grant_replacement_ability` recipient filtering.

### Performance Optimizations
- **Core & layer fast paths** (`dfd7849fa`): Compacts `CalculatedCharacteristics`, caches `ObjectFilter` fallback, and adds a static-only layer fast path.
- **Zone-filtered anthem counting** (`a3d7fd89a`): Narrows `AnthemCountExpression::MatchingFilter` to zone candidates when `filter.zone.is_some()` instead of scanning all objects.
- **Copy-on-write `GameState` tracking** (`269657d85`): Uses `CowArc` for cold/store/cache cloning and incremental tracking maps to reduce clone memory traffic.
- **Active replacement source indexing & stamps** (`6ce248574`): Indexes active replacement sources, stamps cant/replacement publications, filters `with_effect_recipients` by `can_grant_replacement_ability`, and fixes false tap-sensitivity.
- **Zero-alloc mana planner & `DerivedGameView` reuse** (`240700fca`): Zero-allocation mana planner hashing, `prep_pool_reject` fast rejection, `DerivedGameView` reuse, and `should_pass_priority_fast`.
- **Inner-loop guards, late-grant filter, mana replacement index & optional-cost fast path** (`8549c8666`): Adds `replacement_publication_is_current`, indexed mana replacement program using `GameState::object_filter_is_tap_sensitive`, `can_exclude_providers` fast path in `granted_optional_spell_costs`, and additional inner-loop cooperative deadline checks.
- **Effect-free gate scope, lazy/cached mandatory-loop hashing & layer guard skips** (`010a30a15`): Keeps `effect_free_gate_open` active when face-down cards are outside battlefield/stack or permanents are phased out (excluding them per-object and skipping phased-out permanents in replacement scanning); switches mandatory-loop trigger observation to lazy matching with `Weak`-validated `Arc` fingerprint caches in `events/raw_event.rs` and a monotonic `stack_edit_epoch` prefix cache (preserving deferred state triggers); skips no-op `publish_early` / `guards[idx].update` clones in `continuous.rs` and narrows `validate_final_pt_characteristics` when no continuous effects exist.
- **Mana-source fast rejection, affordability/snapshot caching & dependency-sort trimming** (`be79312d1`): Fast-rejects tap-only mana abilities on tapped or tap-blocked permanents with a single tap-source path and `is_summoning_sick`-first ordering; refines `non_pt_effects_for_count` to drop P/T effects when layer 1–6 conditions are P/T-independent; pre-filters `effect_output_changed` and caches per-round dependency evaluation; batches thread-local `LayerBatchGuard` frames; adds `ObjectSnapshot::fingerprint` (`Weak`-validated `FxHashMap` caches of `DefaultHasher` digests, including `class_level`) reused across mandatory-loop and raw-event hashing; gates exile cast/grant scans on `DerivedGameView::card_may_have_active_grants_in_zone`; and deduplicates interchangeable battlefield activation affordability checks via a per-context `BattlefieldAbilityContext::affordability_cache`.
- **Continuous validation narrowing, dependency cloning & mana-planning memos** (`af180df23`): Narrows `validate_final_pt_characteristics` when no active continuous effect can alter P/T, card types, text-change domain, or non-plan abilities (avoiding incomplete clean-cache seeding); guards `finite_fixed_production_is_insufficient` against active mana modifiers; skips redundant `remaining_mana_is_unpayable` checks after a clean-root affordability pass; uses `has_mana_modifying_replacements` in `collapse_interchangeable_choices`; adds dirty-safe `RuntimeCacheState` memos for `player_mana_life_payments` and `compute_tally_supply`; caches 32-mask `BASIC_MASKS` and batches `LayerBatchGuard::update_batch()` in `Layer::Ability`; and adds `value_reads_only_source_chars()` / `single_object_after()` to skip full `applied_baseline` map clones in `dependency.rs`.
- **4-player hotpaths microbenchmark** (`b7d0ff679`): Adds `crates/ironsmith-engine/benches/multiplayer_hotpaths.rs`.

### Opt-In `perf-counters` Cargo Feature
- **Commit:** `b9cd70912`
- Adds `perf-counters = []` (off by default) to `crates/ironsmith-engine/Cargo.toml` and forwards `perf-counters = ["engine/perf-counters"]` in `crates/ironsmith-runtime/Cargo.toml`.
- **When disabled (default, WASM, ZKP):** `perf::work()` / `perf::work_n()` compile to empty no-ops, no `WORK` thread-local state is allocated, and `take_work_counts()` returns an empty `Vec`.
- **When enabled (`--features perf-counters`):** Exposes 15 thread-local work counters via `take_work_counts()`, including `replacement objs scanned`, `derived views created`, `unpayable fallback scans`, `effect free gate open`, and `effect free gate closed`.

---

## ZKP & WASM32 Compatibility
- `rustc_hash::FxHashMap` / `FxHashSet` are used only for internal scratch memoization (continuous-layer/dependency caches and `Weak`-validated `Arc` fingerprint lookup caches storing deterministic `DefaultHasher` values; never in state digests or mana-payment hashing).
- `perf-counters` defaults off so default native, WASM32, and verifier builds incur no counter overhead (`ironsmith-verifier-ziffle`: `19/19` passing).

---

## Verified Benchmark Summary

Measured with an external 4-player Commander simulation harness (separate from the included `multiplayer_hotpaths` Criterion microbenchmark) on Linux, AMD Ryzen 5 7600X (6C/12T, 15 GiB RAM), release build without `-C target-cpu=native`. Same-machine comparisons (`--threads 1`):

| 4-Player Pod Profile | Before (`ms/turn`) | After (`ms/turn`) | Speedup | Replacement Scans/Turn | Notes |
| :--- | ---: | ---: | ---: | :---: | :--- |
| Graveyard / sacrifice (`60s` clock) | `2,558.2` | `261.1` | **`9.80×`** | `186,359.0 → 426.8` (`436.6×` drop) | `11.75s` clean finish (`45t`, `100.0%` gate) |
| Mono-white aggro (`60s` clock) | `139.9` | `57.4` | **`2.44×`** | `5,466.4 → 155.3` (`35.2×` drop) | `2.12s` clean finish (`37t`, `100.0%` gate) |
| Token / artifact midrange (`60s` clock) | `613.1` | `201.7` | **`3.04×`** | `24,211.6 → 1,641.3` (`14.8×` drop) | `4.84s` clean finish (`24t`, `100.0%` gate); `layer_objs` `1.27M → 237K` (`5.35×` drop) |
| Lands / graveyard, seed A (`15s` clock) | `1,282.0` | `484.3` | **`2.65×`** | `760.3` | `15s` clock-capped (`31t`, `100.0%` gate) |
| Lands / graveyard, seed B (`15s` clock) | `1,116.7` | `367.1` | **`3.04×`** | `1,077.0` | `15s` clock-capped (`41t`, `100.0%` gate) |
| Flash / instant-speed control (`60s` clock, post-sync 67t) | `237.9` (synced base) | `209.1` | **`1.14×`** | — | `14.01s` clean finish (`67t`, `100.0%` gate) |
| Mixed 4P pods (post-sync `ce021427b` vs `af180df23`) | `45.1s` / `82.2s` | `19.1s` / `61.0s` | **`2.36×` / `1.35×`** | — | Clean finishes (`43t` / `48t`, `100.0%` gate) |
| Mass land recursion (`60s` clock) | `>120s` hang | `1,875.3` | **hang fixed** | `2,266.4` | Clean deadline exit at `60,008ms`; `+6.3%` more layer evals vs prior pass (`6.46M → 6.87M`) inside `60s` |

Mixed 4-player pod throughput on `af180df23` (`--threads 4 --clock 150 --max-turns 80`, 8 games):
- **`8/8` clean finishes (`0.0%` timeout rate, `100.0%` gate, `0` unpayable fallback scans)**
- **`10.56 games/min`** (`45.48s` wall clock; up from `6.09 g/min` / `78.91s`, **`1.73×`**)
- **`408.48 ms/turn`** (down from `700.86`), **`1,396.4 MB` peak RSS**

Commit `010a30a15` keeps `effect_free_gate_open` at **`100.0%` (`0` closed, `0` unpayable fallback scans)** across all profiled pods (including a `7.99×` replacement-scan drop on face-down exile boards), `be79312d1` cuts `mandatory_hash_stack_entry` by another `10.5×` on trigger-heavy stacks (`3,450 → 327 ms`), and `af180df23` cuts validation `layer_objs` by `5.35×` on token/artifact midrange and eliminates redundant `applied_baseline` map clones in `dependency.rs`.

---

## Verification Matrix

| Check | Result |
| :--- | :--- |
| `cargo check --offline --workspace` (default features) | **PASS** |
| `cargo check --offline -p ironsmith-engine --benches` | **PASS** |
| `cargo check --offline -p ironsmith-runtime --features perf-counters` | **PASS** |
| `cargo test --offline -p ironsmith-verifier-ziffle` | **19/19 PASS** (`42.49s`) |
| `cargo test --offline -p ironsmith-engine --lib` targeted filters (`continuous::`, `replacement`, `mana`, `mandatory_loop`, `linked_face`, `cow`, `canceling_mana_payment_invokes_on_action_cancelled`, `prep_pool_reject`) | **1,502/1,502 PASS** |

### Pre-Existing Upstream Issues on `5a27ee385` (Not Modified)
- `cargo check --workspace --benches` fails in `ironsmith-compiler-runtime` (lib test) because 3 fixture JSON files under `reports/compilation-completion-20261016/` are absent upstream.
- *(Note: the two previously failing `double_power`/`triple_power_uses_negative_power_at_resolution` tests were fixed by upstream `b6b7af6e2`.)*
