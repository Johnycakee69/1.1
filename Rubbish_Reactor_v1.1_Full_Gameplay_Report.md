# RUBBISH REACTOR (v1.1)
## Comprehensive Gameplay Concept, Game Structure, Mechanics & 6-Shift Campaign Script Report

| Field | Details |
| :--- | :--- |
| **Project Title** | *Rubbish Reactor: VR Simulation of Battery & Chemical Waste Reactions in Cambodia* |
| **Document Version** | **v1.1 — Full Gameplay & Campaign Script Report** (Standalone Document) |
| **Team** | **Team QUANTA** — Cambodia Academy of Digital Technology (CADT), SIMPLE Project |
| **Target Platform** | Standalone Meta Quest (Quest 2 / Quest 3), 100% Offline-Capable |
| **Core Tech Stack** | Unity (XR Interaction Toolkit), Blender (3D Assets), GAMA (SIMPLE GAMA–Unity Coupling) |
| **Campaign Structure** | **6 Playable Shifts** (~35–45 min total; 5–7 min per Shift) + 3 Additional Game Modes |
| **Sorting Station Setup** | **3 Color-Coded Bins + 1 Emergency `FIREPROOF` Sand Drum** (4 Drop-Off Targets) |
| **Languages** | Full Khmer (`ភាសាខ្មែរ`) & English Voiceover, Subtitles, and Diegetic Yard Signage |

---

## Executive Summary

**Rubbish Reactor v1.1** evolves the v1.0 educational prototype into a cohesive, tactile, replayable **Meta Quest VR game** set inside a covered outdoor waste-sorting yard in **Phnom Penh, Cambodia**. Grounded in real local hazards—including dry-season fires at the **Dangkor landfill** and the **July 2026 Kampong Speu battery recycling plant fire**—the game teaches players why **lithium-ion batteries**, **lead-acid batteries**, and **LPG kitchen gas canisters** must never be mixed, crushed, burned, or buried with ordinary trash.

Rather than feeling like a floating chemistry worksheet, v1.1 unifies all content under **one consistent in-game progression ("Shifts 1 → 6")**, **one shared 5-step VR Core Loop**, and **four distinct Game Modes**:

1. **Main Campaign (*6 Shifts to Safe Yard*):** A 35–45 minute narrative journey delivering Johnstone's three chemistry depths (*See It* in Shifts 1–2, *Write It* in Shifts 3–4, *Zoom In* in Shift 5, and a *38°C Dry-Season Crisis Finale* in Shift 6).
2. **Crisis Mode (*Dry-Season Yard Rescue*):** A standalone 60–90 second survival challenge powered by live GAMA spatial heat spread.
3. **Classroom Co-Op (*Mirror & Callout*):** Designed for Cambodian schools with 1 Quest headset mirrored to a projector and 20–40 watching classmates acting as Mission Control.
4. **Arcade Mode (*2-Minute Chaos Shift*):** A fast, escalating wave-sorting mode with `x2–x5` streak multipliers, 3 Safety Strikes, and a local class leaderboard.

> **Core Message:** *Never mix, crush, burn, or bury batteries and gas canisters with ordinary waste. See what happens, understand why, and separate them safely—because fire safety is a system responsibility, not the fault of individual workers.*

---

## 1. Updated Gameplay Concept & Creative Vision (v1.1)

### 1.1 Player Fantasy & Role
The player steps into the insulated gloves of **Dara**, a new safety trainee arriving at a busy Phnom Penh waste-sorting yard. Across **6 playable Shifts**, Dara evolves from an overwhelmed newcomer facing unlabeled piles in open sunlight into a skilled **Hazmat Reactor Tech** equipped with a thermal camera, acoustic gas sniffer, equation decoder, and quantum molecular lens—visibly transforming the entire yard into a **Safe Yard Certified** facility.

### 1.2 Cast of Characters
- **Dara (The VR Player):** First-person VR character wearing sleek black fingerless VR tech gloves with glowing cyan indicator lights (automatically switching to heavy insulated leather work gloves when operating metal tongs and the Fireproof drum).
- **Bong Sophea (Yard Supervisor & Mentor):** A warm, charismatic veteran Cambodian yard manager wearing an orange high-visibility vest over a blue shirt, tan trousers, and an orange safety cap. He stands near the sorting bins (or coaches via crackling walkie-talkie), speaks natural Khmer & English (*"Suosdei!"*, *"L'or nas!"*), celebrates streaks, and delivers two-step adaptive hints when the player pauses.

### 1.3 Visual Direction & Single-Scene Weather Variety
To stay realistic for a 5-person student team on Meta Quest 2 hardware, **the entire game reuses ONE cel-shaded Phnom Penh Waste Sorting Yard scene** modeled in Blender. Visual freshness across the 6 Shifts comes from **4 dynamic lighting/audio moods** and **5 persistent yard infrastructure upgrades**:

- **Mood 1 — Bright Phnom Penh Morning (`34°C`):** Crisp blue tropical sky, palm trees, corrugated roof light shafts, distant tuk-tuk hum *(Shifts 1 & 2)*.
- **Mood 2 — Warm Midday Lab (`35–36°C`):** Overhead ceiling fan creaking, brighter industrial console glow *(Shifts 3 & 5)*.
- **Mood 3 — Cambodian Monsoon Rainstorm (`27°C`):** Darkened storm sky, slanted rain streaks, metallic rain drumming on the tin roof, shimmering floor puddles *(Shift 4)*.
- **Mood 4 — Scorching 38°C Dry-Season Heatwave (`38°C`):** Intense golden-orange afternoon glare, pulsing thermometer, rising thermal tension *(Shift 6 & Crisis Mode)*.

![Figure 1 — Phnom Penh Waste Sorting Yard & 3 Bins + 1 Fireproof Drum Layout](./images/01_yard_layout_and_bins.svg)

### 1.4 The Recommended Sorting Station: 3 Color-Coded Bins + 1 Emergency `FIREPROOF` Drum
To keep VR ergonomics fast, readable, and aligned 1-to-1 with the game trailer, the sorting yard uses **3 everyday color-coded bins** (with Khmer script above English labels) plus **1 dedicated grey metal `FIREPROOF` sand drum** (= **4 drop-off targets total**):

