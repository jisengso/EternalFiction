# EternalFiction.py — Engine Changelog & Revision History

This changelog documents the architectural upgrades, subsystem additions, and `/analysis`-driven state reconciliation fixes applied to `EternalFiction.py` inside the AI Studio Build development environment. Entries are ordered from **most recent (top)** to **oldest (bottom)**, with each entry recording the date, the `EternalFiction.py` SHA-256 hash (full 64-character digest where archived, or the 12-character `v2026.11.28.20+sha256:<prefix>` self-hash computed by `compute_current_application_version()`), and a bulleted summary of changes.

*(Note: Prior changes authored in the standalone Google Gemini chat interface before importing the baseline script into the app development interface are summarized under the initial baseline entry at the bottom.)*

---

## 2026-11-30 (Session #39 — Current Release)
- **Date**: `2026-11-30T07:37:32 UTC`
- **EternalFiction.py SHA-256**: `6437f88747f93646f082e2eb670f20cbd5d1f17f27ec5cb62ae1c1dcb8370e93` (`58,786` lines · `3,212,457` bytes · built upon `v2026.11.28.20+sha256:32d26a021249`)
- **Changes**:
  - **Hebbian Strengthening of Activated Associative Memory Links (`DEFAULT_EDGE_ACTIVATION_STRENGTHEN_DELTA = 0.06`)**: Added `strengthen_activated_memory_edge_weight()`, `strengthen_activated_memory_edges()`, and `CampaignDatabase.strengthen_activated_memory_edges_in_db()`, and extended `character_memory_edges` with `activation_count INT DEFAULT 0` and `last_activated_hours DOUBLE DEFAULT 0.0`. Whenever an associative memory link activates during recall (`stochastic_activate_memory_edges_w_squared`, `evoke_associative_memories_from_context`) or dream replay (`synthesize_vivid_distorted_dream_replay`), its edge weight `w` increases by `+0.06` (capped at `1.0`), increasing its future `P(activate) = w^2` probability and incrementing its activation count.
  - **Default `1.10x` Multiplier for Intentional Recall Attempts (`DEFAULT_INTENTIONAL_RECALL_MULTIPLIER = 1.10`)**: Added `INTENTIONAL_RECALL_TEXT_REGEX` and `compute_character_memory_recall_modifier()` so deliberate attempts to remember specific memories (`is_intentional_recall=True`, `/memories recall <cue>`, or phrases like `"try to remember"`, `"attempt to recall"`, `"rack my brain"`, `"search my memory"`) apply a default `1.10x` base recall multiplier to node cue scoring and stochastic edge activation `P(activate) = min(1.0, (w^2) * total_recall_multiplier)`.
  - **Positive Recall Modifiers (Innate/Trained Memory, Magic, Mental State, and Chemical Means)**: Enhanced `compute_character_memory_recall_modifier()` so characters with better memory traits/skills (`+20%`, e.g., eidetic/photographic memory, keen memory, scholar, mnemonic training), magical enhancements (`+22%`, e.g., mind clarity, arcane recall, telepathy, divination), focused/lucid mental state (`+12%`, e.g., focused, meditative, clear-headed, lucid, flow state), or chemical enhancements (`+18%` for nootropics/clarity serum/focus elixir, `+8%` for moderate caffeine `15 <= caffeine <= 70`) gain compounded increases to their chance of recall.
  - **Negative Recall Modifiers & Disadvantage to Remembering (`has_recall_disadvantage = True`)**: Added negative recall penalties for neurological/head trauma (`-30%`, e.g., concussion, neural static, brain fog, amnesia), chemical/alcohol intoxication (`-22%` to `-45%`, e.g., alcohol, sedatives, neurotoxins), and mental distress or severe fatigue/pain (`-18%`, e.g., panic, hypoxia, stamina `<= 20`, pain `>= 75`). When `has_recall_disadvantage = True`, stochastic edge activation rolls twice and takes the worse roll (`max(u1, u2)`) against the reduced `P(activate)` threshold and suppresses fallback roulette.
  - **Anterograde Memory Formation Suppression (Acute Quantities of Alcohol) & Unmarked Hallucination/Dream Memory Imprinting (No `is_fake_memory` Tag)**: Added `ACUTE_ALCOHOL_MEMORY_BLOCK_THRESHOLD = 75.0`, `ACUTE_MEMORY_FORMATION_BLOCK_REGEX`, and `evaluate_memory_formation_eligibility()`, gating `CampaignDatabase.upsert_memory_node()` so acute quantities of alcohol (`alcohol >= 75.0`, blackout drinking, or amnesiac effects) disable formation of new memories (`memory_formation_disabled = True`). Added `synthesize_fake_memory_from_hallucination_or_dream()` so hallucinations and dreaming synthesize and link new memories into `character_memory_nodes` and `character_memory_edges` without any `is_fake_memory` flag or meta-labels—requiring characters to deduce on their own from narrative, timeline, or sensory inconsistencies that a memory may be fabricated. Rebuilt `/EternalFiction_Index.md` (`58,786` lines, `3,212,457` bytes, `6437f88747f9`).

---

## 2026-11-29 (Session #38)
- **Date**: `2026-11-30T06:14:00 UTC`
- **EternalFiction.py SHA-256**: `32d26a02124980423d7fc5f2e9321aaf1c046c73b6578c451d2c230c8ce532df` (`57,989` lines · `3,170,307` bytes · built upon `v2026.11.28.20+sha256:1c48487abc5a`)
- **Changes**:
  - **20-Turn Tactical Preparedness Time-To-Live (`DEFAULT_TACTICAL_ORDER_TTL_TURNS = 20`) & Permanent Deletion Upon Expiration**: Extended `tactical_preparedness_orders` with `ttl_turns INT DEFAULT 20`, `refreshed_turn INT DEFAULT 1`, `expires_at_turn INT DEFAULT 21`, and `semantic_signature VARCHAR(255) DEFAULT ''` (`CREATE TABLE IF NOT EXISTS` and automatic `ALTER TABLE` migration in `CampaignDatabase._init_database`). Added `compute_tactical_order_ttl_state()` and `CampaignDatabase.reconcile_and_cleanup_tactical_preparedness_orders()` so every prepared tactical response in `/tactics` expires and is permanently deleted from the database (`DELETE FROM tactical_preparedness_orders WHERE id IN (...)`) once `turns_remaining = expires_at_turn - current_turn <= 0`.
  - **3-Turn Expiration Warning Notification (`TACTICAL_ORDER_EXPIRY_WARNING_TURNS = 3`)**: Added `format_tactical_order_expiry_warning()` and hooked `CampaignDatabase.tick_tactical_preparedness_orders_on_turn()` into `InteractiveCampaignShell.handle_play_turn` (and `/tactics` display) so that when an order reaches 3 turns remaining (`turns_remaining == 3`, and flagged in `/tactics` whenever `1 <= turns_remaining <= 3`), the player is notified to reissue the order (`[TACTICAL CONTINGENCY EXPIRING IN 3 TURN(S)] ... Reissue this order via /tactics add or natural language to refresh its 20-turn TTL and keep it active.`).
  - **Semantic Redundancy Detection & TTL Refresh Instead of Duplication (Resolving 103 Accumulated Contingency Orders)**: Added `_normalize_tactical_stem_tokens()`, `compute_tactical_order_semantic_signature()`, and `are_tactical_orders_redundant()` to normalize and match equivalent contingency directives for the same character across phrasing variations (such as multiple orders for protecting/shielding Elena from concussive shocks or checking breathing apparatuses). Upgraded `CampaignDatabase.add_tactical_preparedness_order()` so issuing a redundant order refreshes the existing order's TTL (`refreshed_turn = current_turn`, `expires_at_turn = current_turn + 20`, `turns_remaining = 20`) instead of creating a duplicate row, and added automatic database deduplication during `reconcile_and_cleanup_tactical_preparedness_orders()` so existing accumulated redundant orders are merged into a single refreshed order per semantic signature.
  - **Trigger-Based TTL Refresh During Ongoing Tactical Situations (`refresh_tactical_preparedness_order_ttl`)**: Updated `resolve_pre_outcome_reflex_and_tactical_reaction()`, `CampaignDatabase.evaluate_pre_outcome_reactions_for_turn()`, `CampaignDatabase.tick_tactical_preparedness_orders_on_turn()`, and `CampaignDatabase.refresh_tactical_preparedness_order_ttl()` so that whenever an incoming threat or active tactical situation triggers a prepared tactical response, its TTL is automatically refreshed to 20 turns (`refreshed_turn = current_turn`, `expires_at_turn = current_turn + ttl_turns`, `turns_remaining = ttl_turns`, `ttl_refreshed_on_trigger = True`), preventing the player and allies from having to be told to defend themselves over and over during extended tactical encounters.
  - **Reaction Sanitization & Strict Standing-Contingency Intent Gate (Excluding Irrelevant Prompt Parts Like Matzo Ball Soup & Examining Fungi)**: Added `STANDING_CONTINGENCY_INTENT_MARKERS`, `NON_TACTICAL_IRRELEVANT_TOPIC_REGEX`, `IRRELEVANT_SUBCLAUSE_SPLIT_REGEX`, and `sanitize_tactical_reaction_and_trigger()` to isolate the specific reaction clause and strip trailing prompt sentences (`. {the entire rest of the prompt}`) and non-tactical prompt clauses (such as pondering about matzo ball soup or examining fungi/mushrooms). Updated `parse_natural_language_tactical_orders()` to split on sentence boundaries first and require explicit standing-contingency markers when scanning general gameplay prompts, updated `resolve_pre_outcome_reflex_and_tactical_reaction()` so specificity scoring and pre-outcome evaluations examine ONLY the sanitized specific reaction, and retroactively cleaned/deleted contaminated rows in `tactical_preparedness_orders`. Rebuilt `/EternalFiction_Index.md` (`57,989` lines, `3,170,307` bytes, `32d26a021249`).

