# Paired 2024-25 V2/V3 season evidence — October 5, 2026

This continuation adds the V3 export for the same 2024-25 regular-season games as the pinned V2 export and pairs the two event by event. It changes no adapter behavior. It is factual decoding evidence and the input for a full-game differential, not an adapter parity result.

## Evidence

The V3 export comes from [shufinskiy/nba_data at revision e829d4678be1e075f99e5d41a1c5f97089be446b](https://github.com/shufinskiy/nba_data/tree/e829d4678be1e075f99e5d41a1c5f97089be446b), the same revision as the V2 export. It is stored at `tests/parity/data/nba_data/nbastatsv3_2024.tar.xz`: 8,781,060 bytes, SHA-256 `38fb8bfb43be8db3d47576600f32f25d89cc3cc05ebac77a51f4db42faf0b841`. Its git blob `7d4cd35da84aa43f677364c3e56a050038f5c850` matches the pinned tree listing; the existing V2 export's blob was rechecked against the same listing. The single member, `nbastatsv3_2024.csv`, has 606,538 rows for 1,230 games. The already pinned `loading-utils.R` contains its collector, `load_playbyplayv3`.

`tests/parity/paired-season-evidence.json` records both archives, the provenance files, a fidelity witness and the only normalizations: restore ten-character game IDs, type the V3 integer fields, and strip export padding from `actionType` and `subType`. The export's 475 rows for `0022400001` equal the separately recorded V3 JSON response exactly after normalization. Without the padding strip, one row differs.

Both exports are community CSV exports, not raw NBA JSON or a behavioral oracle. The pinned original engine remains the oracle.

## Pinned facts

`tests/parity/paired-season-2024.json` pins these results; `tests/parity/test_paired_season.py` recomputes them from the archives.

| Fact | Result |
| --- | --- |
| Games in both exports | 1,230 of 1,230 |
| Events paired by event number | 574,358 of 574,358; none unmatched on either side |
| Same period; same primary actor | 574,358 each |
| V3 steal and block rows against V2 `PLAYER2`/`PLAYER3` | 20,184 of 20,184; 11,996 of 11,996 |
| V3 labels with more than one V2 code | 0 of 188 |
| Clock | Equal for 521,771 whole-second events; V2 is the floor of V3 for all 52,587 fractional events |
| Event order | Identical in 159 games. The other 1,071 differ only inside one clock instant: 2,660 instants, 2,733 moved events, no cross-instant differences |
| V2 duplicate rows | `0022400480` events 303 and 308 appear twice, identically |

V3 lacks two facts that V2 records. V2 names the fouled player for 45,826 of 46,916 fouls; the V3 stats feed has no equivalent field. For 98 jump balls the V3 description is blank, while V2 still identifies the opposing jumper and the recipient or team. The league's live play-by-play records these facts under the same action numbers: `tools/parity/live_jump_balls.py` finds all 2,193 V2 jump balls agreeing with their live actions, 2,093 player tips and 100 team recoveries (`.parity/live-jump-balls-nba-2024.json`, SHA-256 `08b174a236782b15e3746042c6b2f7df375a41066ce6414158941d5f29f626f4`). The adapter reads them as [recorded evidence](v3-parity-contract.md).

The held-ball pattern is not new to 2025-26. In 184 cases (164 games), a jump ball is followed by a lost-ball turnover and a steal between the two jumpers; 55 occur at a later clock. In two of those, `0022400869` and `0022401094`, V3 logs a substitution between the jump ball and the turnover; no timeout is logged there in any case. In one, `0022400624`, a steal at the jump ball's clock comes just before it. V2 records the same lost-ball turnover with a stealer in all 184 cases. The original engine sees this pattern on both feeds. Its own rule covers the same-clock cases. Since October 6, 2026, the later-clock cases use the [held-ball extension](v3-parity-contract.md) wherever the original would change possession at the jump ball, and since October 7 also past substitutions logged at the jump ball's clock and after such a steal.

Same-instant reordering mostly involves substitutions, free throws, shooting fouls and rebounds.

## Decoder comparison

The tool decodes one real sample per label with the candidate's own `DecodedV3`. Before the corrections below, 156 labels matched V2, 8 differed and 24 were rejected. The decoder then produced the recorded code for all 188 labels. It now writes no V2 code, since the native event classes decide from the labels; `tools/parity/v2_codes.py` pins each label's code, the code the native classes are checked against, and `test_paired_season.py` checks it for every label and every table entry against the pinned codes. Eight table entries are absent from the paired evidence. Inbound, Personal Block and Shooting Block keep the original's own named codes and are declared as unobserved. Five labels the original does not name take their code from another season's V2 export. Two take it from the only such row: Swinging Elbows Turnover 5/34 from 2023-24 game `0022300678` event 11, and Punching (a foul) 6/8 from 2020-21 game `0022000637` event 346. Each row is pinned with its archive's hashes in `tests/parity/decoder-code-evidence.json`, beside the game's V3 recording; the 2020-21 game went to overtime, so its period-5 box score is pinned too. The ejection "First Flagrant Type 2", which V3 records in 2015-16, 2016-17 and again from 2026-27 ("Other" in between), takes 11/3 from 2015-16 game `0021500087` event 588, one of 13 such rows that season, all 11/3, as are the 15 of 2016-17. The decoder cannot load a 2015-16 game, whose other labels it does not read, so the pinned pair is checked row to row and the code with the table, and 2026-27 game `0022600091` loads with it. The short timeout, which V3 also records in 2015-16, 2016-17 and again from 2026-27, takes 9/2 from 2015-16 game `0021500002` event 555, one of 2,848 such rows that season, all 9/2, checked the same way; 2026-27 game `0022600103` loads with it. The official timeout, absent from the paired NBA 2024-25 exports, takes 9/4 from the paired WNBA 2025 exports, where all 448 are 9/4; NBA 2026-27 game `0022600264` records one at 1:58 of the 2nd quarter and loads with it. The original never reads a timeout's code. The ejection "Second Technical", likewise recorded in 2015-16, 2016-17 and 2026-27, takes 11/1 from 2015-16 game `0021500095` event 313, a coach's ejection, one of 36 such rows that season, all 11/1, as are the 35 of 2016-17, checked the same way; 2026-27 game `0022600127` loads with it. One label has no V2 row at all: the ejection "Second Flagrant Type 1", recorded by 2026-27 game `0022600105`, appears in no V2 export from 2014-15 to 2016-17 or in 2024-25, which code their ejections 0 ("No Ejection"), 1, 3 and 4, each named in the V2 text. The parser accepts it with no code, since the original never reads an ejection's code. Its evidence file, `tests/parity/unrecorded-labels.json`, keeps each export's hashes and ejection codes, which `test_paired_season.py` checks against the paired 2024-25 export.

Codes the decoder produced before the corrections:

| V3 label | Recorded V2 code (events) | Decoder |
| --- | --- | --- |
| Rebound / Normal Rebound | 4/1 (5,904) | 4/0 |
| Timeout / Regular | 9/1 (13,343) | 9/0 |
| Timeout / Coach Challenge | 9/7 (335) | 9/0 |
| Made and Missed Shot / Driving Dunk Shot | 1/9 and 2/9 (1,984) | 49 |
| Instant Replay / Overturn Ruling | 18/1 (234) | 18/5 |
| Instant Replay / Ruling Stands | 18/3 (160) | 18/6 |
| Foul / Hanging Technical | 6/13 (11) | 6/12 |

Every label rejected before the corrections has a single recorded code:

- **Replays and ejections:** Replay Center 18/7, Altercation Ruling 18/2, Ejection Other 11/4.
- **Jump balls:** coach-challenge jump ball 10/1. The `(CC) ` marker appears exactly on coach-challenge descriptions and is no longer parsed as part of a name.
- **Fouls:** Flopping 32, Bench 33, Excess Timeout Technical 25, Non-Unsportsmanlike Technical 12, Too Many Players Technical 30, blank subtype 0.
- **Turnovers:** Double Dribble 6, Discontinue Dribble 7, 5 Second Violation 9, Inbound 12, Jump Ball Violation 18, Illegal Assist 20, Palming 21, 10 Second Violaton 24, Punched Ball 33, Basket from Below 35, Illegal Screen 36, Excess Timeout 42, Too Many Players 44, blank subtype 0.

Of the differing codes, only the rebound code reaches original decisions, through `is_placeholder` and `is_real_rebound`. Original decision methods do not read timeout, replay, jump-ball or shot subtype codes, and Hanging Technical codes 12 and 13 are both technicals. Exposed event codes still differ from V2.

Among the rejected labels, a code-0 turnover is `is_no_turnover` and does not end a possession. Flopping 32 and Bench 33 are neither technicals nor personal fouls in the original.

The five historical shot aliases are not ambiguous in this season. Driving Dunk Shot is recorded as 9, not the previously retained 49; `shot-vocabulary.json` now uses the paired 9 observation, which is the same event as the mapping's V3 observation, and keeps 49 as a historical alias. Driving Layup 6, Running Jump Shot 2, Hook Shot 3 and Jump Shot 1 match the decoder. Codes 42, 45, 46, 49 and 55 remain historical observations.

## Actors outside the player roster

V3's `personId` and `teamId` equal V2's `PLAYER1_ID` and `PLAYER1_TEAM_ID` for all 574,358 paired events (pinned as `actor_teams_equal`). In both feeds, technical fouls, double technicals and ejections can name coaches, with no team, and inactive players, with their team. V2 marks 153 coach rows with no team. The original Stats event then treats a teamless person ID as the event's team. The decoder now passes those three event kinds' recorded pair through as V2 records it, with a `non_roster_actor` diagnostic. Any other event by a person outside the roster is still rejected. Since October 13, "technical fouls" means every foul the original classes as technical or double technical (V2 codes 11, 12, 13, 16, 18, 19, 25 and 30). The original never checks a roster, and its starter inference skips those fouls' actors "because a player could get a technical foul when they aren't in the game". In 2022-23, two non-unsportsmanlike technicals (code 12) name people outside the roster: inactive Dennis Schroder in `0022200140`, with the Lakers as his team, and coach Jason Kidd in `0022200421`, with no team. V2 records the same person and team for both.

## Blank jump-ball descriptions

The 100 V3 jump balls without a parseable description are exactly the 100 whose V2 `PLAYER3_ID` is a team: tips won by a team rather than a player. V3 omits both the opposing jumper and the winning team there, so these events remain rejected until separate evidence supplies them.

## Next

The [season differential](v3-season-differential.md) runs the original engine on each V2 game and the adapter on the paired V3 game.

## Reproduce

```powershell
.\.venv\Scripts\python.exe -B -m tools.parity.paired_season
.\.venv\Scripts\python.exe -B -m pytest -q -p no:cacheprovider tests/parity/test_paired_season.py
```

The tool writes `.parity/paired-season-2024.json` and prints the join and decoder summary. `--write-expected` explicitly replaces the pinned facts; it never runs automatically.
