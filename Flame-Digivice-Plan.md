# Flame Digivice — Game Documentation and Cute 2D Art Plan

Two-player virtual-pet game for Candy (S26 Ultra) and her husband (iPhone 17 Pro). It runs in the browser, so it works on both phones with no app install. It is a single file, `flame-digivice.html`.

---

## 0. Status (v3 built: jobs and skill trees; v2 cute art)
`flame-digivice.html` now has the cute 2D chibi look from section 2. Done: all 7 animals x 4 stages (eggs, cubs, guardians with scarf, ascended with halo and sparkles), moods (happy, hungry, sleepy, hurt, win, sad), blinking eyes, chibi boss avatar with hat, suit and shades options, day/evening/night rooms, speech bubbles, heart and sparkle particles, emoji menu icons, and softer bars. Game logic, saves (`flame-digivice-v1`), linking, battles and trading are unchanged.
Also built in v3: levels, MapleStory-style jobs and skill trees (section 5), skill points, equipped skills in both battle modes, level sync. Still to do: sound set with mute toggle, extra boss hats and expressions, per-species attack animations, and testing on both real phones.

## 1. What exists today (v1 systems)

| Area | What it does |
|---|---|
| Device | Black and gold digivice shell, LCD screen, buttons A (next / fire), B (OK), C (back / guard). Tap the screen or use the buttons. |
| Partners | 7 flame animals: Sky Owl, Storm Wolf, Rain Heron, Sun Tiger, Lightning Stag, Cloud Fox, Mist Raven. Stages: Egg, Cub, Guardian, Ascended. |
| Boss avatar | Suited character you style (suit, hat, shades, tie and pin flame colour). Same flame as partner gives +10% attack. |
| Raising | Feed, train (timing minigame), hatch, evolve, shop, partner box (max 6). Hunger and energy change with real time but nothing dies. |
| Battles | Turn-based (Attack, Burst, Guard, Boss Order) and real-time duel (timed fire, guard). |
| Trading | Coins (10/25/50), items, whole partners. Both players must confirm. |
| Linking | Peer-to-peer over WebRTC with a 4-letter room code (PeerJS public broker). Practice vs Bot works offline. |
| Saving | `localStorage` per phone (key `flame-digivice-v1`). |

### Flame ring (type chart)
Order: Sky, Storm, Rain, Sun, Lightning, Cloud, Mist (then loops to Sky). Each flame deals x1.4 to the next two, x0.7 to the previous two, x1.0 to the rest. Only Flame Burst (turn mode) and duel shots use the chart.

### Economy
- Training hit: +3 coins (5 hits per session, costs 20 energy).
- Battle win vs player: +40 coins, 25 xp. Loss: +12 coins, 8 xp.
- Practice bot: win +15 coins, 10 xp. Loss +5 coins, 3 xp.
- Shop: Meat Treat 10, Flame Candy 8, Training Weights 30, Flame Charm 60, random egg 80.

### Stats
`HP = 70 + 30*stage + 4*trainedHP`, `ATK = 12 + 7*stage + 1.5*trainedATK`, `DEF = 8 + 5*stage + 1.2*trainedDEF`, `SPD = 10 + 4*stage + 1.2*trainedSPD`. Belly under 25 reduces all stats by 15%.

### Network protocol (JSON messages)
`hello {spec}`, `chal {mode, spec}`, `chal_ok {spec}`, `chal_no`, `start {mode, seed}`, `mv {m}`, `hit {d}`, `hp {hp, g, d}`, `ko`, `offer {offer}`, `tok`, `tcancel`.
- Turn battles are lockstep: both phones run the same `resolveTurn()` with a shared seeded RNG.
- Duels: each phone owns its own HP.
- All incoming data is sanitised (escaped strings, clamped numbers, validated colours).

### Known limits
- Different mobile carriers can block WebRTC (no TURN relay). Same Wi-Fi or a hotspot works.
- Needs internet for the room-code broker (unpkg for PeerJS, Google Fonts).
- Not usable inside the Claude artifact preview for two players (sandbox blocks WebRTC). Use the GitHub Pages URL.
- Real two-phone linking has not been tested on devices yet.

---

## 2. Visual redesign: cute 2D characters (v2 plan)

### Goal
Make partners and bosses much cuter and more expressive, like a modern chibi pet game, while keeping the dark black-and-gold digivice shell. All art is original. Do not copy any existing anime character, mascot or creature design.