| Target Station | Visual Color & Label (KH / EN) | What Goes Here? | Special Behavior |
| :--- | :--- | :--- | :--- |
| **Bin 1 — Normal** | **Green** — `ធម្មតា` / **NORMAL** | Non-recyclable everyday general trash (food wrappers, soiled scraps) | Dropping any battery or gas canister here triggers a Safe "What-If" Rewind (Story) or Safety Strike (Arcade). |
| **Bin 2 — Recyclables** | **Blue** — `កែច្នៃឡើងវិញ` / **RECYCLABLES** | Clean plastic bottles, empty aluminum soda cans, dry cardboard boxes *(after checking inside!)* | Rewards real inspection—players must check boxes before recycling them. |
| **Bin 3 — Hazardous & Batteries** | **Red Zone** — `សំរាមគ្រោះថ្នាក់ & ថ្ម` / **HAZARDOUS & BATTERIES** | Cool/intact Li-ion batteries; upgrades in Shift 2 to include an attached **Acid-Proof Plastic Tray** (Lead-Acid) and **Shaded Ventilated Gas Rack** (LPG canisters) | Keeps intact hazardous items separated from normal trash, metal scrap, and direct sunlight. |
| **Target 4 — Emergency Containment** | **Grey Steel Drum** — `ធុងការពារភ្លើង` / **FIREPROOF** *(yellow-black hazard stripe)* | **Actively overheating (`>55°C`), swollen, smoking, or sparking** Li-ion batteries | Requires **Insulated Tongs**. Dropping a sparking cell produces a loud steam hiss, billowing grey smoke, and immediate cooling! |

---

## 2. Game Structure & Dual-Layer Game Loop

### 2.1 Answering the Core Loop Design Question
**Should the game loop be different for each game mode?**  
**Decision: Use ONE Shared 5-Step Core Micro-Loop across every mode, and vary the Outer Loop by Game Mode.**

- **Why this works for VR learners:** Many pilot students in Phnom Penh will be wearing a Meta Quest headset for the first time. Reusing the exact same physical VR muscle memory across all 4 modes eliminates confusion and VR fatigue.
- **Why this works for a 5-person dev team:** Unity prefabs, gadgets, bins, and GAMA simulations are built **once**, and a lightweight `GameModeManager` swaps pacing, timers, win/fail rules, and UI overlays per mode.

![Figure 2 — Dual-Layer Game Loop Architecture (1 Shared Core Loop → 4 Game Modes)](./images/02_dual_layer_game_loop.svg)

### 2.2 Layer 1 — The Shared 5-Step Core Micro-Loop (~15–45s per cycle)
1. **SCAN & INSPECT:** Look for visual tells (puffy casing, crack, dent), sweep the **IR Thermal Camera** or **Acoustic Sniffer Wand**, or snap open taped cardboard boxes/broken devices.
2. **DIAGNOSE / PREDICT:** Identify the hazard class, lock a reaction prediction on the chamber dial, balance the chemical equation, or select the right GAMA micro-tool.
3. **ACT & INTERVENE:** Grab safely with **Insulated Tongs**, route to the correct bin or `FIREPROOF` drum, plug symptom hoses, deploy a micro-tool inside the GAMA dome, or slam down a **Firebreak Divider**.
4. **IMMEDIATE FEEDBACK:** Stylized safe reaction, layered controller haptics, 3D spatial sound effects, Bong Sophea's Khmer/English voice response, and live GAMA thermal/particle shifts.
5. **REWARD & REINFORCE:** Unlock Countermeasure Badges, install visible Yard Upgrades, flip the **"Days Safe"** board (`00 → 06`), or chain Arcade Streak Multipliers (`x2 → x5`).

### 2.3 Layer 2 — The 4 Game Modes Comparison Matrix

| Mode | Target Duration | Outer Loop Driver | Time Pressure | Failure Rule | GAMA Role | Build Priority |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Main Campaign (Shifts 1–6)** | 35–45 min total *(5–7 min/Shift)* | 6-Shift narrative arc + weather twists + 5 visible yard upgrades | Self-paced *(timed climax in Shift 6)* | Safe 2s "What-If" rewind *(zero dead-ends)* | Shift 5 Particles + Shift 6 Heat Spread | **MVP (S1,3,5,6) + Full Arc (+S2,4)** |
| **2. Crisis Mode (*Dry-Season Rescue*)** | 60–90 sec / run | Rising 38°C thermal countdown across 3 difficulty rack layouts | High *(live temp gauge)* | Stylized flare → **1-Click Instant Retry** | Live Spatial Neighbor Heat Propagation | **Round 2 Highlight / Demo Day** |
| **3. Classroom Co-Op (*Mirror & Callout*)** | 5–10 min / student | Teacher Shift-Selector + Freeze-Discuss + Class Safety Manual callouts | Teacher-controlled | Guided rewind & discussion | Any Shift launched on demand | **Pilot / School Essential** |
| **4. Arcade Mode (*2-Min Chaos Shift*)** | 2 min / shift | Accelerating rolling conveyor waves + `x2–x5` streak multipliers | Medium → High *(ramps every 30s)* | **3 Safety Strikes** ends shift | Random Mini-Hotspot Spikes | **Stretch Goal (Replayability)** |

---

## 3. Complete Game Mechanics Specification

### 3.1 Quest 2 Ergonomics & Comfort Rules
- **4 Simple Physical Actions Only:** **Grab, Point, Pull, Turn** (no awkward lab pipettes or tiny finger-pinch UI menus).
- **180° Curved Arm's-Reach Workstation:** Rolling delivery cart (left), Reaction Chamber & Equation Console (center), Fireproof Drum & 3 Color-Coded Bins (right). **Zero artificial joystick walking**—playable comfortably seated or standing with adjustable table height and left/right-hand toggle.
- **Visual & Sensory Safety:** Steady warning glows (never strobing/flashing lights), shape + color-coded icons for colorblind accessibility, and stylized cartoon-industrial FX (no gore, no real-world DIY hazard recipes).

### 3.2 VR Gadgets & Interactive Systems Catalog

