# DK Lineup Maker — learnings log

Running notebook of what worked. `scripts/grade.py` appends auto-graded results every Tuesday (actual DK points
vs. projections, must plays, sleepers, boom players, source accuracy). Claude's research runs read this file first
and add a short "Why" note after each graded week: what the boom players had in common (salary tier, game total,
injury opening, matchup, weather, ownership), which sources were closest, and what to weight differently next time.

## Standing rules (update as evidence builds)
- Highest game total on the slate concentrates ceiling: build the core there, then get different elsewhere.
- Injury openings (starter ruled out late in the week) create the cheapest boom plays: backup RBs and WR2/WR3s.
- Cheap pass catchers on teams with 3+ receivers out are prime "game of their life" candidates.
- Defenses facing rookie/backup QBs or teams with high turnover rates are the best DST punts.
- Late news beats projections: a Sunday-morning "unlikely"/"not expected to play" (Schefter/Rapoport/Fowler) = treat the starter as OUT (mult 0-0.2) and boost the direct backup 1.08-1.15. "Hopeful"/GTD = mult ~0.5-0.65.
- Backup QB starting: boost the opposing DST (1.15+) and the opponent's lead RB (positive script); trim the backup QB's WR/TE (0.88-0.92).
- Must plays must fit one valid lineup with realistic fill-ins: validate with an ILP before publishing; 3-4 max.
- Check article dates: searches often surface prior-season pieces with the same week number (e.g. 2025 Week 5 weather, Athlon sleepers). Verify year and opponent.
- Concurrent research runs overwrite each other (last commit wins). Before uploading, re-read data/picks.json and data/overrides.json from main and merge, never blind-replace; keep per-slate entries under "slates".
- overrides.json applies to every slate (matched by name), so prior-week injury/boost notes leak into the next week's slates. Each run: drop finished-week entries and rewrite notes that cite last week's opponent; give later-week slates a stub picks entry instead of letting a stale "default" apply.
- Anytime-TD prices are a fast tiebreaker for must plays: shortest-priced RB/QB in the highest total are the floor anchors.
- Highest total is necessary but not sufficient (W5): optimal lineups mixed the top-total core with cheap QB+pass-catcher stacks from 43-48 total games and a $2,400-2,800 DST. Always surface at least one such mid-total stack and two cheap DSTs as sleepers.
- Don't fade a bell-cow RB only because props trim him a point or two (W5 Cook 26.8, Corum 16.2); fades need a role/usage reason (snap share falling, committee, injury).
- The "props" column in slate src can be badly wrong for QBs (W6 MNF: Purdy props 13.0 vs ~22 true props-implied - pass TDs apparently dropped). Recompute QB props by hand (yds*0.04 + expected pass TD*4 - INT + rush) before trusting it.
- Source accuracy (W5): Sleeper MAE 4.9 < blend 5.1 < ESPN 5.3 < CBS 5.5 < FantasyPros 6.8. When broad sources split, lean Sleeper + props; distrust a lone FantasyPros outlier.

