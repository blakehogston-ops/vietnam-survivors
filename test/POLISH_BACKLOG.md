# Polish pass (after extraction + firebase easing + cargo-bay intro)
Skip anything already in the build.

## Feel (Gamer)
- Low-health warning: red screen-edge pulse + heartbeat that speeds up below 25% HP
- Level-up beat: ~0.5s slow-down/flash + rising swell before cards; cards not tappable by accident mid-fight
- Kill milestones at 100/500/1000: Gunny radio line ("Semper Fi", "Outstanding, Marines"), squelch click. No "Oorah"/"Devil Dog"
- Boss warning bar before each boss incl. B-40 trooper (different icon)
- End-of-run screen: rank, time, kills, best weapon, medals (Purple Heart = hit, Bronze Star = kills, Silver Star/Navy Cross = boss kills), "Freedom Bird" on extraction, medal-pin chime
- XP magnet after boss death

## History (Vietnam Vet)
- Helmet-cover markings (6-8 variants: peace sign, hometown, short-timer calendar, slogan), lighter, cigarettes in helmet band, P-38 on dog tags
- Period slang: in-country, the World, beaucoup, Willy Pete, slick
- Map names with one-line blurbs: Khe Sanh, Hue, Con Thien, Hill 881, Cua Viet (I Corps 1968)
- Monsoon weather (rain, fog, red laterite mud tile), with a low-effects setting; must not hide enemies/warnings
- Radio call signs as spoken chatter: Spooky, Arc Light

## Sound
- Per-map ambience: artillery (Khe Sanh), river/boat engines (Cua Viet), urban echo (Hue); rain on foliage, distant thunder

## Phone/QA
- Pause on hidden tab/call and resume without time jump or audio glitch
- Safe areas, 44px targets, settings + best runs persist across reload, rotation mid-run doesn't reset or stretch canvas

## Medal system + diverse roster (user request, high priority)
- Real-life medals earned per character for accomplishments, shown as a ribbon bar (service-ribbon rack) next to each character on the main menu/character select, from Combat Action Ribbon up to the Medal of Honor. Persistent per character. Order of precedence and ribbon colors must be vetted by Vietnam Vet. Use ribbon/medal designs only, nothing implying a real person's award.
- Roster diversity: several characters of different races/ethnicities (e.g. Washington is Black), with distinct skin tones, faces and hair in sprites. Respectful, no stereotypes; bios stay character-based. Artist Helper to supply sprite variants.

### Ribbon ladder (Gamer + Vietnam Vet; thresholds tunable)
Order low to high: Combat Action Ribbon (first firefight / survive 3 min; created 1969, awarded retroactively), Purple Heart (drop below 25% HP and survive), Bronze Star (1000 kills in a run or 5 total boss kills; "V" device for valor), Silver Star (boss kill with squad alive), Navy Cross (extraction on hard map holding Hot LZ), Medal of Honor (extraction, squad survives, player nearly dies; ~1 in 50 for a good player; drawn as a medal on a light-blue neck ribbon, locked silhouette until earned).
- Rack displays highest first. "How to earn it" text visible on the menu. Min thresholds so none is earned by accident.
- Save: each ribbon unlocks once, per character, persists across reload. Death/skip/closed tab never grants one half-way. MoH can't double-fire.
- DEBUG: URL flag or DBG.grant(char, ribbon) / DBG.resetRibbons() for QA.
- Artist Helper to verify exact ribbon stripe patterns against the official Navy/Marine ribbon chart before final art; my placeholders must be marked as placeholders until verified.
- Audio: pin-click on earn; tier cues (bugle note, soft drum, brass phrase); solemn bugle with hushed room tone for MoH only.

## Team top picks (2026-10-03 2:47 PM)
QUICK (fold into polish pass):
- Gamer: late-game HP scaling t/160 after min 8 (already in the earlier batch, verify); firebase grace (done in batch, verify)
- Vet: one-sentence historical fact per weapon/vehicle on level-up card (Vet writes them); text accuracy pass on a full list of player-facing text (export list to Vet); credits dedication to Vietnam veterans and MSgt. Hogston
- Artist: thin dark outline on sprites, bright accent on B-40 troopers and bosses, soft ground ring under player; end-of-run screen as service-record card with ribbon rack
- Sound: master + music sliders, persistent mute, first-tap unlock (verify existing); danger cues (low-HP heartbeat, boss spawn, B-40 launch, "tank lost") with shared voice limit
- QA: pause button + tap-to-resume on phones (visibilitychange); low-effects toggle (particles, weather, decals)
LATER:
- Gamer: reroll/banish + evolutions balance pass (Spooky, Box Mission)
- Vet: real I Corps maps with blurbs
- Artist: full original art pass (portraits, intro, 5 map backdrops)
- Sound: full original soundtrack + per-map ambience
- QA: in-game performance readout + run log

## QA / debug commands (see README "Debug & QA switches")
- `DBG.bot=true` / `?bot` autopilot, `DBG.god`, `?t=N` start time, `DBG.fps=true` / `?fps` avg+min FPS readout (off by default), `dbgAirCd()`, `__ms.*` test handles, `tools/botrun.js --fb|--mission`, `tools/fbstress.js`.
- Ribbons: `DBG.grantRibbon(charId,id)`, `DBG.resetRibbons(charId|'all')`, `DBG.listRibbons()`.
- Open: Low effects toggle (tiers from Sound Helper), favicon is a data URI (no 404).