| Gadget / System | Primary Engine | Exact VR Interaction | Gameplay Purpose |
| :--- | :--- | :--- | :--- |
| **IR Thermal Imaging Camera** | Unity XR + Shader | Point yellow/black handheld scanner at items; displays live color heat screen (`<30°C` Blue → `35–55°C` Amber → `>60°C` Red) & highlights hidden targets | Exposes **disguised hot batteries** inside taped boxes/speakers (Shifts 1–4, Arcade) and live GAMA thermal hotspots (Shift 6, Crisis). |
| **Acoustic / Gas Sniffer Wand** | Unity XR + 3D Audio | Sweep silver wand near items; emits Geiger-style beeps & tight controller pulses that accelerate near leaks | Detects **hissing LPG gas leaks** and **fizzing lead-acid cracks** buried inside mixed deliveries (Shifts 2, 4, Arcade). |
| **Snap-Open Unpacking** | Unity XR | Single grab & pull on box flaps or broken electronics casings | Forces detective inspection—players open suspicious containers before tossing cardboard into the Blue Recyclables bin. |
| **Insulated Grabber Tongs** | Unity XR + Physics | Squeeze trigger to clamp red-hot (`>55°C`), swollen, or acid-leaking items | Builds physical tension; attempting to grab a critical red-hot battery bare-handed gives a gentle warning buzz + Bong Sophea reminder (*"Use the tongs!"*). |
| **Reaction Chamber Console** | Unity XR | Flip 3 Stress-Test switches (*Compactor Crush*, *45°C Sun Lamp*, *Metal Scrap Drop*), turn 3-icon Prediction Dial, pull red-knobbed lever | Turns passive video watching into active Predict-Observe-Explain experimentation; includes side Pause/Rewind lever. |
| **Equation Console & Balance Meter** | Unity XR | Tap/slot glowing cyan chemical tiles, rotate 3 golden coefficient dials (`1–5`), watch green **Balance Meter** reach `100%`, plug glowing **Symptom Hoses** into product tiles | Replaces dull worksheets with tactile reactor puzzle-solving; unlocks permanent **Safety Countermeasure Badges**. |
| **Quantum Molecular Lens & Bullet-Time Wheel** | Unity XR + **GAMA ABM** | Raise magnifying glass to chamber to expand live 100–200 particle GAMA dome; turn thumb-wheel to slow time; aim reticle to auto-tag ions | Lets players step inside reactions smoothly at steady Quest FPS (with automatic recorded-trajectory fallback if needed). |
| **3 Active Micro-Intervention Tools** | Unity XR + **GAMA ABM** | Trigger chemistry-accurate tool inside slowed GAMA dome: **(1) Cryo Heat-Sink + Separator Patch**, **(2) Polymer Acid Barrier**, **(3) O₂ Blanket Field** | Players actively **break the reaction** at the molecular level by modifying GAMA simulation parameters in real time! |
| **Steel Firebreak Dividers** | Unity XR + **GAMA ABM** | Grab handle and slide steel divider down into shelf slot between stacked waste | Sets GAMA heat-conduction coefficient `k → 0` between adjacent shelf cells during Shift 6 & Crisis Mode. |

### 3.3 Hazard & Safe Decoy Behavior Matrix

| Item / Hazard | Visual & Gadget Tells | Macroscopic (Shifts 1–2) | Symbolic Equation & Rule (Shifts 3–4) | Submicroscopic GAMA Tool (Shift 5) | Correct Destination |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Lithium-Ion Battery** *(phone, power bank, e-bike cell — often disguised)* | Puffy pouch, **IR red-hot (`60–85°C`)**, heavy heartbeat haptic pulse | Swells, vents white toxic smoke, sparks & flares violently | `LiPF₆ → LiF + PF₅`<br>`PF₅ + H₂O → POF₃ + 2 HF`<br>**Rule:** Keep cool & dry; NEVER throw water on fumes! | **Cryo Heat-Sink + Separator Patch** (`cooling_rate ↑`, stop internal short) | Cool/Intact → **Red Hazardous Bin**<br>Hot/Sparking → **`FIREPROOF` Drum** |
| **Lead-Acid Battery** *(cracked motorbike / car battery)* | Wet crack, white crust, **Sniffer fizz**, gentle buzz | Leaks acid onto steel scrap; fizzes & produces `H₂` gas bubbles | `Pb + PbO₂ + 2 H₂SO₄ → 2 PbSO₄ + 2 H₂O`<br>`Fe + H₂SO₄ → FeSO₄ + H₂`<br>**Rule:** Store in **Acid-Proof Plastic Tray**, never on bare metal! | **Polymer Acid Barrier** (`barrier_active = true`, block `H⁺` from `Fe`) | **Red Zone → Acid-Proof Plastic Tray** |
| **LPG Gas Canister** *(dented mini kitchen canister)* | Dented seam, **3D spatial hiss**, tight rapid haptic buzz | Hisses under heat/crush; ruptures into stylized flame | `C₃H₈ + 5 O₂ → 3 CO₂ + 4 H₂O`<br>**Rule:** Store in **Shaded Ventilated Rack**; never crush or heat! | **O₂ Blanket Field** (`o2_block = true`, separate `O₂` from `C₃H₈`) | **Red Zone → Shaded Gas Rack** |
| **Safe Decoys** *(plastic bottle, soda can, clean cardboard, food wrap)* | Cool blue (`<30°C`) on IR, silent on Sniffer, intact | No reaction in chamber | Control group (verifies inspection) | None | Clean recyclables → **Blue Bin**<br>Other safe trash → **Green Bin** |

---

## 4. Complete 6-Shift Main Campaign Script & Playable Walkthrough

To avoid confusing players, **the entire in-game UI uses Shifts 1 through 6 exclusively** (never mixing "Level 1–3" and "Shift 1–6"). Academically, Shifts 1–2 deliver Johnstone's **Macroscopic (*See It*)** stage, Shifts 3–4 deliver the **Symbolic (*Write It*)** stage, Shift 5 delivers the **Submicroscopic (*Zoom In*)** stage, and Shift 6 delivers the **Full System Climax**.

![Figure 3 — The 6-Shift Phnom Penh Campaign Roadmap](./images/03_six_shift_campaign_roadmap.svg)

### 4.1 Master Shift Quotas & Unlock Conditions

