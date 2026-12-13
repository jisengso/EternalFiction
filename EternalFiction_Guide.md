# EternalFiction: Setup, World & Character Creation, Playthroughs, and Complete Mechanics Guide

---

## 1. Quick Steps to Setup and Run

`EternalFiction` is a modular, class-based, MariaDB-backed, multi-campaign narrative RPG and biomedical/world simulation engine organized into 12 Systems and 55 Subsystem modules (`eternal_fiction/`), featuring a Subconscious inner-voice narrator, delta-driven `NPCOrchestrator` off-screen NPC simulation across Gemini and LAN Ollama host/model pools, a bounded cross-thread reentrant MariaDB connection pool (`BoundedMariaDBConnectionPool`), procedural audio/TTS voice synthesis, and live scene visualization. Extract `EternalFiction_Package.zip` to run the split `eternal_fiction/` package directly (`python3 -m eternal_fiction` or `python3 run_eternal_fiction.py`), or run the included `./combine_standalone.sh` shell script whenever you want to assemble a single-file standalone `EternalFiction.py`.

### Step 1: Install System & Python Dependencies

Ensure **Python 3.10+** and **MariaDB Server** are installed on your machine:

```bash
# Ubuntu / Debian
sudo apt update && sudo apt install -y mariadb-server python3-pip python3-tk ffmpeg

# Start and enable MariaDB
sudo systemctl enable --now mariadb

# Install required Python packages
pip install google-genai pymysql pydantic pygame pillow
```

### Step 2: Configure MariaDB Database Access

By default, `EternalFiction.py` connects to `127.0.0.1:3306` as user `eternal` (or your configured database user) and automatically provisions the `eternal_campaign` database and all 36 relational tables on startup. Create the database user once in MariaDB:

```sql
sudo mariadb -e "
CREATE DATABASE IF NOT EXISTS eternal_campaign CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER IF NOT EXISTS 'eternal'@'localhost' IDENTIFIED BY 'eternal_pass';
CREATE USER IF NOT EXISTS 'eternal'@'127.0.0.1' IDENTIFIED BY 'eternal_pass';
GRANT ALL PRIVILEGES ON eternal_campaign.* TO 'eternal'@'localhost';
GRANT ALL PRIVILEGES ON eternal_campaign.* TO 'eternal'@'127.0.0.1';
FLUSH PRIVILEGES;
"
```

### Step 3: Set Your Gemini API Key or LAN Ollama Host

You can run `EternalFiction.py` using Google Gemini models, local/LAN Ollama servers, or a hybrid pool of both:

```bash
# Option A: Export Gemini API Key in your shell
export GEMINI_API_KEY="your-gemini-api-key"

# Option B: Let EternalFiction create ~/.EternalFiction.json on first launch,
# or configure DB / API / LAN Ollama hosts directly in ~/.EternalFiction.json
```

Example `~/.EternalFiction.json` (automatically generated and synced via `/settingswrite`):

```json
{
  "db_host": "127.0.0.1",
  "db_port": "3306",
  "db_user": "eternal",
  "db_password": "eternal_pass",
  "db_name": "eternal_campaign",
  "mariadb": {
    "pool_size": 4
  },
  "primary_model": "gemini-2.5-pro",
  "antagonist_model": "gemini-2.5-pro",
  "minor_antagonist_model": "gemini-3.8-flash",
  "sync_model": "gemini-2.5-flash",
  "ollama_enabled": "off",
  "ollama_host": "http://127.0.0.1:11434",
  "ollama_primary_model": "llama3.3:70b",
  "ollama_antagonist_model": "llama3.3:70b",
  "ollama_minor_antagonist_model": "qwen2.5:14b",
  "ollama_sync_model": "qwen2.5:32b",
  "ollama_vision_enabled": "off",
  "ollama_image_model": "x/flux2-klein:9b",
  "ollama_tts_enabled": "off",
  "ollama_tts_model": "phonon",
  "audio": "on",
  "tts_enabled": "on",
  "vision_enabled": "on"
}
```

> **Dedicated Minor Antagonist LLM (`minor_antagonist_model` / `ollama_minor_antagonist_model`)**:
> - While the campaign's **Main Antagonist** (`camp.get("antagonist_name")`, `antagonist_brain`) uses `antagonist_model` / `ollama_antagonist_model`, all **Minor Antagonist NPCs** (secondary antagonists, rivals, hostile enforcers, henchmen, raiders, bounty hunters, etc. in `people`) route exclusively to `minor_antagonist_model` (Gemini) or `ollama_minor_antagonist_model` (LAN Ollama) so you can configure a smaller, faster model for high-throughput autonomous turn performance.
> - Configure at any time via `/ollama model minor_antagonist <model_name>`, `/settings ollama_minor_antagonist_model <model_name>`, `/settings minor_antagonist_model <model_name>`, or `/antagonist model minor <model_name>`.

> **LAN Ollama Vision (`x/flux2-klein:9b`) & Phonon TTS (`phonon`)**:
> - When `ollama_enabled` is `on` and `ollama_tts_model` is set to `phonon`, the Audio Director automatically switches to the **Gradium Phonon** voice catalog (`default`, plus 37 English Female/Male/Character voices such as `Freya`, `Zoey`, `Juniper`, `Easton`, `Micah`, `Hugh`, and 65 multilingual voices), translates any saved Gemini studio voice assignments into distinct gender-matched Phonon voices, and falls back to `default` if your installed Phonon checkpoint only bundles the default voice embedding. Run `/voice list phonon` to inspect all Phonon voices.
> - When `ollama_vision_enabled` is `on` and `ollama_image_model` is set to `x/flux2-klein:9b` (or even if an older config still says `x/flux-klein:9b`), the engine queries `/api/tags` across your configured Ollama hosts, locks exclusively onto the confirmed installed model tag (`x/flux2-klein:9b`) without falling back to uninstalled aliases, and calls `/api/generate` with `"stream": true` first so Ollama's `imagegen` runner streams NDJSON progress chunks and delivers the base64 `"image"` payload reliably.
> - **Handling `HTTP 400: image generation models are not currently supported` (Strict Self-Hosted Separation)**: Although `ollama pull x/flux2-klein:9b` downloads the model from Ollama's registry on all platforms, standard/Linux and recent Ollama server binaries explicitly reject `imagegen` capability models at runtime on `/api/generate` (Ollama's experimental MLX `imagegen` runner was only enabled in select macOS preview builds). When the engine detects this HTTP 400 response, it activates a **session circuit-breaker** (so it never hammers your Ollama server with repeated 400 requests on subsequent turns), maintains **strict separation between self-hosted and cloud resources** (never silently falling back to cloud Gemini APIs when Ollama mode is active), and supports routing scene images to a dedicated self-hosted LAN `"image_host"` in `~/.EternalFiction.json` (supporting OpenAI-compatible `/v1/images/generations` and Stable Diffusion WebUI/Forge `/sdapi/v1/txt2img`).

### Step 4: Extract & Launch the Engine (or Combine into Standalone `EternalFiction.py`)

```bash
unzip EternalFiction_Package.zip -d EternalFiction
cd EternalFiction

# Run the split modular package directly:
python3 -m eternal_fiction
# (or: python3 run_eternal_fiction.py)

# Optional: Combine all 52 subsystem modules into a single standalone EternalFiction.py:
./combine_standalone.sh
python3 EternalFiction.py
```

Useful CLI startup flags (supported identically by `python3 -m eternal_fiction`, `python3 run_eternal_fiction.py`, and combined `python3 EternalFiction.py`):
- `(no flags)` — Launch the interactive shell, verify MariaDB tables, play the startup recap, and enter the game loop.
- `--new-game` — Jump straight into the interactive New Campaign & Character Creation Wizard.
- `--campaign <id>` — Load a specific saved campaign ID immediately.
- `--no-audio` — Run in text-only silent mode without initializing audio/TTS.

Once inside the prompt (`[Character@Location HH:MM]>`), type natural-language actions to play, or use slash commands such as `/newgame`, `/help`, `/guide`, `/equipment`, `/characters`, `/needs`, `/hygiene`, `/health`, `/skills`, `/memories`, `/security`, `/plans`, `/lifecycle`, `/screenplay`, `/analysis`, `/world`, or `/audit`.

---

## 2. Simple Explanation of World and Character Creation with Examples of Potential Scenarios and Short Possible Playthroughs

### How World & Character Creation Works (`/newgame`)

Running `/newgame` launches an interactive step-by-step creation wizard that builds either a brand-new world or places a new character into one of your existing saved worlds:

1. **Choose a New World or an Existing Persistent World**:
   - **Create a Brand-New World**: Define any genre, era, technology/magic level, and atmosphere (e.g., hard sci-fi orbital station, low-magic feudal duchy, historical 1912 ocean liner, post-apocalyptic canyon, or modern corporate thriller).
   - **Continue in an Existing World**: Pick an existing world from your database. If a previous protagonist retired via `/endgame`, they now live in that world as an autonomous NPC with their own memories, inventory, and schedule.
   - **Rewindable Worlds & Timeloop Archetypes**: Flag a world as **Rewindable** (such as a time-loop mystery or the sinking of the *RMS Titanic*) so you can later run `/rewind` to reset the timeline to a specific snapshot (`recorded_game_datetime` and `recorded_turn`) using one of three classic timeloop memory archetypes—**`groundhog_day`** (*Groundhog Day*: the main character remembers prior loops and gets a choice to replicate or alter previous NPC interactions while no one else remembers), **`endless_eight`** (*The Endless Eight*: no one in-universe remembers after the reset, and the Subconscious plays along in also pretending not to remember while the player can act on their future knowledge), or **`forgotten_city`** (*The Forgotten City*: the main character and one or more surprise loop-aware NPCs remember across resets)—governed by the **Quantum Observer Divergence Theory** where the restored world state diverges subtly from prior loops due to the observer's presence.
2. **Design Your Protagonist & Replayable Template**:
   - Enter your character's **Name**, **Gender** (`Female` or `Male`, used to assign gender-matched TTS voices while keeping the Subconscious inner voice distinct), and **Concept / Background** (profession, starting gear, personality, and quirks).
   - Choose whether to save the character as a **Replayable Character Template** so they can be dropped into completely different worlds and scenarios in future runs via `/campaigns replay <name>`.
3. **Select Species & Approximate Lifespan (Proportional Lifecycle Calendar)**:
   - Choose your character's species or biological nature: **Human** (~80 yrs), **Elf** (~750 yrs), **Dwarf** (~350 yrs), **Vampire** (undead/ageless, blood-dependent), **Robot / Android** (synthetic chassis, non-biological), or **Immortal / Otherworldly** (ageless).
   - Specify your **desired approximate lifespan in game years**. To make multi-generational dynastic play achievable in a reasonable amount of real play time, **24-hour days and 7-day weeks remain the exact same length**, while **months and years scale proportionally** to your chosen lifespan scale—automatically scaling pregnancy gestation and child maturation (`Infant` -> `Child` -> `Adolescent` -> `Adult`).
4. **Choose Scenario Structure, Difficulty & Primary Antagonist**:
   - **Scenario Type**: *Endless Sandbox* (open-ended life and dynastic simulation) or *Goal-Driven Scenario* (structured around a victory condition with an interactive `/epilogue` upon completion).
   - **Difficulty & Survival Rules**: *Story/Forgiving*, *Standard*, or *Hardcore* (enables permanent anatomical trauma and optional permadeath/dynastic heir succession).
   - **Primary Antagonist**: Define an active adversary (or opposing force) with their own private LLM reasoning turn, focus level, and priority queue.

---

### Examples of Potential Scenarios & Short Possible Playthroughs

#### Scenario Example A: Cyberpunk Forensic Technician in a High-Security Sector (*"The Meridian Coolant Conspiracy"*)
- **World Setting**: *Meridian Sector*, a tiered orbital habitat ruled by the corporate *Meridian Directorate* security force.
- **Character**: *Julian Mercer*, an independent optical-forensics technician with high `Electronics (72)` but novice `Lockpicking (18)` and a habit of drinking too much synth-espresso.
- **Antagonist**: *Director Vance*, head of Directorate Internal Compliance.

**Short Sample Playthrough**:
> **Turn 1 — Player**: `I step into the Directorate Data Annex hallway and try to pick the maintenance hatch lock before the patrol rounds the corner.`
> **Engine / Subconscious**: Because Julian's `Lockpicking` is `18/100` (`< 50`, Novice), the Subconscious pauses and whispers urgently: *"Hold on—my hands are shaking and this dual-pin magnetic tumbler is way outside our muscle memory. Tell me step-by-step how to tension the bottom torsion bar while lifting the top shear pins, or we're going to trip the tamper latch!"*
> Meanwhile, because the hallway is owned by `Meridian Directorate` (`access_policy: Restricted_Personnel_Only`), a Directorate patrol spots the trespass (`minor_offense: trespass`) and issues an official **Warning (`Warning_Issued`)**: *"Halt! Maintenance Corridor 4B is restricted. Step back into the public concourse immediately."*
>
> **Turn 2 — Player**: `I apologize to the guard, step back into the Central Concourse to comply, and sit quietly at the noodle kiosk sipping hot ginger tea to calm my nerves.`
> **Engine / Subconscious**: Complying with the warning de-escalates `Meridian Directorate` security back to `Calm_Patrol`. As Julian sits in a quiet moment (`narrative_pacing: breathing_room`) and tastes the **ginger** and smells **cedar steam**, the **Associative & 3-Layer Memory Graph** evaluates outgoing edges stochastically ($P(\text{activate}) = w^2$) up to his recall-bounded upper limit (`5` activated impressions for an average person) and weaves the triggered memories seamlessly into the narrative as stray thoughts—never dumping raw node-activation chains:
> *"The scent of cedar smoke and the taste of ginger stir a fleeting stray thought of eating warm ginger porridge beside the cedar hearth while rain drummed on the shutters, carrying with it a passing echo of sharing emergency ginger tea with Clara in the cold concourse during the Sector 4 reactor blackout."*
> That passing stray thought reminds Julian of Clara's remark about the auxiliary vent shaft—giving him a clean, non-trespass route into the Data Annex.

---

#### Scenario Example B: Rewindable Timeloop & Quantum Observer Divergence (*"RMS Titanic: The Midnight Boiler Watch"*)
- **World Setting**: *RMS Titanic* on April 14, 1912 (`is_rewindable = True`), modeled as a moving 3D vehicle graph (`coord_x, coord_y, coord_z`) with connected decks, boiler rooms, and watertight bulkheads.
- **Character**: *Claire Vance*, a keen-eyed wireless operator with a stored `/plans` contingency agreed upon with Second Officer Lightoller.
- **Antagonist**: *The North Atlantic Icefield & Cascading Compartment Flooding*.

**Short Sample Playthrough**:
> **Turn 1 — Player**: `/plans add Iceberg Bridge Alert | Claire, Officer Lightoller | When lookout bell rings three times or wireless ice warning arrives | 1. Deliver coordinates directly to Captain Smith; 2. Order hard-a-starboard and full reverse; 3. Seal Boiler Room 6 bulkhead early.`
> **Engine**: Stores the explicit plan in `character_plans` with trigger condition `When lookout bell rings three times or wireless ice warning arrives`.
>
> **Turn 2 — Player**: `I decode the incoming wireless burst from the Californian and race onto the cold bridge wing as the lookout bell clangs three times!`
> **Engine / Subconscious**: The engine detects that `[PLAN 'Iceberg Bridge Alert' — CONDITION MET / READY TO INVOKE!]` and automatically surfaces Claire and Lightoller's coordinated steps. When the hull is still grazed in Timeline Iteration #1 and Boiler Room 6 floods (`destroy_location_subtree_db(..., flood=True)`), the player runs `/rewind 1 groundhog_day` (or `/rewind 1 forgotten_city "Officer Lightoller"` or `/rewind 1 endless_eight`).
> - Because memories are stamped with **both in-game datetime (`1912-04-14 23:40`) and turn number (`Turn #12`, `Loop #1`)**, the engine resolves exactly which memories each character can access after resetting to `1912-04-14 23:00 (Turn #4)` in **Loop #2**.
> - Under **`groundhog_day`** (or **`forgotten_city`** where surprise loop-aware NPC *Officer Lightoller* also remembers!), Claire recalls her prior-loop interaction with Lightoller (`[PRIOR-LOOP INTERACTION RECALL]`) and is prompted with the choice to **replicate her previous interaction** or **try a different approach**.
> - By the **Quantum Observer Divergence Theory**, although the ship is restored to its exact 23:00 physical state, Claire's observer presence perturbs quantum/micro-causal events: events unfold *similarly* to how she remembered (historical attractor inertia), but not identically—the iceberg drift vector and bridge watch rotation shift slightly, keeping the loop fresh and non-scripted.

---

#### Scenario Example C: Apex Superhuman vs. Escalating Military Faction (*"The Kryptonian Sanction"*)
- **World Setting**: A modern geopolitical crisis zone patrolled by the *Aegis Coalition*, a nuclear-capable military superpower.
- **Character**: *Kal-Vex*, an invulnerable flying apex metahuman.
- **Antagonist**: *General Thorne*, Strategic Deterrence Command.

**Short Sample Playthrough**:
> **Turn 1 — Player**: `I fly straight through the Aegis Airbase perimeter fence and rip the radar array off its tower.`
> **Engine**: Destroying military infrastructure is a **Major Offense** on Aegis-owned territory—bypassing warnings directly into `Immediate_Response` (`Tactical SWAT & Armored Vehicles`), then `Maximum_Force` (`Heavy Gunships & Mechanized Battalion`).
>
> **Turn 2 — Player**: `I shatter their mechanized battalion's tank barrels and send their gunships retreating in panic.`
> **Engine**: With Aegis's conventional maximum force defeated and demoralized (`morale <= 25`), Aegis transitions to `Withdrawn_And_Evacuated`, spreads global reputation `"The Unstoppable Apex"`, mobilizes allied hunter factions with a `50,000` credit bounty, and activates **Strategic Intelligence Gathering (`strategic_intel_active = True`)**—using spy satellites and signal intercepts to log Kal-Vex's frequented locations and habits.
>
> **Turn 3 — Player**: `I smash through their forward command bunker as well.`
> **Engine**: Because the PC is a Superman-level apex threat and Aegis possesses strategic weapons (`has_extreme_arsenal = True`, `has_nuclear_or_orbital = True`), Aegis escalates to **`Extreme_Countermeasures`**, deploying **supersonic jet bombers, salvos of simultaneous cruise missiles, elite optical-camouflage snipers, a tactical nuclear munition, and an orbital kinetic cannon strike**!
> *(By contrast, if Kal-Vex did the exact same thing near an unarmed frontier settlement or Stone Age tribe, that faction lacks extreme military assets and instead transitions to `Relocated_Elsewhere`, evacuating their village to safety.)*

---

#### Scenario Example D: Dynastic Fantasy Lineage (*"The Elven-Human Border Duchy"*)
- **World Setting**: *The Verdant March*, a rugged frontier where seasonal crops grow and rot (`organic_entities`) and merchant banks accrue monthly compound interest (`financial_accounts`).
- **Character**: *Rowan Thorne*, a human ranger married to *Lyra*, a half-elven herbalist, configured with a proportionally scaled dynastic calendar (`15-day years`) so a multi-decade family saga plays out smoothly over a single campaign.

**Short Sample Playthrough**:
> **Turn 1 — Player**: `I spend the evening with Lyra by the hearth after harvesting our ripe orchard apples and depositing 400 silver crowns into the March Guild Mutual Fund.`
> **Engine**: Updates `financial_accounts` (`March Guild Mutual Fund`), harvests `organic_entities` before rot sets in, and tracks `biological_lifecycles`. Over the next several time-skips, Lyra's pregnancy progresses (`pregnancy_progress_pct: 0% -> 100%`), resulting in the birth of their daughter *Aria Thorne*.
>
> **Turn 2 — Player**: `/lifecycle advance 180`
> **Engine**: Under the proportional lifecycle calendar, 24-hour days and 7-day weeks remain intact while scaled months and years advance Aria through `Infant` -> `Child` -> `Adolescent` -> `Adult`. When Rowan eventually falls in battle or dies of old age, the player runs `/lifecycle heir Aria Thorne` to seamlessly continue the campaign as adult Aria, inheriting Rowan's world, estate, and family history.

---

## 3. Thorough Explanation of All the Mechanics

Below is the complete architectural reference for all 23 simulation subsystems and core engine mechanics in `EternalFiction.py`.

### 3.1 Dual-Voice Narrative & The Subconscious
- **External World vs. Inner Subconscious**: Every narrative turn weaves external physical sensory reality with the voice of the protagonist's **Subconscious**.
- **Urgency Escalation**:
  - When biological or situational needs are below `60/100`, the Subconscious offers calm, observant commentary.
  - At **`60–84/100` (Serious)**, the Subconscious gives polite, persistent nudges (e.g., reminding you that your stomach is knotty or your fingers are numb with cold).
  - At **`85–100/100` (Critical)**, the Subconscious drops all politeness and screams **RUDE ALL-CAPS DEMANDS**, forcing a willpower compulsion check where your body may act on its own (falling asleep standing up, bolting for a bathroom, or gulping contaminated water).