### Art direction
- **Chibi proportions:** head about 60% of the body, tiny rounded body, short stubby limbs, no sharp angles.
- **Faces:** big glossy eyes with two highlights, small blush circles, tiny mouth that changes with mood (happy, hungry, sleepy, angry, sad, proud).
- **Line and colour:** thick soft outline in a darker shade of the base colour, flat colour with one soft highlight and one soft shadow. Each flame colour appears as a glowing tail tip, forehead mark and little floating flame wisps.
- **Palette:** keep black, gold and crimson for the shell and UI. Creatures use warm pastel base colours so they stand out against the dark LCD.
- **Boss avatars:** chibi suited character with oversized fedora, round face, optional shades, tiny flame pin. Add 3 face expressions and 4 hat styles.
- **Rooms:** 3 cosy backdrops for the LCD (lounge, garden, training dojo) that change with the time of day.

### Partner forms (original designs)
| Flame | Animal | Cub | Guardian | Ascended |
|---|---|---|---|---|
| Sky | Owl | round fluffy owlet | feathered scarf, tiny cape | wide wings with glowing feather tips |
| Storm | Wolf | fluffy pup, floppy ears | upright ears, flame tail | mane of wisps |
| Rain | Heron | long-legged chick | ribbon crest | rippling water-flame train |
| Sun | Tiger | chubby cub, stripes | glowing paws | halo mane |
| Lightning | Stag | fawn with spots | small antlers with sparks | crown antlers |
| Cloud | Fox | puffball kit | two tails | three tails with cloud puffs |
| Mist | Raven | fluffy chick | hooded cloak | star-speckled wings |

Eggs: each egg has a unique pattern and wobbles faster as it gets close to hatching.

### Animation states per partner
idle, happy, eating, training, sleeping, hurt, attack, guard, win, sad, evolve. 8 to 12 frames each is enough at LCD size, or use CSS and Web Animations transforms (squash and stretch, bounce, blink).

### How to build it (recommended approach)
1. **Layered SVG parts + code animation** (stays a single file, no assets to host): body, head, ears, tail, eyes, mouth, accessories as separate groups, animated with CSS `transform` and a small `mood` switch. Fastest path and works offline.
2. **If using drawn art instead:** export transparent PNG or WebP sprite sheets (one per animal, 4 stages x 8 states), keep them small, load via `<img>` or canvas, and add them to the repo's `assets/` folder. GitHub Pages serves these fine.
3. Add a lightweight particle layer: hearts when fed, sparkles on evolve, flame wisps in battle, stars on win.
4. Add a tiny sound set (blips for UI, soft chimes for happy, whoosh for attacks). Keep a mute toggle.

### UI polish to match
- Rounded icon buttons with small icons for Feed, Train, Battle, Shop, Box.
- Speech bubbles from the partner ("Hungry!", "Let's train!").
- Bigger HP and flame bars with soft gradients.
- Victory and defeat screens with the partner's pose.

### Milestones
| # | Milestone | Done when |
|---|---|---|
| M1 | Art style guide + one animal (Fox) fully drawn in 4 stages and 6 moods | Fox looks cute at LCD size on both phones |
| M2 | Remaining 6 animals + eggs | All partners selectable and evolving |
| M3 | Boss chibi avatar with customisation | 4 hats, 6 suits, 3 expressions |
| M4 | Animations + particles + rooms | Idle, eat, train, hurt, win all visible |
| M5 | Battle screens with attack and hurt animations | Both modes show animated sprites |
| M6 | Sound and final polish, test on both phones | No layout bugs on S26 Ultra and iPhone 17 Pro |

### Acceptance checklist
- [ ] Every partner and stage looks distinct and cute at about 150 px tall.
- [ ] Mood changes with belly, energy and battle events.
- [ ] Game still works as a single static site, no server.
- [ ] Save files from v1 still load (keep the `flame-digivice-v1` key or migrate).
- [ ] Two-player link, both battle modes and trading still work.

---

## 3. Put it online with Cursor and GitHub Pages

Two players need one public HTTPS address. GitHub Pages is free and fine for this.