| Shift | Title | Time / Weather | Part A: Experiment / Puzzle | Part B: Yard Quota | Unlock Requirement | Yard Upgrade Reward |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Shift 1** | *Hidden Heat* | Morning (`34°C`) | 1 Li-Ion Chamber Test | Sort **6 cart items** *(2 disguised)* | Test + **5/6 sorted** | **#1:** Sun Shade Canopy + 3 Bins (`01`) |
| **Shift 2** | *Acid, Rust & Gas* | Late Morning (`36°C`) | 1 Lead-Acid + 1 LPG Test | Sort **8 mixed items** *(dual gadgets)* | Both tests + **6/8 sorted** | **#2:** Acid Trays + Shaded Gas Rack (`02`) |
| **Shift 3** | *Battery Decoder* | Midday Lab (`35°C`) | Balance **3 Battery Equations** | Quick-check **3 yard items** | **3/3 equations** + **3/3 checks** | **#3:** `FIREPROOF` Sand Drum + Posters (`03`) |
| **Shift 4** | *Monsoon Trap* | Rainstorm (`27°C`) | Balance **1 LPG Equation** | Rescue **6 wet storm items** | LPG eq + **6/6 rescued** | **#4:** Roofed Bay + Firebreak Dividers (`04`) |
| **Shift 5** | *Inside the Reactor* | Afternoon Lab (`34°C`) | Inspect **3 GAMA Domes** | Stop **all 3 molecular reactions** | **3/3 GAMA domes cooled** | **#5:** Digital GAMA Thermal Monitor (`05`) |
| **Shift 6** | *38°C Heatwave!* | 2:00 PM Sun (`38°C`) | Unpack **2 Hidden Hotspots** | **60s GAMA Rescue** (3 moves) | **All rack cells < 40°C** | **Collection Truck** + Unlocks Crisis & Arcade |

---

### SHIFT 1 — *"First Day: Hidden Heat"*
- **Chemistry Stage:** *See It* (Macroscopic — Lithium-Ion Thermal Runaway)
- **Duration:** ~6 minutes | **Weather Mood:** Bright Phnom Penh Morning (`34°C`) | **Build Tier:** Core MVP
- **Tools Introduced:** Reaction Chamber Lever, IR Thermal Imaging Camera, Insulated Grabber Tongs
- **Completion Quota:** 1 Chamber Experiment + 6 Rolling Cart Items sorted (minimum 5/6 correct; mistakes rewind safely)

#### Opening Briefing
- **Visual:** Player spawns behind the curved workstation in an unshaded, sun-lit yard. The wall sign reads `DAYS SAFE: 00` with a faint scorch mark behind it. Bong Sophea waves warmly beside the unlabeled sorting buckets.
- **Bong Sophea (KH/EN):** *"សួស្តី (Suosdei), Dara! Welcome to your first shift in Phnom Penh! Last dry season, one hidden phone battery started a yard fire. Before you touch the sorting cart, let's test one safely inside our glass Rubbish Reactor!"*

#### Part A — Guided Chamber Experiment (1 Lithium-Ion Battery)
1. **Task 1 (Load & Predict):** Player grabs a puffy silver phone battery from the intake tray and places it onto the Reaction Chamber pedestal (door auto-seals with a crisp pneumatic *hiss*).
2. **Task 2 (Choose Real Yard Mistake):** Player flips the chunky **`COMPACTOR CRUSH`** toggle switch (or **`45°C SUN`** switch) and rotates the **3-Icon Prediction Dial** (*Swell/Flare*, *Fizz/Bubbles*, *Hiss/Flame*).
3. **Task 3 (Pull Red Trigger Lever):** Player reaches out with right VR glove and pulls down the red-knobbed lever.
4. **Reaction & Feedback:** Inside the chamber, the piston presses the battery → casing swells rapidly → thick white smoke billows → stylized orange sparks flare while controller haptics pulse a heavy rumble and the safety glass fogs slightly.
5. **Bong Sophea Explains:** *"See that? A damaged lithium battery heats itself in a chain reaction—that's thermal runaway! Never crush it or toss it into normal trash!"*

#### Part B — Applied Yard Triage Quota (`6 Items` on Rolling Cart)
Bong Sophea hands Dara the yellow-and-black **IR Thermal Camera** and heavy **Insulated Tongs**. Six mixed items arrive one by one on the rolling cart:

| # | Delivered Item | Disguise / Clue | Player Task | Correct Target |
| :---: | :--- | :--- | :--- | :--- |
| 1 | Empty plastic water bottle | Cool blue (`28°C`) on IR scan | Scan → pick up bare-handed | **Blue Bin (Recyclables)** |
| 2 | Swollen smartphone battery | Visibly puffy + `68°C` Red on IR + heartbeat haptic | Scan → grab with **Tongs** | **`FIREPROOF` Drum** *(temporary emergency sand bucket in Shift 1)* |
| 3 | **Taped Cardboard Box** *(Trap #1)* | Looks normal! IR scan reveals **`74°C RED HOT`** inside | Scan → **Snap-Open lid** → extract hidden e-bike cell with **Tongs** → recycle empty box | Hot cell → **`FIREPROOF` Drum**; Empty box → **Blue Bin** |
| 4 | Crushed food wrapper | Cool blue (`29°C`) on IR | Scan → sort bare-handed | **Green Bin (Normal)** |
| 5 | **Broken Bluetooth Speaker** *(Trap #2)* | Rattles + warm amber (`48°C`) on IR | Scan → **Snap-Open back cover** → pull out intact Li-ion pack | **Red Bin (Hazardous & Batteries)** |
| 6 | Clean aluminum soda can | Cool blue (`27°C`) on IR | Scan → sort bare-handed | **Blue Bin (Recyclables)** |

- **Mistake / Safe Rewind Script:** If the player drops a battery into the Green Normal Bin, a 2-second safe stylized smoke puff hologram rises from the bin, Bong Sophea calls out *"Whoa! That battery would ignite the garbage truck—let's rewind and keep it separate!"*, and the item snaps back cleanly to the cart.
- **Shift 1 Complete & Upgrade #1:** Quota hits `6 / 6`! A cheerful bell rings. A **Sun Shade Canopy** unfurls over the sorting table and bright Khmer/English **3 Color-Coded Bins** drop into place. Wall board flips **`00 → 01`**!

---

### SHIFT 2 — *"Acid, Rust & Kitchen Gas"*
- **Chemistry Stage:** *See It* (Macroscopic — Lead-Acid Corrosion & LPG Canister Rupture)
- **Duration:** ~6 minutes | **Weather Mood:** Bright Late Morning (`36°C`) | **Build Tier:** Full Campaign Expansion
- **New Tool Introduced:** **Acoustic / Gas Sniffer Wand** (proximity Geiger audio + tight haptic ticks)
- **Completion Quota:** 2 Chamber Experiments (Lead-Acid + LPG) + 8 Mixed Yard Items sorted (minimum 6/8 correct)

#### Opening Briefing
- **Visual:** A motorbike repair shop cart and a street-food kitchen delivery arrive together. Wall thermometer reads `36°C`.
- **Bong Sophea (KH/EN):** *"Good morning! Today we have motorbike batteries and mini kitchen gas canisters. Not every hazard glows hot on thermal—grab the new **Acoustic Sniffer Wand** to hear leaks and acid fizz!"*

#### Part A — Guided Chamber Experiments (2 Hazards)
1. **Experiment 1 — Lead-Acid Battery on Steel Scrap:**
   - Player loads a cracked motorbike battery into the chamber, flips **`METAL SCRAP DROP`**, locks prediction (*Fizz & Bubbles*), and pulls the red lever.
   - **Reaction:** Acid drips onto steel nails inside the chamber → vigorous fizzing + rising cyan bubbles (`H₂` gas) + sharp sizzling 3D spatial audio.
   - **Bong Sophea:** *"Battery acid eats right through steel scrap and releases flammable hydrogen gas! Never store cracked batteries on bare metal!"*
2. **Experiment 2 — Dented LPG Kitchen Canister under Heat:**
   - Player loads a dented mini-LPG canister, flips **`45°C SUN LAMP`**, locks prediction (*Hiss & Rupture*), and pulls the red lever.
   - **Reaction:** Pressurized high-pitched hiss rises → canister seam ruptures into a dramatic, safe stylized orange flame arc!
   - **Bong Sophea:** *"Left in the hot sun or crushed in a landfill, pressurized gas canisters turn into rockets—just like the dry-season fires at Dangkor!"*

#### Part B — Applied Yard Triage Quota (`8 Mixed Items` — Dual-Gadget Inspection)
Player uses **BOTH** the IR Thermal Camera (left hip holster) and Acoustic Sniffer Wand (right hip holster):

| # | Delivered Item | Gadget Clue | Correct Target |
| :---: | :--- | :--- | :--- |
| 1 | Cracked motorbike Lead-Acid battery | Sniffer **fizzes** + white crust on casing | **Red Zone → Acid-Proof Tray** |
| 2 | Dented kitchen LPG canister buried in food scraps | Sniffer **rapid beeps + 3D spatial hiss** | **Red Zone → Shaded Gas Rack** |
| 3 | Clean cardboard stack | Cool on IR, silent on Sniffer | **Blue Bin (Recyclables)** |
| 4 | Intact rechargeable power bank | Cool on IR, battery icon visible | **Red Bin (Hazardous & Batteries)** |
| 5 | **Rusted Car Battery sitting on steel bolts** | Sniffer **loud fizzing** | **Red Zone → Acid-Proof Tray** *(Tongs required)* |
| 6 | **Hidden hot phone battery in taped parcel** *(Throwback!)* | Silent on Sniffer, **`71°C RED`** on IR Camera! | **Snap-Open → `FIREPROOF` Drum** *(Tongs)* |
| 7 | Half-full dented mini-LPG canister | Sniffer **tight buzz + hiss** | **Red Zone → Shaded Gas Rack** |
| 8 | Empty plastic drink bottle | Cool & silent | **Blue Bin (Recyclables)** |

- **Shift 2 Complete & Upgrade #2:** Quota hits `8 / 8`! Permanent heavy-duty **Acid-Proof Plastic Trays** and a **Shaded Ventilated Gas Rack** bolt onto the Red Hazardous zone. Wall board flips **`01 → 02`**!

---

### SHIFT 3 — *"The Battery Decoder"*
- **Chemistry Stage:** *Write It* (Symbolic — Balancing Battery Equations & Unlocking Real Countermeasures)
- **Duration:** ~7 minutes | **Weather Mood:** Warm Midday Workshop (`35°C`) | **Build Tier:** Core MVP
- **New System Introduced:** **Reactor Equation Console** (Cyan Chemical Tiles + 3 Golden Rotary Coefficient Dials + Glowing Green **Balance Meter** + Symptom Hoses)
- **Completion Quota:** Balance **3 Battery Equations** (hints allowed) + Clear **3 Quick Yard Countermeasure Checks**

#### Opening Briefing
- **Visual:** The futuristic **Equation Console** slides up smoothly from the front of the Rubbish Reactor machine; the glowing green **Balance Meter** boots up on the right.
- **Bong Sophea (KH/EN):** *"You've seen what happens—now let's decode **why**! Turn the golden dials to balance the atoms on both sides, then plug the symptom hose into the gas you saw!"*

#### Part A — 3 Tactile Equation Puzzles + Symptom Hose Linking
1. **Equation 1 — Lithium Electrolyte Breakdown:**
   - **Target:** `LiPF₆ → LiF + PF₅` *(Simple 1 : 1 : 1 warm-up introducing tile snapping & checking the green Balance Meter).*
   - **Payoff:** Console highlights how heat breaks the battery's electrolyte salt (`LiPF₆`) into reactive `PF₅` gas.
2. **Equation 2 — The Lithium Water Trap (Critical Safety Discovery!):**
   - **Target:** `PF₅ + H₂O → POF₃ + 2 HF`
   - **Gameplay:** Initially `HF` dial sits at `1` → Balance Meter bars glow amber at `75%` and show `H: 2 vs 1` and `F: 5 vs 4`. Player turns the golden right dial from **`1 → 2`** → Balance Meter surges to **`100% GREEN`** with a harmonic lock chime!
   - **Symptom Hose Link:** Player grabs the glowing hose coming from the chamber's *Thick Toxic White Smoke* vent and plugs it straight into the `2 HF` tile.
   - **Countermeasure Badge Unlocked:** A bright red-and-gold badge stamps onto the console: **`⚠ RULE: NEVER THROW WATER ON LI-ION FUMES! (Water + PF₅ = Toxic HF Gas!)`**.
3. **Equation 3 — Lead-Acid on Steel Scrap:**
   - **Target:** `Fe + H₂SO₄ → FeSO₄ + H₂` *(plus reference view of internal battery reaction `Pb + PbO₂ + 2 H₂SO₄ → 2 PbSO₄ + 2 H₂O`)*.
   - **Symptom Hose Link:** Player plugs the *Rising Gas Bubbles* hose into the `H₂` tile.
   - **Countermeasure Badge Unlocked:** **`⚠ RULE: ACID + STEEL = FLAMMABLE H₂! USE PLASTIC TRAYS!`**

#### Part B — 3 Quick Applied Countermeasure Checks
Three rapid yard situations test the rules just decoded:
1. A smoking Li-ion cell sits next to a **Water Bucket** and the **Dry Sand Drum** → Player chooses **Dry Sand (`FIREPROOF`) Drum** (choosing water triggers a safe *"Remember PF₅ + H₂O → 2 HF!"* warning rewind!).
2. A cracked Lead-Acid battery arrives next to a bare steel shelf and a **Plastic Acid Tray** → Player puts it in the **Plastic Acid Tray**.
3. A clean empty soda can arrives → **Blue Recyclables Bin**.

- **Shift 3 Complete & Upgrade #3:** The permanent heavy grey **`FIREPROOF` / `ធុងការពារភ្លើង` Dry Sand Containment Drum** locks into the center yard alongside clear bilingual Khmer/English Hazard Posters! Wall board flips **`02 → 03`**!

---

### SHIFT 4 — *"Fire Triangle & Monsoon Trap"*
- **Chemistry Stage:** *Write It* (Symbolic LPG Combustion + Real-World Weather Application)
- **Duration:** ~7 minutes | **Weather Mood:** Sudden Cambodian Rainstorm (`27°C`, rain audio on tin roof!) | **Build Tier:** Full Campaign Expansion
- **Completion Quota:** Balance **1 LPG Combustion Equation** + Rescue **6 Wet Monsoon Delivery Items**

#### Opening Briefing
- **Visual:** Heavy tropical clouds roll over the palm trees; rain begins drumming against the corrugated metal roof as puddles form near the yard entrance!
- **Bong Sophea (KH/EN):** *"Monsoon rain just hit Phnom Penh! First decode how LPG gas burns on the console—then hurry, a wet delivery cart just pulled in near the puddles!"*

#### Part A — LPG Combustion & Fire Triangle Puzzle (1 Equation)
- **Target:** `C₃H₈ + 5 O₂ → 3 CO₂ + 4 H₂O`
- **Gameplay:** Player rotates the three golden dials (`O₂ → 5`, `CO₂ → 3`, `H₂O → 4`) watching the green Balance Meter climb element by element (`C`, `H`, `O`) until `100%` locks in!
- **Fire Triangle Link:** Player connects the 3 glowing sides on the console: **Fuel (`C₃H₈`) + Oxygen (`O₂`) + Heat (`Sun/Spark`) → Fire!** Removing *any* single side stops combustion.

#### Part B — Monsoon Delivery Rescue Quota (`6 Wet Storm Items`)
Rain drips onto an open delivery cart next to a glistening floor puddle—directly testing Shift 3's **No Water on Damaged Li-Ion** rule!

| # | Wet Storm Item | Clue & Urgency | Correct Action |
| :---: | :--- | :--- | :--- |
| 1 | **Wet cardboard box with leaking Li-ion battery** | Faint white `HF` vapor starting near puddle! (`64°C` IR) | Grab fast with **Tongs** → Dry **`FIREPROOF` Sand Drum**! |
| 2 | Wet intact plastic bottles | Cool & silent | **Blue Bin (Recyclables)** |
| 3 | **Damaged e-bike battery sliding toward puddle** | IR red-hot (`72°C`) + ticking haptic heartbeat | Snatch with **Tongs** → Dry **`FIREPROOF` Sand Drum**! |
| 4 | Rain-soaked LPG canister | Sniffer hisses on dented valve | Move to **Shaded Ventilated Gas Rack** |
| 5 | Wet cracked motorbike battery | Sniffer fizzes | Move to **Acid-Proof Plastic Tray** |
| 6 | Wet food trash bag | Cool & silent | **Green Bin (Normal)** |

- **Shift 4 Complete & Upgrade #4:** A **Weatherproof Roofed Storage Bay** expands over the hazard racks and **Movable Steel Firebreak Dividers** unlock on the tool rail! Wall board flips **`03 → 04`**!

---

![Figure 4 — Live GAMA Simulation in VR: Shift 5 Molecular Lens & Shift 6 Crisis Heat Spread](./images/04_gama_micro_and_crisis_visual.svg)

### SHIFT 5 — *"Inside the Reactor"*
- **Chemistry Stage:** *Zoom In* (Submicroscopic — Live GAMA Agent-Based Molecular Intervention)
- **Duration:** ~7 minutes | **Weather Mood:** Calm Late Afternoon Lab (`34°C`) | **Build Tier:** Core MVP
- **New Gadgets Introduced:** **Quantum Molecular Magnifying Lens**, **Bullet-Time Scrub Wheel**, and **3 Active Micro-Intervention Tools**
- **Completion Quota:** Inspect & **Actively Stop All 3 Live GAMA Particle Reactions**

#### Opening Briefing
- **Visual:** A glowing cyan **Quantum Molecular Lens** rises on the workbench pedestal.
- **Bong Sophea (KH/EN):** *"You saw the fires and decoded the equations. Now hold up the **Molecular Lens** to zoom all the way down to the ions and molecules—and stop each chain reaction live!"*

#### Part A & B Combined — 3 Playable GAMA Molecular Interventions (100–200 Live Agent Particles each)
For each of the 3 hazards, the player holds the lens close to the chamber → a translucent 3D GAMA particle dome expands right in front of them → player turns the **Bullet-Time Wheel** to slow racing particles, aims to auto-tag key ions (pulsing their matching equation symbols cleanly with zero tedious text-dragging), and fires the chemistry-accurate Micro-Tool:

1. **Dome 1 — Lithium-Ion Thermal Runaway (`Li⁺` & Electrolyte Agents):**
   - *Observation:* The polymer separator wall tears open; glowing red `Li⁺` ions rush across while electrolyte molecules break apart faster and faster as the GAMA temperature meter climbs red (`80°C+`).
   - *Player Task:* Aim lens to tag `Li⁺` & `PF₅` → turn Bullet-Time Wheel → trigger **Cryo Heat-Sink + Separator Patch** across the breach!
   - *GAMA Response:* `cooling_rate` spikes, separator wall seals emerald green, particle speeds drop dramatically, and temperature stabilizes!
2. **Dome 2 — Lead-Acid on Steel (`H⁺` & `Fe` Agents):**
   - *Observation:* Fast `H⁺` ions strike grey `Fe` steel lattice atoms, stripping electrons as `Fe²⁺` dissolves and paired `H₂` gas bubbles float upward.
   - *Player Task:* Tag `H⁺`, `Fe²⁺`, and `H₂` → slide the **Polymer Acid Barrier** between the acid layer and steel wall!
   - *GAMA Response:* `barrier_active = true` → `H⁺` ions bounce harmlessly off the barrier and `H₂` bubble generation drops to zero!
3. **Dome 3 — LPG Propane Combustion (`C₃H₈` & `O₂` Agents):**
   - *Observation:* Orange `C₃H₈` propane molecules collide violently with blue `O₂` molecules, bursting into bright yellow sparks and forming `CO₂` + `H₂O`.
   - *Player Task:* Tag `C₃H₈` & `O₂` → activate the **O₂ Blanket Field** to sweep blue `O₂` molecules out of the reaction zone!
   - *GAMA Response:* `o2_block = true` → propane molecules have no oxygen left to collide with; sparks vanish as the **Fire Triangle** breaks!

- **Shift 5 Complete & Upgrade #5:** A live **Digital GAMA Thermal Monitor** powers up over the main storage rack! Wall board flips **`04 → 05`**!

---

### SHIFT 6 (CAMPAIGN FINALE) — *"38°C Dry-Season Heatwave"*
- **Chemistry Stage:** *Full System Synthesis* (Inspired by the July 2026 Kampong Speu Battery Fire)
- **Duration:** ~6 minutes | **Weather Mood:** Scorching 2:00 PM Dry-Season Sunlight (`38°C`) | **Build Tier:** Core MVP / Grand Finale
- **Completion Quota:** Unpack **2 Hidden Sun-Baked Hotspots** (Stage 1) + **Cool All 6 Storage Rack Cells < 40°C within 60 Seconds** (Stage 2)

#### Opening Briefing
- **Visual:** Intense golden-orange dry-season sunlight pours under the tin roof. The wall thermometer pulses **`38°C`**. An overloaded truck drops unsorted, sun-baked waste right onto the crowded storage rack just before the Ministry inspection!
- **Bong Sophea (KH/EN):** *"Dara! It's thirty-eight degrees and the rack is packed tight—batteries right next to LPG canisters! If one cell enters runaway, the whole yard will blow! Use everything you learned!"*

#### Stage 1 — Inspection Rush (2 Hidden Hotspots, ~90 seconds)
- Player scans the incoming sun-baked pile with the **IR Thermal Camera**, spots **2 disguised thermal hotspots** (a swollen e-bike battery inside a cardboard crate and a smoking power bank inside a plastic bin), snaps them open, and isolates both with **Insulated Tongs** into the **`FIREPROOF` Sand Drum**.

#### Stage 2 — The 60-Second GAMA Chain-Reaction Rescue (Boss Climax!)
- **Trigger:** **ALARM!** One crushed lithium pack on the 3×2 storage rack hits `86°C`! Live **GAMA Spatial Neighbor Heat Rings** radiate outward—warming neighboring batteries (`54°C`) and creeping toward **2 grey LPG gas canisters**! A bold `00:60` countdown ticks above the rack.
- **The 3 Winning Hero Moves:**
  1. **Isolate the Heat Source:** Grab the `86°C` runaway battery with **Insulated Tongs** and dunk it straight into the **`FIREPROOF` Sand Drum** (*loud steam hiss — active heat source removed from radius `R`!*).
  2. **Break the Fuel Bridges:** Pull both adjacent **LPG Gas Canisters** off the hot rack and place them safely in the **Shaded Ventilated Gas Rack**.
  3. **Slam the Firebreak Dividers:** Grab the steel **Firebreak Dividers** (unlocked in Shift 4) and slide them between the remaining warm battery packs (`k → 0`)!
- **Safe Failure / Retry Rule:** If heat reaches an LPG canister before containment, a safe stylized orange flare triggers with zero gore/strobing, Bong Sophea says *"Heat jumped across the packed rack—that's why spacing saves lives! Hit Retry and break the bridge first!"*, and a **1-Click Instant Retry** button resets Stage 2 cleanly.

#### Epilogue — Systemic Victory & Unlocks
- **Visual:** Every cell on the Digital GAMA Thermal Monitor cools smoothly from critical **RED → AMBER → SAFE GREEN (`30°C`)**!
- **The Collection Truck Arrives:** The yard gate opens and a clean green-and-white **Licensed E-Waste Collection Truck** (inspired by Ministry of Environment / Ecobatt drop-off initiatives) rolls up to haul away the safely separated crates!
- **Bong Sophea (KH/EN):** *"ល្អណាស់ (L'or nas), Dara! Proper bins, dry sand, shade, spacing, and real collection—that's how we keep Cambodia's yards safe!"*
- **Final Screen:** Wall board flips to **`SAFE YARD CERTIFIED!`** The holographic 3-Star **`CAMPAIGN COMPLETE`** summary pops up (`FINAL SCORE: 10,000 • SHIFTS 1–2 SEE IT 100% • SHIFTS 3–4 WRITE IT 100% • SHIFTS 5–6 ZOOM IN 100%`) and permanently unlocks standalone **Crisis Mode** and **Arcade Chaos Shift**!

---

## 5. Playable Flow of the Other 3 Game Modes

### 5.1 Crisis Mode — *"Dry-Season Yard Rescue"* (60–90 Seconds)
- **Mode Select Console:** Players pick from **3 Difficulty Rack Layouts**:
  1. *Standard Yard* (1 thermal hotspot, 1 LPG canister, generous spacing)
  2. *38°C Heatwave* (2 thermal hotspots, tighter rack spacing)
  3. *Packed Yard — Kampong Speu Challenge* (crowded 3×2 rack, 2 hotspots, 2 LPG canisters)
- **Win Condition & Medals:** Cool all shelf cells below `40°C` before flashpoint! Earn **Gold (`>30s left`)**, **Silver (`>15s left`)**, or **Bronze (`cleared`)** Rescue Medals with instant **1-Click Retry**.

### 5.2 Classroom Co-Op Mode — *"Mirror & Callout"* (5–10 Min / Rotation)
- **Setup:** 1 Meta Quest mirrored wirelessly/USB to a classroom TV or projector + **1-Page Printable Bilingual *Yard Safety Manual*** distributed to all 20–40 watching students.
- **Teacher Control Tablet / Desktop Overlay:**
  - `Jump to Any Shift (1–6)` or specific hazard without replaying tutorials
  - `⏸ Freeze Reaction` (pauses bubbles, smoke, or GAMA ions mid-flight for a 30-second class Q&A!)
  - `🌐 Khmer / English` instant subtitle & voice switcher
- **Playable Loop:** VR student scans a hazard → watching classmates look up the rule on their 1-page manual and shout *"Keep acid off steel — Acid-Proof Tray!"* or *"No water on PF₅ fumes!"* → VR student executes → **`CLASS BONUS +500`** recap screen → smooth 6-minute rotation to the next student!

### 5.3 Arcade Mode — *"2-Minute Chaos Shift"* (High-Score Replay)
- **Escalating Waves (02:00 Clock):**
  - *Wave 1 (2:00–1:30):* Steady cart speed; normal decoys + obvious hazards.
  - *Wave 2 (1:30–0:45):* Faster conveyor; disguised taped boxes & broken speakers arrive!
  - *Wave 3 (0:45–0:00):* Max speed + **Sudden Mini-Hotspot Alert** (a sparking pouch battery rolls down the belt requiring an instant Tongs → `FIREPROOF` Drum save for **`+1,000 HERO SAVE`**!).
- **Scoring, Strikes & Ranks:**
  - Consecutive correct sorts build **`x2` → `x3` → `x5` Streak Multipliers**.
  - **3 Safety Strikes (`♥♥♥`):** Wrong sort or bare-handing a red-hot battery costs 1 Strike and resets the streak; 3 Strikes ends the shift early.
  - **Yard Safety Ranks (Offline Local Leaderboard):** *Trainee Sorter* → *Safe Handler* → *Hazmat Detective* → **`★ MASTER REACTOR TECH ★`**.

---

## 6. Technical Implementation, GAMA Coupling & 16-Week Team Roadmap

### 6.1 Unity XR ↔ GAMA Agent-Based Coupling Architecture
- **Shift 5 (Molecular Particle Model in GAML):**
  - Species: `ion_li`, `electrolyte_mol`, `h_ion`, `fe_atom`, `propane_mol`, `o2_mol` (capped at **100–200 instanced low-poly spheres** to guarantee 72 FPS on Quest 2).
  - Real-time Unity → GAMA inputs: `time_scale` (Bullet-Time Wheel `0.15–1.0`), `cooling_rate` (Heat-Sink), `separator_patched` (`bool`), `barrier_active` (`bool`), `o2_block` (`bool`).
  - GAMA → Unity outputs: Particle positions/states + `reaction_temp` + `reaction_halted` flag.
- **Shift 6 & Crisis Mode (Spatial Heat-Spread Model in GAML):**
  - Species: `waste_item` with attributes `temperature`, `hazard_type`, `flashpoint`, `position`, `isolated_in_sand`.
  - Rule: Each step, overheating items transfer heat `ΔT = k * (T_src - T_nbr)` to neighbors within radius `R`; inserting a steel Firebreak sets `k → 0`; moving an item to the `FIREPROOF` drum triggers rapid cooling.
- **Quest 2 Performance Safety Net:** If live TCP/WebSocket coupling ever dips below 72 FPS on standalone Quest 2, Shift 5 seamlessly switches to pre-recorded GAMA trajectory playback while keeping all interactive Micro-Tools responsive.

### 6.2 16-Week Scope Safety Strategy & Team QUANTA Ownership

| Delivery Phase | Included Content | Estimated Playtime |
| :--- | :--- | :--- |
| **Contest MVP (Weeks 1–12)** | **Shifts 1, 3, 5 + Shift 6 Finale** + Classroom Mirror Mode + 3 Bins & `FIREPROOF` Drum | ~25 minutes *(all 3 chemistry depths + GAMA climax)* |
| **Full v1.1 Release (Weeks 13–16)** | Adds **Shift 2** (*Acid & LPG Sniffer*), **Shift 4** (*Monsoon Rain Twist*), standalone **Crisis Mode (3 Layouts)**, and 1-page Classroom Manual | ~40 minutes campaign + endless Crisis replay |
| **Post-Contest Stretch** | **Arcade Chaos Shift (2-Min Wave Mode)** + Hand-Tracking Support + EV Scooter / CFL hazards | Unlimited replayability |

| Role | Team Member | Core v1.1 Responsibilities |
| :--- | :--- | :--- |
| **Project Lead & Game Designer** | **Lim Savlian** | Own Shift 1–6 pacing & quotas, disguised-hazard item list, Countermeasure payoffs, Crisis Mode 3 rack layouts, and pilot test rubric. |
| **Unity / VR Developer** | **Kim Seandavid** | Build `GameModeManager`, `ShiftGoalManager`, IR Thermal Camera shader, Sniffer audio/haptics, Equation Console & Balance Meter, and Quest 2 optimization. |
| **GAMA Modeller** | **Chi Kenh** | Author GAML particle species + 3 Micro-Intervention parameters (`cooling_rate`, `barrier_active`, `o2_block`) and Shift 6/Crisis spatial neighbor heat propagation. |
| **3D Artist (Blender)** | **Touch Sokunpanha** | Model cel-shaded Phnom Penh yard, 3 Khmer/EN bins, `FIREPROOF` drum, Rubbish Reactor chamber, IR Camera, Sniffer Wand, Tongs, disguised boxes, and Yard Upgrade props. |
| **Content, Chemistry & Khmer Lead** | **Sokhom Sovandanith** | Verify all equations & countermeasures with chemistry mentor, script Bong Sophea's Khmer/English lines, build the 1-Page Classroom Safety Manual, and run the 10–15 student pilot. |