---

## 2026-11-29 (Session #37)
- **Date**: `2026-11-30T04:32:00 UTC`
- **EternalFiction.py SHA-256**: `1c48487abc5a8181849eb57e08fb0b4206dbe03383833a1981c978f06a9c4ef4` (`56,730` lines · `3,107,449` bytes · built upon `v2026.11.28.20+sha256:ae3a86b7b1f9`)
- **Changes**:
  - **`"Debug logging"` (`debug_logging`) Option in `/settings` & `/debug` Interactive Command**: Added `"debug_logging": False` to `DEFAULT_JSON_CONFIG` and `"debug_logging": "off"` to `DEFAULT_SETTINGS`, `SETTINGS_CATEGORIES["Database, Sync & Archival"]`, and `SETTINGS_CATEGORIES["Simulation, Pacing & World Autonomy"]`. Synchronized `"debug_logging"` across `CampaignDatabase._sync_coupled_settings_and_json()`, `load_settings()`, `write_full_settings_to_json()`, `get_setting()`, and `update_setting()` (supporting `/settings "Debug logging" [on|off|toggle]`, `/settings debug_logging [on|off|toggle]`, and `/debug [on|off|toggle|status|show|clear]`), and surfaced `Debug Logging : ON/OFF` in the `/settings` `EFFECTIVE ACTIVE CONFIGURATION` banner.
  - **Comprehensive Position-Tracking & Position-Changing Debug Logging Subsystem (`record_position_debug_log` & `position_debug_logs` Table)**: Added `POSITION_DEBUG_LOG_RING`, `SPATIAL_ONE_TIME_FIX_CATALOG` (`Session #20`–`Session #36`), `detect_one_time_fix_attribution()`, `record_position_debug_log()`, `get_position_debug_logs()`, `clear_position_debug_logs()`, `summarize_position_debug_logs_and_one_time_fix_conflicts()`, `format_position_debug_logs_markdown()`, and the persistent MariaDB `position_debug_logs` table (`_persist_position_debug_log_row()`, `get_position_debug_logs_db()`, `clear_position_debug_logs_db()`). Unified keyword conventions across all 48 top-level and `CampaignDatabase` call sites (`action_type`/`operation_type`, `pre_location`/`from_location`, `post_location`/`to_location`, `trigger_reason`/`reason`, `turn_index`/`turn_number`, `location_changed`/`position_changed`, `details`/`metadata`, `caller`, `entity_type`, `one_time_fix_id`, `one_time_fix_session`, `only_changes`/`only_changes_or_fixes`, `debug_enabled`/`debug_logging_enabled`, `max_rows`, and `include_db` recursion guard).
  - **Anti-Tug-of-War Guard Against Accumulated One-Time Spatial Fixes (`BLOCKED_STALE_ONE_TIME_FIX_OVERRIDE`)**: Identified and guarded the multi-fix oscillation loop where accumulated Session #20–#36 one-time spatial fixes competed during passive `export_full_state()` calls, historical `recent_turns` scans, and `/analysis` queries mentioning room names. Guarded `detect_expected_or_quarters_destination_from_context()`, `evaluate_and_enforce_movement_vector_lock()`, `reconcile_environmental_epoch_transition_and_state_lock()`, and `run_deep_game_analysis()` so historical turns and passive state exports cannot override an established canonical room (`"Vespera's Sanctuary"`, `'Central Concourse'`, `"Mortimer's Quarters"`, `'Transit Hub - Teleporter Aperture'`), logging every prevented stale override as `BLOCKED_STALE_ONE_TIME_FIX_OVERRIDE` with its originating session and fix ID.
  - **`/analysis` Packaging of All Position Debug Logs & Structural Index Sync**: Added the `"position_debug_logs"` domain to `ANALYSIS_AVAILABLE_DATA_DOMAINS`, `ANALYSIS_DOMAIN_ALIAS_MAP`, `infer_query_relevant_analysis_domains()`, and `build_analysis_full_data_catalog()`, and embedded the `## Position Tracking & Teleportation Debug Log Package` Markdown report and `/settings debug_logging` telemetry directly into `CampaignDatabase.export_analysis_feedback_markdown()` and `CampaignGeminiEngine.run_deep_game_analysis()`. Rebuilt `/EternalFiction_Index.md` (`56,730` lines, `3,107,449` bytes, `1c48487abc5a`).

---

## 2026-11-29 (Session #36)
- **Date**: `2026-11-29T22:04:00 UTC` (Analysis Specification Timestamp: `2026-11-29T21:31:07 UTC`)
- **EternalFiction.py SHA-256**: `ae3a86b7b1f9b73cd35cc75dd5a43e4bbb9a34a005e886326b62cef8f491a437` (`54,987` lines · `3,013,060` bytes · built upon `v2026.11.28.20+sha256:6c8c34c61107`)
- **Changes**:
  - **Post-Lifecycle Spatial Validation & Multi-Sector Equipment Consolidation Hook (`"Vespera's Sanctuary"` vs. Stale `'The Core'` Blackout Divergence)**: Added `evaluate_post_lifecycle_spatial_validation_and_equipment_consolidation()`, `VESPERAS_SANCTUARY_CANONICAL_DESCRIPTION`, `THE_CORE_CANONICAL_DESCRIPTION`, `INDUSTRIAL_SECTOR_CANONICAL_DESCRIPTION`, and `FRAGMENTED_PROTAGONIST_EQUIPMENT_NAMES = ("emergency beacon", "room speakers", "tactical flashlight")` to reconcile `locations`, `people.location`, `people.anchor_location`, `world_state.current_location`, `spatial_anchor_map`, and `synapse_anchors.coordinate_ledger` to `"Vespera's Sanctuary"` (`location_id = 204`, `LOC204_VESPERAS_SANCTUARY_HARMONY`) after biological lifecycle completion (`'Restful Sleep'`), demote `'The Core'` (`location_id = 109`, `LOC109_THE_CORE_VERDANT_ARBORETUM`) to `'Visited / Vacated — VERDANT_SYMBIOTIC_ARBORETUM_LOCKED'`, consolidate `'Emergency Beacon'`, `'Room Speakers'`, and `'Tactical Flashlight'` fragmented across `'The Core'`, `'Industrial Sector - Reinforced Bulkhead'`, `'Mortimer's Private Quarters'`, and `'Vespera's Sanctuary - Velvet Workbench'` into `holder_or_location = 'Mortimer Kramer'` in `items` and `equipment_devices`, and mark the `CRITICAL` `'Navigational Stability'` task in `pc_tasks` as `'Completed'`. Exposed `/fix sanctuary` (`/fix teleport`, `/fix core`, `/fix equipment`) for manual spatial & inventory consolidation.
  - **Movement Intent Gate (`movement_intent_verified` & Protagonist Location Write Lock During Non-Spatial Turn Phases)**: Added `evaluate_movement_intent_gate()` and gated `CampaignDatabase.set_protagonist_location_authoritative()` and `CampaignDatabase.upsert_payload()` so protagonist location writes (`world_state.current_location`, `people.location`, `people.anchor_location`) are locked during non-spatial turn phases unless `movement_intent_verified = True` (explicit movement action or narrative arrival authority), preventing unanchored location drift and post-sleep blackout teleportation.
  - **Sector-Wide `VERDANT_SYMBIOTIC_ARBORETUM_LOCKED` Environmental Canon Across `'The Core'`, `'Industrial Sector'`, `"Vespera's Sanctuary"`, and `'Transit Hub'`**: Extended `evaluate_spatial_anchor_map_and_namespace_isolation()`, `evaluate_and_reconcile_environmental_epoch_state_lock()`, and `CampaignDatabase.reconcile_environmental_epoch_transition_and_state_lock()` so `'The Core'` (`LOC109_THE_CORE_VERDANT_ARBORETUM`), `'Industrial Sector'` (`LOC108_INDUSTRIAL_SECTOR_VERDANT_ARBORETUM`), `"Vespera's Sanctuary"` (`LOC204_VESPERAS_SANCTUARY_HARMONY`), and `'Transit Hub - Teleporter Aperture'` (`LOC102_VERDANT_ARBORETUM`) adhere strictly to the `VERDANT_SYMBIOTIC_ARBORETUM_LOCKED` state, treating all prior `'Industrial Horror'` descriptors strictly as historical data while continuing to enforce the Priority-Weighted Directive system (`'Protect Elena & Maintain Verdant Arboretum Stability'`, Weight 95 vs. suppressed `< 60` ambient directives like `'mushroom processing'` at Weight 25).
  - **`/analysis` Truncated/Contradictory Stale-Location Bullet & Status-Observation Filter + `EternalFiction_Index.md` Line-Map Sync**: Updated `_is_non_technical_story_advice_statement()`, `_is_systemic_analysis_statement()`, `_is_too_specific_immediate_data_patch_statement()`, and `evaluate_analysis_query_intent_alignment_and_anti_drift()` to filter out truncated/contradictory stale-location bullets (`"Maintain the 'Narrative Arrival Authority' for the Core location... expires at turn"`) and non-actionable status-observation commentary while promoting `movement_intent_verified` gate recommendations to `1.4 Consolidated Systematic Category-Wide Architectural Fix Recommendations`, updated `/EternalFiction_Index.md` (`54,987` lines, `3,013,060` bytes, `ae3a86b7b1f9`), and registered `sys_inv_movement_intent_gate_and_protagonist_location_write_lock` and `sys_inv_post_lifecycle_spatial_validation_hook_and_multi_sector_equipment_consolidation` in `CODEBASE_ADDRESSED_ANALYSIS_ITEMS`.