1. Make a new folder, for example `flame-digivice`, and save the HTML file inside it as `index.html`. Put this plan file next to it as `PLAN.md`.
2. Open the folder in **Cursor**.
3. Ask Cursor: *"Initialise a git repo, create a public GitHub repo called flame-digivice, commit these files, push to main, and enable GitHub Pages from the main branch root. Give me the final URL."*
   - Or do it by hand: `git init`, `git add .`, `git commit -m "Flame Digivice"`, create the repo on GitHub, `git remote add origin ...`, `git push -u origin main`, then GitHub repo Settings, Pages, Deploy from branch, main, root.
4. Wait one to two minutes. The site is at `https://<your-username>.github.io/flame-digivice/`.
5. Both phones open that URL and use Share, then Add to Home Screen (iPhone) or the browser menu, Install app (Android).
6. One of you taps Link, Host a room, and reads out the 4-letter code. The other taps Link, Join and types it.

If you edit the game later, ask Cursor to commit and push again. Pages updates automatically. Phones may need a refresh or a reopen of the home-screen app to get the new version.

### Prompt to give Cursor for the art upgrade
> Read `PLAN.md`. Keep the game as a single static site. Replace the partner and boss sprites with the cute chibi 2D style from section 2, starting with milestone M1 (the Fox, 4 stages, 6 moods). Keep all game logic and the `flame-digivice-v1` save format working. Test the room-code link and both battle modes before committing.

---

## 4. Safety and privacy notes
- The game sends only game data (names, stats, moves) between the two phones. There are no accounts and no analytics.
- The public matchmaking broker only sees the room code and connection details, not your game data.
- Do not put anything private in the repo, since it is public.

---

## 5. Jobs, levels and skill trees (v3, built)

### Ladder
- Level cap 100. XP to the next level is `10 + 1.5 x level`, so Lv90 needs about 6,900 xp. At roughly 250 xp a day (5 training sessions plus a few battles) that is about 4 weeks.
- Job advancements at **Lv10, Lv30, Lv60, Lv90**. Choices per step are **3, 2, 1, 1**, so each flame has 21 jobs (3 + 6 + 6 + 6) and 7 flames have 147.
- Looks: Lv1-9 cub, Lv10-59 guardian (scarf), Lv60+ ascended (halo). Every job adds its own accessories on top.
- Old saves: a stage 2 partner becomes Lv10, a stage 3 partner becomes Lv60, and they pick their jobs one tier at a time.

### Skill points and skills
- 1 skill point (SP) per level from Lv2, plus 3 SP at every advancement (about 111 SP in total).
- Every job brings 1 **active** and 1 **passive** skill. Ranks 1-5 cost 1 SP and ranks 6-8 cost 2 SP. The final job's active is the **ultimate** (max rank 5, 70 flame, once per fight).
- Equip up to 3 actives. They replace Flame Burst in the turn menu (Burst stays as the default move) and appear as buttons in the duel.
- **Reset skills is free** (Skills screen) and refunds every SP to redistribute. Resetting the job choices themselves needs a **Job Reset Scroll** (◈400 in the shop).
- **Training points:** trained stats can be reset for free (Train screen). All points go to an *Unassigned points* pool, then you assign them +1 at a time to HP/ATK/DEF/SPD.
- Active effects: damage multiplier, multi-hit, crit, armor pierce, lifesteal, heal, guard, next-hit buff, foe weaken, flame drain, flame gain. Skill ranks add +10% damage or heal per rank.
- Passives (per rank, multiplied by tier 1.0 / 1.1 / 1.25 / 1.5): HP, ATK, DEF, SPD percentages, crit chance, flame regen per turn, damage reduction (capped at 45%).

### Stats (level-based)
`HP = 60 + 3.8*lv + 4*trainedHP`, `ATK = 10 + 0.75*lv + 1.5*trainedATK`, `DEF = 6 + 0.4*lv + 1.2*trainedDEF`, `SPD = 8 + 0.3*lv + 1.2*trainedSPD`, then multiplied by job bonuses and passives. A hungry partner is x0.85 and a matching boss flame gives +10% ATK.

### Battle integration
- **Turn battle:** lockstep with a shared seed. Both phones run the same `resolveTurn()`. Moves are `attack`, `guard`, `order`, `burst`, or `sk:<id>`. Crits use the shared RNG.
- **Duel:** each phone owns its own HP and flame (refills over time). Skills cost flame, share a 2.2 s cooldown, and can send heal, weaken, drain, or damage messages.
- **Level Sync:** a lobby toggle. Both partners are scaled to the lower level for stats, while jobs and skills stay as they are.
- **Anti-cheat:** the phones now exchange the build (level, jobs, skill ranks) instead of finished stats. The other phone validates the job path and skill points, then recomputes the stats itself.
- Tested in a headless browser: the same moves on both sides gave identical results in 150 simulated fights.

