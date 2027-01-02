# Rejected and Superseded Approaches

These experiments are kept so failed ideas are not rediscovered and mistaken
for records.  Candidates that still need live-game verification remain in
[SOLUTIONS_TO_TRY.md](SOLUTIONS_TO_TRY.md).

**Reading note (2026-10-23):** entries written before 2026-10-19 call the
displayed speed asynchronous wall time.  It is not: the game counts a fixed
16 ms per tick and shows the truncated mean over the winning rounds of the
25-round check it plays after a visible win.  Where an entry says a change
cost wall time, read that it cost game ticks the model's timeline did not
count; the live results themselves stand.

**Reading note (2026-10-26):** model figures quoted before this date for
programs that hand a cube from one worker to another (the Budget Brigade
relays, and the Shred Lines and Fill the Floor walks whose gives or
takes can find a worker) come from a model that threw the cube without
the meeting the game holds first.  In the game the giver or taker waits
until its partner stands idle, stopping a busy one at its next command,
walks up beside it if it must, and only then is the cube thrown; the
model does the same since 2026-10-26.  Every verdict below that was
re-measured with it stands, and the entries whose figures moved quote
the new ones.

- Y24 size 3: emulator false positive; real handoff semantics do not sustain it.
- Y15 size-5 give-first ordering: 300/300, but average and worst-case timing
  were slightly worse than the then-preferred pickup-first ordering on the
  same seeds (191.4 vs 190.9 average; 387 vs 378 worst).  That pickup-first
  event-gated program was itself later refuted paste-verbatim in the live game.
- Y15 symmetric size-5 gate `(shredder and holding) or north-cube`: 300/300,
  but much slower than the then-preferred empty-worker gate (265.5 average,
  727 worst).  The empty-worker form was later refuted live too, so neither
  one-IF family is retained.
- Y15 community inner-guard deletion (size 6→5): removing only the inner
  `if nw == datacube or s == shredder` around `pickup nw` looked state-neutral
  because every newly attempted pickup points at a known non-cube, but it
  failed 0/20 fixed-order worlds while abfipes12's size-6 control won the
  identical 20/20 (59,848.7 frames, 5,031.4 items).  Failed-pickup timing is
  load-bearing on Shred Lines; no shuffled test was run.  (Re-measured
  2026-10-26, with the game's hand-off: 11/200 plain and 5/200
  shuffled, against the six's 152/200 and 91/200, still far below the
  win-rate floor; 2026-10-31, with the approach square: 12/200 and 6/200,
  against the six's 142/200 and 93/200; 2026-11-02, with the list draw:
  9/200 and 10/200, against the six's 146/200 and 77/200; 2026-11-03,
  with the bodies' paths: 7/200 and 11/200, against the six's 147/200
  and 76/200; 2026-11-06, with the walks' timing: 8/200 and 11/200,
  against the six's 146/200 and 75/200.)  (2026-12-26: abfipes12 had
  published this very program. It has a row in the table under 50
  percent now; it wins 42 of 1,000 runs.)
- Y16 size-4 random `step s,e` route: a finite three-cube path exists, but two
  buffered witness batches timed out without yielding a result and the static
  route probability is too low for a practical live test.  Retain as theory,
  not as a queue entry.
- Y10 random-walk size 2: 0/100 capped emulator wins; any winning path is too
  rare to justify live-game queue space without stronger evidence.
- Y10 speed size-32 branch fusion: it still wins, but takes 867 model frames
  versus the incumbent's 790 and is therefore not a speed-record tie-break.
- Y07 deterministic size-9 pickup linearization: it wins, but adds a 93-frame
  invalid-pickup bubble and slows modelled speed from 4 to 5.  The then-leading
  error-free size-11 candidate was later refuted live as timing-sensitive, so
  neither candidate is retained.
- Y12 speed size-16 random final-direction fusion: 0/100 while the incumbent
  was 100/100 in 197 frames; endpoint motion changes later branch entrants.
- Y13 size 6 (drop into a gap, then re-pick the cube to its west), withdrawn
  untested 2026-10-16: it never fills the gaps.  It moves each one to the
  west end of its row and keeps the end cube in hand, and the level only
  completes when every row is whole and every hand empty.  0/200 plain and
  0/200 shuffled once the model grades whole rows and hands; it had read
  806/1000 while the model graded only the span between a row's outermost
  cubes.
- Y14 pickup-first size 4: the existing live size-4 and this permutation both
  retain the cube-less worker's failed pickup/give path.  There is no
  action-animation saving to gain, and the corrected emulator makes them exactly tied
  at 97 frames even though it misreports the incumbent's live timing.  It is
  therefore expected to retain the live score of 4, not challenge speed 2.
  (Since 2026-10-26 the model times both at that live 4 s, 265 frames
  each: the cube-less worker's empty-handed give feeds it to the
  shredder, and the room, which waits for every worker still in it to
  finish, waits until the shredder has taken it.)
- Y18 random-fan size 4: 0/100 capped emulator wins; the workers do not fan out
  to ten unique shredders reliably enough to retain as a live candidate.
- Y22 speed size 6 (the Solutions50+ row, demoted 2026-10-19): the
  corrected model, which deals Number Royale's ten contest numbers all
  different and grades the room the way the game does, wins it 419/1000
  plain and 419/1000 shuffled, below the 50% bar.  Among the <50% rows
  nezhi's size-4 program wins the same 419/1000 at the same model speed
  and is listed at the better speed (1 against 2), so the six is
  dominated: its row and file go.  (Its 7-to-6 cut, below, stands as
  the cut it was.)
- Y22 public size 4: its header says 86 failures out of 150, which is 42.7%
  success rather than the claimed 57.3%; current emulator is 48/100.  It ties
  the existing LowPercent size-4 program while being far slower, so it is
  dominated rather than a Solutions50+ candidate.  (It has a row in the
  table of 50 to 99 percent since 2026-12-22: its author counts 60 wins
  in 100 now, and the present model wins 1,536 of 3,000.)
- Y22 synthesized size-3 `step all; pickup c,w; jump` program: 29/1,200 wins
  (2.4%) at 116 seconds average.  It ties the retained survivor program's size
  3 but is dominated by that candidate's 84/1,000 wins and 14.4-second average.
- Y23 speed size-8 deletion of the west branch's immediate `jump a`: 100/100
  wins, but average completion worsens from 1,059.0 to 1,382.3 frames and from
  modelled speed 17.5 to 22.7.  It is also larger than the current size-6
  endpoint, so it improves neither record.
- Y23 if/else priority loop at canonical size 7 (emulator size 6): correct but
  dominated.  Against the promoted size-8 speed row on the same 100 fixed-order
  worlds, both won 100/100, but the rewrite regressed average frames
  1,091.0→1,408.2, modelled speed 17.9→23.0 (range 12–22→15–28), and item
  actions 491.3→646.1.  It therefore challenges neither the 8/15–17 speed row
  nor the canonical size-6/23–25 size row.
- Y25 unconditional-give size 8: it completed correctly at canonical size 8,
  but averaged 134 seconds live versus 130 seconds for the correct size-9
  incumbent.  The level's size-row best is 5, so it improves neither record
  and is dominated.
- Y25 external persistent-loop reduction: the source program is 32 commands at
  129 seconds and the proposed unconditional-tail form is about 30 commands at
  the same speed.  Both are dominated by the local size-9/live-129 endpoint,
  and neither challenges the size-5 row.
- Y26 size 6: invalid for the split-50 goal; the old model ignored that rule.
- Y26 size-5 ordered take/give fusion: three distinct routing predicates each
  failed 0/100 at the 1,400-second cap; the mechanism stalls the feeder chain.
- Y20 speed size-36 ordered-pickup fusion: 0/1 while the incumbent won; the
  removed full-hands pickup error was a required synchronization delay.
- Y30 speed first branch-terminal `end` deletion: 0/1 at the real cutoff;
  without it that worker falls into the common-tail work before the exact fill
  goal is complete.
- Y30 eight-sided take size 4 (queued 2026-09-14 at 925/1000), withdrawn
  2026-10-18 -- NEVER PASTE IT.  The game cannot handle a take, give,
  pickup or set whose direction list gathers six or more things (walls,
  holes and cubes all count): it faults.  Beside the printer this
  eight-square `takefrom` gathers that many in every run within about
  2 s.  The model had no such limit, which is how it scored the program.
  (Decoded exactly on 2026-10-19 and modelled since 2026-10-23: a
  direction list holds five things, and a wall, hole or floor cube met
  after the fifth overruns it; a take survives one overrun only with a
  printer among the five, and a second always crashes.  The model now
  crashes this take in every world, so the withdrawal stands.)
- Y06 monotone low-percent size 3 (parked, 3/10,000), withdrawn
  2026-10-18 for the same reason: its eight-square pickup list can gather
  six or more things in the maze.  (Under the rule decoded on 2026-10-19
  a pickup survives one overrun unless its first thing is a machine, but
  a second crashes; at 3/10,000 the program is far below the win-rate
  floor anyway, so it stays withdrawn.)
- Y62 list-merge speed tie-break size 213 (queued 2026-10-18), withdrawn
  the same day under the jitter rule: over 1000 worlds on the corrected
  model it wins 125 plain and 100 shuffled against the incumbent's 150
  and 145.  The 9/20-and-5/20 agreement that queued it was a small
  sample; `pickup s,se` is not equivalent to the guarded block it
  replaced.
- Y62 duplicate-store speed tie-breaks at sizes 214 and 215 (a two-rung
  ladder deleting the stores before the exit), withdrawn 2026-10-23
  under the jitter rule: with the second review's fixes both rungs win
  779 plain runs per 1000 (644 and 713 shuffled) against the
  incumbent's 980 and 773.  The deleted `mem1 = set myitem` stores are
  load-bearing timing, as the 2026-10-18 shuffled screen had hinted.
- Y59 speed tie-break size 142 (queued 2026-08-18: the else-arm walk's
  cancelling `step w` and `step e` deleted), withdrawn 2026-11-09 under
  the speed rule: with a walker's fall into a hole beginning as its body
  nears the hole's middle, as in the game, the model runs it in 444
  frames against the incumbent's 429, 7 s against 6 by the game's rule,
  the incumbent at its live 6.  It always ran a few frames slower in the
  model (455 against 447 when it was queued, 467 against 458 on
  2026-10-23), which the whole seconds hid while both read 7 s.
- Y31 unconditional size 5: 0/100; removing the parity/obstacle guard causes
  irreversible wrong-square drops rather than an absorbing checkerboard fill.
- Y31 diagonal size-4 families: `takefrom` failed 0/10 because workers steal
  sheets from adjacent hands and break the parity invariant.  Replacing it with
  `pickup` preserves parity, but a corrected printer/floor-relay model was
  0/1,000 because workers repeatedly remove already-filled goal cubes.
- Y33 ordered-pickup size 4: 0/1,000.  Directional `pickup w,e` does not move
  the worker onto the source tile, so terminal `drop` restores the copy on the
  center square; the extra restore step in the queued size-5 form is essential.
- Y34 alternate size 7 safe-init rewrite: 29/100 at the real cutoff.
- Y34 one-shot low-percent size 4 (each of four workers shreds one nearest
  cube; it wins when those are the four column minima), rejected
  2026-10-16 from the parked long shots: a worker that loses the race for
  a cube still gives, empty-handed, at the shredder and is lost, and the
  model does not win every run, so the working rules' one exception does
  not cover it.  5/10,000 under the machine rules, as before.
- Y36 size 7: eventual emulator wins take up to roughly 6,400 seconds, beyond
  the game's 1,400-second limit.
- Y36 deletion of `comment 1` from the size-211 speed candidate: runtime-neutral
  in the model, but `comment N` commands are free in the editor counter, so the
  candidate remains size 211 rather than 210.
- Y37 constant-23 size 11: an exact RNG world with all seven row sums equal to
  23 still fails because removing the repeated `calc` changes worker timing.
  The related size-5 random walk has a finite abstract route but no seed shown
  to realize both the required values and movement schedule.
- Y37 larger state-machine normalizations: canonical size 238 still wins, but
  regresses from 747 frames/modelled speed 12/68 items to 905/15/75.  The
  independently tested size-235 normalization fails 0/1 at the full cap, so
  the combined size-230 form was not attempted.
- Y37 shared 12/14-state increment at size 242: it wins, but moving the state
  update out of the branch changes coordination and regresses from 747
  frames/modelled speed 12/68 items to 930/15/74.  Retain size 243.
- Y38 speed deletion of one, two, or all three consecutive `pickup c` retries:
  94/100, 93/100, and 91/100 respectively, versus 100/100 for the incumbent.
  The actions are reliability choreography rather than removable dead code.
- Y38 Solutions50+ speed size-120 neutral-walk family: both two-step cuts fail
  the item/choreography gate before jitter.  The first removes the opening
  `step w` and the post-ascent `step e`; over 100 paired worlds the size-122
  control won 73 and the candidate 71, with seed 20 changing from a 458-frame
  control win to a full-cap loss.  The distinct adjacent `step e` / `step w`
  cut preserves the whole ascent and pickup square, but reproduced the same
  decisive shared-seed regressions: seed 5 changed 18→19 item actions and seed
  12 changed 17→18 while slowing 382→460 frames.  It was stopped there.
- Y38 cardinal-relay low-percent size 3 and one-shot low-percent size 4,
  rejected 2026-10-16 from the parked low-percent leads: each can reach an
  empty-handed give at the shredder, which costs the worker (the relay's
  supervisor gives straight after its empty pickup; the one-shot's race
  losers still give), and the model does not win every run, so the
  working rules' one exception does not cover them.  53/3,000 and
  23/1,000 under the machine rules, as before.
