Aeneid Brief — Generation Spec v2
Status: Working draft. Settles most architectural questions; a handful of editorial decisions remain open (see §10). This is the spec the agent pipeline will be built against; it is not an editorial style guide for a human writer, because there is no human writer.

Change from v1: This is now a spec for an auto-generated product with no pre-publication human review. Every decision below assumes that constraint.


1. Product definition
The Aeneid Brief is a weekly ~25-minute auto-generated audio brief covering the subscriber's standing analytical beats in space security, international relations, and adjacent national-security topics. It replaces the prior written Aeneid Brief entirely. Each episode is produced end-to-end by an agentic pipeline on a fixed schedule, with no human editorial pass between generation and delivery.The narrator is Virgil, the AI persona that produces the brief. The show is explicitly AI-hosted; the first-person voice is the agent's, not the subscriber's. 

Audience: one (the subscriber). The feed may expand later; v1 is private.

Delivery: private RSS feed consumed in Pocket Casts (primary), email with full transcript + audit artifacts (secondary), Drive archive (tertiary).


2. Pipeline architecture
Seven stages. Each is a discrete script or Claude call; each produces artifacts the next stage reads. All artifacts are committed to git at the end of each run, which is also the episode archive.

[1] Ingest        → pulls from sources, builds raw corpus

[2] Research pass → Claude synthesizes findings + updates per-beat state

[3] Script gen    → Claude writes the full episode script

[4] Sanity check  → Claude audits the script; flags or regenerates

[5] TTS           → ElevenLabs reads the script → MP3

[6] Package       → builds RSS entry, email, Drive archive

[7] Deliver       → pushes RSS, sends email, uploads to Drive

Each stage is independently runnable for debugging. Stages 2, 3, and 4 are Claude API calls; 1, 5, 6, 7 are plain Python.


3. Repository layout
The git repo doubles as the episode archive, state store, and build system. Layout:

aeneid-brief/

├── spec/

│   └── generation-spec-v2.md       ← this file

├── config/

│   ├── beats.yaml                  ← beat definitions (§4)

│   ├── sources.yaml                ← curated source list (§5)

│   └── pipeline.yaml               ← runtime config (schedule, budgets, TTS voice)

├── state/                          ← persistent agent memory (§6)

│   ├── beats/

│   │   ├── iran.md

│   │   ├── space-warfare.md

│   │   └── <one per beat>.md

│   ├── watch-list.md               ← open threads from prior episodes

│   └── last-episode-summary.md     ← one-paragraph summary, kept fresh

├── prompts/

│   ├── 02-research-pass.md

│   ├── 03-script-generation.md

│   ├── 04-sanity-check.md

│   └── 04b-regeneration.md

├── episodes/

│   └── YYYY-MM-DD-epNNN/

│       ├── raw-corpus.md           ← ingest output

│       ├── research-notes.md       ← stage 2 output

│       ├── script.md               ← stage 3 output

│       ├── flags.md                ← stage 4 output

│       ├── sources.md              ← audit trail

│       ├── audio.mp3

│       └── episode.json            ← RSS metadata

├── site/                           ← GitHub Pages output

│   ├── index.html

│   ├── feed.xml                    ← podcast RSS

│   └── episodes/                   ← per-episode pages

└── scripts/

    ├── 01_ingest.py

    ├── 02_research.py              ← calls Claude

    ├── 03_script.py                ← calls Claude

    ├── 04_sanity.py                ← calls Claude

    ├── 05_tts.py

    ├── 06_package.py

    └── 07_deliver.py


4. Beats
The brief is organized in two layers. Sections are broad thematic groupings the listener hears as spoken headers inside the episode. Beats are the narrower, trackable topic areas the pipeline actually researches, scores, and maintains state for. Every beat belongs to exactly one section.
Why two layers. A beat has to be specific enough for the research pass to produce meaningful results and for the per-beat state file (§6) to stay coherent across weeks. "Geopolitics" is not a beat — it's a section. "Ukraine–Russia war" is a beat. The section/beat split lets the listener experience familiar thematic groupings while the agent operates on entities it can actually track.
Airtime discipline. The pipeline tracks all beats every week, but each episode surfaces only ~8 in dispatches (see §7). Beats without meaningful movement that week appear as a single line in the Docket or go dark entirely. This prevents manufactured content and honors the "no forced dispatches" rule.
4.1 Section and beat inventory
Section: Geopolitics
Section: Geopolitics
ukraine-russia — Ukraine–Russia war
prc — People's Republic of China (internal politics, foreign policy, military)
iran — Iran and the US–Israel–Iran conflict
us-foreign-policy — US foreign policy and trade
us-domestic-ns — US domestic politics, national-security relevant
wmd-cyber — Weapons of mass destruction and cyber weapons
asymmetric-warfare — Asymmetric, hybrid, proxy, and coercive warfare
geo-emergent — Emergent geopolitics (wildcard)

Section: Space & Science
space-commerce — Space commerce and major-player movements
national-space — National space programs (Artemis, PRC lunar, other state efforts)
space-warfare — Space warfare, SSA, ISAM, AI in space
science-dev — Major scientific developments (under-specified at v1; revisit 30 days)
Section: AI & Drones
drones-commercial — Commercial drone industry (companies, deals, capabilities)
drones-military — Military drones, autonomy, and counter-drone
ai-policy — AI policy, frontier-lab developments, US-government AI relationships
Section: Music
music — Artist tracking across followed acts
Section: PC Gaming
pc-gaming — PC gaming industry, strategy/immersive-sim genre developments, hardware
Total: 17 beats across 5 sections. Expect any given episode to surface 6–9 beats in dispatches, with the rest appearing briefly in the Docket or skipped. Over a 4-week rolling window, all 15 should appear somewhere meaningful at least once; beats that stay dormant for 6+ weeks are flagged for review.
4.2 Beat schema
Each beat in config/beats.yaml has the following fields. Items marked (optional) may be omitted; everything else is required.
yaml
- id: <short-slug>
  name: <human-readable name>
  section: <section name>
  kind: analytical | hobby    # governs whether falsification is required
  entities:
    - <tracked named entity or program>
  baseline_questions:
    - <what the brief wants to know even if nothing moved this week>
  search_terms:
    - <distinctive keywords the ingest and research stages should query>
  falsification:             # required for analytical, omitted for hobby
    - <what observation would reduce this beat's priority>
The kind field is new at v2. Analytical beats require falsification criteria — this is the rigor-mode discipline applied at the pipeline level. Hobby beats do not; you track music and gaming because you enjoy them, not because you're testing a hypothesis.
4.3 Full beat definitions