### Art
- Tier 1: a hat or accessory by branch (A bandana, B monocle, C helmet). Tier 2: a prop (dagger, wand, shield). Tier 3: scarf, cape or pauldrons.
- Tier 4: a unique final look per lineage (storm cape + bolt, mirror clones, fog puffs, floating mirror shards, cloud shield + spikes, cloud wings + staff). It is coloured by the partner's flame, so all 7 flames get 6 distinct finals.

### Cloud Fox tree (hand-designed)
Branch A = Cloud Scout (fast striker), B = Fog Weaver (control), C = Cotton Guard (tank / healer).

| Tier (Lv) | Job | Path | What it does | Active skill | Passive | Innate bonus |
|---|---|---|---|---|---|---|
| 1 (Lv10) | Cloud Scout | A | Fast and sharp, rides the wind. | **Gust Slash**: 130% damage, +15% crit · cost 25 | **Light Paws**: +0.8% ATK, +0.6% crit per rank | +6% ATK +6% SPD |
| 2 (Lv30) | Gale Raider | A1 | Hits hard and often crits. | **Cyclone Rend**: 190% damage, +25% crit · cost 35 | **Keen Edge**: +0.8% crit, +0.8% ATK per rank | +8% ATK +4% SPD |
| 3 (Lv60) | Thunderhead Striker | A1 | Storm clouds charge every blow. | **Thunderhead Crash**: 240% damage, +30% crit, ignores 30% DEF · cost 45 | **Static Charge**: +0.9% crit, +1% ATK per rank | +8% ATK +4% SPD |
| 4 (Lv90) | Tempest Executioner | A1 | Delivers one final verdict from the eye of the storm. | **Eye-of-the-Storm Verdict**: 300% damage, +50% crit, ignores 50% DEF (ULT, once per fight) · cost 70 | **Stormborn**: +1% crit, +1.2% ATK per rank | +8% ATK +4% SPD |
| 2 (Lv30) | Phantom Dancer | A2 | Many fast strikes, hard to pin down. | **Mirage Flurry**: 3 hits × 55% · cost 35 | **Wisp Step**: +1.2% SPD, +0.5% dmg reduction per rank | +9% SPD +3% ATK |
| 3 (Lv60) | Mirage Duelist | A2 | Afterimages strike alongside the dancer. | **Hall of Afterimages**: 4 hits × 60%, 15% lifesteal · cost 45 | **Lingering Haze**: +1.3% SPD, +0.6% dmg reduction per rank | +9% SPD +3% ATK |
| 4 (Lv90) | Mirage Sovereign | A2 | A thousand reflections strike at once. | **Thousand Reflections**: 5 hits × 70%, 30% lifesteal (ULT, once per fight) · cost 70 | **Crown of Illusions**: +1.4% SPD, +0.7% dmg reduction per rank | +9% SPD +3% ATK |
| 1 (Lv10) | Fog Weaver | B | Spins fog to confuse and drain foes. | **Fog Snare**: 110% damage, foe −25% dmg · cost 25 | **Calm Mind**: +1% SPD, +0.5 flame/turn per rank | +6% SPD +4% HP |
| 2 (Lv30) | Fog Strategist | B1 | Smothers foes and steals their flame. | **Smothering Mist**: 120% damage, foe −40% dmg, drains 15 flame · cost 35 | **Cold Reckoning**: +0.7 flame/turn, +0.6% ATK per rank | +5% ATK +5% SPD |
| 3 (Lv60) | Haze Commander | B1 | Blinding haze turns the fight. | **Blinding Haze**: 160% damage, foe −50% dmg, drains 25 flame · cost 45 | **Command Presence**: +0.8 flame/turn, +0.7% ATK per rank | +5% ATK +5% SPD |
| 4 (Lv90) | Whiteout Overlord | B1 | A total whiteout silences the field. | **Total Whiteout**: 260% damage, foe −70% dmg, drains 50 flame (ULT, once per fight) · cost 70 | **Frozen Silence**: +0.9 flame/turn, +0.8% ATK per rank | +5% ATK +5% SPD |
| 2 (Lv30) | Echo Illusionist | B2 | Decoys and echoes that hit back. | **Decoy Echo**: 130% damage, 30% lifesteal, guards · cost 30 | **Hollow Reply**: +0.7% dmg reduction, +0.8% SPD per rank | +6% SPD +4% DEF +4% HP |
| 3 (Lv60) | Mirror Trickster | B2 | Reflects harm and steals life. | **Reflect Trick**: 170% damage, 40% lifesteal, guards · cost 40 | **Funhouse Guard**: +0.8% dmg reduction, +0.9% SPD per rank | +6% SPD +4% DEF +4% HP |
| 4 (Lv90) | Hall-of-Mirrors Maestro | B2 | Conducts a grand concerto of mirrors. | **Grand Mirror Concerto**: 260% damage, 60% lifesteal, guards (ULT, once per fight) · cost 70 | **Encore**: +0.9% dmg reduction, +1% SPD per rank | +6% SPD +4% DEF +4% HP |
| 1 (Lv10) | Cotton Guard | C | A fluffy wall that protects the family. | **Cotton Wall**: heals 8% HP, guards · cost 25 | **Fluffy Hide**: +1.2% HP, +1% DEF per rank | +8% HP +8% DEF |
| 2 (Lv30) | Nimbus Warden | C1 | Stacks clouds into a thick shield. | **Nimbus Barrier**: guards, next hit +40% · cost 30 | **Stacked Clouds**: +1.3% DEF, +0.7% dmg reduction per rank | +12% DEF +6% HP |
| 3 (Lv60) | Stormwall Sentinel | C1 | An iron wall of thunder. | **Stormwall Stance**: heals 10% HP, guards, next hit +60% · cost 40 | **Thunder Plating**: +1.4% DEF, +0.8% dmg reduction per rank | +12% DEF +6% HP |
| 4 (Lv90) | Skyfortress Paragon | C1 | Calls down a fortress from the sky. | **Skyfortress Descends**: 150% damage, heals 35% HP, guards, next hit +100% (ULT, once per fight) · cost 70 | **Unbreakable Sky**: +1.5% DEF, +0.9% dmg reduction per rank | +12% DEF +6% HP |
| 2 (Lv30) | Rainmaker Medic | C2 | Gentle rain that mends wounds. | **Gentle Rain**: heals 28% HP, +10 flame · cost 35 | **Soft Mending**: +1.5% HP, +0.6 flame/turn per rank | +14% HP +4% DEF |
| 3 (Lv60) | Silver-Lining Healer | C2 | Hope breaks through every storm. | **Silver Lining**: heals 40% HP, next hit +20%, +20 flame · cost 45 | **Hopeful Mist**: +1.6% HP, +0.7 flame/turn per rank | +14% HP +4% DEF |
| 4 (Lv90) | Halcyon Saint | C2 | Calm that heals the whole family. | **Halcyon Blessing**: 100% damage, heals 70% HP, next hit +50%, +40 flame (ULT, once per fight) · cost 70 | **Eternal Calm**: +1.8% HP, +0.8 flame/turn per rank | +14% HP +4% DEF |