- **Unreliable Subconscious under Head Trauma or Dreaming**: If the character suffers active **Head Trauma** (`concussion`, `skull fracture`, `neural spike`) or enters `/dream on`, the Subconscious becomes unreliable—experiencing sensory distortion, surreal dream logic, and skewed threat perception.

### 3.2 Biological Drives, Willpower, Deterministic Libido & Temporary Situational Needs (`/needs`)
- **Inverted Positive vs. Deficit Scales**:
  - **`energy` (`0–100`) & `willpower` (`0–100`)** use a positive scale: **`100` = Full Peak Energy / Iron Willpower**, **`0` = Physical Collapse / Broken Resolve**. Sleeping or resting in a pod restores `energy` toward `100` and clears `sleep_debt` toward `0`.
  - **`hunger`, `thirst`, `warmth`, `social`, `bathroom`, `libido`, `filth`, `sleep_debt`, `pain` (`0–100`)** use a deficit/severity scale: **`0` = Sated / Warm / Clean / Rested / Pain-Free**, **`100` = Critical Emergency**.
- **Passive Metabolic Drift**: Every elapsed hour on the World Clock deterministically advances `hunger`, `thirst`, `bathroom`, and `sleep_debt`, drains `energy` based on physical exertion, and recalculates `willpower` from combined discomfort and pain.
- **Deterministic Event-Driven Libido Tracking (`compute_deterministic_libido_delta`)**:
  - In addition to LLM `state_sync` extraction and `[HUD_SYNC]` (which supports both absolute `libido=45` and signed deltas like `libido=+15` or `libido=-20`), the post-turn deterministic audit scans every turn for romantic, flirtatious, attractive, intimate, or repulsive cues so `libido` never fails to increment or reset properly:
    - **Moderate Flirtation / Romantic Chemistry / Attraction (`+10`)**: Blushing, winking, lingering gaze, holding hands, embracing, cuddling, or encountering someone described as gorgeous/stunning/alluring/handsome.
    - **High-Intensity Physical / Intimate / Seductive Contact (`+18`)**: Kissing, caressing, undressing, sensual touch, whispers against neck/lips/ear, or surging desire.
    - **Custom Character Preference Match (`+8`)**: Matching tokens from the protagonist's configured `character_preferences`.
    - **Baseline Circadian Recovery (`+1` per ~3.5 elapsed hours below 35)**: Gentle natural baseline recovery during rest.
    - **Repulsive / Disgusting / Turn-Off Stimuli (`-25`)**: Putrid stench, grotesque gore, nausea, or mood killers drop libido immediately.
    - **Intimate Release / Climax / Afterglow (`-50`, floored to `5`)**: Completion of intimacy resets accumulated libido tension.
- **Situational, Species & Quirky Needs (`situational_needs`)**: Tracks context-triggered drives such as **`Oxygen Deprivation`** (underwater, smoke, vacuum), **`Skin Wetness`** (for amphibians), **`Bloodlust`**, or specific cravings (`Craving: Dark Chocolate`). Temporary situational needs are automatically pruned the moment they are fulfilled or the situation ends.

### 3.3 Hard-State Bodily Filth Slope, Surface Contaminants & Autonomous Bathing (`/hygiene`)
- **Non-Rubber-Banding Filth Slope**: `filth` (`0–100`) is a strict **hard-state slope**, never a rubber-banding spring. When you bathe, shower, or scrub with soap, `filth` resets to `0` and all surface contaminants are washed off. The database enforces a deterministic bathing anchor so the LLM cannot re-apply old grime on the next turn unless a brand-new physical grime event occurs on-screen.
- **Anatomical & Gear Surface Contaminants (`surface_contaminants`)**: Tracks specific substances (`Raw Sewer Sludge`, `Rotting Gore`, `Hydraulic Oil`, `Sweat`) across body parts, clothing, and items with `coverage_level (0–100%)` and `biohazard_level`. Eating with unwashed biohazardous hands or leaving filth near open wounds triggers infections in `injuries_and_diseases`.
- **Autonomous Bathing Habit**: If your character's `bathing_habit` is `Regular` or `Fastidious`, they autonomously wash themselves and their attire during safe downtime scenes with water access without requiring manual micromanagement.

### 3.4 Nutrition, Macros, Micronutrients, Deterministic Caffeine Kinetics, Pharmacology & Evolving Palate (`/health`, `/palate`)
- **Carbohydrate Kinetics (Simple Sugars vs. Starches)**: Simple sugars spike `energy` rapidly and then trigger a glycemic crash; complex starches release energy steadily over hours; caffeine and `adrenaline` temporarily boost energy and mask fatigue.
- **Deterministic Caffeine Accumulation & Metabolic Half-Life (`update_nutritional_substances_from_text`)**:
  - Guards the protagonist's pre-turn `Caffeine: <N>mg` baseline against accidental LLM `Caffeine: none` overwrites during `state_sync`.
  - Applies realistic **metabolic half-life clearance (~12% decay per elapsed hour, ~5.5-hour half-life)** as the World Clock advances.
  - Deterministically increments `Caffeine: <N>mg` across a wide spectrum of beverages and stimulants (double espresso `+125mg`, cold brew `+165mg`, coffee `+95mg`, espresso/latte/cappuccino/americano/mocha `+75–90mg`, energy drink `+160mg`, pre-workout/caffeine pill `+200mg`, matcha `+70mg`, black/earl grey/chai tea `+45–50mg`, green tea/cola `+35mg`, or explicit `<N>mg caffeine` mentions), supporting quantity multipliers (`two cups of coffee`, `double shot`) and `[HUD_SYNC: caffeine=180mg]`.
  - Crossing `>= 400mg` automatically flags `[HIGH CAFFEINE: palpitations/jitters risk]` in `/health`.
- **Macro & Micronutrient Deficiencies and Overdoses**: Prolonged Vitamin C shortage induces scurvy; Iron deficiency causes anemia and stamina loss; lack of dietary Fiber causes constipation and bathroom distress; excessive Caffeine (`>= 400mg`) triggers jitters, tachycardia, and heart palpitations.
- **Diagnostic Gating**: Raw pharmacological and nutritional telemetry is hidden behind real physical symptoms unless the protagonist has `Medicine >= 40` (or inspects `/health raw`).
- **Evolving Palate (`palate_profile`)**: Food preferences evolve dynamically when dishes become emotionally linked to comforting or traumatic events.

### 3.5 Localized Anatomical Trauma, Pain, Diseases & Immunities (`/health`)
- **Localized Functional Impairment**: Arm fractures or lacerations penalize weapon grip and climbing; leg injuries impair sprinting and dodging; high `pain` disrupts spellcasting concentration and ranged aim.
- **Pain Masking**: Pain can be suppressed by analgesics, local anesthetics, adrenaline surges, shock, high willpower, or magic.
- **Hardcore Permanent Trauma & Revival**: On Hardcore difficulty, catastrophic injuries can set `is_permanent = True` (amputations, crushed organs), requiring high technology or powerful magic to restore. If the protagonist dies, an allied faction with resurrection magic or advanced medical tech may intervene if narrative conditions warrant it.
- **Species & Acquired Immunities**: Respects innate or acquired `immunities` (e.g., an amphibian safely drinking marsh water or an Android immune to biological pathogens).

### 3.6 Unbounded Skill Progression (`>100` Logarithmic Mastery & Attrition) & Player Coaching (`/skills`)
- **Novice (`0–49`) vs. Competent (`50–100`)**: At `proficiency >= 50`, the character executes tasks autonomously from brief commands. At `proficiency < 50`, complex technical actions (surgery, reactor repair, lockpicking) cause the Subconscious to pause and ask the player for step-by-step instructions. Providing real-world technical coaching allows the action to succeed and awards a bonus proficiency jump.
- **Unbounded Mastery (`>100.0`)**: Skills can exceed `100.0` into legendary mastery. Above `100.0`, gains scale logarithmically:
  $$\Delta_{\text{eff}} = \frac{\Delta_{\text{raw}}}{1 + 0.35 \cdot \ln(1 + (\text{proficiency} - 100))}$$
- **Idle Skill Attrition Above 100**: Skills above `100.0` that are not practiced within the grace window (`24.0` elapsed game hours by default) experience slow logarithmic decay back toward `100.0` (never decaying below `100.0`). Practicing a skill sets `used_this_turn = True` and pauses attrition.

### 3.7 Associative Memory Graph, Stochastic $P(\text{activate}) = w^2$ Edge Activation, Dual-Axis Temporal Stamps, Decay, Quiet Moments, Strong Emotion & Vivid Distorted Dreams (`/memories`, `/dream`)
- **Weighted Graph Structure & Dual-Axis Temporal Stamps (`character_memory_nodes` & `character_memory_edges`)**:
  - Characters' memories are stored as graph nodes tagged across seven associative modalities: **emotion**, **taste**, **smell**, **texture**, **event**, **sight**, and **person** (plus location).
  - Every memory node (and NPC memory record in `npc_memories`) is stamped along **two temporal axes**:
    1. **In-Game Datetime Stamp** (`recorded_game_datetime`, e.g., `"1912-04-14 23:40"`, alongside `recorded_at_hours`).
    2. **Discrete Turn & Loop Stamp** (`recorded_turn` and `timeline_iteration` / loop number).
  - Weighted undirected edges (`weight` $w \in [0.05, 1.00]$) link memories that share sensory or emotional cues (with olfactory `smell` and gustatory `taste` carrying the strongest base associative weights, alongside `emotion`, `event`, `texture`, `person`, and `sight`).
- **Memory Weakening vs. Permanent Memories (`>= 85.0`)**:
  - As hours and days advance on the World Clock, ordinary memories (`is_permanent = False`, `strength < 85.0`) gradually weaken at `decay_rate_per_day`, and unreinforced edge weights attenuate proportionally.
  - **Strong memories (`strength >= 85.0` or `is_permanent = True`) lock into permanent status** and never decay. Recalling a memory reinforces its strength (`+3.5` for the primary node, `+2.0` for linked nodes), allowing repeatedly recalled memories to cross `85.0` and become permanent.
- **Stochastic Edge Activation ($P(\text{activate}) = w^2$) Across Quiet Moments, Dreams, Strong Emotion & Sensory Recall**:
  - Triggered memory nodes do **not** deterministically always follow only the strongest links. While heavier edge weights make connected nodes much more likely to fire, there are no deterministic guarantees: each candidate associative edge with weight $w \in [0, 1]$ activates independently with probability:
    $$P(\text{activate}) = w^2$$
    For example, an edge with weight $w = 0.90$ has an $81.0\%$ chance ($0.90^2 = 0.81$) of firing, an edge with $w = 0.70$ has a $49.0\%$ chance ($0.70^2 = 0.49$), and a subtler link with $w = 0.40$ still has a $16.0\%$ chance ($0.40^2 = 0.16$) of sparking an unexpected memory association while a heavier link may occasionally be bypassed (`bypassed_edges`).
  - **Recall-Bounded Upper Limit (`5` for an Average Person) & Stray-Thought Narrative Weaving**:
    - Total activated nodes across both the associative graph and 3-layer LTM concept graph are strictly capped by the character's memory recall (`max_activated_nodes = 5` for an average person; `1..4` when memory is poor or impaired by fatigue, trauma, or intoxication; `6..12` with keen/eidetic memory, focus nootropics, or magic; `>= 20` under a hyper-mentat trance).
    - Triggered memories are **never** printed as raw node-activation chains (`Primary Node [...] -> Linked via [...]`); instead, they are woven organically into the story prose as natural stray thoughts, fleeting sensory echoes, or quiet gut intuitions.
- **Four Evocation Modes**:
  1. **Sensory / Situational / Event Evocation**: Encountering a sight, smell, taste, texture, situation, or person in the current scene scores matching memory nodes and triggers stochastic $P = w^2$ traversal.
  2. **Spontaneous Quiet-Moment Recall (`/memories quiet`)**: During calm/downtime turns (`narrative_pacing == 'breathing_room'`), candidate seed memories are weighted stochastically and traversed via $P(\text{activate}) = w^2$.
  3. **Moments of Strong Emotion (`/memories emotion [trigger]`)**: When the character experiences an intense emotional surge (grief, terror, fury, euphoria, betrayal, awe, or high pain/stress), `is_strong_emotion = True` triggers a high-intensity associative cascade across emotionally resonant nodes using $P(\text{activate}) = w^2$.
  4. **Vivid, Distorted Dream Replays (`/dream on`, `/memories dream`)**: While sleeping or dreaming, `synthesize_vivid_distorted_dream_replay` stochastically activates connected memory clusters via $P(\text{activate}) = w^2$, fusing smells, phantom tastes, textures, and faces across time into surreal, distorted dream sequences.

### 3.7b Timeloop Memory Archetypes (*Groundhog Day*, *The Endless Eight*, *The Forgotten City*), Prior-Loop Interaction Choice & Quantum Observer Divergence (`/rewind`)
- **Dual-Axis Timeloop Memory Partitioning (`resolve_timeloop_accessible_memories`)**:
  - When `/rewind <snapshot_id> [mode] [Surprise_NPC]` rolls the physical world back to a target snapshot (`target_hours`, `target_turn`, `target_datetime`), `character_memory_nodes`, `character_memory_edges`, and `npc_memories` are preserved in MariaDB while `timeline_iteration` increments (`Loop #1 -> Loop #2 -> ...`).
  - By comparing each memory's **`recorded_at_hours` (in-game datetime)** and **`recorded_turn` / `timeline_iteration`** against the rewind point, the engine partitions memories into:
    - **Baseline Pre-Reset Memories**: Occurred at or before the rewind timestamp (`recorded_at_hours <= rewind_target_hours` and `recorded_turn <= rewind_target_turn`). Accessible to all characters naturally.
    - **Prior-Loop / Post-Reset Memories**: Occurred in an earlier loop after the rewind timestamp (`recorded_at_hours > rewind_target_hours` or `recorded_turn > rewind_target_turn`). Accessible **only** to characters whose timeloop archetype grants cross-loop retention.
- **Three Classic Timeloop Memory Archetypes**:
  1. **`groundhog_day` (*"Groundhog Day"* Mode)**:
     - The **main character (player character) remembers** all prior loops, while **no NPCs remember** anything after the reset timestamp.
     - **Prior-Loop NPC Interaction Choice**: Whenever the player character encounters or considers an NPC they interacted with in a previous loop, the engine surfaces `[PRIOR-LOOP INTERACTION RECALL]` detailing how they interacted last time(s) (with turn, loop, and datetime stamps) and explicitly gives the player the choice of whether to **try to replicate the previous interaction** or **do something different**.
  2. **`endless_eight` (*"The Endless Eight"* from *Suzumiya Haruhi no Yuutsu* Mode)**:
     - **No one in-universe remembers** anything after the timeloop reset—neither the main character nor any NPC (aside from optional faint *déjà vu* echoes).
     - **Subconscious Play-Along Amnesia Masking**: When the main character does not remember the loop, **the Subconscious plays along in also pretending not to remember** (`subconscious_plays_along_amnesia = True`, even though the Subconscious secretly retains full cross-loop memory underneath) in order to maintain complete narrative coherence. Meanwhile, the **player** can freely decide what to do with their out-of-character "future knowledge".
  3. **`forgotten_city` (*"The Forgotten City"* Mode — Covert Loop-Awareness, Conversational Slips & Dramatic Reveal)**:
     - The **main character AND one (or more) surprise loop-aware NPC(s)** (`loop_aware_npcs`, or any NPC flagged with `remembers_timeloop = 1`) remember the timeloop across resets, while all other NPCs reset to baseline!
     - **Covert Ignorance Facade (`evaluate_covert_loop_aware_npc_behavior`)**: Just as in *The Forgotten City*, a surprise loop-aware character **does not immediately reveal their loop-awareness** to the protagonist. Instead, they progress through three covert states (`people.loop_awareness_reveal_state`, inspectable or adjustable via `/rewind status` and `/rewind reveal <NPC> <concealed|slip|dramatic>`):
       - **`concealed_acting_ignorant` (Default Covert Posture)**: The NPC secretly retains all prior-loop `npc_memories` and `character_memory_nodes`, using their foreknowledge behind the scenes while deliberately **acting ignorant of the timeloop** in conversation and playing along with baseline greetings so they do not expose themselves prematurely.
       - **`verbal_slip_in_conversation` (Conversational Slip)**: Under conversational pressure, stress, or a stochastic slip check (`slip_probability`), the NPC **accidentally slips in conversation**—referencing a detail, name, or outcome that only happened in a previous loop, or reacting to a hazard a split-second before it happens—before hesitating and trying to cover up the slip.
       - **`dramatic_reveal` (Dramatic Moment Reveal)**: When directly confronted about their slip (`"How could you know that? You remember the loop!"`), cornered with undeniable proof, or at a high-stakes turning point, the NPC drops the facade in a **dramatic moment** and openly reveals that they remember every reset too.
- **Quantum Observer Divergence Theory (`compute_quantum_observer_timeline_divergence`)**:
  - When a character travels back to a specific point in time, the physical world is restored to its exact state at that timestamp (`world_clock`, coordinates, inventory, biological state), **but events do not necessarily unfold in a rigid, predetermined chain**.
  - Under the engine's **Quantum Observer Effect Theory**, the observer influences events by their very presence (analogous to quantum measurement perturbation):
    - **Historical Attractor Inertia (`0.52–0.82`)**: Macro-scale events tend to unfold *similarly* to how the character remembered them if left undisturbed.
    - **Quantum Observer Perturbation (`0.18–0.48`, scaling with loop iteration and prior-loop memory density)**: Micro-causal timing, NPC patrol rhythms, dialogue inflections, weather gusts, and chance encounters shift organically from the moment of arrival—meaning prior-loop knowledge is a powerful guide, **never an ironclad script**.