- Y39 unguarded-printer size 5: 0/100 at a 20,000-frame diagnostic cap; random
  requeueing did not produce the required exactly-five-sheets-per-worker state.
- Y39 end-only speed size 172: initially superseded in the emulator by the
  size-167 composition, which included the same terminal-`end` deletion plus
  five nominally neutral diagonals at exactly 2,581 frames.  Size 167 was later
  refuted live at 41 seconds versus 36; the end-only form was not independently
  live-tested and is not retained on frame identity alone.
- Y40 speed branch-`b` and branch-`c` terminal-`end` deletions: each failed
  0/1 at the real cutoff, while the incumbent wins in 2,777 frames.  Both
  workers fall through into later branches before the global goal is complete,
  so neither `end` is post-goal dead code.
- Y40 size-170 PR/diagonal and size-175 PR/dead-calc candidates: initially
  superseded in the emulator by the size-169 composition at exactly 2,697
  frames/100 item actions.  Live testing later refuted size 169 at 41 seconds
  and size 175 at 38, both behind the published size-176 PR form at 36; none of
  these smaller compositions is retained.
- Y41 random-exit size 6: a finite all-west-while-carrying then north-to-hole
  route exists, but even the relaxed geometry estimate is only about 1e-88;
  there is no practical witness search or live test.
- Y42 size-8 loop fusions: both the outer-delivery and unified random-walk
  variants failed 0/5; the separate search and delivery drifts are material.
- Y44 speed size-16 write-only-store deletion: `mem4 = set myitem` is globally
  unread, but removing it fails the exact-action gate.  In 100 fixed paired
  worlds both programs hit the known-unfaithful model's same 163-frame loss,
  while every seed changed 97→95 item actions because the store executes twice
  across the crew.  No shuffled or live test was run.
- Y48 four-command speed rewrite: emulator training-goal false positive; the
  instructor does not shred its demonstration cube.
- Y48 size-3 `takefrom n,s` fusion: behaviorally collapses to the previously
  reverted direct-south size-3 program and removes the incumbent's
  role-dependent opening look/error timing.  The aggregate emulator accepts
  that shortcut, but the live game already rejected it; retain size 4.
- Y49 size-3 deletion of the final east clear step: 0/1 while the size-4
  incumbent won in 530 frames; the post-feed clear is required for the later
  shredder queue.
- Y54 deletion of either duplicated `mem2 = set c` before `tell everyone hi`:
  0/1 while the incumbent won in 2,673 frames.  The overwritten value is dead,
  but the store is a required tell/listen synchronization delay.
- Y54 uniform-average random-walk size 5: correct at 49/200, but superseded
  before live testing by the existing straight-column constant-average size-5
  program.  Both win when the initial integer average is 3; the retained form
  finishes in about 30 seconds rather than roughly 450 and is much safer under
  the 1,400-second cutoff.
- Y54 Solutions50+ speed size-36 deletion: withdrawn under the item-action
  rule.  It deletes a `write 3`, so it necessarily changes item choreography;
  its earlier evidence was also unpaired (50/200 candidate versus 32/150
  incumbent) and it never received the comparative jitter screen.
- Y58 size-3 random, nearest, cardinal-pick, diagonal-pick, and one-shot
  pruning families produced no witness across their bounded screens.  Exact
  graph optimization shows a win must remove at least 12 interior cubes and
  at most 8 perimeter cubes; the tested policies have the wrong removal bias.
- Y58 size 4 (the Solutions50+ row, withdrawn 2026-10-16): the level only
  completes when nobody is holding a cube, and this program picks cubes up
  and never puts them down.  Every win the model used to record ended with
  19 or 20 of the 20 workers holding one, which is how its one live
  attempt (2026-08-17) froze.  0/1000 plain and 0/1000 shuffled once the
  model checks hands; it had read 942/1000.
- Y60 alternate size 9: superseded by dmr's public 0/200-failure size-9 record.
- Y62 speed empty-inner-loop size 215: 35/100 fixed-order wins versus the
  incumbent's 36/100; its win set loses seed 97, which changes from a
  666-frame/33-item win to a capped 26-item failure.  Choreography is not
  preserved, so it did not advance to the jitter screen.
- Y62 speed both-empty-loops size 214: collapsed to 7/100 fixed-order wins
  (seeds 8, 11, 13, 34, 55, 70 and 99) versus the incumbent's 36/100, and
  item counts differed on every common win.  Materially worse; no jitter.
- Y63 size 9 rewrite: 0/10.
- Y64 size 7 rewrite: 0/5.
- Y64 speed size-99 deletion of one initial `mem1 = set myitem` cadence pad:
  0/1 at the real cutoff while the untouched size-100 incumbent won in 561
  frames.  Even one apparently dead store is phase-critical on this level.
- Y65 size 13 rewrite: 0/52.
- Y65 speed size-120 deletion of the empty seven-direction `foreachdir`
  cadence loop: 0/50 plain and 0/50 shuffled, while the size-121 incumbent
  wins 50/50 on both screens in 807 frames, so its seven empty iterations
  carry the cadence the rest of the program needs.  It was queued as
  live-only while the model failed to reproduce the incumbent; the model
  has reproduced it since, so the screen decides (withdrawn 2026-10-14).
- Y66 further padding cuts: deleting one store from the later 14-store block
  fails; deleting the earlier singleton after its first shuffle wins but slows
  from 1,552 to 1,574 frames/modelled speed 26.  Size 240 is the exact-timing
  fallback, but both size 240 and 239 later failed live.
- Y66 endpoint-preserving step-pair reduction at size 244: withdrawn before
  live testing because it fails the comparative jitter gate.  It won only
  29/100 shuffled-dispatch worlds against the incumbent's 45/100, a material
  reliability regression on a press level whose earlier timing cuts failed
  live.
- Y68 unconditional size 5: 0/20; removing the side-hole guard did not produce
  an observable low-percent win.
- Y68 bypassed-wrapper speed size 164: REFUTED LIVE; removing the nominally
  bypassed `foreachdir` wrappers changed real-game execution.  It no longer
  dominates the independent tell-only 171/170 ladder, which remains queued.
  Its latest session was inconclusive because the size-172 control itself
  failed all three attempts.
- Y21 speed four-site reach-merge (step s + takefrom e -> takefrom se at four
  sites of the pre-import program): each site 200/200 alone, combined average
  23.4 s vs 24.9 s over 400 paired trials.  Superseded before live testing:
  the imported community program (@commonnickname + @abfipes12, recorded
  16-22) replaced the base file, and the two programs measure identically in
  the simulator (avg 24.9, same distribution) — the community's real-game
  gain lives in machine-serve timing the simulator does not yet model, so a
  simulator-relative -1.5 s no longer supports an improvement claim against
  the new record.  The merge transform was then re-run on the imported
  bases (next entry).
- Y21 one-walk imported-record reach merge at editor size 40: 400/400 and faster
  than the size-41 base, but initially superseded by the position-preserving
  size-39 fusion, which removed both walks and won 100/100 with a better model
  timing range.  That size-39 fusion was later refuted live at under 10%, so
  neither reach-merge form is retained.