### The other six flames (hand-designed)
Each flame has 21 jobs (3 → 6 → 6 → 6 over Lv10/30/60/90). Every job has one active and one passive skill; full descriptions are in `NAMES` in the code. Tier 1 = Lv10, 2 = Lv30, 3 = Lv60, 4 = Lv90 (final, ultimate).


#### Owl

| Tier | Line | Job | Active | Passive |
|---|---|---|---|---|
| 1 | A | Dawn Talon | Talon Dive | Keen Sight |
| 2 | A1 | Skydiver | Zenith Plunge | Wind Shear |
| 3 | A1 | Horizon Striker | Horizon Cut | Altitude |
| 4 | A1 | Zenith Executioner | Zenith Judgment (ULT) | Apex Predator |
| 2 | A2 | Feather Dancer | Pinion Flurry | Light Plumage |
| 3 | A2 | Gale Pinion | Feather Storm | Updraft |
| 4 | A2 | Plume Sovereign | Rain of Feathers (ULT) | Crown of Plumes |
| 1 | B | Star Seer | Starlight Snare | Quiet Mind |
| 2 | B1 | Constellation Weaver | Thread of Stars | Cold Horizon |
| 3 | B1 | Night Navigator | Midnight Chart | Steady Course |
| 4 | B1 | Eclipse Overlord | Total Eclipse (ULT) | Long Night |
| 2 | B2 | Dream Owl | Dream Lure | Soft Hoot |
| 3 | B2 | Moon Trickster | Moonglow Trick | Silver Feathers |
| 4 | B2 | Lunar Maestro | Lunar Concerto (ULT) | Night Chorus |
| 1 | C | Wing Guardian | Wing Wall | Down Coat |
| 2 | C1 | Cloudbreaker Warden | Wind Bulwark | Thick Down |
| 3 | C1 | Aerie Sentinel | Aerie Stance | Talon Plating |
| 4 | C1 | Skyroost Paragon | Skyroost Descends (ULT) | Unfallen Sky |
| 2 | C2 | Dawn Healer | Morning Light | Sunrise Mend |
| 3 | C2 | Aurora Priest | Aurora Veil | Hopeful Dawn |
| 4 | C2 | Daybreak Saint | Daybreak Blessing (ULT) | Endless Morning |