---

## 2026-11-29 (Session #35)
- **Date**: `2026-11-29T20:40:00 UTC` (Analysis Specification Timestamp: `2026-11-29T20:03:33 UTC`)
- **EternalFiction.py SHA-256**: `6c8c34c61107074c481ee5542aa1cafe144e9bfa0096dbe37ea52482f51c53c7` (`54,093` lines · `2,960,509` bytes · built upon `v2026.11.28.20+sha256:5cb7b160cb89`)
- **Changes**:
  - **Location-Agnostic Narrative Arrival Authority & Origin-Complaint Disambiguation (`'Central Concourse'` vs. Stale `'Mortimer's Private Quarters'`)**: Replaced sticky room-specific fallback checks with a general, location-agnostic **Narrative Arrival Authority** pipeline (`detect_expected_or_quarters_destination_from_context()`, `normalize_canonical_station_location_name()`, `STALE_INDICATED_LOCATION_COMPLAINT_REGEX`, `evaluate_spatial_anchor_map_and_namespace_isolation()`, `evaluate_and_reconcile_environmental_epoch_state_lock()`, and `evaluate_and_enforce_movement_vector_lock()`). Disambiguates stale origin complaints (`"The current location is still indicated as Mortimer's Private Quarters, but I should be at the Central Concourse"`) by extracting the complained-about origin (`stale_origin`) and excluding it from destination matching, removed bare verb-less `"mortimer's quarters"` matching from `MORTIMERS_QUARTERS_INTENT_REGEX` and `TRANSIT_DESTINATION_EXTRACT_PATTERNS`, and added location-coupled `situational_needs` geometry correlation (`'concourse geometry'` / `'Navigation Hazard: Crystalline Lattices'` -> `'Central Concourse'`, `location_id = 105`, `LOC105_CENTRAL_CONCOURSE_PROMENADE`) while preserving active concourse `situational_needs` when at `'Central Concourse'`.
  - **Atomic Transition Finalization & Stale `ongoing_actions` Transit Purge (`set_protagonist_location_authoritative` & `/fix concourse`)**: Upgraded `CampaignDatabase.set_protagonist_location_authoritative()` and `reconcile_environmental_epoch_transition_and_state_lock()` to wrap `locations`, `people.location`, `people.anchor_location`, `world_state.current_location`, `spatial_anchor_map`, `synapse_anchors.coordinate_ledger`, `turn_history`, and an atomic `DELETE FROM ongoing_actions` transit-record purge in a single transaction, demoting vacated rooms (`'Mortimer's Private Quarters'`, `'Mortimer's Quarters'`, `'The Rival's Vault'`) to `'Visited / Vacated'` and exposing `/fix concourse` (and `/fix rubberband`).
  - **`/analysis` Systematic-vs-Immediate Abstraction Boundary & Broader Category Sanitizer**: Added `_is_too_specific_immediate_data_patch_statement()` and `sanitize_broader_problem_category()` and updated `_is_systemic_analysis_statement()`, `extract_and_deinterleave_immediate_and_systemic_fixes()`, and `evaluate_analysis_query_intent_alignment_and_anti_drift()` so one-off room- or character-specific data patches (`"Force-update the locations table for the player character to 'Central Concourse'..."`) are automatically demoted out of `1.4 Consolidated Systematic Category-Wide Architectural Fix Recommendations` into `1.3 Consolidated Immediate Problem Fix Recommendations`, while general location-agnostic architectural mechanisms (`"Wrap reconcile_turn_completed_transitions and the corresponding ongoing_actions purge into a single atomic DB transaction..."`, `"Implement a 'Narrative Arrival Authority' flag..."`) are promoted to `1.4 Consolidated Systematic Category-Wide Architectural Fix Recommendations`, and leaked `(RESOLVED) ### 3. Systematic Architectural Fixes Implemented` markdown is stripped from `Consolidated Broader Problem Category`.
  - **Addressed Analysis Invariants Registration**: Registered `sys_inv_location_agnostic_narrative_arrival_authority_and_atomic_transition_finalization` and `sys_inv_analysis_systematic_vs_immediate_abstraction_boundary_and_category_sanitizer` in `CODEBASE_ADDRESSED_ANALYSIS_ITEMS`.

---

## 2026-11-29 (Session #34)
- **Date**: `2026-11-29T19:30:00 UTC` (Analysis Specification Timestamp: `2026-11-29T18:51:07 UTC`)
- **EternalFiction.py SHA-256**: `5cb7b160cb89a1ba8c2ac74dce5f23cb2dbdbc8e84b9426b1c5c178c1e2c875c` (`53,527` lines · `2,928,086` bytes · built upon `v2026.11.28.20+sha256:e93651a8f6a6`)
- **Changes**:
  - **Cross-Room Protagonist Movement Freedom & `'Mortimer's Quarters'` (`LOC308_MORTIMERS_QUARTERS_SANCTUARY`) Spatial Anchor Recovery**: Fixed a spatial rubber-banding bug where `reconcile_environmental_epoch_transition_and_state_lock()` and `evaluate_and_reconcile_environmental_epoch_state_lock()` unconditionally reset `people.location` and `people.anchor_location` for Mortimer Kramer and Elena back to `'Transit Hub - Teleporter Aperture'` on every turn whenever the Verdant Arboretum epoch lock was active. Decoupled the Transit Hub's room-specific environmental epoch lock (`LOC102_VERDANT_ARBORETUM`) from the protagonist's physical coordinate so Mortimer and Elena can freely transition to and remain anchored in `'Mortimer's Quarters'` (`location_id = 308`, `LOC308_MORTIMERS_QUARTERS_SANCTUARY`, `MORTIMERS_QUARTERS_CANONICAL_DESCRIPTION`) or any other legitimate room without rubber-banding.
  - **Expected-Location & Quarters Transit Resolution + Stale `'The Rival's Vault'` Synapse Anchor Scrub**: Added `EXPECTED_LOCATION_CORRECTION_REGEX`, `MORTIMERS_QUARTERS_INTENT_REGEX`, and `detect_expected_or_quarters_destination_from_context()` to `resolve_canonical_destination_location()`, `detect_transit_action_and_target_destination()`, `evaluate_and_enforce_movement_vector_lock()`, and `evaluate_spatial_anchor_map_and_namespace_isolation()`, added `campaign_id` filtering to `get_current_location()`, and scrubbed stale `'The Rival's Vault'` coordinate tags from `synapse_anchors.coordinate_ledger`, `turn_history`, and `format_context_prompt()` so the LLM never perceives Mortimer in `'The Rival's Vault'` when he is in `'Mortimer's Quarters'`. Added `/fix quarters` (and `/fix rubberband`) for immediate manual spatial anchor recovery.
  - **`/analysis` Query-Intent Anchoring, Word-Boundary Domain Routing & Anti-Drift Filter**: Fixed `infer_query_relevant_analysis_domains()` so short keywords (`<= 5` chars) use word-boundary matching (`\b...\b`)—preventing `"Mortimer"` from false-matching `"time"` (`campaign_and_clock`) or `"timer"` (`events_and_timers`)—and prioritized `['locations_and_transitions', 'people_and_groups', 'narrative_turn_history', 'world_state_and_settings']` on Pass #1 for spatial/rubber-banding queries. Added `evaluate_analysis_query_intent_alignment_and_anti_drift()` and the `QUERY-INTENT ANCHORING & ANTI-DRIFT DIRECTIVE` in `run_deep_game_analysis()`, and fixed `is_analysis_item_addressed()` to use symmetric max-denominator token overlap (`shared / max(len(cand_tokens), len(ref_tokens)) >= 0.72`) and respect `include_codebase_addressed=False` so specific user queries are never swallowed or drifted into unrelated narrative-change commentary.
  - **Addressed Analysis Invariants Registration**: Registered `sys_inv_cross_room_protagonist_movement_freedom_and_quarters_anchor_recovery` and `sys_inv_analysis_query_intent_anchoring_and_anti_drift_filter` in `CODEBASE_ADDRESSED_ANALYSIS_ITEMS`.

---