Section: Geopolitics
ukraine-russia — Ukraine–Russia war
kind: analytical
entities: Zelensky government, Russian military leadership, frontline geography (Donbas, Zaporizhzhia, Kharkiv, Black Sea), Western aid flows, North Korean involvement, sanctions regime
baseline questions:
What is the current tactical posture on the main axes?
What is the state of Western aid commitment and delivery?
Are there credible negotiation signals from either side?
search terms: Ukraine Russia war, Donbas offensive, Ukrainian drone strikes, Russian mobilization, Western military aid Ukraine, Black Sea Fleet, ATACMS, North Korea Russia
falsification:
A formal ceasefire or frozen-conflict status would reduce beat priority to quarterly check-ins.
Collapse of Western aid or Russian state capacity would change this from a war beat to a rebuilding/succession beat.
prc — People's Republic of China
kind: analytical
entities: Xi Jinping, Politburo Standing Committee, PLA leadership, Taiwan dynamics, Belt and Road developments, PRC–Russia relationship, Party Congress signaling
baseline questions:
What is the state of PRC internal factional dynamics?
What's the tempo of PLA exercises around Taiwan and the First Island Chain?
How is the PRC–Russia relationship evolving under sanctions pressure?
search terms: Xi Jinping, PLA Taiwan Strait, PRC economy, Politburo, Belt and Road, China Russia cooperation, Taiwan election, Chinese military modernization
falsification:
Substantial economic liberalization or transparency would reduce beat priority.
Stable, predictable PLA posture toward Taiwan over 6+ months would reduce priority.
iran — Iran and the US–Israel–Iran conflict
kind: analytical
entities: IRGC, Khamenei succession, Qalibaf, ethnic-minority fragmentation (Balochi, Kurdish), Iranian missile and drone inventory, Iran–Russia drone supply, Iran nuclear program, Hezbollah and proxy networks
baseline questions:
What is the current state of IRGC internal power dynamics?
What is the trajectory of Iranian missile/drone inventory after sustained strikes?
What ethnic-minority fragmentation risks are active?
Is the succession picture clarifying or fragmenting?
search terms: IRGC, Khamenei succession, Iran missile strike, Iranian nuclear program, Hezbollah, Iran Israel strikes, Balochi insurgency, Iran Russia drones
falsification:
Coherent centralized succession would reduce beat priority.
Stable missile production rates and negotiated ceasefire would reduce priority.
us-foreign-policy — US foreign policy and trade
kind: analytical
entities: Secretary of State and key envoys, trade deals in negotiation, tariff regimes, major alliance frameworks (NATO, AUKUS, Quad), sanctions enforcement, foreign aid posture
baseline questions:
What alliance commitments have shifted this week?
What's happening in major trade negotiations?
How is the tariff regime affecting strategic industries?
search terms: US foreign policy, US trade deal, NATO, AUKUS, US tariffs, sanctions enforcement, State Department, bilateral negotiations
falsification:
Stable alliance posture over 8+ weeks would reduce priority.
Resolution of major trade disputes would collapse the trade sub-thread.
us-domestic-ns — US domestic politics, national-security relevant
kind: analytical
entities: Defense budget / NDAA, executive orders on national security, congressional committees of relevance (Armed Services, Intelligence, Foreign Relations), midterm election dynamics affecting national-security posture, DoJ national-security cases
baseline questions:
What's the state of the defense budget negotiation?
What executive actions touch national-security posture?
Are there political dynamics that could reshape foreign policy commitments?
search terms: defense authorization act, executive order national security, Senate Armed Services, House Intelligence, midterm national security, DoJ national security
falsification:
Bipartisan stability on defense posture would reduce priority to monthly check-ins.
Resolution of major political uncertainty would reduce priority.
scope discipline: this beat covers domestic politics only when it affects national-security posture. Domestic policy debates on unrelated topics (healthcare, immigration except as NS-relevant, etc.) do not belong here.
geo-emergent — Emergent geopolitics (wildcard)
kind: analytical
entities: intentionally open — assassinations, coups, exile movements, novel wars, law-of-the-sea incidents, maritime disputes, piracy, freedom-of-navigation events, cross-cutting surprise events
baseline questions:
What's happening in the world this week that doesn't fit the other beats but belongs in the brief?
Are there signals of emerging crises that haven't yet crystallized into standing beats?
search terms: coup, assassination, exile, law of the sea, South China Sea incident, Arctic dispute, freedom of navigation, maritime conflict, emerging conflict
falsification:
If this beat produces no material for 4+ weeks running, the world may be quieter than usual (unlikely) or the search is mis-tuned (likely). Revisit search terms.
notes: this is the designated "something caught my eye" beat. Intentionally loose. When something surfaces here repeatedly across weeks, it may graduate to a standing beat.
wmd-cyber — Weapons of mass destruction and cyber weapons
kind: analytical
entities:
Nuclear: nuclear weapons states (US, Russia, PRC, UK, France, India, Pakistan, Israel, DPRK), aspirants (Iran), NPT compliance regime, IAEA safeguards, modernization programs, New START and successors, tactical-nuclear doctrine shifts
Chemical/biological: OPCW, BWC compliance, state CW use allegations (Syria legacy, Russia Novichok incidents), biosecurity concerns, pandemic preparedness overlap
Radiological: "dirty bomb" threat assessments, orphan-source incidents, radiological material trafficking
Offensive cyber: state-level cyber operations (Russian GRU/FSB, PRC MSS/PLA, DPRK Lazarus, Iranian IRGC cyber, US Cyber Command), major attribution events, supply-chain attacks (SolarWinds-class), zero-day markets, ransomware with state nexus
Cyber norms and policy: UN GGE / OEWG developments, Budapest Convention movement, US DoD Cyber Strategy, CISA advisories of strategic importance
baseline questions:
What's the state of nuclear modernization across the major powers this quarter?
Are there credible indicators on Iran's nuclear program trajectory?
What major state-level cyber operations have surfaced or been attributed this week?
What arms-control regime developments (NPT, BWC, CWC, cyber norms) moved?
Are there CBRN proliferation or use indicators worth flagging?
search terms: nuclear modernization, New START, Iran nuclear, IAEA safeguards, DPRK missile test, nuclear doctrine, OPCW investigation, Novichok, biological weapons convention, state cyber attack, cyber attribution, ransomware attribution, supply chain attack, zero-day exploitation, PLA cyber, GRU hack, Lazarus group, CISA advisory, cyber norms UN
falsification:
Stable, verified arms-control regime compliance across major powers would reduce WMD sub-thread priority.
Sustained absence of major cyber attribution events (unlikely given current baseline) would reduce cyber sub-thread priority.
Resolution of Iran nuclear question one way or the other would change the beat's center of gravity substantially.
notes: this beat spans two historically separate domains (WMD and offensive cyber) that the subscriber has chosen to track together under the "catastrophic and disruptive weapons" frame. Source tiers and analyst networks are distinct, so the research pass should query each sub-domain's sources independently rather than attempting unified queries. Expect quieter weeks where only one of the two sub-domains produces dispatch-worthy material.
asymmetric-warfare — Asymmetric, hybrid, proxy, and coercive warfare
kind: analytical
entities:
Irregular and insurgency: Taliban, Houthi (Ansar Allah), ISIS and successor groups (ISIS-K, West Africa province), AQAP, Al-Shabaab, various African insurgencies, emergent non-state actors
Proxy and expeditionary: IRGC-Quds Force and its proxies (Hezbollah, Iraqi militias, Houthis), Russian Wagner / Africa Corps, Turkish SADAT, private military contractor activity globally
Hybrid and grey-zone: below-threshold attacks, deniable sabotage (undersea cables, European arson campaigns, GPS jamming incidents), migration as weapon, election-interference operations
Terrorism with state nexus: state-sponsored or state-tolerated terror, sanctuary arrangements
Economic coercion as statecraft: Russian energy leverage, DPRK sanctions-evasion networks, Venezuelan oil-for-regime-survival, Gulf state economic instruments (Saudi/UAE/Qatar), Turkish refugee leverage, BRI debt leverage (when specifically coercive, not general PRC foreign policy), rare-earth weaponization
baseline questions:
What's the state of active insurgencies and non-state conflicts?
What proxy and expeditionary activity moved this week (Wagner/Africa Corps, IRGC proxies, PMCs)?
What grey-zone incidents surfaced (cable cuts, sabotage, jamming, migration pressure)?
What economic coercion campaigns are active outside the PRC-specific case?
How are state sponsors adjusting proxy postures?
search terms: Wagner Africa, Africa Corps Russia, Houthi Red Sea, IRGC Quds Force, Hezbollah posture, ISIS-K, Al-Shabaab, undersea cable sabotage, hybrid warfare, grey zone, election interference Russia, DPRK sanctions evasion, Venezuelan oil, Turkish refugee leverage, rare earth weaponization, private military contractor, migration weaponization, arson campaign Europe
falsification:
Meaningful resolution of multiple active insurgencies would reduce the irregular sub-thread.
Documented Russian withdrawal from Africa (currently unlikely) would reduce the expeditionary sub-thread materially.
Stable sanctions regimes with verified compliance would reduce the economic-coercion sub-thread.
scope discipline and beat boundaries:
vs. geo-emergent: this beat covers ongoing campaigns and actor capabilities (Wagner's Africa footprint, Houthi Red Sea operations, Hezbollah's current posture). geo-emergent covers discrete events that don't fit elsewhere (a novel assassination, a new coup attempt). A single assassination → geo-emergent. A sustained sabotage campaign → asymmetric-warfare.
vs. prc: economic coercion specifically tied to PRC foreign policy (standard Belt and Road, standard trade statecraft) stays in prc. Novel or extreme PRC economic coercion (rare-earth export bans used as explicit leverage, for example) may cross into this beat when the coercive intent is the story.
vs. iran: IRGC-Quds Force proxy operations are shared between iran and asymmetric-warfare. The research pass tags items for both; the script-generation stage picks the primary beat based on whether the story is about Iran (primary: iran) or about proxy capability and regional dynamics (primary: asymmetric-warfare).
notes: this beat is genuinely broad. Expect it to surface in dispatches roughly every other week, with the specific sub-thread rotating. If the beat produces too many cross-cutting tags in early weeks, revisit at the 30-day checkpoint for possible splitting.