#### Wolf

| Tier | Line | Job | Active | Passive |
|---|---|---|---|---|
| 1 | A | Gale Fang | Fang Rush | Wild Instinct |
| 2 | A1 | Thunder Fang | Thunder Bite | Sharp Fangs |
| 3 | A1 | Tempest Ripper | Tempest Rend | Rising Fury |
| 4 | A1 | Stormbringer Executioner | Howl of Judgment (ULT) | Born of Storms |
| 2 | A2 | Pack Runner | Pack Flurry | Swift Paws |
| 3 | A2 | Whirlwind Hunter | Cyclone Claws | Wind Legs |
| 4 | A2 | Alpha Tempest | Pack of Shadows (ULT) | Alpha Presence |
| 1 | B | Storm Caller | Dark Clouds | Steady Howl |
| 2 | B1 | Squall Strategist | Pressure Front | Cold Front |
| 3 | B1 | Typhoon Commander | Wind Orders | Eye Discipline |
| 4 | B1 | Hurricane Overlord | Hurricane Decree (ULT) | Storm Throne |
| 2 | B2 | Echo Howler | Echo Howl | Rolling Thunder |
| 3 | B2 | Thunder Mirror | Thunder Return | Mirror Rain |
| 4 | B2 | Tempest Maestro | Storm Symphony (ULT) | Crescendo |
| 1 | C | Pack Guard | Fur Wall | Thick Coat |
| 2 | C1 | Ironhide Warden | Ironhide Stance | Windbreak |
| 3 | C1 | Galewall Sentinel | Galewall Stance | Storm Plating |
| 4 | C1 | Fortress Alpha | Fortress Howl (ULT) | Unyielding Pack |
| 2 | C2 | Pack Healer | Mending Howl | Warm Fur |
| 3 | C2 | Rain-Cleanse Priest | Cleansing Rain | Calm After Storm |
| 4 | C2 | Eye-of-Calm Saint | Eye of Calm (ULT) | Quiet Sky |

#### Heron

| Tier | Line | Job | Active | Passive |
|---|---|---|---|---|
| 1 | A | Ripple Dancer | Ripple Strike | Light Steps |
| 2 | A1 | Stream Piercer | Piercing Stream | Sharp Reeds |
| 3 | A1 | Torrent Lancer | Torrent Lance | Rushing Tide |
| 4 | A1 | Tidal Executioner | Tidal Verdict (ULT) | Deep Current |
| 2 | A2 | Reed Blade | Reed Flurry | Soft Steps |
| 3 | A2 | Mist Duelist | Misty Duel | Fading Ripples |
| 4 | A2 | Monsoon Sovereign | Monsoon Barrage (ULT) | Crown of Rain |
| 1 | B | Pond Sage | Still Pond | Patient Mind |
| 2 | B1 | Dew Strategist | Morning Dew | Cool Head |
| 3 | B1 | Brook Commander | Current Command | Flowing Orders |
| 4 | B1 | Flood Overlord | Great Flood (ULT) | Deep Calm |
| 2 | B2 | Reflection Heron | Pond Reflection | Quiet Return |
| 3 | B2 | Lake Illusionist | Lake Mirage | Glass Surface |
| 4 | B2 | Moonlit Maestro | Moonlit Concerto (ULT) | Lunar Tide |
| 1 | C | Shore Guard | Shore Wall | Wet Feathers |
| 2 | C1 | Tideguard Warden | Tidal Barrier | Seawall |
| 3 | C1 | Breakwater Sentinel | Breakwater Stance | Coral Plating |
| 4 | C1 | Harbor Paragon | Harbor Shield (ULT) | Calm Harbor |
| 2 | C2 | Rainfall Medic | Soft Rain | Cool Compress |
| 3 | C2 | Spring Priest | Healing Spring | Clear Water |
| 4 | C2 | Lotus Saint | Lotus Blessing (ULT) | Serene Pond |