## 2026-11-29 (Session #33)
- **Date**: `2026-11-29T17:35:00 UTC` (Analysis Specification Timestamp: `2026-11-29T17:20:39 UTC`)
- **EternalFiction.py SHA-256**: `e93651a8f6a6e931d8bdaa76ccd7a4f1716ffa7a76051068cfb94943a6e2f132` (`52,791` lines · `2,886,336` bytes · built upon `v2026.11.28.20+sha256:ba1999acf5ab`)
- **Changes**:
  - **Immediate Resolution of Mortimer's Conflicting Directives (`'Protecting Elena'` vs. `'processing mushrooms'`) & Elena Co-Location**: Added `evaluate_and_resolve_priority_weighted_directives()` and `CampaignDatabase.reconcile_priority_weighted_directives_and_purge_mushrooms()` to lock Mortimer Kramer's Single Active Primary Objective (`'Protect Elena & Maintain Verdant Arboretum Stability'`, `priority_weight = 95`, `directive_category = 'Emotional_Protection'`, `is_primary_objective = True`) in `character_plans`, `people.current_activity`, and `world_state`, while co-locating Elena with Mortimer at `'Transit Hub - Teleporter Aperture'` (`people.location = 'Transit Hub - Teleporter Aperture'`, `people.anchor_location = 'Transit Hub - Teleporter Aperture'`) to resolve the Mortimer (`Transit Hub`) vs. Elena (`Vespera's Sanctuary`) location delta.
  - **Priority-Check Loop & Directive Suppression (< 60 Threshold)**: Added `infer_directive_priority_and_category()` and `is_conflicting_directive()` implementing `if active_directive["priority"] < current_focus["priority"] and is_conflicting_directive(active_directive, current_focus): suppress(active_directive)`, automatically suppressing and purging unanchored ambient environmental directives (`'processing mushrooms'` / `'mushroom processing'` at weight `25` < `DIRECTIVE_SUPPRESSION_WEIGHT_THRESHOLD = 60`) whenever a high-priority emotional/protective objective (`priority >= 80`) is active.
  - **Extended `character_plans` Schema & `'Single Active Primary Objective'` Lock**: Extended `character_plans` in `init_db`, `get_character_plans()`, and `upsert_character_plan()` with `priority_weight INT DEFAULT 50`, `directive_category VARCHAR(64) DEFAULT 'General'`, `is_primary_objective BOOLEAN DEFAULT FALSE`, and `suppressed_directives_json LONGTEXT`, enforcing a Single Active Primary Objective lock per character and updating `format_context_prompt()` and `_simulate_single_npc_decision()` to surface `[PRIMARY_OBJECTIVE | Wt:95]` and prevent background tasks from overriding primary protective focus.
  - **Immediate Purge of `'mushroom processing'` & `/fix mushrooms` Command**: Purged `'mushroom processing'` / `'processing mushrooms'` from `character_plans`, `ongoing_actions`, `situational_needs`, `people.current_activity`, `world_state`, and recent `turn_history` (`UNANCHORED_MUSHROOM_CLAUSE_SCRUB_REGEX`), and added `/fix mushrooms` (plus `/fix directives`, `/fix conflicting_directives`, `/fix objective`, and `/fix mushroom_processing`) to the `/fix` command handler.
  - **Addressed Analysis Invariants Registration & False-Positive Category Guard**: Fixed the `"elena"` containment check in `infer_broader_problem_category_and_systematic_fixes()` so directive-priority queries route to `'Unanchored Narrative Imperatives & Lack of Directive Priority Resolution'` rather than `'Database Integrity / Character Naming Desynchronization'`, and registered `sys_inv_priority_weighted_directive_system_and_single_active_primary_objective_lock` and `sys_inv_unanchored_environmental_directive_suppression_and_mushroom_processing_purge` in `CODEBASE_ADDRESSED_ANALYSIS_ITEMS`.

---

## 2026-11-29 (Session #32)
- **Date**: `2026-11-29T16:50:00 UTC` (Analysis Specification Timestamp: `2026-11-29T16:38:58 UTC`)
- **EternalFiction.py SHA-256**: `ba1999acf5ab4c04d4d4c7323a283654a1ca1a35608b2cc38236232c1888e6b7` (`52,161` lines · `2,850,819` bytes · built upon `v2026.11.28.20+sha256:09a3c5befbdd`)
- **Changes**:
  - **Immediate Relocation of Mortimer Kramer from `'The Rival's Vault'` Back to `'Transit Hub - Teleporter Aperture'` (`Transit Hub - Arboretum`) & Static Symbiotic Vault Description**: Updated `evaluate_and_reconcile_environmental_epoch_state_lock()`, `evaluate_and_enforce_movement_vector_lock()`, and `CampaignDatabase.reconcile_environmental_epoch_transition_and_state_lock()` to detect Semantic State Collision / Location Mirroring into `'The Rival's Vault'`, immediately relocate Mortimer Kramer (and co-located companions) back to `'Transit Hub - Teleporter Aperture'`, and update `'The Rival's Vault'` (`RIVALS_VAULT_STATIC_SYMBIOTIC_DESCRIPTION`) to emphasize dormant symbiotic flora beneath static, motionless glass shards without industrial decay or active sealing processes.
  - **Spatial Anchor Validation Layer & Prohibition of Status-String Location Matching**: Updated `detect_transit_action_and_target_destination()` to prohibit `atlas_vs_people_desync` from selecting a destination via status-string matching (`'Occupied by Protagonist'` or `'Verdant Greenery'`) when the protagonist is at a stationary location, require an explicit transit action (`has_transit_verb`, `has_facilitated`, `has_sprint`, or `has_teleport_cue`) for any spatial move, and fixed the keyword argument alias mismatch in `evaluate_and_enforce_movement_vector_lock()` (`raw_narrative`, `pre_location`, `candidate_location`, `locations`, `window_turns`).
  - **`spatial_anchor_map` Table, Location-State Namespace (`LOC102_VERDANT_ARBORETUM` vs `LOC505_STATIC_SYMBIOTIC_VAULT`), & Atomic Anchor Re-Mapping**: Added the `spatial_anchor_map` table in `init_db`, added `resolve_deterministic_location_id()`, `format_namespaced_location_state()`, and `evaluate_spatial_anchor_map_and_namespace_isolation()` to prefix environmental state strings with their unique LocationID (`LOC102_VERDANT_ARBORETUM` vs `LOC505_STATIC_SYMBIOTIC_VAULT`), and updated `set_protagonist_location_authoritative()` to vacate all non-current locations matching `LOWER(status) LIKE '%%occupied by protagonist%%'` and decouple old spatial coordinates in `spatial_anchor_map`.
  - **Cross-Coordinate Purge of `scheduled_world_events` Referencing `'Rival's Sphere'` or `'Vault'` (Including Event `#212` `'Hydraulic Slurry Spray'`)**: Updated `detect_and_reconcile_prevented_or_resolved_world_events()`, `evaluate_and_reconcile_environmental_epoch_state_lock()`, and `reconcile_environmental_epoch_transition_and_state_lock()` to purge all `scheduled_world_events` referencing `'Rival's Sphere'`, `'Vault'` / `'The Rival's Vault'`, `'Service Access Corridor'`, or `'Hydraulic Slurry Spray'` (Event `#212`).
  - **Addressed Analysis Invariants Registration**: Registered `sys_inv_spatial_anchor_map_and_location_id_namespaced_environmental_states` and `sys_inv_spatial_anchor_validation_and_cross_coordinate_world_event_purge` in `CODEBASE_ADDRESSED_ANALYSIS_ITEMS`.

---

## 2026-11-29 (Session #31)
- **Date**: `2026-11-29T16:24:00 UTC` (Analysis Specification Timestamp: `2026-11-29T16:13:41 UTC`)
- **EternalFiction.py SHA-256**: `09a3c5befbdd1527abc495a8cc33062d931b95dbc9378e5e4d637e99cd3d1893` (`51,630` lines · `2,818,959` bytes · built upon `v2026.11.28.20+sha256:3ef3c8868deb`)
- **Changes**:
  - **Fix Silent Exception in `CampaignDatabase` Reconcilers & Preserve `VERDANT_ARBORETUM` on Movement**: Added `get_world_state_map()`, `get_locations()`, `get_people()`, `get_items()`, and `get_protagonist_name()` to `CampaignDatabase`, added `campaign_id: Optional[int] = None` support to `get_recent_turns()`, ran movement/epoch reconcilers at the start of `export_full_state()`, and updated `set_protagonist_location_authoritative()` so its `ON DUPLICATE KEY UPDATE` preserves `'VERDANT_ARBORETUM'` instead of overwriting it back to `'Occupied by Protagonist'`.
  - **Mandatory Post-Narrative Location Transformation Commit (`locations.status = 'VERDANT_ARBORETUM'` & Glass-Shard Suspension Preservation)**: Immediately updates `locations` for `'Transit Hub - Teleporter Aperture'` to `status = 'VERDANT_ARBORETUM'` and replaces `'permanent, static tomb'` / `'funeral hum'` descriptions with the `'emerald forest'` & Symbiotic Arboretum canon while preserving static `'glass-shard suspension'` as an atmospheric tension element without reverting to the concussive events that created it.
  - **Requirement-Asset Mapping & Ghost-Intent Validation Layer (`Botanical Infusion Kit`, Thermal Sensor Array, & `Absolute Predatory Zenith` Constant)**: Added `evaluate_requirement_asset_mapping_and_ghost_intent_gate()` to materialize `'Botanical Infusion Kit'` (`status = 'Failed/Withered'`, `holder_or_location = 'Transit Hub - Teleporter Aperture'`) in `items`, register `'Transit Hub Thermal Sensor Array'` (`thermal_detection_limit_kelvin = 310.15`, `absolute_predatory_zenith_threshold = 95.0`, `botanical_infusion_viable_below = 85.0`) in `equipment_devices`, set `absolute_predatory_zenith_thermal_constant = '95.0'` in `world_state`, and synchronize Elena's post-extraction state outside the vacated artificial womb under `'Synchronized Hunt'` pressure.
  - **Addressed Analysis Invariants Registration**: Registered `sys_inv_mandatory_post_narrative_location_transformation_commit_and_epoch_lock` and `sys_inv_requirement_asset_mapping_and_ghost_intent_validation_layer` in `CODEBASE_ADDRESSED_ANALYSIS_ITEMS`.