## Player highlight (requested by Blake, Oct 3, 2026 — do LATER, after the friends build is shared)
- Make the main player clearly stand out from allies (squad, patrol, Company Marines, engineers, Hueys' crew): e.g. a soft ground ring or bright outline/arrow under the player, slightly brighter sprite, and a name tag; keep allies dimmer (yellow armband already marks Company).
- Must stay cheap on phones: no extra per-frame gradients; cache the ring sprite; skip glow under Low effects (keep a simple ring).
- Optional toggle in settings; check it reads well on all 3 skin-tone variants and in the dark/night lighting.

## rc9.4 backlog (from B4 / b4fix5, Lead 2026-11-30)
- **RMVO.load single retry (rc9.4):** when an rm_* VO clip fetch fails (both ogg and m4a), retry that clip ONCE (after the batch, short delay) before marking it failed. Today a single failed fetch (e.g. a network reset on the web build) leaves the clip silent for the whole session; the end-card VO (RM.endVo, 6 s wait) then shows caption only. Mac 91e5712 endvo_loss_night_3 warm: 0 starts, clip never loaded (local test server resets). Out of B4 scope (frozen).
- **Stale "Gun in the treeline!" card (rc9.4):** the 76MM field-gun spawn queues the priority Gunny card "Gun in the treeline! Take out that crew!" (gunny pri 1). Priority cards never go stale, so when the screen is busy it can wait a long time and show well after the gun appeared (Mac 717b194 callreact seed-99 trace: queued ~356.7 s, shown 391.9 s, ~35 s late, after "Our smoke is YELLOW."). Fix: add it to the named CARD_TTL list (b4fix6 11e6683, today only "NVA officer! Stay clear of him") so it shows on its beat or drops; re-run onsets/callreact/callcard/evacstack. Out of B4 scope (frozen).
- **REACT cue can vanish at the GDX3 cap (rc9.4):** a REACT banner (ONSET_EXEMPT_REACT: A-4E SKYHAWK, ARC LIGHT, AIR INBOUND...) is lane 2 and not CRIT, and is not MUSTRX, so b4fix6 DGCAP (11e6683, danger cues only) does not exempt it: when the GDX3 6-per-60 s cap is full and callWait() is off (no call card waiting), GDX3.gate drops it silently (Q.log.cap++, not shown, not queued). Found by the Junior's b4fix5-seed99 review. Fix: let REACT banners bypass the cap the same way as danger cues (keep them out of Q.win when over the cap); add a bite to b4fix6_probe. Not widened in B4 (11e6683 stays danger-only). Out of B4 scope (frozen).
- **Early-REACT call-order FAIL off the Mac (rc9.4):** the callreact [react] forced-order shape (late danger + early REACT + pad call while the 4:00 call card waits; "the call card takes the first 6 s gap after the danger, ahead of PAD MARKED and SMOKE OUT") failed on the non-Mac timing lanes (TAE box / Family-PC traces) when the REACT banner landed early, but is clean on the Mac (b4fix6 5da6bab: callreact 10/10, 0 failed / 25 each). Per the EP, onset/order timing is judged on the Mac, so it ships in B4 as a known issue. rc9.4: re-trace with the TAE traces, decide whether an early REACT may take the slot ahead of the waiting call card (and fix the order, or the test), then rerun callreact x10 on the Mac. Out of B4 scope (frozen).
- **GDUX look: edge pointer over the moved PICKUP PAD chip (rc9.4):** with the pad at the very top of the view during HOLD THE PAD, b4fix7 (748e0b2, ?padstrip=0) drops the PICKUP PAD chip below the top strip / MARINES chip (and below the radio card when one is up); the yellow PADARR edge pointer, drawn after the chip, can then sit partly over that chip (box shot /workspace/b4fix5-notes/mac-5da6bab/evacstack_1280x720_t377.6_off350_fix.png). Not text-on-text and pre-dates b4fix7. GDUX to look: draw the pointer under the chip, or step the chip clear of the pointer. Out of B4 scope (frozen).

## Known issues (B4)
- End-card VO does not retry a failed load: if the end-card clip's download fails once, the WIN/LOSS end card shows its caption but plays no voice for the rest of the session (RMVO.load has no retry). Fix planned for rc9.4 (see "RMVO.load single retry" above).
- "Gun in the treeline!" Gunny card can show late: when the 76MM field gun appears during a busy moment, its warning card may appear many seconds later (up to ~35 s seen), after the gun is already in play. Fix planned for rc9.4 (see "Stale 'Gun in the treeline!' card" above).
- Support-call feedback banner can be skipped: during a very busy stretch (6+ messages in the last minute), the instant confirmation banner for a support call (e.g. A-4E SKYHAWK INBOUND!) may not appear; the support itself still arrives. Fix planned for rc9.4 (see "REACT cue can vanish at the GDX3 cap" above).
- Call-order edge case on slower machines: in rare very busy moments, an instant support-call confirmation banner can show just before the "call the bird" radio card instead of after it. Seen on test PCs only, not on the Mac. Fix planned for rc9.4 (see "Early-REACT call-order FAIL off the Mac" above).