#### Tiger

| Tier | Line | Job | Active | Passive |
|---|---|---|---|---|
| 1 | A | Sunclaw | Sun Slash | Hot Blood |
| 2 | A1 | Daybreak Raider | Dawn Rend | Burning Edge |
| 3 | A1 | Solar Striker | Solar Crash | Radiant Charge |
| 4 | A1 | Noon Executioner | High Noon Verdict (ULT) | Midday Fury |
| 2 | A2 | Flare Dancer | Flare Flurry | Warm Paws |
| 3 | A2 | Corona Duelist | Corona Dance | Lingering Glow |
| 4 | A2 | Supernova Sovereign | Supernova Barrage (ULT) | Crown of Rays |
| 1 | B | Ember Sage | Smoldering Gaze | Calm Ember |
| 2 | B1 | Heat-Haze Strategist | Heat Haze | Dry Heat |
| 3 | B1 | Solstice Commander | Solstice Order | Long Day |
| 4 | B1 | Dawnfire Overlord | Burning Sky (ULT) | Scorched Peace |
| 2 | B2 | Mirage Cat | Desert Mirage | Soft Heat |
| 3 | B2 | Gilded Trickster | Gilded Reflection | Golden Coat |
| 4 | B2 | Sunlit Maestro | Sunlit Concerto (ULT) | Radiant Encore |
| 1 | C | Sunshield | Sun Wall | Thick Fur |
| 2 | C1 | Radiant Warden | Radiant Barrier | Warm Plating |
| 3 | C1 | Blaze Sentinel | Blazing Stance | Ember Plating |
| 4 | C1 | Solar Paragon | Solar Fortress (ULT) | Unsetting Sun |
| 2 | C2 | Warm Healer | Warm Light | Cozy Warmth |
| 3 | C2 | Dawnbloom Priest | Dawnbloom | Bright Mend |
| 4 | C2 | Radiance Saint | Radiant Blessing (ULT) | Endless Summer |

#### Stag

| Tier | Line | Job | Active | Passive |
|---|---|---|---|---|
| 1 | A | Spark Runner | Spark Dash | Nimble Hooves |
| 2 | A1 | Bolt Charger | Antler Bolt | Static Edge |
| 3 | A1 | Thunderstag Striker | Thunder Gore | Charged Antlers |
| 4 | A1 | Stormcrown Executioner | Crown Bolt Verdict (ULT) | Born of Lightning |
| 2 | A2 | Flash Dancer | Flash Flurry | Quick Hooves |
| 3 | A2 | Arc Duelist | Chain Arc | Spark Trail |
| 4 | A2 | Skyfork Sovereign | Forked Sky Barrage (ULT) | Crown of Sparks |
| 1 | B | Forest Shaman | Static Moss | Calm Grove |
| 2 | B1 | Static Strategist | Static Field | Dry Air |
| 3 | B1 | Ionic Commander | Ion Command | Charged Orders |
| 4 | B1 | Overcharge Overlord | Total Overcharge (ULT) | Live Wire |
| 2 | B2 | Echo Stag | Thunder Echo | Distant Rumble |
| 3 | B2 | Mirror Lake Trickster | Reflected Bolt | Wet Fur |
| 4 | B2 | Grand Thunder Maestro | Thunder Concerto (ULT) | Forest Chorus |
| 1 | C | Grove Guard | Antler Wall | Bark Hide |
| 2 | C1 | Oakheart Warden | Oak Barrier | Root Grip |
| 3 | C1 | Grounding Sentinel | Grounding Stance | Lightning Rod |
| 4 | C1 | Elderwood Paragon | Elderwood Aegis (ULT) | Ancient Roots |
| 2 | C2 | Moss Medic | Healing Moss | Soft Moss |
| 3 | C2 | Spring Grove Priest | Spring Growth | Green Mend |
| 4 | C2 | Forest Saint | Forest Blessing (ULT) | Eternal Grove |