---

## 2026-11-29 (Session #30)
- **Date**: `2026-11-29T15:58:00 UTC` (Analysis Specification Timestamp: `2026-11-29T15:51:49 UTC`)
- **EternalFiction.py SHA-256**: `3ef3c8868deb70e90e0e9ef93d8f9cd5cfee1930a3571e6bbfa6e6fd09605c4f` (`51,230` lines · `2,794,845` bytes · built upon `v2026.11.28.20+sha256:d09c638d5471`)
- **Changes**:
  - **Environmental Epoch State-Lock (`Horror/Industrial -> Verdant Greenery / Symbiotic Arboretum`)**: Added `VERDANT_HARMONY_EPOCH_TRANSITION_REGEX`, `CATACLYSM_EPOCH_BREACH_OVERRIDE_REGEX`, `evaluate_and_reconcile_environmental_epoch_state_lock()`, and `CampaignDatabase.reconcile_environmental_epoch_transition_and_state_lock()` to lock environmental transitions from `'Horror/Industrial'` to `'Verdant/Harmony'` (`environmental_epoch_state_lock = 'VERDANT_SYMBIOTIC_ARBORETUM_LOCKED'`) and prohibit narrative regression back to `'biological concrete tomb'` or `'fused horrors'` unless an explicit `Cataclysm Event` is triggered.
  - **Transit Hub & Aurelian Sector `world_state` and `locations` Synchronization**: Synchronizes `world_state` (`transit_hub_atmospheric_state = 'VERDANT_AETHELGARD_FOREST'`, `transit_hub_status = 'SYMBIOTIC_ARBORETUM'`, `aurelian_sector_status = 'STABILIZED_HARMONY_PHOTOSYNTHETIC_ECOSYSTEM'`, `scenario_stage = 'Stabilized Harmony'`) and updates `locations` rows for `Transit Hub - Teleporter Aperture` to `'Verdant Greenery (Symbiotic Arboretum)'` (`'Occupied by Protagonist — Verdant Greenery (Symbiotic Arboretum)'` when occupied).
  - **Epoch-Transition Cascade Purge of Stale `situational_needs` & Horror `scheduled_world_events`**: Automatically purges obsolete prior-epoch `situational_needs` (`'Heat Signature Management'`, `'Crystalline Lattices'`, `'calcified floors'`) and incompatible horror-epoch `scheduled_world_events` (such as ID `211` `'raw meat and bile'` / `'liquefy geometry'`) from MariaDB across pre-prompt assembly, post-turn reconciliation, and `/analysis`.
  - **Addressed Analysis Invariants Registration**: Registered `sys_inv_environmental_epoch_state_lock_and_verdant_arboretum_synchronization` and `sys_inv_epoch_transition_cascade_purge_of_stale_situational_needs_and_world_events` in `CODEBASE_ADDRESSED_ANALYSIS_ITEMS`.

---

## 2026-11-29 (Session #29)
- **Date**: `2026-11-29T15:39:00 UTC` (Analysis Specification Timestamp: `2026-11-29T14:35:32 UTC`)
- **EternalFiction.py SHA-256**: `d09c638d5471a04e809c076416b2323c3aa055b8ccccf767b708e7750186c07a` (`50,589` lines · `2,758,916` bytes · built upon `v2026.11.28.20+sha256:d29a872d4995`)
- **Changes**:
  - **5-Turn Movement Vector Lock (`MOVEMENT_VECTOR_LOCK_WINDOW_TURNS = 5`) & Mandatory Immediate DB Commit on Narrative Arrival**: Added `resolve_canonical_destination_location()`, `detect_reverse_direction_movement_intent()`, `evaluate_and_enforce_movement_vector_lock()`, and `CampaignDatabase.reconcile_movement_vector_lock_and_immediate_arrival()` to immediately commit narrative arrivals (such as `'Transit Hub - Teleporter Aperture'` from `'Vespera\'s Sanctuary - Velvet Workbench'`) across `people.location`, `people.anchor_location`, `locations` (`'Occupied by Protagonist'` vs. `'Visited / Vacated'`), `world_state.current_location`, and `spatial_registry`, while blocking location rubber-banding back to the previous anchor for 5 turns unless explicit reverse-direction intent (`"go back"`, `"return to"`) is detected in `player_input`.
  - **Destination-Aware Transit & Scene Milestone Reset (`transit_arrival_vesperas_sanctuary`)**: Updated `SCENE_MILESTONE_DEFINITIONS["transit_arrival_vesperas_sanctuary"]`, `format_scene_milestones_prompt_block()`, and `evaluate_and_complete_transit_target_state()` so that stationary locks for `Vespera's Sanctuary - Velvet Workbench` only apply while Vespera's Sanctuary is the active destination and automatically yield whenever the party travels to a new destination such as `'Transit Hub - Teleporter Aperture'`.
  - **Authoritative `verification_delta` Bio-Need Sanitizer & `libido=0` Relief Prompt Alignment**: Updated `generate_turn_or_research()` and `sync_turn_to_db()` system instructions to specify `libido=0` (instead of legacy `libido=10`) upon sexual relief, and added `sanitize_verification_delta_against_authoritative_state()` in `reconcile_hud_clock_and_needs()` so `deltas.verification_delta` never logs phantom `libido=10` or regressed location strings when authoritative `bio_needs.libido == 0` (`'Relieved (0/100)'`).
  - **Concise 3-Part Robotic Octopus Diagnostic Summary**: Added `clean_verbose_slice_dump_from_introspection()` and `synthesize_concise_robotic_octopus_summary()`, and updated `run_deep_game_analysis()` and `handle_analysis_turn()` so the Robotic Octopus in `/analysis` never dumps raw `Inspected MariaDB & harness slices [...]` inventory counts and instead delivers a concise 3-part summary (`Problem`, `Looked at`, `Fix`).
  - **Addressed Analysis Invariants Registration**: Registered `sys_inv_movement_vector_lock_and_mandatory_immediate_arrival_db_commit` and `sys_inv_verification_delta_authoritative_state_sanitizer_and_concise_octopus_summary` in `CODEBASE_ADDRESSED_ANALYSIS_ITEMS`.

---

## 2026-11-29 (Session #28)
- **Date**: `2026-11-29T14:06:00 UTC` (Analysis Specification Timestamp: `2026-11-29T13:49:36 UTC`)
- **EternalFiction.py SHA-256**: `d29a872d499515121cd5af646af51484550e19c348660f917bc6679a0943ac43` (`49,822` lines · `2,718,569` bytes · built upon `v2026.11.28.20+sha256:1429d75d61d9`)
- **Changes**:
  - **Deterministic Scheduled World Event Lifecycle State Machine (`SCHEDULED -> ACTIVE -> RESOLVED / EXPIRED / PREVENTED`) & Atomic Purge**: Added `SCHEDULED_EVENT_TERMINAL_STATUSES`, `extract_prevented_or_resolved_world_event_ids_from_text()`, `detect_and_reconcile_prevented_or_resolved_world_events()`, and `CampaignDatabase.reconcile_and_purge_prevented_or_resolved_scheduled_world_events()` to atomically transition and delete prevented, resolved, archived, or invalidated world events (including explicit event IDs such as ID `211` and ID `212`) from MariaDB `scheduled_world_events` and `world_state`.
  - **Single Source of Truth (SSoT) Alignment Between `/worldevents` and `/analysis`**: Exposed `"scheduled_world_events"` inside the `events_and_timers` slice of `build_analysis_full_data_catalog()` (with domain aliases `"scheduled_world_events"`, `"worldevents"`, `"world_events"`), updated `CampaignDatabase.get_scheduled_world_events()` to automatically purge terminal or expired rows before returning the active schedule, and upgraded `/worldevents delete <id1> [id2 ...]` to support multi-ID deletion with accurate MariaDB deleted row counts.
  - **Bio-Need Precision Alignment (`libido=10` vs. `'Relieved (0/100)'`)**: Added `align_bio_need_precision_with_world_state_status()` and passed live `world_state` into `reconcile_deterministic_biological_resolution_hooks()` so that when `world_state.libido_status` (or `mortimer_libido`) reports `'Relieved (0/100)'` without a new arousal trigger, residual `biological_needs.libido` drift (`<= 15`, such as `10`) is deterministically clamped to `0`.
  - **Dichotomous Environmental Layering (Localized Sanctuary Bubble vs. External Aurelian Sector Hazard Reality) & Sanguine Ichor Drag**: Added `reconcile_dichotomous_environmental_layering_and_fluid_drag()` to partition internal sanctuary coordinates (`Vespera's Sanctuary` / `Sanctuary Bubble` — `100%` containment integrity, `0 ppm` toxicity) from the external Aurelian Sector industrial hazard state (`[LOC_HAZARD: SANGUINE_ICHOR_SATURATION]`) and enforce a deterministic `0.55x` movement speed multiplier (`[MOVEMENT_MODIFIER: 0.55x_VISCOSITY_DRAG]`) whenever physical locomotion traverses ichor-flooded industrial corridors.
  - **Addressed Analysis Invariants Registration**: Registered `sys_inv_deterministic_event_lifecycle_state_machine_and_atomic_purge` and `sys_inv_bio_need_precision_alignment_and_dichotomous_sanctuary_layering` in `CODEBASE_ADDRESSED_ANALYSIS_ITEMS`.