- Y22 size-3 scatter-tumble family (`a: step <list> / pickup <targets> /
  jump a`): rate-optimized across 45 pickup-target and 50 step-list
  variants; the best, `step n,s / pickup c,s`, measures 120/1,200 = 10.0%
  with winning runs averaging 94.5 s (fastest 32 s).  Superseded by the
  hole-dive size 3 (now parked in the queue's low-percent section):
  despite the lower 8.4% rate, its wins land in 5-34 s and its losses
  self-terminate, so expected wall-clock per witnessed completion is far
  lower.  KEPT AS FALLBACK if the hole-dive's live rate disappoints,
  with one caution added later and since withdrawn: `pickup c,s` relies
  on the list passing over an empty square, which the game's lists do
  (only a wall, hole or worker met first stops them).
- Y58 size-4 top-tier promotion: the 50+ entry measures 384/400 = 96.0%
  at the real 1,400-second clock, losses all clock-outs (slowest win
  1,379 s).  Both improvement axes are exhausted: eleven step-list
  variants (the published nw,w,sw,n,s,ne,e,se order is best, 146/150;
  canonical order 140, cardinals-only 136) and twelve pick-guard
  variants (the published sw/e/se nothing-triple is best, 146/150; every
  relaxation fires wrong picks and lowers the rate).  The program is
  locally optimal at ~96% -- correctly tiered in Solutions50+; no 99+
  claim exists in this neighborhood.  (The order comparison was written
  before direction order turned out not to be part of a program: the
  published list is already in slot order, so its 146 and the 140 of the
  reordered spelling are one program on two trial streams.)
- Y21 speed position-preserving reach merge (final inner-loop `step w;
  giveto s; step e; takefrom s` -> `giveto sw; takefrom s`, size 41 -> 39):
  REFUTED LIVE by the maintainer -- "most of the times the humans get
  shredded; if they don't get shredded it works but very rarely; < 10%".
  The simulator endorsed it 100/100 with the giver never moving, because
  its model lets a give that BEGINS within diagonal reach toss from where
  it stands.  The game instead walks the giver in to deliver and the
  shredder destroys the worker; the rare clean runs fit a frame race.
  (2026-09-06: a step at a shredder turned out to be refused, so this
  walk-in reading of the death is unconfirmed; the observation itself,
  givers lost at a diagonal shredder give, stands.)
  What this refutation does NOT establish: a diagonal shredder give is not
  fatal in itself.  The published Year 16 (size), Year 19 and Year 21
  (size) records aim gives diagonally at a shredder and complete -- Year
  16 with every worker required to survive, and Year 19's workers take
  from a printer and give straight into the shredder diagonally beside
  them (it is not a relay).  Why this merge's givers died stayed
  unexplained until 2026-10-19, so the caution read: do not propose
  merges that turn a machine give diagonal, and audit any future merge
  for machine-adjacent geometry.  The step the merge removed made the
  give cardinal, so no smaller variant of this loop is worth queuing.
  (Explained on 2026-10-19 from the game's own code, and reproduced by
  the model since 2026-10-21: a shredder is fed only from its front
  square, so the diagonal give walks the giver onto the front, where it
  stays.  Its next command, `takefrom s`, then names the shredder, and an
  empty-handed take at a shredder feeds the worker to it.  The model now
  loses the merge 1,985 runs in 2,000, 1,986 shuffled, since its walks
  are timed as the game's (2026-11-06); it lost 1,988 and 1,983 once its
  list steps picked their squares at random as the game does and its
  looks and serves drew the game's random numbers (2026-11-02), and
  1,975 and 1,982 both before and after its takes by direction began to
  look before they walk to a printer (2026-11-01), a change that moved
  which runs it survives, not how many: over the first 200 it lost 195
  before and 199 after.  The records' paste-only take lists,
  `takefrom sw,s` on Year 19 and `takefrom s,se` on Year 21's size row,
  settle on the printer first and keep their workers alive; their
  `takefrom s` forms lose every run.)
- Y24 size-4 one-sided relay (`if myitem == something or w == hole:
  takefrom s; giveto e,s`): REFUTED LIVE by the maintainer -- "immediately
  throws the cube back in the printer and then dies (not allowed)".  The
  simulator's ordered give-list treats the south printer square as a
  non-recipient and falls through cleanly (100/100); the game ACCEPTS the
  printer as a give target, returns the sheet into it, and rules the run
  illegal.  Same defect family as the Y21 diagonal-shredder-give death
  and the long-standing Y24 3-command false win: DIRECTIONAL-GIVE TARGET
  SEMANTICS AT MACHINES are wrong in the simulator (it politely skips
  targets the game happily mis-serves, and vice versa).  Until that
  subsystem is settled by a live witness, no candidate whose safety
  argument depends on a give-list falling through a machine square, or on
  any non-cardinal machine give, should be queued.  (Settled on
  2026-09-06: a list that reaches a printer destroys it; see the
  2026-09-06 section.  Decoded on 2026-10-18 that this is no
  fall-through: a printer in a give list comes before every worker; see
  the 2026-10-18 section.  The Year 21 death it was grouped with is
  another mechanism, the walk onto the shredder's front; see that entry.)
- THE FRAME-IDENTICAL CLAIM CLASS AND THE DIAGONAL TRANSFORM, refuted
  live on Years 39 and 40 (maintainer A/Bs, same machine, same session):
  Y39 diagonal-stack+end-drop (size 167) ran 41 s against the incumbent's
  36; Y40 PR+dead-calc+six-diagonals (size 169) ran 41 s against the PR
  author's 36.  Both candidates were frame-for-frame identical (or
  faster) in the simulator over hundreds-to-1,000 trials.  Conclusion:
  the displayed speed is ASYNCHRONOUS WALL-TIME — frame identity does not
  establish it, and collapsing two cardinal steps into one diagonal costs
  live wall-time (~1 s per site per pass; machine-queue phase alignment
  suspected).  Diagonalization is dead as a speed/tie-break transform;
  the earlier Y38/Y59 diagonal-stack variants were withdrawn untested as
  the same class.  The Y38 size-140 and Y59 size-142 programs queued
  instead delete cancelling opposite steps, as separate live-control
  experiments (the Y59 one withdrawn 2026-11-09 under the speed rule;
  see the list at the top).  Y40 falls back to the PR-92 ladder (176
  live-verified 36, then 175).  Frame-based speed evidence anywhere in
  the queue is downgraded to "requires live incumbent control first".
  (Explained on 2026-10-19 from the game itself: the displayed speed is
  not wall time but a fixed 16 ms per tick, averaged over the 25 random
  rounds the game plays after a visible win.  Both results are timing the
  model gets wrong, not a wall clock; the live-control rule stands.)
  (Re-run on 2026-10-23 on the corrected model, these candidates are no
  longer frame-identical: the Year 40 incumbent, the size-175 deletion
  and the size-169 stack show 37, 39 and 41, against 36, 38 and 41 live,
  but the Year 39 size-167 stack shows 36 against its incumbent's 35,
  where the game showed 41 against 36.  A modelled speed loss now
  suffices to drop a candidate; a modelled tie or gain still needs the
  live control.)  (Re-run on 2026-10-26 with the printer's serve timed
  as the game's: the Year 40 three show 36, 38 and 41, exactly the live
  figures, and the Year 39 stack ties its incumbent at 35, so only the
  jitter rule dropped it then, with 50 shuffled wins in 200 against the
  incumbent's 200.)  (Re-run on 2026-11-06 with the walks timed as the
  game's: the Year 40 three still show 36, 38 and 41, and the Year 39
  stack shows 36 against its incumbent's 35 again, so the model reads it
  slower, as the game did, with 58 shuffled wins in 200; it now does one
  item action fewer than its incumbent, its last take not served before
  the room completes.)  (Re-run on 2026-11-09 with the first stride and
  the bodies' reads as the game's: the same readings, and 59 shuffled
  wins in 200.)
- Y40 size-175 (PR-92 plus the data-dead `mem2 = calc [blank] + [blank]`
  deletion): REFUTED LIVE at 38 s versus the PR form's 36 s, despite
  frame-identical simulator evidence.  With the Y39/Y40 diagonal results
  this completes the picture: EVEN PURE DELETIONS of data-dead commands
  shift the asynchronous wall clock — a dead store or calc can be
  load-bearing timing (the pad keeps a worker's arrival in phase with a
  machine's serve rhythm; removing it trades ~250 ms of command time for
  a longer queue wait).  The live ladder protocol (test one edit at a
  time, keep the last non-regressing rung) is therefore mandatory for
  every speed-row size reduction; the simulator cannot pre-clear them.
  A cancelling pair of opposite steps counts as one edit, since deleting
  only one of them changes where the walk ends (the Year 38 size-140 and
  Year 59 size-142 rungs each remove such a pair).
- Y15 event-gated size 5 (random `step n,s` + guarded pickup/give):
  REFUTED LIVE by the maintainer -- "again all workers die".  The random
  walk steps workers onto the shredder row, and STEPPING ONTO A SHREDDER
  TILE IS DEATH in the game; the simulator had refused the move instead
  (300/300 false).  The rule is now modelled (walkable shredders +
  fatal arrival): the candidate measures 0/100 and the published size-8
  stays 100/100.  Any candidate whose random step list can reach a
  square adjacent to a shredder is in this class -- audit step lists
  against machine adjacency before queueing.  SUPERSEDED 2026-09-06: a
  step at a shredder is refused, and the deaths were empty-handed gives
  (see the last section); the refutation of this program stands.
- Y15 stochastic size 4 (random `step n,s` walk family): retracted with
  the event-gated size 5 -- the live report "again all workers die"
  refutes the whole random-step-on-Shred-Lines class (the map's only
  death is the shredder row, so the crew walked into the blades).  Under
  the since-retired fatal-step screening both members measure 0/50; the
  published size-8 stays 100/100 in either mode.  DISCRIMINATING
  EXPERIMENTS (run on 2026-09-06, see the last section): on Year 15,
  paste (a) `a:/step s/jump a`
  and (b) `a:/step n,s/jump a` for one run each -- whether the crew dies
  or fences against the shredder row under a SINGLE-direction step vs a
  RANDOM step decides the true rule, because several verified solutions
  elsewhere appear to lean on machine rows as fences.  The Y24
  printer-return death is settled since (a give that lands on a printer
  destroys it; see the last section); the Y21 diagonal give death is
  not, and no unconditional version of it fits the verified community
  rows (Years 16-size, 19 and 21-size feed shredders diagonally; Years
  16/18/42 deliver past machine squares in list order).
- Y60 ordered-pickup size 8: REFUTED LIVE by the maintainer -- the
  leftmost field stays empty.  The merge dropped the leftmost worker's
  per-lap 1.5 s bubble (its west is always the wall) or fell to the
  game's true pickup-list choice rule; either way the merged form fails.
  REPAIR SWEEP EXHAUSTED with a validated harness (the unmodified
  control wins 30/30 from the same template): every single-command
  deletion that keeps the incumbent's separate pickups loses 0/300, and
  the reordered list `pickup se,w` also loses 0/300 even under the
  simulator's own first-found semantics.  No size-8 exists in this
  neighborhood; the size-9 record stands.  The live observation behind
  this refutation, a worker stalled at the empty west square, is recorded
  in the Year 60 section below.
- CONTAMINATED-RUN AUDIT (maintainer insight): `myitem` conditions cannot
  be TYPED before Year 22 (Year 21 in fact;
  corrected 2026-09-28, which changes none of the verdicts below), so
  live tests that retyped programs with substitutions tested DIFFERENT
  programs.  Three refutations reopened as
  paste-verbatim retests: Y15 event-gated size 5, Y24 one-sided relay
  size 4, and Y15 deterministic size 7 (its "runs forever" came from a
  confirmed `c == nothing` substitution).  Supporting evidence: Year 42's
  verified record random-walks a shreddered level live, so random steps
  onto shredders appear fenced — removing the only death mechanism the
  Y15 map offered and undermining the step-death reading of the original
  "all workers die" report.  The single-step discriminator ran on
  2026-09-06: steps at a shredder are refused (see the last section).
  Refutations that STAND (paste-verified or no untypable constructs):
  Y21 reach-merge (diagonal shredder give), Y60 ordered-pickup (leftmost
  starvation; repair space exhausted), Y39/Y40 diagonal stacks and the
  Y40 dead-calc (async wall-clock).
- LIVE SWEEP VERDICTS (maintainer session, eleven results):
  - Y15 event-gated size 5 and Y24 one-sided relay size 4: retested
    PASTE-VERBATIM and still fail the same ways.  The contamination
    theory is dead for both; the original refutations stand FINAL.
    (The Y42 random-walk fence contradiction was settled on 2026-09-06:
    a step at a shredder is refused.)
  - Y47 size 33: fails live.  Mechanism: the deleted always-true
    `if myitem == myitem` was load-bearing WALL-TIME -- it delays the
    eastmost worker's greeting so the west-to-east chain lands in order;
    without it the greeting order breaks.  Frame-model evidence cannot
    see async ordering (the Year 39/40 lesson, again).
  - Y07 size 11: fails live.  Mechanism: the added `if myitem == nothing`
    check shifts the x6 worker's drop by the if's wall-cost, and the
    collation stack demands the original drop order.  Same async class.
  - Y42 size 143: endless loop live -- the mem1->mem2 retarget breaks the
    recovery path in ways the model (which cannot referee this level)
    endorsed.  FINAL.
  - Y68 size 164, Y66 sizes 239 AND 240: fail live.  Even the
    "frame-identical" Y66 fallback diverges -- frame identity in the
    simulator establishes nothing about the game's async execution on
    press levels.  FINAL; the rows stand (172, 254).
  - Y29 size 182: one worker ends holding a cube.  Mechanism: the deleted
    second consecutive `giveto mem3` was a live RETRY -- in the game a
    give at a contended machine can fail outright, and the duplicate
    caught it; the simulator's machine model parks-until-served and never
    fails a give, so it endorsed the deletion.  FINAL, and a prime
    witness for the machine-serve rules still missing from the model.
    (Re-measured 2026-12-12, the model now loses it every plain run too,
    one worker left holding a cube at the end: 0/200 in the game's own
    order of turns, 133/200 with the turns shuffled.  A pickup at a
    remembered cube now asks after its cube on every tick of its walk,
    as the game's does, and the record's feeder is done with its own
    give before another worker's `giveto mem1` hands it a second cube;
    the second `giveto mem3` is what feeds that cube, so in the model
    it is no retry.)
  - Y25 size 6: "really almost works -- at the end people stand around in
    a queue."  Same signature as Y29: the final gives at a contended
    machine never land in the game while the simulator serves them.
    (Re-measured 2026-10-26, the model now loses it every run too: at
    the end two workers stand holding cubes at their give to the
    shredder and the rest wait at their pickups; 0/200 plain and
    shuffled.)
    The incumbent's terminal cleanup exists precisely to handle this.
    FINAL at size 6; the machine-serve rules (front, arrival, failure)
    are the emulator work that would reopen this class.  This did
    not predict the size-8 unconditional-give form, which retains that
    cleanup and completed live; that separate form was rejected only because
    its 134-second average was slower than the size-9 incumbent's 130.
  - Y44 speed-at-size-8: completes live at displayed speed 2 -- the
    source's claimed 1 did not reproduce, and speed ranks first, so the
    speed-1 row stands (17 commands then, motlin's 11 since 2026-11-06).
    Re-rolls might show 1; parked until someone feels lucky.
- Set/if fold class EXHAUSTED corpus-wide: after Year 36's four live-
  confirmed folds, dead-store analysis of every remaining
  `memN = set X` + `if memN` pair in the published set (five more in
  Year 36, one each in Years 44/51/54, press levels excluded) shows all
  of them READ the stored value later -- none are foldable.  Year 36 is
  locally optimal at 210 for this transform.  Likewise the inversion
  class: the corpus holds six empty-true-arm ifs; five (Year 38) shift
  frames because inverting an or-chain changes short-circuit sampling
  (each sampled term costs time -- a corollary of the async findings),
  leaving the single-comparison Year 58 site as the class's one clean
  candidate; it was subsequently published at size 105 / speed 2.
- Y15 deterministic size 7 (`if myitem == nothing` gate): REFUTED LIVE
  pasted verbatim (2026-08-17) — the run does not complete despite the
  emulator's deterministic 2,167-frame win.  Two prior Y15 size attempts
  died the same way, so Shred Lines live behavior (worker death and/or
  `myitem` semantics on this level) diverges from the model in a way the
  Y21 paste-legality confirmation does NOT cover.  Verdict: no more
  `myitem`-gated Year 15 candidates from simulator evidence alone; the
  size row stays 8.  (The same session's Year 15 SPEED tie-break at 42 —
  a pure step/pickup program with no myitem — completed at 11 and is
  published, so the divergence is specific to the gated forms, not to
  pasting on Year 15.)
  Follow-up (2026-09-28): Year 21 turned out to be the level where the
  editor first offers `myitem`, so its paste confirmation never covered
  a level before the unlock, and Year 15 is one.  The current model,
  machine rules included, still wins this program every run.  It fails
  the way the live run did only if the `myitem` test never comes true:
  the workers step south into the shredder row (refused), give
  empty-handed and are shredded.  The likeliest reading is that a
  pasted `myitem` does not work before Year 21, so this refutation
  stands and no `myitem` candidate goes in the queue for Years 2-20.
  (Settled on 2026-12-22: it reads as a blank there; see the last
  section.)
- Corpus deletion sweep (2026-08-17, every published solution, singles +
  if/endif pairs + all-pairs on small size rows + greedy chains, 4→25→200
  emulator gates): survivors held back from the queue, with reasons —
  - Y14 speed guard removal (`if s == datacube:`): the result IS the
    published size-4 row, which the game times at 4 versus the guarded
    program's 2 — the emulator prices failed pickups/gives far too cheaply
    (97 versus 130 frames the wrong way round).  Calibration fact, not a
    candidate: failed item actions cost real wall time live.  (Explained
    on 2026-10-26: what the model missed was not the failed pickup but
    what follows it.  The cube-less worker's empty-handed give feeds it
    to the shredder, the worker stays on its square until the shredder
    has it, 127 ticks after the give came up, and the room waits for it.
    The model now times the size-4 row at 265 frames and the guarded
    program at 178, the live 4 and 2.)
  - Y48 `takefrom n` deletions (size 4→3 and speed 5→4): the training-goal
    false positive already rejected live; ledgered above.
  - Y13 low-percent `step se` deletion: identical to the queued
    recoverable size-5 entry.
  - Y25 speed: the `giveto mem1` deletion (frame-identical) and broader guard
    removals remain withheld because the machine-serve model is known wrong on
    this level and give deletions were live retries on Y29.  The narrower
    size-8 edit retained the outer availability guard and terminal cleanup and
    completed live, but averaged 134 seconds versus the size-9 control's 130;
    it is rejected above as dominated.
  - Y33 speed 8→7: 1/200 (below the 1-in-100 floor).
  - Y34 speed 33→32 (any of the `nearest` re-reads): 106-175/200 — drops
    a 100% row below the 99% tier without beating the 50+ speed row.
  - Y10 speed `step n`, Y22 speed (all), Y09 `jump b`/`jump c`, Y23
    speed `jump a`/`jump c`: win but with more frames — regressions.
  - Y47 speed 34→33: every always-true `if` pair (the class refuted live —
    those ifs are wall-time pacing) and the eastmost worker's `tell w
    morning` (frame-identical in the model, but the same choreography);
    not queued.
  - Y50 speed 31→30 (steps, a give, listens — several frame-identical or
    faster): a tell/listen choreography level where the model's inbox
    timing is exactly what the live game disputes; not queued.
  Other outcomes from the same sweep: Y22 Solutions50+ speed 7→6 (demoted
  2026-10-19, see above) and Y23 speed 9→8 were published; Y09 speed
  15→14 and Y23 low-percent speed 23→19 (fallback 21) remained queued (until
  2026-12-25, see the last section).  Y54
  Solutions50+ speed 37→36 was initially queued but later withdrawn under
  the item-action rule, as recorded above.

## Year 60 pickup fusion (size 9→8) — refuted live 2026-08-17

The fused `pickup w,se` (two sequential pickups collapsed into one
direction list) failed in the game: the leftmost spot stayed empty and
the run overran the 1,400-second cap.  A pickup list passes over bare
squares, but the first thing it meets in slot order decides, and for the
leftmost worker that is the wall to its west, so it never lifts its
cube.  (This was first read as "a list never passes over an empty
square"; Year 04's 99+ `pickup c,e`, which starts on a bare square and
completes live, shows otherwise.)  Year 16's published record types the
same `pickup w,se` and works: there the first thing in each list is a
cube.  Standing rule: **a pickup list stops at the first thing it meets;
a wall, hole or worker before the cube means no cube.**  (Give lists do
not fall through either: a give settles its target once, a printer
before any worker; see the 2026-10-18 section.)  The model, which
follows the corrected rule since 2026-10-18, loses the fusion every run.
The main table's Year 60 size row stays 9. (2026-12-25: a different
program, OilyMac's of 2018, needs 8 commands but wins only about 55% of
its runs; it has a row in the table of 50 to 99 percent.)

## Conditional-to-direction-list collapse (whole class) — closed 2026-08-17

Sweep of all 33 sites where an `if`/`else` chooses between two same-verb
direction commands and a single direction-list command would be shorter
(e.g. `if n == datacube: pickup n / else: pickup ne` → `pickup n,ne`).
Emulator survivors: four.  All fall to known live mechanisms —

- Y58 speed 105→102 (`pickup ne`/`pickup nw` merge): closed on the old
  reading of the Year 60 failure; reopened and queued 2026-10-18 (below).
- Y60 speed 159→157 (three variants of `pickup e` + guarded retry
  `if myitem == nothing: pickup e` merged): deletes a pickup **retry**,
  the class already refuted live on Year 38.

Every other site (step collapses on Y11/12/13/20/30/36/41/42/52/56/62/68,
the Y23 size `step e,w`, Y26's give collapse) loses in the emulator
outright — a step list is a random choice live and in the model, so
collapsing a measured comparison into one throws the information away.

Re-screened 2026-10-18 under the corrected list rule (a pickup list
passes over bare squares and stops at the first thing it meets), 20
worlds plain and shuffled, every if/else between two same-verb pickups
or gives: two of the 16 survive with the incumbent's win counts, frames
and item actions, and are queued -- Year 58 speed 105→102 (`pickup
nw,ne`) and Year 62 speed 216→213 (`pickup s,se`).  Three more Year 62
sites match the rate but change the item count; the other ten pickup
merges, and Year 26's give merge, do worse.  Step merges stay closed: a step list is
a random choice.  Do not re-derive.

## Year 56 written-max size 4 — withdrawn twice (2026-08-18, and 2026-10-16 after a measured test was queued)

Designed independently (write 99 on any group cube, shred it), then
found to be n05ucc4u's existing LowPercent (both) row, same size 4, same
mechanism.  It sits in the low-percent tier for a plain reason: an
overwritten 99 counts only when 99 is the biggest number some group
started with, which happens in about 43% of rooms, so no five-attempt
live test can show it clearing 50%.  (The 2026-09-02 re-opening assumed
the level grades the number a cube shows as it goes in; graded on
starting maxima, the model measures it at 410/1000 plain and 410/1000
shuffled.)  Curation rule: before queueing a "new" candidate, check
every tier's rows INCLUDING (both) files — a (size)-only glob misses
them.

## Exhaustive synthesis closures (2026-08-18) — do not re-derive

Every program one command below the record was enumerated
(single-direction commands with the jump always last; stage 2 adds one
if-block testing one square, or the hands, against one type with == or
!=, with no numbers, no `else` and no and/or; the palette's own commands,
plus nearest/mem1 forms where the palette offers them) and screened on
the first test world under a 2,000-frame cap (Years 02 and 04: three
worlds, all required).  Only a program that passed the screen was re-run
at the full clock, and none passed.  So these rows are closed only for
programs in those grammars that win the first world within 2,000 frames:

- Year 02 at 3 (324 programs) and Year 04 at 3 (341) — no `if` in either
  palette; nothing passed the screen.
- Year 03 at 5 (105k) — no if in palette; nothing passed the screen.
- Year 07 at 4 (6.5k + 168k stage 2) — nothing passed the screen.
- Year 14 at 4 (21k + 377k stage 2) — nothing passed the screen.
- Year 28 at 4 (17k with the nearest/mem grammar) — no if; the screen
  could not have seen a winner: the record itself needs about 5,600
  frames on that world.
- Year 09 at 5 (122k + 5.35M stage 2) — nothing passed the screen.
- Year 11 at 5 (122k + 5.35M stage 2) — nothing passed the screen.
- Year 18 at 5 (680k stage 1; stage 2 completed 2026-08-24 with
  19.97M programs, zero winners) — nothing in either grammar passed the
  screen.
- Year 23 at 6 (3.0M stage 1 at size 5) — stage 2 still open.

Grammar limits for honesty: direction lists, multi-mem programs,
foreachdir forms, number tests, `else` and compound conditions are not
enumerated; a hypothetical winner would have to come from those, or need
more than 2,000 frames, or lose the first test world.  Hand-checked
separately and dead: Year 17 at 1 is unbeatable, and the Year 05
low-percent question is already queued as the absorbing size-2 walker.

## Year 20 guard deletion (38→37) — refuted live 2026-08-19

Live run: infinite loop, timed out at the cap.  The emulator had scored
it 200/200 — but at 304 frames and 42 item actions versus the
incumbent's 314 and 45.  Those two drops were the tell: deleting the
`if sw == datacube:` guard did not run a harmless always-true pickup,
it rearranged who picks which cube.  The emulator explores ONE
deterministic arrival order and that order still finishes; the live
scheduler's order leaves a worker without a cube blocking the line
forever.  The Year 26 else-merge (56→55) was withdrawn untested as the
same class: an item action moved onto a path where it can fail, on a
multi-worker level.  (Re-measured 2026-10-26, with the game's hand-off:
it wins every run, but in 110 s against the incumbent's 61, its live
60, where the model before ran both in the same 7,407 frames.)

Curation rule from this: **a deletion is only trustworthy when the
model's item-action count is unchanged.**  Fewer frames plus fewer
items = a different choreography that one scheduler order happened to
survive, not an equivalent program.  Applying the rule to the then-standing
queue measured Years 38, 59 and 66 items-identical in fixed-order runs.  Years
38 and 59 still stand, as does Year 9's jump deletion; Year 66 was later
withdrawn after comparative shuffled dispatch fell to 29/100 wins versus the
incumbent's 45/100.  Year 60's 158 showed 319.8 items against the incumbent's
321.3, so it was withdrawn untested as the same class.

## Further synthesis closures (2026-08-19/20) — do not re-derive

- Year 10 at 5: open.  Stage 1 (5.6k single-direction programs) and
  stage 2 (483k, one if-block over single type tests) were screened on
  one world under the 2,000-frame cap, which the record itself fails (it
  needs 9,700-32,400 frames), and neither grammar has the record's own
  direction-list step, `else`, compound condition or number tests.
- Year 21 at 5: closed at stage 1 (2.03M programs at size 4 over the
  full takefrom alphabet); stage 2 completed 2026-08-25 with 45.91M
  programs, zero winners — nothing in either grammar passed the screen.
- Year 16 at 6: the entire loop-program space at size 5 is exhausted
  (2.46M, jump-last rule), and the halting half followed on 2026-08-22
  (17.21M straight-line programs, zero winners) — nothing in the grammar
  passed the screen.
- Vocabulary probes (each enumerates every shorter program over the
  record's own commands plus direction/operand variants — evidence,
  not proof): Year 25 at 5 (46.6k) and Year 29 at 5 (46.6k) survive with
  zero winners.  The Year 31 at 6 probe (4.2k) is void as evidence: it
  screened each program on one world at 8,000 frames, and the six itself
  needs 16,000 or more.
- Year 51 at 6: the tight-vocabulary probe at size 5 completed
  2026-08-24 — 7.56M programs over the record's own 23-command
  vocabulary, zero winners.  Same evidence tier as the probes above.
- Year 39 at 6: tight probe at size 5 completed 2026-08-25 — 134,865
  programs over its 9-command vocabulary plus its condition, zero
  winners.  (A first run had inflated the vocabulary with multi-line
  condition fragments and was discarded; the probe now joins split
  conditions before harvesting.)
- Year 68 at 6: tight probe at size 5 completed 2026-08-25 — 290,000
  programs, zero winners.  This finishes the small-row probe program,
  which covered the rows no closure, probe or queue entry had touched.
  It does not reach every row at 6 or below: Year 12's size 5 has never
  been searched at size 4, Year 23's stage 2 is still open, every Year 44
  result is void, Years 10 and 28 were screened too short to see a
  record-speed winner, and Years 05, 13, 15, 22 and 56 were left to their
  queue entries and live tests.
- Structural arguments: Year 47 at 3 (the conditional wait is
  irreducible — the leftmost worker must speak unprompted, all others
  must wait; spam-tell forms 0/50), Year 49 at 4 (the trailing step e
  is load-bearing, 0/100 without it), Year 19 at 3 and Year 46 at 2
  (acquire+pass and the forever-loop each need their commands),
  Year 35 at 4 (acquire/compute/write/replace, nothing removable).

## Year 61 at 7 hardening, and the speed-slack survey (2026-08-20)

The README's sole below-world-best row (Year 61 size, 8 against the stat
page's 7) cannot be fixed by tuning the known 7: the distance-writing
walker measures 90% in the model (losses are clock-outs), raising the
propagation bound to 12 reaches only 92.5%, and every other variant
tried (bound 10, cardinal-only walk, west-biased walk) scores 0/200 —
the full 8-direction walk and the <11 bound are both load-bearing.  A
99% seven needs a different algorithm; the vocabulary space at size 7
is too large to enumerate.

Mechanism follow-up (2026-08-25), after a mutation search plateaued at
93.5% (a north-doubled walk list, `nw,w,sw,n,s,n,e,se`): the level
pre-seeds the gradient — a ring of small-value cubes near the boss
(twelve 1s, four 2s, one 3, two 4s) anchors the field, and the other 81
cubes start at 99.  The walker relaxes each square to (previous
square's value + 1), monotonically downward, so `mem1 > 1` is what
stops false 1s propagating off the empty near-boss tiles (a wrong low
write can never be corrected upward — permanent corruption, which is
why removing either bound scores 0), and `mem1 < 11` matches the map's
maximum distance.  A win costs about 7,300 item actions of relaxation
churn; the ~6% losses are the random-mixing tail not finishing under
the office clock.  Within this design family the ceiling is ~94%; a
99% seven needs propagation that is systematic rather than stochastic,
and no seven-command form of that is known.  That 93.5% was later
voided (its step list named `n` twice; see the repeated-directions
section below), leaving the published seven's rate as the family's
best.  (Confirmed 2026-09-28: with the clock lifted, the published seven
finishes all 1000 test worlds, so its losses are purely slowness.)

A frames-versus-displayed survey of every speed row found the apparent
slack (Years 17, 19, 47, 49, 50, 56) is all cadence-bound — greeting
chains, contended machines, forever-goal observation windows — where
frame cuts cannot move the displayed clock.  The one borderline is
Year 15 speed: 622 frames is 9.95 s of frame time displaying 11, so a
~60-frame walk redesign could plausibly show 10; no deletion exists
(swept), it would need new choreography.

## The never-searched small rows, the trivial-program sweep, and two emulator blind spots (2026-08-21)

First one-command-shorter vocabulary probes over every size row no
closure, probe, or queue entry had ever touched (gate cap at 3x the
incumbent's measured frames — an earlier 30,000-frame ceiling blinded
the slow levels, so Years 30 and 58 were re-run before counting):

- Year 58 at 3 (1,610), Year 30 at 3 (45), Year 32 at 4 (5,632), Year 50
  at 4 (320,892): zero winners each.
- Year 59 at 3: the probe was empty in effect.  The record's only memory
  assignment is its `foreachdir` line, which the probe could not use, so
  none of its 34 programs ever sets a memory (and 4 of them were at the
  record's own size 4).  The natural threes -- the record without its
  guard, the record without its loop, and the unguarded loop over all
  eight directions -- lose in the model.  The 4 stands.
- Year 24 at 4: of 144 programs, 14 won in the model of 2026-08-21.
  Twelve keep an unguarded `giveto s,e`, so each line's first worker
  hands its cube back into its printer, and they lose under the
  2026-09-06 printer rule.  The other two drop only the record's take
  guard and keep its give guard and give word for word (`a: / if e ==
  hole or se == shredder and myitem == something: / giveto s,e / endif /
  takefrom w,s / jump a`, and the same with the take first).  None of
  their gives can land on a printer, and the model wins them every run,
  plain and shuffled, in about 10,250 frames against the record's 6,718.
  They are still not queueable: their item-action counts (5,143 and
  5,111 against the record's 4,553) break the items rule, and each line's
  last worker now aims a bare `takefrom w,s` at its shredder, a take no
  published program makes and the game has never been shown.  The 5
  stands.  (Since 2026-10-18 an empty-handed take at a shredder feeds
  the worker to it, and the model loses both fours every run: each
  line's last worker dies at that bare take and nothing is shredded;
  0/200 plain and shuffled, re-measured 2026-10-26.)
- Year 48 at 3: of 10,143 programs the only four winners are the
  `takefrom s` + nearest-shredder family — the live-rejected
  direct-south choreography riding the instructor-shred false
  positive.  Nothing else at size 3.
- Year 44: void, see below.  (Lifted: the model has dealt the level's
  numbers as the game does since 2026-10-18, and a search by hand found a
  4 that wins every run on 2026-12-22; it heads the queue.)

The all-levels size-1/2 exhaustive sweep (straight pairs, label-jump
loops, one-line if-blocks, one-body foreachdir assignments, and the
`a: jump a` idle loop; 8-trial gate at the same 3x cap, 200-trial
confirm; any >=1 percent win below a level's best would have been a
LowPercent record row): every level from the size-15 record down
through the size-5 tier — zero hits.  No trivial low-percent cheese
hides under any large record.  Stated limit: the 8-trial gate
under-samples sub-10-percent rates; it is a net for big cheese only.

Two emulator blind spots mapped while measuring incumbents: Year 44 is
unscorable as a WHOLE LEVEL (its
low-percent 4, the 99+ size 5 and the 99+ speed 17 all score 0/50 at
full cap — the fashion mechanic is not modelled; every emulator result
on Year 44 is void, including this sweep's).  Year 34 is blind on its
SIZE ROW ONLY: the level models fine (speed row 50/50), but the size-7
record leans on comparison semantics of a nearest-result register
(`c < mem1`, `mem1 == something`) the emulator gets wrong.  Never
seed or screen candidates from either until those are settled live.
(Both are settled in the model since 2026-10-18: it wins the Year 44
records and the Year 34 size row, so candidates of either can be
screened.)

Also closed: a frame-minimizing mutation search over the Year 15 speed
row (96,000 mutants at size <=42, full-win gate) found nothing below
622 frames — the row is locally tight under mutation reach, matching
the survey's "needs new choreography" verdict.

## The counting machines enforce their sequences — direct arrival is dead (2026-08-28, live)

Two live runs killed the whole direct-arrival family and corrected the
model.  The Year 66 "deterministic size 7" (place 1 and 2 on the outer
sensors, one press showing 1,000,002) and the Year 67 size-5 all-nines
press (9,999,999 at one press, target 8,388,608) both FAILED in the
game, despite the first scoring 200/200 locally and carrying an
acceptance claim from the parallel analysis.

What the failures prove, combined with the records that DO win live:
the Year 66 record counts 999,981 → 1,000,002 in exactly 22 clean +1
presses (the goal starts the count at 999,981 — the "million" is
pre-seeded), and it passes; one-shot arrival does not.  So every
counting machine enforces its own full chain — binary 0..15, decimal
+1 from the start value, doubler ×2 from 1 — advancing only on the
exact next value, with any other reading simply ignored (the speed
record flashes mid-carry values between chain steps and still wins
live, so off-chain readings cannot be fatal).  The local model's
decimal counter was arrival-only (too lenient, never exposed by the
incumbent, now fixed to the chain rule); the doubler's strict chain,
written as a guess at initial import, is VINDICATED by the Year 67
refusal.

Withdrawn with this: the Year 66 adjacent-pickup low-percent 6 (same
one-press arrival shape, same death) and every other direct-arrival
idea on the three counter levels.  The parallel analysis's "accepts
direct arrival" claim is falsified — its other leads
stand on separate mechanisms but lose their claimed evidence tier.

## Goal-audit round two: spawn luck, held-cube exemptions (2026-08-23)

- Spawn-luck audit: a single-step no-op run 2,000 trials on every one of
  the 64 levels — zero wins anywhere.  No goal in the corpus is ever
  satisfied by its random spawn at a 0.2-percent-or-better rate, so no
  free size-1 LowPercent row exists.  (The earlier size-1/2 sweep's
  8-trial gate could not see below ~10 percent; this closes that gap.)
- Year 57 held-cube reduction: the neighbor-count goal grades floor
  cubes only (the level's own tip documents the mechanic) and every
  cube starts at value 0, so the goal is equivalently "no two floor
  cubes adjacent" with no writing at all.  Dead on arithmetic: 52
  clustered cubes against 10 hands needs a 42-cube independent set
  that the clusters cannot contain, and the palette has no `nearest`
  for ferrying the surplus into the map's holes.  Do not revisit
  without a new mechanism.
- Year 55: the flower goal requires at least one INTACT ring to grade
  (breaking every flower is a loss, not a vacuous win); solving one
  flower costs the same loop the record already runs.  No exploit.
- The remaining end-state goals (sorted grid, both defrags,
  mode-counts, identify-line, decrypt-left-exit) were re-read with the
  counter-exploit lens: each genuinely demands the work its record
  performs.  One corroboration fell out: the Year 41 goal requires all
  workers gone and its community record culls them by divide-by-zero —
  the same kill mechanism the queued Year 44 static-cull lead relies
  on, so that mechanism is established rather than speculative.

## Repeated directions in a direction list — unpasteable, however well they score (2026-09-02)

A Year 15 harden produced a size-6 form at 99.5% (against the published
six's 95.5%) whose step list named `sw` twice.  In our model a repeated
direction doubles that direction's draw, because a multi-direction step
picks uniformly from the names as written — so the duplicate was doing
real work, and the gain was an artefact.  The game cannot express it:
one command has a slot per direction, so a direction is either named or
it is not, and no published solution in any tier repeats one.  Every
duplicate-bearing candidate is therefore void whatever it measures, and
if the editor silently drops the repeat the program collapses to the
duplicate-free list, which is a different (and separately measured)
program.  The searcher now refuses to generate duplicates.  Casualties:
this Year 15 form, and the Year 61 walker-family ceiling of 93.5%, which
was reached by a step list naming `n` twice and does not stand.

## Year 53 at size 7 — a rarer starter gate does not help (2026-09-02)

The published low-percent seven measures **49.1% over 1000 trials** at
the live clock, so a single point would make it a Solutions50+ row
against a 99%+ eight.  The level gives 100 cubes and demands 100
distinct values, which leaves no slack at all: one worker must make all
99 writes and leave exactly one cube still showing 0, so a second
worker that starts its own count duplicates the low numbers and burns
cubes the leader still needs.  That suggested a rarer starter, and the
suggestion is wrong — the published gate is *already* a single tile
(top row, empty tile to the east, which only the block's north-east
corner satisfies), and moving it further from where the workers spawn
only costs time:

| starter | rate over 200 |
| --- | --- |
| published (block's NE corner) | 52.5% |
| north-west corner only | 47.0% |
| south-west corner only | 42.0% |
| published plus a redundant clause | 52.5% (identical, the clause never binds) |
| left column / top row with a cube east | 0% (never usefully fires) |

Winners average about 73,400 frames against the 87,500 the clock
allows, so this row is a race against time, not against worker
interference: what would lift it is a walk that finds the cubes still
showing 0 faster, especially the last few.  Gate rarity is closed.

## Year 53 at size 7 — a directed walk does not help either (2026-09-02)

Following the gate result above, the other half of the seven was tested:
the starter clause was held fixed and only the walk varied, which costs
nothing in size.  Seven alternatives to the published all-eight list
were measured over 200 runs each, and six of them never win at all,
because a worker that cannot move in every direction never reaches the
one tile where the count can start:

| walk | rate over 200 |
| --- | --- |
| published, all eight directions | 52.5% |
| west, south, north, east | 43.0% |
| the other six (any list dropping a diagonal) | 0% |

So neither the gate nor the walk is the lever on this row.  What is left
is a different program, not a tuning of this one.

A third attempt closed the same way.  The hardening search reported a
seven at 56.0% over 200 runs, which would have cleared the bar, and it
differed from the published row by a three-direction `pickup` list and a
reordered step list.  Re-measured over 400 runs it is **50.2%**, and the
list is inert: the same program with the pickup written five different
ways — one direction, two, or the original three — returns byte
identical results, because the pickup only ever fires on a tile whose
cube is already there, so the list never falls through.  The 56% was
noise.  Two hundred runs cannot separate 50% from 56%, so a tier
decision needs 400 at minimum and 1000 to state, which is what the
published row's own 49.1% rests on.  Year 53 at 7 sits on the bar, and
nothing tried so far moves it off.

(2026-12-25: in the present model the published seven wins 821 of 1,500
runs, 54.7%, so the row has moved to the table of 50 to 99 percent. The
counts from the game do not settle it: the abfipes12 table's file notes
46 of 100 rounds won, and the 14 of 25 on nezhi's own result panel, at
1,234 s, is the fewest a kept completion can show.)

## Year 15 — how much the repeated direction was worth (2026-09-02)

Measured over 400 runs each, holding the published six's body fixed and
varying only its step list.  The repeat was worth almost everything, and
the answer to "what happens if the editor silently drops it" is that the
program becomes a much worse one rather than an equivalent one:

| step list | rate over 400 |
| --- | --- |
| `sw` named twice (the illegal form) | 99.5% |
| the published list | 95.5% |
| `sw` twice plus south | 87.2% |
| `w` named twice | 82.8% |
| the repeat simply removed | 27.8% |
| all eight directions | 16.5% |
| four other duplicate-free lists | 0% |

Two things follow.  A duplicate-bearing candidate is not merely
unpasteable, it is actively misleading, because the duplicate-free
program it would collapse to is a different and much weaker one.  And
this body is extraordinarily sensitive to its walk, which is worth
knowing before reading any single result on this level as structural.

## Year 15 size 5 — held back until the shredder-step rule is settled (2026-09-02)

*Superseded 2026-09-06: the discriminators ran, a step at a shredder
turned out to be refused, and the five was refuted live for a different
reason, an empty-handed give (see the last section).  Kept as the record
of how it was screened.*

The hardening search produced a five that wins **1000/1000** plain and
**400/400** under the shuffled-dispatch screen, against a size record of
8.  It is not queued as a record, because it belongs to the family this
level has already refuted live once.  Screened with the fatal-shredder
rule turned on:

| program | shredder treated as a fence | shredder step fatal |
| --- | --- | --- |
| the size-5 candidate | 100% | **0%** |
| the published 50%+ six | 95.5% | **0%** |
| the published 99%+ eight | 100% | 100% |
| the published speed 42 | 100% | 100% |

So the candidate and the published six stand or fall together, and only
the two deterministic published programs survive either reading.  The
live record looked contradictory — a maintainer's run of an earlier five
reported "again all workers die" — until the community six's own numbers
were read alongside it: abfipes12 reports 16 wins in 25 real-game
attempts on a random seven-direction walk that starts on the shredder
row's north edge.  Workers walking into the blades cannot win 64% of the
time, so the fence reading is what the live record supports.  The two
reports differ in the step they use: the refuted program stepped `n,s`,
where south is nothing but shredder, while the six picks from seven, so
the rule may depend on the step it is given.  Two one-line programs were
queued to settle that in seconds (they ran on 2026-09-06), with the five
behind them rather than in place of them.

Two side results from the same batch, both size 5 and all 400/400 plain
and jittered, so the choice between them is about exposure and speed
rather than reliability: putting the give **inside** the guard runs in
23,200 frames and never hands into a wall, while leaving it outside runs
in 38,600 and does hand into walls at the room's bottom edge, which the
published six's `se != wall` clause exists to prevent.  The inside form
was the one queued.

## Year 62 at size 10 — the neighbourhood is mined out (2026-09-02)

The published 50%+ ten measures 88.5% against a 99%+ row of twelve, so
lifting it to 99% would have been a two-size promotion, the largest on
offer from the tier audit.  A hardening search ran 1,200 generations
over 144,000 distinct programs and moved it once, to 89.5%, then
stopped moving.  The shape of the failure is the informative part: the
best kid in a generation wins **none** of its twelve screening runs, not
some of them, so these are not near misses being filtered out — every
single-edit neighbour of this program is broken.  A rigid program with a
dead neighbourhood will not yield to more of the same search, so the
slot was spent elsewhere.  Year 62 at 10 needs a different design, not a
longer run.

## Year 15 size 4 — the list forms score higher and are still not queued (2026-09-03)

Shrinking the five produced two fours, and the one the search liked best
is the one that cannot be trusted:

    a: / step nw,n,w,sw,s,ne,e,se / pickup nw / giveto se,s / jump a

It measures 99.8% plain and 99.8% screened, and the sibling with the
list written `s,se` reaches 100%.  Both are rejected on construction
rather than on score.  The give is a **list**, whose fall-through past an
unavailable target had not been verified live then, and its first target
is a **diagonal at a machine**, the shape of the give that killed the
Year 21 candidate's givers.  Stacking both on top of an unconditional pickup is
three unverified things at once for a two-point gain.

The list is worth about two points and nothing else.  Measured over 400
runs each, plain and under the shuffled-dispatch screen:

| four | plain | screened |
| --- | --- | --- |
| `pickup nw` + `giveto s,se` | 99.8% | 100.0% |
| `pickup nw` + `giveto se,s` | 99.8% | 99.8% |
| `pickup nw` + `giveto s` | 96.2% | 98.5% |
| `pickup n` + `giveto s` | 97.8% | 98.0% |
| `pickup w` + `giveto s` | 90.5% | 91.0% |
| `pickup nw` + `giveto se` | 75.0% | 74.8% |

The first two rows are one program written two ways (a direction list is
a set; see the next section), measured on two trial streams by the parser
of the day.

Hardening the list-free `pickup n` + `giveto s` form closed the gap
anyway: dropping `e` from its step list lifts it to 992/1000 and 395/400
screened.  The four finally taken to the game was a 997/1000 form of the
same family, refuted live on 2026-09-06 (see the last section); the
fatal-shredder rule these fours were also screened under has since been
retired.

## Direction order is not part of a program (2026-09-03)

A hardening run reported a Year 15 four at 100% one generation after the
same search had reported 99.5%, and the two programs turn out to be the
same one: identical direction sets, written in a different order.  Every
multi-direction list in the published corpus — 27 of them across all
three tiers — is in one fixed order, `nw, w, sw, n, c, s, ne, e, se`,
which is a column-major scan of the eight tiles around a worker.  That
is the order the game stores them in, one slot per direction, so a
program cannot express an order at all and two spellings of the same set
are one program in the editor.

Our draw picks uniformly among whichever named tiles are free, so the
order does not change the distribution either — but it does change which
dice get spent on rejected picks, and every worker shares one stream.  A
reordering is therefore a different sequence of worlds for the same
program, and across a few hundred trials that reads as a one-point
improvement out of nowhere.  The searcher now sorts every list into slot
order, so one program has one spelling, and the queued Year 15 files are
written that way.

## Year 43 at size 8 — its pickup list is inert too (2026-09-03)

Same shape as Year 53.  The hardening search reported a size-8 form at
98.0% over 200 runs using `pickup c,se`.  Over 400 runs it is 97.5%, and
writing that pickup four different ways — with `se`, with `s`, with `e`,
or as a bare `pickup c` — returns byte-identical results, because the
guard already requires a cube on the worker's own tile so the list can
never fall through.  The published incumbent measures 96.8% on the same
400 runs, so the whole gain is inside the noise.  Year 43 needs 99% for
its promotion and is not meaningfully closer than when it started.

## Hand-designed candidates, 2026-09-05 — what the levels actually enforce

A round of candidates built by reading each level's rules rather than by
search.  One improved a row's reliability; the rest failed on mechanics
the published records had already encoded, and each failure pins down a
rule worth knowing before the next attempt.

**Year 30, Fill the Floor — better four, same size.**  The published
50%+ four refills only when a worker stands on one of three diagonal
neighbours of the printer.  Naming all eight sides on the take lifts it
from 61.2% to **92.5% over 1000 runs** (94.5% screened) at the same size
4; cardinals alone collapse to 10.8%, and adding a northward step to the
walk costs 17 points.  Withdrawn 2026-10-18 and never to be pasted: an
eight-square take gathers more things than the game can handle (see the
list at the top).

**Year 13, Injection Sites 2 — what "fill the gaps" means.**  The level
completes only when every row of data is whole and nobody holds a cube.
The model once passed a row whenever the span between its outermost
cubes had no gap, so the 84% six "won" by pushing each gap west, one
tile per visit, until it fell off the row's end, while its carriers kept
the cubes they re-picked; it is withdrawn (see the list at the top).
Two earlier designs died on the walk instead:
- a **five** that drops only where cubes sit on both sides and never
  re-picks — right about the room, wrong about the walk: any walk that
  can revisit rows 9 and 11 also reaches the hole row and a worker's
  death loses a cube for good; any walk that cannot scores 0/400 (best
  15%);
- a **six** re-picking from the far side to reverse the drift (17.5%,
  mirror 14.8%): an empty worker standing on a gap cannot drop but still
  executes the pickup, steals a cube, and gaps multiply.

**Year 31, Checkerboard — parity does not survive a machine.**  A
diagonal-only walk keeps a worker's tile parity, and the printer's
diagonal neighbours have the target parity, so a diagonal-only take
should arm only the right half of the crew and a four should fill the
board.  Every variant scored 0/400, and the position log shows why: a
`takefrom` from a diagonal walks the worker to the printer's front, a
cardinal move that flips parity, after which the crew dies in the
odd-parity holes.  (A walk-in was also the first reading of the Year 21
candidate's live deaths; that reading is unconfirmed.)  The record's guarded `step w,e` is the parity restore
after that walk-in, and it must be guarded because unguarded it flips
parity every loop — so six is the floor for this mechanism.

**Year 23, Sorting Hall — one guard is not two.**  Replacing the
record's two guarded single steps with one guard and a two-direction
step (four commands) scores 0/400 against the record's 400/400: a pair
that steps apart instead of swapping leaves both comparisons reading
empty tiles, and the line freezes scrambled.

**Re-derived as tight by hand:** Years 14, 18, 21, 25, 29, 32, 33, 41
and 50 — in each, every command of the record does something no smaller
program in that palette can replace (a second traversal step, a
serialisation loop, a stashed value, a parity fix, a timing guard).

## Refuted live 2026-09-06 — machines kill in two ways the model did not know

Five programs went into the game and settled three rules at once.  The
emulator now carries all three, and its census over every published
solution is unchanged in every row, so nothing else rested on the old
behaviour.

**A step aimed at a machine is refused, not fatal.**  Two one-line
programs decided it.  `step s`, from the row directly north of Shred
Lines' shredders, leaves the whole crew standing still; `step n,s` just
wanders.  Nobody dies either way.  The fatal-step reading — carried since
a maintainer reported a crew wiping out on this level — is dead, and
with it the screening rule built on it.

**An empty-handed give hands the worker over.**  A `giveto` aimed at a
shredder with nothing in hand feeds the *worker* to it.  That is what
killed the crew in the old report, and it is what kills these two:

- **Year 15 size 4** (`step … / pickup n / giveto s / jump a`), 997/1000
  in the model, refuted live — the give runs every loop and most loops
  the pickup found nothing.
- **Year 15 size 5**, 1000/1000 in the model, refuted live for the same
  reason: its guard admits `s == shredder` with empty hands.

Handing yourself over means walking into the maw, so a room that forbids
walking cannot kill you this way — Budget Brigade 2's published record
gives empty-handed at a shredder every run and its crew survives.  That
asymmetry is what pins the rule down.

**A printer takes nothing, and feeding it a cube destroys it.**  Year
26's relay six — 993/1000, the flagship candidate for weeks — was
refuted live when its `giveto n,s` fell through onto the printer and
ended the run.  So give-list fall-through is real, exactly as the queue
warned, and the hazard is what the list falls *onto*.  All three Year 26
relay forms are withdrawn: the primary and the diagonal arm both name a
direction that can resolve to the printer, and the fallback measures
1/20 under the corrected rules.

(Decoded on 2026-10-18: the relay six's `giveto n,s` named the printer,
and a give list takes a printer before any worker, so it went there
whatever the receiver did; nothing fell through.  The refutation and the
rule below stand; see the 2026-10-18 section.  The fallback's `giveto
n,s` names the printer too, and the model, which follows that rule,
loses all three forms every run: 0/200 plain and shuffled each,
re-measured 2026-10-26.)

What this costs: the Year 15 size row stays 8 and Year 26 stays 7.  What
it buys is a model that predicts the one program on Shred Lines with a
real live rate — the community six wins 16 of 25 attempts and now models
at 82.5% over 400 runs, where before it read 95.5%.  A re-audit of every
50%+ row on the corrected engine moved that row and no other, which is
exactly where these rules should land.

**Rule for future candidates:** never queue a program that can reach a
`giveto` empty-handed beside a shredder in a room where walking is
allowed (since 2026-10-18: in any room, and an empty-handed `takefrom`
at a shredder too), and never queue a give whose direction list can
resolve onto a printer (since 2026-10-18: one that names a printer).
(Since 2026-09-28 the working rules allow one narrow exception to the
first: losing that worker cannot fail the level, and the model, which
includes the loss, still wins every run; the entry must say so.)

## Year 9 at size 4 — the rising diagonal does not count (refuted live 2026-08-14)

The exhaustive search's one hit on Dynamic Angles,
`a: / step ne,sw / pickup e / drop / jump a`, scored 74% in the model at
the time: each touch moves a cube one square west, and the anti-diagonal
walk confines every worker to one line, so the cubes pile onto a diagonal
through the anchor cube.  In the game it built exactly that line, rising
to the right, and the level stayed open: the game only accepts the line
that descends to the right from the anchor, which is the one the
published five builds.  The model now requires that slope and scores
this four 0/1000.  (This entry was missing from the ledger until
2026-09-28.)

## Year 26 all-left low-percent size 3 — withdrawn under the 2026-09-06 printer rule

`a: / takefrom s,e / giveto w,n,s / jump a` relays every sheet to the
left-hand shredder and wins when the first 20 sheets are all below 50,
about one world in 524,288.  Its give list names the printer's own
square, so whenever the preferred receivers are busy the list falls
through onto the printer and destroys it, which is exactly how the relay
six died in the game.  Its evidence also predates that rule.  Withdrawn
from the parked list on 2026-09-28, and its paste file deleted.  (Decoded
on 2026-10-18: no list falls through, and a give list that names the
printer and no shredder goes to the printer at once, so the withdrawal
stands.)

## The 2026-10-18 rule review — what the decoded game changed

A review of the emulator against the game's own code landed 23 changes on
2026-10-18.  Four of them revise conclusions recorded above.

- **Give and take lists do not fall through.**  A list settles its target
  once, when the command comes up: a give asks for a shredder, then a
  printer, then the first worker listed, else the first thing; a take asks
  for a printer, then a shredder, then the first worker.  A worker listed
  first decides even when one listed later would do.  The Year 26 relay
  six's `giveto n,s` named the printer, so it went there whatever the
  receiver did.  Every refutation above stands, and so does the rule never
  to queue a give that can reach a printer; the mechanism was misread.
- **No room makes an empty-handed give at a shredder safe.**  The game
  feeds the worker to it in every room, a no-walk room included, and an
  empty-handed `takefrom` at a shredder does the same.  The no-walk
  exception the model used to make came from Budget Brigade 2's published
  seven, which still wins every run in the corrected model.
- **Year 48's two shortcuts the live game rejected now lose in the model
  too.**  Community Training Day waits for the instructor's shredder to
  eat a cube while somebody stands on the leftmost student's starting
  square, and is then graded on the cubes shredded, not on who printed.
- **The two Year 44 records now win in the model.**  Unique Fashion
  Party's run start deals 0..randmax once each to the first cubes it meets,
  so the rare-luck reading the model needed for them is gone.

## Overtaken by rows taken from another table (2026-11-22)

Twenty-two rows of the record table were replaced on 2026-11-22 with
programs from the abfipes12 table.  Two queued speed tie-breaks are
larger than the rows that replaced their incumbents, so neither can
take a row any more; their paste files are deleted.

- **Year 58, Good Neighbors — the list merge at 102.**  It turned the
  105-command record's `if mem2 == nothing: pickup ne / else: pickup nw
  / endif` into the one list `pickup nw,ne`, paste only.  The row is now
  a 99-command program at 2 s.  The merge was never run in the game; in
  the model it ran frame for frame with the 105-command program (187
  frames, 1000 plain wins in 1000, 844 shuffled).
- **Year 68, Goodbye, Humans! — the tell-only ladder at 170 and 171.**
  It deleted one or both of the 172-command record's two consecutive
  `tell everyone hi` commands.  The row is now a 153-command program at
  16 s.  The ladder was parked on 2026-10-20: the 172-command program
  failed its three live attempts on 2026-08-22 and the 171 rung its
  one, and the model, which wins the 172-command program every plain
  run, lost both rungs every run.

## Year 59 speed tie-breaks at 132 and 128 — superseded by the 124 (2026-12-05)

The Year 59 speed tie-break was queued at 132 on 2026-11-24 (the two
`step nw` of the last branch of the record's `foreachdir n` block
deleted) and at 128 on 2026-12-04 (those two and the join of that
block's first two branches).  Each completed on the game's own code
after 435 ticks, 6.96 s.  On 2026-12-05 the candidate at 124 took their
place: it makes both edits and joins the top's tests for 3 and 4 as
well, in the same 435 ticks, so neither smaller set of edits is worth a
live run of its own, and their paste files are deleted.  The queue's
entry keeps the 126 and the 130 as fallbacks because they run in fewer
ticks (432 and 429).

## Year 30 speed tie-breaks at 216 and 217 — superseded by the 214 (2026-12-05)

The Year 30 speed tie-break was queued on 2026-11-24 at 216 (the record
less a `step se` and a `step ne`, each standing between a
`takefrom mem4` and a `step mem2`; 5,123 ticks on the game's own code)
with a fallback at 217 (the `step se` alone; 5,121).  On 2026-12-05 the
record's flag turned out to give way to a direct look, two commands
smaller at no cost in time, and the ladder was rebuilt on it: the 214,
the 215 and the 216 run the 5,123, 5,121 and 5,120 ticks that the old
216, the old 217 and the record ran.  The two older paste files are
deleted.

## Year 42 speed tie-break at 140 — superseded by the 115 and its fallbacks (2026-12-14)

The Year 42 speed tie-break was queued at 140 on 2026-12-05: the record
less the first `if mem1 == mem2:` of its walk north, the third and the
fifth `mem2 = nearest datacube` of that walk, and further down an
`else:` with a lone `step n` under it.  On 2026-12-14 a candidate at 115
took its place, with fallbacks at 130 and 139.  Every edit of the 140 is
inside the 115, and the 139, which only looks after every second step of
the walk, is smaller than the 140 and sooner: over 5000 plain and 5000
shuffled worlds both win every run, the 140 at a mean of 73.040 s and
73.024 s, the 139 at 72.869 s and 72.851 s, for the record's 73.114 s
and 73.077 s.  On the game's own code the 140 had completed after 4,375,
4,485 and 4,607 ticks in three runs, each begun on the cube numbers of
one world.  It is not worth a live run of its own, and its paste file is
deleted.

Three other trims of that walk were measured the same day and not
queued.  (1) The 139's edit with the second stage's diagonal step
deleted (`if mem1 < 3 or mem1 > 6:`, everything under it and its
`else:`, fourteen commands) gives a 125 that wins 4,995 of 5000 plain
worlds and 4,997 shuffled.  Its outer workers end their walks a column
further out, and when all five have come to walk the same column, the
third from one side wall, with the last cube in the column along the
other wall, `nearest` answers with the label at the foot of their own
column from every square they look from, and the run never ends.  On the
game's own code it completed in five worlds of five (4,482, 4,482,
4,552, 4,577 and 4,464 ticks, the model's counts); the 115 is smaller
and loses no world.  (2) The 139's edit with the second stage's `else:`
and `step n` deleted gives a 137 that wins every world and completed on
the game's own code after 4,369, 4,482, 4,591, 4,577 and 4,464 ticks;
the 130 is smaller and sooner.  (3) Reading the remembered cube afresh
after the first stage's step (`mem1 = nearest datacube`) and picking a
cube numbered above 9 up at once loses a fifth of all worlds: a pickup
at a slot that `nearest` filled turns to the next nearest cube when its
own is taken on the way, and the next nearest can be a label.  The
record's `mem1 = set mem2` in front of its `pickup mem1` is what keeps
its pickups off the labels, and every trim queued keeps it.

## Year 38 speed tie-breaks at 140 and 141 — superseded by the 134 and 135 (2026-12-15)

The Year 38 speed tie-break stood in the queue from August 2026 as a 140
with a fallback at 141.  The worker that starts in front of the shredder
walks a column: `step w`, five `step n`, `step e`, `step w`.  The 141
deletes the first `step w`, which the wall refuses, and the 140 the
`step e` as well, which puts that worker 41 ticks ahead.  On 2026-12-15
a 134 with a fallback at 135 took their place.  The 135 makes the 141's
edit and two more (the record's shortcut for a first cube that says 0,
and the last of its five tests for a neighbour with empty hands); the
134 makes the 140's edits and the same two.  Over 5000 plain and 5000
shuffled worlds each new program wins what its older one wins: the
record 4,992 and 4,992 runs, the 141 4,992 and 4,992, the 135 4,992 and
4,992, the 140 4,962 and 4,963, the 134 4,962 and 4,961.  On the game's
own code, each run begun on one world's cube numbers, the 140 and the
141 completed in five worlds of five on the record's own ticks (632,
720, 676, 661 and 644).  They are larger than the new pair and no safer,
so their paste files are deleted.

The same measurement put the two smaller trims of 2026-12-05 under the
README's 99% for the main table: the 125 wins 98.4% of 5000 plain worlds
and the 123 97.8%, where 1000 worlds had read 98.8% and 98.5%.  They are
not superseded, being smaller still, and stay in the queue's Year 38
entry, marked as candidates for a Solutions50+ row only.

## Year 67 speed ladder at 205 to 209 — overtaken by a row taken from another table (2026-12-15)

The Year 67 speed row was commonnickname's 210-command program at 41 s,
and a ladder of five trims stood parked in the queue against it.  After
the opening `pickup ne; step n` it deleted the three consecutive
`mem2 = set c` commands, and in loop `j`, after `step mem3; step e`, the
two consecutive `tell everyone hi` commands, one command per rung: the
209 one tell, the 208 one store as well, the 207 the second tell, the
206 a second store and the 205 the third.  On 2026-12-15 the row went to
the abfipes12 table's 221-command program at 40 s, motlin and
commonnickname's, so a trim that keeps 41 s can take no row any more.
The five paste files are deleted.

The ladder was dead before that.  The two tells are the presser's
clock, not padding: the program has no `listenfor`, but the tells make
loop `j` last exactly 127 frames, the length of the writers' digit
cycle, and the pads show the full number for only 11 frames of each
cycle.  With one tell gone the presser's lap is 85 frames (43 with both
gone), so most presses read part-written or empty pads; Decimal Doubler
counts a press only when it reads the next doubling, and any other
reading starts the count again.  Every rung deletes the first tell.  The
ladder was never run in the game.  The model of 2026-10-20 won the
210-command program 20 times in 20 and every rung in none of 20, and on
the game's own code (2026-12-15, with the room's machine counting the
presses itself) the 210-command program completes after 2,602 ticks, its
published 41.632 s, while none of the five rungs completes in 2,800
ticks.  Screen any future Year 67 speed edit on the model first.

## What a paste cannot bring into a level (2026-12-22)

**A command the level lacks.**  The game puts a pasted program through a
check of its own, and one command that the level's palette (COMMANDS.md)
does not list makes it refuse the whole paste: "It uses features that are
not available in this room."  That check, run on the code of the
installed game with each room's own list, refuses these three programs
and takes each room's published size row.  They headed the queue as the
Year 23 paste test and its two sequels, and leave it with their files:

- Y23 size 2 (record 6): `pickup s` / `write 0`.  `write` comes with Year
  32.  Every held cube then reads 0, and a row of equal numbers is in
  order.
- Y16 size 4 (record 6): Neural Pathways' four, `mem1 = nearest datacube`
  / `pickup mem1` / `mem1 = nearest shredder` / `giveto mem1`.  `nearest`
  comes with Year 25.
- Y15 size 5 (record 8): the five of My First Shredding Memory, `mem2 =
  nearest shredder` / `a:` / `mem1 = nearest datacube` / `pickup mem1` /
  `giveto mem2` / `jump a`.  `nearest` again.

In the model, with the palette lifted, each wins every run.  Two players
remember pasting commands that a level lacks (forum posts of 2018 and
2023); they may have had direction lists in mind, which do paste, or
another build of the game.  Whoever sees the Year 23 program taken has a
size record of 2.

**`myitem` before Year 21.**  The paste is taken, but the game reads
`myitem` as a blank on these levels, whatever the worker holds.  A test
on it then always gives the same answer: `myitem == nothing` and `myitem
!= datacube` never hold, `myitem == something` and `myitem != nothing`
always do (four short runs on the game's own code, in the room of Year
15).  The Year 15 seven refuted live on 2026-08-17 shows what comes of
it.  With Year 15's setting all five workers pass over `if myitem ==
nothing`, step at the shredders, give empty-handed and are dead after
129 ticks, as in the live run; with Year 21's setting the same program
shreds the last cube after 2,548, the model's count.  So the refutation
stands, its cause is known, and a `myitem` test is no use on Years 2-20.

## Year 21 - speed tie-break at size 40 (withdrawn 2026-12-22)

The candidate dropped the first `if myitem < 50:` of the record's 41
commands, because "a fresh printer's first sheet is always a 0".  That is
wrong: the game builds each printer with a number already rolled from the
level's range, and the first sheet carries it.  About half of the first
sheets are 50 or more; the record keeps those and the candidate throws
them away.  With the first number rolled, 2,000 worlds give the record a
mean of 19.8 s and the candidate 21.6 s, plain and shuffled alike, and
both win every run.  The run on the game's own code that agreed with the
candidate had been made with printers that start at 0.  The paste file is
deleted.

## Speed rows that two search nights left as they are (2026-12-22 to 24)

Two nights went over nearly every speed row, looking for one displayed
second less.  What was found stands in the queue; the rows below gave
nothing.  A tick is 16 ms.  "Needed" is the longest run that still shows
a second less, "at least" what the workers must spend by the count of
their steps, lifts, looks and waits.  Most of these counts were made by
hand: they are reasons not to search again in the same way, not proofs.

| Year | Record | Needed | At least | Why |
|-----:|-------:|-------:|---------:|:----|
| 4 | 406 | 374 | | without a look all workers shift alike, and only three of the seven reach a hole in time |
| 7 | 232 | 187 | 193 | six steps, a lift and a full drop |
| 9 | 230 | 187 | | the way to the lowest square takes 160, which leaves no time for a look, and without one all five walk alike |
| 10 | 810 | 749 | 754 | the way round both bends |
| 11 | 361 | 312 | 328 | |
| 13 | 370 | 312 | 325 | |
| 15 | 747 | 687 | 699 | |
| 16 | 459 | 437 | | one worker could feed the first cube in time, but only without the look that tells it from the other two |
| 19 | 1,641 | 1,624 | | workers in pairs are slower than single ones |
| 20 | 302 | 249 | | the two far cubes have seven columns to go; the best plan on paper is five ticks late |
| 24 | 2,599 | 2,562 | 2,577 | one look, then 162 ticks for each cube down the line |
| 31 | 1,982 | 1,937 | 1,948 | the printer serves a worker every 65 ticks at best |
| 32 | 1,934 | 1,874 | | open: the best program found takes 1,878 |
| 34 | 551 | 499 | 510 | a smallest cube that lies in the top row |
| 41 | 435 | 374 | | waits that the level itself sets |
| 43 | 1,302 | 1,249 | 1,265 | |
| 47 | 437 | 374 | | waits that the level itself sets |
| 48 | 294 | 249 | 250 | the print, the way back and the last worker's walk |
| 51 | 156 | 124 | 145 | a look, a lift, a write, a step and a drop |
| 55 | 360 | 312 | 260 | open: 52 ticks would be left for all looks and eight additions, the record uses 100 |
| 56 | 794 | 749 | 753 | |
| 57 | 803 | 749 | 750 | the best program found takes 760 |
| 59 | 429 | 374 | 379 | five workers leave a pocket through one square |
| 63 | 373 | 312 | 314 | three lifts, two full drops and seven steps for one worker |
| 64 | 561 | 499 | | whoever switches the units needs a look for every number |
| 65 | 748 | 687 | 694 | |
| 66 | 1,544 | 1,499 | 1,532 | the units' two cubes need 145 ticks a turn |
| 68 | 1,058 | 999 | 1,011 | 47 workers through one hole, 21 ticks each |

Year 40 at 28 s has a plan that fits the time, but it needs 529 lines
where a paste may hold 255.

## Year 23 speed cuts at 21 and 19 — overtaken by the move of their row (2026-12-25)

n05ucc4u's speed program of 23 commands wins 22,488 of 44,000 rounds of
the present model, 51.1%, so its row has moved from the low-percent
table to that of 50 to 99 percent. The rate comes from the model; no
count from the game is known.

Two cuts of it were queued to keep the shown ~14 s with fewer commands.
Without the re-check `if w > myitem: jump d / endif` in the branch above
49 it has 21 commands, and without `if e < myitem: jump h / endif` in
the other branch as well 19. They win 431 and 356 of 1,000 rounds. For
the table of 50 to 99 percent that is too seldom, and a program in the
low-percent table has to beat the row above it, not to tie with it. So
neither can take a row any more. Nobody tried them in the game; their
paste files are deleted.

## Years 23, 36, 37 and 40 — queued programs overtaken by better rows (2026-12-26)

The speed rows of these levels now hold better programs of others (see
QUEUE_HISTORY.md). Five queued programs were measured against the old
rows and cannot take the new ones. Nobody tried them in the game; their
paste files are deleted and stand in this repository's history up to
commit 3d0eb3c.

- Year 23 at 20 commands, with a first step taken without looking: 16.79
  s on average over 8,000 rounds of the model against 17.43 s for the
  old row and 17.02 s for the new one with 9 commands. For 0.22 s and 11
  commands more the game would need about forty kept runs of each to
  show who is faster.
- Year 36 at 173 commands: 47.67 s, as the old row of 210; the new one
  takes 46.84 s with 214.
- Year 37 at 224 commands: 10.77 s, as the old row of 243; the new one
  takes 10.15 s with 243.
- Year 40 at 120 and at 123 commands: the old row of 126 without six or
  three steps that only place a worker before it takes a sheet or sets
  one down. They show its 36 s, but so does the new row with 93.

## What the hunt of 2026-12-27 ruled out

Speed rows for which one displayed second less is out of reach. A tick
is 16 ms; "needed" is the longest run that still shows a second less,
"at least" what the workers must spend by the count of their steps,
lifts, looks and waits. The counts were made by hand, Year 58's by a
full search; twenty-four of them were added on 2026-12-28, Year 63's on
2026-12-29. In Years 30, 39, 40, 53, 61 and 66 the queue's program
already shows a lower second than the row; there the next one after that
is meant.

| Year | Row | Needed | At least | Why |
|-----:|----:|-------:|---------:|:----|
| 3 | 130 | 124 | 129 | three rows down, a lift and a full drop |
| 5 | 175 | 124 | 141 | one worker has six squares to its hole, and the fall takes 15 |
| 7 | 232 | 187 | 199 | six steps, a lift and a drop are too long even without a look |
| 9 | 230 | 187 | 193 | the worker with the longest way needs 160 without a look, and nobody can tell him from the others without one |
| 10 | 810 | 749 | 777 | twelve workers go one behind the other through one square, 30 ticks apart, and the first of them needs a look to know that it is the first |
| 11 | 361 | 312 | 327 | the longest way, ten squares down, takes 294 with the lift and the drop, and one look has to tell the six workers apart |
| 13 | 370 | 312 | 327 | three of the six ways are too long for two looks, and one look cannot tell their workers apart as well as the others |
| 14 | 177 | 124 | 144 | two steps, a lift and a give |
| 15 | 747 | 687 | 699 | 15 cubes on five workers: nine squares deep in all for each at best, three lifts, three gives, and one look to tell who is who |
| 16 | 459 | 437 | | the one shredder takes a cube every 100 ticks, so the first cube must be at its front after 181; only one way is that short, and on it the other two workers get no cube in time |
| 18 | 437 | 374 | | the top cube leaves 17 ticks to spare, no time for a look, and without one all ten walk alike |
| 19 | 1,641 | 1,624 | 1,637 | 37 sheets by five workers: two of them must go round eight times, at 207 ticks a round; a search over hand-overs by the floor (2027-01-01) found no program in time either, and a worker who walks into the shredder is not counted there (tried on 2027-01-02) |
| 24 | 2,599 | 2,562 | 2,591 | a chain gives a cube every 163 ticks, 73 until the first worker has it and 90 for the next one's take, and a cube needs 66 from hand to hand |
| 28 | 3,214 | 3,187 | 3,205 | only the way of the first carrier counts, and the best one saves 9 |
| 30 | 3,963 | 3,874 | 3,896 | the second sheet at 164, then 57 more at 65 each (the queue's program shows 62 s) |
| 31 | 1,982 | 1,937 | 1,961 | 29 sheets at 65 each, the first in hand after 70 |
| 32 | 1,934 | 1,874 | 1,876 | one of the four workers has 13 cubes and must go down four rows |
| 33 | 180 | 124 | 146 | a look, a walk with a lift, and a write |
| 34 | 550 | 499 | 530 | up to one square below the top cube, a look at that one, and down again with the smallest |
| 39 | 2,220 | 1,687 | 1,712 | 25 sheets at 65 each (the queue's program shows 27 s) |
| 40 | 2,311 | 1,749 | 1,782 | 25 sheets at 65 each, then a number and a drop (the queue's program shows 28 s) |
| 41 | 435 | 374 | 423 | the cube that goes twelve squares: a lift, twelve steps, a drop, and then 105 ticks until its worker is gone |
| 43 | 1,302 | 1,249 | 1,264 | 81 cubes, nine for each worker, each with a lift, a number, a drop and a step; the last drop counts from its first tick |
| 44 | 116 | 62 | 67 | a look and a lift |
| 47 | 437 | 374 | 436 | a word to the neighbour takes 74 ticks, and nobody but the two at the ends can know his place before he hears one |
| 48 | 294 | 249 | 250 | the first cube is shredded at 166 at the earliest, and the student who has to wait until then needs 98 more |
| 49 | 863 | 812 | 854 | eight cubes at a beat of 100, the first after three steps |
| 50 | 1,669 | 1,624 | 1,647 | twenty cubes at a beat of 81 |
| 51 | 156 | 124 | 145 | a look at the neighbour, a lift, a write and one step |
| 53 | 1,557 | 1,437 | 1,451 | ten cubes for a worker who has to walk three steps first (the queue's program shows 23 s) |
| 55 | 360 | 312 | 331 | the way to the farthest flower takes 208; then come at least one look, a write and a drop |
| 56 | 793 | 749 | 780 | seven cubes at a beat of 100, the first after a look round, a lift and three steps |
| 57 | 803 | 749 | 757 | 49 cubes need a new number, so nine of the ten workers do five; by a full search over all ways to share them out |
| 58 | 186 | 124 | | at least twenty cubes must go, one for each worker, and no set of twenty or twenty-one can be carried apart in time |
| 59 | 429 | 374 | 403 | five workers have to pass one square, 27 ticks apart at best, and the way behind it takes 258 |
| 61 | 994 | 874 | | the best sharing of the 81 cubes that a long search finds, with nobody in anybody's way, takes 916 (the queue's program shows 14 s) |
| 63 | 373 | 312 | 313 | nine gaps for four workers: one of them lifts three cubes, sets three down and walks at least seven squares |
| 65 | 748 | 687 | 694 | by a proof over all plans, cubes put down on the way and cubes taken into a hole included |
| 66 | 1,544 | 1,437 | 1,459 | the room has seven cubes, so the last digit has two, and a cube needs about 144 ticks from one use to the next (the queue's program shows 23 s) |
| 68 | 1,058 | 999 | 1,008 | 47 workers through a neck one square wide, 21 ticks each |

Size rows:

- Years 2, 3, 4: every command is needed, and the time is the least that
  they allow.
- Year 6 at 7 commands: every way of joining three or four steps by
  tests and jumps was tried; none wins surely.
- Years 9 and 11 at 5 commands and Year 14 at 4: the shown times are the
  least there are.
- Year 10 at 5 commands: no other pair of step lists works than `w` and
  `n,s`, so only the condition could be better; at 4 commands it is
  impossible.
- Year 24 at 4 commands: the first worker must never give and the last
  never take, and with one test a give or a take always follows
  unguarded.
- Year 26 at 5 commands: the two workers at the ends both need a give of
  their own.
- Years 25, 28 and 29 with a command fewer: without walking, both slots
  and both errands are needed.
- Year 31 at 5 commands with every second worker standing at the
  printer: too slow for the clock.
- Year 33 at 6 commands, or in a straight line of 7: no order settles
  all four cases.
- Year 41 at 6 commands: one condition of eight terms cannot tell the
  target squares from the others.
- Year 42 at 8 commands with one block for the lift, the give and the
  calculation: the give right after the lift hands the cube to whoever
  stands south.
- Year 62 from the row's 12 commands down to 11: none of 24,000 programs
  wins. The best eleven come from the ten commands of the lower table
  and win 98 rounds of 100.
- Year 63 at 8 commands: 4.1 million programs with loops of the same
  kinds, none wins.
- Years 64 at 7, 65 at 13, 66 at 10 and 67 at 12 commands: a blind
  search over 100,000 to 190,000 programs each, and none came near.

Plans that were built, or reckoned through, and lost to the present
programs:

- Year 21 with the quick change of workers at the printer that Years 39
  and 40 live on: a worker who takes by direction is pushed across the
  square in front and out on the other side, and is not served. It works
  only for a take by memory, and this level has none.
- Year 25 under 128 s: handing a cube to a colleague in place of
  queueing, or keeping the near cubes for the end, came to 8,149 ticks
  at best, the queue's program takes 8,056. Whoever looks for the
  nearest cube on the right side of the room finds one there, so the
  near cubes always go first. Of the 76 cubes 22 lie so far away that
  six workers cannot bring one every 100 ticks, and they come last
  whatever is done. A small model of the room tried millions of orders
  of near and far trips and always ended at the same best time, with the
  shredder standing idle for more than 300 ticks near the end.
- Year 52, adding the partner's part by counting two counters on in
  step: about 21 ticks for each unit, but the part is read from the cube
  in the partner's hands and changes as soon as the partner writes its
  own sum, so both have to count equally long, and nothing is gained
  over the calculation.
- Year 60, every cube moved only twice: first straight to the columns of
  its number, then into the row in order, from both ends at once. The
  program fits into 252 lines, but takes 3,632 ticks on average where
  the row takes 2,927, and wins 32 rounds of 100. The first part needs
  2,045 ticks, not the 850 of the plan, because the workers walk 12
  squares a cube and not 7.
- Year 60, changes to the row's own program: a dozen were measured, from
  an earlier turn to a second exchange between the halves, and none is
  faster. Its time hangs on one small cube far in the east, which comes
  west at about 250 ticks a square.
- Year 61 in 8 commands with a memory for one tick in place of a
  calculation after every step: 47,099 ticks, the row takes 38,491. On
  every step away from the door it writes a number again that was right.
- Year 57 in 8 commands and Year 61 in 7: all lists of directions for
  the step were tried, and the present ones are the best.
- Year 55 at 4 s: the adding of eight numbers would have to take 52
  ticks, and the row needs about 100. Letting time do it, as in Year 54,
  needs a sixth worker with nothing else to do.
- Year 23 in one-way lanes: the small numbers walk west in one row, the
  great ones east in another, and both file into the row between, which
  the wall and the boss's desk bound to exactly twenty squares. The
  lanes jam: whoever looks or waits holds up everybody behind, and a
  worker who waits for a square does not see the next one who passes.
  The best forms took 1,220 to 1,370 ticks on average and won at most
  one round in twelve within 48 s; the row takes 1,065 ticks and wins
  them all. Without lanes, each half sorting itself by changing places,
  one half alone needs about 1,000.
- Year 36 with cubes shared freely: a shredder asks only for the
  smallest cube of its own column first and for no smaller one after
  that, so whoever is done early could fetch from other columns. It
  saves 26 ticks of 2,585 and loses 6 to 12 rounds of 100, because two
  workers go for the same cube; and a worker cannot look up later what
  its shredder ate last, for a remembered cube loses its number when it
  is shredded.
- Year 42 with some near cubes left for the end: the last ways are the
  longest, and every worker stands idle for about 230 ticks at the end.
  But whichever columns keep their lowest cube until then, the round
  gets 38 to 110 ticks longer.
- Year 36 at 38 s, first version: an owner who needs a cube that is
  still on its way tried again and again to lift it. In the model it won
  every round, but on the game's own code it hung for good in one round
  of five: when such a lift comes up in the very tick in which the
  carrier begins to put the cube down, the lift is taken up, ends
  without the cube, and nobody can lift that cube any more. The model
  does not know that yet. A step at the cube before the lift cures it,
  since that step waits until the carrier has left the square. In the
  queued program nobody waits for a carried cube any more.

In the table of 50 to 99 percent, luck cannot replace a look in Years 3,
4, 5, 6, 7, 9, 14, 16, 18, 20, 32, 41, 48, 51, 57, 59, 63 and 68: either
the way alone takes too long, or every worker would have to draw right
at once.

## Overtaken by records that the game has kept (since 2026-12-26)

Rows and queued programs that lost their aim when the game kept a new
record of the queue. Nobody tried the queued ones in the game; their
paste files are deleted and stand in this repository's history.

- Year 44 at 4 commands under 50 percent (2026-12-26): abfipes12's
  program won 10 of 50 rounds in the game and about one in fourteen in
  the model. The main table's row has 4 commands now that win every
  round, so its row and its entry in the queue go.
- Year 30 at 212 commands (2026-12-26): it showed the 81 s of the former
  row with fewer commands than its 218. The new row shows 63 s.
- Year 43 at 8 commands in the table of 50 to 99 percent (2026-12-26):
  dmr's program won 144 of 150 rounds in the game, at 850 to 931 s. The
  main table's row has 7 commands now that win every round, so its row
  goes.
- Year 52 at 185 commands (2026-12-26): it showed the 33 s of the former
  row with fewer commands than its 213. The new row shows 29 s.
- Year 54 at 99 commands (2026-12-26): it showed the 42 s of the former
  row with fewer commands than its 101. The new row shows 39 s.
- Year 60 at 132 commands (2026-12-26): it showed the 54-62 s of the
  former row with fewer commands than its 145. The new row shows ~46 s.
- Year 26 at 53 commands (2026-12-26): it showed the 60 s of the former
  row with fewer commands than its 54. The new row shows ~59 s.
- Year 63, 96 s at size 10 (2026-12-30): the second choice for the row
  that is now held by 9 commands at 149 s.
- Year 54, speed 38 at size 231 (2026-12-30): the second choice for the
  row that is now held by 190 commands at 28 s.
- Year 42, speed tie-break at size 103 (2026-12-30): the second choice
  for the row that is now held by 191 commands at 65 s.
- Year 40, yifeixuer speed at size 76 (2026-12-30): the second choice
  for the row that is now held by 174 commands at 28 s.
- Year 39, speed tie-break at size 102 (2026-12-30): the second choice
  for the row that is now held by 143 commands at 27 s.
- Year 67, speed 38 at size 221 (2026-12-30): the second choice for the
  row that is now held by 222 commands at 36 s.
- Year 67, speed tie-break at size 208 (2026-12-30): the second choice
  for the row that is now held by 222 commands at 36 s.
- Year 29, speed tie-break at size 153 (2026-12-30): the second choice
  for the row that is now held by 251 commands at 48 s.
- Year 22, speed 5.3 at size 25 (2026-12-30): the second choice for the
  row that is now held by 138 commands at 4 s.
- Year 53, speed tie-break at size 240 (2026-12-30): the second choice
  for the row that is now held by 167 commands at 23 s.
- Year 61, speed tie-break at size 225 (2026-12-30): the second choice
  for the row that is now held by 222 commands at 14 s.
- Year 25, speed tie-break at size 26 (2026-12-30): the second choice
  for the row that is now held by 180 commands at 128 s.
- Year 66, speed 23 at size 243 (2026-12-30): the second choice for the
  row that is now held by 230 commands at 23 s.
- Year 30, speed 62 at size 134 (2026-12-30): the second choice for the
  row that is now held by 118 commands at 62 s.
- Year 21, speed tie-break at size 32 (2026-12-30): the second choice
  for the row that is now held by 84 commands at 17-18 s.
- Year 38, speed tie-break at size 125 (2026-12-30): the second choice
  for the row that is now held by 180 commands at 9-10 s.
- Year 41, speed tie-break fallback at size 43 (2026-12-30): the second
  choice for the row that is now held by 42 commands at 6 s.
- Year 40, speed 29 at size 153 (2027-01-01): the second choice for the
  row that is now held by 174 commands at 28 s.
- Year 66, speed tie-break at size 222 (2027-01-01): it showed the 24 s
  of the former row with fewer commands. The new row shows 23 s.
- Year 62, speed 10 at size 219 (2027-01-01): the game had kept it on
  2026-12-26, but its lead over the row was too small to show in a few
  tries, so it stood aside. The new row takes 9.6 s on average, this one
  10.4.
- Year 62, speed tie-break at size 193 (2027-01-01): it kept the former
  row's 9-12 s with fewer commands. The new row shows 9-10 s.
- Year 62 in the table of 50 to 99 percent, speed 9 at size 221
  (2027-01-01): it won 58 percent of its rounds at 9.4 s on average. The
  main table's new row wins 99.6 percent at 9.6, and both show 9 s most
  of the time.
- Year 60 in the table of 50 to 99 percent, speed 43 at size 202
  (2027-01-01): it gave up in slow rounds and took 43.7 s on average.
  The main table's new row takes 41.6.
- Year 38, community speed 6-7 at size 122 (2027-01-01): it was to
  confirm the row of the table of 50 to 99 percent that is now held by
  106 commands at 5 s.
- Year 54, speed 28 at size 200 (2027-01-01): kept three times by the
  game at 28.59, 28.76 and 29.06 s, no better there than its row (28.94,
  28.78 and 28.60 s); overtaken by 201 commands at 27.9 s on average.
- Year 54, speed 27 at size 196 (2027-01-01): kept twice by the game,
  but at 28 s (28.09 and 28.25), where the row's 201 commands showed 27
  (27.59 and 27.60). Over 6,000 rounds of the model it takes 27.83 s on
  average against 27.90: too little for the game to show, so the row
  stays. A third version with 203 commands takes 27.74 s and wins 99.0
  to 99.3% of its rounds.