#### Raven

| Tier | Line | Job | Active | Passive |
|---|---|---|---|---|
| 1 | A | Shadow Wing | Shadow Swoop | Silent Wings |
| 2 | A1 | Night Raider | Nightfall Strike | Dark Edge |
| 3 | A1 | Umbral Striker | Umbral Rend | Shadow Charge |
| 4 | A1 | Midnight Executioner | Midnight Verdict (ULT) | Born of Night |
| 2 | A2 | Smoke Dancer | Smoke Flurry | Wisp Wings |
| 3 | A2 | Phantom Duelist | Phantom Twins | Lingering Smoke |
| 4 | A2 | Veil Sovereign | Thousand Shadows (ULT) | Crown of Smoke |
| 1 | B | Veil Weaver | Veil Snare | Cold Mind |
| 2 | B1 | Smoke Strategist | Choking Smoke | Cold Calculation |
| 3 | B1 | Shroud Commander | Shroud Order | Iron Calm |
| 4 | B1 | Void Overlord | Total Darkness (ULT) | Empty Silence |
| 2 | B2 | Echo Raven | Echo Caw | Dark Reply |
| 3 | B2 | Smoke-Mirror Trickster | Smoke Mirror | Smoky Guard |
| 4 | B2 | Midnight Maestro | Nocturne (ULT) | Last Curtain |
| 1 | C | Cloak Guard | Cloak Wall | Thick Feathers |
| 2 | C1 | Twilight Warden | Dusk Barrier | Layered Dusk |
| 3 | C1 | Nightwall Sentinel | Nightwall Stance | Shadow Plating |
| 4 | C1 | Starless Paragon | Starless Fortress (ULT) | Unbroken Night |
| 2 | C2 | Moonlight Medic | Moonlight Mend | Soft Moonlight |
| 3 | C2 | Lantern Priest | Healing Lantern | Warm Glow |
| 4 | C2 | Dawnwatch Saint | Dawnwatch Blessing (ULT) | Quiet Vigil |

### Testing tools
Guide screen: **Testing tool: +1000 XP** to jump through levels. Remove it before long-term play if you like.

### Next steps
1. Play-test balance of the six new trees (tuned by simulation only) and tweak effect numbers in `NAMES`/`TPL`.
2. Balance after real play: ultimate strength, the sync option, XP pace.
3. Skill animations and sound effects per branch.
4. Optional: job-specific sprites for tier 3 and above.

### Prompt for Cursor to design another flame
> Read `PLAN.md` section 5. In `game.js`, add a hand-designed name table like `CLOUDN` for the flame <NAME>, using that flame's theme (Sky, Storm, Rain, Sun, Lightning, Mist). Keep the 3 → 2 → 1 → 1 structure, the A/B/C lineages and the existing skill templates in `TPL`. Wire it into `buildTrees()` in place of the generic names for that flame, and keep saves, linking and battles working.


### Box screen fix
Partner sprites in the Box are now clipped to a 64px slot so large evolved partners no longer overlap the list rows.

---

## 6. Storybook art overhaul (v4, built)
- **UI:** the dark gold shell is replaced with a candy-pink handheld, cream polka-dot screen, jelly A/B/C buttons, rounded Fredoka font (loaded from Google Fonts, falls back to the phone's rounded system font offline), sticker-style pill buttons and glossy pastel bars.
- **Animals and boss:** the flat SVG layers now get radial-gradient shading, a warm plum outline instead of black, glossy two-tone eyes with flame-coloured irises and three highlights, blush with tiny cheek lines, a hand-drawn wobble, soft paper grain and a white sticker outline. All of this is done by one shared SVG filter (`#ink` in `index.html`) plus per-sprite gradients in `partnerSVG` / `bossSVG`, so every job accessory picks it up automatically.
- **Scenes:** the home room is an illustrated scene (smiling sun, drifting clouds, hills, flowers; sunset evening; moon, stars and fireflies at night), chosen by the phone clock (`roomBG`).
- **Boss styles:** 5 pastel suit/hat colours added (pink, sky, lilac, mint, butter).
- **Tuning knobs:** grain strength and wobble are in the `#ink` filter (`feColorMatrix` alpha row and `feDisplacementMap scale`). Remove the filter attribute from a sprite to see the flat version.