---

## 2026-11-29 (Session #27)
- **Date**: `2026-11-29T12:45:00 UTC` (Analysis Specification Timestamp: `2026-11-29T12:34:21 UTC`)
- **EternalFiction.py SHA-256**: `1429d75d61d9` (Runtime Version Hash: `v2026.11.28.20+sha256:1429d75d61d9`, built upon `v2026.11.28.20+sha256:dde2380e4d59`)
- **Changes**:
  - **Minimum Viable Duration Floor (`>= 4.0h`) for Restful Sleep**: Implemented `MIN_RESTFUL_SLEEP_DURATION_HOURS = 4.0`, `DEFAULT_RESTFUL_SLEEP_DURATION_HOURS = 8.0`, and `reconcile_restful_sleep_temporal_floor_and_lifecycle_anchor()` so that restful sleep turns cannot resolve in a 3-minute (`0.05h`) micro-tick; un-interrupted restful sleep enforces at least `4.0h` (default `8.0h`) of elapsed clock time, while interrupted sleep (< `4.0h`) remains `'Ongoing'` in `ongoing_actions` with partial energy recovery.
  - **Mandatory Biological State-Anchor & `BiologicalLifecycleRecord` Instantiation**: Synchronously instantiates an `ongoing_actions` sleep anchor (`action_key = 'sleeping'`) and upserts a `BiologicalLifecycleRecord` (`lifecycle_stage = 'Restful Sleep'`) whenever player input or narrative initiates sleep, applying full recovery (`energy = 100`, `sleep_debt = 0.0`, `fatigue = 0`) upon completion.
  - **`BASE_DIRECTORY` (`~/.EternalFiction`) & Timestamped `/analysis export` Pathing**: Added `DEFAULT_BASE_DIRECTORY = "~/.EternalFiction"`, `BASE_DIRECTORY`, `get_base_directory()`, and `build_analysis_export_filepath()` so `/analysis export` writes to `BASE_DIRECTORY/analysis/analysis_{datetimeStamp}.md` by default and automatically creates the directory if missing.
  - **Clean `/analysis` Markdown Export**: Removed the verbose Section 3 (`Outdated Prior-Version Analysis Turns`) block from `export_analysis_feedback_markdown()` so exported specification files only contain active current-version findings and patch instructions.

---

## 2026-11-29 (Session #26)
- **Date**: `2026-11-29T10:25:00 UTC` (Analysis Specification Timestamp: `2026-11-29T10:13:53 UTC`)
- **EternalFiction.py SHA-256**: `dde2380e4d59` (Runtime Version Hash: `v2026.11.28.20+sha256:dde2380e4d59`, built upon `v2026.11.28.20+sha256:6534986b2ab3`)
- **Changes**:
  - **`/screenplay` Multi-Line Narrative & TTS Stitching**: Fixed `ensure_screenplay_director_narrative()` so it never returns early when the LLM populates `director_narrative` with only a single opening stage line while placing the remaining scene dialogue and action beats inside `actor_performances`, `dialogue_lines`, `cast_actions`, or `scene_beats`; deterministically stitches all unrepresented `[VOICE: Speaker] "Dialogue"` and action lines into the final narrative and TTS script.
  - **Unescaped Inner-Dialogue Quote JSON Recovery**: Added `_repair_unescaped_inner_json_quotes()` and fallback multi-line prose recovery in `_coerce_screenplay_scene_turn_outcome()` so unescaped double quotes inside LLM-generated screenplay dialogue lines never truncate the JSON payload after the first line.
  - **Multi-Segment TTS Batch Compilation Verification**: Updated `AudioSceneDirector.play_narrative_and_compile_tts()` to verify that every `[VOICE: ...]` segment across a multi-line screenplay turn is compiled and queued before playback begins.

---

## 2026-11-29 (Session #25)
- **Date**: `2026-11-29T09:45:00 UTC`
- **EternalFiction.py SHA-256**: `6534986b2ab3` (Runtime Version Hash: `v2026.11.28.20+sha256:6534986b2ab3`, built upon `v2026.11.28.20+sha256:38da9807b003`)
- **Changes**:
  - **`/analysis`-Driven One-Time Fix Lifetime Registry & Retirement Engine**: Added `ONE_TIME_FIX_LIFETIME_REGISTRY`, `evaluate_one_time_fix_lifetimes_from_analysis()`, and `CampaignDatabase.retire_expired_one_time_fixes()` to evaluate historical Campaign #6 one-time overrides (from Sessions #17, #19, #20, #21, #22, and #23) against `/analysis` version progression, world clock elapsed hours, `[ADDRESSED]` invariants, and active query focus.
  - **Automatic Retirement of Expired One-Time Overrides**: Removed hardcoded `campaign_id == 6` startup SQL mutations and multi-turn historical backfills once their `/analysis` lifetime passed, pruning residual one-time `world_state` override keys without resetting live biological meters.
  - **`AudioSceneDirector` Type Annotation Fix**: Imported `Callable` from `typing` at the top level of `EternalFiction.py` to resolve `NameError: name 'Callable' is not defined` on `on_narrative_and_tts_dispatched: Optional[Callable[[], None]] = None`.

---

## 2026-11-29 (Session #24)
- **Date**: `2026-11-29T09:15:00 UTC` (Analysis Specification Timestamp: `2026-11-29T09:26:03 UTC`)
- **EternalFiction.py SHA-256**: `38da9807b003` (Runtime Version Hash: `v2026.11.28.20+sha256:38da9807b003`)
- **Changes**:
  - **Sequential-Primary / Parallel-Secondary Turn Pipeline**: Restructured turn execution so Primary Narrative Output and TTS Audio Compilation/Dispatch execute sequentially on the main thread **before** spawning `EternalFictionPostNarrativeSync` and activating `BackgroundTurnOutputInterceptor`, preventing stdout/audio deadlocks in both standard gameplay and `/screenplay`.
  - **Fail-Safe `BackgroundTurnOutputInterceptor.force_flush()` & 30s Watchdog Timer**: Added a fail-safe `force_flush()` method, a 30-second daemon watchdog timer, `try...finally` guarantees, and a unified `TURN_END` signal (`emit_turn_end()`) so buffered console output can never be stranded if a background state-sync thread hangs or exits early.
  - **Explicit `ScreenplaySceneTurnOutcome` Schema-Hint Branch in `_execute_ollama_call()`**: Prevented `/screenplay` turns on self-hosted Ollama models from falling through to the `CampaignStatePayload` JSON schema hint, and added `_coerce_screenplay_scene_turn_outcome()` so screenplay dialogue and TTS are never dropped on schema mismatch.

---

## 2026-11-29 (Session #23)
- **Date**: `2026-11-29T08:55:00 UTC` (Analysis Specification Timestamp: `2026-11-29T01:55:31 UTC`)
- **EternalFiction.py SHA-256**: `62e425837e2c` (Runtime Version Hash: `v2026.11.28.20+sha256:62e425837e2c`, built upon `v2026.11.28.20+sha256:dc7290e865fb`)
- **Changes**:
  - **Edge-Triggered Consumable `STATE_CHANGE_EVENT` Queue & 1-Turn TTL Pruning**: Added `is_state_change_event_consumed()`, `consume_and_prune_transient_state_change_events()`, and `CampaignDatabase.consume_and_prune_transient_state_change_events()` to transition Layer-2 completion anchors (`ARRIVAL_COMPLETED`) from level-triggered state observers to edge-triggered consumable signals (`Detect -> Dispatch -> Consume`), scrubbing transient `STATE_CHANGE_EVENT: ARRIVAL_COMPLETED` banners from `locations.status`, `world_state`, and `ongoing_actions` after 1 turn of visibility.
  - **`/analysis` Addressed Items Registry & Semantic Concept-Cluster Anti-Repeat Engine**: Added `CODEBASE_ADDRESSED_ANALYSIS_ITEMS`, `ANALYSIS_PROBLEM_CONCEPT_CLUSTERS`, `is_analysis_item_already_addressed()`, and `/analysis addressed` / `/analysis address <id|keyword>` / `/analysis unaddress <id>` commands so resolved architectural recommendations are filtered out as `[ADDRESSED]` instead of repeating in subsequent `/analysis` reports.
  - **Method Signature Compatibility Fixes**: Added `active_only: bool = True` keyword support to `CampaignDatabase.get_scene_milestones()` (fixing the `[Offline Local Digest]` startup crash) and `filter_addressed: bool = True` keyword support to `infer_broader_problem_category_and_systematic_fixes()`.

