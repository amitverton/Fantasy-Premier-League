# FPL Team Rules

Permanent rules for all fantasy premier league advice, squad drafts, transfer
suggestions, and captaincy picks in this repo. These apply every week, all season.

## Rule 1: NO LIVERPOOL PLAYERS — EVER

Never include or recommend any Liverpool player, under any circumstances.
This is non-negotiable and applies regardless of form, fixtures, or value.

Before recommending any player, verify their current club — transfers move
players in and out of Liverpool every window. Verified 2026-08-20, the full
banned list: Wirtz, Isak, Szoboszlai, Gravenberch, Mac Allister, Jones,
Elliott, Chiesa, Ekitike, Gakpo, Van Dijk, Kerkez, Bradley, Tsimikas, Leoni,
Jacquet (new), Araujo (new, loan), Victor Muñoz (new — NOT Palace's Daniel
Muñoz), Frimpong, Ngumoha, Alisson, Mamardashvili, Barcola (deadline-day,
£107m from PSG, £8.0m MID), Woodman (GK).

Authoritative check: the FPL-Core-Insights dataset (see
data/2026-27/squad_updates_2026-27.md, 'Live data source') lists every
player's current club — filter players.csv/teams.csv for Liverpool.

NO LONGER at Liverpool (pickable if in the PL): Salah (Trabzonspor),
Robertson (now Tottenham), Konaté (Real Madrid), Luis Díaz (left PL 2025).

Full verified squad-change log: data/2026-27/squad_updates_2026-27.md.
This list goes stale; always re-verify against current-season sources.

## Rule 2: MANDATORY pre-recommendation data checklist