Section: Space & Science
space-commerce — Space commerce and major-player movements
kind: analytical
entities: SpaceX (Starship, Starlink), Rocket Lab, Blue Origin, Relativity, Stoke, Firefly, ULA, Arianespace, commercial constellation operators (OneWeb, Amazon Kuiper, Chinese counterparts), launch-cadence metrics, investment and M&A activity
baseline questions:
What's the rolling launch tempo by operator?
What major commercial contracts or investments moved this week?
What new constellation announcements or deployments are happening?
search terms: SpaceX Starship, Starlink launch, Rocket Lab, Blue Origin, commercial space deal, satellite constellation, launch cadence, space SPAC, space M&A
falsification:
Commercial consolidation to a small number of players would simplify the beat and reduce scope.
Sustained launch-cadence stasis across operators would reduce priority.
national-space — National space programs
kind: analytical
entities: Artemis program (II, III, IV milestones), NASA leadership, PRC lunar program (Chang'e, Tiangong, CNSA lunar ambitions), ISRO, ESA, JAXA, Russian Roscosmos, emerging-nation space programs
baseline questions:
Where is Artemis in its roadmap this week?
What's the latest from the PRC lunar program?
What other national space programs are moving?
search terms: Artemis II, Artemis III, NASA Moon, Chang'e mission, Tiangong, CNSA lunar, ISRO mission, ESA mission, Roscosmos, national space program
falsification:
Stable, on-schedule Artemis progress would reduce beat to major-milestone reporting.
PRC lunar-program transparency or stasis would reduce priority.
space-warfare — Space warfare, SSA, ISAM, AI in space
kind: analytical
entities: USSPACECOM, US Space Force, SDA (Space Development Agency), counter-space capabilities (kinetic, cyber, jamming, dazzling), SSA providers (LeoLabs, ExoAnalytic, Slingshot), ISAM demonstrations, Russian/PRC counter-space tests, RPO (rendezvous and proximity operations), AI/autonomy applications in orbit
baseline questions:
What counter-space incidents, tests, or provocations occurred?
What's the state of SSA coverage and recent RPO activity?
What ISAM demonstrations or contracts moved this week?
Where is AI/autonomy being applied in orbit?
search terms: Space Force, SPACECOM, counter-space, anti-satellite, ASAT, rendezvous proximity operations, RPO, ISAM, satellite servicing, space traffic management, STM, space jamming
falsification:
Binding norms-of-behavior agreements with meaningful compliance would reduce priority.
Sustained absence of counter-space incidents (unlikely) would reduce priority.
science-dev — Major scientific developments
kind: analytical
entities: flagship physics/biology/astronomy results, major grant or funding movements, Nobel-adjacent breakthroughs, fusion-energy milestones, quantum-computing milestones, climate-science breakthroughs
baseline questions:
What major scientific result broke this week and is it durable?
What does the current state of fusion, quantum, and major physics programs look like?
search terms: major scientific discovery, fusion energy milestone, quantum computing breakthrough, Nobel, peer-reviewed breakthrough, Nature Science paper
falsification:
Beat may be persistently under-fed; revisit at 30-day checkpoint. If low-yield, consider collapsing into space-warfare or retiring.
status: under-specified at v1. Expected to either mature or retire within 60 days.

Section: AI & Drones
drones-commercial — Commercial drone industry
kind: analytical
entities: DJI, Skydio, Anduril (commercial side), Zipline, Wing, agricultural-drone operators, delivery-drone programs, FAA regulation, BVLOS (beyond visual line of sight) rulemaking
baseline questions:
What major commercial drone deals or capabilities emerged this week?
What regulatory developments affect the commercial market?
How are Chinese-manufactured drone restrictions playing out?
search terms: DJI, Skydio, Zipline drone, Chinese drone export, commercial drone, BVLOS, drone delivery, FAA drone, agricultural drone, Anduril commercial
falsification:
Regulatory stasis over 8+ weeks would reduce priority.
drones-military — Military drones, autonomy, and counter-drone
kind: analytical
entities: Anduril, Shield AI, Palantir, General Atomics, Kratos, Ukrainian/Russian battlefield drone developments, Israeli drone developments, Turkish drone developments, loitering munitions, counter-drone systems, US DoD Defense Autonomous Warfare Group, air defenses used against drones, foreign military drone exports
baseline questions:
What major military drone contracts, fielding, or combat use occurred?
What's the state of autonomy capabilities in fielded systems?
What counter-drone developments moved?
How is the Defense Autonomous Warfare Group (formerly Replicator) progressing?
search terms: Anduril, Shield AI, military drone, loitering munition, counter-drone, Replicator program, DoD autonomy, Ukrainian drone innovation, Russian drone strike
falsification:
Resolution of major drone conflicts (Ukraine, Middle East) would reduce combat-use sub-thread.
Stable DoD procurement posture would reduce priority.
ai-policy — AI policy, frontier labs, US Government AI relationships
kind: analytical
entities: Anthropic, OpenAI, Google DeepMind, Meta AI, xAI, US executive orders on AI, AI Safety Institute, EU AI Act implementation, export controls on chips and models, DoD AI adoption, major safety-relevant model releases
baseline questions:
What frontier-lab developments this week have national-security implications?
What AI policy, regulation, or export-control movements occurred?
How are frontier labs engaging with US Government?
search terms: Anthropic, OpenAI frontier, AI export controls, AI executive order, AI Safety Institute, DoD AI, frontier model, chip export ban, AI policy
falsification:
Regulatory stabilization with clear rules of the road would reduce priority.
Frontier-capability plateau would reshape the beat toward policy/commerce rather than capability.

Section: Music
music — Artist tracking
kind: hobby (no falsification required)
entities: Gunship, Carpenter Brut, Portishead, Grimes, Sébastien Tellier, Matt Berry, Lady Gaga
baseline questions:
Have any of the tracked artists released, announced, or performed this week?
Are there relevant industry developments (label changes, collaborations, tour announcements)?
search terms: Gunship new, Carpenter Brut album, Portishead release, Grimes new, Sébastien Tellier, Matt Berry music, Lady Gaga new release
notes: keep search narrow — artist-name + release/tour/new. Broader music-industry coverage is out of scope.

Section: PC Gaming
pc-gaming — PC gaming industry
kind: hobby (no falsification required)
entities: Paradox Interactive, Hooded Horse, strategy-game developers (Stardock, Eugen, Amplitude), immersive-sim developers (Arkane alumni studios, etc.), Steam platform developments, Facepunch, GPU/CPU hardware (Nvidia, AMD), notable upcoming releases
baseline questions:
What strategy-game or immersive-sim releases, updates, or announcements happened?
What Steam platform developments are notable?
What hardware launches or benchmarks matter?
search terms: Paradox Interactive, Hooded Horse publisher, strategy game release, immersive sim, Steam platform update, Steam Deck, Nvidia GPU launch, AMD Ryzen, PC gaming hardware
notes: keep scope tight. Console-only or mobile news skipped. Focus on strategy, immersive sims, and hardware relevant to enthusiast PCs.

4.4 Cross-cutting and override rules
Cross-beat dispatches. Some stories will plausibly fit more than one beat (e.g., PRC lunar rocket launch fits national-space and prc). The research pass tags items with all applicable beats; the script-generation stage picks a primary beat and notes the cross-cutting dimension. When a story spans 2+ beats, it's a candidate for deep-dive promotion (§7.2).
Dormancy flagging. If any beat goes 6 consecutive weeks without generating dispatch-worthy content, the 30-/90-day checkpoint (§11) should surface it for review: either the search terms are mis-tuned, the beat has gone cold, or it should retire.
Beat graduation. Items that recur under geo-emergent for 4+ weeks become candidates for promotion to their own beat.



⚑ Open decision: finalize the beat list and fill in entities/baseline/falsification for each. This is the single most important input to pipeline quality. Spend real time on it.


5. Research pass — site-scoped search primary, RSS opportunistic
5.1 Architecture
The research pass (stage 2) does not maintain RSS subscriptions as its primary mechanism. Instead, it runs site-scoped web searches against a curated list of trusted domains, beat by beat, with each search call looking for material published in the last 7 days. RSS is consulted when (a) the source publishes a reliable feed, (b) the feed offers something site-search does not (e.g., older material, full-text bodies, category filters), and (c) the maintenance cost is trivial. Open web search is a fallback for the geo-emergent beat and for cross-cutting stories.
Why primary web-search, not RSS. RSS subscriptions have persistent maintenance cost — feeds break, redirect, get paywalled, or silently change format. Site-scoped search is resilient to all of that and returns only items relevant to beat-specific queries rather than everything a source publishes. It also mirrors how the subscriber actually reads these sources: by querying for topics, not by reading chronologically.
Tradeoff acknowledged. Site-scoped search optimizes for depth in known domains at some cost to breadth across unknown ones. The geo-emergent beat (§4) partially compensates by using unscoped web search. Sources that surface repeatedly in geo-emergent results become candidates for promotion to trusted or secondary tiers.
Cost discipline. The research pass issues many search calls per episode — roughly (15 beats × 3–5 queries each) + watch-list queries + geo-emergent queries. At current provider rates (~$0.01–0.03 per query) this is $2–5 per episode in search costs, before any Claude API tokens. Configured in config/pipeline.yaml as research_pass.search_budget_usd.
5.2 Source tiers
Sources are organized into three tiers by how the pipeline uses them.
Tier 1 — Trusted domains (site-scoped search, always queried per relevant beat). These are the sources the subscriber trusts to have house-standard editorial quality, subject expertise, or primary reporting. Every beat query sweeps the applicable Tier-1 domains first.
Tier 2 — Secondary domains (site-scoped search, queried when Tier 1 coverage is thin). Broader-audience sources with good-enough signal to be worth checking when Tier 1 underdelivers. Included in every research pass but weighted lower in synthesis.
Tier 3 — Context names (not site-scoped; names Claude weights when they appear in open search). Individual analysts, commentators, and smaller publications whose work the subscriber respects. The research pass is instructed to treat their output as higher-signal when it surfaces via open search, even without a dedicated domain query. This is where personal editorial taste lives.
5.3 Source list by section and beat

Section: Geopolitics
Ukraine–Russia war (ukraine-russia)
Tier 1 trusted domains:
understandingwar.org — ISW's daily Ukraine assessments, primary reference
warontherocks.com — analytical long-form, strong on Russian mil
cna.org — Russia studies program outputs
rusi.org — UK perspective, strong on Western aid coordination
csis.org — Ukraine Land Warfare Lab, CSIS analyses
atlanticcouncil.org — Eurasia Center outputs
kyivindependent.com — Ukrainian primary reporting, English
meduza.io — Russian independent press in exile
http://russianmediamonitor.com/ - Reporting on Russian propaganda for domestic consumption
Tier 2 secondary domains:
reuters.com, apnews.com, ft.com, economist.com, bbc.com
Tier 3 context names (weighted when surfaced in open search):
Michael Kofman (his Substack; CNA Russia program)
Dara Massicot (RAND)
Rob Lee (FPRI, Twitter corpus — query his published articles)
Tatarigami (OSINT analyst; query "Tatarigami Ukraine")
Franz-Stefan Gady (IISS)

People's Republic of China (prc)
Tier 1 trusted domains:
jamestown.org — China Brief, high-quality PRC analysis
csis.org — China Power Project, ChinaPower data
rand.org — China studies
chinatalk.media — Jordan Schneider's interview-heavy coverage
sinocism.com — Bill Bishop's paywalled newsletter; query open previews
merics.org — Mercator Institute for China Studies (European POV)
chinamediaproject.org — propaganda analysis, media environment
rusi.org — China-Indo-Pacific coverage
Tier 2 secondary domains:
scmp.com (with healthy skepticism — HK-based, ownership-constrained)
nikkei.com — Nikkei Asia, strong Japan-China-Taiwan coverage
reuters.com, ft.com
Tier 3 context names:
Bill Bishop (Sinocism)
Dan Wang (annual letters and essays)
Nathan Ruser (ASPI, satellite-imagery analysis)
Ryan Hass (Brookings)
Neil Thomas (Asia Society Policy Institute)
Chris Buckley (NYT Beijing)

Iran and the US–Israel–Iran conflict (iran)
Tier 1 trusted domains:
understandingwar.org — ISW Iran updates
washingtoninstitute.org — Washington Institute for Near East Policy
fdd.org — Foundation for Defense of Democracies, Iran program
crisisgroup.org — International Crisis Group Iran coverage
mei.edu — Middle East Institute
iranintl.com — Iran International, diaspora-based reporting
timesofisrael.com — Israeli primary reporting
Tier 2 secondary domains:
reuters.com, apnews.com, ft.com, haaretz.com, aljazeera.com (with POV awareness)
Tier 3 context names:
Suzanne Maloney (Brookings)
Karim Sadjadpour (Carnegie)
Ali Vaez (Crisis Group)
Vali Nasr (Johns Hopkins)
Amir Tibon (Haaretz)

US foreign policy and trade (us-foreign-policy)
Tier 1 trusted domains:
foreignaffairs.com — CFR's flagship
warontherocks.com — policy and strategy
cnas.org — Center for a New American Security
atlanticcouncil.org
brookings.edu — Foreign Policy program
rand.org
csis.org
justsecurity.org — legal/policy analysis
lawfaremedia.org — national-security law analysis
Tier 2 secondary domains:
ft.com, wsj.com, nytimes.com, washingtonpost.com, economist.com, bloomberg.com
Tier 3 context names:
Richard Haass (CFR)
Matt Yglesias on trade policy specifically (not general politics)
Adam Tooze (Chartbook)

US domestic politics, national-security relevant (us-domestic-ns)
Tier 1 trusted domains:
lawfaremedia.org — primary for NS legal developments
justsecurity.org — policy/legal
brookings.edu — Governance Studies, when NS-relevant
csis.org — defense budget tracking
cnas.org — DoD posture
breakingdefense.com — procurement and budget
defense.gov — DoD press (primary)
whitehouse.gov — executive actions (primary)
congress.gov — NDAA and committee hearings (primary)
Tier 2 secondary domains:
politico.com (Defense vertical specifically), thehill.com, axios.com
Tier 3 context names:
Susan Hennessey (Lawfare alumna)
Benjamin Wittes (Lawfare)
Steven Aftergood (FAS Secrecy News)
Scope discipline reminder: this beat covers domestic politics only when NS-relevant. General partisan politics do not belong here.

Emergent geopolitics (geo-emergent)
This beat uses unscoped web search by design; no fixed domain list. However, the research pass prioritizes results from Tier 1 sources in other beats when scanning for emergent stories.
Additional domains to query unscoped:
crisisgroup.org — early-warning reporting on emerging conflicts
acleddata.com — Armed Conflict Location & Event Data Project
bellingcat.com — investigative OSINT
cepa.org — Central/Eastern Europe Policy Analysis
Tier 3 context names:
Michael Weiss (The Insider)
Christo Grozev (Bellingcat alum)
Amy Mackinnon (Foreign Policy)
Weapons of mass destruction and cyber weapons (wmd-cyber)
Because this beat spans two historically separate domains, sources are grouped by sub-domain.
Tier 1 trusted domains — WMD:
armscontrol.org — Arms Control Association, primary for nuclear arms-control tracking
thebulletin.org — Bulletin of the Atomic Scientists, long-form and policy
sipri.org — Stockholm International Peace Research Institute, annual yearbook and ongoing tracking
iiss.org — IISS Military Balance and nuclear posture analysis
fas.org — Federation of American Scientists, Nuclear Information Project (Kristensen, Korda)
csis.org — Project on Nuclear Issues (PONI)
carnegieendowment.org — Nuclear Policy Program
rand.org — Nuclear modernization and deterrence studies
iaea.org — primary source for safeguards reporting
nonproliferation.org — James Martin Center (Middlebury/CNS)
armscontrolwonk.com — Jeffrey Lewis et al., primary-quality analysis
Tier 1 trusted domains — Cyber:
cisa.gov — CISA advisories (primary)
cyber.gc.ca — Canadian Centre for Cyber Security
ncsc.gov.uk — UK National Cyber Security Centre
mandiant.com — threat-intel reporting, high signal on state-level attribution
crowdstrike.com — Global Threat Report and blog posts
microsoft.com/security/blog — Microsoft Threat Intelligence (state-actor reporting)
talosintelligence.com — Cisco Talos
unit42.paloaltonetworks.com — Palo Alto Unit 42
therecord.media — Recorded Future News, best single cyber-journalism source
cyberscoop.com — policy and incident coverage
lawfaremedia.org — cyber-legal and policy
cfr.org/cyber-operations — CFR Cyber Operations Tracker
Tier 2 secondary domains:
reuters.com, wsj.com, ft.com, washingtonpost.com — major incident coverage
wired.com — occasional deep investigations (Greenberg on Russia, Franceschi-Bicchierai on malware)
bloomberg.com — cyber and nuclear policy
nytimes.com — Sanger on nuclear and cyber
Tier 3 context names — WMD:
Hans Kristensen (FAS)
Matt Korda (FAS)
Ankit Panda (Carnegie) — especially on DPRK and Indo-Pacific nuclear
Vipin Narang (MIT, previously DoD)
Jeffrey Lewis (Middlebury CNS, Arms Control Wonk)
Scott Sagan (Stanford CISAC)
Rebecca Hersman (CSIS, previously DoD)
Laura Rockwood (on safeguards specifically)
Tier 3 context names — Cyber:
Andy Greenberg (Wired) — best long-form cyber journalism working
Kim Zetter (independent/Substack: Zero Day) — malware and incident investigation
Brian Krebs (Krebs on Security) — broader cyber but occasionally NS-relevant
Thomas Rid (SAIS) — cyber conflict theory
Jason Healey (Columbia SIPA) — cyber history and policy
Ben Buchanan (Johns Hopkins, previously White House) — state cyber ops
Juan Andres Guerrero-Saade (SentinelOne, independent) — APT tracking
Cross-reference note: some DPRK cyber operations (Lazarus) appear in both this beat and asymmetric-warfare. The research pass tags both; primary attribution goes to wmd-cyber when the story is about cyber capability or attribution, and to asymmetric-warfare when it's about DPRK sanctions evasion via cyber.

Asymmetric, hybrid, proxy, and coercive warfare (asymmetric-warfare)
Tier 1 trusted domains:
understandingwar.org — ISW has sustained coverage of Russian proxy operations and Iranian proxy networks
csis.org — Transnational Threats Project, Commission on US Hostage Policy
rusi.org — particularly strong on Russian hybrid warfare and African security
warontherocks.com — irregular warfare analysis
mwi.westpoint.edu — Modern War Institute, irregular and proxy warfare focus
washingtoninstitute.org — on Iranian proxies, Hezbollah, Houthi operations
acleddata.com — Armed Conflict Location & Event Data, quantitative tracking
longwarjournal.org — FDD's Long War Journal, primary on jihadist tracking
jamestown.org — Terrorism Monitor and Militant Leadership Monitor
smallwarsjournal.com — COIN and irregular-warfare analysis
ctc.westpoint.edu — Combating Terrorism Center sentinel reports
crisisgroup.org — International Crisis Group, excellent on active conflicts
africacenter.org — Africa Center for Strategic Studies (NDU-affiliated)
all-source.com — The Soufan Center intelligence briefs
chathamhouse.org — particularly on economic statecraft
Tier 2 secondary domains:
reuters.com, apnews.com, bbc.com — incident coverage
aljazeera.com — regional perspective (with POV awareness)
ft.com — economic coercion coverage
bellingcat.com — OSINT investigation, often attribution-relevant
Tier 3 context names:
Colin Clarke (Soufan Center) — counterterrorism and proxy networks
Aaron Zelin (Washington Institute) — jihadist movements
Raffaello Pantucci (RUSI) — terrorism and organized violence
Jason Blazakis (Middlebury, previously State CT) — sanctions and designations
Candace Rondeaux (New America, ASU) — Wagner and Russian PMCs
Kimberly Marten (Barnard/Columbia) — Russian PMCs and proxy forces
Sergey Sukhankin (Jamestown) — Wagner and Russian expeditionary
Elisabeth Kendall (Girton College Cambridge) — Houthi and Yemeni dynamics
Phillip Smyth (independent, previously Washington Institute) — Shia militias
Joby Warrick (WaPo) — when publishing on proxy/WMD nexus
Cross-reference notes:
Wagner / Africa Corps coverage overlaps with ukraine-russia (when Wagner is operating in Ukraine) and prc is occasionally relevant (PRC-Russia-Africa triangle). Primary tagging follows the story's center of gravity.
Iranian proxy operations share tagging with iran (see §4 beat boundary notes).
DPRK sanctions evasion shares tagging with wmd-cyber (when cyber is the evasion vector).

A few honest notes on confidence:
WMD sources: high confidence. The nuclear arms-control field has a stable canon of institutions and analysts, and I'm drawing from it directly. FAS Nuclear Information Project (Kristensen/Korda) is the single most useful data source in the English-speaking nuclear-tracking world.
Cyber sources: medium-high confidence. The Record (Recorded Future's news arm) is genuinely the best cyber-journalism source working right now; that one's a firm recommendation. Mandiant, CrowdStrike, MS Threat Intel, and Unit 42 are all corporate but publish at primary-source quality on state-level attribution.
Asymmetric warfare Tier-3 names: medium confidence. I'm most sure about Rondeaux and Marten for Wagner, Zelin for jihadist movements, and Kendall on Yemen. Less sure about the others — prune on read.
Overlap acknowledgment: the cross-reference notes at the end are deliberately explicit because this insert creates real beat-boundary ambiguity (Iran/asymmetric, DPRK/cyber/asymmetric). The research pass will need clear tagging rules; I've tried to articulate them but they'll want testing against real material.

Section: Space & Science
Space commerce (space-commerce)
Tier 1 trusted domains:
spacenews.com — trade press of record
arstechnica.com (space desk, Eric Berger) — best single space-journalism source in English
space.com — broader audience, good launch tracking
payloadspace.com — newsletter-turned-publication, commercial focus
thespacereview.com — long-form analysis
nasaspaceflight.com — deep technical coverage, forums too
Tier 2 secondary domains:
reuters.com, bloomberg.com, cnbc.com
Tier 3 context names:
Eric Berger (Ars Technica)
Jeff Foust (SpaceNews)
Caleb Henry (Via Satellite, Quilty Space)
Doug Messier (Parabolic Arc)

National space programs (national-space)
Tier 1 trusted domains:
nasa.gov — primary source for US programs
spacenews.com, arstechnica.com, nasaspaceflight.com (as above)
thespacereview.com — policy analysis
csis.org — Aerospace Security Project
secure.worldspaceweek.org and esa.int — ESA primary
Tier 2 secondary domains:
scmp.com (PRC space), nikkei.com (Japan), reuters.com, space.com
Tier 3 context names:
Andrew Jones (SpaceNews China correspondent) — best English-language PRC space coverage
Brian Harvey (independent, Russia/China space historian)
Chen Lan (GoTaikonauts, PRC human spaceflight tracking)

Space warfare, SSA, ISAM, AI in space (space-warfare)
Tier 1 trusted domains:
breakingdefense.com — Space Force/SPACECOM coverage
spacenews.com — military-space desk
csis.org — Aerospace Security Project, Space Threat Assessment annual
secureworldfoundation.org — SWF Global Counterspace Capabilities report
aerospace.org — Aerospace Corporation (federally funded, tech-leaning)
defenseone.com — Space-domain stories
thewarzone.com (TWZ, now Autoweek's) — The War Zone space coverage when published
afresearchlab.com and spaceforce.mil — primary sources
Tier 2 secondary domains:
reuters.com, bloomberg.com
Tier 3 context names:
Brian Weeden (Secure World Foundation)
Victoria Samson (SWF)
Todd Harrison (AEI, previously CSIS)
Kari Bingen (CSIS, former DoD)
Theresa Hitchens (Breaking Defense, space/C2)

Major scientific developments (science-dev)
Tier 1 trusted domains:
nature.com — News and papers (open-access previews)
science.org — Science News
quantamagazine.org — long-form technical journalism, excellent
arstechnica.com (science desk)
sciencenews.org
Tier 2 secondary domains:
newscientist.com, reuters.com science desk, technologyreview.com
Tier 3 context names:
Natalie Wolchover (Quanta)
Adam Mann (freelance physics)
Specific Substacks when relevant (e.g., Sabine Hossenfelder on physics, with POV awareness)
Status reminder: this beat is under-specified at v1 per §4.3. The source list is deliberately broad because the beat's scope is still forming.

Section: AI & Drones
Commercial drones (drones-commercial)
Tier 1 trusted domains:
thedronegirl.com — sustained commercial/regulatory coverage
dronelife.com — industry trade
suasnews.com — Small Unmanned Aerial Systems News
faa.gov — primary for US regulation
breakingdefense.com — commercial-military crossover
Tier 2 secondary domains:
reuters.com, bloomberg.com, techcrunch.com (for startup deals)
Tier 3 context names:
Colin Snow (Drone Analyst consultancy)
Miriam McNabb (DroneLife)

Military drones, autonomy, counter-drone (drones-military)
Tier 1 trusted domains:
warontherocks.com — autonomy and drone warfare analysis
breakingdefense.com — procurement and fielding
defenseone.com
thewarzone.com — operational use and capability reporting, best single source on battlefield drones
csis.org, cnas.org, rand.org — think-tank analysis
mwi.westpoint.edu — Modern War Institute
rusi.org
defensenews.com — procurement trade press
Tier 2 secondary domains:
reuters.com, ft.com, wsj.com
Tier 3 context names:
Samuel Bendett (CNA, autonomy and Russian drones)
Paul Scharre (CNAS, autonomy)
Stacie Pettyjohn (CNAS)
Franz-Stefan Gady (IISS, Ukraine)
Rob Lee (FPRI)

AI policy, frontier labs, US-government AI (ai-policy)
Tier 1 trusted domains:
anthropic.com — primary (as relevant; include with self-awareness)
openai.com — primary
deepmind.google — primary
cset.georgetown.edu — Center for Security and Emerging Technology (Georgetown)
rand.org — AI policy work
csis.org, cnas.org — defense-AI
lawfaremedia.org — AI legal/policy
technologyreview.com — MIT Tech Review
Tier 2 secondary domains:
wired.com, theverge.com, semafor.com, reuters.com, ft.com
Tier 3 context names:
Helen Toner (CSET)
Jack Clark (Import AI / Anthropic)
Miles Brundage (formerly OpenAI, now independent)
Dario and Daniela Amodei (Anthropic leadership statements)
Zvi Mowshowitz (Substack: "Don't Worry About the Vase")

Section: Music
Artist tracking (music)
Tier 1 trusted domains:
pitchfork.com
stereogum.com
thequietus.com — strong on art-pop and electronic
residentadvisor.net — electronic music coverage
factmag.com — electronic/experimental
Tier 2 secondary domains:
rollingstone.com, nme.com, spin.com, consequence.net
Artist-specific strategy: the beat's narrow — only seven named artists. Queries should combine artist name + time-bounded terms ("Gunship 2026 release," "Carpenter Brut tour," etc.) rather than broad music-industry queries.
Tier 3 context names: n/a — this is a hobby beat; individual critics aren't worth tracking at the source level for this scope.

Section: PC Gaming
PC gaming (pc-gaming)
Tier 1 trusted domains:
rockpapershotgun.com — strategy and immersive-sim friendly
pcgamer.com
eurogamer.net
tomshardware.com — hardware primary
anandtech.com — hardware deep-dives (verify still active; they went quiet recently)
techpowerup.com — GPU benchmarks and database
gamersnexus.net — Steve Burke's hardware reviews
hardforum.com — enthusiast discussion, opt-in selective
Tier 2 secondary domains:
ign.com, gamespot.com, polygon.com, kotaku.com
Tier 3 context names:
Rich Stanton (strategy-game criticism at RPS and elsewhere)
Quinns (Shut Up & Sit Down — tabletop but tangentially relevant)
Gamers Nexus (hardware)
Hardware Unboxed (YouTube-first but transcripts and articles available)

5.4 Explicitly out of scope
Sources and source-types the pipeline should not query, even when a beat would seem to justify them:
Aggregators: Google News as a primary source, Yahoo News, MSN. Aggregator results pollute the signal with SEO-optimized low-value content.
Reddit: noisy, karma-gamed, unreliable. Exception: a specific link posted in Tier-3 context coverage may be followed, but Reddit itself is not a search target.
YouTube: no transcripts = no clean ingest. Exception: if a Tier-3 named analyst's YouTube video is specifically referenced in a Tier-1 written source, it may be cited.
X/Twitter: deferred per §4 notes, pending a sane access path. Manual paste-inbox for case-by-case additions.
Opinion-only outlets without reporting: outlets that do commentary on other outlets' reporting without primary research (left, right, or center) add little and distort the source distribution.
SEO content farms and AI-generated content sites: any domain whose content appears machine-produced or SEO-optimized at scale.
5.5 Source format in config
Sources live in config/sources.yaml. Schema:
yaml
tier_1:
  - domain: understandingwar.org
    name: Institute for the Study of War
    beats: [ukraine-russia, iran]
    notes: "Daily Ukraine updates are primary reference"
    rss_feed: https://understandingwar.org/feed   # optional; populated where available
tier_2:
  - domain: reuters.com
    name: Reuters
    beats: [ukraine-russia, prc, iran, us-foreign-policy, ...]
tier_3:
  - name: "Michael Kofman"
    affiliation: "CNA Russia Program"
    beats: [ukraine-russia]
    notes: "Weight heavily when surfaced in open search"
5.6 Research pass behavior per source tier
The research pass prompt (prompts/02-research-pass.md) instructs Claude to:
For each beat, run site-scoped searches against its Tier-1 domains first. Queries use the beat's search_terms (§4) combined with date constraints ("last 7 days" or equivalent).
Run Tier-2 domain searches next, synthesizing only items that add new information not already covered by Tier 1.
Run unscoped web search for geo-emergent and for cross-beat stories flagged during steps 1–2.
When a Tier-3 context name appears in any search result, weight it heavily in the synthesis. If a Tier-3 name is known to have published recently on a beat's topic but hasn't surfaced in searches, issue a targeted query for their name + topic.
RSS feeds (where populated in config) are pulled opportunistically and used to supplement site-scoped search, not replace it. An RSS item is only surfaced if it wasn't already returned by the search pass.
5.7 Source list maintenance
Review the list quarterly. Sources go stale; new ones emerge.
Each episode's sources.md artifact records which sources actually contributed to which dispatches. After 8–12 episodes, diff source-contribution frequency against this list: Tier-1 sources that never appear should be reviewed (may be mis-tuned); sources frequently appearing in open search that aren't in the list should be considered for promotion.
Source additions suggested during the 30-day and 90-day checkpoints (§11).


6. Memory architecture — Option C (full per-beat situational model)
6.1 Per-beat state files
Each beat has a markdown file in state/beats/<beat-id>.md. Target length: 800–1500 words per beat. Structure:

# Beat state: Iran & the IRGC

Last updated: [ISO timestamp]

## Current read

[2-3 paragraph narrative of the beat's current state as the agent understands it]

## Tracked entities & their status

- IRGC: [current assessment, last-updated date]

- Khamenei succession: [...]

- [...]

## Open questions

- [Unresolved analytical question 1]

- [Unresolved analytical question 2]

## Recent history (last 4 episodes)

- [Episode N-3]: [1-line summary of what was reported]

- [Episode N-2]: [...]

- [Episode N-1]: [...]

- [Episode N]: [...]

## Dormant / cold

- [Items that were tracked but have gone quiet]
6.2 State update rules
The research pass (stage 2) proposes state deltas; a follow-on call applies them atomically.
State files are capped at ~1500 words. When a file would grow past the cap, the agent compresses the oldest "recent history" entries into the "dormant/cold" section.
State files are committed to git each run. Diffs across runs ARE the longitudinal record. Reviewing git log state/beats/iran.md shows how the agent's read evolved.
6.3 watch-list.md
A living document of specific, named items to watch for in future research passes. Capped at ~30 items. Structure:

# Watch list

## Added [2026-04-26, ep001]

- Does Qalibaf consolidate control of [specific body] by [date]?

- Does SpaceX's Starship IFT-N carry [payload class]?

## Carried from [2026-04-19, ep000]

- ...

Resolved items are moved to the relevant per-beat state file's history.
6.4 last-episode-summary.md
One paragraph, updated at end of every run. Answers: "If I forgot everything about this feed except one paragraph, what would I keep?" Used as short-context seed for the next episode.


7. Script generation
7.1 Runtime budget (weekly, ~25 min target)
Segment
Target runtime
Word budget (150 wpm)
Cold open + intro
~1 min
~150
The Docket (headlines)
~3–4 min
~500
Dispatches — 8× ~2 min
~16 min
~2,400
Deep Dive (when present — displaces 2 dispatches)
~5 min
~750
Closing analysis
~3–4 min
~550
Sign-off
~30 sec
~80
Total (no deep dive)
~24 min
~3,680
Total (with deep dive)
~26 min
~3,530

7.2 Deep-dive trigger rule
The deep dive is conditional, not required. The generator elevates one dispatch into a deep dive only when at least two of the following are true:

A developing situation has materially changed in the past week (not just incremental).
The topic crosses two or more beats (cross-cutting analysis has high marginal value).
A watch-list item has resolved in a consequential way.
The subscriber has manually flagged a topic for deep dive in state/dive-queue.md.

If none trigger, episode runs dispatches-only. This preserves honesty — no manufactured deep dives.
7.3 Voice parameters
Decided:

First person singular ("I").
Dry/analytical register; wry when earned, never forced.
Confidence labels spoken: "Fact:", "Inference, high confidence:", "Inference, low confidence:", "Opinion:". Applied to every substantive analytical claim.
Jargon assumed at a subject-matter-expert level for IR/space/defense terms. Acronyms spelled out on first use per episode for TTS readability, then used normally.
Virgil, the AI narrator. The show is AI-hosted by design. First-person statements in scripts refer to the agent's stored analytical priors and research state, not to human opinions or experiences. "I've been tracking X" is honest (the state file is real); "I've felt uneasy about Y" is not (no such state exists) and should be rewritten.

Open:

Recurring voice tics (if any).
7.4 Segment templates (script-generation prompt enforces these)
Cold open + intro (~150 words):

[Epigraph, 1 line: episode-specific Latin when a theme clearly warrants it; default "Arma virumque cano." when none fits] 

It's [date]. [Single most important development in 2-3 sentences, plain language].

I'm [host], and this is the Aeneid Brief.

This week: [one sentence preview of dispatch lineup, comma-separated beats].

Epigraph selection logic: the script-generation agent evaluates whether the week's dominant theme has a well-known Latin phrase that fits cleanly. If yes (high confidence only — no forced matches), use it. If no, default to "Arma virumque cano." The epigraph is read aloud in Latin; pronunciation is handled by the TTS readability rules (§7.5).

The Docket (~500 words): 8–12 items, one paragraph each (~40–50 words). Ordered by consequence, not by beat. Each item follows the shape: what happened, who did it, why it's in the brief. Confidence labels not required here — this is scan mode, not analytical mode.

Dispatch (~300 words each, 8 per episode):

[Beat tag — 1 line, read aloud as section header]

[Hook sentence: why this matters, baldly stated.]

[What's new this cycle: 2-4 sentences. Every factual claim sourced.]

[Analysis: 2-4 sentences. Confidence label applied to the central claim.]

[What to watch next: 1 sentence, ideally falsifiable.]

Deep Dive (~750 words, when triggered): Same shape as a dispatch but longer on context and analysis. Explicitly names its cross-cutting or cross-beat dimension. Ends with a watch-list addition.

Closing analysis (~550 words): Rotates across episodes among:

Signal vs. Noise: one overhyped item, one underhyped item, with reasoning.
The Thesis: a single argument tying the episode's dispatches together.
The Counterfactual: "What would have to be true for my current read on [beat] to be wrong?"
The Watch: 3–5 specific, falsifiable things to look for before next episode.

Rotation is deterministic (cycle through in order) unless the agent judges a specific mode demanded by the week's content, in which case it notes the override in flags.md.

Sign-off (~80 words): Consistent. Decided later — see §10.
7.5 TTS readability rules (enforced in script-generation prompt)
Sentences ≤30 words unless quoting.
Acronyms spelled out on first use per episode, then standard form.
Proper nouns with non-obvious pronunciation tagged inline with phonetic hint in SSML if ElevenLabs supports it; otherwise spelled phonetically in a parenthetical the first time (e.g., "Qalibaf (kah-lee-BAHF)" on first mention).
Numbers: write out under 10, digits 10+, years always digits, large numbers rounded for speech ("about 4.3 million," not "4,317,218").
No parentheticals inside spoken sentences — fold them in or drop them.
No em-dashes in the TTS-bound script; use periods or commas. (The transcript version can keep them.)
Short paragraphs. Breath-length units.
Latin phrases (epigraphs, mottoes, occasional quoted phrases) require phonetic tagging on first use. Default epigraph "Arma virumque cano" is pronounced AR-mah vih-ROOM-kweh KAH-no. Other Latin phrases get inline phonetic guidance in the script.
The script generator should avoid first-person statements that imply human experience, emotion, or physical presence. First-person claims are valid only when they refer to the agent's stored analytical priors or research state.


8. Sanity check with auto-regeneration
8.1 What it catches
After script generation, a second Claude call (prompts/04-sanity-check.md) audits the draft against this checklist:

Factual sourcing: every concrete factual claim is traceable to a source in research-notes.md. Unsourced claims → flag.
Named-entity integrity: no conflation of similarly-named people/programs. Any proper noun the agent is uncertain about → flag.
Confidence calibration: any "Fact:" label attached to something that's actually an inference → flag. Any claim without a confidence label that should have one → flag.
Internal consistency: claims in dispatches that contradict the per-beat state files without explanation → flag.
Watch-list hygiene: if a prior watch-list item is not addressed, is that noted? If not → flag.
TTS readability: sentence length, acronym handling, numbers format → flag any violations.
First-person honesty: flag any first-person statement that implies human experience, emotion, or physical presence ("I've felt," "I've seen in person," "I worry that"). Valid first-person statements refer only to the agent's stored analytical priors or research state ("I've been tracking," "I flagged this three weeks ago," "my read on this has shifted").
8.2 Auto-regeneration
Per flagged issue:

Attempt 1: regenerate the affected segment with the specific flag as additional context.
Attempt 2: if still flagged, regenerate once more with tightened constraints.
If still flagged after attempt 2: pass through with the flag noted in flags.md, do NOT loop further.

Hard cap: total regeneration budget of 3 segments per episode (configurable in pipeline.yaml). If more than 3 segments flag, the episode is emailed with a top-level warning and the subscriber can decide whether to publish.
8.3 flags.md output format
# Sanity check — [date]

## Resolved by regeneration

- [Segment]: [issue] → resolved on attempt N

## Passed through with flags

- [Segment]: [issue] — listener should apply skepticism to [specific claim]

## Override events

- Deep dive trigger overridden because: [reason]

## Pipeline health

- Regeneration budget used: N / 3

- Total Claude tokens: [in/out]

- Estimated cost: $[X]


9. Delivery
9.1 Audio hosting
GitHub Releases for the MP3 files. Free, unlimited for reasonable sizes, direct URLs.
9.2 RSS feed
Generated at site/feed.xml. Valid podcast RSS 2.0 with itunes: namespace. Served via GitHub Pages.
Publication slot: Sunday 21:00 US Eastern Time, weekly. Pipeline runs earlier Sunday afternoon; episode lands in the feed in time for Monday-morning commute listening.
9.3 Email (Resend)
Sent at end of 07_deliver.py. Contents:

Full script (Markdown rendered)
Link to MP3
sources.md inline
flags.md inline (pre-flight notes)
episode.json metadata as an appendix for audit
9.4 Drive archive
Each episode's folder copied to Drive (once Drive write access is resolved — see §10).


10. Decisions still open
Decisions to finalize before pipeline build begins. Assigned owner: subscriber.

RESOLVED Beat list and per-beat entities/falsification (see §4). RESOLVED per 
RESOLVED Host identity. Subscriber name / pseudonym / "Virgil" / other.
RESOLVED Sign-off wording. Candidate: "From the tenth shore, this has been the Aeneid Brief." or dry alternative. Needs to be repeatable 52×/year without becoming grating.
RESOLVED Epigraph: use an Aeneid line as recurring opener? "Arma virumque cano." is on-the-nose but fitting. Y/N.
TTS voice selection: ElevenLabs audition session required. Candidates: British male, analytical register, mid-range pitch.
RESOLVED Publication day/time: Sunday evening for Monday commute? Other?
RESOLVED Drive write access: connector scope currently excludes write. Resolve before §9.4 is implemented.
RESOLVED Domain: [username].github.io/aeneid-brief for v1, custom domain v1.5+?


11. v1 milestone and deferred checkpoints
v1 milestone
Produce one complete, listenable episode end-to-end through the full pipeline. This is the only committed target before build begins.
Deferred to post-v1
30- and 90-day success metrics (listening rate, unattended-run streak, reusable-pattern extraction) are defined only after episode 1 exists. The working aspiration — not a commitment — is that the pipeline runs unattended for four consecutive weeks.
Post-v1 review
After episode 1 ships, set specific 30- and 90-day targets in a follow-on spec addendum. Do not set targets against episodes that do not yet exist.


12. Non-goals for v1
Explicitly deferred. If scope creeps into any of these during build, push back to v1.5+.

Music beds, stings, and mixing
Public directory submissions (Apple Podcasts, Spotify)
Analytics / listener metrics
Multiple voices (co-host, interview format)
Custom domain
X/Twitter integration
Image/video for episodes
Any form of interactive or responsive content


Version log
v1 ([date]): initial editorial template (superseded).
v2 ([date]): rewritten as generation spec. Settled research depth (Option C, curated sources), lookback (Option C, 7 days + continuity), sanity check (Option C, auto-regen with cap), memory (Option C, per-beat state files), X integration deferred.
v2-final (2026-04-22): §4 expanded to 17 beats across 5 sections; §5 rewritten to site-scoped web search primary with RSS opportunistic and Tier-3 context names; §10 decisions locked (host=Virgil, sign-off, epigraph default, Sunday 21:00 ET, GitHub Pages domain v1); §11 collapsed to single v1 milestone; TTS voice deferred to ElevenLabs audition.