### 3.8 Faction Security Forces, Trespass, Offense Escalation, Strategic Intel, Extreme Countermeasures & Relocation (`/security`)
- **Territory Ownership & Trespass**: Locations carry `owner_faction` and `access_policy` (`Public`, `Restricted_Trespass`, `Military_Lockdown`, `Private_Property`). Entering restricted faction territory triggers a trespass detection.
- **Faction-Specific Offense Rules & Minor vs. Major Escalation**:
  - Each faction defines custom `minor_offense_rules_json` (e.g., trespass, curfew violation, Contraband) and `major_offense_rules_json` (e.g., assault, sabotage, murder).
  - **Minor Offenses** issue a **`Warning_Issued`** response first, giving the player character a chance to correct themselves (apologizing, holstering a weapon, or vacating restricted territory de-escalates back to `Calm_Patrol`).
  - **Major Offenses** (or ignoring a warning) trigger an immediate faction-appropriate security response (`Immediate_Response` -> `Escalated_Pursuit` -> `Maximum_Force`, scaled to the faction's archetype: `Stone_Age_Tribe`, `Unarmed_Town`, `Feudal_Garrison`, `Corporate_Security`, `Modern_Military`, `Nuclear_Superpower`, or `Apex_Orbital_Directorate`).
- **Withdrawal, Allied Faction Bounties & Reputation Spread**:
  - If a faction's maximum conventional security force is defeated and demoralized (`morale <= 25`), surviving units withdraw and evacuate (`Withdrawn_And_Evacuated`).
  - The faction broadcasts the player character's deeds (`pc_reputation_title`, `reputation_rumors_spread`) and calls upon **allied factions** (`allied_factions_json`, `allies_mobilized_json`) via favors, mutual interest, or bounties (`bounty_amount`) to hunt the protagonist.
- **Strategic Intelligence Gathering (Spies, Tech & Ambush Plans)**:
  - Continued defeats activate **`strategic_intel_active = True`**. The faction deploys spies, informants, reconnaissance drones, or signal taps to analyze the database's event history, learning the protagonist's **frequented locations, metabolic/behavioral habits, and anatomical/skill weaknesses** (`gathered_intel_json`) to construct a tailored **`ambush_plan`**.
- **Extreme Countermeasures vs. Low-Resource Faction Relocation**:
  - If the faction possesses strategic military assets (`has_extreme_arsenal = True`, `has_nuclear_or_orbital = True`, or `has_used_nuclear_weapon = True`)—especially against a Superman-level threat or by a nuclear-capable political power—they escalate to **`Extreme_Countermeasures`**, deploying **supersonic jet bombers, salvos of simultaneous missiles, elite snipers with optical camouflage, tactical nuclear munitions, and orbital kinetic/directed-energy cannons**.
  - Conversely, if a faction lacks such resources (such as a **Stone Age tribe** or a **town of unarmed people**) and the protagonist remains an overwhelming threat, the faction abandons the settlement and **relocates elsewhere** (`Relocated_Elsewhere`, `relocated_from_location` -> `relocated_to_location`).

### 3.9 3-Tier Autonomous NPC Simulation & Multi-Host / Model Pools (`/npcs`, `/pools`)
- **Precedence-Based 3-Tier Autonomy (`Active` > `Slowed` > `Hibernating`)**:
  - **Active Tier**: Co-located NPCs, antagonists, and NPCs expected to interact with the player within 10 turns. Simulated **every turn** with full NPC biological/situational needs enabled.
  - **Slowed Tier**: Off-screen NPCs who interacted within the last 50 turns. Simulated **every 10 turns** with biological needs disabled to save compute.
  - **Hibernating Tier**: Distant NPCs with no interaction for `>50` turns. Simulated **once per day rollover** as a consolidated whole-day action (`is_whole_day_action = True`).
- **STM-to-LTM Sleep Consolidation & Time-Gated Actions**:
  - Each NPC has a `memory_stat (10–100)` governing Short-Term Memory (STM) and Long-Term Memory (LTM) capacity. When an NPC wakes from sleep (`is_sleeping: True -> False`), their STM entries are ranked by significance and consolidated into permanent LTM summaries.
  - Time-consuming NPC projects set `busy_until_hours` and `current_ongoing_action` so NPCs remain realistically occupied until the World Clock reaches their completion timestamp (unless interrupted by a high-severity World Event).
- **Multi-Host & Multi-Model Pools (`/pools`)**:
  - Distributes parallel background tasks (autonomous NPC turns, world event causality waves, antagonist planning, STM consolidation) across configurable Gemini models and LAN Ollama hosts based on task complexity (`low`, `medium`, `high`, `genius`) and per-host concurrency capacity.

### 3.10 Scene Presence, Last-Speaker Continuity & Perception-Gated Hidden NPCs (`/presence`)
- **Conversation Continuity**: Tracks `last_npc_speaker` so conversational replies automatically continue addressing the active dialogue partner without needing to repeat their name every turn.
- **Perception-Gated Stealth**: Hidden NPCs (`is_hidden = True`, `stealth_dc`) are never named in the narrative or HUD unless the protagonist's `Perception` / `Observation` skill meets `stealth_dc`—and even then, only a subtle sensory cue (`detection_hint`, such as a boot scuff or faint ozone smell) is revealed until the player actively investigates.

### 3.11 Global World Clock, Anti-Ghosting Timers, Daily Random World Events & Causality Waves (`/clock`, `/timers`, `/worldevents`)
- **Bidirectional `[HUD_SYNC]` Clock & Off-Screen Sweep**: Every turn synchronizes the 24-hour clock (`time_24h`, `total_elapsed_hours`, `day_of_week`, `current_date`). Advances of `>= 1.0h` sweep stale time references out of off-screen NPC and shop descriptions and decrement daily supply counters.
- **Anti-Ghosting Timer Burn**: One-off and recurring timers (`active_timers`) burn their current cycle the moment `triggered_or_completed_this_turn = True` fires, preventing duplicate "ghost" alarms.
- **Daily Random World Events & Causality Waves**: At each midnight rollover, the engine schedules 1–3 world events (`One-Off`, `Short-Term`, `Long-Term`). When an event triggers, independent location waves resolve in parallel while causally chained consequences resolve sequentially, interrupting co-located NPCs at most once per event (with automatic nested-tag deduplication).

### 3.12 Multi-Currency Financial Ledger, Banking & Compound Interest (`/money`)
- **Explicit Asset Tracking (`financial_accounts`)**: Tracks physical cash, coins, shells, digital wallets, checking/savings accounts, mutual funds, stock holdings, dividend accounts, loans, and off-site physical stashes across multiple currencies (`Credits`, `USD`, `Gold Crowns`, `Shells`).
- **Monthly Compound Interest**: Every 30-day cycle (`720` elapsed hours), interest and dividend rates (`interest_rate_pct`) automatically accrue across all financial accounts and loans.

### 3.13 Weather System & Horizon Observability (`/weather`)
- **Observability-Gated Forecasts**: Tracks `current_condition`, `temperature_c`, `wind_kph`, `visibility_pct`, and scheduled `next_condition` transitions. Players only receive natural pre-transition sensory cues (such as bruised anvil clouds on the western horizon or a sudden barometric drop) when the upcoming weather system is physically observable from their location and within the lead-time window.

### 3.14 Organic Ecology: Plant Growth, Tree Collapse & Food Rot (`/ecology`)
- **Living Flora & Perishables (`organic_entities`)**: Living plants and trees advance `growth_stage_pct` based on `moisture_level`, `fertilizer_level`, and weather rainfall, while structural damage or rot increases `collapse_risk_pct`. Harvested meat, fruit, and cooked rations advance `rot_stage_pct` over elapsed hours (slowed by refrigeration or salt curing) and become biohazardous if eaten after spoiling.

### 3.15 Coordinate Location Graph, Moving Vehicles & Cascading Node Destruction/Flooding (`/map`)
- **3D Spatial Graph (`locations` & `location_edges`)**: Locations carry 3D coordinates (`coord_x, coord_y, coord_z`), parent-child containment (`parent_vehicle`), and traversal edges with travel times.
- **Moving Vehicles & Cascading Destruction**: Moving a vehicle (`move_vehicle_db`) shifts all interior sub-locations in lockstep and re-anchors exterior docking edges. Destroying or flooding a structural node (`destroy_location_subtree_db(..., flood=True)`) cascades across connected child compartments and triggers `Oxygen Deprivation` for trapped occupants.

### 3.16 Dynamic Antagonist Focus, Busyness & Succession (`/antagonist`)
- **Focus & Priority Queue**: The primary antagonist has an explicit `focus_level (0–100)`, `priority`, and `busy_with` state. When occupied elsewhere (`focus_level < 35`), the antagonist leaves the player in `breathing_room` downtime rather than forcing artificial every-turn ambushes.
- **Dynamic Succession**: If the primary antagonist is killed, captured, or redeemed—or if a rival faction leader eclipses them in threat—the engine promotes a new primary antagonist and logs the succession in the campaign ledger.

### 3.17 Explicit Character & NPC Plans Registry (`/plans`)
- **Condition-Triggered Plans (`character_plans`)**: Plans made with yourself or with NPCs store `plan_title`, `participants`, `trigger_condition`, `steps_and_contingency`, and `status`. Every turn, `evaluate_plan_triggers` checks whether any active plan's trigger condition is satisfied by the current location, clock, or narrative transcript, automatically injecting `[CONDITION MET / READY TO INVOKE!]` into the Game Master prompt. Plans can also be added, revised, or invoked manually via `/plans`.

### 3.18 Biological Lifecycles, Proportional Calendar & Dynastic Succession (`/lifecycle`)
- **Species-Aware Lifecycles (`biological_lifecycles`)**: Tracks biological and non-biological entities across **Humans**, long-lived **Elves** and **Dwarves**, **Immortals**, **Vampires**, and **Robots/Androids**.
- **Menstruation, Pregnancy, Birth & Maturation**: Tracks fertility windows, menstruation cycle phases, conception, pregnancy trimesters (`0–100%`), childbirth, and child maturation through `Infant` -> `Child` -> `Adolescent` -> `Adult`.
- **Proportional Lifespan Calendar**: Upon character creation, pregnancy and maturation periods scale proportionally to your chosen approximate lifespan: **24-hour days and 7-day weeks remain unchanged**, while **months and years shorten proportionally** so multi-generational families mature within a practical campaign length.
- **Dynastic Heir Continuation (`/lifecycle heir <Name>`)**: When your protagonist dies or retires, you can select any adult child (`maturation_stage == 'Adult'`) to inherit the campaign and continue your dynasty.

### 3.19 World Import/Export with Prompt-Injection Defense (`/world`)
- **Portable World Bundles**: `/world export <filepath> [world_id]` serializes an entire world (locations, edges, NPCs, items, lore facts, ecology, weather, and faction security) into a portable JSON bundle with a SHA-256 integrity digest.
- **Multi-Layer Prompt-Injection Sanitizer**: `/world import <filepath>` runs `sanitize_imported_world_bundle` before touching MariaDB—recursively stripping control characters and neutralizing adversarial LLM prompt-injection patterns (`ignore previous instructions`, `[SYSTEM]`, `<|im_start|>`, role-hijack tags, `[HUD_SYNC:` spoofing, `[STATE_DELTA:` spoofing, and SQL/shell injection payloads) while logging every neutralized string in a security audit report.

### 3.20 Interactive Multiverse Movie Set (`/screenplay`)
- **Non-Canon Out-of-Band Director Studio**: Calling `/screenplay` snapshots your active game state into an in-memory bookmark and loads an interactive **Multiverse Movie Set** drawing backdrops and actors from every saved world in your database (or newly prompted sets).
- **Turn-Based Directing, Individual Actor Dismissal & Reluctant Obedience**: You prompt the movie set just like playing the game. World-attached characters can be summoned (`/screenplay summon <Name>`) and ordered to act in any manner you please (`/screenplay order <Directive>`). If ordered to do something uncharacteristic or embarrassing, they will complain in-character or critique the script, but **ultimately obey your orders**. You can also **dismiss actors individually** at any time via `/screenplay dismiss <Name [, Name 2]>` (or `/dismiss <Name>` while on the set, or by telling the set in free text to dismiss/excuse an actor), removing that specific actor from the stage while keeping the remaining cast and takes intact.
- **Unattached / Multiverse Visitors & Dedicated Set Assistant**: Characters not bound to a single world treat your summon as a polite request and may wander onto the set unbidden to watch, comment, or photobomb. A dedicated female **Movie Set Assistant (*Clara*)** offers cinematography suggestions and candid opinions on each take.
- **Strict Memory Firewall & Dual Markdown Export**: When an individual world-bound actor is dismissed (`/screenplay dismiss <Name>`) or when you run `/screenplay exit` to return to your exact pre-screenplay game state, **acting world NPCs remember nothing** of what happened on the movie set; only the **Subconscious** and **Multiverse NPCs** who were watching retain memories of the shoot. You can export the scene via `/screenplay export both` into two Markdown files: one engineered as a **Video-Generation Model Prompt** (camera angles, lighting, temporal motion cues) and one formatted as an **Industry-Standard Screenplay**.

### 3.21 Interactive `/analysis` Robotic Octopus Workstation Pseudoworld & Coding-LLM Revision Exporter (`/analysis`)
- **Non-Canon Out-of-Band Diagnostic Pseudoworld (`"The Octo-Cam Workstation Observatory"`)**:
  - Just like `/screenplay`, running `/analysis` (or `/analysis enter`) bookmarks your active campaign state and enters an interactive pseudoworld without advancing the world clock (`0.00h` elapsed) or mutating in-world state.
  - While inside `/analysis` mode, your prompt changes to `[ANALYSIS@Octo-Cam_Workstation | Screens: 6 | Query #N ('/analysis exit' to return)]> `, and every free-text line you type is routed directly to `handle_analysis_turn`. Running `/analysis exit` (or `/exit`) returns you to your paused campaign at the exact location and timestamp where you left off.
- **The Robotic Octopus Guide (`ROBOTIC_OCTOPUS_GUIDE_PROFILE`)**:
  - The guide of the `/analysis` pseudoworld is a **chrome-and-carbon-fiber Robotic Octopus** studded with many micro-gimbal optical cameras across its body and eight articulated tentacles, seated at a circular workstation surrounded by **six live telemetry screens and mechanical keyboards**.
  - **Direct, Terse Speech (`format_robotic_octopus_direct_speech`)**: The Robotic Octopus speaks directly (`[VOICE: Robotic Octopus | Male]`), stripping conversational pleasantries and filler phrases to minimize extraneous words while delivering high-density diagnostics across the 6 workstation monitors (`SCREEN 1 [CLOCK/WORLD]`, `SCREEN 2 [BIO/NEEDS]`, `SCREEN 3 [NPC/SWARM ENGINE]`, `SCREEN 4 [CONTINUITY]`, `SCREEN 5 [AUDIT/CONSISTENCY]`, `SCREEN 6 [LLM ROUTER]`).
- **Harness, Narrative & Database Introspection + Coding-LLM Export**:
  - Supports both interactive free-text conversation inside the pseudoworld and direct subcommands (`/analysis harness`, `/analysis db`, `/analysis consistency`, `/analysis screens`, `/analysis notes`, `/analysis export [filepath.md]`, `/analysis clear`, `/analysis status`). Every finding is persisted in `analysis_feedback_notes` for one-command Markdown export to a coding LLM.

### 3.22 Synchronous Self-Audit, Synapse-Anchor Checkpoints & Dual JSON/English Export (`/audit`, `/anchor`)
- **11-Point Post-Turn Consistency Audit**: At the end of every turn (or on demand via `/audit run`), the engine audits spatial locks, biological polarity (`energy=100` full vs. deficit meters), hard-state filth slope invariants, inventory quantities, skill bounds, and nested NPC interrupt tags, automatically repairing drift before rendering the HUD.
- **Dual Audit Export**: `/audit export both` writes both a machine-readable **Compact JSON Audit Report** and a human-readable **Plain-English Narrative Audit Summary**.

### 3.23 Explicit Equipment & Device Activation State Machine & Per-Turn Effect Reapplication (`/equipment`, `/devices`)
- **Persistent Activation State (`equipment_devices` Table)**:
  - Equipment and environmental devices—such as **radio jammers**, **flashlights**, **distress/homing beacons**, **chainsaws**, **lawnmowers**, **electric/ceiling fans**, **speakers**, and **jukeboxes**—have an explicit persistent activation state (`is_active = True/False`), power source (`Battery`, `Fuel`, `Mains_Grid`, `Solar_Ambient`), charge/fuel percentage (`charge_or_fuel_pct` `0–100%`), hourly drain rate (`drain_rate_per_hour`), and condition (`Intact`, `Damaged`, `EMP_Disabled`, `Depleted`).
- **Four Disabling Conditions**:
  - Once turned ON, a device **remains ON across turns** until one of four disabling conditions occurs:
    1. **Battery or Fuel Depletion (`0%`)**: Continuous per-turn drain (`drain_rate_per_hour * elapsed_hours`) reaches `0%`, triggering automatic shutdown (`condition_status = 'Depleted'`).
    2. **Explicitly Switched Off**: The player or an NPC turns off, switches off, or unplugs the device.
    3. **Physical Damage**: The device is smashed, shot out, crushed, or has its cord severed (`condition_status = 'Damaged'`).
    4. **Electromagnetic Pulse (EMP) Hit**: Any EMP blast, EMP grenade, or ion disruptor immediately shorts out electronic devices (`condition_status = 'EMP_Disabled'`, `disabled_reason = 'Electromagnetic Pulse (EMP) Hit'`).
- **Device-Specific Operational Parameters (`parameters_json`) & Per-Turn Effect Reapplication**:
  - **Electric Fan**: Tracks `speed_setting` (`Low`, `Medium`, `High`), `rpm` (`450`, `900`, `1350` RPM), and `oscillating` (`True/False`), circulating air and providing cooling relief every turn while active.
  - **Speakers**: Tracks `volume` (`0–100`) and `muted` (`True/False`), projecting audio across the local area.
  - **Jukebox**: Tracks `current_song`, `playlist`, `repeat_mode` (`Repeat_All`, `Repeat_One`, `Off`), `shuffle` (`True/False`), and `volume` (`0–100`), automatically advancing tracks across turns according to `repeat_mode` and `shuffle` and boosting morale/willpower while playing.
  - **Radio Jammer**: Tracks `radius_m` (e.g. `250m`) and `band` (`RF/VHF/UHF/Cellular`), continuously blocking wireless communications, remote triggers, and drone links every turn while active.
  - **Flashlight / Beacon / Chainsaw / Lawnmower**: Tracks `brightness_lumens` & `mode` (`High_Beam`, `Low`, `Strobe`), beacon `signal_channel` & `range_km`, and chainsaw/lawnmower engine `rpm`, `throttle_pct`, `noise_db`, and `blade_height_cm`.
  - Inspect or control devices interactively at any time via `/equipment` (or `/devices`), `/equipment on <Device>`, `/equipment off <Device>`, `/equipment set <Device> <param=value>`, `/equipment emp`, `/equipment charge <Device>`, or `/equipment repair <Device>`.

### 3.24 Character Identity Resolution Table, Unique Character UIDs & Homonym Disambiguation (`/characters`, `/whois`)
- **Permanent Unique Character Identifier (`character_uid`)**:
  - Every character in `people` is assigned a permanent, collision-proof `character_uid` formatted as:
    $$\texttt{<YYYYMMDD\_HHMMSS>\_\_<first\_known\_name\_slug>\_\_<sha256\_nonce\_12>}$$
    (for example, `20261121_080000__clara_rostova__9f4a2c81b3e0`), combining the compact creation timestamp, sanitized first-known name slug, and a 12-hex-character SHA-256 hash of a nonce.
- **Identity Resolution Table (`character_identity_aliases`)**:
  - Links every known name, title variation, first name, surname, or nickname (`"Dr. Clara Rostova"`, `"Clara"`, `"Commander Rostova"`, `"Doc"`) to the character's single `character_uid`.
  - **Prevents Character Cloning & Preserves TTS Voice Continuity**: When the narrative or `state_sync` refers to an existing character by a shortened name, honorific, or alias, `resolve_character_identity_match` resolves them to their existing `character_uid` and canonical record rather than cloning a duplicate row, and `AudioSceneDirector` looks up TTS voice assignments by `character_uid` so the character always speaks with the exact same voice regardless of which name tag is used.
  - **Distinct Homonyms (`is_distinct_homonym = True`)**: If two genuinely different characters happen to share the same name, flagging `is_distinct_homonym = True` (or running `/characters homonym <Name> | <Role> | <Gender> | <Location>`) mints a separate `character_uid` and disambiguated display label so both characters coexist cleanly without colliding.
  - Inspect and manage character identities via `/characters` (or `/whois`), `/characters whois <Name/Alias>`, `/characters link <Alias> -> <Canonical Name or UID>`, or `/characters homonym <Name> | <Role> | <Gender> | <Location>`.

### 3.25 Bladder & Solids Split, Needs Exceeding 100 & Willpower vs. Dramatic Involuntary Crisis (`/needs`)
- **Bladder (`bladder`) & Solids (`solids`) Split**:
  - The legacy single `bathroom` meter is split into two independent biological deficit needs: **`Bladder`** (liquid waste / urinary urgency, rising with time and beverage intake) and **`Solids`** (solid waste / bowel urgency, rising with time and food/meal digestion).
- **Biological Needs Can Exceed 100 (`0..500`)**:
  - Biological deficit needs (`bladder`, `solids`, `hunger`, `thirst`, `libido`, `sleep_debt`, `warmth`, `social`, `pain`) are no longer hard-clamped at `100`—they can continue rising above `100` when ignored or delayed.
- **Over-100 Dramatic Involuntary Crisis vs. Willpower Expenditure**:
  - Whenever a primary drive (`bladder`, `solids`, `hunger`, `thirst`, or `libido`) rises **above 100**, the body attempts a **dramatic involuntary action** to satisfy the need (`evaluate_over_100_needs_and_willpower`).
  - **Willpower Prevention (with Cost)**: If the character has sufficient `willpower`, **Willpower prevents the involuntary action**, but **spends Willpower** proportional to how far above 100 the need has climbed (`wp_cost = max(10, min(65, 10 + round((val - 100) * 0.85)))`), emitting a `[WILLPOWER STRAIN]` warning.
  - **Involuntary Failure When Willpower Is Exhausted**: Once `willpower` is insufficient to cover the strain, `willpower` drops to `0` and the dramatic involuntary crisis triggers immediately:
    - **`bladder > 100`**: Dramatic involuntary bladder release on the spot—`bladder` resets to `0` and spawns a high-coverage **`Urine`** surface contaminant on lower clothing and legs.
    - **`solids > 100`**: Dramatic involuntary bowel accident on the spot—`solids` resets to `0` and spawns a high-biohazard **`Excrement`** surface contaminant on lower clothing and skin.
    - **`hunger > 100` / `thirst > 100` / `libido > 100`**: Starvation, dehydration, or uncontained arousal overrides conscious restraint, forcing an involuntary compulsion to devour the nearest edible scrap, scramble for any liquid source, or recklessly pursue libidinal release.

### 3.26 Deterministic Contaminants, Subjective One-Word Hygiene Description & Open-Wound Biohazard Infection (`/hygiene`, `/health`)
- **Deterministic Turn-by-Turn Contaminant Updates (`surface_contaminants`)**:
  - Every turn, `extract_deterministic_turn_contaminants` scans narrative events, environmental heat (`warmth >= 65`), bathing/washing actions, and any over-100 bladder/solids accidents to deterministically add, accumulate, or clear specific contaminants: **`Sweat`**, **`Mud`**, **`Dust & Grime`**, **`Water & Dampness`**, **`Oil & Grease`**, **`Sticky Residue`**, **`Blood`**, **`Raw Sewage`**, **`Vomit & Bile`**, **`Urine`**, and **`Excrement`**.
- **One-Word Subjective Hygiene Description (`hygiene_word`)**:
  - Hygiene is **not** displayed in the HUD as a raw number (`Filth: X/100`), but as a **one-word subjective description** (`[Hygiene: <word>]`) of how the character personally feels about their cleanliness (`determine_subjective_hygiene_word`), evaluated by filtering active contaminants through the character's fastidiousness tier (`infer_hygiene_fastidiousness_tier`):
    - **Fastidious Characters** (`fastidious`, neat freak, aristocrat, twice-daily bather): Have a very low threshold, immediately reporting **`Slightly_Dusty`**, **`dusty`**, **`sweaty`**, **`muddy`**, **`sticky`**, or **`ICK!`** at even trace (`1%+`) contamination.
    - **Unbothered / Non-Hygienic Characters** (`unbothered`, rugged scavenger, rarely bathes, doesn't care about hygiene): Report **`Unbothered_Sweaty`**, **`Unbothered_Muddy`**, or **`Unbothered_Dusty`** when carrying non-objectionable **`Sweat`**, **`Mud`**, or **`Dust`** (never **`Clean`** while any contaminant is present!), and react with **`ICK!`** or **`bloody`** as soon as an **objectionable** biohazard contaminant is present (**`Raw Sewage`**, **`Excrement`**, **`Urine`**, **`Vomit`**, **`Blood/Gore`**).
    - **Contaminant-Strict Non-`Clean` Invariant (`SUB-49`)**: Whenever **any** non-zero surface contaminant (`coverage_level > 0`) exists on skin, hair, or clothing, the overall rating **never** yields **`Clean`** (nor spotless synonyms like `Spotless`, `Fresh`, `Pristine`, `Immaculate`, `Spiffing`, `Optimal`, nor ambiguous `fine`/`okay` that hides active grime), even if `[HUD_SYNC]` emits `hygiene=Clean`. Creative character-voiced LLM variants are preserved only when truthful to the character's actual contaminant state.
- **Objective Contaminant Effects & Open-Wound Septic Infection (`evaluate_contaminant_open_wound_infections`)**:
  - **Regardless of how the character subjectively feels** (`fine` vs. `ICK!`), active contaminants always exert their objective biological and social effects. If a character has an open wound (`cut`, `laceration`, `gash`, `puncture`, `gunshot`, `bite`, `abrasion`, `slash`, `burn`) in `injuries_and_diseases` and is exposed to **`Raw Sewage`**, **`Excrement`**, **`Gore`**, or **`Mud`**, the contaminant deterministically infiltrates the wound and triggers a **`Septic Wound Infection (<Wound> — <Contaminant>)`** with rising fever, pus, and `+12..+20` pain contribution.
- **Co-Located `[Present: ...]` HUD Accuracy**:
  - Strips trailing parenthetical activity annotations from `[HUD_SYNC: present="Name (activity)"]`, auto-registers and co-locates any NPC speaking on-screen via `[VOICE: Name | ...]`, and matches hierarchical sub-locations (e.g., `"Rusty Anchor Tavern"` <-> `"Rusty Anchor Tavern - Bar"`) so `[Present: Alone]` never appears when NPCs are in the room.

### 3.27 Continuous Ongoing Action & Multitasking Continuity Engine (`/actions`, `/ongoing`)
- **Explicit Persistent Ongoing Actions Table (`ongoing_actions`)**:
  - Continuous actions and processes started by the player character are explicitly persisted across turns (`action_key`, `action_title`, `category`, `channels_json`, `posture_mode`, `location`, `requires_same_location`, `requires_consciousness`, `is_multitaskable`, `progress_pct`, `started_turn`, `last_continued_turn`, `turns_active`, `elapsed_hours`, `status`, `discontinued_reason`).
  - Examples of tracked ongoing actions include **starting/running ventilation pumps**, **sitting on the floor cradling another person**, **decrypting a device**, **medically treating a person**, **cooking food**, **looking at a television**, **talking to someone**, **sitting at a table**, and **running a marathon**.
- **Anti-Restart Narrative Continuity Directive**:
  - Every turn while an action remains active (`status = 'Continuing'`, `turns_active > 1`), the engine injects `[SUB-26: ONGOING CONTINUOUS ACTIONS & MULTITASKING CONTINUITY LEDGER]` into the Game Master prompt with an explicit anti-restart invariant instructing the narrator to portray the action as **already in progress / continuing from the previous turn**—never narrating the character starting or turning it on all over again.
- **Multitasking & Alternating Between Compatible Continuous Actions**:
  - Characters can multitask and alternate smoothly between compatible continuous actions occupying complementary channels (`hands_intermittent`, `visual`, `vocal`, `posture`, `autonomous_process`), such as **cooking food**, **looking at a television**, and **talking to someone** in the same room, or **sitting on the floor cradling another person** while **medically treating** and **talking to** them while **ventilation pumps** run and a **device decrypts**.
- **Feasibility, Discontinuation & Latest-Action Precedence**:
  - When a newly specified action or spatial movement makes it impossible to continue one or more existing ongoing actions, **the latest specified action takes precedence** and the incompatible older actions are explicitly marked `Discontinued` with a clear `discontinued_reason`:
    - **Going to Sleep (`Sleep_Unconscious`)**: Discontinues all conscious personal actions (e.g., **watching television**, **cooking food**, **talking to someone**, **sitting at a table**), while autonomous processes (e.g., **running ventilation pumps**, automated **decrypting a device**) continue running.
    - **Moving Out of the Room (`new_location != action.location`)**: Discontinues room-bound personal actions (e.g., **watching television**, **cooking food**, **sitting at a table**).
    - **Mutually Exclusive Posture / Locomotion**: Discontinues incompatible posture/locomotion actions (e.g., **sitting at a table** or **sitting on the floor cradling someone** is discontinued when **running a marathon** is specified; the latest specified action continues into the next turn).
  - Inspect or manage ongoing actions interactively via `/actions` (or `/ongoing`), `/actions start <action>`, `/actions stop <keyword>`, or `/actions clear`.

### 3.28 Player-Only Clock Advancement, NPC Hibernation & Collective NPC Group / Swarm Decision Engine (`/hibernate`, `/groups`, `/swarm`, `/npcs`)
- **Player-Only World Clock Advancement (`estimate_player_action_time_window_hours` & `clamp_world_clock_update_to_player_action`)**:
  - **Strict Player-Driven Clock Gate**: **Only the player's action advances `world_clock`**. Autonomous NPCs never advance global time; instead, `handle_play_turn` reconciles the player's action duration first (`player_turn_elapsed_hours`, e.g., `0.05h–0.25h` / `3–15 minutes` for standard dialogue, room actions, or combat turns unless the player explicitly sleeps overnight or specifies a multi-hour wait/travel) and passes that bounded slice to `run_autonomous_npc_turns_parallel(..., player_turn_elapsed_hours=player_slice_hrs)`.
  - **Backward-Jitter Wraparound & NPC Busy-Timer Isolation**: Prevents 1–5 minute backward LLM clock jitters (e.g., `08:05` -> `08:00`) from wrapping `(new_mins - prev_mins) % 1440` into `+23.92 hours` (`days_rolled = 1`), and prevents autonomous NPC `action_duration_hours` / `[BUSY until ...]` tags from inflating State Sync or Narrator `[HUD_SYNC: +hours=...]` into full-day time jumps.
- **Explicit NPC Hibernation for Performance (`/hibernate` & `/npcs hibernate`)**:
  - Individual NPCs (or all off-screen NPCs via `/hibernate offscreen`) can be placed into explicit hibernation (`people.is_hibernating = 1`, `hibernation_reason`, `wake_condition`), or choose to enter hibernation autonomously (`NPCActionOutcome.enter_hibernation = True`) when idle off-screen.
  - Hibernating NPCs consume **0 LLM calls** during regular autonomous turns and automatically wake (`evaluate_auto_wake_hibernating_npcs`) as soon as the player enters their location or interacts with them by name (or when manually woken via `/hibernate wake <Name|all>`).
- **Collective NPC Groups / Swarms / Hordes / Herds / Flocks (`/groups` & `/swarm`)**:
  - When NPCs are grouped (`npc_groups` table & `people.group_key`)—such as a **Horde of Zombies**, a **Herd of Cows**, a **Flock of Geese**, a **Swarm of Drones**, a **Pack of Wolves**, or a **Tactical Guard Squad**—the entire collective makes a **singular movement or action decision per turn** (`_simulate_collective_npc_group_decision` -> `CollectiveGroupActionOutcome`) in **1 LLM call** instead of $N$ separate calls.
  - **Dynamic Grouping & Ungrouping (`group_action_operation`)**: Collective groups and individual NPCs can dynamically **group / merge** (`'merge_nearby'`, `/groups create <GroupName> | <member1, member2> | count=N`), **split off members** (`'split_members'`, `/groups ungroup <GroupName> | <member1>`), or **dissolve / ungroup completely** (`'ungroup_all'`, `/groups dissolve <GroupName>`).

### 3.29 Simultaneous Narrative Resolution of NPC & World Event Actions (`SUB-28` — Live Occurrence, Never Aftermath-Only)
- **Sequential Turn Resolution vs. Simultaneous Narrative Reality (`pending_simultaneous_occurrences_json`)**:
  - Although the simulation engine resolves player turns, scheduled world events (`resolve_due_world_events_with_causality`), and autonomous individual/collective NPC turns (`run_autonomous_npc_turns_parallel`) in a sequential order at the end of each turn, **narratively the player, NPCs, collective groups, and world events are all acting at the exact same time**.
  - Whenever an autonomous NPC (`apply_npc_action_outcome`), a collective NPC group (`_simulate_collective_npc_group_decision`), or a scheduled world event (`_evaluate_and_resolve_single_world_event`) commits an external action or triggers between the end of a player turn and the beginning of the next player turn, the engine records a structured `SimultaneousTurnOccurrence` entry into `world_state['pending_simultaneous_occurrences_json']` (`build_simultaneous_occurrence_record`).
- **Live Present-Tense Occurrence Directive (Never Skipping to Aftermath-Only)**:
  - Previously, because end-of-turn NPC actions and world events updated `locations`, `people.backgrounds_and_wants`, and `npc_memories` (`[STM]`) before the next turn's prompt was assembled, the Game Master LLM saw those state changes as already completed in the past and only described their **aftermath** (e.g., describing the dust or cracked walls after an NPC caused a concussive tremor, rather than the tremor itself occurring).
  - With `SUB-28`, `convert_aftermath_to_simultaneous_occurrence_directive` and `format_simultaneous_turn_occurrences_block` inject an explicit `=== SIMULTANEOUS NPC & WORLD EVENT ACTIONS OCCURRING THIS TURN (SUB-28 — LIVE OCCURRENCE, NEVER AFTERMATH-ONLY!) ===` block directly into the Game Master prompt (and badge the corresponding `[MODULE: ACTORS]`, `[STM]`, and `[MODULE: ATLAS]` entries as `[SIMULTANEOUS ACTION OCCURRING THIS TURN]`), instructing the Narrator to describe the **actual live occurrence** of the NPC action or world event unfolding simultaneously with the player's action in real time.
- **3-Tier Spatial & Sensory Relevance Classification (`classify_simultaneous_occurrence_relevance`)**:
  - **`DIRECT_SCENE_SIMULTANEOUS`**: Actions or events occurring in the player's current location, arriving at or departing from the player's location, directly targeting the player, or having global scope are woven directly into the immediate on-screen action.
  - **`PERCEPTIBLE_ENVIRONMENTAL_SIMULTANEOUS`**: Actions or events in another room or sector that generate wide-area seismic, acoustic, structural, or broadcast phenomena (`PERCEPTIBLE_CROSS_LOCATION_PHENOMENA_KEYWORDS`—such as an NPC or world event causing a **concussive tremor**, **shockwave**, **explosion**, **siren/klaxon**, **lockdown**, **blackout**, or **storm front**) are narrated occurring live in real time as the player acts.
  - **`OFFSCREEN_PARALLEL_SIMULTANEOUS`**: Concurrent actions in separate locations without cross-location sensory bleed are tracked in parallel and immediately promoted to direct live narration if the player moves toward, observes, or communicates with that actor or location during the turn.
- **Automatic Turn-Cycle Queue Consumption**:
  - Once the Game Master weaves the queued simultaneous occurrences into the player's turn narrative, `handle_play_turn` clears the consumed batch (`clear_pending_simultaneous_occurrences`) right before the end-of-turn world event and NPC autonomy phase queues the next turn's simultaneous occurrences.

### 3.30 Optional Antagonist Establishment, Difficulty-Gated Grace Period, Hostility Trigger Confirmation & Adjustable Gemma-Safe Thinking Engine (`SUB-29` — `/antagonist`, `/settings thinking_mode`)
- **Optional Antagonist Establishment at Game Start (`antagonist_established`)**:
  - The primary antagonist **may or may not be established at the beginning of a game** (`campaigns.antagonist_established`).
  - During the New Game Wizard (`run_new_game_wizard`), you can specify a named primary antagonist or leave the antagonist **unestablished** at game start (`none`, `unestablished`, `later`, or `tbd`). When unestablished, the campaign starts without a predetermined primary antagonist until one emerges organically from the story or is established via `/antagonist establish <Name> | <Summary>`.
- **Difficulty-Gated Grace Period vs. Immediate Hostilities (`antagonist_hostilities_active` & `is_difficulty_above_standard`)**:
  - **Standard Difficulty and Below (`Story / Relaxed`, `Easy / Narrative`, `Casual`, `Standard`, `Normal`)**:
    - At the beginning of the game, the antagonist **does not actively act against the player** (`antagonist_hostilities_active = 0`).
    - A **Grace Period** (`GRACE_PERIOD_NON_HOSTILE` / `UNESTABLISHED_GRACE_PERIOD`) is active so the player can explore, get acquainted with the world, and inhabit their player character without hostile interference from `generate_antagonist_move` or autonomous NPC turns (`_simulate_single_npc_decision`).
  - **Difficulties Above Standard (`Challenging / Tactical`, `Hard`, `Hard / Gritty`, `Brutal / Simulationist`, `Nightmare`, `Extreme`, `Lethal`, `Impossible`)**:
    - `is_difficulty_above_standard(difficulty)` evaluates to `True`: the antagonist is **free to conduct hostile actions immediately** from Turn 1 (`antagonist_hostilities_active = 1`), and the Antagonist LLM automatically enables its **thinking feature** (`resolve_effective_thinking_config`).
- **Hostility-Activating Trigger Action Expressed at World Creation & First-Attempt Confirmation (`antagonist_trigger_action`)**:
  - On `Standard` difficulty and below, an explicit **hostility-activating action** (`campaigns.antagonist_trigger_action`, configurable in the wizard or auto-synthesized by `build_default_antagonist_trigger_action`) is expressed to the player in the opening narrative and startup banner at the beginning of the world.
  - When the player tries to commit that hostility-activating action for the first time (`detect_antagonist_trigger_action_attempt`), `handle_play_turn` pauses before executing the turn and prompts:
    - `Are you sure that you want to begin the struggle against <Antagonist>? [y/N]:`
  - If the player declines (`n`), the action is cancelled without advancing the world clock (`0.00h`) and the grace period continues. Once the player confirms (`y`), `activate_antagonist_hostilities` sets `antagonist_hostilities_active = 1` and the antagonist begins active hostile operations against the player.
  - You can also inspect or manage the grace period and trigger action at any time via `/antagonist`, `/antagonist activate`, `/antagonist grace`, `/antagonist trigger <new_action>`, or `/antagonist establish <Name> | <Summary>`.
- **Adjustable Gemma-Safe Thinking Engine (`thinking_mode`, `ollama_thinking`, `antagonist_thinking`, `antagonist_thinking_budget`)**:
  - Not all LLMs support native API thinking parameters (`thinking: true` in Ollama or `ThinkingConfig` in Gemini)—in particular, **Gemma** models (`gemma`, `gemma2`, `gemma3`, `gemma-2`, `gemma-3`, `shieldgemma`, `codegemma`, `recurrentgemma`) and smaller non-reasoning models reject native API thinking flags with HTTP 400 errors.
  - `resolve_effective_thinking_config` provides four adjustable settings in `/settings` and `~/.EternalFiction.json` (`ollama.thinking`):
    - **`thinking_mode` / `ollama_thinking`**: `"auto"` (default — uses `"native"` API thinking for models that support it such as `qwq`, `deepseek-r1`, `qwen3`, and `gemini-2.5/3`, and automatically switches to `"prompt_scratchpad"` `<think>...</think>` reasoning for **Gemma** and other non-native models), `"on"` (enable thinking for all calls, auto-selecting native vs. Gemma-safe prompt scratchpad), `"off"` (disable thinking globally across all models), `"prompt_scratchpad"` (force Gemma-safe `<think>...</think>` prompt reasoning without sending native API thinking parameters), or `"native"` (force native API thinking parameters).
    - **`antagonist_thinking`**: `"above_standard"` (default — automatically activates antagonist thinking on difficulties above Standard), `"on"` (always enable antagonist thinking), `"off"` (disable antagonist thinking even on Hard/Brutal), or `"auto"` (follow global `thinking_mode`).
    - **`antagonist_thinking_budget`**: Adjustable token budget (`"4096"` default, or `"0"` to disable) for models supporting explicit thinking token budgets.
  - In addition, `_execute_ollama_call` includes an automatic **HTTP 400 native-thinking retry fallback** that strips `"thinking": True` and retries seamlessly if a custom self-hosted Ollama model rejects the native thinking parameter, and strips `<think>...</think>` scratchpad blocks before JSON schema parsing so structured outputs remain 100% valid.

### 3.31 Persistent Turn Resolution Timing Telemetry, Clean `[Present: Name1, Name2]` HUD Banner & Multi-Category Alphabetical `/help` Catalog (`SUB-30` — `/help`, `/presence`)
- **Persistent Turn Resolution Timing Telemetry (`TurnResolutionSpinner.stop` & `format_turn_resolution_timing_summary`)**:
  - **Per-Phase Spinner Completion Lines Stay on Screen**: Instead of erasing the spinner line with `\r\033[K` when a phase finishes, `TurnResolutionSpinner.stop()` leaves each completed resolution phase visible on screen with its final duration and a newline (`  [✓] Resolving turn (1/3: Generating narrative)... (3.12s)`, `  [✓] Resolving turn (2/3: Compiling audio, TTS & scene)... (1.05s)`, `  [✓] Resolving turn (3/3: State sync, world events & NPC autonomy)... (2.18s)`).
  - **Post-Turn Total & Phase Breakdown Summary**: At the end of every turn, `handle_play_turn` displays both `TurnTime: 6.35s` in the `[HUD | ...]` banner and a dedicated persistent performance line (`[Turn Resolution Time: 6.35s total (Narrative: 3.12s | Media/TTS: 1.05s | State Sync, Events & NPCs: 2.18s)]`).
- **Clean `[Present: Name1, Name2]` HUD Banner (`format_present_names_banner`)**:
  - Eliminates redundant parenthetical activity suffixes such as `[Present: Clara (Present in scene), Julian (Present in scene)]` from the post-turn HUD line.
  - When characters are present, the HUD banner lists only their names (`[Present: Clara, Julian | Last Speaker: Clara]` or `[Present: Clara, Julian]`), and displays `[Present: Alone]` when no one is present. Detailed per-character observed activities and perception hints remain available in `/presence`.
- **Multi-Category Alphabetically Sorted `/help` Command (`HELP_COMMAND_CATEGORIES` & `format_categorized_help_catalog`)**:
  - Organizes all slash commands into five categories: **Administrative**, **Worlds**, **Character**, **Utilities**, and **Exports**, sorted strictly in alphabetical order (`A–Z`) within each category.
  - Commands that naturally span multiple domains exist in all relevant categories (e.g., `/world` in both **Worlds** and **Exports**; `/analysis` in **Administrative**, **Utilities**, and **Exports**; `/screenplay` in **Utilities** and **Exports**; `/audit` and `/settingswrite` in **Administrative** and **Exports**; `/chronicle` in **Worlds** and **Exports**; `/hibernate` and `/groups` in **Administrative**, **Worlds**, and **Character**; `/antagonist`, `/campaigns`, `/endgame`, `/newgame`, `/npcs`, `/presence` in **Worlds** and **Character**) so commands are easy to find without pigeonholing.
  - Supports `/help` (displays all 5 categories sorted A–Z) as well as `/help <category>` (`/help administrative`, `/help worlds`, `/help character`, `/help utilities`, `/help exports`) or `/help <keyword>` to filter commands.

### 3.32 Environmental & Structural Transition Completion Anchor, Destination-State Location Sync & `/fix seal|tremors` Command (`SUB-31` — `/fix seal`, `/fix tremors`, `/fix transition`, `/fix location_status`)
- **Root-Cause Elimination of Recurring Structural / Environmental Transition Loops (`consume_simultaneous_occurrences_and_reconcile_transitions`)**:
  - Previously, when an autonomous NPC action, world event, or narrative phase triggered a dramatic environmental or structural transition—such as a **biological concrete seal** forming over a doorway, a **concussive phase-shift / earth-shattering tremor**, a **bulkhead lockdown**, or a **room conversion into a sealed sarcophagus**—three things could cause the engine to get stuck in a `'Transitioning'` loop:
    1. `SUB-28` forced live present-tense narration of the queued occurrence, but if State Sync (`extract_state_deltas`) failed to update `[MODULE: ATLAS] locations` to its permanent `'Sealed'` destination state, the database continued presenting the room in its pre-sealed state on the next turn.
    2. `apply_npc_action_outcome` wrote the one-shot action string into `people.current_ongoing_action` and `people.current_activity` even when `busy_until = 0.0`, and `clear_pending_simultaneous_occurrences()` did not expire `people.current_ongoing_action` after narration.
    3. Seeing the recent narrative turns describing the sealing process alongside an un-sealed `locations` row in `[MODULE: ATLAS]`, the Game Master LLM and autonomous NPCs re-simulated the sealing process and concussive tremors every turn.
- **Deterministic Completion Anchor & Automatic Destination-State `[MODULE: ATLAS]` Sync (`extract_completed_environmental_transitions` & `completed_environmental_transitions_json`)**:
  - Immediately after a turn's narrative is generated (`handle_play_turn` step `0b`), `consume_simultaneous_occurrences_and_reconcile_transitions` performs three atomic steps:
    1. **Expires Consumed One-Shot NPC Ongoing Actions**: Clears `people.current_ongoing_action` and resets `people.current_activity` to `'Present in scene'` for any NPC whose queued simultaneous occurrence just finished narrating and whose `busy_until` timer has expired (`<= current_total_hours`).
    2. **Extracts & Anchors Completed Environmental Transitions**: Scans the consumed simultaneous occurrences and generated narrative via `extract_completed_environmental_transitions` (`ENVIRONMENTAL_TRANSITION_RULES`: `biological_concrete_seal`, `concussive_phase_shift_tremor`, `structural_lockdown_seal`, `atmospheric_depressurization_flood`, `structural_collapse_breach`) and persists a permanent completion record in `world_state['completed_environmental_transitions_json']`.
    3. **Forces `[MODULE: ATLAS] locations` into its Permanent Destination State**: Updates the current room's `locations.current_status` (e.g., `'Sealed (Biological Concrete Seal Complete — Static Sealed Environment)'`) and `locations.description` so the database immediately reflects the completed destination state.
- **3-Layer Duplicate Re-Simulation Blockade (Queue Guard, Autonomous NPC Prompt & Narrator Rule `11d`)**:
  - **Queue Guard (`is_duplicate_of_completed_transition` in `enqueue_simultaneous_occurrence`)**: Blocks autonomous NPCs, collective groups, and world events from re-queueing an environmental transition that has already completed at that location unless the action explicitly breaks, unseals, breaches, or reverses the seal.
  - **Autonomous NPC & Antagonist Prompt Injection**: Injects `format_completed_environmental_transitions_block` into `[MODULE: ATLAS]`, `_simulate_single_npc_decision`, and `generate_antagonist_move` so NPCs treat the seal/transition as an already-accomplished fact.
  - **Narrator Prompt Rule `11d` & State Sync Rule `5`**: Injects `=== COMPLETED ENVIRONMENTAL & STRUCTURAL TRANSITIONS (SUB-31 — PERMANENT DESTINATION STATE; DO NOT RE-SIMULATE!) ===` directly into `generate_turn_or_research` and instructs `extract_state_deltas` to always write the post-transition destination state to `locations`.
- **Bounded Turn-Age `[MODULE: CHRONOS]` Active Event Display (`filter_and_stamp_chronos_events_by_turn_age` & `max_event_display_turn_age`)**:
  - Every `events` row records `recorded_turn` alongside `event_id`.
  - In `[MODULE: CHRONOS]` Tier 1, `filter_and_stamp_chronos_events_by_turn_age` computes `turn_age = max(0, current_turn - effective_recorded_turn)`:
    - Events within `1 <= turn_age <= max_event_display_turn_age` (default **`12` turns**, configurable via `/settings max_event_display_turn_age <N>`) are explicitly stamped `[Turn #T (N turn(s) ago) — COMPLETED PAST EVENT: Onset concluded; do not re-trigger or re-narrate as happening right now]`.
    - Once `turn_age > max_event_display_turn_age`, individual events **cease displaying** in the Tier 1 active window so incrementing turn age never gets out of hand (older history remains summarized in Tier 2 Compressed Chapter Epochs).
  - Similarly, `scheduled_world_events` filters out `Completed`, `Triggered`, and `Expired` rows from the active prompt context so completed one-shot events never linger as active triggers.
- **Strict Separation of Social `disposition` vs. Character-Specific Timed Conditions with Stacking Stochastic Recovery (`character_timed_conditions`, `/conditions`)**:
  - **`people.disposition` Preserves Social Attitude**: `separate_social_disposition_from_acute_condition` prevents State Sync or narrative extraction from overwriting an NPC's social attitude toward the player/scene (`'Allied / Protective'`, `'Friendly'`, `'Hostile'`, `'Neutral'`) with acute physical/neurological crisis strings such as `'NEURAL_STATIC_WHITE_OUT'`, `'STUNNED'`, `'CONCUSSED'`, `'COMA'`, `'PARALYZED'`, or `'RECOVERING_FROM_IMPACT'`. Being stunned or concussed never resets an NPC's social disposition toward the player.
  - **Multi-Turn Character-Specific Timed Conditions (`character_timed_conditions`)**: Any intercepted acute crisis token is automatically migrated into `character_timed_conditions` with a multi-turn lifecycle (`stage = 'Acute'` -> `'Recovering'` -> `'Resolved'`, `remaining_turns` e.g. `12` turns for a coma or `2–4` turns for neural static/stun/concussion, and `base_recovery_prob`).
  - **Stacking Stochastic Recovery (`evaluate_stochastic_timed_condition_recovery`)**: Neither medical care, adrenaline, nor memory activation is a deterministic guarantee; instead, they combine additively via a **stacking stochastic probability roll** each turn (clamped to `[0.02, 0.95]`):
    $$P(\text{advance/recover}) = \text{clamp}_{[0.02,\,0.95]}\!\Big(p_{\text{base}} + p_{\text{medical}} + p_{\text{adrenaline}} + p_{\text{memory\_w2}}\Big)$$
    where **good medical care** contributes up to `+0.35`, **adrenaline / stimulants** contribute up to `+0.25`, and **activating strong associative memories** ($P(\text{activate}) = w^2$ from `SUB-25`) contributes up to `+0.30`.
- **Movement-Safe Consecutive-Turn Narrative Repetition / "Stuck Time" Detector (`detect_narrative_repetition_loop`)**:
  - Compares the last $K \ge 2$ turns in `turn_history` to detect when the narrator is stuck re-describing the same instantaneous impact, sealing, or crisis onset at the same location while the DB clock advances.
  - **Traversal / Room-Walking Exemption**: Automatically exempts turns where the player changes location (`current_location != previous_location`) or issues movement/traversal commands (`"go north"`, `"walk"`, `"enter"`, `"move through"`, etc.), so repetitive room-walking prompts never trigger a false loop detection.
- **Interactive `/fix` & `/conditions` Subcommands (`/fix loop`, `/fix settle`, `/fix seal`, `/fix tremors`, `/fix transition`, `/fix location_status`, `/conditions`)**:
  - **`/fix loop [summary]`** (or **`/fix settle [summary]`**): General one-command crisis/loop settler for any ongoing session crisis—migrates all acute crisis tokens out of `people.disposition` into `Recovering` timed conditions (restoring social dispositions), anchors the current location's post-event destination status in `[MODULE: ATLAS]`, and clears stale simultaneous occurrences.
  - **`/fix seal [location] [directive]`** (or **`/fix tremors [location]`**): Immediately anchors the Biological Concrete Seal & Concussive Phase-Shift as **COMPLETE & PERMANENT** for the current room (or specified location), migrates acute NPC dispositions to timed conditions, and halts recurring seal/tremor re-simulations.
  - **`/fix transition <directive>`** & **`/fix location_status <new_status> [| <description_append>]`**: Manually anchor custom completed environmental transitions or location statuses.
  - **`/conditions [status|add <Char>|<Cond>|<Turns>|recover <Char> [med|adrenaline|memory]|clear]`**: Inspect or manage character-specific timed conditions and trigger stacking stochastic recovery rolls.

### 3.33 Pre-Outcome Reflexes, Training & Tactical Preparedness Contingency Engine (`SUB-32` — `/tactics`, `/prepare`, `/reflexes`)
- **Pre-Outcome Resolution Before Hazard or NPC Action Finalization (`resolve_pre_outcome_reflex_and_tactical_reaction` & `evaluate_pre_outcome_reactions_for_turn`)**:
  - Previously, when an NPC action or world event occurred (such as concussive tremors harming Clara while Julian tried to protect her), the incoming outcome was effectively settled in the narrative context before the player character or allied NPC had an opportunity to react.
  - With `SUB-32`, the **Reflex, Training & Tactical Preparedness Check executes BEFORE any incoming simultaneous NPC action, collective group action, or environmental hazard outcome is finalized**, and injects `=== PRE-OUTCOME REFLEX & TACTICAL PREPAREDNESS REACTIONS (SUB-32 — APPLY BEFORE FINALIZING OUTCOME!) ===` directly into the Game Master prompt.
- **Natural Reflexes & Training Influenced by Both Attributes/Skills and Physiological/Condition State (`compute_character_reflex_and_training_profile`)**:
  - Every character's `effective_reflex_score` and category scores (`dodge`, `parry`, `return_fire`, `counterspell`, `defend_someone`, `take_cover`) are computed from **both sets of conditions**:
    1. **Attributes & Combat/Defensive Training Skills**: Natural agility/reflexes plus specific training in **dodging**, **parrying**, **returning fire**, **counterspelling**, **defending/shielding someone**, **taking cover**, and **multi-threat tactical drills**.
    2. **Physiological & Active Timed-Condition State**: Boosted by an acute **adrenaline surge** (`+0.08..+0.12`), and penalized by high **pain**, **sleep debt / fatigue**, low **energy**, or active **character timed conditions** (`Acute` stun/white-out/concussion/coma or `Recovering` post-impact state).
- **4-Tier Tactical Preparedness Specificity Curve (`score_tactical_preparedness_specificity`)**:
  - Players can issue tactical contingency orders to their player character or to other characters via `/tactics` (aliases `/prepare`, `/reflexes`) or natural language in play prompts (e.g., *"Julian, protect Clara from concussions"*, *"Shoot at giant bugs when they appear"*, *"Take cover when getting shot at"*, *"Dodge the rolling boulder!"*).
  - More specific orders grant a substantially stronger preparedness bonus:
    - **`Tier 1 — Truism / Platitude (+0% to +3%)`**: Vague platitudes such as *"Be prepared for anything!"* or *"Expect the unexpected."* provide virtually zero tactical benefit.
    - **`Tier 2 — General Stance (+15% to +25%)`**: Broad stances with a general action or target but no specific trigger (e.g., *"Protect Clara"*, *"Watch for enemies"*, *"Stay on guard"*).
    - **`Tier 3 — Specific Trigger + Action (+35% to +50%)`**: Clear conditional trigger paired with a concrete tactical action (e.g., *"Shoot at giant bugs when they appear"*, *"Take cover when getting shot at"*, *"Protect Clara from concussions"*, *"Dodge the rolling boulder!"*).
    - **`Tier 4 — Precision Tactical Contingency (+55% to +75%)`**: Explicit trigger, concrete defensive/counter action, named target/ward or directional vector, and environmental anchor (e.g., *"Julian, brace and shield Clara's head whenever a concussive tremor or phase-shift starts in the Stabilization Ward"*).
- **Similarity-Aware Multi-Contingency Dilution & Tactical Confusion (`compute_tactical_contingency_dilution_and_confusion`)**:
  - Watching for multiple contingencies simultaneously is evaluated by comparing **trigger token similarity** and **action category diversity**:
    - **Similar Criteria & Unified Action (Minimal Dilution)**: Preparing to shoot `"badguy1"`, `"badguy2"`, and `"badguy3"` who look similar and share the same `"return_fire"` action incurs minimal dilution (`~2–4%` total).
    - **Disparate Criteria & Conflicting Actions (Tactical Confusion)**: Watching for several unrelated triggers paired with different physical actions—such as *"fire if you see a red balloon, duck if you see a giant elephant, dodge the falling piano, and kick the flying squirrel"*—creates high cognitive-switching entropy. Unless offset by high `multi_threat_training_score`, this triggers **Tactical Confusion** (`is_confused = True`), which can drive the net preparedness modifier **negative** and cause a **`CONFUSED_FUMBLE`** (hesitating or performing the wrong action at the critical moment).
- **Interest- & Faction-Aware NPC Compliance (`evaluate_npc_tactical_order_compliance`)**:
  - **Allied / Companion NPCs**: Automatically comply (`COMPLIANT_ALLY`, `1.0x` multiplier).
  - **Hostile / Rival NPCs**:
    - **Self-Interest Compliance (`COMPLIANT_SELF_INTEREST`)**: Hostile NPCs still listen and prepare when the warning/order is clearly in their own survival interest (e.g., *"Dodge the rolling boulder!"* or *"Take cover from the blast!"* prepares hostile NPCs to jump out of the boulder's path).
    - **Faction Loyalty Refusal (`REFUSED_FACTION_LOYALTY`)**: Hostile NPCs refuse orders to attack members of their own faction (e.g., ordering a hostile guard to shoot `"badguy1"` when `badguy1` is in their faction).
    - **Confused Friendly-Fire Exception (`COMPLIANT_CONFUSED_FRIENDLY_FIRE`)**: If a hostile NPC is currently confused (`is_npc_confused = True`, via neural static, flashbang, psychic disorientation, or multi-contingency tactical confusion), they can mistakenly comply with an order against their own faction!
- **Stacking Reflex + Preparedness Roll & 4-Tier Mitigation Outcomes (`resolve_pre_outcome_reflex_and_tactical_reaction`)**:
  - Reflexes and tactical preparedness stack (`combined_score = clamp(effective_reflex_score + net_preparedness_modifier - threat_difficulty, 0.02, 0.98)`) and resolve into four graded pre-outcome bands before the hazard or attack lands:
    1. **`TOTAL_MITIGATION_OR_COUNTER` (`100%` mitigation)**: The character or protector completely dodges, parries, counterspells, returns fire first, or shields the ward (e.g., Julian intercepts the concussive shockwave so Clara takes **zero** concussive harm).
    2. **`PARTIAL_MITIGATION_GRAZING` (`55%` mitigation)**: A glancing blow or dampened shockwave; severity is downgraded to minor strain/bruising and catastrophic status conditions (concussion/coma) are prevented.
    3. **`FAILED_REACTION` (`0%` mitigation)**: The threat is too fast or severe; the character attempts to react in the narrative but fails to prevent the full impact.
    4. **`CONFUSED_FUMBLE` (`-15%` penalty)**: Conflicting tactical instructions cause cognitive overload and a mistimed reaction.

### 3.34 4-Tier Dynamic Difficulty & Live Mid-Game Difficulty Switching Engine (`SUB-33` — `Story`, `Standard`, `Brutal`, `Hardcore` via `/difficulty` & `/settings difficulty`)
- **Live Mid-Game Difficulty Switching at Any Time (`apply_live_difficulty_transition`, `CampaignDatabase.set_campaign_difficulty`)**:
  - The difficulty level can be changed at any time by the player via `/difficulty <Story|Standard|Brutal|Hardcore>`, `/settings difficulty <level>`, or `/antagonist difficulty <level>`.
  - Changing the difficulty **instantly applies all settings** (`campaigns.difficulty`, `client_settings['difficulty']`, `world_state['difficulty']`, reflex/action modifiers, hint/escape rules, Antagonist LLM thinking mode, and invalidates any cached context so the very next turn enforces the new tier).
  - **Hostility Preservation Rule**: If antagonist hostility is already activated (`antagonist_hostilities_active == True`), **they remain hostile** when switching to any difficulty level—though setting the difficulty to **`Story`** immediately makes the hostile antagonist **comically incompetent** (`[POSTURE: COMICALLY_INCOMPETENT_HOSTILE]`).
- **The Four Canonical Difficulty Tiers (`get_difficulty_level_profile`)**:
  1. **`Story` (`+28` Reflex pts, `-20` Threat DC, `COMICALLY_INCOMPETENT`, `GUARANTEED_OBVIOUS_ESCAPE_WITH_WINK_WINK`)**:
     - The game is very easy and forgiving. The player character and their allies are extraordinarily lucky, generally successful in their actions, and the antagonist is often **comically incompetent**.
     - When in a difficult situation, there is **always a fairly obvious way to escape that is guaranteed to work**, sometimes highlighted with `"Wink wink:"` very obvious clues.
     - NPCs may be unrealistically accommodating to the player and bewilderingly obsequious.
     - On rare occasions (or when hopelessly cornered/desperate), the situation resolves itself in a **ridiculous *deus ex machina* fashion** (`evaluate_story_deus_ex_machina_event`), including canonical miracles such as:
       - **The $100 nVidia DGX Spark Flash-Sale Guard Stampede (`nvidia_dgx_spark_sale`)**: Surrounded by guards with no apparent escape, one of them receives a radio call: *"The nVidia DGX spark is on sale for 100 bucks each?"* All the guards look toward the one guard, wide-eyed and bewildered. *"Great gods..."* All at once, they start sprinting away, eager to order their most powerful machine for an outrageously great deal.
       - **The Serendipitous Banana Peel Slapstick Knockout (`banana_peel_slapstick_knockout`)**: Just as the antagonist circles the player character, gloating and exposing their entire plan, a banana peel suddenly appears beneath them. Unaware, the antagonist slips, falls backwards in slow motion with a face of distorted surprise and indignation, arms and legs flailing to fight gravity in vain, strikes the ground with a comical *FWAP* and knocks themselves out—while the player character's restraints magically fall off. What a serendipitous day!
       - **The Horizon Free Buffet & Non-Smelling Portapotties Miracle (`miracle_buffet_and_fresh_portapotties`)**: Starving and desperately needing to use the bathroom, the player character sees on the horizon an unbelievable sight: a free buffet with a line of portapotties! The buffet is packed with their favorite food and the bathrooms don't smell. How is this even possible? We must be absolutely favored by some greater power!
  2. **`Standard` (`+10` Reflex pts, `-8` Threat DC, `TACTICAL_AND_STRATEGIC_MISTAKES`, `HELPFUL_HINTS_NOT_GUARANTEED_FIRST_TRY`)**:
     - Not difficult. The player character and their allies often have the advantage in many situations.
     - The antagonist makes tactical and strategic mistakes.
     - In difficult situations, there are hints on how to escape, though they are **not guaranteed to work the first time**. No game-assisted *deus ex machina* situations occur here.
  3. **`Brutal` (`0` Reflex bias, `0` Threat DC mod, `COMPETENT_OCCASIONAL_MISTAKE`, `SUBTLE_HINTS_ONLY`)**:
     - Fair challenge. The player character and their allies are often evenly matched against their opposition, whether hostile NPCs or challenging situations.
     - The antagonist operates mostly to the best of their abilities (with Antagonist Thinking enabled), making only the occasional mistake.
     - Escape hints are **subtle**, with no *deus ex machina*.
  4. **`Hardcore` (`0` Reflex bias, `+6` Threat DC mod, `MAXIMALLY_COMPETENT_NO_DELIBERATE_MISTAKES`, `DIEGETIC_SUBTLE_EARLY_WARNING_NO_UNESCAPABLE_INSTANT_DEATH`)**:
     - Creates and simulates the world without considering the player, emphasizing strict accuracy to the setting and realism. Situations are **not shaped to accommodate the player at all**.
     - The player may encounter **realistically easy combat if they deliberately decide to attack harmless civilians** (followed by realistic witness panic and law-enforcement/faction security response via `SUB-20`).
     - The antagonist is **maximally competent and makes no deliberate mistakes**, pursuing their own interests in a true-to-character fashion.
     - **Extended Antagonist Anger & Relentlessness (`evaluate_hardcore_lethal_threat_and_antagonist_anger`, `antagonist_anger_turns`)**: If the player becomes a clear threat or annoyance, the antagonist becomes **angered for an extended period of time (`8–20` turns) and becomes relentless (`[POSTURE: RELENTLESS_VENDETTA]`) until the player is no longer apparently a threat**.
     - **Anti-Instant-Death Subtle Early-Warning Rule**: Even if a realistic situation would likely result in instant death, the engine **refrains from creating situations where the player character has no chance to escape, since it's no fun**. Hidden lethal threats (such as a distant hostile sniper, even if ideally concealed) always emit a subtle ambiguous diegetic cue first, such as:
       - *"There's some movement on a distant rooftop, must be some construction workers."*
       - *"There's a rustle in the nearby bushes, a squirrel maybe?"*
       - *"There's distant glint on the mountaintop, some skiers with tin foil hats perhaps?"*

### 3.35 Autonomous NPC Independent Lives, Off-Hours/Weekend Routines, Need Satisfaction & Combat-to-Peaceful Promotion (`SUB-34` — `NPCLifeAndRoutineSystem`, `npc_life_routines`)
- **Complex Independent Lives vs. Ephemeral Combat Spawns (`classify_npc_life_tier`)**:
  - Named, recurring, civilian, coworker, companion, and socially established NPCs default to **`life_tier = 'complex'`**, maintaining their own residence (`home_location`), daytime workplace/post (`work_or_duty_location`), preferred leisure venues, personal ambitions, multi-day projects, and occasional vacations in MariaDB (`npc_life_routines`).
  - Generic hostile-only encounters spawned purely for combat (bandits, ambushers, raiders, monsters) default to **`life_tier = 'combat_ephemeral'`** so combat encounters incur zero off-hours schedule overhead.
- **Combat-to-Peaceful Life Promotion (`promote_combat_npc_to_independent_life`, `promote_peaceful_combat_npcs_on_turn`)**:
  - Whenever a `combat_ephemeral` NPC is rendered peaceful—through negotiation, truce, parley, surrender, or capture-and-release—they automatically promote to **`complex`** and infer an independent residence, livelihood, daily schedule, and personal ambitions.
- **LLM-Inferred Background-Aware Daily, Off-Hours, Weekend & Vacation Routines (`infer_or_update_npc_life_routine_llm`, `evaluate_npc_scheduled_routine_state`)**:
  - Rather than remaining frozen outside a workplace or parking lot from 5 PM until 3 AM, autonomous NPCs transition across realistic daily windows (`morning_prep`, `work_or_duty`, `commute_and_meal`, `evening_leisure_or_ambition`, `night_sleep`) and weekend/off-hours windows (`weekend_project_or_leisure`, `vacation_away`) inferred by the LLM from each NPC's background, personality, budget, and setting.
  - Off-screen clock advances (`tick_offscreen_npc_life_routines_on_clock_advance`) relocate off-duty NPCs home or to leisure/vacation venues and satisfy hunger, thirst, hygiene, social, and sleep needs overnight.

### 3.36 Anticipatory Interdimensional Interloper Cross-World Anomaly Gate (`SUB-35` — `multiverse_player_anomaly_ledger`)
- **Strictly Zero Awareness in the Player's First World (`distinct_worlds_started >= 2`)**:
  - The Interdimensional Interloper cannot notice the player character during the player's first campaign world (`distinct_worlds_started < 2` strictly locks `noticed_pc = False` and `awareness_score = 0`).
- **Out-of-Place Cross-World Anomaly Pattern Requirement (`evaluate_interloper_cross_world_notice_gate`, `detect_out_of_place_world_anomalies`)**:
  - Even after starting a second (or later) world, mundane in-setting actions never alert the Interloper. Noticing requires actions **noticeably out of place for the current world** recorded in `multiverse_player_anomaly_ledger`:
    1. **`otherworldly_knowledge`**: Speaking about or acting upon knowledge, people, or events originating from another world.
    2. **`cross_world_item`**: Bringing, wielding, or trading physical items or currency from another world.
    3. **`grand_action_signature`**: Repeating signature grand-scale feats or systemic disruptions across multiple distinct worlds (`distinct_worlds_for_signature >= 2`).

### 3.37 Split-Stage LLM Game-State Delta Extraction Pipeline (`SUB-36` — `StructuredTurnExtractionPipeline`, `GeminiTurnDeltaExtractionMixin`)
- **Dedicated Structured Semantic Extraction Replacing Fragile Regex (`run_structured_turn_delta_extraction`)**:
  - Post-narrative state synchronization runs a dedicated schema-constrained LLM extraction pass producing `TurnChronosAndActivityDelta`, `TurnTacticalContingencyDelta`, and `TurnSpatialRoutineAnomalyDelta` prior to `CampaignStatePayload` reconciliation.
- **Automatic Context-Size Stage Splitting (`SPLIT_EXTRACTION_CONTEXT_CHAR_THRESHOLD = 3200`)**:
  - Compact turns (`< 3,200` chars) execute a single unified `CombinedTurnSemanticDelta` pass; larger multi-paragraph or multi-scene contexts (`>= 3,200` chars) automatically split into three focused parallel sub-stages (Chronos/Activities, Tactical Contingencies, and Spatial/Peaceful-NPC/Anomaly Deltas) to preserve extraction accuracy without context dilution.
- **Multi-Activity Chronos Decomposition & Strict Tactical Contingency Filtering**:
  - Sequential activities (`lifting weights` + `swimming` + `jumping rope`) sum realistically while `parallel_background` activities (`listening to a whole podcast` while exercising) overlap via `max(sequential_sum, parallel_max)` instead of collapsing compound workouts into 3 minutes.
  - Ordinary `if/else` thoughts (conversational plans, shopping choices, weather remarks, work schedules) are explicitly rejected from `SUB-32` tactical triggers unless grounded in genuine `combat`, `stealth_ambush`, `security_breach`, or `acute_hazard` threats.

### 3.38 Dedicated `LocationManager` Subsystem: Collision Disambiguation, Local-Object Lock & Physics Feasibility (`SUB-37` — `LocationManager`)
- **Global Location Registry, Duplicate Merging & Confusable Room Differentiation (`register_or_disambiguate_location`, `reconcile_and_deduplicate_location_catalog`)**:
  - Checks every newly introduced location name against all existing campaign locations. Genuinely identical duplicate rows (e.g., minor punctuation/article variants at the same site) are **merged** cleanly, whereas distinct rooms sharing generic nouns (`Office`, `Desk`, `Computer`, `Kitchen`, `Bedroom`, `Lobby`, `Parking Lot`) are **differentiated** with their parent building/owner qualifier (e.g., `Home Condo — Study Desk` vs. `Regional Workplace — Bullpen Desk`).
- **Local-Object Interaction Lock & Physics-Bounded Transition Feasibility (`resolve_local_object_interaction_lock`, `evaluate_transition_feasibility`)**:
  - Interacting with a ubiquitous local fixture (`computer`, `laptop`, `phone`, `bed`, `fridge`, `tv`, `shower`) without explicit cross-site travel locks resolution to the character's current building/site—preventing a condo computer interaction from teleporting the character 3 miles away to a workplace office computer.
  - Enforces speed-and-time feasibility (`distance / elapsed_hours <= max_mode_speed`) so characters bound by ordinary physics cannot instantaneously jump miles across town without elapsed transit time or an explicit non-physical `teleport_or_portal` capability, while remaining 100% compatible with `run_synapse_anchor_protocol` and off-hours `npc_life_routines` destinations.

### 3.39 Bounded Cross-Thread Reentrant MariaDB Connection Pool (`SUB-38` — `BoundedMariaDBConnectionPool`)
- **Shared Cross-Thread Socket Reuse Preventing `OperationalError: (1040, 'Too many connections')`**:
  - Every `CampaignDatabase` instance routes all `235` `_get_connection()` call sites through a bounded, condition-synchronized `BoundedMariaDBConnectionPool` (`default pool_size = 4`, configurable `1..16` via `mariadb.pool_size` in `~/.EternalFiction.json` or `MARIADB_POOL_SIZE`).
  - Sequential CLI commands reuse `1` warm MariaDB socket, while concurrent per-turn worker threads (`post_narrative_thread`, `ThreadPoolExecutor` autonomous NPC turns, and parallel split-stage LLM delta extraction telemetry) share at most `pool_size` sockets instead of opening and retaining per-thread connections.
- **Same-Thread Reentrancy, MVCC Snapshot Hygiene & Clean Teardown**:
  - Nested `self._get_connection()` calls on the same thread increment `entry["depth"]` in place (`pool_size = 1` never self-deadlocks), `conn.close()` is idempotent, `raw_conn.rollback()` resets InnoDB `REPEATABLE READ` snapshots before returning idle sockets, excess idle spares trim back toward `1` warm socket, transient external `(1040, 'Too many connections')` pressure falls back to waiting on an already-owned pool socket, and `db.close_all_connections()` closes every open socket on exit (`try/finally` + `weakref` `atexit`).

### 3.40 World-Clock Action & Transit Authority, Slowed NPC Needs Motivation, Time-of-Day Norms & HUD Clock Date Self-Healing (`SUB-39` — `CalendarAndClockSystem`, `NPCLifeAndRoutineSystem`, `GeminiWorldSimulationMixin`)
- **Live Biological & Personal Needs Enabled for Both `Active` and `Slowed` NPCs (`evaluate_npc_need_motivation_and_skip_gate`)**:
  - Biological and personal needs (`hunger`, `thirst`, `bathroom`, `energy`, `sleep_debt`, `leisure`, `social`) remain actively tracked and persisted in `people.npc_needs_json` and `npc_life_routines.npc_needs_state` for **both `Active` and `Slowed` NPCs** (disabled only for `Hibernating` whole-day rollover NPCs).
  - `Slowed` NPCs track actual world-clock hours elapsed across skipped turns (`people.last_acted_hours`) and are prevented from lazy-skipping (`internal_thought_only=True` or `enter_hibernation=True`) whenever biological needs or overdue off-hours schedule departures motivate physical action.
- **In-World Time-of-Day Occupational & Residential Sleep Norms (`evaluate_in_world_time_norms_for_npc`)**:
  - Enforces setting-authentic cultural and occupational hours: daytime workers depart their workplace after business hours instead of working through the night, and are blocked from sleeping in non-residential offices or workplaces (redirecting home unless they hold an explicit night-shift/24-hour/live-in role or face an active crisis/lockdown).
- **World-Clock Authority on Action/Transit Duration & Chained Multi-Step NPC LLM Turns (`estimate_world_clock_action_or_transit_hours`, `_simulate_npc_across_clock_window`)**:
  - Elapsed World-Clock hours (`available_window_hours` vs. physical distance / locomotion speed `required_hours`)—never turn count—govern action and transit completion for both player `ongoing_actions` and autonomous NPCs (e.g., walking three city blocks takes ~4–5 minutes on the world clock and finishes inside a single normal turn, while staying proportionally en route on `people.pending_transit_destination` during a 1-minute dialogue micro-turn).
  - Whenever an NPC finishes an action or transit with `>= 0.15h` (`9+ minutes`) remaining in their elapsed world-clock window, `_simulate_npc_across_clock_window` chains up to `MAX_CHAINED_NPC_DECISIONS_PER_TURN = 3` sequential LLM calls at advancing `cursor_time_24h` timestamps, updated locations, and updated needs.
- **HUD Clock Multi-Parenthetical Date Deduplication & Saved-Campaign Self-Healing (`normalize_and_heal_clock_date_string`, `advance_weekday_and_date`)**:
  - Prevents midnight rollovers from concatenating multiple parenthetical dates onto `Day N`, and automatically heals any existing saved `world_clock.campaign_date` rows with stacked parentheticals (such as `Day 6 (January 2, 2026) (January 3, 2026) (January 4, 2026) (January 3, 2026)`) to a single canonical date (`Day 6 (January 6, 2026)`) on database startup, read, and write.

### 3.41 Balanced Binary Memory Age Tree & Authoritative Directed Weighted LTM Graph Sync (`SUB-40` — `MemoryGraphAndIdentitySystem`, `character_memory_age_tree`)
- **Authoritative Directed Weighted LTM Graph vs. Vague-Time `Memory Age Tree`**:
  - The directed weighted Long-Term Memory graph (`character_concept_nodes` and `character_concept_edges` at `memory_layer = 'long_term'`) is the **sole authoritative long-term recall structure** governing memory activation probabilities, associative cue traversal, and multi-hop causal/branching lookahead.
  - Alongside the directed weighted graph, each character and autonomous NPC maintains a balanced binary **`Memory Age Tree`** (`character_memory_age_tree`) used **exclusively** to endow recalled long-term memories with a vague subjective sense of temporal age.
- **Root Insertion, Parent-of-Previous-Root Invariant & Braun Rebalancing (`insert_ltm_node_into_memory_age_tree`)**:
  - The root node (`depth_from_root = 0`, `is_root = 1`) of the `Memory Age Tree` is always the most recently formed long-term memory in the tree.
  - Each newly consolidated LTM memory becomes the **new root node** and the **direct parent of the previous root node** (`new_root.left_key = old_root`, `depth = 1`), followed by an $O(\log N)$ top-down Braun push-down rebalance that guarantees strict binary height and weight balance (`|height(left) - height(right)| <= 1`, `0 <= size(left) - size(right) <= 1`) at every node.
- **Authoritative Deletion Synchronization (`delete_ltm_node_from_memory_age_tree`, `delete_character_ltm_concept_node`)**:
  - Whenever a node is deleted or pruned from the authoritative directed weighted LTM graph, its corresponding node in the `Memory Age Tree` (if present) is deleted as well, and alternating-parity Braun subtree reconstruction promotes the most recent surviving memory to the root while restoring `|height(left) - height(right)| <= 1`.
- **Root-Distance Vague Temporal Feel & Unindexed `"From a Long Time Ago"` Rule (`get_memory_age_tree_distance_and_vague_sense`)**:
  - Edge distance $d$ from an activated LTM node up `parent_key` pointers to the root node maps strictly to vague temporal feel (`d = 0`: *"very recent, fresh in mind"*; `d = 1`: *"fairly recent"*; `d = 2`: *"from some time ago"*; `d = 3`: *"from quite a while back"*; `d = 4`: *"from long ago"*; `d >= 5`: *"a distant, hazy memory from much longer ago"*).
  - Pre-existing LTM graph nodes that lack an entry in the `Memory Age Tree` are **never** retroactively backfilled—they automatically evaluate to **`"from a long time ago"`**, organically receding behind newly consolidated memories as each new LTM node enters at the root. Inspect or test deletions via `/memories agetree [Character_Name]` and `/memories agetree delete <concept_key> [Character_Name]`.

### 3.42 Player-Only World Clock Authority, Strict Per-Actor Turn/HUD Isolation, Delta-Driven `NPCOrchestrator` & Mid-Action Interruption Clock Truncation (`SUB-41` — `NPCOrchestrator`, `CalendarAndClockSystem`, `DBPayloadAndPromptMixin`)
- **Player-Only World Clock Authority & Hands-On Task Ceiling (`compute_player_input_authorized_clock_bounds`, `_npc_turn_clock_freeze`)**:
  - **Only player actions advance the World Clock.** Autonomous NPC turns and scheduled World Event turns execute under `_npc_turn_clock_freeze = True` and are architecturally incapable of advancing `world_clock`.
  - Every player turn establishes a deterministic upper bound on clock advancement from `player_input` alone (`<= 0.50h` for brief interactions, `<= 1.50h` for focused hands-on tasks such as calibrating, crafting, tinkering, assembling, or repairing when no explicit multi-hour/day duration is stated by the player, `<= 14.0h` for genuine protagonist sleep intent, or `explicit_duration * 1.25 + 0.25` when the player explicitly specifies hours/days).
  - Strips LLM-hallucinated calendar date strings during clamped player turns so `advance_calendar_date` is the sole authority on midnight rollovers, preventing multi-day/week jumps across a handful of calibration or crafting turns.
- **Symmetric Per-Actor LLM Turn & Player HUD Isolation (`filter_actor_scoped_prose_for_protagonist`, `_actor_isolated_npc_name`)**:
  - Information for each LLM turn is handled exclusively by the actor for that turn: `[MODULE: ACTORS]` never exposes internal `NPC Needs:` strings during player turns, `extract_state_deltas` is barred from reading or mutating `npc_needs_json`, and autonomous NPC / World Event prompts (`_actor_isolated_npc_name`) omit the Protagonist's private biological needs, willpower, contaminants, afflictions, skills, and mind graph as well as other NPCs' private memories and wants.
  - `reconcile_hud_clock_and_needs` strips third-person NPC sentences (`filter_actor_scoped_prose_for_protagonist`) before running protagonist biological-need, restful-sleep, willpower, and substance checks—preventing woven off-screen NPC sleep, meals, or crisis states from mutating the player's HUD meters or triggering false `+8.0h` sleep jumps on technical nouns like `"calibration bed"`.
  - Multi-hour off-screen `NPCLifeAndRoutineSystem.evaluate_active_routine_slot_and_needs` deltas automatically credit crossed meal windows, hydration, restroom relief, and overnight sleep hours so background NPCs never accumulate artificial `100/100` mass need crises, and mundane off-screen NPC biological/housekeeping ticks are suppressed from Player Narrator prompts.
- **Delta-Driven `NPCOrchestrator` & Cross-Delta Ongoing NPC Actions (`plan_npc_schedule_for_clock_delta`, `people.consecutive_turns_acted`)**:
  - Replaces fixed `Active` / `Slowed` (10-turn) / `Hibernating` interval cycling with dynamic orchestration across the player's clock delta `[t_start, t_start + player_delta_hours]`.
  - Schedules co-located and urgent NPCs in parallel (`start_offset_hours = 0.0`) while distributing independent off-screen actors at staggered offsets across `[0, player_delta_hours)`, dampening consecutive-turn streaks (`consecutive_turns_acted`) so unengaged off-screen NPCs stagger naturally rather than acting several turns in a row.
  - Grants up to `4` sequential sub-turn decisions (`compute_sub_turn_budget_for_window`) when the player takes a multi-hour turn (such as an 8-hour sleep), while allowing an NPC action started inside a short player delta (`action_started_hours + action_required_hours > t_end`) to continue seamlessly beyond the delta (`continuing_ongoing_npcs`).
- **Mid-Action Player Interruption Clock Truncation (`truncate_world_clock_and_player_state_on_interruption`, `select_earliest_player_interruption`)**:
  - Whenever an orchestrated NPC action or scheduled World Event directly interacts with or interrupts the player partway through a multi-minute/multi-hour player action—such as a hostile attack while sleeping, a child jumping on the player's stomach while sleeping, or a world event erupting mid-craft—the engine selects the chronologically earliest interruption at `t_int = t_start + interruption_offset_hours`, discards any NPC sub-turn steps scheduled after `t_int`, rolls `world_clock` back to `t_int`, scales protagonist passive metabolic drift and sleep recovery proportionally (`trunc_dh / orig_dh`), pauses incomplete `ongoing_actions`, and enqueues `[PLAYER INTERRUPTED MID-ACTION @ HH:MM]` so the player can react immediately.

### 3.43 Authoritative Protagonist Identity Lock, Bidirectional PC/NPC Disjoint Alias Firewall & Corrupted-Campaign Self-Healer (`SUB-42` — `ProtagonistIdentityLockSystem`, `DBCognitionAndIdentityMixin`)
- **Immutable Protagonist Identity Anchor & Structurally Disjoint `pc_uid__*` Namespace (`mint_protagonist_uid`, `get_authoritative_protagonist_identity`)**:
  - Every campaign seeds an authoritative Protagonist anchor (`world_state` keys `authoritative_protagonist_name` and `authoritative_protagonist_uid`), a canonical Protagonist `people` row (`role = 'Protagonist'`, `is_location_locked = 0`, `npc_needs_json = ''`), and a primary `character_identity_aliases` row using the structurally disjoint `pc_uid__<cid>__<slug>__<hash8>` namespace so Protagonist and NPC `character_uid` values can never collide.
  - Legitimate dynastic succession (`promote_adult_child_to_player_character`, strictly scoped by `campaign_id` and requiring an explicit player selection rather than a blank `Enter` keypress) cleanly rotates the `SUB-42` anchor to the chosen adult heir while retiring the fallen character's `pc_uid__*`.
- **Bidirectional PC/NPC Disjoint Identity Firewall & Strict Role Disambiguation (`sanitize_incoming_person_for_protagonist_firewall`, `is_strict_protagonist_role_label`, `is_alias_pair_forbidden_by_protagonist_firewall`)**:
  - Executed prior to `resolve_character_identity_match`, `people` upserts, and `character_identity_aliases` persistence: blocks any `state_sync` delta from copying an NPC's `character_uid` onto the Protagonist, assigning `role = 'Protagonist'` to an NPC, merging an NPC and the Protagonist via single-token subset matching, or cross-binding Protagonist and NPC names in `aliases_json` or `character_identity_aliases`.
  - Distinguishes true Protagonist role labels (`Protagonist`, `Player Character`, `Protagonist (Dynastic Heir)`) from relational or former NPC labels (`Protagonist's Coworker`, `Ally of the Protagonist`, `Deceased Former Protagonist`), excludes the Protagonist from `[MODULE: ACTORS]`, `refresh_and_get_npc_simulation_roster`, `npc_life_routines`, and `apply_npc_action_outcome`, and isolates `_actor_isolated_npc_name` in `threading.local()` across concurrent worker threads.
- **Automatic Corrupted-Campaign Split Self-Healer & Memory Reclamation (`reconcile_and_heal_protagonist_identity_and_memories`, `/fix identity`)**:
  - Runs automatically on startup, `/campaigns <id>` switch, pre-turn play execution, snapshot rollback, and post-turn audit—and on demand via `/fix identity [protagonist_name]`.
  - Recovers the true Protagonist from campaign history (`state_snapshots`, primary `identity_matrix` seed, `replayable_characters`, `biological_lifecycles`, and displaced `people.aliases_json`), restores `campaigns.character_name`, splits any collided NPC row back into an independent NPC (preserving the NPC's own `npc_needs_json` and `npc_life_routines` while keeping `biological_needs` bound to the Protagonist HUD), purges poisoned cross-bound aliases, reclaims Protagonist `character_memory_nodes` and non-`npc_ltm:*` `character_concept_nodes` back to the Protagonist, and rebalances the `Memory Age Tree` for every affected character.

### 3.44 World-Grounded Named Antagonist Persona, 2x2 Acquaintance & Shared-History Matrix, Diegetic Discoverability & Placeholder-Rival Self-Healer (`SUB-43` — `AntagonistPersonaGroundingSystem`, `DBConflictAndEventsMixin`)
- **Systemic Elimination of `"The Rival"` & Nameless Placeholder Monikers (`is_placeholder_antagonist_moniker`, `synthesize_world_grounded_antagonist_dossier`, `extract_grounded_antagonist_from_seed_payload`)**:
  - Rejects generic definite-article archetype placeholders (`"The Rival"`, `"The Emerging Adversary"`, `"The Adversary"`, `"The Antagonist"`, etc.) and 1-line boilerplate rival templates across `/newgame`, `create_new_campaign`, `establish_antagonist`, `activate_antagonist_hostilities`, and `apply_antagonist_update_and_succession` (including `source == "generate_new"` when no hostile NPC exists yet).
  - Synthesizes or extracts from the opening seed scene a world-grounded character with a proper setting-authentic name disjoint from the Protagonist and existing NPCs, a concrete in-world occupation or institutional foothold, a believable personal background, and vivid personality traits.
- **2x2 Initial Acquaintance × Prior-History Matrix (`resolve_antagonist_relationship_dimensions`, `campaigns.antagonist_known_at_start`, `campaigns.antagonist_has_prior_history`)**:
  - Models all four natural protagonist-antagonist starting relationships—configurable in Step 16 of `/newgame`, inferred from user descriptions, or deterministically varied when left on `Enter` (`Surprise me`):
    1. **Known at Start · Shared Personal History** (`known_at_start = True`, `has_prior_history = True`, initial discovery stage `2/3`).
    2. **Known at Start · No Prior Personal History** (`known_at_start = True`, `has_prior_history = False`, initial discovery stage `1/3`).
    3. **Unidentified at Start · Indirect / Hidden Prior Connection** (`known_at_start = False`, `has_prior_history = True`, initial discovery stage `0/3`).
    4. **Unknown at Start · No Prior Personal History** (`known_at_start = False`, `has_prior_history = False`, initial discovery stage `0/3`).
- **Progressive Diegetic Discoverability & Anti-Inscrutability Rule (`advance_antagonist_discovery_on_turn`, `format_antagonist_grounding_and_discoverability_block`, `campaigns.antagonist_discovery_stage`)**:
  - Injects the grounded persona dossier and an explicit **Anti-Inscrutability & Diegetic Discoverability Rule** into both `format_context_prompt` and `generate_antagonist_move`, clarifying that `Identity & Knowledge Isolation` protects unlinked secret cover aliases—never hiding who the antagonist is in normal world life.
  - Advances `antagonist_discovery_stage` (`0 -> 1 -> 2 -> 3`) automatically whenever the player investigates in-world records/directories, asks informed NPCs, or speaks directly with the antagonist on-screen so initially unknown antagonists always yield concrete, learnable truths rather than perpetual mystery.
- **Automatic Legacy Placeholder-Rival Self-Healer (`reconcile_and_ground_placeholder_antagonist`, `/fix antagonist`, `/antagonist ground`)**:
  - Runs automatically on startup, `/campaigns <id>` switch, and pre-turn execution (and manually via `/fix antagonist [Name | Gender | Background]` or `/antagonist ground`) to upgrade legacy campaigns stuck on `"The Rival"` into named, world-grounded characters while preserving `character_uid` and binding the retired placeholder moniker as a secondary (`is_primary = 0`) alias in `character_identity_aliases` for narrative continuity.

### 3.45 Permadeath World-Weave, Actor-Scoped Mortality Attribution Firewall, Deceased Simulation Lock & Contradictory Alive/Dead Self-Healer (`SUB-44` — `PermadeathAndMortalityWeaveSystem`, `DBCampaignsAndSnapshotsMixin`, `ShellLifecycleAndWizardMixin`)
- **Actor-Scoped Protagonist vs. NPC Mortality Attribution Firewall (`verify_protagonist_vs_npc_death_attribution`, `upsert_payload`, `handle_character_death`)**:
  - Heals any glitched Protagonist/NPC identity collision (`SUB-42`) before evaluating death and inspects fatal narrative clauses and `people` records against the authoritative Protagonist (`get_authoritative_protagonist_identity`).
  - Rejects false-positive `world_state.player_dead = 'true'` whenever a third-person NPC dies in scene prose while the authoritative Protagonist survives—attributing permanent `Deceased` status (`is_hibernating = 1`, `wake_condition = 'manual_only_deceased'`) strictly to the fallen NPC without triggering Protagonist permadeath.
- **Automatic Permadeath In-Memoriam World-Weave & Campaign Conclusion (`generate_permadeath_epilogue_and_world_weave`, `conclude_campaign_and_weave_pc_into_world(..., is_deceased=True)`)**:
  - When the authoritative Protagonist dies permanently (`permadeath = True`, after revival and dynastic heir checks are declined/unavailable), `handle_character_death` narrates fading final Subconscious thoughts plus a surviving-world mourning epilogue (never having the dead Protagonist deliver a post-mortem living retirement speech), extracts a deceased-aware `EndgameWorldWeavePayload` (`is_deceased = True`), weaves the fallen character's death into `people` as a mortality-locked `Deceased Former Protagonist`, leaves their carried/personal possessions behind at the death/memorial site (`Left behind by the late <Name>`), seeds mourning/witness Long-Term Memories (`Permadeath_World_Weave`) onto surviving NPCs, saves the evolved world to `persistent_worlds` (`[Deceased — ...]`), and sets `campaigns.status = 'Concluded'` (`campaign_conclusion_mode = 'permadeath'`) automatically so `/endgame` is never needed.
- **Permanent Mortality Simulation Lock & `/endgame` Guard (`is_person_deceased`, `enforce_deceased_person_invariants`, `build_deceased_former_pc_directive`)**:
  - Blocks `evaluate_auto_wake_hibernating_npcs`, `set_npc_hibernation_state`, `classify_npc_simulation_tier`, `refresh_and_get_npc_simulation_roster`, `NPCOrchestrator`, and `evaluate_colocated_npc_presence` from ever waking, scheduling, or displaying deceased NPCs or Deceased Former Protagonists as living actors in seeded `/newgame` worlds, and replaces `Retired PC` routine-reenactment prompts with `[DECEASED FORMER PROTAGONIST — IN MEMORIAM]`.
  - Guards `/endgame` so campaigns already concluded in permadeath report their saved `World #<id>` cleanly without re-weaving, and unconcluded deceased states route strictly through the deceased memorial weave.
- **Contradictory Alive-and-Dead ("Schrodinger's Character") Self-Healer (`reconcile_contradictory_permadeath_and_endgame_state`, `/fix permadeath`)**:
  - Runs automatically on startup, `/campaigns <id>` switch, `seed_campaign_from_persistent_world`, and post-turn audit—and manually via `/fix permadeath [auto|deceased|alive [| <dead_npc>]]`—to reconcile legacy campaigns and `persistent_worlds` snapshots that contain both a permadeath death/mourning epilogue and a living `/endgame` retirement weave (converting truly fallen Protagonists to `Deceased Former Protagonist`, or separating a fallen NPC from a surviving Protagonist after a legacy actor-swap glitch).

### 3.46 Cross-World Isolation Firewall, Non-Destructive Campaign Switching & Contaminated-World Decontamination Self-Healer (`SUB-45` — `WorldIsolationAndDecontaminationSystem`, `DBMultiverseMixin`, `DBCampaignsAndSnapshotsMixin`, `/fix worlds`)
- **Systemic Elimination of Campaign-Specific Hardcoded Hijackers (`navigation_and_locks.py`, `epochs_and_briefing.py`, `metabolism_and_containment.py`, `topology.py`)**:
  - All worlds, locations, biomes, items, objectives, and characters are generated and tracked dynamically from each campaign's own database rows—zero campaign-specific rooms, orbital hubs, botanical states, or character overrides exist anywhere in the engine.
  - Post-crisis ecological restoration epoch promotion (`reconcile_campaign_briefing_and_world_state_epochs`) is strictly gated on an established prior horror/crisis baseline in the same campaign, so everyday words like `"verdant"` or `"lush greenery"` in contemporary, sitcom, historical, or fantasy worlds never wrap `campaigns.world_setting`.
  - Dichotomous environmental hazard layering (`reconcile_dichotomous_environmental_layering_and_fluid_drag`) is strictly inert unless explicit external-hazard state keys exist in the active campaign's `world_state`, preventing generic words like `"the core"`, `"concourse"`, `"grinder"`, or `"quarters"` from injecting foreign industrial/orbital hazards or teleporting characters.
- **Strict `campaign_id` SQL Isolation & Non-Destructive Campaign Lifecycle (`ALL_CAMPAIGN_SCOPED_TABLES`, `switch_campaign_state`, `/newgame`)**:
  - Eliminates `WHERE campaign_id IN (%s, 0)` and `OR campaign_id = 0` bleed across all 37 campaign-scoped tables (`world_state`, `locations`, `people`, `items`, `state_snapshots`, `analysis_session_notes`, `position_debug_logs`, etc.) and purges orphan `campaign_id = 0` rows automatically on startup.
  - Passes explicit `campaign_id` through `export_full_state(cid)`, `get_protagonist_name(cid)`, `get_current_location(cid)`, `get_recent_turns(..., campaign_id=cid)`, and `create_snapshot(..., campaign_id=cid)`.
  - `/newgame` and `switch_campaign_state` snapshot the outgoing campaign non-destructively while leaving all 37 campaign-scoped live tables intact per `campaign_id`, only restoring from a snapshot when a target campaign's live tables are empty (with `increment_timeline_iteration = False` so switching worlds never triggers false timeloop iteration increments).
- **LLM Prompt Cross-World Isolation Firewall (`build_cross_world_isolation_firewall_directive`)**:
  - Injects `## [CROSS-WORLD & MULTIVERSE ISOLATION FIREWALL (SUB-45 — MANDATORY UNIVERSE BOUNDARY)]` into both `/newgame` world-seeding (`evaluate_new_game_concept_and_seed`) and per-turn prompt assembly (`format_context_prompt`), instructing the LLM that `subconscious_memories` from other `origin_campaign_id`s are strictly intangible narrator deja-vu and must never physically manifest foreign locations, stations, ecological states, items, or NPCs in the active universe.
- **Automatic Cross-World Contamination Self-Healer & Persistent-World Seed Sanitizer (`detect_and_decontaminate_cross_world_state`, `decontaminate_persistent_world_record`, `/fix worlds`)**:
  - Computes lexical and structural domain profiles (`contemporary_workplace`, `orbital_scifi`, `bio_arboreal_mutation`, `fantasy_arcane`, `historical_maritime_civic`) across all campaigns in the database (respecting direct `inherited_world_id` lineage and registered `[Multiverse Travelers]`).
  - Runs automatically on database startup (`_init_database`), `/campaigns <id>` switching, pre-weave campaign conclusion (`conclude_campaign_and_weave_pc_into_world`), `persistent_worlds` seeding (`seed_campaign_from_persistent_world`), and on demand via `/fix worlds` (aliases `/fix world_leak`, `/fix cross_world`, `/fix decontaminate`): unwraps corrupted post-horror `world_setting` prefixes, purges foreign locations/edges/NPCs/items/plans/epochs/state-lock keys, strips foreign biome suffixes from native rooms, heals `persistent_worlds` JSON snapshots in-place before spawning new characters, and relocates displaced protagonists and native NPCs back to a valid native world location.

### 3.47 Symmetric Epistemic Perception Firewall, Distance-Propagated Sensory Physics, Selective Fourth-Wall Policy, `LocationManager` HUD Gate & Ontic Reality Guard (`SUB-46` — `EpistemicPerceptionAndOnticRealitySystem`, `LocationManager`, `/fix fourthwall`)
- **Symmetric Epistemic & Perceptual Information Firewall (`evaluate_observer_perceptual_reach`, `can_observer_perceive_entity_or_activity`, `sanitize_antagonist_directive_for_epistemic_firewall`)**:
  - Enforces a symmetric epistemic invariant across the Protagonist, every autonomous NPC, and the Primary Antagonist: **if a character cannot directly observe or otherwise receive information about an off-screen entity, antagonist, activity, or event, they do not receive it.**
  - Direct observation of an entity or activity requires one of three verified perceptual channels: (1) physical co-location (`locations_are_colocated`, plus beating `stealth_dc` when `is_hidden = True`, rendering only anonymous sensory cues without ever leaking `[DB Internal Hidden NPC: ...]`), (2) active surveillance/monitoring (security cameras, drone feeds, wiretaps/audio bugs, binoculars/scopes, or scrying tools actively targeting that person or site), or (3) explicit clairvoyance / remote-viewing / telepathy / prescience in the observer's skills, attributes, or concept (accounting for negations such as `"no clairvoyance"`).
  - Redacts unobserved off-screen Antagonist dossiers/activities/directives, off-screen NPC coordinates/tasks/wants/memories in `[MODULE: ACTORS]` and `Collective NPC Groups`, un-triggered future scheduled world events, and unobserved Protagonist actions inside `generate_antagonist_move`.
- **Distance-Propagated Physical Sensory Phenomena (`distill_long_distance_sensory_phenomena`, `format_simultaneous_turn_occurrences_block`)**:
  - High-energy off-screen occurrences propagate strictly as actor-redacted, location-redacted physical sensory cues scaled by estimated distance (`LocationManager.estimate_distance_miles_between_locations`):
    - **Cataclysmic / nuclear detonations** (up to ~120 miles): blinding white flash on the horizon, deep ground tremor rolling underfoot, and delayed acoustic shockwave.
    - **Large fires / conflagrations** (up to ~25 miles): flickering orange-red glow illuminating distant clouds and a dark smoke plume on the horizon.
    - **High-yield explosions / collapses** (up to ~8 miles): muffled concussive boom and floor/window vibration.
    - **Nearby car crashes / collisions / gunfire / sirens** (within ~1.5 miles): sharp screech of tires and loud metallic crash, percussive cracks, or wailing sirens nearby.
    - **Same-site / facility alarms or tremors**: structural shudder, warning klaxon, or lighting drop-out.
  - All ordinary off-screen activities (plotting, conversing, walking, working in other rooms or buildings) produce zero long-distance sensory leak and are completely withheld.
- **Selective Fourth-Wall Allowance Policy (`evaluate_fourth_wall_allowance_policy`, `format_epistemic_and_fourth_wall_prompt_directive`)**:
  - Blocks fourth-wall breakages during normal play while explicitly permitting meta/harness dialogue when the player directly asks `Subconscious` or a co-located omniscient interdimensional character about the harness/simulation/mechanics, via occasional brief in-character remarks from an on-screen non-amnesiac omniscient interdimensional character (`Cosmic Jokester` or omniscient `[Multiverse Traveler]`), or inside `/analysis` and `/screenplay` modes.
- **`LocationManager` HUD Location Tracker Gate & Imaginary-Character Ontic Reality Guard (`LocationManager.validate_and_authorize_hud_location`, `classify_entity_ontic_reality`, `reconcile_and_heal_epistemic_locations_and_imaginary_actors`, `/fix fourthwall`)**:
  - Every candidate location from `[HUD_SYNC: loc=...]`, `[STATE_DELTA]`, `TurnSpatialRoutineAnomalyDelta`, `upsert_payload`, `reconcile_spatial_locations_atomic`, `get_current_location()`, and the CLI HUD Location Tracker (`[HUD | Loc: ...]`) is validated through `LocationManager` before storage or display—rejecting regex-misinterpreted idioms, metaphors, and mental/emotional states (`"deep thought"`, `"hot water"`, `"thin air"`, `"a state of panic"`, `"the brink of disaster"`, `"my mind's eye"`, `"tears"`).
  - Classifies entity ontic status (`corporeal` vs. `imaginary`, `hallucination`, `dream_figment`, `hypothetical`, `memory_echo`, `fictional_media`, `metaphor_or_idiom`) across structured LLM delta fields, role/description metadata, and contextual prose framing—preventing imaginary characters from ever materializing into `people`, `character_identity_aliases`, `[Present: ...]`, `last_npc_speaker`, `[MODULE: ACTORS]`, or `NPCOrchestrator`, while auto-healing existing campaigns on startup/turn load and via `/fix fourthwall` (aliases `/fix imaginary`, `/fix locations`, `/fix reality`).

### 3.48 Strict Per-Actor Memory Isolation, Telepathic Mind-Reading Target Routing & Spatial Building/Enclosure Event Containment (`SUB-47` — `ActorMemoryIsolationAndSpatialEventScopeSystem`, `/fix memories`, `/fix events`)
- **Strict Per-Actor Memory Ownership Across All 6 Memory Tables (`filter_memory_rows_strictly_for_actor`, `partition_memory_graph_by_actor`, `resolve_memory_record_authoritative_owner`)**:
  - Guarantees every row across `character_memory_nodes`, `character_memory_edges`, `character_concept_nodes`, `character_concept_edges`, `character_memory_age_tree`, and `npc_memories` is strictly isolated per individual NPC and the Protagonist (`(campaign_id, character_name)` / `(campaign_id, npc_name)`).
  - Eliminates blank-`character_name` wildcards in `format_context_prompt`, partitions `decay_memory_graph_for_hours` and `evaluate_and_evoke_associative_memories_on_turn` strictly by `LOWER(character_name) = LOWER(%s)` so identical `memory_key` values owned by different actors never overwrite or decay each other, changes `get_npc_memories` from substring `LIKE '%name%'` matching to exact case-insensitive `LOWER(npc_name) = LOWER(%s)` by default so prefix-overlapping names never leak memories, and gates `upsert_memory_node` Protagonist alcohol/mental-state blackout suppression strictly to Protagonist-owned memories.
  - Resolves authoritative memory ownership in `upsert_payload` (`payload.associative_memories`) from `character_name`, `npc_ltm:*` / `npc_mem:*` keys, and third-person NPC phrasing rather than overwriting `character_name` onto the Protagonist, and restricts `payload.events -> record_npc_memory` strictly to non-Protagonist NPCs physically co-present at the event site while rejecting Protagonist-contaminated private memories (`is_memory_contaminated_from_other_actor`).
- **Telepathic Mind-Reading Target Memory Routing (`detect_telepathic_mind_read_intent_and_targets`, `build_isolated_npc_mind_dossier`, `format_actor_memory_isolation_and_telepathy_prompt_block`)**:
  - Decouples telepathy / mind reading from panoptic physical `CLAIRVOYANCE_ABILITY_REGEX` (`has_clairvoyance = False` for telepaths) so mind reading reveals thoughts of target minds rather than granting remote physical surveillance over distant inanimate rooms or mechanical breakdowns.
  - Suppresses Protagonist stray-thought injection (`preview_turn_stray_thought_memory_directive`) above `=== PLAYER INPUT ===` during active telepathic mind-read turns, stamps Protagonist memory blocks with `[STRICT MEMORY OWNER: PROTAGONIST ...]`, and injects `[SUB-47 STRICT PER-ACTOR MEMORY ISOLATION & TELEPATHIC MIND-READ ROUTING]` containing an `[ISOLATED MIND OF <NPC>]` dossier for each mind-read target built exclusively from that NPC's own `npc_memories`, `character_memory_nodes`, `character_concept_nodes` (annotated with vague `Memory Age Tree` recency), and intrinsic role/routine/need surface thoughts—scrubbed of all Protagonist private memory fingerprints.
  - Scrubs telepathically read NPC recollections (`scrub_telepathic_npc_thoughts_from_protagonist_observation`) before Protagonist 3-layer concept ingestion so read NPC memories never become first-person Protagonist memories.
- **5-Tier Spatial Event Effect Scope & Building/Enclosure Thermal Firewall (`extract_building_enclosure_identity`, `are_locations_same_building_or_enclosure`, `evaluate_event_effect_on_actor_location`, `gate_cross_building_environmental_bio_and_situational_effects`)**:
  - Classifies every world event and environmental condition into one of five physical containment scopes: `room_local`, `building_or_enclosure_local` (HVAC/AC/furnace/thermostat breakdowns, indoor overheating/chilling, plumbing leaks, elevator stalls, indoor smoke/fumes), `site_or_campus_local`, `district_or_outdoor_weather`, or `regional_cataclysm`.
  - Extracts canonical structural building/enclosure identities (explicit `Parent — Subroom` qualifiers, `LocationManager` site roots, and indoor `location_edges` components while distinguishing `"Building A"` vs. `"Building B"` and rejecting false generic room-noun substring matches such as `"Office"` inside `"Home Office"`).
  - Repairs misleading `'Global'` defaults on building-contained events, classifies cross-building indoor events as `OFFSCREEN_PARALLEL_SIMULTANEOUS` with zero long-distance sensory leak, blocks `NPCOrchestrator` mid-action player interruptions across separate buildings, tags cross-building events in `format_context_prompt` with `[SUB-47 SPATIALLY CONTAINED IN DIFFERENT BUILDING — ZERO PHYSICAL, THERMAL, ATMOSPHERIC, OR BIOLOGICAL EFFECT AT CURRENT LOCATION]`, and deterministically clamps spurious cross-building `bio_needs.warmth` spikes, heat-sweat contaminants, and building-bound `situational_needs` when the character is in a different building.
- **Automatic Live Database Self-Healer & CLI Diagnostics (`reconcile_and_heal_actor_memory_isolation_and_event_scopes`, `/fix memories`, `/fix events`)**:
  - Runs automatically on startup, `/campaigns <id>` switch, and pre-turn execution—and manually via `/fix memories` (aliases `memory`, `telepathy`, `mindread`, `actor_memories`) and `/fix events` (aliases `event_scope`, `scope`, `hvac`, `containment`, `building_scope`)—to backfill legacy blank `character_name` rows, purge leaked Protagonist private memories from NPC tables (resyncing affected NPC `Memory Age Tree` indices), repair `'Global'` scopes on building-local `scheduled_world_events`, delete cross-building `situational_needs`, and heal spurious cross-building `warmth` spikes.

### 3.49 Character Singularity (Anti-Cloning) & Universal Physical Inventory, Lazy Scenery, Encumbrance & Container Physics (`SUB-48` — `CharacterSingularityAndPhysicalInventorySystem`, `/fix clones`, `/fix inventory`)
- **Character Singularity & Authorized Causal Cloning Gate (`detect_authorized_cloning_event_in_context`, `plan_character_singularity_deduplication`, `reconcile_and_heal_character_clones_and_inventories`, `/fix clones`)**:
  - Enforces a strict single-instance invariant across `people` (both Protagonist and NPCs): duplicate character records are automatically detected, merged into the canonical record, and purged—migrating owned items, memories, and identity aliases—unless an explicit causal cloning mechanism occurred (`is_authorized_clone = 1`, `clone_parent_uid`, `clone_origin_event`, such as a cloning vat, transporter beam split, biological mitosis, ritual doppelgänger, temporal duplicate, or android replica fabrication). Mere narrative astonishment at seeing two copies of a character never legitimizes an unauthorized database duplicate.
- **Universal Inventories & Mandatory Worn/Held Spawn Instantiation (`extract_and_instantiate_character_spawn_loadout`, `evaluate_character_attire_and_nakedness`, `/fix inventory`)**:
  - Every **Character** (`owner_type = 'character'`), **Location** (`owner_type = 'location'`), and **Container** (`owner_type = 'container'`) maintains an authoritative physical inventory (`owner_id`, `carry_state` in `'worn' | 'held' | 'carried' | 'inside_container' | 'on_surface' | 'consumed'`).
  - Character spawn prompts and descriptions automatically instantiate all specified worn garments, accessories, and held/carried gear (plus setting-appropriate baseline attire unless explicitly unclothed). Once `inventory_initialized = 1`, a character whose inventory contains zero worn garments and zero held/carried items is authoritatively `NAKED AND CARRYING NOTHING`.
- **Lazy Scenery Spawning & Unattended Location Item Lifecycle (`detect_and_lazy_spawn_interacted_scenery`, `plan_location_unattended_item_lifecycle_sweep`)**:
  - Ambient scenery (`statues`, `bits of garbage`, `pebbles`, `branches`) remains uninstantiated until an actor interacts with it, at which point it materializes into the **Location Inventory** first and transfers into the **Character Inventory** only if taken and physically liftable (heavy fixtures such as a `480 kg` stone statue remain in the Location Inventory and block pickup).
  - Unattended **mundane items** at a location (`can of spam`, `broom`, `shirt`, `writing pen`, `bits of garbage`) eventually disappear after their unattended TTL elapses, whereas **significant, custom-crafted, rare/artifact, and key items** (`custom crafted items`, `artifact weapons`, `car keys`) never disappear and are picked up by passing NPCs or relocated to another valid location with provenance (`last_moved_by`, `previous_location`) so they can be discovered later.
- **Weight, Volume, Compressibility, Character Encumbrance & Container Overflow / Lift-Breakage Physics (`infer_item_physical_profile`, `compute_character_encumbrance`, `evaluate_container_insertion`, `evaluate_container_lift_attempt`)**:
  - Models `weight_kg`, `volume_liters`, and `compressibility` (`0.00..0.95`, e.g. squeezing a `4.0 L` `Foam Ball` with `0.85` compressibility down to `0.60 L`), 5-tier character encumbrance against `carry_capacity_kg` (`Unencumbered`, `Lightly_Encumbered`, `Heavily_Encumbered`, `Severely_Encumbered`, `Overburdened_Immobilized`), and container capacities spanning barrels (`150 L / 140 kg`), backpacks, cardboard boxes (`35 L / 12 kg`), bags, cups, and vials down to micro-containers (`watches` `0.003 L / 0.025 kg`, `matchboxes` `0.035 L / 0.15 kg`, and `hollow teeth` `0.0004 L / 0.005 kg`).
  - Attempting to pack an item beyond `container_max_volume_liters` (even at maximum compression) causes the item to **fall out** onto the surrounding location surface. Exceeding `container_max_weight_kg` while a container rests on the floor leaves it intact (`overweight_on_floor = True`), whereas lifting an overweight container off the floor triggers an overload-and-fragility rupture check that can **break the container and spill all contents onto the floor**.

### 3.50 Needs Progression, Narrative-Verified Need Satisfaction Gate, Low Willpower & High Libido Detection & Contaminant-Strict Hygiene Rating (`SUB-49` — `NeedsProgressionAndHygieneIntegritySystem`, `/needs`, `/hygiene`)
- **Unstuck `Bladder` & `Solids` Progression + Strict Pydantic Schema Retention (`BioNeedsUpdate`, `gate_unnarrated_bio_need_decreases`)**:
  - Declares explicit `bladder`, `solids`, and `hygiene_word` fields on `BioNeedsUpdate` so Pydantic v2 validation (`extra='ignore'`) never strips excretory meters or subjective hygiene updates back to baseline `10` or `'Clean'`, and increases waking excretory accumulation (`bladder=5.6/hr`, `solids=3.2/hr`, plus beverage/caffeine diuretic and meal digestive boosts) so both meters progress naturally across conversational and exploratory turns.
- **Narrative-Verified Biological Need Satisfaction Law (`verify_narrative_biological_satisfaction`, `sanitize_false_positive_relief_phrases`)**:
  - **No biological deficit need (`bladder`, `solids`, `hunger`, `thirst`, `filth`, or `libido`) may decrease unless its satisfaction was explicitly narrated in protagonist-scoped scene prose** (or explicitly overridden via `/needs`, `/fix`, `/rewind`, `/anchor`, or an involuntary over-100 crisis accident).
  - Blocks un-narrated LLM `BioNeedsUpdate(bladder=10, solids=10, bathroom=10)` echoes, un-narrated `[HUD_SYNC]` reductions, premature pre-narrative `player_input` intent zeroing (e.g. searching for a restroom when none is reached in prose), and non-biological `"relieved"` idioms (`"relieved to hear"`, `"relieved myself of the heavy backpack"`).
- **Explicit Low Willpower & High Libido Detection, Passive Strain/Recovery & HUD Notes (`evaluate_willpower_and_libido_notability`, `compute_passive_willpower_strain_and_recovery`)**:
  - Actively detects and surfaces **Low Willpower** (`<= 45` *Strained* `(LOW)`, `<= 25` *Critical Low* `(CRITICAL LOW!)`, `<= 10` *Depleted* `(DEPLETED!)`) and **High Libido** (`>= 50` *Elevated* `(ELEVATED)`, `>= 65` *High* `(HIGH!)`, `>= 85` *Critical* `(CRITICAL!)`, `> 100` *Over-100 Compulsion* `(OVERFLOW!)`, gated by `is_libido_enabled()`) across `[MODULE: PHYSIOLOGY]` prompt directives, Narrator/Subconscious rules, HUD `[Needs | ...]` status tags, `[Physiology Note]` alerts, and `/needs`.
  - Applies bounded passive `willpower` strain under sustained `pain >= 60`, severe exhaustion (`sleep_debt >= 75` or `energy <= 15`), or unaddressed `>= 85` biological drives, and restores `willpower` during narrated restful sleep.
- **Contaminant-Strict Non-`Clean` Hygiene Rating & Filth Floor Invariant (`enforce_contaminant_strict_hygiene_rating`, `compute_contaminant_filth_floor`)**:
  - Enforces a strict hygiene invariant across `fastidious`, `standard`, and `unbothered` tiers, `get_bio_needs`, `update_bio_needs`, and `reconcile_hud_clock_and_needs`: **any non-zero quantity of active surface contaminants (`coverage_level > 0`) can NEVER yield `"Clean"`** (nor spotless synonyms like `"Spotless"`, `"Fresh"`, `"Pristine"`, `"Immaculate"`, `"Spiffing"`, `"Optimal"`, nor ambiguous `"fine"`/`"okay"`), even when `[HUD_SYNC]` emits `hygiene=Clean`.
  - Prevents un-narrated `filth` drops from scaling down or deleting `surface_contaminants` rows, maintains a minimum `filth >= 6` floor whenever any contaminant is present, and returns `"Clean"` only once all contaminants are explicitly washed/cleaned away (`coverage == 0`, `filth <= 7`).

### 3.51 Stringent Movement Intention, Proximity Appliance Resolution, Causal Item/Infrastructure State Persistence, Word-Based Needs & Value-Aligned Willpower Restoration (`SUB-50` — `MovementIntentCausalStateAndWordNeedsSystem`, `/needs`)
- **Stringent Movement Intention Gate, Proximity-Weighted Destination & Appliance Resolution, Travel-Time Realism & NPC Private-Residence Firewall (`evaluate_stringent_actor_movement_intent`, `resolve_destination_by_proximity_and_appliance`, `evaluate_npc_movement_and_private_residence_firewall`)**:
  - Blocks unintended conversational location drift across turns: neither `[HUD_SYNC: loc=...]`, `[STATE_DELTA]`, nor `TurnSpatialRoutineAnomalyDelta` can shift the Protagonist or co-present conversational partners during dialogue or stationary actions unless the player expressed locomotion intent, stepped into an adjacent same-site room for an appliance, continued an active `in_transit` journey, or suffered forced physical displacement. Masks transitive object-manipulation phrases (`"move the pot away from the stove"`, `"move the chair"`) so object handling is never mistaken for character relocation.
  - Resolves destination rooms and ubiquitous appliances/fixtures (`refrigerator`, `stove`, `coffee maker`, `toilet`, `shower`, `bed`) strictly by **physical proximity** (`LocationManager.estimate_distance_miles_between_locations`), preferring the current room or closest same-building room and refusing instant cross-building teleports when an appliance is nearby or unrequested across sites.
  - Converts cross-building trips whose distance exceeds `max_feasible_miles` in the turn's elapsed window into multi-turn `in_transit` progress, and blocks autonomous NPCs from teleporting into another character's private residence unless they own or cohabit there, were explicitly invited/escorted, or are conducting a hostile break-in or emergency response.
- **Causal Item & Appliance Thermal State Persistence, Sleeping-NPC Physical Action Lock & Post-Repair/Upgrade Durability Immunity (`reconcile_causal_item_and_appliance_states`, `enforce_sleeping_npc_physical_action_lock`, `record_and_evaluate_infrastructure_repair_and_upgrade_immunity`, `is_world_event_suppressed_by_repair_immunity`)**:
  - Persists causal physical state across `items`, `equipment_devices`, and `causal_thermal_ledger_json`: turning off a stove/burner or moving a heated vessel (`"Pot of Boiling Water"`) away from the heat source persists `is_active = False` on the heat source, immediately terminates `Boiling`, and cools the item deterministically over elapsed time (`Hot` -> `Warm` -> `Cool / Room-Temperature`), rewriting stale `"Boiling"` names, statuses, and descriptions.
  - Locks sleeping NPCs (`is_sleeping = True` or sleeping `current_activity`) against manipulating stoves, pots, doors, or relocating—and prevents silent auto-waking in `apply_npc_action_outcome` and `_simulate_npc_across_clock_window`—unless a valid wake trigger (`awoke_from_sleep`, daytime schedule wake phase, or external disturbance) occurs first.
  - Grants repaired and upgraded facility infrastructure (`HVAC`, boilers, generators, plumbing, elevators, appliances) persisted condition/tier metadata in `infrastructure_maintenance_ledger_json` and a multi-day breakdown-immunity grace window (`72h` base repair + `+168h` per upgrade tier), purging and suppressing scheduled or random breakdown events while immunity is active.
- **Expressive Word-Based Biological Needs Descriptors & Near-Zero Excretion Physical Inability Gate (`format_need_status_word`, `format_hud_needs_word_line`, `parse_word_or_numeric_need_override`, `evaluate_excretion_physical_ability_gate`)**:
  - Replaces raw `N/100` HUD and prompt meters with expressive word scales: **Hunger** (`Full`, `peckish`, `hungry`, `STARVING!`), bidirectional **Warmth** (`FREEZING!`, `cold`, `chilly`, `comfortable`, `warm`, `hot`, `sweltering`, `BURNING!`), **Thirst** (`Quenched`, `hydrated`, `thirsty`, `parched`, `DEHYDRATED!`), **Bladder** (`Empty`, `comfortable`, `filling`, `urgent`, `BURSTING!`), **Solids** (`Empty`, `settled`, `pressing`, `urgent`, `DESPERATE!`), **Energy** (`Energetic`, `alert`, `tired`, `exhausted`, `COLLAPSING!`), **Sleep Debt** (`Well-rested`, `drowsy`, `sleepy`, `sleep-deprived`, `DELIRIOUS!`), **Social** (`Fulfilled`, `content`, `lonely`, `isolated`, `TOUCH-STARVED!`), **Pain** (`Pain-free`, `sore`, `aching`, `throbbing`, `AGONIZING!`), **Willpower** (`Resolute`, `steady`, `strained`, `frayed`, `DEPLETED!`), **Libido** (`Calm`, `stirring`, `aroused`, `flushed`, `CONSUMING!`), **Adrenaline** (`Calm`, `focused`, `wired`, `SURGING!`), **Leisure** (`Content`, `restless`, `bored`, `BURNT OUT!`), and contaminant-strict **Hygiene** (with `/needs <field> <word|number>` accepting word overrides such as `/needs hunger peckish`).
  - Enforces physical conservation of mass when `bladder <= 5` (`Empty`) or `solids <= 5` (`Empty`): the character is physically unable to urinate or defecate from an empty body, injecting `[EMPTY BLADDER PHYSICAL INABILITY GATE (SUB-50)]` / `[EMPTY BOWELS PHYSICAL INABILITY GATE (SUB-50)]` directives and blocking empty relief resets.
- **Character-Value & Desire-Aligned Hedonic Willpower Restoration (`evaluate_hedonic_and_value_aligned_willpower_recovery`)**:
  - Restores `willpower` when characters indulge in pleasurable or deeply rewarding experiences—eating chocolate or favorite delicacies, drinking expensive vintage wine, satisfying libido, defeating a formidable opponent, receiving genuine praise, or engaging in joyful leisure—dynamically amplified when aligned with `character_preferences`, `character_concept`, `palate_profile`, and `backgrounds_and_wants`, and reduced to `0` when conflicting with personal aversions (such as alcohol for a sober teetotaler).

### 3.52 Solo Departure & Vehicle-Capacity NPC Co-Travel Gate, Unique Organization-Scoped NPC Identities with Diegetic Discovery & Non-Sapient Animal Cognition Invariants (`SUB-51` — `NpcCoTravelIdentityAndAnimalCognitionSystem`, `/fix identities`, `/fix animals`)
- **Solo Departure & Vehicle-Capacity NPC Co-Travel Decoupling Gate (`classify_departure_transport_profile`, `evaluate_npc_departure_co_travel_gate`)**:
  - Prevents co-located NPCs at a departure origin (such as an acquaintance at their residence or an executive at a meeting site) from unexpectedly following or materializing at the Protagonist's destination when the Protagonist departs solo or via capacity-bounded transport (`motorcycle = 0` default passengers / `1` max with explicit pillion invitation, `bicycle = 0`, `mount = 1` invited, `sedan = 3` invited, `foot = 0` unless invited or active party companion).
  - Enforces passenger slot budgets and biological locomotion speed compatibility across `reconcile_spatial_locations_atomic`, `reconcile_movement_vector_lock_and_immediate_arrival`, `upsert_payload`, `evaluate_colocated_npc_presence`, and `[HUD_SYNC: present=...]` post-turn scrubbing.
- **Unique Personal Names + Organization-Scoped Full Titles with Diegetic Discovery (`ground_unique_human_npc_identity_and_org_title`, `evaluate_npc_identity_diegetic_discovery`, `format_npc_diegetic_display_label`, `/fix identities`)**:
  - Ensures every sapient/human NPC instantiates in `people` with a unique canonical personal full name and an organization-scoped `full_title` (e.g., `"CEO of Global Logistics and Supply"` rather than a bare colliding `"CEO"`), preventing distinct role-holders across different organizations from merging into one database row.
  - Supports progressive diegetic discovery (`name_known_to_pc`, `title_known_to_pc`) so an unintroduced NPC displays to the player via their masked role/organization label until introduced by name, badge, business card, or dossier inspection.
- **Non-Sapient Animal Cognition, Pre-Verbal Telepathy, Speech Scrubbing & Ethological Drives (`classify_entity_sapience_and_species_tier`, `format_animal_telepathy_sensory_impression`, `scrub_non_sapient_animal_dialogue_from_narrative`, `enforce_animal_ethological_routine_and_goals`, `/fix animals`)**:
  - Preserves `sapience_tier = 'non_sapient_animal'` and `life_tier = 'animal_ethological'` on tamed or party-accompanying beasts (`Bear`, wolves, hounds, horses, big cats, raptors), stripping bracketed `[Bear]` moniker wrappers so animals never mutate into speaking humanoids.
  - Routes telepathic mind-reading of non-sapient animals strictly to pre-verbal sensory, territorial, hunger, scent, and safety-bond impressions; rewrites any `[VOICE: <Animal>]` / `[Animal]: "..."` dialogue tags into third-person narrator behavioral description; and heals anomalous human career goals or routines (such as `"professional timber inspection"`) back to species-authentic ethological drives.

### 3.53 Open-World Novel Destination Resolution, Anti-Hijack Site Disambiguation & Long-Path / Open-Area Transit Corridor Routing (`SUB-52` — `OpenWorldDestinationAndCorridorSystem`)
- **Dynamic Novel Destination Extraction & Registration Across All Vehicles, Mounts & Foot Modes (`detect_vehicle_or_corridor_travel_command`, `extract_explicit_player_destination_intent`, `infer_novel_location_metadata`)**:
  - Recognizes player travel commands across motorcycles, cars, trucks, rail, mounts, watercraft, aircraft, and foot travel (e.g., `"take the motorcycle to North-Eastern Manufacturing Corp"`, `"hike the forest trail to Red Pine Overlook"`, `"fly along the flight path to Northern Airfield"`), authorizing and registering valid newly discovered physical sites directly into `LocationManager` (`locations`) with cardinal-bearing-aware coordinates and region classification instead of rejecting them as unregistered.
- **Strict Anti-Hijack Site Disambiguation (`extract_distinctive_site_tokens`, `sites_are_genuinely_same_entity`)**:
  - Prevents newly named organizations, corporate/industrial facilities, or site-qualified rooms from ever snapping or aliasing onto unrelated pre-existing locations (such as the Protagonist's residence or own business office) due to shared generic nouns (`Office`, `Business Office`, `Main Office`, `Lobby`), catalog index fallbacks, or `[HUD_SYNC: loc=...]` substitutions.
- **Long-Path & Open-Area Transit Corridor Modeling (`classify_open_area_or_long_path`, `synthesize_open_corridor_waypoint_name`, `resolve_open_world_travel_and_corridor_routing`)**:
  - Models open exterior corridors—`roads` and `highways` (`54–58 mph` motorized), `forest trails` and `open terrain` (`4.2 mph` foot / `15 mph` mounted / `24 mph` off-road), `waterways` and `sea lanes` (`24 mph`), `rail corridors` (`58 mph`), and `flight paths` / `airspace` (`220 mph`)—auto-creating connecting `location_edges` and realistic commute time windows.
  - Single-turn reachable commutes arrive cleanly at the novel destination; multi-turn long-distance journeys place the traveler onto a diegetic open-area corridor waypoint (e.g., `"Open Highway — En Route to <Destination>"`, `"Forest Trail — En Route to <Destination>"`, `"Flight Path — En Route to <Destination>"`) with persisted mileage progress (`pending_protagonist_transit_*`) rather than snapping back inside the origin room.

