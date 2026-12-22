# Solutions to Try in the Real Game

Programs that should take a row of the record table and only need the
game to confirm it.  The play list opens with a size record; after it
come the speed rows, from the shortest run to the longest.  Each line
links the program to paste, and the entry further down says what was
changed and why it should hold.

Rejected and superseded experiments are in
[REJECTED_APPROACHES.md](REJECTED_APPROACHES.md).  The dated notes on how
the figures below came about, one model update after another, are in
[QUEUE_HISTORY.md](QUEUE_HISTORY.md).

## How to test one

1. Copy the level's present program out first, with the editor's copy
   button: a paste replaces it.
2. Run the record (the README's row) once and note the speed it shows.
   That is the control.
3. Open the candidate's file, select all, copy, and paste it into the
   level's editor.  The editor must show the size the file's name gives.
4. Run it, and after the win let the game play its 25 random rounds.  The
   completion counts once the panel records size and speed.  The candidate
   takes the row if the speed shown is no slower than the control's; if it
   shows more, try the next one in the line.
5. After a failed round go back to the elevator before the next try: until
   you leave the level the game replays the room that failed.
6. Note the size, the speed, completion or failure and the number of the
   attempt, best with a screenshot of the panel.

The game stops a run after 1,400 seconds, so a run still going then has
failed.  A win here is evidence, not proof: a candidate leaves this file
when the game keeps a completion, or when it fails live.

## Play list

One new size record, and seventeen speed rows that keep the record's shown
speed with fewer commands.  Every candidate was run beside its record in
the model, over at least 1,000 worlds plain and 1,000 with the workers'
turns shuffled, and on the game's own code.  The runs add up to about nine
minutes, and as much again for the controls (the first line needs none: a
completion at 4 commands is the record, whatever it shows).

|  # | Level | The record | Try | If it shows more | Mark |
|---:|:------|:-----------|:----|:-----------------|:-----|
| 1 | Year 44 - Unique Fashion Party | 5 commands (size), 10 s | [4](<SolutionsToTry/Year 44 - Unique Fashion Party - size 4.txt>) | - |  |
| 2 | Year 58 - Good Neighbors | 99 commands, 2 s | [97](<SolutionsToTry/Year 58 - Good Neighbors - speed tie-break at size 97.txt>) | [98](<SolutionsToTry/Year 58 - Good Neighbors - speed tie-break fallback at size 98.txt>) |  |
| 3 | Year 55 - Data Flowers | 234 commands, 5 s | [228](<SolutionsToTry/Year 55 - Data Flowers - speed tie-break at size 228.txt>) | - |  |
| 4 | Year 41 - Image Decrypter | 44 commands, 6 s | [42](<SolutionsToTry/Year 41 - Image Decrypter - speed tie-break at size 42.txt>) | [43](<SolutionsToTry/Year 41 - Image Decrypter - speed tie-break fallback at size 43.txt>) |  |
| 5 | Year 59 - Glory Hole | 134 commands, 6 s | [124](<SolutionsToTry/Year 59 - Glory Hole - speed tie-break at size 124.txt>) | [126](<SolutionsToTry/Year 59 - Glory Hole - speed tie-break fallback at size 126.txt>), then [130](<SolutionsToTry/Year 59 - Glory Hole - speed tie-break fallback at size 130.txt>) |  |
| 6 | Year 38 - Seek and Destroy 3 | 142 commands, 9-10 s | [134](<SolutionsToTry/Year 38 - Seek and Destroy 3 - speed tie-break at size 134.txt>) | [135](<SolutionsToTry/Year 38 - Seek and Destroy 3 - speed tie-break fallback at size 135.txt>) |  |
| 7 | Year 37 - Dangerous Spreadsheeting | 243 commands, 10-11 s | [233](<SolutionsToTry/Year 37 - Dangerous Spreadsheeting - speed tie-break at size 233.txt>) | - | 📋 |
| 8 | Year 62 - The Sorting Floor | 216 commands, 9-12 s | [212](<SolutionsToTry/Year 62 - The Sorting Floor - speed tie-break at size 212.txt>) | - |  |
| 9 | Year 61 - Lazy Pathways | 231 commands, 15 s | [229](<SolutionsToTry/Year 61 - Lazy Pathways - speed tie-break at size 229.txt>) | [230](<SolutionsToTry/Year 61 - Lazy Pathways - speed tie-break fallback at size 230.txt>) |  |
| 10 | Year 68 - Goodbye Humans | 153 commands, 16 s | [150](<SolutionsToTry/Year 68 - Goodbye Humans - speed tie-break at size 150.txt>) | [151](<SolutionsToTry/Year 68 - Goodbye Humans - speed tie-break fallback at size 151.txt>), then [152](<SolutionsToTry/Year 68 - Goodbye Humans - speed tie-break fallback at size 152.txt>) |  |
| 11 | Year 66 - Decimal Counter | 232 commands, 24 s | [231](<SolutionsToTry/Year 66 - Decimal Counter - speed tie-break at size 231.txt>) | - |  |
| 12 | Year 52 - The Mode Code | 213 commands, 33 s | [200](<SolutionsToTry/Year 52 - The Mode Code - speed tie-break at size 200.txt>) | - |  |
| 13 | Year 40 - Printing Etiquette 2 | 126 commands, 36 s | [93](<SolutionsToTry/Year 40 - Printing Etiquette 2 - yifeixuer speed at size 93.txt>) | [120](<SolutionsToTry/Year 40 - Printing Etiquette 2 - speed tie-break at size 120.txt>), then [123](<SolutionsToTry/Year 40 - Printing Etiquette 2 - speed tie-break fallback at size 123.txt>) |  |
| 14 | Year 36 - Seek and Destroy 2 | 210 commands, 46-47 s | [176](<SolutionsToTry/Year 36 - Seek and Destroy 2 - speed tie-break at size 176.txt>) | [179](<SolutionsToTry/Year 36 - Seek and Destroy 2 - speed tie-break fallback at size 179.txt>), then [182](<SolutionsToTry/Year 36 - Seek and Destroy 2 - speed tie-break at size 182.txt>) |  |
| 15 | Year 29 - Biometric Access | 200 commands, 52 s | [199](<SolutionsToTry/Year 29 - Biometric Access - speed tie-break at size 199.txt>) | - |  |
| 16 | Year 60 - Understaffed Sorting | 145 commands, 54-62 s | [139](<SolutionsToTry/Year 60 - Understaffed Sorting - speed tie-break at size 139.txt>) | - |  |
| 17 | Year 42 - Important Email Organization | 145 commands, 72-74 s | [115](<SolutionsToTry/Year 42 - Important Email Organization - speed tie-break at size 115.txt>) | [130](<SolutionsToTry/Year 42 - Important Email Organization - speed tie-break fallback at size 130.txt>), then [139](<SolutionsToTry/Year 42 - Important Email Organization - speed tie-break fallback at size 139.txt>) |  |
| 18 | Year 30 - Fill the Floor | 218 commands, 81 s | [213](<SolutionsToTry/Year 30 - Fill the Floor - speed tie-break at size 213.txt>) | [214](<SolutionsToTry/Year 30 - Fill the Floor - speed tie-break fallback at size 214.txt>), then [215](<SolutionsToTry/Year 30 - Fill the Floor - speed tie-break fallback at size 215.txt>), then [216](<SolutionsToTry/Year 30 - Fill the Floor - speed tie-break fallback at size 216.txt>) |  |

## How to read the entries

- A *frame* is one of the game's ticks of 16 ms.  The speed the game shows
  is the mean over the winning rounds of its 25 random tests, cut to whole
  seconds, so 185 frames show 2 s and 188 show 3.
- *Plain* runs keep the workers' turns in the game's own order.  *Shuffled*
  runs redraw that order every frame: they show how much a program leans on
  exact timing, and a candidate must not do much worse there than its
  record.  Rates are measured at the game's 1,400 s limit.
- *On the game's own code* means that the level's room, with the numbers the
  game itself deals, was run on the code of the installed game.  The model
  counts the same ticks on nearly all of those runs; where it does not, the
  entry says so.
- The model leaves open a few squares that a room's furniture and the
  manager's desk close to the workers (found on 2026-12-22).  No candidate
  of the play list comes near one: closing them changes no win and no frame
  of it.  The rates of the Year 15 community six and of the parked Year 22
  three do move, and are to be measured again.

## The entries of the play list

### [ ] Year 44 - Unique Fashion Party - size 4

- **Paste-ready program:** [SolutionsToTry/Year 44 - Unique Fashion Party - size 4.txt](<SolutionsToTry/Year 44 - Unique Fashion Party - size 4.txt>)
- Goal: a size record of **4** for the main table, where the row stands at
  5 (dmr's program).  The low-percent table's 4 wins about one run in
  fourteen; this one wins every run.
- The program: `a:` / one `if` of seven terms around `mem1 = calc 0 / 0` /
  `pickup s` / `jump a`.
- Why it works: the level deals the numbers 0 to 6 to the five cubes of
  the first column and the top two of the second, so the seven workers
  who pick those up must live and the other 38 must go.  A list of terms
  is read from left to right.  The last one, `w != wall`, spares the first
  column.  Everybody else goes as soon as the neighbour to the north-west
  or the south-west is gone, or when the one to the south-east is gone
  while the one to the north-east still stands; that clears the room in
  waves from its edges.  The two of the second column stay: their western
  neighbours belong to the first column, and to their east the northern
  neighbour always goes before the southern one.  For the upper of the two
  that takes the first pair of terms: a cube to the north and none to the
  south marks the row below the first, as the workers of the first row go
  before they pick theirs up.
- Evidence (2026-12-22): in the model it wins 1000/1000 plain and
  1000/1000 shuffled, always after 691 frames (11.06 s, shown as 11; the
  record's 5 commands take 641, shown as 10).  On the game's own code it
  completes after the same 691 ticks on both deals of numbers tried.
- Suggested live test: paste, run, let the 25 rounds play; a completion at
  4 commands takes the size row.
- Result: _not yet tested in the game_.

### [ ] Year 58 - Good Neighbors - speed tie-break at size 97 (fallback 98)

- **Paste-ready program:** [SolutionsToTry/Year 58 - Good Neighbors - speed tie-break at size 97.txt](<SolutionsToTry/Year 58 - Good Neighbors - speed tie-break at size 97.txt>)
- **Fallback (size 98):** [SolutionsToTry/Year 58 - Good Neighbors - speed tie-break fallback at size 98.txt](<SolutionsToTry/Year 58 - Good Neighbors - speed tie-break fallback at size 98.txt>)
- Goal: retain the displayed speed record of 2 while reducing the size
  from 99 to **97** (commonnickname's program).
- Exact edit: delete the test `if mem4 != worker:` with its `endif`,
  and the test `if mem4 == worker:` with its `endif`; the commands each
  guarded stay, a tab to the left.  The fallback deletes only the first
  pair.
- What changes: five workers reach the two tests.  For three the test
  holds, and they run a tick sooner.  The other two are surplus workers
  that the record sends straight to its closing division; without the
  tests they run the guarded commands instead (one walks at the thing
  it remembers, the other takes two steps and tries a pickup that is
  refused), and both are still alive, with empty hands, when the room
  completes.
- Evidence (2026-11-23): on the game's own code the 97-command program
  completes after 185 ticks (2.96 s), a tick sooner than the record's
  186, and stays complete; the fallback takes 185 there too.  The
  model agrees to the tick: 1000/1000 plain and 1000/1000 shuffled at
  185 frames, the record 186 on both screens, the fallback 185.  Its
  count of non-step effects differs from the record's, 36 against 38:
  the surplus workers' two divisions and one glance are never reached,
  and one pickup is added.
- Suggested live test: incumbent once as control, then the candidate;
  2-second runs; discard it on any displayed-speed regression.
- Result: _not yet tested in the game_.

### [ ] Year 55 - Data Flowers - speed tie-break at size 228

- **Paste-ready program:** [SolutionsToTry/Year 55 - Data Flowers - speed tie-break at size 228.txt](<SolutionsToTry/Year 55 - Data Flowers - speed tie-break at size 228.txt>)
- Goal: retain the displayed 5 while reducing the size from 234 to
  **228** (commonnickname's program).
- Exact edit: in the ladder that raises `mem3` by nines, the last three
  rungs `if mem3 < 54:` / `mem3 = set 54` / `else:` / `if mem3 < 63:` /
  `mem3 = set 63` / `else:` / `mem3 = set 72` become the one command
  `mem3 = set 54`.
- Why it can go: `mem3` seldom comes that high.  In 200 worlds the
  record's workers came to `if mem3 < 54:` 19 times and it held each
  time; the rungs for 63 and 72 never ran.  Over 5000 worlds the trimmed
  program loses five, each of them a world where the record's rung for
  63 does run and the trim sets 54.
- Evidence (2026-12-15): over 5000 plain and 5000 shuffled worlds the
  record wins every run at a mean of 5.764 s, the trimmed program 4,995
  and 4,995 at 5.763 s; item counts 15.0 and 15.0.  On the game's own
  code, each run begun on one world's cube numbers, both complete in the
  five worlds tried, the record and the trim on the same tick each time
  (364, 358, 360, 368 and 351 ticks).  The model counts those ticks on
  all ten runs and follows each square for square.
- Suggested live test: incumbent once as control, then the candidate;
  5-second runs.
- Result: _not yet tested in the game_.

### [ ] Year 41 - Image Decrypter - speed tie-break at size 42 (fallback 43)

- **Paste-ready program:** [SolutionsToTry/Year 41 - Image Decrypter - speed tie-break at size 42.txt](<SolutionsToTry/Year 41 - Image Decrypter - speed tie-break at size 42.txt>)
- **Fallback (size 43):** [SolutionsToTry/Year 41 - Image Decrypter - speed tie-break fallback at size 43.txt](<SolutionsToTry/Year 41 - Image Decrypter - speed tie-break fallback at size 43.txt>)
- Goal: retain the displayed 6 while reducing the size from 44 to **42**
  (commonnickname's program).
- Exact edit, two places.  (1) The branch for `myitem == 11` ends in
  `jump c`, and `c:` stands in the next branch, `if myitem == 7:` / `c:`
  / `jump d`.  The `jump c` and its label go, and the next test becomes
  `if myitem == 7 or myitem == 11:`.  (2) The `mem3 = nearest datacube`
  near the top goes; `if mem3 == 6:` becomes `if nw == worker:` and `if
  mem3 == 4:` becomes `if s == nothing:`.  The fallback at 43 makes only
  (1).
- Why they can go: (1) a worker with an 11 reached `jump d` by way of
  `c:`; it now leaves its branch, meets the joined test and takes the
  same `jump d`, and no other worker's test changes its answer.  (2)
  Each look parts two workers as the remembered cube did: of the two
  with an 11, the one that went north-west has a worker to its
  north-west; of the two with a 4, the one that went north-west has
  nothing to its south.  Every one of the 28 workers takes the record's
  steps in the record's order.  A look takes 33 ticks where the
  remembered test took one; the four workers that look have that time to
  spare.
- Evidence (2026-12-05): on the game's own code the record completes
  after 436 ticks, and the 42 and the 43 after the same 436 (the table
  the record came from gives 6.96 s, a tick less; either way it shows
  6).  The model runs all three in the same 436 frames, in every one of
  1000 plain runs each; with the workers' turns shuffled each of the
  three wins every one of 1000 runs as well.  7 s begins at 438 frames.
- Suggested live test: incumbent once as control, then the 42; if it
  shows 7, the 43; 6-second runs.
- Result: _not yet tested in the game_.

### [ ] Year 59 - Glory Hole - speed tie-break at size 124 (fallbacks 126, 130)

- **Paste-ready program:** [SolutionsToTry/Year 59 - Glory Hole - speed tie-break at size 124.txt](<SolutionsToTry/Year 59 - Glory Hole - speed tie-break at size 124.txt>)
- **Fallback (size 126):** [SolutionsToTry/Year 59 - Glory Hole - speed tie-break fallback at size 126.txt](<SolutionsToTry/Year 59 - Glory Hole - speed tie-break fallback at size 126.txt>)
- **Second fallback (size 130):** [SolutionsToTry/Year 59 - Glory Hole - speed tie-break fallback at size 130.txt](<SolutionsToTry/Year 59 - Glory Hole - speed tie-break fallback at size 130.txt>)
- Goal: retain the displayed 6 while reducing the size from 134 to
  **124** (commonnickname's program).
- Exact edit, four changes.  (1) At the top, the tests `if mem1 == 3:`
  and `if mem1 == 4:` are joined into `if mem1 == 3 or mem1 == 4:` over
  `jump a`; the first test's `else:`, the second test and its `jump b`
  go, three commands, and with them the label `b:` and one `endif`.
  (2) Of the two `step w` that followed the label `b:`, one goes.
  (3) In the `mem1 = foreachdir n:` block that follows the label `c:`,
  the tests `if mem1 == 1:` and `if mem1 == 2:` are joined into
  `if mem1 == 1 or mem1 == 2:` over the second branch's body
  (`step ne`, `step n`, `step e`); one test, the first branch's two
  steps and its `else:` go, four commands.  (4) The last `else:`
  branch of that block is `step nw`, `step nw`, `step w`; the two
  `step nw` go.  The fallback at 126 makes the first three changes,
  the one at 130 only the third.
- Why they can go: (1, 2) one worker reads a 4, and it stands a square
  east of the last worker that reads a 3.  Sent down the 3s' branch it
  makes that neighbour's moves a column further east (a step south, a
  look, a step north-west, then the steps the label `b:` led to) and
  walks into the same hole with one `step w`, 6 ticks later than on
  its own branch.  The neighbour is in the hole before either
  `step w`, and nobody else comes that way.  (3) One worker takes each
  of the two branches, from squares side by side, and both walk into
  the same hole, the first with `step ne`, `step n`, the second with
  `step ne`, `step n`, `step e`.  In the joined branch the first worker
  is gone before the third step comes up.  (4) One worker takes the
  last branch.  Without the two steps it steps west, leaves the block
  and runs on into the section under the label `d:`, whose first two
  `step nw` take it into the same hole, three strides either way.
- Evidence (2026-12-05): on the game's own code the 124 completes
  after 435 ticks (6.96 s), the 126 after 432 (6.912 s) and the 130
  after 429, the record's own count (6.864 s, the time the table it
  came from gives).  The model agrees to the tick, and each of the
  three wins 1000/1000 plain and 1000/1000 shuffled.  The 124 is
  2.5 frames short of 7 s and the 126 5.5; the 130 runs in the
  record's time.
- Suggested live test: incumbent once as control, then the 124; if it
  shows 7, the 126, then the 130; 6-second runs.
- Result: _not yet tested in the game_.

### [ ] Year 38 - Seek and Destroy 3 - speed tie-break at size 134 (fallback 135; under 99%: 123, 125)

- **Paste-ready program:** [SolutionsToTry/Year 38 - Seek and Destroy 3 - speed tie-break at size 134.txt](<SolutionsToTry/Year 38 - Seek and Destroy 3 - speed tie-break at size 134.txt>)
- **Fallback (size 135):** [SolutionsToTry/Year 38 - Seek and Destroy 3 - speed tie-break fallback at size 135.txt](<SolutionsToTry/Year 38 - Seek and Destroy 3 - speed tie-break fallback at size 135.txt>)
- **Under the main table's 99% (size 123):** [SolutionsToTry/Year 38 - Seek and Destroy 3 - speed tie-break at size 123.txt](<SolutionsToTry/Year 38 - Seek and Destroy 3 - speed tie-break at size 123.txt>)
- **Under the main table's 99% (size 125):** [SolutionsToTry/Year 38 - Seek and Destroy 3 - speed tie-break fallback at size 125.txt](<SolutionsToTry/Year 38 - Seek and Destroy 3 - speed tie-break fallback at size 125.txt>)
- Goal: retain the displayed 9-10 while reducing the size from 142 to
  **134** (abfipes12 and commonnickname's program).
- Exact edit, four places; the 135 makes (1), (2) and (4).  (1) After
  the opening `mem4 = nearest wall`, the test `if mem1 == 0:` goes with
  its `pickup n` and `jump a`, and so does the label `a:` further down.
  (2) Inside the second `if mem3 != mem4:` block the column walk goes
  `step w`, five `step n`, `step e`, `step w`; the first `step w` goes.
  (3) The `step e` of that walk goes.  (4) The record's last part has
  five tests `if mem3 >= 0:` with nothing under them but an `else:` that
  holds a label and a jump.  The last of the five goes, the one with
  `x:` and `jump z`: the test, its `else:`, the jump and the `endif`.
  Its label `x:` is kept and stands where the label `z:` stood, right
  before `mem2 = nearest shredder`, and `z:` goes.
- What changes: measured, not derived.  (1) is the record's shortcut for
  a first cube that says 0: in 1,000 worlds the test held 3 times in
  9,000 passes, and without it that worker finds its 0 on the ordinary
  way.  (2) is a step at the wall, which the game refuses: one tick.
  (3) The worker that starts in front of the shredder walks up the west
  wall, steps a square east and back, waits and comes down again.
  Without the `step e` the `step w` after it is refused, and the worker
  is 41 ticks ahead from there on.  The others look at their nearest
  worker as they go, so a few of them see something else: the 134 loses
  6 worlds in 1,000 that the 135 wins, and is 0.18 s sooner on average.
  (4) Each of the five tests sends a worker whose nearest worker holds
  nothing straight to the give.  The first four stay, and their jumps
  still end at the give.  A worker that comes to the fifth itself (649
  times in 1,000 worlds, 67 of them with such a neighbour) takes the
  record's last `step w` and look first.
- Evidence (2026-12-15): over 5000 plain and 5000 shuffled worlds the
  record wins 4,992 and 4,992 runs at a mean of 10.083 s and 10.082 s,
  the 135 4,992 and 4,992 at 10.069 s and 10.074 s, and the 134 4,962
  and 4,961 at 9.891 s and 9.896 s; item counts 19.3 each.  World by
  world on the plain screen the 135 wins exactly the record's worlds and
  is sooner in 4,638 of them, on the same frame in 341 and later in 13.
  On the game's own code, each run begun on one world's cube numbers,
  all three complete in the five worlds tried: the record after 632,
  720, 676, 661 and 644 ticks, the 135 and the 134 after 631, 718, 674,
  661 and 642 each.  The model follows the fifteen runs square for
  square but for one worker's walk on the fourth world, in the record's
  run and the trims' alike.  Its counts are 20 ticks under the game's on
  every run: the model calls this room won when the smallest cube is
  handed to the shredder, the game when the shredder has taken it in, 20
  ticks later.  So every mean in this entry is 0.32 s early: the
  record's is about 10.4 s.  With the 20 ticks added and the 5000 plain
  worlds taken 25 at a time, as the game takes its rounds, the record's
  mean shows 10 in 198 batches of 200 and 9 in 2, the 135's the same,
  and the 134's 10 in 174 and 9 in 26.  (Until now this entry read the
  trims at 9 against the record's 10: that second was the early count.)
- Under the main table's 99%: the README asks 99% or more of a program
  in the main table, and the two trims queued on 2026-12-05 do not reach
  it.  The 125 makes edit (1) and cuts the record's last part short: of
  its last three looks for the nearest worker only the first stays, with
  its test `if mem3 < myitem:` / `jump u` (everything between that
  test's `endif` and `mem2 = nearest shredder` goes except the label
  `v:`, and so does the label `w:` in front of `jump u`), seventeen
  commands in all.  The 123 makes (2) and (3) as well.  Over the same
  worlds the 125 wins 4,918 and 4,911 runs (98.4% and 98.2%) at
  10.031 s, and the 123 4,888 and 4,880 (97.8% and 97.6%) at 9.846 s and
  9.847 s; over 1000 worlds they had read 988 and 985.  On the game's
  own code both complete in the five worlds, after 631, 730, 665, 657
  and 638 ticks each, with the model's count 20 under as above.  For
  comparison, the record wins 99.8% of those worlds and this level's
  published size row 98.0% (4,901 of 5000 on either screen).  By the
  README's rule a trim at 98% is a Solutions50+ row beside a main row at
  134 or 135, not a replacement for the record's row; a live run cannot
  tell 98% from 99.8%, so that placement rests on these figures.
- Suggested live test: incumbent once as control, then the 134; if it
  does not hold the 9-10, the 135; 10-second runs.  The 123 and the 125
  only if a Solutions50+ row is wanted.
- Note (2026-11-24): the abfipes12 table has had this row at 139
  commands since 2026-11-23, timed there at about 10.5 s (ten batches,
  each of which shows 10).  The model wins that program 1000/1000 on
  both screens at 10.2 s on average, against 10.05 s for the incumbent
  and 9.9 s for the 140 queued then.  It is three commands smaller than
  the incumbent but reads slower than its 9-10, so by this table's
  ranking it does not replace the row, and this entry stands.
- Result: _not yet tested in the game_.

### [ ] Year 37 - Dangerous Spreadsheeting - speed tie-break at size 233 📋

- **Paste-ready program:** [SolutionsToTry/Year 37 - Dangerous Spreadsheeting - speed tie-break at size 233.txt](<SolutionsToTry/Year 37 - Dangerous Spreadsheeting - speed tie-break at size 233.txt>)
- Goal: retain the displayed 10-11 while reducing the size from 243 to
  **233**.
- Exact edit, three places.  (1) Near the top, `if mem1 == 9:` / `mem3 =
  set 9` / `mem2 = set 0` / `else:` / `mem2 = set mem1` / `endif`
  becomes the one command `mem2 = set mem1`.  (2) In the ladder that
  raises `mem3` by nines, the last rung `if mem3 < 45:` / `mem3 = set
  45` / `else:` / `mem3 = set 54` / `endif` becomes `mem3 = set 45`.
  (3) In `if mem4 == 4:` / `pickup c` / `else:` / `step e` / `step e` /
  `endif` the `else:` and its two steps go.
- Why they can go: measured, not derived.  (2) is a rung the record does
  not reach: in 200 worlds its workers came to `if mem3 < 45:` five
  times and it held each time.  (1) and (3) are commands the record does
  run, (1) in 35 of 400 passes and (3)'s two steps three times in every
  world, so the trimmed program takes another route there; it ends every
  world as the record does, with the same item count.
- Evidence (2026-12-15): over 5000 plain and 5000 shuffled worlds both
  win every run, the record at a mean of 10.780 s plain and 10.778 s
  shuffled, the trimmed program at 10.775 s and 10.772 s; item counts
  65.8 and 65.8.  On the game's own code, each run begun on one world's
  cube numbers, both complete in the five worlds tried: the record after
  746, 687, 722, 632 and 635 ticks, the trim after 746, 685, 722, 632
  and 635.  The model counts those ticks on all ten runs and follows
  each square for square.
- Suggested live test: incumbent once as control, then the candidate;
  11-second runs.
- Result: _not yet tested in the game_.

### [ ] Year 62 - The Sorting Floor - speed tie-break at size 212

- **Paste-ready program:** [SolutionsToTry/Year 62 - The Sorting Floor - speed tie-break at size 212.txt](<SolutionsToTry/Year 62 - The Sorting Floor - speed tie-break at size 212.txt>)
- Goal: retain the displayed 9-12 while reducing the size from 216 to
  **212** (commonnickname's program).
- Exact edit, two places.  (1) `if mem2 == mem4 and mem2 == mem3:` /
  `pickup se` / `else:` / `pickup s` / `endif` becomes `pickup s`.  (2)
  One `mem1 = set myitem` goes: the one that follows a `pickup s` right
  before `endif` / `else:` / `if mem1 > mem2 and mem2 < mem4 and mem2 <
  mem3:`.
- Why they can go: (1) asks for three equal numbers, which seldom come
  up: the test failed in all 215 passes in 200 worlds.  (2) is measured,
  not derived: the record runs it (134 times in those worlds), and
  without it each of those worlds ends as before, with the same item
  count.  Over 5000 plain worlds the trimmed program loses three that
  the record wins; in two of them the three equal numbers of (1) do come
  up.
- Evidence (2026-12-15): over 5000 plain worlds the record wins every
  run at a mean of 11.151 s and the trimmed program 4,997 at 11.148 s;
  over 5000 shuffled worlds the record wins 4,033 and the trimmed
  program 4,077; item counts 47.2 and 47.2 on the plain screen.  On the
  game's own code, each run begun on one world's cube numbers, both
  complete in the five worlds tried, the record and the trim on the same
  tick each time (810, 777, 778, 665 and 665 ticks).  The model counts
  those ticks on all ten runs and follows each square for square.
- Suggested live test: incumbent once as control, then the candidate;
  11-second runs.
- Result: _not yet tested in the game_.

### [ ] Year 61 - Lazy Pathways - speed tie-break at size 229 (fallback 230)

- **Paste-ready program:** [SolutionsToTry/Year 61 - Lazy Pathways - speed tie-break at size 229.txt](<SolutionsToTry/Year 61 - Lazy Pathways - speed tie-break at size 229.txt>)
- **Fallback (size 230):** [SolutionsToTry/Year 61 - Lazy Pathways - speed tie-break fallback at size 230.txt](<SolutionsToTry/Year 61 - Lazy Pathways - speed tie-break fallback at size 230.txt>)
- Goal: retain the displayed 15 while reducing the size from 231 to
  **229** (commonnickname's program).
- Exact edit, two places, each a remembered answer turned into a look.
  (1) After `write 2` / `drop` / `step w` / `step w`, the pair `mem1 =
  nearest datacube` / `if mem1 == 2:` becomes `if s == nothing:`.  (2)
  Further down, the `mem3 = nearest datacube` between a `step s` and a
  `step sw` goes, and the `if mem3 == 2:` two commands later becomes `if
  s != worker:`.  The fallback at 230 makes only (2).
- Why they can go: (1) two workers come to that test, side by side in
  one row; the one whose nearest cube is a 2 has no cube to its south,
  and the other has one.  (2) Three workers come to it, one below the
  other in a column; the lowest, the one that remembered a 2, has no
  worker to its south.  So each look parts the workers as the remembered
  answer did, and every one of the sixteen runs the record's own
  commands in the record's order.  A look takes 33 ticks where the
  remembered test took one; the five workers that look have that time to
  spare, and the run's last command is taken up on the same tick.
- Evidence (2026-12-05): the model runs the record in 994 frames, its
  published 15.904 s, and the 229 and the 230 in the same 994, in every
  one of 1000 plain runs each; with the workers' turns shuffled each of
  the three wins every one of 1000 runs as well.  Since 2026-12-15 this
  room runs on the game's own code here, where the record's control run
  had not completed before: the record completes there after 994 ticks,
  its published time, and the 229 and the 230 after 994 each.  16 s
  begins at 1,000 frames.
- Suggested live test: incumbent once as control, then the 229; if it
  shows 16, the 230; 15-second runs.
- Result: _not yet tested in the game_.

### [ ] Year 68 - Goodbye Humans - speed tie-break at size 150 (fallbacks 151, 152)

- **Paste-ready program:** [SolutionsToTry/Year 68 - Goodbye Humans - speed tie-break at size 150.txt](<SolutionsToTry/Year 68 - Goodbye Humans - speed tie-break at size 150.txt>)
- **Fallback (size 151):** [SolutionsToTry/Year 68 - Goodbye Humans - speed tie-break fallback at size 151.txt](<SolutionsToTry/Year 68 - Goodbye Humans - speed tie-break fallback at size 151.txt>)
- **Second fallback (size 152):** [SolutionsToTry/Year 68 - Goodbye Humans - speed tie-break fallback at size 152.txt](<SolutionsToTry/Year 68 - Goodbye Humans - speed tie-break fallback at size 152.txt>)
- Goal: retain the displayed 16 while reducing the size from 153 to
  **150** (commonnickname's program).
- Exact edit, three places.  (1) Near the top, under `if mem3 == nothing
  or mem1 == nothing:`, the branch `step e` / `step s` / `step s` /
  `jump c` loses one `step s`.  (2) Under `if e != wall:` / `if mem3 ==
  nothing:`, the branch `step w` / `step n` / `jump x` loses its `step
  n`.  (3) Under `if mem1 == worker:`, the `jump l` that follows two
  `step s` goes, with its label `l:`, the first line inside the `mem1 =
  foreachdir n:` right after it.  The fallback at 151 makes (1) and (2),
  the one at 152 only (1).
- What changes: none of the three is dead code; each moves a few workers
  or their timing.  (1) Two workers run that branch: the first does not
  move at either `step s`, so it only comes a tick earlier, and the
  second walks one square less.  (2) Two workers run it, and each then
  goes east a row lower.  (3) Ten workers take that jump; without it
  each begins the `foreachdir n` at its head.  The three were found
  together by search: (3) alone costs 22 ticks, beside (2) it costs one.
- Evidence (2026-12-05): on the game's own code the record completes
  after 1,058 ticks (16.928 s, the time the table it came from gives),
  the 150 after 1,061, the 151 after 1,060 and the 152 after 1,059; the
  model agrees to the tick on all four, in every one of 1000 plain runs
  each, with the same item count (239).  The margin is thin: 1,062 is
  the last count that shows 16.  The room leans on exact timing: with
  the workers' turns shuffled neither the record nor any of the three
  wins a run in 1000, so that screen tells nothing here.  A smaller
  trim, the record less the `mem4 = set 0` between its two `tell`
  commands, is refused by the game's own code, and since 2026-12-12 by
  the model too, which won it until then: a worker whose fall begins
  after the goodbye is delivered now counts as still standing, as in the
  game.  These three keep that command.
- Suggested live test: incumbent once as control, then the 150; if it
  shows 17, the 151, then the 152; 16-second runs.
- Result: _not yet tested in the game_.

### [ ] Year 66 - Decimal Counter - speed tie-break at size 231

- **Paste-ready program:** [SolutionsToTry/Year 66 - Decimal Counter - speed tie-break at size 231.txt](<SolutionsToTry/Year 66 - Decimal Counter - speed tie-break at size 231.txt>)
- Goal: retain the displayed 24 while reducing the size from 232 to
  **231** (commonnickname's program).
- Exact edit: delete the `step w` that ends the branch `listenfor
  ready`, `mem1 = set c`, `pickup nw`, `step e`, `step e`, `step w`.
- What changes: one worker takes that branch, as the last thing it
  does.  It now ends a square further east, on the square another
  worker's closing `step s` is aimed at, so that worker trades places
  with it, and the run ends two frames later.
- Emulator evidence (2026-11-24): 1000/1000 plain at 1,546 frames
  (24.74 s) against the record's 1,544 (24.704 s, the time the table it
  came from gives), with the same item count (128), and 340 shuffled
  wins in 1000 against the record's 358.  The next shown second is 16
  frames away.  Re-measured 2026-12-03: the plain figures stand, frame
  for frame, and shuffled it wins 184 runs in 1000 against the record's
  185.  A drop or a pickup that comes up on the tick another worker
  lifts or sets down the cube on its square is now settled in its own
  worker's turn, as in the game, and the shuffled screen deals the turns
  afresh every frame, so both programs lose about half their shuffled
  wins and the candidate stays level with its incumbent.  Since
  2026-12-15 this room runs on the game's own code here: the record
  completes there after 1,544 ticks, its published time, and the
  candidate after 1,546, the model's counts.
- Suggested live test: incumbent once as control, then the candidate;
  24-second runs.
- Result: _not yet tested in the game_.

### [ ] Year 52 - The Mode Code - speed tie-break at size 200

- **Paste-ready program:** [SolutionsToTry/Year 52 - The Mode Code - speed tie-break at size 200.txt](<SolutionsToTry/Year 52 - The Mode Code - speed tie-break at size 200.txt>)
- Goal: retain the displayed 33 while reducing the size from 213 to
  **200** (commonnickname's program).
- Exact edit: the record has a long test that begins `if mem3 <= 16 or
  mem1 == worker and mem3 <= 17`, with `mem3 = set 20` under it and an
  `else:` branch of eleven commands that ends in `mem3 = calc mem3 +
  mem1`.  The test and its `else:` branch go; `mem3 = set 20` stays in
  their place.
- Why it can go: the record's workers seldom come to that test (twice in
  100 worlds), and it held both times.  Where it fails, the trimmed
  program sets 20 all the same and loses the round: 21 worlds in 5000,
  in each of which the record's own run has the test fail.
- Evidence (2026-12-15): over 5000 plain and 5000 shuffled worlds the
  record wins every run at a mean of 33.498 s plain and 33.511 s
  shuffled, the trimmed program 4,979 and 4,979 at 33.486 s and
  33.499 s; item counts 18.0 and 18.0.  On the game's own code, each run
  begun on one world's cube numbers, both complete in the five worlds
  tried, the record and the trim on the same tick each time (2,094,
  2,099, 2,098, 2,097 and 2,094 ticks).  The model counts those ticks on
  all ten runs and follows each square for square.
- Suggested live test: incumbent once as control, then the candidate;
  33-second runs.
- Result: _not yet tested in the game_.

### [ ] Year 40 - Printing Etiquette 2 - yifeixuer's speed program at size 93

- **Paste-ready program:** [SolutionsToTry/Year 40 - Printing Etiquette 2 - yifeixuer speed at size 93.txt](<SolutionsToTry/Year 40 - Printing Etiquette 2 - yifeixuer speed at size 93.txt>)
- Goal: retain the displayed 36 while reducing the size from 126 to
  **93**.  It stands before the 120 and the 123 since it would beat them
  too: the README ranks equal shown speeds by size.
- Source: yifeixuer's Steam post "Year 40 36s" of 2018-10-06
  ([thread](https://steamcommunity.com/app/792100/discussions/0/1728711392737304334/)),
  from game version 2145.  The same day commonnickname withdrew the
  176-command edit (upstream pull request #92) in its favour: "Solution
  by yifeixuer looks much better and he got it first."  It never reached
  either repository.  A kept completion takes the row with yifeixuer's
  credit.
- Evidence (2026-12-22): on the game's own code it completes after 2,311
  ticks (36.976 s), beside the record's 2,292 and the 120's 2,309.  That
  is the model's count, and a tick and a half short of 37 s.  The model
  wins 1000/1000 plain runs, all in 2,311 frames, but with the workers'
  turns shuffled only 223 in 1000, where the record wins every one: the
  program leans on exact timing, which the game's fixed order gives it.
  Older models read it up to 3 s slower than the record (see
  QUEUE_HISTORY.md).
- Suggested live test: the record once as control, then this program; if
  it shows 37, go on to the 120 of the next entry; 37-second runs.
- Result: _not yet tested in the game_.

### [ ] Year 40 - Printing Etiquette 2 - speed tie-break at size 120 (fallback 123)

- **Paste-ready program:** [SolutionsToTry/Year 40 - Printing Etiquette 2 - speed tie-break at size 120.txt](<SolutionsToTry/Year 40 - Printing Etiquette 2 - speed tie-break at size 120.txt>)
- **Fallback (size 123):** [SolutionsToTry/Year 40 - Printing Etiquette 2 - speed tie-break fallback at size 123.txt](<SolutionsToTry/Year 40 - Printing Etiquette 2 - speed tie-break fallback at size 123.txt>)
- Goal: retain the displayed 36 while reducing the size from 126 to
  **120** (commonnickname and senegrom's program).
- Exact edit: six steps go, each of which only places a worker before
  it takes a sheet or sets one down: the `step ne` and `step e` between
  the first `drop` and the `takefrom mem1` after it; the `step ne`
  between `drop` and `takefrom mem1` under `if c == nothing:`; the
  `step nw` before `step n` and the label `a:`; the first of the three
  `step n` before `write 3`; and the `step e` between `drop` and
  `takefrom mem1` just above the label `c:`.  The fallback deletes only
  the first three.
- Why they can go: the level lets a sheet lie anywhere on the floor,
  and a `takefrom mem1` walks its worker to the printer by itself.
- Evidence (2026-11-23): the model runs the incumbent in 2,292 frames,
  36.672 s, the time the table it came from gives.  The 120-command
  program wins 1000/1000 plain at 2,309 frames (36.94 s) and 1000/1000
  shuffled, with the same item count (91): 3.5 frames short of 37 s.
  The fallback wins 1000/1000 on both screens at 2,296 frames plain
  (36.74 s).  On the game's own code the incumbent, the 120 and the
  fallback complete after 2,292, 2,309 and 2,296 ticks, the model's
  counts.  The six steps are not independent: the
  workers queue at one printer, and other subsets of them run seconds
  slower or lose a sheet (without that `step n` alone every run is
  lost), so paste the files as they are.
- Suggested live test: incumbent once as control, then the 120; if it
  shows 37, the 123; 36-second runs.
- Result: _not yet tested in the game_.

### [ ] Year 36 - Seek and Destroy 2 - speed tie-break at size 176 (fallbacks 179, 182)

- **Paste-ready program:** [SolutionsToTry/Year 36 - Seek and Destroy 2 - speed tie-break at size 176.txt](<SolutionsToTry/Year 36 - Seek and Destroy 2 - speed tie-break at size 176.txt>)
- **Fallback (size 179):** [SolutionsToTry/Year 36 - Seek and Destroy 2 - speed tie-break fallback at size 179.txt](<SolutionsToTry/Year 36 - Seek and Destroy 2 - speed tie-break fallback at size 179.txt>)
- **Second fallback (size 182):** [SolutionsToTry/Year 36 - Seek and Destroy 2 - speed tie-break at size 182.txt](<SolutionsToTry/Year 36 - Seek and Destroy 2 - speed tie-break at size 182.txt>)
- Goal: retain the displayed 46-47 while reducing the size from 210 to
  **176**.
- Exact edit, four places; the 182 makes only (1) and the 179 (1) and
  (2).  (1) Under the label `d:`, after its `step n`, the record has a
  block `if mem4 == nothing:` ... `endif` of 28 commands: two passes
  that look at the nearest cube and sort it into the three remembered
  ones, and five steps north.  The whole block goes.  The comment that
  stood in it stays where the block was, so the file keeps its three
  comments.  (2) In the part after `comment 1`, `if mem2 == wall:` /
  `pickup mem1` / `else:` go, and so does the `endif` that closed them,
  the one right before the second `mem4 = nearest shredder`; what stood
  under the `else:` stays.  (3) Under the label `f:`, the inner test `if
  mem4 == nothing:` goes with its `jump f` and its `endif`, and so does
  the label `f:`.  (4) `jump b` goes, right after `pickup n` and `mem2 =
  set mem1`, and so does the label `b:` in front of the first `mem4 =
  nearest shredder`.
- What changes.  (1) Nothing: `mem4` is never empty there.  In 200
  worlds the record's workers came to that test 1,200 times, six in
  every world, and it failed each time: the block never ran.  (2) Only
  the worker whose column holds four cubes comes to the wall at that
  test, once in every world.  Without the test it goes a rung further: a
  `step n` that the wall refuses, a look at the wall, and the next test,
  `if mem3 == wall:`, sends it to the same `pickup mem1` half a second
  later.  That column is never the last to be done, and every worker
  passes the deleted test once: the 179 is a tick or two sooner than the
  record in every one of 5,000 worlds (the 182 a tick sooner in 3,369
  and never later).  The look at the wall is one item action more in
  every world.  (3) A worker that had stepped onto a bare square of its
  column looked north again at once; now it goes through the sorting
  tests first, with the nothing it saw.  That fills no slot (4,200 times
  in 200 worlds) but once in every world: the seventh worker's third
  slot is still empty when it stands on the bare square in the middle of
  its column, and it fills it there with the nearest cube, with a cube
  one square away on each of its four sides.  It has to be the northern
  one, the cube the record's worker takes a step later: with another,
  the worker can end its walk remembering one cube twice or a
  neighbour's cube.  The model takes the northern one in every world,
  and so does the game's own code on the deals run for it (see the
  evidence).  (4) The record picks a last cube that is the smallest up
  with `pickup n` and jumps past `pickup mem1`.  Without the jump the
  worker comes to `pickup mem1` with the cube already in its hands,
  which the game refuses, a second and a half (70 times in 200 worlds).
  Where that worker is the last to be done the run is longer for it: the
  176 is a frame sooner than the record in 2,444 of 5,000 worlds, on its
  frame in 2,522 and later in 34, by up to 94 frames.  As in the record,
  a worker that has shredded its column's last cube gives once more with
  empty hands and goes into its shredder: the room asks only for the
  cubes.  In the runs on the game's own code three to seven of the eight
  workers are still there at the win, the same number for the record and
  each trim in every world.
- Evidence (2026-12-15): over 5000 plain and 5000 shuffled worlds all
  four programs win every run, the record at a mean of 47.685 s, the 182
  at 47.674 s, the 179 at 47.658 s and the 176 at 47.682 s, the same on
  both screens; item counts 220.5, 220.5, 221.5 and 221.3.  On the
  game's own code, each run begun on one world's cube numbers, all four
  complete in the five worlds tried: the record after 2,999, 2,740,
  2,987, 3,028 and 2,981 ticks, the 182 after 2,999, 2,739, 2,986, 3,028
  and 2,981, the 179 after 2,998, 2,738, 2,985, 3,027 and 2,980 and the
  176 after 2,998, 2,740, 2,987, 3,027 and 2,980; the record takes the
  shortcut of (4) in two of the five.  For (3) the game's own code was
  asked directly on three deals, one of them a deal where the pick
  decides: the worker stands on the centre of the bare square, and its
  look answers with the northern cube each time.  The 176 and the record
  were also run whole on three deals where it decides, found among forty
  of the game's own: with the southern cube the worker would end its
  walk remembering one cube twice on all three, with the western a
  neighbour's cube on two of them and with the eastern on two.  The 176
  completes there after 3,039, 3,040 and 3,000 ticks, the record after
  3,039, 3,041 and 3,001.  The model counts the game's ticks on all
  twenty-six runs and follows each square for square.
- Suggested live test: incumbent once as control, then the 176; if it
  does not hold the 46-47, the 179, then the 182; 47-second runs.
- Result: _not yet tested in the game_.

### [ ] Year 29 - Biometric Access - speed tie-break at size 199

- **Paste-ready program:** [SolutionsToTry/Year 29 - Biometric Access - speed tie-break at size 199.txt](<SolutionsToTry/Year 29 - Biometric Access - speed tie-break at size 199.txt>)
- Goal: retain the displayed 52 while reducing the size from 200 to
  **199** (motlin's program).
- Exact edit: delete the `step e` that stands right before `jump g`.
- Why it can go: only one worker reaches that step, and it stands in
  the two-square passage with a wall to its east, so the step is
  refused and costs it one tick; it jumps on from the same square
  either way.
- Emulator evidence (2026-11-23): 1000/1000 plain and 1000/1000
  shuffled, as the incumbent.  On the plain screen every world runs
  3,278 frames against the incumbent's 3,277 (52.45 s against 52.43):
  that worker is a tick ahead, the others meet it differently in the
  passage, and the last cube is shredded one frame later.  The item
  count is the same (141; both made 140 until 2026-12-03, when a step at
  the slot that remembers a cube just fed to a shredder became over at
  once in the model, as it is in the game, and that worker's next pickup
  came sooner), and the next shown second is 34 frames away.  Shuffled,
  the two average 55.4 s and 55.2 s (55.1 s for the incumbent until
  2026-12-12).  On the game's own code they complete after 3,278 and
  3,277 ticks, the model's counts.
- Suggested live test: incumbent once as control, then the candidate;
  52-second runs.
- Result: _not yet tested in the game_.

### [ ] Year 60 - Understaffed Sorting - speed tie-break at size 139

- **Paste-ready program:** [SolutionsToTry/Year 60 - Understaffed Sorting - speed tie-break at size 139.txt](<SolutionsToTry/Year 60 - Understaffed Sorting - speed tie-break at size 139.txt>)
- Goal: retain the displayed 54-62 while reducing the size from 145 to
  **139** (commonnickname's program).
- Exact edit, two places.  (1) After a `pickup se` the record waits for
  a cube if the pickup came up empty: `if myitem == nothing:` / `o:` /
  `mem1 = foreachdir se:` / `if mem1 != datacube:` / `jump o` / `endif`
  / `endfor` / `pickup se` / `endif`.  The whole block goes.  (2) The
  test `if mem1 < mem2 and mem3 < mem1 and mem3 < mem1:` goes (the one
  with `comment 6` under it); what stood under it stays.
- Why they can go: (1) that pickup seldom comes up empty: of 789 passes
  in 100 worlds none entered the block.  (2) The branch tested before it
  ends in a jump, and a worker that comes to this test had the ordering
  it asks for in all 880 passes.  Neither is ruled out for good: where
  the pickup of (1) does come up empty the trimmed program loses the
  round, 29 worlds in 5000 that the record wins.
- Evidence (2026-12-15): over 5000 plain and 5000 shuffled worlds the
  record wins 4,998 and 4,998 runs at a mean of 55.016 s plain and
  55.017 s shuffled, the trimmed program 4,969 and 4,969 at 54.950 s and
  54.946 s; item counts 303.0 and 303.1.  On the game's own code, each
  run begun on one world's cube numbers, both complete in the five
  worlds tried: the record after 3,166, 3,967, 3,702, 3,033 and 3,747
  ticks, the trimmed program after 3,162, 3,962, 3,696, 3,031 and 3,743,
  two to six ticks sooner each time.  The model follows all ten runs
  square for square to the end, but calls the row sorted before the game
  does (see the caution).
- Caution (2026-12-12, measured 2026-12-15): the model counts this
  room's row as sorted while a cube is still in a worker's hands, at
  that worker's column, or lies outside the row.  On the ten runs above
  the game counted the row sorted 54 to 217 ticks after the model did,
  by the same margin, to a tick, for the record and the trim in each
  world (on a whole run of the Year 60 size record, 880 ticks after).
  So the seconds above are read early, by one to three and a half
  seconds on those runs, for the record and the trim alike.  What the
  game's count makes of the trim's wins over thousands of worlds is not
  known yet: it takes a model that counts the row as the game does.
- Suggested live test: incumbent once as control, then the candidate;
  runs of about a minute.
- Result: _not yet tested in the game_.

### [ ] Year 42 - Important Email Organization - speed tie-break at size 115 (fallbacks 130, 139)

- **Paste-ready program:** [SolutionsToTry/Year 42 - Important Email Organization - speed tie-break at size 115.txt](<SolutionsToTry/Year 42 - Important Email Organization - speed tie-break at size 115.txt>)
- **Fallback (size 130):** [SolutionsToTry/Year 42 - Important Email Organization - speed tie-break fallback at size 130.txt](<SolutionsToTry/Year 42 - Important Email Organization - speed tie-break fallback at size 130.txt>)
- **Second fallback (size 139):** [SolutionsToTry/Year 42 - Important Email Organization - speed tie-break fallback at size 139.txt](<SolutionsToTry/Year 42 - Important Email Organization - speed tie-break fallback at size 139.txt>)
- Goal: retain the displayed 72-74 while reducing the size from 145 to
  **115** (abfipes12's program).
- Exact edit: three trims of one part, each made from the record.  After
  its give the record remembers the nearest cube and walks north while
  that cube stays the nearest: five times `step n` / `mem2 = nearest
  datacube`, each further step under `if mem1 == mem2:`, then `jump f`.
  Under the label `f:` one more `if mem1 == mem2:` holds two stages, up
  to the label `g:`.  In each stage the workers of the outer columns
  step diagonally (first under `if mem1 < 2 or mem1 > 7:`, then under
  `if mem1 < 3 or mem1 > 6:`) and work out the number of the label they
  now stand over, in two blocks like `if mem1 == 0:` / `mem1 = set 1` /
  `else:` / `mem1 = set 2`; the others take the `step n` under the
  stage's `else:`; and a look and a test follow, `mem2 = nearest
  datacube` / `if mem1 == mem2:`, the second with `jump h` under it.
  The 139 looks after every second step, six commands fewer: of the five
  steps' commands the first, the third and the fifth `mem2 = nearest
  datacube` go and the first and the third `if mem1 == mem2:`, and so
  does the `if mem1 == mem2:` right under `f:`.  The 130 makes that edit
  and takes nine commands from the second stage: its two blocks that
  work out a number, and the `if mem1 == mem2:` above `jump h`, so that
  the stage's step is followed by `mem2 = nearest datacube` / `jump h`
  whatever the look finds.  The 115 makes the 130's edits and takes
  fifteen more.  Ten: the first stage's two blocks that work out a
  number, and the look and the test between the stages.  Two: the second
  stage's `else:` and its `step n`.  Three by moving text: the two
  stages stand inside the inner test, where `jump f` stood, so that
  `jump f`, `f:`, `jump g` and `g:` go; and the label `h:` stands one
  line higher, above the `mem2 = nearest datacube` in front of it, so
  that the look before `jump h` goes.
- What changes: measured, not derived, but for the moved text: the model
  reads the 115 with and without the moves at the same mean, frame range
  and item count.  (1) With a look after every second step a worker
  takes its first, its third and its fifth step north without a fresh
  look, a square further than the record wherever the record would have
  turned off there (after the first step 8 times a world on average,
  after the third 19 times and after the fifth once).  (2) After the
  walk's last step the record tests its look, and where a data cube has
  come nearer than the label (152 times in 200 worlds) it picks that
  cube up at once.  The 130 and the 115 go on at `h:` either way, as the
  record does when the label is still the nearest.  The commands under
  `h:` tell a data cube from a label by themselves: a cube numbered
  above 9 is picked up, any other is walked to and picked up only if no
  shredder lies south of it.  So nothing reads the numbers the second
  stage worked out, and a data cube found there is picked up a test or
  two later.  (3) Without the look between the stages the 115's worker
  takes its seventh step before it looks again, where the record turned
  off 159 times in those worlds.  The second stage's tests then read the
  label's number as it was before the first stage, and answer as they
  did with the worked-out one: 0 and 1 became 1 and 2, all below 3, and
  9 and 8 became 8 and 7, all above 6.  (4) The 115's workers of the
  middle columns turn a row short of the record's, about once a world.
  None of the three lost a world in the runs below.
- Evidence (2026-12-14): in 5000 plain and 5000 shuffled worlds all four
  programs win every run, the record at a mean of 73.114 s plain and
  73.077 s shuffled, the 139 at 72.869 s and 72.851 s, the 130 at
  72.882 s and 72.872 s and the 115 at 73.013 s and 73.010 s; item
  counts on the plain screen 122.0 for the record and the 139, 122.1 for
  the 130 and 122.6 for the 115.  On the game's own code, each run begun
  on the cube numbers of one world, all three complete in the five
  worlds tried: the record takes 4,694, 4,472, 4,781, 4,568 and 4,596
  ticks there, the 115 4,369, 4,471, 4,588, 4,579 and 4,464, the 130
  4,482, 4,482, 4,589, 4,577 and 4,464 and the 139 4,483, 4,482, 4,591,
  4,577 and 4,464.  The model counts the game's ticks on all twenty runs
  and follows them square for square, but for the three trims' runs on
  the first world: there it parts from the game at one worker's walk, on
  the same tick for all three, and still ends on the game's tick.  Five
  worlds cannot rank the three for speed: the single worlds differ by
  more than the means do.
- Suggested live test: incumbent once as control, then the 115; if it
  does not hold the 72-74, the 130, then the 139; 73-second runs.
- Result: _not yet tested in the game_.

### [ ] Year 30 - Fill the Floor - speed tie-break at size 213 (fallbacks 214, 215, 216)

- **Paste-ready program:** [SolutionsToTry/Year 30 - Fill the Floor - speed tie-break at size 213.txt](<SolutionsToTry/Year 30 - Fill the Floor - speed tie-break at size 213.txt>)
- **Fallback (size 214):** [SolutionsToTry/Year 30 - Fill the Floor - speed tie-break fallback at size 214.txt](<SolutionsToTry/Year 30 - Fill the Floor - speed tie-break fallback at size 214.txt>)
- **Second fallback (size 215):** [SolutionsToTry/Year 30 - Fill the Floor - speed tie-break fallback at size 215.txt](<SolutionsToTry/Year 30 - Fill the Floor - speed tie-break fallback at size 215.txt>)
- **Third fallback (size 216):** [SolutionsToTry/Year 30 - Fill the Floor - speed tie-break fallback at size 216.txt](<SolutionsToTry/Year 30 - Fill the Floor - speed tie-break fallback at size 216.txt>)
- Goal: retain the displayed 81 while reducing the size from 218 to
  **213** (commonnickname's program).
- Exact edit, four changes.  (1) The record sets a flag, `if e ==
  nothing:` / `mem2 = nearest wall` / `endif`, and tests it once the
  worker's next cube is down, with `if mem2 != wall:`.  The flag's two
  commands go, and the test becomes `if e == datacube:`.  (2, 3) Two
  steps go, each standing between a `takefrom mem4` and a `step mem2`:
  the first `step se` so placed and the last `step ne` so placed.  (4) A
  second flag goes the same way: the `mem3 = nearest wall` under `if w
  == nothing:` is deleted (the `if` stays, with only its `else:`
  branch), and the later test `if mem3 == wall:` becomes `if n ==
  nothing:`.  The fallback at 214 makes (1) to (3), the one at 215 makes
  (1) and deletes the `step se`, and the one at 216 makes only (1).
- Why they can go: (1) three workers come this way one behind the other,
  and each sets a cube down in one row and its next cube in another, the
  first of them furthest east both times.  The flag marks that first
  worker: when its cube is down the square to its east is empty, where
  each of the other two finds the cube of the worker before it.  Once
  the next cube is down the same holds again, so the look `e ==
  datacube` tells the three apart as the flag did.  (2, 3) Each step
  only places its worker before a `step mem2`, which walks it to the
  cube it remembers either way.  (4) Two workers come to that test on
  the same square, one after the other, late in the run.  The first, the
  one the flag marked, finds the square to its north empty and steps
  onto it; the second finds a cube there.  The look takes 33 ticks where
  the flag's test took one; both workers have that time to spare.
- Evidence (2026-12-05): on the game's own code the 216 completes after
  5,120 ticks, the record's own count (81.92 s, the time the table it
  came from gives), the 215 after 5,121, and the 214 and the 213 after
  5,123 each.  The model agrees to the tick on all four, in every one of
  1000 plain runs each; shuffled, the 216, the 215, the 214 and the 213
  win 780, 784, 778 and 781 runs in 1000 against the record's 777 (the
  216 won 777 until 2026-12-12).  The margin is thin: 82 s begins at
  5,125 frames, five past the record itself.
- Suggested live test: incumbent once as control, then the 213; if it
  shows 82, the 214, then the 215, then the 216; 81-second runs.
- Result: _not yet tested in the game_.

## Optional, after the play list

- The Year 15 community six, the Year 38 community speed 6-7 and the Year
  30 probabilistic four are published rows that stand on their authors' own
  live runs; a completion here only confirms them.  Read the crash warning
  of the Year 30 four first.
- The Year 30 alternate five is an unpublished edit of the size-5 row whose
  only claim is a speed edge too small for the model to tell from noise.
- The Year 23 low-percent speed row at 21, then at 19: in the model a
  completion is kept about once in 17 attempts, and once in 95.  Stop at
  the first shown speed above the row's.

### [ ] Year 15 - Shred Lines - community size 6 📋

- **Paste-ready program:** [SolutionsToTry/Year 15 - Shred Lines - community size 6.txt](<SolutionsToTry/Year 15 - Shred Lines - community size 6.txt>)
- Goal: locally confirm abfipes12's public size-6 program, imported to
  Solutions50+ below our size-8 main row (found in the 2026-08-17 source
  audit; it was never in our tables).
- Public evidence: abfipes12 reports 16/25 real-game wins (64%) at about
  950 seconds.
- Measured here (2026-11-06, unchanged by the model updates since):
  **146/200 plain** (691/1000; 68.8% of 8,000 runs), about 61,900 frames,
  a completion kept on about two attempts in three; and 75/200 shuffled
  (160/400), since its `giveto s` can find a worker below, and the two
  then meet on a tick that depends on the order they take their turns.  On
  the game's own code the model follows all four of the game's runs of it
  tick for tick.  The model leaves open the four squares that the
  manager's desk takes up in this room (found on 2026-12-22), so its rate
  is to be measured again.
- Mechanism: a random seven-direction walk with a guarded pickup/give; the
  give lands on the south shredder row.
- Expected editor size: **6**; paste-only (multi-direction random step).
- The Solutions50+ row already rests on the public evidence, so a local
  confirmation is optional.  A mutation search for a five under the
  machine rules found nothing.
- Result: _not tested locally; the row stands on public evidence_.

### [ ] Year 38 - Seek and Destroy 3 - community speed 6-7 at size 122

- **Paste-ready program:** [SolutionsToTry/Year 38 - Seek and Destroy 3 - community speed 6-7.txt](<SolutionsToTry/Year 38 - Seek and Destroy 3 - community speed 6-7.txt>)
- Goal: locally confirm abfipes12 and commonnickname's public speed
  program, imported to Solutions50+ below our 9-10 main speed row
  (found in the 2026-08-17 source audit; it was never in our tables).
- Public evidence: 67/125 real-game wins (53.6%) at displayed speed 6-7.
- Local emulator: 670/1000 plain and shuffled (2026-11-09; 669/1000 on
  2026-10-18, and again 2026-10-23, 2026-11-03 and 2026-11-06; 36/50
  before), average 439 frames (437 on 2026-11-06, 438 on 2026-11-03,
  within noise), a completion kept on about 61% of attempts (win/fail
  evidence only; the model's speed is an estimate, and theirs is
  live-measured).
- Expected editor size: **122**; glitchless, so it should also be
  typable/editable normally.
- Suggested live test: repeated runs until a win; capture displayed speed
  and editor size.
- Result: _not yet tested locally in the game_.

### [ ] Year 30 - Fill the Floor - probabilistic size 4 📋

- **Paste-ready program:** [SolutionsToTry/Year 30 - Fill the Floor - probabilistic size 4.txt](<SolutionsToTry/Year 30 - Fill the Floor - probabilistic size 4.txt>)
- Goal: live-confirm the size-4 Solutions50+ row (already published at
  ~1211) below the size-5 main entry.
- The eight-sided four that superseded it on 2026-09-14 was withdrawn on
  2026-10-18 (see REJECTED_APPROACHES.md: never paste it), so this is the
  Year 30 four to run.
- Public evidence: abfipes12 and martinez8859 report 15/25 wins (60%).
- Measured here (2026-12-12): **114/200 plain** (231/400; 58.5% of 8,000
  runs) and 120/200 shuffled (4,243 of 8,000), a completion kept on about
  two attempts in five.  Winning runs average about 1,171 s, so they often
  finish only just before the game's deadline.
- **Crash warning (2026-10-31, re-measured 2026-12-12), not tested by
  the maintainer:** a walker on a rising diagonal onto a cube passes
  through a third square for about ten ticks, so one square can hold two
  bodies, and this program's `takefrom nw,sw,ne` can then reach six
  things with no printer among the first five.  On the game's own code,
  on the real level, that overruns the list at the take's first tick,
  which would end the game.  This has not been run in the real game, and
  what a crash would do to the save is unknown.  In the model it happens
  in 138 of 8,000 plain runs, about 1 in 58, so in about one attempt in
  four or five over the visible run and its 25 rounds.  The rates above
  count those runs as lost, but the kept figure does not allow for a
  crash ending the attempt.  The confirmation only re-checks a row that
  is already published, so copy the save aside first, or skip it.  The
  entry stays queued with this warning by the maintainer's choice.
- Expected editor size: **4**; paste-only because of the multi-direction
  `takefrom`.
- Suggested live test: 10 uninterrupted runs, allowing every run to reach the
  game's own deadline.
- Result: _not yet tested locally in the game_.

### [ ] Year 30 - Fill the Floor - alternate size 5

- **Paste-ready program:** [SolutionsToTry/Year 30 - Fill the Floor - alternate size 5.txt](<SolutionsToTry/Year 30 - Fill the Floor - alternate size 5.txt>)
- Goal: tie the size-5 record with a faster typical run.
- Exact edit: in the size-5 record, change the step set
  `nw,w,sw,s,ne,e,se` to `nw,sw,n,e,se`.
- Measured here (2026-12-12): over 1,000 plain worlds 998 wins at 617 s
  against the size-5 row's 992 at 616, and over 1,000 shuffled ones 1,000
  at 618 against 996 at 623.  The averages are level within noise (a
  standard error of about 8 s), so only live runs can tell the two apart.
- Suggested live test: five alternating fresh runs of the incumbent and this
  candidate; compare medians and timeout count.
- Result: _not yet tested in the game_.
### [ ] Year 23 - Sorting Hall - low-percent speed tie-break at size 19 (fallback 21)

- **Paste-ready program:** [SolutionsToTry/Year 23 - Sorting Hall - low-percent speed tie-break at size 19.txt](<SolutionsToTry/Year 23 - Sorting Hall - low-percent speed tie-break at size 19.txt>)
- **Fallback (size 21):** [SolutionsToTry/Year 23 - Sorting Hall - low-percent speed fallback at size 21.txt](<SolutionsToTry/Year 23 - Sorting Hall - low-percent speed fallback at size 21.txt>)
- Goal: retain the low-percent speed row's displayed ~14 while reducing its
  size from 23 to **19** (n05ucc4u's program; keep the credit).
- Exact edits: delete the two three-line re-check tails — in the `> 49`
  branch `if w > myitem: jump d / endif` and in the `else` branch
  `if e < myitem: jump h / endif` — and the labels `d:` and `h:` they
  leave unused (the game refuses a paste with a label no jump leads to;
  labels are free, so the sizes stand).  The size-21 fallback deletes only
  the first tail and `d:`.
- Emulator evidence: 300-trial A/B on one model — incumbent 155 wins at
  16.3 modelled seconds; size 21: 135 wins at 16.2; size 19: 114 wins at
  16.2.  The win rate drops from about 52% to about 38-45% (still the
  low-percent tier) with the speed distribution unchanged.  Re-measured
  2026-10-18 over 1000 worlds: incumbent 508, size 21 426, size 19 355,
  plain and shuffled alike, all at about 16 modelled seconds.
  Re-measured 2026-10-23: incumbent 509, size 21 431, size 19 356 plain
  (359 shuffled), all reading 15 s by the game's rule, so the live
  control decides.  In the model a completion is kept about once in 5
  attempts for the incumbent, once in 17 at size 21 and once in 95 at
  size 19.
- Suggested live test: the size-21 fallback first, repeated ~14-second
  runs until the game keeps a completion (back to the elevator after
  every failed round), then the size 19; capture the displayed speed and
  editor size.
- Result: _not yet tested in the game_.

## Parked long shots (kept less than once in 100 attempts)

The game keeps a completion only when at least 14 of the 25 random
rounds it plays after a visible win also win, so under CLAUDE.md's floor
a candidate needs about a 35% win rate per run; below that, one kept
completion costs more than 100 attempts (about 4,400 at 25% and 650
million at 10%).  Nothing here clears it.  First come the low-percent
leads (valid programs for the SolutionsLowPercent tier, at about 1% to
25% per run), then the long shots below 1 in 100 runs.  All stay here
with their paste-ready files in case the rule changes or a higher-rate
variant turns up.  Nothing below this line needs game time.

### [ ] Year 44 - Unique Fashion Party - static-cull low-percent size 3

- **Paste-ready program:** [SolutionsToTry/Year 44 - Unique Fashion Party - static-cull low-percent size 3.txt](<SolutionsToTry/Year 44 - Unique Fashion Party - static-cull low-percent size 3.txt>)
- Goal: establish a practical size-**3** SolutionsLowPercent row below the
  public size-4 low-percent and size-5 Solutions99+ entries.
- Mechanism: the three-term static predicate kills 38 workers before pickup
  and leaves exactly seven stable survivors.  Four survivors hold guaranteed
  members of the level's shuffled 0-6 set; the remaining three hold ordinary
  random cubes.  A win occurs when those three supply the missing values.
- Nominal probability: `3! / 7^3 = 6 / 343`, or **1.749271%**.  A faithful
  1,000,000-state model produced 17,405 wins (1.7405%).  The emulator,
  which now deals the level's 0-6 at run start as the game does, gives
  12/1000 plain and 12/1000 shuffled (2026-10-18).
- Expected editor size: **3**; the condition has three terms, below the parser
  limit, and `if`, `calc`, and `pickup` are all available in Year 44.
- Suggested live test: 100-200 fresh attempts at 12x.  On a stable loss, verify
  that exactly seven workers survive; any other survivor count falsifies the
  static classification immediately.
- Result: _not yet tested locally in the game_.

### [ ] Year 06 - Little Exterminator 1 - exact-route low-percent size 5 📋

- **Paste-ready program:** [SolutionsToTry/Year 06 - Little Exterminator 1 - exact-route low-percent size 5.txt](<SolutionsToTry/Year 06 - Little Exterminator 1 - exact-route low-percent size 5.txt>)
- Goal: establish a practical size-**5** SolutionsLowPercent row below the
  published size-7 low-percent and size-8 main entries.
- Mechanism: six required binary moves reach the lower funnel with probability
  1/64; seven of the eight three-step tails then reach a position whose west
  pickup takes the cube.  Every earlier deviation falls into a hole.
- Exact density over the level's random start states:
  **1.367187500318%**.  There is one absorbing losing tail at `(7,10)`.
- Expected editor size: **5**; the label is free and the program has one
  pickup, three steps, and one jump.  Paste is required for the direction
  lists at this early level.
- The pickup is written `pickup c,w` (2026-10-18): the game refuses a
  pickup naming a single direction other than `c` on Years 2-6, so the
  first form, `pickup w`, would not paste.  The list passes over the
  worker's own bare square and lifts the cube to the west, so the run is
  the same; the model gives the new form 66/5,000 = 1.32% plain and the
  same shuffled, in line with the exact 1.367%; 15/1000 on both
  screens after the 2026-10-18 corrections.
- Suggested live test: repeated fresh attempts at 12x, resetting shortly
  after the longest successful path; do not wait for the 1,400-second cap when
  the worker is visibly parked in the losing corner.
- Local-emulator cross-check (2026-08-22): 36/3,000 = **1.20%**, within one
  sigma of the exact 1.367% claim — the rate is confirmed by a second model.
- Result: _not yet tested locally in the game_.

### [ ] Year 11 - Injection Sites 1 - low-percent speed tie-break at size 13 📋

- **Paste-ready program:** [SolutionsToTry/Year 11 - Injection Sites 1 - low-percent speed tie-break at size 13.txt](<SolutionsToTry/Year 11 - Injection Sites 1 - low-percent speed tie-break at size 13.txt>)
- Goal: establish a low-percent size-13 program that retains or improves the
  reliable incumbent's displayed speed of 5 and is smaller than its size 16.
- Exact edit: in the current speed program, replace the final five-line
  `if n == nothing: step n; else: step s; endif` with random `step n,s`.
- Capped-emulator evidence: 1/100 candidate runs won in 278 frames with
  modelled speed 5 and 18 item actions.  The incumbent was 100/100 at 311
  frames and 24 actions; canonical sizes are 13 and 16.  Re-measured
  2026-10-18: 17/1000 plain and shuffled at 328 frames, the incumbent
  1000/1000 at 361.
- Construction caveat: random multi-direction movement is paste-only here, so
  retain the clipboard marker and classify the program as LowPercent.
- Suggested live test: repeated quick attempts; on a win, capture both the
  displayed speed and editor size.
- Result: _not yet tested locally in the game_.

### [ ] Year 13 - Injection Sites 2 - low-percent speed tie-break at size 17 📋

- **Paste-ready program:** [SolutionsToTry/Year 13 - Injection Sites 2 - low-percent speed tie-break at size 17.txt](<SolutionsToTry/Year 13 - Injection Sites 2 - low-percent speed tie-break at size 17.txt>)
- Goal: establish a low-percent speed-5 program at size 17 versus the reliable
  incumbent's size 20.
- Exact edit: retain the outer guard, but replace its inner
  `if ne != datacube: step ne; else: step sw; endif` with random `step ne,sw`.
- Capped-emulator A/B evidence: candidate won 23/100.  Every winning run was
  frame-identical to the incumbent at 326 frames and modelled speed 6, while
  using 21 instead of 24 item actions.  Re-measured 2026-10-18: 235/1000
  plain, every win at the incumbent's 370 frames (it wins 1000/1000), and
  175/1000 shuffled, averaging 399; 24 item actions to its 27.
  Re-measured 2026-11-02: 117/1000 plain, every win still at 370 frames,
  and 121/1000 shuffled, averaging 399.  Its two workers take their
  steps up on one tick, and as in the game both now find the square
  free, so the second draws its other square half the time; the model
  used to count the first one's claim at once.  Canonical sizes are 17
  and 20; the incumbent's authoritative live score is 5.
- Construction caveat: the random diagonal step is paste-only, so retain the
  clipboard marker and LowPercent classification.
- Suggested live test: a handful of attempts should normally produce a win;
  capture the completion panel and editor size.
- Result: _not yet tested locally in the game_.

### [ ] Year 34 - Seek and Destroy 1 - low-percent speed tie-break at size 83

- **Paste-ready program:** [SolutionsToTry/Year 34 - Seek and Destroy 1 - low-percent speed tie-break at size 83.txt](<SolutionsToTry/Year 34 - Seek and Destroy 1 - low-percent speed tie-break at size 83.txt>)
- Goal: retain the current low-percent speed record of about 6 while reducing
  its secondary size from 84 commands to 83.
- Exact edit: start from
  [the current low-percent speed program](<SolutionsLowPercent/Year 34 - Seek and Destroy 1 (speed).txt>)
  and delete the third `mem1 = nearest datacube` in the `mem2 == mem3` branch,
  immediately before `if n <= mem2`.
- Why it should be safe: no path reads that value; after the branch picks up
  either north or `mem2`, every continuation overwrites `mem1` with the nearest
  shredder.  `nearest` itself is timing-free in the validated model.
- Same-seed emulator A/B evidence: candidate and incumbent won the identical
  5/20 seeds, each in exactly 411 frames with modelled speed 7 and 11 item
  actions.  Re-measured 2026-10-18: both 322/1000 plain and shuffled, at
  the same 411 frames and 11 item actions.  Re-measured 2026-11-03: both
  still win the same 322/1000 runs on both screens, each run in the same
  frames, but a win now takes 414-421 frames, 417 on average (6 s by the
  game's rule), with 11 item actions; and on 2026-11-06, with the walks
  timed as the game's, they still win the same runs, each in the same
  frames on both programs, a win in 412-420 frames, 416 on average,
  still 6 s.  Canonical sizes are 83 and 84.
- Expected editor size: **83**; expected displayed speed: **about 6**.
- Suggested live test: run repeated candidate attempts until it wins, then
  capture the completion panel and editor size.
- Result: _not yet tested locally in the game_.

### [ ] Year 44 - Unique Fashion Party - low-percent size 4

- **Paste-ready program:** [SolutionsToTry/Year 44 - Unique Fashion Party - low-percent size 4.txt](<SolutionsToTry/Year 44 - Unique Fashion Party - low-percent size 4.txt>)
- Goal: live-confirm the new size-4 SolutionsLowPercent entry below the
  size-5 main record.  Overtaken as soon as the game keeps the size 4 that
  heads the play list.
- Public evidence: abfipes12 reports positive real-game wins in the
  [original posting](https://github.com/abfipes12/7-Billion-Humans-Solutions/blob/main/Test%20Solutions/low%25/Year%2044%20-%20Unique%20Fashion%20Party),
  whose header reads "failed 40 out of 50 => 10% successful": 40 failures in
  50 runs would be 20%, so the line is internally inconsistent.
- Current emulator evidence (2026-10-18, now that the model deals the
  level's 0-6 at the start of every run, as the game does): **73/1000
  plain and 92/1000 shuffled**, in line with the live source's "10%".
  It read 0/20 while the model drew those seven cubes independently.
  Re-measured 2026-11-02: **65/1000 plain and 85/1000 shuffled**,
  winning runs about 20 s by the game's rule, from 18; over 2,000 plain
  runs 130 against 149, within noise.  Re-measured 2026-11-09, with a
  walker's fall into a hole beginning as the game's does: **72/1000
  plain and 76/1000 shuffled**, winning runs about 19 s by the game's
  rule; over 2,000 plain runs 139 against 130, within noise.
- Expected editor size: **4**.
- Suggested live test: 10-20 runs; capture the final cube/worker arrangement on
  every failure.
- Result: _not yet tested locally in the game_.

### [ ] Year 44 - Unique Fashion Party - transient-survivor size 3

- **Paste-ready program:** [SolutionsToTry/Year 44 - Unique Fashion Party - transient-survivor size 3.txt](<SolutionsToTry/Year 44 - Unique Fashion Party - transient-survivor size 3.txt>)
- Goal: establish a size-3 SolutionsLowPercent record below the public size-4
  low-percent entry and size-5 main entry.
- Mechanism: all 45 workers take their cubes and walk toward the room's holes.
  The goal is checked every frame, so the run wins during any transient frame
  with exactly seven survivors whose held values are a permutation of 0-6;
  the workers do not need to remain stable afterward.
- Constructive evidence: 38 workers can follow finite routes into upper/bottom
  holes within 13 strides while seven designated workers take longer cardinal
  routes, leaving a nonempty exactly-seven window.
- Model evidence (2026-10-18, now that the model deals the level's 0-6 at
  the start of every run, as the game does): **10/1000 plain and 17/1000
  shuffled**, on the 1-in-100 line, so it moved up from the parked long
  shots; 11/1000 and 15/1000 on 2026-11-02, and 9/1000 and 12/1000 on
  2026-11-09, with a walker's fall into a hole beginning as the game's
  does (22 of 2,000 plain runs against 26, within noise).  The model now
  wins the public size-4 program too (72/1000 plain, 76/1000 shuffled;
  65 and 85 on 2026-11-02).  The figure first given here, `7! / 7^7`
  (about 0.612%) for value uniqueness, assumed independent draws.
- Expected editor size: **3**.
- Suggested live test: repeated fresh runs, capturing every exactly-seven
  survivor pattern and the first completion panel.
- Result: _not yet tested locally in the game_.

### [ ] Year 05 - An Important Decision - absorbing low-percent size 2 📋

- **Paste-ready program:** [SolutionsToTry/Year 05 - An Important Decision - absorbing low-percent size 2.txt](<SolutionsToTry/Year 05 - An Important Decision - absorbing low-percent size 2.txt>)
- Goal: establish a size-2 SolutionsLowPercent record below the existing
  size-4 low-percent entry and the size-5 main entry.
- Mechanism: each of the four workers performs an independent one-dimensional
  random walk until it falls into one of the two row holes.  The level wins
  only when every worker reaches its designated side; under unbiased choices
  the exact success probability is `24 / 2,401`, or about 1.00%.
- Capped-emulator evidence: 12/1,000 wins (1.2%), average winning speed 8.0,
  range 5-14, and winning frames 253-862.  The observed rate agrees with the
  static probability and no winning run approached the deadline.  After the
  2026-10-18 corrections: 2/200 plain and 4/200 shuffled.
- Expected editor size: **2**.
- Entry method: paste the text; random multi-direction `step w,e` is not
  constructible from Year 05's normal editor palette.
- Suggested live test: repeated fresh runs; roughly 300 attempts give about a
  95% chance of seeing at least one win if the real game's direction choices
  are unbiased.  Capture the first completion panel.
- Result: _not yet tested locally in the game_.

### [ ] Year 13 - Injection Sites 2 - recoverable low-percent size 5 📋

- **Paste-ready program:** [SolutionsToTry/Year 13 - Injection Sites 2 - recoverable low-percent size 5.txt](<SolutionsToTry/Year 13 - Injection Sites 2 - recoverable low-percent size 5.txt>)
- Goal: improve the existing size-6 SolutionsLowPercent entry to size 5.
- Provenance: this is H-J-Granger's public low-percent program with only its
  initial `step se` removed; retain that attribution if it is promoted.
- Mechanism: all six workers first take their cubes, then use the same
  recoverable six-direction walk and exact gap predicate as the public
  program.  Removing the initializer creates additional hole-loss paths but
  leaves collision-free successful routes reachable.
- Capped-emulator evidence: 14/100 wins; winning speed averaged 365.9, ranged
  from 59 to 1,223, and used 3,635-76,436 frames.  Re-measured 2026-10-18:
  33/200 plain and 30/200 shuffled, winning runs averaging about 437 s;
  on 2026-11-02 40/200 plain and 42/200 shuffled, about 444 s plain
  (385 of 2,000 plain runs against 346, within noise); and on 2026-11-03
  39/200 on both screens, about 450 s plain (383 of 2,000 plain runs
  against 385, within noise).
- Expected editor size: **5**.
- Entry method: paste the text because the six-direction random step is not
  constructible from the normal editor controls.
- Suggested live test: repeated fresh runs; capture a completion panel and
  confirm editor size 5.  The emulator sample suggests this should be much
  more practical than the rarer one-shot entries below.
- Result: _not yet tested locally in the game_.

### [ ] Year 22 - Number Royale - survivor low-percent size 3 📋

- **Paste-ready program:** [SolutionsToTry/Year 22 - Number Royale - survivor low-percent size 3.txt](<SolutionsToTry/Year 22 - Number Royale - survivor low-percent size 3.txt>)
- Goal: improve the existing size-4 SolutionsLowPercent entry to size 3.
- Mechanism: every worker takes its own cube, then performs an independent
  north/south random walk until falling through the disposal hole.  The level
  wins when all non-maximum holders have died while at least one maximum holder
  remains alive, and the survivors, who walk on for ever, keep holding the
  maximum for more than a second; losing the last maximum cube ends the run.
- Emulator evidence (2026-10-18, with the game's own goal and its deal of
  ten different numbers): 93/1,000 plain and 95/1,000 shuffled, winning runs
  averaging 1,018 frames (about 16 s); 84/1,000 before.  Re-measured
  2026-11-03: still 93/1,000 plain and 95/1,000 shuffled, the winning
  runs now averaging 1,033 frames plain (16 s by the game's rule) and
  1,064 shuffled (17 s).  Every win completes far before the deadline.
- Expected editor size: **3**.
- Entry method: paste the text because `step n,s` is a random multi-direction
  command unavailable from the normal editor controls.
- Suggested live test: repeated quick runs; verify that the completion panel
  appears while at least one maximum-valued worker is still alive and capture
  editor size 3.
- Result: _not yet tested locally in the game_.

### [ ] Year 54 - Terrain Leveler - constant-average low-percent size 5

- **Paste-ready program:** [SolutionsToTry/Year 54 - Terrain Leveler - constant-average low-percent size 5.txt](<SolutionsToTry/Year 54 - Terrain Leveler - constant-average low-percent size 5.txt>)
- Goal: establish a size-5 SolutionsLowPercent record below the size-9 main
  entry.
- Mechanism: all seven workers sweep straight north through their columns,
  rewriting every cube to 3.  The run wins exactly in worlds whose original
  49-cube average rounds down to 3.
- Probability analysis: accounting for the level's random 0-6, 0-10, and 0-20
  range modes gives an intended-world probability about 0.259.  The 0-6 mode
  alone has probability about 0.514 of averaging to 3.
- Capped-emulator evidence: 20/100 wins; winning speed averaged 30.6, ranged
  from 29 to 31, and used 1,786-1,936 frames.  Re-measured 2026-10-18:
  49/200 plain and shuffled, winning runs at about 1,910 frames.
- Expected editor size: **5**; all commands are available in Year 54.
- Suggested live test: repeated quick runs; record the random range and capture
  the first completion panel with editor size 5.
- Result: _not yet tested locally in the game_.

### [ ] Year 44 - Unique Fashion Party - divide-by-zero long-shot size 2

- **Paste-ready program:** [SolutionsToTry/Year 44 - Unique Fashion Party - divide-by-zero long-shot size 2.txt](<SolutionsToTry/Year 44 - Unique Fashion Party - divide-by-zero long-shot size 2.txt>)
- Goal: preserve the absolute size-**2** construction below the practical
  size-3 candidate.  It is parked because its rate is far below the 1% live
  queue threshold.
- Mechanism: `pickup n` leaves 35 cube-holders.  After those pickups, exactly
  ten still see an unpicked cube south; everyone else divides by zero and
  dies.  A win occurs when exactly seven south denominators are nonzero and
  the corresponding seven held labels are the complete set 0-6.
- Probability evidence: 131/200,000 faithful modeled states won (0.0655%);
  the iid calculation is 0.072778626%, and a concrete winning start state
  exists in the model.  Both figures assume the seven cubes are drawn
  independently; the game deals them 0-6 once each, and the corrected
  emulator gives 0/1000 plain and shuffled (2026-10-18).
- Expected editor size: **2**.  Size 1 cannot both acquire cubes and remove
  redundant workers.
- Suggested live test: none under the current cutoff; retain for a future
  reproducible RNG harness or a lucky natural completion.
- Result: _not yet tested locally in the game_.

### [ ] Year 12 - Unzip - one-shot low-percent size 3 📋

- **Paste-ready program:** [SolutionsToTry/Year 12 - Unzip - one-shot low-percent size 3.txt](<SolutionsToTry/Year 12 - Unzip - one-shot low-percent size 3.txt>)
- Goal: establish a size-3 SolutionsLowPercent record below the size-5 main
  entry.
- Mechanism: all 12 workers pick up their on-tile cubes, independently choose
  north or south once, and drop.  Exactly one of the `2^12 = 4,096` direction
  patterns is the required alternating zipper.
- Capped-emulator evidence: 23/100,000 wins, close to the theoretical 1/4,096
  rate; every win completed in exactly 56 frames with displayed speed 1.
- Expected editor size: **3**; paste-only because of `step n,s`.
- Suggested live test: use repeated fresh runs rather than waiting within one
  run—the program finishes immediately.  A live win may take several thousand
  attempts, so this is lower priority than the main-tier candidates.
- Result: _not yet tested locally in the game_.

### [ ] Year 52 - The Mode Code - one-shot low-percent size 6

- **Paste-ready program:** [SolutionsToTry/Year 52 - The Mode Code - one-shot low-percent size 6.txt](<SolutionsToTry/Year 52 - The Mode Code - one-shot low-percent size 6.txt>)
- Goal: establish a size-6 SolutionsLowPercent record below the size-15 main
  entry.
- Mechanism: each worker binds its own result cube, samples the input cube two
  rows north, and writes that sample plus 8.  The level wins exactly when the
  six sampled values happen to equal the six true frequency counts minus 8.
- Exact probability: conditioning on the six sampled cubes and the remaining
  58 independent uniform draws gives `2.90709234823e-6`, or about one win in
  343,986 worlds.
- Witness: an independent exact search of the model's random worlds
  predicted the first winning world at seed 69,510 with counts `[13,9,11,11,12,8]` and samples
  `[5,1,3,3,4,0]`.  The capped emulator then found exactly 1/69,510 wins, at
  that final seed, completing in 342 frames with displayed speed 6.
  Re-measured 2026-11-03: still exactly 1/69,510, at that seed, in 342
  frames, which by the game's rule (16 ms a tick, whole seconds) shows 5
  s.
- Expected editor size: **6**; every command is available in Year 52.
- Suggested live test: this is mathematically sound but far too rare for a
  practical manual campaign.  Preserve it for a lucky natural run or a future
  reproducible live-game RNG harness; capture the completion panel if tested.
- Result: _not yet tested locally in the game_.

### [ ] Year 55 - Data Flowers - constant-sum low-percent size 5 📋

- **Paste-ready program:** [SolutionsToTry/Year 55 - Data Flowers - constant-sum low-percent size 5.txt](<SolutionsToTry/Year 55 - Data Flowers - constant-sum low-percent size 5.txt>)
- Goal: establish a size-5 SolutionsLowPercent record below the size-7 main
  entry.
- Mechanism: the five workers march north through their flower centers, move
  one south petal into each center, and write the constant 36.  The level wins
  exactly when every independent eight-value flower ring originally sums to
  36; moving a petal does not change the stored target sum.
- Exact probability: one eight-value ring sums to 36 with probability
  `4,816,030 / 10^8`; all five do so with probability
  `2.5908717630610564e-7`, or about one in 3,859,705.
- Witness: an independent search of the model's random worlds found seed
  3,868,438.  All five eight-value groups sum to 36, and the isolated seed-offset emulator
  won in 2,099 frames with displayed speed 34 and 172 item actions.
  Re-measured 2026-11-03: that seed still wins, in 2,099 frames with 172
  item actions, which by the game's rule (16 ms a tick, whole seconds)
  shows 33 s.
- Expected editor size: **5**.
- Entry method: paste the text because the ordered multi-target `pickup c,s`
  is not constructible from Year 55's normal editor controls.
- `pickup c,s` passes over the bare centre to the petal, as the game's
  lists do (Year 04's `pickup c,e` record relies on the same).
- Suggested live test: natural manual verification is impractical without a
  reproducible RNG-start method.  Capture the completion panel if the matching
  world can be reproduced.
- Result: _not yet tested locally in the game_.

### [ ] Year 56 - Local Maximums - one-shot low-percent size 3

- **Paste-ready program:** [SolutionsToTry/Year 56 - Local Maximums - one-shot low-percent size 3.txt](<SolutionsToTry/Year 56 - Local Maximums - one-shot low-percent size 3.txt>)
- Goal: improve the existing size-4 SolutionsLowPercent entry and size-7 main
  entry to size 3.
- Mechanism: each worker takes the northwest cube from its own eight-cube
  group and feeds its nearest shredder.  The level wins exactly when every
  shredded number is the largest number some group started with, its own
  or another's, so the omitted `write 99` is unnecessary in that world.
- Exact probability (corrected 2026-10-16): `2.1092691716e-6`, or about
  one in 474,098.  The figure first given here, `6.2945867338e-7` (one in
  1,588,667), counted only the worlds where every shredded cube is its own
  group's maximum.
- Witness: an independent search of the model's random worlds found seed
  3,281,406.  Its selected values are `[70,87,83,79,96,98,90]`, each the maximum of its
  group.  An isolated seed-offset emulator run then won in 310 frames
  with displayed speed 5 and 14 item actions.  Re-measured 2026-11-03:
  that seed still wins, with 14 item actions, but now in 718 frames,
  11 s by the game's rule (16 ms a tick, whole seconds); and on
  2026-11-06, with the walks timed as the game's, in 704 frames, still
  11 s.
- Expected editor size: **3**; all commands are available in Year 56.
- Suggested live test: preserve this as a mathematically witnessed rare record;
  natural manual verification is impractical without a reproducible RNG-start
  method.  Capture the completion panel if the matching world occurs.
- Result: _not yet tested locally in the game_.

### [ ] Year 62 - The Sorting Floor - initially sorted size 0

- **Paste-ready program:** [SolutionsToTry/Year 62 - The Sorting Floor - initially sorted size 0.txt](<SolutionsToTry/Year 62 - The Sorting Floor - initially sorted size 0.txt>)
- Goal: establish a zero-command SolutionsLowPercent record below the size-10
  Solutions50+ and size-12 main entries.
- Mechanism: do nothing.  The nine independent random cubes occasionally
  spawn in weakly increasing row-major order, satisfying the goal before the
  first frame is processed.
- Exact probability: `C(108, 9) / 100^9 = 3.9113958819e-6`, or about one win
  in 255,663 worlds.
- Witness: an independent search of the model's random worlds found seed
  239,189, whose values in row-major order are
  `[10,14,18,41,62,69,80,88,95]`; the isolated seed-offset emulator accepted
  the empty program at frame 0 with size 0 and displayed speed 0.
- Expected editor size: **0**.  The paste file holds only the header lines,
  so pasting it (or clearing the program by hand) leaves nothing to run; a
  lone label would not do, since the game refuses a label no jump leads to.
- Suggested live test: natural manual verification is impractical.  If a
  reproducible live-game RNG-start method becomes available, clear the
  program, run the matching world, and capture the immediate completion
  panel.
- Result: _not yet tested locally in the game_.

### [ ] Year 33 - Data Backup Day - one-shot low-percent size 5

- **Paste-ready program:** [SolutionsToTry/Year 33 - Data Backup Day - one-shot low-percent size 5.txt](<SolutionsToTry/Year 33 - Data Backup Day - one-shot low-percent size 5.txt>)
- Goal: establish a size-5 SolutionsLowPercent record below the size-7 main
  entry.
- Mechanism: every worker remembers its east value, selects one of its two
  equidistant cubes, and overwrites the selected cube.  The correct nearest
  tie choice in all eight pairs has probability close to `1/2^8`.
- Capped-emulator evidence: 44/10,000 wins (0.44%); every win completed in 146
  frames with displayed speed 3.  Re-measured 2026-11-03: still
  44/10,000, every win in 146 frames, which by the game's rule (16 ms a
  tick, whole seconds) shows 2 s.
- Expected editor size: **5**; all commands are available in Year 33.
- Suggested live test: repeated quick runs; roughly a few hundred attempts per
  observed win is plausible, but record the actual tie behavior.
- Result: _not yet tested locally in the game_.