---

## 2026-11-29 (Session #22)
- **Date**: `2026-11-29T08:15:00 UTC` (Analysis Specification Timestamp: `2026-11-29T00:30:47 UTC`)
- **EternalFiction.py SHA-256**: `dc7290e865fb` (Runtime Version Hash: `v2026.11.28.20+sha256:dc7290e865fb`, built upon `v2026.11.28.20+sha256:c183da507357`)
- **Changes**:
  - **Symmetric Pre-Turn & Post-Turn Deterministic Entity Containment Extraction & Vessel Vacating Reconciler**: Added `reconcile_entity_containment_extraction_and_vessel_state()` and `CampaignDatabase.reconcile_entity_containment_extraction()` to deterministically detect when a character (e.g., Elena) exits a containment vessel (e.g., the Artificial Womb / Birthing Pod) and atomically update `people` (setting free co-located status), `items` (marking the vessel `EMPTY / VACATED`), `locations`, `ongoing_actions`, `world_state`, and `scene_milestones`.
  - **Anti-Regression Containment Prompt Lock**: Added `format_entity_containment_extraction_lock_block()` emitting `[STATE_LOCK: ENTITY_EXTRACTED_FROM_CONTAINMENT]` and scrubbing stale "still inside the artificial womb" phrases from rolling short-term context so subsequent narratives never regress extracted characters back inside vacated vessels.
  - **Resilient Field-by-Field Coercion for `DeepGameAnalysisOutcome`**: Added `_coerce_deep_game_analysis_outcome()` and live-catalog fallback enrichment so `/analysis` passes on local Ollama models never fail when partial JSON keys are returned.

---

## 2026-11-28 (Session #21)
- **Date**: `2026-11-29T07:30:00 UTC`
- **EternalFiction.py SHA-256**: `c183da507357` (Runtime Version Hash: `v2026.11.28.20+sha256:c183da507357`, built upon `v2026.11.28.20+sha256:df2df91ac9de`)
- **Changes**:
  - **Deterministic Biological Resolution Hooks**: Added `HIGH_CONFIDENCE_LIBIDO_SATISFACTION_MARKERS` and `reconcile_deterministic_biological_resolution_hooks()` to guarantee that explicit intimacy/climax/release narratives or player directives deterministically reset `biological_needs.libido = 0` even when the LLM's structured `BioNeedsUpdate` JSON omits the delta.
  - **Single Source of Truth (SSoT) Bio-Metric Synchronization**: Enforced bidirectional consistency between `world_state` status strings (`'Mortimer Libido (Relieved)'` / `libido_status = 'Relieved (0/100)'`) and numeric `biological_needs` columns (`libido = 0`), plus `[STATE_LOCK: POST_RESOLUTION_BIO_STATE_LOCK]` to suppress stale `[CRITICAL: LIBIDO AT 100/100]` hallucinations after relief.

---

## 2026-11-28 (Session #20)
- **Date**: `2026-11-29T06:45:00 UTC`
- **EternalFiction.py SHA-256**: `df2df91ac9de` (Runtime Version Hash: `v2026.11.28.20+sha256:df2df91ac9de`, built upon `v2026.11.28.20+sha256:d5363fd340d6`)
- **Changes**:
  - **Atomic Spatial Transition Wrapper**: Added `execute_atomic_spatial_arrival_transition()` and `CampaignDatabase.unify_spatial_state_on_arrival()` to atomically synchronize `world_state.current_location`, `people.location` (keyed by `character_uid`), carried `items` (e.g., `Tactical Flashlight`), `locations.current_status` (`'Occupied by Protagonist'`), and `spatial_registry` in a single database transaction upon reaching a destination (such as `Vespera's Sanctuary - Velvet Workbench`).
  - **Post-Arrival Stationary Lock**: Added `format_post_arrival_stationary_lock_block()` emitting `[STATE_LOCK: POST_ARRIVAL_STATIONARY_MODE]` once an arrival transition completes so the narrator does not re-narrate arriving at the same room on subsequent turns.

---

## 2026-11-28 (Session #19)
- **Date**: `2026-11-29T05:50:00 UTC`
- **EternalFiction.py SHA-256**: `d5363fd340d6` (Runtime Version Hash: `v2026.11.28.20+sha256:d5363fd340d6`, built upon `v2026.11.28.20+sha256:6b21a4e91c11`)
- **Changes**:
  - **Deterministic World State Epoch & Campaign Briefing Promotion Engine**: Added `evaluate_and_promote_world_state_epoch()` and `CampaignDatabase.reconcile_world_state_epoch_and_briefing()` to detect campaign-level milestones (such as the demise/recycling of the primary antagonist and the photosynthetic transformation of the station) and promote them directly into `campaigns.world_setting`, `campaigns.antagonist_status = 'DECEASED'`, `campaign_epochs`, and `scene_milestones`.
  - **Epoch-Synchronized Startup Recap**: Updated `generate_startup_recap()` to reconcile epoch transitions before generating `[CAMPAIGN CONTEXT BRIEFING]`, forcing `hostilities_on = False` when the primary antagonist is deceased/defeated and injecting recent turn history so startup briefings never regress to pre-victory premises.
  - **`/analysis` Application Version Detection & Multi-Turn Consolidation**: Added `compute_current_application_version()` (`v2026.11.28.20+sha256:<12-char-hash>`) and `consolidate_all_analysis_notes()` to automatically mark prior-version `/analysis` notes as `[OUTDATED]` whenever `EternalFiction.py` changes and de-interleave immediate vs. systematic recommendations across active turns.

---

## 2026-11-28 (Session #18)
- **Date**: `2026-11-29T04:40:00 UTC`
- **EternalFiction.py SHA-256**: `6b21a4e91c11` (Runtime Version Hash: `v2026.11.28.20+sha256:6b21a4e91c11`, built upon `v2026.11.28.17+sha256:111122223333`)
- **Changes**:
  - **Deterministic Target-State Completion Matrix for Transits**: Extended `ongoing_actions` with explicit `target_state`, `completion_trigger`, and `distance_remaining` tracking (`evaluate_transit_target_state_completion()`) to prevent "Zeno's Paradox" asymptotic transit loops where a character travels toward a destination across many turns without ever arriving.
  - **Cross-Table Location Desync Healer**: Automatically heals mismatches between `locations.current_status` (`'Occupied by Protagonist'`), `people.location`, and `world_state.current_location` before prompt assembly, purging completed transits from `ongoing_actions` and injecting `[STATE_CHANGE_EVENT: ARRIVAL_COMPLETED]`.

---

## 2026-11-28 (Session #17)
- **Date**: `2026-11-29T03:55:00 UTC`
- **EternalFiction.py SHA-256**: `111122223333` (Runtime Version Hash: `v2026.11.28.17+sha256:111122223333`)
- **Changes**:
  - **Persistent Scene Milestones & Plot-Beat Exhaustion Table**: Added the MariaDB `scene_milestones` table (`campaign_id`, `milestone_key`, `milestone_label`, `recorded_turn`, `is_active`, `state_effects_json`) and `evaluate_and_record_turn_scene_milestones()` to record one-shot scene events, deus ex machina beats (such as an antagonist slipping on a banana peel), and restraint releases (`restraints_status = OPEN`).
  - **Completed Milestones Prompt Prohibition Block**: Added `format_completed_scene_milestones_prohibition_block()` to inject an explicit prohibition list into the Game Master prompt so exhausted plot beats and broken restraints cannot re-fire on consecutive turns unless an explicit reset trigger occurs.

---

## 2026-11-28 (Sessions #15 & #16)
- **Date**: `2026-11-29T03:30:00 UTC`
- **EternalFiction.py SHA-256**: `Pre-v2026.11.28.17 intermediate build` (preceding `compute_current_application_version()` self-hash stamping)
- **Changes**:
  - **Multi-Iteration `/analysis` Deep Examination Engine (Up to 25 Passes)**: Added `ANALYSIS_AVAILABLE_DATA_DOMAINS`, `build_analysis_full_data_catalog()`, and `select_analysis_iteration_data_slices()` so `/analysis` can iteratively examine all 9 database and harness slices across up to 25 reasoning passes per query until `continue_examination = False`.
  - **Systematic Category-Wide Architectural Fix Synthesis**: Added `infer_broader_problem_category_and_systematic_fixes()` and `synthesize_systematic_category_analysis()` so `/analysis` pairs every immediate bug fix with broader problem-category root-cause invariants.

---

## 2026-11-28 (Session #14)
- **Date**: `2026-11-29T03:22:00 UTC`
- **EternalFiction.py SHA-256**: `Pre-v2026.11.28.17 intermediate build`
- **Changes**:
  - **Capacity-Normalized Ticker Scaling for Equipped Air Filters**: Added `resolve_equipped_air_filter_capacity()` and `scale_situational_need_increment_by_capacity()` so `situational_needs` saturation increments divide by the effective capacity multiplier of equipped filtration gear (`delta = base_increment / filter_capacity`, e.g., `5x` slower saturation with a `5x` industrial respirator).
  - **Retroactive Upgrade Rescaling & Warning Gate**: Retroactively normalizes unscaled saturation rows when a player upgrades filtration capacity mid-campaign and gates `[CRITICAL: AIR FILTRATION]` HUD warnings on capacity-adjusted thresholds.