Before recommending ANY buy, keep, captain or start (user feedback 26 Dec:
"this is the kind of data I need you to look at before making
recommendations" — after catching cup-polluted Brentford record, Kelleher's
red card, and Konsa's rotation in one morning):

1. **Minutes by GW, last 5** — for every name in the brief, buys AND keeps.
   90s = nailed; alternating 90/0 = rotation (Konsa); declining/sub minutes
   = managed (Alysson). Never call someone nailed without this table.
2. **Per-GW points incl. negatives** — a negative score means card/own
   goal/howler: decode it before buying (Kelleher's −4 = red card =
   suspended, while status field still read 'a').
3. **League-only aggregates** — team form/records come from per-GW player
   data (FPL counts PL only), NEVER from matches.csv totals (cup-polluted:
   produced the false "Brentford 20pts/5").
4. Flags/status + club verification as per Rule 1.

## Week-specific notes (temporary, check dates)

- **EXPIRED (GW1 only):** the no-Aston-Villa restriction applied to GW1 2026/27
  only. Villa players are pickable again from GW2 onwards.
- Scores vs avg: GW1 64/48, GW2 89/66, GW3 59/51, GW4 78/63, GW5 ~56/44
  (GW5 deadline missed; rolled team still beat avg). ~346 vs ~272 after GW5.
- GW6 transfers: João Pedro→Kostoulas, Egeli→Emersonn, Diop→Bogle.
- GW8 (19 Oct, pre-price-drop): Semenyo→Neto (Semenyo OUT ~8 wks, knee,
  official), Shaw→Konsa. 2 FTs left, ~£2.1 ITB (earmarked: Kostoulas→João
  Pedro route if Kostoulas cools; JP ~£7.8, back for GW8 v Spurs).
- Current 15: Pickford, Lammens; Calafiori, Gvardiol, Konsa, Bogle, Robertson;
  Saka, Neto, Rogers, Mbeumo, Slater; Haaland, Kostoulas, Emersonn.
- Transfer window CLOSED 1 Sep 2026; post-window club verification done 2 Sep.
- Lessons learned: verify starters via pre-season/minutes data (Wood, Kusi-Asare,
  Robertson); check scoring breakdowns, don't infer (City CS error); first bench
  sub = most likely starter (GW5 Robertson 7 pts lost); lead every brief with
  the deadline (GW5 missed); user's corrections usually check out — verify, then
  update (Rogers, Semenyo, Shaw, Semenyo-at-Anfield).

- GW8 result: 48 vs 45 (7 of 8 above avg). Saka ruled out pre-match →
  Konsa auto-subbed, scored 14 (same-game insurance worked as designed).
- GW9 transfers (done 26 Oct, early, price-driven): Saka (OUT ~6wks, status i)
  → Cherki £8.0; Slater → Tavernier £6.3 (back-to-back 10s, 100:1 buy ratio,
  user-called the rise). ~£1.6 ITB, 0 FTs this week (+1 accrues).
- 3rd GW9 transfer (30 Oct): Emersonn→Barry £5.6 (best xG/90 ≤£7.4: 0.67,
  underscoring — user's Everton striker). ~£1.5 ITB, 0 FTs (+1 accrues GW10).
- Current 15: Pickford, Lammens; Calafiori(75%), Gvardiol, Konsa, Bogle,
  Robertson; Cherki, Neto, Rogers, Mbeumo, Tavernier; Haaland, Kostoulas, Barry.
- GW9 XI set (3-5-2): Barry started over Konsa (user's upside call), Haaland C,
  Tavernier VC, bench Lammens/Konsa/Kostoulas/Calafiori.
- GW10: 56 vs 55. Barry(V) 16, Jackson 11, Konsa 8; Haaland (C) 2 raw —
  2nd quiet week (form 4.0). Cherki 9 + Bogle 7 stranded on bench. (GW9 score
  still unrecorded — ask user when convenient.)
- User transferred (solo, during break): Kostoulas → N.Jackson (Villa FWD,
  £7.1, form 11.0) — verified, excellent. Current 15: Pickford, Lammens;
  Konsa, Calafiori, Gvardiol(75%, form 1.0, Maresca-rotation victim), Bogle,
  Robertson; Cherki, Neto, Rogers, Mbeumo, Tavernier; Haaland, Barry, Jackson.
- GW11 (deadline Sat 21 Nov 11:00) set: XI Pickford; Konsa, Calafiori,
  Robertson(H IPS); Neto, Rogers, Cherki(H FUL), Tavernier; Haaland(C, H FUL),
  Barry, Jackson(VC, H SUN). Bench Gvardiol, Mbeumo(at LIV), Bogle.
- CHIP CLOCK: BB/WC/FH expire GW19 deadline (2 Jan) — 9 deadlines left.
  Plan: WC ~GW13-14 (fix Gvardiol/Mbeumo, build December squad), BB the week
  after, FH for worst remaining week. Map December fixtures next session.
- GW11: 27 vs 35 — season's first big miss (9 of 11 above avg). Haaland (C)
  3rd straight blank (2 raw) → captaincy rule TRIGGERED.
- GW12 (deadline Fri 27 Nov 18:30) REVISED (user caught the flaw): ONE
  transfer only — Gvardiol→Van Hecke £5.2. Mbeumo KEPT (home v Brentford
  beats Ødegaard-v-City this week; pre-WC transfers must pay immediately).
  Ødegaard → WC draft candidate instead. Roll 2nd FT (FTs survive wildcard).
  CAPTAIN JACKSON (A at Ipswich), Haaland VC uncaptained at Arsenal.
  XI 4-3-3: Pickford; Konsa, Calafiori, Bogle, Van Hecke; Tavernier, Rogers,
  Mbeumo; Haaland, Barry, Jackson(C). Bench Lammens, Neto, Cherki, Robertson.
  LESSON: before a planned wildcard, only make transfers that pay THIS week.
- GW12 finals: 43+ vs ~low avg (week still strong). Tavernier 10, Robertson 11
  (bench, again), Van Hecke 7 debut, Haaland 9 (blank streak over, uncaptained);
  Jackson (C) 2 raw — captaincy switch backfired this once, logic stands.
  Bogle flag = SUSPENDED (status s).
- GW12 FINAL: 43 vs 46 (below avg; Robertson 11 + Neto 9 stranded on bench
  AGAIN — the WC/BB cure case). Season: 2 misses in 12.
- GW13 deadline corrected: Tue 1 Dec 22:30 (user's app), not 18:30.
- WC final check 1 Dec: all 5 buys OK/unflagged; buys £29.4 vs £31.8 avail
  → ~£2.4 ITB. GREEN LIT for activation tonight.
- WILDCARD DRAFT built 30 Nov (activate before Tue 1 Dec 22:30 deadline):
  SELL Bogle, Cherki, Mbeumo, Neto, Lammens. BUY Trafford 5.1, Hill 5.7,
  Ødegaard 6.7, Groß 6.4, Lewis-Potter 5.5 (~£2.6 ITB after).
  15: Pickford, Trafford; Van Hecke, Hill, Konsa, Calafiori, Robertson;
  Ødegaard, Groß, Lewis-Potter, Tavernier, Rogers; Haaland, Jackson, Barry.
  HAALAND KEPT (9 pts broke the streak; City exposure cut to him alone).
  Vuskovic (75%) and Le Fée (25%) cut from pool on flags.
  GW13 XI 4-4-2: Pickford; VH, Hill, Robertson, Konsa; Rogers, Tavernier,
  Ødegaard, Groß; Haaland (C, H v Leeds), Jackson (VC). Bench Trafford,
  Barry, Lewis-Potter, Calafiori.
- FINAL GW13 DECISION (user's call, endorsed): NO WILDCARD — 3 transfers
  for −4 instead (Lammens→Trafford, Cherki→Gibbs-White, Mbeumo→Alysson).
  Neto KEPT (H v CRY). WILDCARD HELD as December-congestion insurance,
  must still burn by 2 Jan (window GW15-18; BB GW14 unaffected; one chip
  per GW). Rejected keeping Lammens to save 4 more: ManU defence (−17 GA)
  makes Trafford's BB + rotation value worth the hit. ~£2.8 ITB.
  GW13 XI: Pickford; VH, Robertson, Konsa, Calafiori; Rogers, Tavernier,
  Alysson, Gibbs-White; Haaland(C), Jackson(VC). Bench Trafford, Neto,
  Barry, Bogle(susp). Groß dodged a third time — watchlist.
- (superseded) WILDCARD FINAL (user amendments, 1 Dec): KEPT Bogle (back from 1-game ban
  for GW14 H v IPS — BB asset; user backs Forest/Leeds runs) and chose
  GIBBS-WHITE £7.8 over Ødegaard (form 6.7, 13 pts GW12, nailed 90s, breaks
  Arsenal concentration). 4 sells: Lammens, Cherki, Mbeumo, Neto. 4 buys:
  Trafford, Gibbs-White, Groß, ALYSSON £4.9 (user-found: Villa MID, 5
  straight starts, 16-pt GW10, form 8.7, 1.2% owned — replaced Lewis-Potter
  in draft). ~£2.9 ITB.
  GW13 XI: Pickford; VH, Robertson, Konsa, Calafiori; Rogers, Tavernier,
  Alysson(H EVE), Gibbs-White; Haaland(C), Jackson(VC). Bench Trafford,
  Groß(1st sub, at BOU), Barry, Bogle(susp). Known risk: zero DEF cover
  tonight; long both sides of AVL-EVE. Old draft squad below superseded: Pickford, Trafford; Van Hecke,
  Hill, Konsa, Calafiori, Robertson; Ødegaard, Groß, Lewis-Potter, Tavernier,
  Rogers; Haaland, Jackson, Barry. ~£2.4 ITB, 2 FTs preserved.
- BENCH BOOST: GW14 (Sat 5 Dec; BOU H HUL, LEE H IPS, AVL H CRY, EVE H FUL;
  fallback GW16 if Friday flags). FREE HIT: worst week GW15-19 — likely GW15
  (Spurs at... check) or GW18. Chips die 2 Jan.
- Team-form audit 1 Dec (GW8-12): ELITE Bournemouth 18pts/+4.7, Spurs
  +5.4xGD, Leeds +5.0; GOOD Arsenal, Brentford; UNLUCKY=buy-low Brighton
  +3.5xGD on 7pts, Man City +1.6xGD on 3pts (Haaland rebound thesis);
  OVERPERFORMING=caution Everton −3.9xGD on 10pts (Pickford gravity watch);
  AVOID ManU (1pt, −5.8), Palace, Ipswich (−6.1), Fulham. Villa=Jackson
  solo show (team −0.9). Forest regression already cashed. Newcastle: Barnes
  £6.1/60pts the only near-dominator; watch, don't buy.
- GW9: Sat 31 Oct, deadline 11:00. CHE v MUN 12:30; MCI v BHA (Haaland C,
  home); Arsenal AT Liverpool Sun (Calafiori flag + Konsa — tough);
  NEW v EVE Mon. Premium mids all cold (Bruno form 0.7, Palmer 3.0) —
  that's why Saka money went to Cherki + bank.

## Current state (7 Dec)

- GW14: 37 vs 48 — 2nd straight miss. Jackson (C) blanked again (0-for-2 as
  captain; Haaland 6+9 uncaptained alongside). BB was NOT played GW14.
  (GW13 score still unrecorded — ask user.)
- User solo moves since GW13: Neto → BARNES (Newcastle £6.3 — now 75 pts,
  form 8.2, watchlist vindicated). Squad: Pickford, Trafford; Bogle,
  Calafiori, Konsa, Van Hecke, Robertson; Gibbs-White, Tavernier, Barnes,
  Rogers, Alysson; Haaland, Jackson, Barry. £3.0 ITB, 1 FT (rolling → 2).
- CHIP SCHEDULE (3 chips, 5 deadlines — binding): GW15 none; GW16 (19 Dec)
  BENCH BOOST (Haaland H HUL, Leeds pair H FUL, Tavernier H COV, Arsenal
  pair H MUN; only Spurs-at-LIV weak); GW17 WILDCARD; GW18 FREE HIT
  (17/18 swappable). All burn before 2 Jan.
- GW15 (deadline Sat 12 Dec 13:30 — corrected from user's app, NOT 17:30): NO transfers (roll FT). XI 3-4-3:
  Pickford (at BHA); VH, Robertson, Konsa; Barnes, Gibbs-White, Alysson,
  Tavernier; Haaland(C, H v CHE), Jackson, Barry. VC Barnes (at IPS).
  Bench Trafford, Calafiori, Rogers, Bogle (Anfield/Etihad travellers benched).
  Flag sweep 10 Dec: all 15 status 'a', zero flags. GW15 fixtures verified
  vs app: Pickford/Barry at BHA, Calafiori+Konsa H v BOU (= Tavernier's away
  game), Trafford+Bogle at LIV, Rogers at MCI, VH+Robertson at HUL.
  REMINDER: confirm Bench Boost chip still shows on Pick Team page (Transfers
  page only lists WC+FH — normal, BB/TC live on Pick Team screen).
- GW15 deadline-day review (12 Dec, user asked "no wildcard? I'm losing"):
  WC audit says HOLD for GW17 — only ONE clear sell (Rogers £8.1 form 2.8),
  12-13 of 15 are keepers, and ALL premium mid targets are cold (Palmer 2.8,
  Bruno 4.2, Foden 1.0, Semenyo 0.2 just back, Saka still status i 0%).
  A WC with no targets is a wasted chip. Season ledger: ~+69 vs avg overall
  but last 5 recorded weeks flat-to-negative — the bleed is captaincy
  variance + stranded bench, cured by BB GW16 + WC GW17 as scheduled.
  ACTION: 1 FT (only 1 held — Barnes buy used one) Rogers → O.DANGO
  (Brentford £6.2, form 7.2, 5 straight starts, returns 14/10 in GW12-13,
  1.6% owned; Ødegaard rejected: starts but blanking 1/2/2, form 4.8).
  Banks ~£1.9 → ~£4.9 ITB war chest for GW17 WC. Dango to bench (1st sub),
  XI/captaincy unchanged: Haaland (C) H CHE, Barnes VC at IPS.
- GW15 DEADLINE MISSED (2nd of season after GW5) — GW14 team rolled over:
  Trafford(at LIV); Bogle(at LIV), Calafiori, Robertson; Gibbs-White,
  Tavernier, Barnes, Rogers(at MCI); Haaland, Jackson(C, at COV), Barry(V,
  at BHA). Bench Pickford, Alysson, Konsa, VH. Rogers→Dango NOT made (FT
  rolls → 2 for GW16). Jackson(C) at Coventry = soft fixture, Alysson 1st
  sub = decent insurance; cost is Trafford/Bogle at Anfield + Haaland
  uncaptained H CHE.
- GW15 FINAL: 88 vs 50 — SEASON'S BEST WEEK, from the rolled-over team.
  Jackson (C) 40 (20 raw at Coventry), Trafford 11 AT ANFIELD, Rogers 10
  at MCI (sale cancelled — keep, H AVL), Alysson 13 stranded on bench.
  Season ~+109 vs avg. The missed deadline out-scored the plan.
- GW16 BENCH BOOST week — deadline Sat 19 Dec 15:00 (per app). BB confirmed
  available on Pick Team page. VAN HECKE FLAGGED in app (dataset still
  clean 14 Dec — app fresher, treat as doubtful; re-verify Fri).
  PLAN (transfers Thu/Fri after midweek, NOT earlier): both FTs =
  VH £5.2 → HILL (Bournemouth £5.9, form 7.0, 77 pts, ever-present, H COV)
  + Robertson £4.3 → MUHAREMOVIĆ (Leeds £5.3, 79 pts, ever-present, H FUL,
  3rd Leeds — legal). Kills both Anfield slots + the flag; ~£1.3 ITB after.
  WC GW17 resets squad so buys judged on this week only.
  BB XI: Trafford; Bogle, Calafiori, Konsa, Hill; Gibbs-White, Tavernier(VC),
  Barnes, Rogers; Haaland(C, H HUL — the Oct-earmarked fixture), Jackson.
  Bench (all count): Pickford, Alysson, Barry, Muharemović.
  GW16 fixtures per app: LEE trio H FUL, ARS pair H MUN, Tavernier+Hill
  H COV, Haaland H HUL, GW H EVE, Rogers H AVL, Barnes at BRE, Alysson+
  Jackson at CHE, Pickford+Barry at NFO. Final sweep + submit Fri 18 Dec.
- BB FINAL SWEEP 19 Dec 11:00: ALL 15 CLEAN (VH flag cleared — transfers
  still right: Anfield exit, not the flag, is the reason). Hill £5.8 OK,
  Muharemović £5.3 OK. GREEN LIT: VH→Hill + Robertson→Muharemović (2 FTs),
  ~£1.4 ITB after, BB ON, Haaland(C) H HUL, Tavernier(VC) H COV.
  GW15 final avg confirmed 55 (88 vs 55). Awaiting submit confirmation.
- BB SUBMITTED (screenshot 19 Dec 11:13): BB Active, transfers done.
  15: Pickford, Trafford; Bogle, Calafiori, Muharemović, Konsa, Hill;
  Gibbs-White, Tavernier(VC), Barnes, Rogers, Alysson; Haaland(C), Jackson,
  Barry. WC+FH showed 'Unavailable' = normal one-chip-per-GW lock, back
  after GW16 ends. NEXT: GW17 WILDCARD build (~£1.4 ITB, 1 FT accrues);
  map GW17 deadline + fixtures when round wraps. Then FH GW18.

- GW16 BB FINAL: 96 vs 65 — chip paid. Haaland(C) 26, Barnes 18, bench
  contributed 22 (Alysson 15, Hill 5, Pickford 1, Konsa 1). Arsenal pair
  0+1, Rogers 2, Jackson 2, Barry 2. Season ~+140 vs avg. Highest 155.
- GW17 WILDCARD (deadline Sat 26 Dec 15:00, Boxing Day) — draft built 22 Dec:
  SELL Rogers 7.7, Calafiori 5.5, Konsa 4.6, Pickford 5.5, Tavernier 6.6
  (Arsenal collapsed 3pts/5 7-12; Everton shipped 13 in 5; Tavernier faded).
  BUY Kelleher BRE GK 5.0 (ex-LIV now Brentford — verified legal),
  Ajer BRE 4.6, Hall NEW 5.2, Rudoni COV 5.1 (71pts, 4.4%), Lewis-Potter
  BRE 5.6 (3 BRE cap, all at IPS GW17). ~£5.8 ITB = January war chest
  (Saka back, Palmer/Semenyo warming). Variant: Neto 6.5 buy-back for LP.
  15: Trafford, Kelleher; Hill, Muharemović, Bogle, Ajer, Hall; Barnes,
  Gibbs-White, Alysson, Rudoni, Lewis-Potter; Haaland, Jackson, Barry.
  GW17 XI 3-4-3: Kelleher(at IPS); Ajer, Muharemović, Hill; Rudoni(H CHE),
  Alysson(H LEE), LP, Barnes(H MCI); Haaland(C, at NEW), Jackson(H LEE),
  Barry(VC, H SUN). Bench Trafford, GW(at MUN), Bogle, Hall.
  USER HAD BARRY (C) in app — advised switch to Haaland (form 8.4, 114 pts).
  Boxing Day fixtures verified via web: IPS-BRE, FUL-BHA, HUL-LIV (so
  Tzolakis rejected for Kelleher), AVL-LEE, EVE-SUN, TOT-BOU, NEW-MCI 20:00.
  ADVISED: activate WC + enter draft EARLY (tweaks stay free until deadline;
  2 deadlines already missed). Final sweep on ping ~24 Dec.
  NEXT: FH GW18 build immediately after Boxing Day — GW18 deadline likely
  28-29 Dec (festive congestion), user to confirm from app. GW19 deadline
  2 Jan = chip expiry.
- BOXING DAY 26 Dec ~morning: WC still NOT activated (app screenshots 2:31,
  1 FT, £1.2 ITB, old 15, Barry still C). GW16 avg finalized 68 (96 vs 68).
- WC REVISED on user's two catches (both verified):
  (1) 'Brentford 20pts/5' was WRONG — cup-polluted table. True league
  GW12-16: W D D W + home thrashing BY NEWCASTLE (Barnes's 18 came in that
  game) = 8pts. (2) KELLEHER SENT OFF GW16 (30 min, −4 = 1−2−3 red;
  dataset status 'a' lags suspensions) → suspended GW17, REMOVED from
  draft. (3) User: Arsenal still top — true; slump is Dec-only, so KEEP
  Konsa £4.5 as rebound exposure, CANCEL Hall buy (was weakest pick).
  LESSON: cross-check aggregate claims against player-level data (PL-only);
  a −4 keeper line = probable red card, check before buying.
  FINAL WC v2 (5 out, 5 in — Konsa re-added to sells after user asked
  'is Konsa starting?': minutes 90/0/90/0/90 = strict Saliba/White
  rotation, pattern says GW17 OFF. Nailed replacement beats coin-flip):
  Rogers→Rudoni 5.1, Pickford→Verbruggen BHA 4.9 (82pts, 90s, at FUL),
  Calafiori→Ajer 4.7, Tavernier→Lewis-Potter 5.6, Konsa→HUME SUN 4.1
  (ever-present, 14/4/8 last 3, at EVE who scored 4 in 5; alt Ajayi HUL
  4.2/73pts rejected on H-LIV fixture). ~£6.6 ITB. BRE exposure 2.
  January note: Arsenal rebound re-entry via Gabriel/White (nailed), not
  Konsa (rotation victim).
  15: Trafford, Verbruggen; Hill, Muharemović, Bogle, Ajer, Hume; Barnes,
  Gibbs-White, Alysson, Rudoni, LP; Haaland, Jackson, Barry.
  XI 3-4-3: Verbruggen; Ajer, Muharemović, Hill; Rudoni, Alysson, LP,
  Barnes; Haaland(C), Jackson, Barry(VC). Bench Trafford, GW, Bogle, Hume.
  Submit before 15:00. Awaiting confirmation + GW18 deadline date.
  Full 15 minutes-table run 26 Dec: 9 ever-present; Bogle GW13 0 =
  suspension; Ajer one rest GW15 (accepted, Kayode 4.5 alt); ALYSSON
  managed minutes (67/45/45/15/72, Emery subs him — form 8.4 justifies
  start, not a 90-min lock). Rule 2 added to repo.
- WC FINAL v3 (user negotiation, ~13:00 Boxing Day): user staged 3 moves
  WITHOUT activating WC (−8 showing!) — told to PRESS PLAY FIRST. User
  wins: PICKFORD KEPT (H SUN today; Everton trend → January watchlist);
  user's Arsenal-3-easy-games thesis accepted but J.Timber REJECTED on
  Rule 2 (90/29/90/0/15, form 2.0, 25 pts — Konsa rotation repeated at
  £6.5) → GABRIEL £8.3 (90×5, 85 pts, only nailed ARS DEF; White 0/60/
  0/90/74 and Saliba 0/90/0/90/0 also rotate). Funded by Rogers→Rudoni
  (same match today: COV v CHE, home talisman over cold traveller).
  FINAL 5: Calafiori→Ajer, Tavernier→LP, Konsa→Gabriel, Rogers→Rudoni,
  (Pickford kept; Verbruggen/Hume dropped from plan). ~£1.6 ITB.
  15: Pickford, Trafford; Bogle, Ajer, Muharemović, Gabriel, Hill; GW,
  Alysson, Barnes, Rudoni, LP; Haaland, Jackson, Barry.
  XI 3-4-3: Pickford(H SUN); Ajer, Hill, Gabriel; Rudoni, Alysson, LP,
  Barnes; Haaland(C), Jackson, Barry(VC). Bench Trafford, GW,
  Muharemović, Bogle. Deadline 15:00.
- WC FINAL v4 = SUBMITTED PLAN (user chose Package A, "Neto in for
  Rogers"): 4 moves — Calafiori→Ajer 4.7, Konsa→Gabriel 8.3,
  Tavernier→Lewis-Potter 5.6, Rogers→NETO 6.5 (side-by-side last 5,
  identical fixtures: Neto 31 pts vs Rogers 19 — buy-back at the price
  we sold; October sell-low admitted). Pickford KEPT (user call).
  Rudoni/Verbruggen/Hume dropped from plan. ~£0.2 ITB.
  FINAL 15: Pickford, Trafford; Bogle, Ajer, Muharemović, Gabriel, Hill;
  Gibbs-White, Alysson, Barnes, Neto, Lewis-Potter; Haaland, Jackson,
  Barry. XI 3-4-3: Pickford; Ajer, Hill, Gabriel; Neto, Alysson, LP,
  Barnes; Haaland(C), Jackson, Barry(VC). Bench Trafford, GW,
  Muharemović, Bogle. Awaiting submit confirmation + GW18 deadline.

- GW17 FINAL: 59 vs 60 (first sub-avg WC week; 3 misses in 17). Haaland(C)
  24 carried it; Jackson 9, Ajer 7; six players on 2. ALYSSON 0 mins +
  app flag (dataset lags again); his injury history is long (knee on
  arrival, repeated soft-tissue). Season ~+139 vs avg.
- GW18 (deadline Tue 29 Dec 22:00): FREE HIT HELD FOR GW19 (chip dies at
  GW19 deadline 2 Jan, so it burns either way; GW18 fixtures already suit
  the WC squad — Leeds trio at HUL, BRE pair at COV, Gabriel at FUL, Neto
  at IPS, Barnes H NFO, Haaland at EVE). Rudoni proposal VETOED by user
  ("bonkers") — CORRECT per the João Pedro lesson: never sell a flagged
  player pre-ruling when holding is insured (12 fit outfielders for 10
  spots). NO TRANSFER — FT rolls → 2 FTs at GW20 (FH week consumes none).
  Alysson HELD, benched. XI 4-4-2: Trafford(at HUL); Gabriel, Bogle,
  Muharemović, Hill; Barnes(VC, H NFO), Neto, LP, Gibbs-White(at NEW);
  Haaland(C, at EVE), Jackson(H LIV). Bench Pickford(H MCI), Ajer 1st
  sub, Barry, Alysson. Rudoni stays on the buy list for January (4%
  owned, no rush). Coventry TRUE last-5 (player-data rebuild): D W L D D
  = 6pts, 7-7 — mid, not the polluted 11pts/5; weakens Rudoni's team
  engine, user's veto further vindicated.
- GW18 SET (screenshot 28 Dec 11:27, pre-deadline): 5-3-2 Trafford; Hill,
  Ajer, Gabriel, Bogle(V), Muharemović; Barnes, LP, Neto; Haaland(C),
  Jackson. Bench Pickford, Alysson(flag, held), GW, Barry. Advised one
  tweak: VC Bogle→Barnes (H NFO beats DEF at HUL for insurance). Bench
  order harmless (flagged Alysson auto-skipped if absent). FH available,
  all other chips spent. NEXT: FH GW19 build when round wraps (~30 Dec);
  need GW19 deadline from app; chips expire at that deadline (2 Jan). NEXT SESSION: FH GW19 build, 30/31
  Dec — get GW19 deadline from user's app (likely 1-2 Jan); GW19 slate
  unverified (web conflicts: LEE-EVE 1 Jan; BHA-MUN/CHE-NEW/MCI-TOT or
  NFO-FUL/SUN-HUL 2 Jan). Real squad resumes GW20.

- GW19 FREE HIT (deadline Fri 1 Jan 22:30 per user's app; chip dies at
  this deadline). Fixtures verified from app: LEE-EVE, BHA-MUN, ARS-IPS,
  BRE-CRY, LIV-COV (avoid), NFO-FUL, SUN-HUL, BOU-AVL, CHE-NEW, + MCI-TOT.
  PROVISIONAL FH XI (built 28 Dec on GW14-17 data, all minutes-verified;
  resweep after GW18 midweek games REQUIRED):
  4-3-3: Trafford; Gabriel, De Cuyper (115pts, 14+10 last 2), Muharemović,
  Hume; Groß (100pts, 90×4, H MUN at last), Lewis-Potter, Anderson (City,
  90/90/82/90 — beats Enzo 65/90/77/63); Haaland (C, H TOT, form 9.0,
  126pts), Calvert-Lewin (90×4, H EVE old club), Havertz (VC, H IPS,
  pts rising 2/6/8/9). Bench: Ndoye 1st sub (H FUL insurance), Mukiele,
  cheapest GK + £4.3 body. ~£96, all 11 starters AT HOME.
  REJECTED on minutes: Eze (90/8/15/20), Madueke (69/71/74/33), Enzo.
  Clubs: LEE 3 (cap), BHA 2, ARS 2, MCI 2 — legal.
  TIMELINE: user pings Thu 31 Dec → final sweep → activate FH + enter
  Thu night → Fri 22:30 deadline with buffer. Real squad returns GW20
  with 2 FTs + January agenda (Saka return, Alysson fitness, Rudoni,
  Everton/Pickford watch).

- GW18 FINAL: 48 vs 54 (4th miss in 18). Haaland(C) 4 at EVE, Barnes 15,
  GW 9 stranded on bench, HILL 0 + flagged (44 min — GW20 agenda item).
  Alysson played a cameo (1 pt, flag clearing). Season ~+133 vs avg.
- FH FINAL SWEEP 31 Dec: DCL 75% + Ndoye 75% (16 min GW18) — BOTH OUT of
  FH. DCL → DELAP £5.3 (mins 83/67/90/90, pts 11/9/1/7, 100%, H FUL;
  Brobbey injured 0%, Nmecha form 1.4 — rejected). Ndoye dropped; Mukiele
  (90 min, H HUL) = only real sub + 3 fodder. All other 11 clean with
  full GW18 minutes (Gabriel 90, Groß 90/5, Trafford 90/6, Muharemović
  90/6, Hume 90, De Cuyper 67, LP 81, Anderson 90, Havertz 76/5,
  Haaland 90).
  FH FINAL XI 4-3-3 (all home, all 100%): Trafford; Gabriel, De Cuyper,
  Muharemović, Hume; Groß, LP, Anderson; Haaland(C, H TOT), Delap,
  Havertz(VC, H IPS). Leeds 2 after DCL exit. ~£95.
  KNOWN RISK: 48-hr turnaround = league-wide rotation; all picks are
  recent 90-min regulars; Anderson the most exposed (Maresca).
  SUBMIT Fri 1 Jan evening, deadline 22:30 — last chip, no second chance.
  GW20 AGENDA: Hill flag, Alysson fitness, 2 FTs, ~£0.1 ITB, January
  market (Saka, Rudoni, Everton/Pickford watch), new chip set arrives.
- FORM AUDIT UPDATE 1 Jan (user: "United and Palace playing better" —
  Rule-2 rebuild GW14-18): MAN UTD 9pts WLLWW, 2-0 + 2-0 last two — the
  1-Dec AVOID tag is STALE, remove it. Palace 6pts 1W3D1L = draw machine,
  not hot. BRIGHTON 11pts unbeaten with two 4-0s — FH pair reframed as
  in-form home attackers, not CS-vs-bad-team; picks stand. Brentford
  ~8pts. FH unchanged.
- 1 JAN deadline-day sweep: ALL 12 FH names CLEAN. GW18 avg finalized 56
  (48 vs 56). App confirms MCI-TOT (Haaland TOT (H)) + all FH fixtures;
  FH still unplayed at 2:23am, 2 FTs + £0.1 on real squad, Hill still
  flagged (moot under FH; GW20 item). Execution list sent: activate FH,
  build 15 (XI + Mukiele + 3 fodder), Haaland(C) H TOT, Havertz(VC),
  submit before Fri 22:30. Awaiting confirmation screenshot.

- FH FINAL v2 (user veto, endorsed): ANDERSON OUT of FH — user didn't
  buy City-mid-v-Spurs; GIBBS-WHITE KEPT instead (90s all season, 9 pts
  GW18, H FUL soft fixture vs Anderson's H TOT + Maresca risk — wins on
  every axis; Forest double with Delap). Now 9 swaps not 10.
  FINAL FH XI 4-3-3: Trafford; Gabriel, De Cuyper, Muharemović, Hume;
  Groß, Lewis-Potter, GIBBS-WHITE; Haaland(C, H TOT), Delap, Havertz(VC).
  Bench Mukiele + 3 fodder.
- FH v3 (user: "waste of £5m / only 2 Arsenal v Ipswich" — VERIFIED and
  endorsed): LEWIS-POTTER → ØDEGAARD £6.9 (mins 61/90/82/90/90, form 5.2
  = best fit Arsenal player, 87 pts — the Dec "starts but blanks" read is
  stale; Rice 3.0, Tzolis behind him). 3rd ARS legal (Gabriel, Havertz,
  Ødegaard — cap). LP was weakest starter (66-81 mins, 3+2 last two,
  H CRY draw-machine). Uses £1.2 of the £4.8.
  FH AS BUILT (screenshots 6:36/6:43, FH ACTIVE, unlimited transfers,
  £4.8 ITB): Trafford; De Cuyper, Hume, Gabriel, Muharemović, Mukiele;
  LP→Ødegaard, Groß(V), GW, Hughes, Dowell; Haaland(C), Delap, Havertz;
  Dubravka £3.8 bench GK has RED flag — told to swap for any unflagged
  cheap GK + move MUKIELE TO 1ST SUB (was last, behind fodder).
  FINAL FH XI: Trafford; Gabriel, De Cuyper, Muharemović, Hume; Groß(V),
  Ødegaard, Gibbs-White; Haaland(C), Delap, Havertz. Awaiting submit.
- FH v4 FINAL-FINAL (1 Jan morning): user's Ødegaard buy initially
  displaced MUHAREMOVIĆ not LP — corrected (Muharemović back, LP to
  bench as 1st sub). Gut checks settled by data: (a) "Everton due a
  goal / missed hatful v City" — team xG v MCI only 0.87 (trend
  0.80/1.41/0.87) = thin chances, not bad luck; Leeds pair stays.
  (b) "Swap LP + start another mid" — no affordable mid beats Delap/
  Havertz/defenders on this slate (Palmer cold+unaffordable, Tzolis =
  illegal 4th ARS, rest away at LIV/CHE/BRE); LP = ideal 1st sub
  (real starter, home fixture). NO MORE CHANGES — submit.
- FH DIALOG BUG (1 Jan screenshot): chip modal claims deadline "Tue 30
  Dec 18:30" while same screen's header says GW19 deadline Fri 1 Jan
  22:30 and Play button is active — stale pre-amendment template text.
  Advice: play chip IMMEDIATELY to make the ambiguity moot.
  CONFIRMED from dialog: SECOND FREE HIT exists for the second half;
  FH cannot be played in consecutive GWs → with FH1 in GW19, FH2 is
  usable from GW21 onward. Add to second-half chip planning (with new
  BB/TC/WC set — verify what the app shows after GW19).

## Watchlist (user-flagged + data-confirmed)

- Konsa: BOUGHT 19 Oct (user-flagged, verified 4 straight starts).
- **Forest (user-flagged 19 Oct): biggest xG underperformers** — 5 goals from
  12.2 xG, −6 GD on +1.7 xGD. Regression candidates. Defence first
  (N.Williams £5.0, Murillo £5.5 — xGA solid); attack punt Ndoye £5.5.
  Natural slot: Slater's, if Forest fixtures turn kind.
- Tavernier (Bournemouth £6.2, 42 pts, nailed): Slater-slot candidate.
- Groß (Brighton £6.1, 58 pts): right player, wrong week (Anfield GW8) —
  revisit when Brighton fixtures turn.
- GW7: TC Haaland = 39 pts (13×3 v Ipswich). Week ~76 vs 55. Season ~472 vs ~385.
- City rotation warning (manager is ENZO MARESCA, succeeded Guardiola
  29 Jun 2026 — stop writing "Pep"): Gvardiol and Semenyo benched GW7,
  Gvardiol frozen out by GW10-11. Check City team news weekly.
- Managers verified: Man City = Maresca; Chelsea = Xabi Alonso;
  Liverpool = Iraola; Man Utd = Carrick. Re-verify before attributing quotes.
- Chips left (expire GW19 deadline, 2 Jan): Bench Boost, Wildcard, Free Hit.
  4 FTs banked after GW7.

## Verified club moves (2026/27 season)

The 2025-26 data in this repo predates these transfers — don't trust its club info:

- Morgan Rogers: Aston Villa → Chelsea (summer 2026, £117m; £7.5m MID)
- Antoine Semenyo: Bournemouth → Man City (Jan 2026, £64m; £8.5m MID)
- Jan Paul van Hecke: Brighton → Spurs (18 Jun 2026, £52m; £5.2m DEF —
  reunited with De Zerbi; verified 26 Nov before purchase)