## Week 5 (2026) — pre-game notes
- Core: Lions–Cardinals 54.5 total. Must plays Gibbs, Brissett, St. Brown, McBride.
- Sleepers/boom picks: Jameson Williams, Quinshon Judkins, Rome Odunze, Roman Wilson, Tre' Harris, Antonio Williams, Mike Gesicki, Bears DST.
- Update (Sun ~10:50 ET, merged run): per-slate picks restored for all 6 slates.
  - Main/default: must plays Gibbs, Brissett, McBride, St. Brown. Sleepers add Emanuel Wilson (Charbonnet OUT), Courtland Sutton, Bo Nix.
  - Primetime (SNF BAL@ATL + MNF BUF@LAR): must plays Bijan, Josh Allen, Puka. Sleepers Falcons DST vs Huntley, Colby Parkinson (Ferguson IR), Keon Coleman (Palmer OUT), Blake Corum, Kyle Pitts, Khalil Shakir. Fades Flowers, Henry, Ravens DST.
  - Early only: must plays Swift, Chase Brown, Maye, Braelon Allen. Afternoon/Turbo: Gibbs, Brissett, McBride (sleepers J. Williams, E. Wilson, Shaheed, Barner, Tre' Harris, Sutton).
  - Key news: Lamar OUT (Huntley starts), Charbonnet OUT, Nick Bosa OUT, Joshua Palmer OUT, Terrance Ferguson IR, DJ Moore Q.
- 11:40 ET actives: Jefferson, Jeanty, Chase, Higgins ACTIVE; Addison INACTIVE -> Hockenson added as sleeper; Gesicki and Mike Washington Jr. dropped from Early sleepers.
- Mon 10/12 (Mon-Thu slate 154520: MNF BUF@LAR 54.5 + TNF SEA@DEN 41.5): must plays Josh Allen, Kyren Williams, Puka Nacua, Keon Coleman. Core Stafford, Adams, Higbee, E. Wilson, Shakir, Dobbins. Sleepers Kincaid (high), Shaheed (high), Ty Johnson, Higbee, Sutton, Engram, Broncos DST, Kupp. Fades Corum, Parkinson, RJ Harvey, DJ Moore (Q shoulder), Darnold. News: Palmer OUT, Ed Oliver OUT, Moore Q; Charbonnet not playing W6.
- Mon 10/12 deep-research refresh (~2:30-3:15pm ET, 2 subagents, ~50 sources): Classic 154520 must plays Allen, Puka, Kyren (proj trimmed 20.3->18.5 on props), Coleman. Sleepers now Broncos DST (high), Parkinson (returns; was a fade), Kincaid, Barner, Ty Johnson, Engram, Sutton, Holani, Shaheed, Dortch (only if Moore OUT); Higbee/Kupp out of sleepers. New fades Cook (0.9), Waddle (0.75), Nix (proj 12.8), Harvey (0.65). Moore mult 0.45 (~50/50, sources split). TNF line moved to SEA -3 / 40.5. Showdown 154488: CPT Allen + Puka + Kyren ($38,900), core Stafford/Coleman/Mevis/Adams, sleepers Parkinson, Ty Johnson, Bills DST, Knox, Dortch; fades Cook, Corum, Rams DST, Moore, Shakir. Lesson: props-implied pts (SBD/Covers) disagreed most with ESPN/CBS on Higbee, Adams, Kyren; subagent research also surfaced dubious claims (e.g. retired players) - cross-check before using.
- Mon 10/12 Final inactives (6:58pm ET, MNF BUF@LAR): DJ Moore INACTIVE (shoulder; CBS/Rotowire), Palmer + Ed Oliver OUT; Parkinson active. Benefited: Keon Coleman (1.1, de facto WR1), Greg Dortch (proj 5, WR3 snaps), Knox/Kincaid (more 12 personnel), Shakir; rookie Skyler Bell active for debut (Showdown $200 punt). No must-play changes.
- Tue 10/13 (W6 Main 154941, early): sleepers Germie Bernard, Keon Coleman (high), Higbee, Kendre Miller, Kendrick Bourne, Michael Mayer, Kalif Raymond, Hunter Henry, Ravens DST. Site change: "Max points" now keeps Claude's sleepers in (sleepers slider; 0 = pure max), still capped at $50,000.

## Week 5 results (auto-graded 2026-10-13T12:50+00:00)
- Max-points lineup: projected 149.2, scored 173.6 (hindsight optimal 284.8)
- sleepers: Broncos 12.0 (3.75x), AJ Barner 5.0 (1.56x), Evan Engram 9.5 (3.39x), Courtland Sutton 9.8 (2.13x), George Holani 6.1 (1.36x), Rashid Shaheed 4.3 (1.07x)
- Boom players: Isaiah Likely $4300 32.4 pts (proj 12.59), 49ers $2400 18.0 pts (proj 5.21), Drake Maye $6300 42.46 pts (proj 19.05), Packers $2700 18.0 pts (proj 4.69), DeMario Douglas $3500 22.5 pts (proj 7.02), Jameis Winston $4800 29.74 pts (proj 13.51), Jaylen Warren $6700 39.8 pts (proj 20.41), Jets $2700 16.0 pts (proj 7.55), Jayden Daniels $6000 35.26 pts (proj 19.16), Kyle Williams $3100 18.1 pts (proj 4.04)
- Source MAE so far: numberfire 1.455, dff 2.36, props 3.052, sleeper 4.907, blend 5.121, espn 5.287, cbs 5.485, dkavg 5.959, fantasypros 6.828

### Why (Week 5, written Thu 10/15)
- Boom players had three shapes: (1) cheap QB-led stacks in MID-total games, not the slate's top total: NE (Maye $6300 42.5 + Douglas $3500 22.5 + K. Williams $3100 18.1), NYG (Winston $4800 29.7 + Likely $4300 32.4 + Nabers $6300 32.1), PIT (Warren $6700 39.8 + Freiermuth $3900 21.5), GB (Love 28.3 + Watson 35.3). (2) Cheap DSTs at $2,400-2,700 (49ers 18, Packers 18, Jets 16) - three of the top-8 value plays. (3) Backup QB / injury-opening pass catchers (Winston starting, Likely and Douglas filling vacated targets).
- Our top-total core (DET-ARI 54.5: Gibbs 40.7, Brissett 26.3, McBride 21.6) did hit, but every optimal lineup also needed 2+ players from the NE/NYG/PIT/GB mid-tier games we barely touched. Max-points lineup scored 173.6 on Main vs 284.8 optimal; Sun-Mon 181.8 vs 284.9.
- Must plays: Allen 34.5, Puka 40.7, Kyren 19.6 good; Coleman 7.7 (WR1-by-injury on an elite offense still only got volume, no TD). Fades: Waddle 4.8, Harvey 0.7, Nix 8.9 all correct; Cook (26.8) and Corum (16.2) fades were wrong - props trimmed RBs whose TD equity was underpriced.
- Sleepers: Broncos DST 12 (3.75x), Engram 9.5, Ty Johnson 11.2, Sutton 9.8 paid; Parkinson 1.3, Kincaid 3.7, Dortch 0, Bell 0 failed (backup TEs/WR4s in crowded rooms are not "injury openings").
- Weight differently: (a) name 1-2 mid-total (43-48) QB stacks per slate as sleepers, especially a QB <= $6,300 with a TE/WR3 under $4,000; (b) always list 2 cheap DSTs ($2,400-2,800) facing turnover-prone/backup QBs; (c) don't fade a workhorse RB on a modest props trim alone (Cook); (d) among the broad sources Sleeper (MAE 4.9) beat ESPN 5.3/CBS 5.5/FantasyPros 6.8 - when they disagree, lean toward Sleeper/props.

## Week 6 (2026) — Thursday game-day notes (Thu 10/15, ~11:45am ET; 14 per-game research agents, 15-31 sources each, 88 distinct sites in picks.json)
- Thu-Mon Classic 154940 (all 14 games): must plays Puka Nacua, Jordan Love, Kyren Williams, George Kittle (ILP max 151.8 at $49,900). Core Allen, Bowers, Bijan, London, JSN, K. Walker, Evans, Lamb, Stevenson, Likely. Sleepers Pickens (high), Swift (high), Brandin Cooks (high), Chiefs DST (high), Winston (mid-total stack), Darius Cooper, Chism, Marvin Harrison Jr. (HOU debut), Bo Melton, Jalen Royals. Fades Watson, DeVonta Smith, Irving, Lamar (GTD), Daniel Jones, Rodgers (wind), Kamara, Waddle.
- SEA@DEN Showdown 154947: CPT JSN + Emanuel Wilson + Seahawks DST ($32,000); core Darnold, Nix, Myers, Lutz, Kupp; sleepers Engram, Franklin, RJ Harvey, Barner, Broncos DST; fades Waddle, Dobbins, Sutton, Shaheed, Holani.
- Prelim (Wed practice) entries also written for Main 154941 (Puka, Kyren, Likely), Sun-Mon 154943 (same as Thu-Mon) and Early 154942 (Bijan, London, Stevenson, Likely); Sunday run must refresh.
- Key news: JSN no game status (full Wed; our "Q" was stale), Surtain/Hufanga OUT; Mayfield DNP thumb -> Jalon Daniels; Dart IR season -> Winston; MHJ traded ARI->HOU; Murray on MIN (Brissett); Deebo OUT to W9; Montgomery, Breece Hall, Henderson, Tre' Harris, Thornton, Shipley out; Sweat suspended; GTDs Lamar (0.55), Barkley (0.5), DJ Moore (0.45), Diggs (0.7), Monangai (0.1), Rice (0.2), McConkey (0.8), Sadiq (0.55); PIT@TB wind 15-21 mph gusts ~30.
- Process note: all 14 subagents hit the shared ~200-search-per-turn WebSearch cap; fewer, deeper agents (or staggering) would leave room for Thursday-afternoon practice reports.

## Week 6 (2026) — Sunday game-day notes (Sun 10/18, ~11:00-11:40am ET; 12 per-game research agents, 21-27 sources each = ~278 source visits, ~100 distinct sites)
- Main 154941: must plays Bijan Robinson, Puka Nacua, Josh Allen (ILP max ~147 at $50,000). Core Kyren, Walker, London, Bowers, Nabers, Likely, Worthy, McMillan, Stafford, Huntley, Panthers DST. Sleepers A.J. Brown (high), Coker (high), Bucky Irving (high), Najee Harris, McLaughlin (high), Winston (mid-total stack), Carnell Tate (high), Concepcion, McBride, Panthers DST (high), Jets DST. Fades Swift, Skattebo, Pierce, Pollard, Freiermuth, Adams, M. Washington, Chism.
- Sun-Mon 154943: same must plays; adds Love/CMC/Kittle core, Pickens + Rachaad White sleepers; fades Evans (DNP all week), Golden.
- Early 154942: Bijan, London, Maye. Afternoon 154944: Allen, Puka, Walker, Kyren. Turbo 154945: Allen, Walker, Bowers. Primetime 154946: Love, McCaffrey, Kittle.
- Showdown captains: CHI@ATL Bijan; NYJ@NE Maye; CAR@PHI Hubbard; PIT@TB Warren; NO@NYG Nabers; BAL@CLE Henry; TEN@IND J. Taylor; ARI@LAR Puka; BUF@LV Allen; LAC@KC Walker; DAL@GB Love; WAS@SF McCaffrey.
- Key news: Lamar OUT (Huntley), Hurts OUT (McKee) + Barkley OUT, Mayfield OUT (Jalon Daniels), Jeremiyah Love OUT, Monangai/Breece Hall/Rice/Croskey-Merritt OUT, Sean Tucker not expected; Judkins INACTIVE (DraftSharks 11:29am) -> McLaughlin proj 10; A.J. Brown + Omar Cooper off IR; DeVonta Smith/McConkey/Q. Johnston/Nailor/Concepcion/Ty Johnson cleared; Najee to start over Skattebo (Fowler); GTDs Tyler Warren (0.6), DJ Moore (0.45), Freiermuth (0.85), Evans (0.78, MNF), Diggs. Lines: CHI@ATL total 47.5->51.5, ARI@LAR 46.5->51.5, LAC@KC 46->41.5 (KC -2.5 -> -7.5), PIT@TB 45.5->38.5 (Mayfield). PIT@TB wind NE 15, gusts ~24.
- Process notes: 12 agents with a ~12-WebSearch budget each did NOT hit the shared search cap (vs 14 uncapped agents on Thu) - lean on ESPN summary/core APIs (injuries + DK props with open/current lines) and Sleeper stats API for usage. Subagent timestamps can be wrong; verify late news yourself (Judkins). Prior-run "Thursday" overrides were stale for ~40 players (DeVonta Smith 0.35 -> playing; Nailor 0.4 -> cleared; Slayton released) - Sunday runs must rewrite every note, not patch.
- Final inactives (Sun 10/18 ~11:55am ET, 1pm games): Tyler Warren INACTIVE (groin GTD -> out) -> Josh Downs 1.1, Keenan Allen/Treadwell up, Mo Alie-Cox TE1 punt (proj 4.6); Nick Singleton (coach's decision) + Kylen Granson inactive -> Spears clear RB2; Sean Tucker inactive. Active: Caleb Williams, A.J. Brown, TreVeyon Henderson, Olave, Kamara, Freiermuth, Dowdle, Sadiq, Trevor Etienne (debut). No must-play changes. ESPN game-summary injuries cap at 5/team - use CBS live tracker + team inactives posts for full lists.
- Final inactives (primetime, Sun 10/18 ~6:58pm ET, SNF DAL@GB): no skill-position starters inactive; only Emari Demercado (DAL RB3) + GB LG Aaron Banks, CB St-Juste, OL Burton/Jennings; DAL Overshown, Durant, Shelton. Savion Williams active off IR (Bo Melton 1.15 -> 1.05); Lamb restored to 1.0 (no limits). No must-play/captain changes.

## Week 6 (2026) — Monday game-day notes (Mon 10/19, ~11:30am CT; 4 research agents: WAS@SF injuries, WAS@SF props/DFS, NE@CHI, league W7 injury sweep; 22-27 sources each, ~98 source visits, 101 sites in picks.json)
- Mon-Thu Classic 154981 (MNF WAS@SF + TNF NE@CHI): must plays McCaffrey, Purdy, Kittle, A.J. Brown (ILP max 131.9 at $49,700 incl. Swift, R. White, Odunze, Douglas, Bears DST). Core Swift, R. White, Douglas, Odunze, Daniels, Maye, Caleb, Loveland, McLaurin, Bears DST. Sleepers Cooks (high), Kiner (high), Bears DST (high), Chism, A. Williams, Cowing, Ekeler, K. Williams, Raridon, Patriots DST. Fades Diggs, Evans, Stevenson, Henderson, Doubs, Commanders DST.
- WAS@SF Showdown 154960: CPT Purdy + McCaffrey + Kittle ($36,200; ILP 98.8). Core Daniels, R. White, Pineiro, McLaurin. Sleepers Cooks (high), Cowing, A. Williams, Ekeler, Juszczyk. Fades Diggs, Commanders DST, Kaelon Black.
- Key news: WAS@SF total 52.5->51.5 (SF -7.5, TT 29.5/21.5); Evans Q (DNP all week; props posted but cut 78.5->63.5 yds) proj 11 (~75% x 14.5); Diggs Q (pregame workout; no Kalshi markets) proj 5.3; Kirk + McNichols IR-activation candidates Mon PM. TNF: Doubs shoulder (Sleeper Out) 0.25, Monangai OUT, NE OL (Moses, Vera-Tucker, B. Brown) hurt, Kiner hot hand (5 RZ carries). CHI -3/49.5 (opened -1.5/47.5).
- W7 carry-forward overrides (Sunday run must refresh): Hurts IR (lung clots), Lamar/Mayfield/Barkley 0.4, Love/Rice/Warren/Bateman/Mooney 0.5, Jacobs back from exempt list 0.85 (Lloyd/Strong 0.7), NYG QB Winston vs McCarthy TBD (0.6 each). Dropped ~150 stale W6 entries.
- Final inactives (primetime, Mon 10/19 ~6:58pm ET, MNF WAS@SF): Evans + Diggs both ACTIVE, no limits reported (Evans proj 11 -> 13, Diggs 5.3 -> 8.5; A. Williams 7 -> 5.8, Burks 5 -> 4). Kirk ruled out (stays IR); Deebo, Bosa, Sigle, Wallow, Rourke (SF) and Omenihu, Mariota, Moreau, Yiadom (WAS) inactive. McNichols activated (RB3), Juszczyk active. Total back to 52.5. Showdown: A. Williams sleeper swapped for Evans (CPT/FLEX leverage). No must-play changes. Props intact for both Q WRs = good early tell that they'd play.

## Week 6 results (auto-graded 2026-10-20T17:20+00:00)
- Max-points lineup: projected 147.9, scored 116.0 (hindsight optimal 236.3)
- mustPlays: A.J. Brown 5.7 (0.93x)
- sleepers: Corey Kiner 5.7 (1.27x), Efton Chism III 0.0 (0.0x), Kyle Williams 2.2 (0.65x), Eli Raridon 2.1 (0.75x), Bears 7.0 (2.59x), Patriots 6.0 (1.71x)
- Boom players: Titans $2300 21.0 pts (proj 4.72), Tommy Tremble $2700 20.6 pts (proj 4.03), Omar Cooper Jr. $3800 25.3 pts (proj 6.0), Germie Bernard $4000 25.7 pts (proj 9.94), Kyle Pitts Sr. $3700 23.0 pts (proj 8.03), Josh Cuevas $2500 14.4 pts (proj 2.5), Tre Tucker $4700 26.7 pts (proj 10.02), Michael Mayer $3200 16.5 pts (proj 7.42), Jahan Dotson $3500 17.7 pts (proj 5.71), Isaiah Likely $4800 23.9 pts (proj 13.42)
- Source MAE so far: dff 4.71, sleeper 4.877, blend 4.893, espn 5.033, numberfire 5.103, fantasypros 5.182, cbs 5.261, props 5.321, dkavg 5.506

## Week 7 results (auto-graded 2026-10-27T18:06+00:00)
- Max-points lineup: projected 141.8, scored 110.2 (hindsight optimal 260.7)
- Boom players: Buccaneers $2200 23.0 pts (proj 5.68), Mason Taylor $2800 25.2 pts (proj 5.11), Tony Pollard $5300 39.5 pts (proj 11.88), Davis Allen $2500 18.0 pts (proj 3.03), Omar Cooper Jr. $4100 25.5 pts (proj 9.02), KC Concepcion Jr. $4400 26.2 pts (proj 9.44), Malik Willis $4700 26.02 pts (proj 14.87), Bo Nix $5000 26.28 pts (proj 17.02), Caleb Douglas $4000 21.0 pts (proj 7.31), Falcons $2200 11.0 pts (proj 4.76)
- Source MAE so far: dff 4.709, sleeper 4.852, blend 4.866, espn 4.995, fantasypros 5.061, props 5.243, cbs 5.253, numberfire 5.271, dkavg 5.351

## Week 8 results (auto-graded 2026-11-03T19:37+00:00)
- Max-points lineup: projected 142.3, scored 124.5 (hindsight optimal 301.4)
- mustPlays: A.J. Brown None (0.0x)
- sleepers: Corey Kiner 3.8 (0.95x), Efton Chism III 7.7 (2.26x), Kyle Williams 11.3 (3.42x), Eli Raridon 1.5 (0.45x), Patriots 8.0 (2.22x)
- Boom players: Tyler Allgeier $4900 39.1 pts (proj 7.19), Adonai Mitchell $4000 30.2 pts (proj 0.0), Cam Ward $4600 30.26 pts (proj 12.72), Harold Fannin Jr. $4200 27.4 pts (proj 9.59), Joe Burrow $7000 45.48 pts (proj 23.59), Buccaneers $2900 18.0 pts (proj 6.31), Tee Higgins $6700 40.5 pts (proj 17.21), Chimere Dike $3000 18.1 pts (proj 3.08), Emmett Johnson $4800 28.3 pts (proj 4.47), Gunnar Helm $2500 14.6 pts (proj 5.44)
- Source MAE so far: dff 4.843, blend 4.883, sleeper 4.898, espn 5.042, fantasypros 5.084, cbs 5.249, props 5.34, numberfire 5.344, dkavg 5.356

## Week 9 results (auto-graded 2026-11-10T19:51+00:00)
- Max-points lineup: projected 141.7, scored 128.4 (hindsight optimal 266.9)
- mustPlays: Christian McCaffrey 22.7 (2.84x), Brock Purdy 26.28 (3.86x), George Kittle 9.8 (1.63x), A.J. Brown None (0.0x)
- sleepers: Brandin Cooks 4.5 (1.15x), Corey Kiner 11.5 (2.8x), Efton Chism III 15.9 (4.42x), Antonio Williams 5.5 (1.34x), Jacob Cowing 1.5 (0.42x), Austin Ekeler 5.4 (1.23x), Kyle Williams 0.0 (0.0x), Eli Raridon 8.2 (2.34x), Patriots -1.0 (-0.32x)
- Boom players: Kayshon Boutte $3400 31.5 pts (proj 4.65), Darren Waller $3300 23.0 pts (proj 6.02), Tank Dell $3500 23.5 pts (proj 4.33), C.J. Stroud $5900 39.36 pts (proj 18.2), Jordan Love $6300 39.18 pts (proj 18.28), Shedeur Sanders $4000 22.68 pts (proj 14.77), Jordan Watkins $3300 18.6 pts (proj 2.8), Van Jefferson $3000 16.8 pts (proj 2.05), Matthew Golden $7000 35.4 pts (proj 16.29), Packers $2400 12.0 pts (proj 6.46)
- Source MAE so far: dff 4.739, blend 4.808, sleeper 4.847, espn 4.968, fantasypros 4.988, cbs 5.176, dkavg 5.265, numberfire 5.302, props 5.311

## Week 10 results (auto-graded 2026-11-17T21:05+00:00)
- Max-points lineup: projected 137.0, scored 164.2 (hindsight optimal 294.2)
- mustPlays: Christian McCaffrey 49.3 (5.8x), Brock Purdy 34.66 (4.95x), George Kittle 13.4 (2.06x)
- sleepers: Brandin Cooks None (0.0x), Jacob Cowing 0.0 (0.0x)
- Boom players: Emmett Johnson $4700 38.1 pts (proj 13.36), George Pickens $6300 46.5 pts (proj 13.54), Vikings $2800 18.0 pts (proj 7.32), Patrick Mahomes $6000 38.42 pts (proj 19.46), Dak Prescott $6400 38.42 pts (proj 19.71), Christian McCaffrey $8500 49.3 pts (proj 21.5), Myles Price $3000 16.1 pts (proj 3.92), Gavin Bartholomew $2500 12.6 pts (proj 4.32), Parker Washington $6200 31.2 pts (proj 15.38), Deshaun Watson $5100 25.38 pts (proj 15.42)
- Source MAE so far: blend 4.885, sleeper 4.893, dff 4.929, espn 4.998, fantasypros 5.023, cbs 5.209, dkavg 5.32, numberfire 5.381, props 5.385

## Week 11 results (auto-graded 2026-11-24T22:36+00:00)
- Max-points lineup: projected 143.9, scored 159.8 (hindsight optimal 249.9)
- sleepers: Bears 16.0 (4.32x)
- Boom players: Ted Hurst III $3000 22.6 pts (proj 2.95), Mitchell Evans $2500 15.4 pts (proj 3.18), Jonah Coleman $6300 37.9 pts (proj 17.83), Dak Prescott $6700 38.9 pts (proj 23.5), Sterling Shepard $3000 16.4 pts (proj 0.27), Travis Kelce $4700 25.4 pts (proj 11.97), Ashton Jeanty $5500 27.9 pts (proj 12.87), Fernando Mendoza $5000 23.88 pts (proj 12.9), Rashod Bateman $3200 14.7 pts (proj 3.01), Emmett Johnson $6000 27.3 pts (proj 21.0)
- Source MAE so far: sleeper 4.828, blend 4.844, dff 4.937, espn 4.938, fantasypros 4.979, cbs 5.134, dkavg 5.248, props 5.257, numberfire 5.295

## Week 12 results (auto-graded 2026-12-02T10:59+00:00)
- Max-points lineup: projected 138.9, scored 157.7 (hindsight optimal 250.6)
- mustPlays: Christian McCaffrey 19.1 (2.22x), Brock Purdy None (0.0x), George Kittle 13.5 (2.08x), A.J. Brown 0.0 (0.0x)
- sleepers: Brandin Cooks 0.0 (0.0x), Corey Kiner 2.8 (0.57x), Efton Chism III 0.0 (0.0x), Antonio Williams 7.2 (1.67x), Jacob Cowing 0.0 (0.0x), Austin Ekeler 5.9 (1.28x), Kyle Williams 0.0 (0.0x), Eli Raridon 9.9 (3.3x), Patriots 12.0 (4.44x)
- Boom players: Rhamondre Stevenson $5900 45.0 pts (proj 11.56), Malachi Fields $3800 27.0 pts (proj 6.91), Greg Dulcich $2900 17.8 pts (proj 7.09), Commanders $3200 18.0 pts (proj 6.93), Jonathan Taylor $6900 35.9 pts (proj 16.34), Vikings $3500 18.0 pts (proj 8.88), 49ers $3000 14.0 pts (proj 6.59), Mac Jones $4000 17.8 pts (proj 11.26), Patriots $2700 12.0 pts (proj 7.27), Carnell Tate $5700 25.1 pts (proj 12.38)
- Source MAE so far: sleeper 4.802, blend 4.834, espn 4.932, fantasypros 4.998, dff 5.048, cbs 5.145, dkavg 5.233, numberfire 5.262, props 5.272

## Week 13 results (auto-graded 2026-12-08T23:38+00:00)
- Max-points lineup: projected 140.4, scored 97.2 (hindsight optimal 260.6)
- mustPlays: Christian McCaffrey 24.8 (2.82x), Brock Purdy 32.32 (4.68x), George Kittle 14.8 (2.35x)
- sleepers: Brandin Cooks 0.0 (0.0x), Corey Kiner 1.6 (0.34x), Efton Chism III 0.0 (0.0x), Antonio Williams None (0.0x), Jacob Cowing 0.0 (0.0x), Austin Ekeler 5.2 (1.27x), Kyle Williams 0.0 (0.0x), Eli Raridon 14.1 (5.04x), Bears 12.0 (4.29x), Patriots 2.0 (0.95x)
- Boom players: Reggie Virgil $3000 28.4 pts (proj 2.11), Pat Bryant $3900 34.5 pts (proj 7.77), Harrison Wallace III $3300 24.4 pts (proj 5.81), Kedon Slovis $4100 26.36 pts (proj 10.29), Rome Odunze $5200 32.9 pts (proj 12.88), Carnell Tate $6000 33.7 pts (proj 13.02), Darnell Mooney $3000 16.6 pts (proj 2.66), Justin Jefferson $8100 43.9 pts (proj 18.51), Keenan Allen $4300 22.9 pts (proj 8.76), Marcus Mariota $4000 20.5 pts (proj 0.0)
- Source MAE so far: sleeper 4.783, blend 4.819, espn 4.896, fantasypros 4.961, cbs 5.103, dff 5.109, dkavg 5.217, props 5.251, numberfire 5.303