---

## 2026-11-28 (Session #13)
- **Date**: `2026-11-29T03:18:00 UTC`
- **EternalFiction.py SHA-256**: `Pre-v2026.11.28.17 intermediate build`
- **Changes**:
  - **Ongoing Action Target-State Auto-Completion for Sleep**: Updated `reconcile_turn_ongoing_actions()` so `action_key == 'sleeping'` automatically transitions to `status = 'Completed'` and is removed from the active processing queue as soon as `bio_needs.energy >= 100` or wake-up narrative occurs.
  - **Asynchronous Post-Narrative Pipeline Overlap**: Added `EternalFictionPostNarrativeSync` and `BackgroundTurnOutputInterceptor` so database state synchronization, world event ticks, and autonomous NPC turns can run without blocking narrative presentation.

---

## 2026-11-28 (Session #12)
- **Date**: `2026-11-29T03:15:00 UTC`
- **EternalFiction.py SHA-256**: `Pre-v2026.11.28.17 intermediate build`
- **Changes**:
  - **Declarative Task-Role LLM Routing Table**: Added `TASK_MODEL_ROUTING_TABLE` and `resolve_model_for_task_type()` to route `world_event*`, `sync*`, `state_sync*`, and `audit*` tasks to `active_model_routing['sync']` instead of the heavyweight primary narrative model, automatically normalizing bare `'latest'` model tags and keeping `/analysis` `SCREEN 6 [LLM ROUTER]` synchronized with `active_model_routing`.

---

## 2026-11-28 (Session #11)
- **Date**: `2026-11-29T03:12:00 UTC`
- **EternalFiction.py SHA-256**: `Pre-v2026.11.28.17 intermediate build`
- **Changes**:
  - **Resolution-First Priority for Explicit Biological Need Directives**: Added `detect_explicit_bio_need_player_directive()` and `build_resolution_first_bio_need_directive()` so player commands explicitly addressing biological needs (Libido, Bladder, Solids, Hunger, Thirst) resolve at the very start of the narrative turn ahead of ambient environmental hazards and guarantee a corresponding `BioNeedsUpdate` payload.

---

## 2026-11-28 (Session #10)
- **Date**: `2026-11-29T03:10:00 UTC`
- **EternalFiction.py SHA-256**: `Pre-v2026.11.28.17 intermediate build`
- **Changes**:
  - **Explicit Mutable State Backing for Narrative Locks & Emergency Breaches**: Added `detect_and_apply_deterministic_breach_action()` so pulling an emergency lever or breaching a biological concrete seal deterministically forces `[Location: Stabilization Ward] -> [Status: BREACHED]`, terminates the Sarcophagus confinement loop, creates missing destination location rows if needed, and transitions protagonist coordinates.

---

## 2026-11-28 (Session #9)
- **Date**: `2026-11-29T03:08:00 UTC`
- **EternalFiction.py SHA-256**: `Pre-v2026.11.28.17 intermediate build`
- **Changes**:
  - **Unified Simulation-Tier Gate (`SLOWED_INTERVAL = 10`) & State-Sync Actor Pruning**: Enforced `slowed_npc_turn_interval` (`/npcs interval [N]`, default `10`) across both autonomous NPC turn execution and post-turn State Sync actor rosters so non-due Slowed NPCs and Hibernating NPCs consume zero LLM processing unless co-located or mentioned on-screen, and added granular `{Sync, Events, NPCs [due/Slowed skipped/Hib skipped]}` timing telemetry.

---

## 2026-11-28 (Sessions #1–#8 — Core 33-Subsystem Engine Expansion)
- **Date**: `2026-11-29T03:06:00 UTC`
- **EternalFiction.py SHA-256**: `Pre-v2026.11.28.17 subsystem expansion builds` (`13,072` lines -> `37,006` lines)
- **Changes**:
  - **SUB-01 to SUB-06 (Continuity, Economy, Presence, Weather, Tasks & Audit Exports)**: Added Last NPC Speaker Continuity (`extract_last_npc_speaker`), Multi-Currency Financial Ledger with monthly compound interest/APR accrual (`/money`), Co-Located Scene Presence & Hidden NPC Stealth DC resolution (`/presence`), Weather & Horizon Observability (`/weather`), Timed Player Tasks with `Completed_Early` bonuses (`/tasks`), and deduplicated Compact JSON & Freetext Audit Exports (`/audit export`).
  - **SUB-07 to SUB-15 (Antagonist Routing, Timeloops, Bio-Chemistry, Calendars, Ecology, Vehicles & Import Security)**: Added Antagonist Focus, Succession & Dedicated Minor Antagonist LLM Routing (`minor_antagonist_model`), Replayable PCs (`/campaigns replay`), Rewindable Worlds & Timeloop Archetypes (`Groundhog Day`, `The Endless Eight`, `The Forgotten City` with covert loop-aware NPCs and Quantum Observer Divergence via `/rewind`), Deterministic Caffeine Half-Life & Event-Driven Libido Tracking (`SUB-10`), `/campaigns` Scenario Summary, Multi-Calendar Dates with Player-Only Clock Advancement Gate (`SUB-12`), Organic Growth/Rot/Tree Collapse (`/ecology`), Location Coordinate Graph with Vehicle Movement & Sinking/Flooding (`/map`), and World Import/Export with Prompt-Injection Defense (`/world`).
  - **SUB-16 to SUB-25 (`/screenplay`, `/analysis`, Plans, Lifecycles, Faction Security, Associative Memory Graph, Equipment, Character UIDs, Bladder/Solids & Hygiene)**: Added Interactive Multiverse Movie Set Director (`/screenplay` with individual actor dismissal via `/dismiss`), Interactive `/analysis` Robotic Octopus Workstation Pseudoworld, Explicit Self & NPC Plans Registry (`/plans`), Biological Lifecycles & Proportional Calendar Scaling (`/lifecycle`), Faction Security Escalation, Spy/Tech Intel & Extreme Arsenal/Relocation (`/security`), Associative Memory Graph with `P(activate) = w²` Stochastic Edge Activation & Dream Replay (`/memories`), Equipment & Device Activation State Machine (`/equipment`), Character Identity Resolution Table with Unique `character_uid` & TTS Voice Continuity (`/characters`, `/whois`), Bladder & Solids Split with Over-100 Willpower vs. Dramatic Involuntary Crisis (`/needs`), and Deterministic Surface Contaminants with Subjective One-Word Hygiene & Open-Wound Septic Infection (`/hygiene`).
  - **SUB-26 to SUB-33 (Ongoing Actions, Swarm Hibernation, Simultaneous Occurrences, Grace Period & Gemma-Safe Thinking, Telemetry, Timed Conditions, Tactical Reflexes & 4-Tier Dynamic Difficulty)**: Added Continuous Ongoing Action & Multitasking Continuity Engine (`/actions`, `/ongoing`), NPC Hibernation & Collective Swarm Decision Engine (`/hibernate`, `/groups`, `/swarm`), Simultaneous Narrative Resolution of NPC & World Event Actions (`SUB-28`), Optional Antagonist Establishment, Difficulty-Gated Grace Period, Hostility Trigger Confirmation & Gemma-Safe `<think>...</think>` Thinking Engine (`SUB-29`), Persistent Turn Resolution Timing Telemetry, Clean `[Present: Name1, Name2]` HUD Banner & Multi-Category Alphabetical `/help` Catalog (`SUB-30`), Generalized Event & Timed Condition Lifecycle with Bounded Turn-Age `[MODULE: CHRONOS]` Display, Stacking Stochastic Recovery & `/fix loop|settle|seal|tremors` (`SUB-31`), Pre-Outcome Reflexes, Training & 4-Tier Tactical Preparedness Contingency Engine (`/tactics`, `/prepare`, `/reflexes`, `SUB-32`), and 4-Tier Dynamic Difficulty & Live Mid-Game Difficulty Switching Engine (`Story`, `Standard`, `Brutal`, `Hardcore` via `/difficulty`, `SUB-33`).

---

## 2026-11-28 (Baseline Original Import — Pre-App Development Interface)
- **Date**: `2026-11-29T03:05:00 UTC`
- **EternalFiction.py SHA-256**: `1558da4b1acc68be0bb2969cb0315cc05ad4dfa0b0e3b97db320b7d9d99dec05` (`13,072` lines · `693,792` bytes · archived at `/public/assets/aistudio/EternalFiction_1558da4b.py`)
- **Changes**:
  - Initial baseline `EternalFiction.py` script authored via the Google Gemini chat interface prior to migration into the AI Studio app development environment.
  - Included core MariaDB campaign persistence (`campaigns`, `people`, `locations`, `items`, `events`, `world_clock`, `biological_needs`, `situational_needs`, `world_state`), Gemini & LAN Ollama client wrappers, Pygame visual scene window, TTS voice playback (`AudioSceneDirector`), and interactive CLI command shell (`InteractiveCampaignShell`).
