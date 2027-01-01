# Solutions to Try in the Real Game

Programs that should take a row of the record tables and only need the
game to confirm it. The game has kept every program that stood here
before, 49 of them on 2026-12-30 and eight on 2027-01-01, and their rows
are in the [README](README.md) now. Two new records have been found
since, and nineteen records can do with fewer commands.

## First: two new records

|  # | Level | Paste this | The game should show | The record now | Note |
|---:|:------|:-----------|:---------------------|:---------------|:-----|
| 1 | Year 54 - Terrain Leveler | [27-28 s](<SolutionsToTry/Year 54 - Terrain Leveler - speed 28 at size 200.txt>) | **27-28 s**, 200 commands | ~28 s, 190 commands | **depends on the exact timing** and may fail for that reason alone, see its entry; **the runs vary:** on average 28.2 s against the record's 29.3 s; 📋 can only be pasted in |
| 2 | Year 62 - The Sorting Floor | [8-9 s](<SolutionsToTry/Year 62 - The Sorting Floor - speed 8-9 at size 182.txt>) | **8-9 s**, 182 commands | ~9 s, 214 commands | **the runs vary:** on average 9.03 s against the record's 9.63 s |

Year 54's record shows ~28 s because the one run that the game has kept
was a good one; mostly it shows 29. So both programs need a control:
play each and its record three times and note every speed the panel
shows. The lower average takes the row. By the model that is the new one
in 99 cases of a hundred for Year 54 and in 87 for Year 62; in most of
the others the two come out equal, and then a few more runs decide.

## Then: the same seconds with fewer commands

Nineteen records get shorter without any change in the play. Labels,
jumps and `else` take no time in the game. So an `else` behind a jump
can go, an ending that stands in two places needs to stand only once,
and a block that only one jump leads to can stand where the jump stood.
The workers do the same at every tick: in the model each of these
programs plays the same rounds as its record, tick for tick, the lost
ones too.

So one kept completion is enough for each, and where a record's seconds
vary these vary in the same way. From the shortest run to the longest,
the main table first. The last three are for the table of 50 to 99
percent: a lost run, or the message that it failed too often, says
nothing against them.

|  # | Level | The record | Try | If it shows more | Mark |
|---:|:------|:-----------|:----|:-----------------|:-----|
| 3 | Year 12 - Unzip | 37 commands, 2 s | [36](<SolutionsToTry/Year 12 - Unzip - speed tie-break at size 36.txt>) | - | 📋 |
| 4 | Year 22 - Number Royale | 138 commands, 4 s | [135](<SolutionsToTry/Year 22 - Number Royale - speed tie-break at size 135.txt>) | - |  |
| 5 | Year 37 - Dangerous Spreadsheeting | 242 commands, 8 s | [239](<SolutionsToTry/Year 37 - Dangerous Spreadsheeting - speed tie-break at size 239.txt>) | - | 📋 |
| 6 | Year 38 - Seek and Destroy 3 | 180 commands, 9-10 s | [174](<SolutionsToTry/Year 38 - Seek and Destroy 3 - speed tie-break at size 174.txt>) | - |  |
| 7 | Year 57 - Neighborly Sweeper | 195 commands, 12 s | [192](<SolutionsToTry/Year 57 - Neighborly Sweeper - speed tie-break at size 192.txt>) | - |  |
| 8 | Year 61 - Lazy Pathways | 222 commands, 14 s | [220](<SolutionsToTry/Year 61 - Lazy Pathways - speed tie-break at size 220.txt>) | - |  |
| 9 | Year 23 - Sorting Hall | 110 commands, 15-16 s | [104](<SolutionsToTry/Year 23 - Sorting Hall - speed tie-break at size 104.txt>) | - |  |
| 10 | Year 21 - Big Data | 170 commands, 16-18 s | [136](<SolutionsToTry/Year 21 - Big Data - speed tie-break at size 136.txt>) | - |  |
| 11 | Year 43 - Multiplication Table | 209 commands, 20 s | [208](<SolutionsToTry/Year 43 - Multiplication Table - speed tie-break at size 208.txt>) | - |  |
| 12 | Year 52 - The Mode Code | 219 commands, 22 s | [218](<SolutionsToTry/Year 52 - The Mode Code - speed tie-break at size 218.txt>) | - |  |
| 13 | Year 36 - Seek and Destroy 2 | 209 commands, 33 s | [207](<SolutionsToTry/Year 36 - Seek and Destroy 2 - speed tie-break at size 207.txt>) | - | 📋 |
| 14 | Year 60 - Understaffed Sorting | 206 commands, 41-42 s | [203](<SolutionsToTry/Year 60 - Understaffed Sorting - speed tie-break at size 203.txt>) | - |  |
| 15 | Year 26 - Budget Brigade 2 | 143 commands, 58 s | [140](<SolutionsToTry/Year 26 - Budget Brigade 2 - speed tie-break at size 140.txt>) | - | 📋 |
| 16 | Year 30 - Fill the Floor | 118 commands, 62 s | [116](<SolutionsToTry/Year 30 - Fill the Floor - speed tie-break at size 116.txt>) | - |  |
| 17 | Year 42 - Important Email Organization | 191 commands, ~65 s | [185](<SolutionsToTry/Year 42 - Important Email Organization - speed tie-break at size 185.txt>) | - | 📋 |
| 18 | Year 25 - My First Shredding Memory | 180 commands, 128 s | [164](<SolutionsToTry/Year 25 - My First Shredding Memory - speed tie-break at size 164.txt>) | - |  |
| 19 | Year 38 - Seek and Destroy 3 (50 to 99 percent) | 106 commands, ~5 s | [83](<SolutionsToTry/Year 38 - Seek and Destroy 3 - 50 percent speed tie-break at size 83.txt>) | - |  |
| 20 | Year 21 - Big Data (50 to 99 percent) | 157 commands, 13-14 s | [143](<SolutionsToTry/Year 21 - Big Data - 50 percent speed tie-break at size 143.txt>) | - | 📋 |
| 21 | Year 60 - Understaffed Sorting (50 to 99 percent) | 206 commands, ~40 s | [203](<SolutionsToTry/Year 60 - Understaffed Sorting - 50 percent speed tie-break at size 203.txt>) | - |  |

## How to test one

1. Copy the level's present program out first, with the editor's copy
   button: a paste replaces it.
2. Open the program's file, select all, copy, and paste it into the
   level's editor. The editor must show the number of commands that the
   list gives.
3. Run it, and after the win let the game play its 25 random rounds. The
   completion counts once the panel records size and speed.
4. After a failed round go back to the elevator before the next try:
   until you leave the level the game replays the room that failed.
5. Note the size, the speed, completion or failure and the number of the
   attempt, best with a screenshot of the panel.

The game stops a run after 1,400 seconds, so a run still going then has
failed. A win here is evidence, not proof: a candidate leaves this file
when the game keeps a completion, or when it fails live.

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
- The figures dated 2026-12-22 are the present model's. It now closes
  the squares that a room's furniture and the manager's desk take up,
  gives a printer's first sheet the number the game gives it, and counts
  Seek and Destroy 1's last cube as the shredder does. Older entries
  keep the dates of their figures.

Rejected and superseded experiments are in
[REJECTED_APPROACHES.md](REJECTED_APPROACHES.md). The dated notes on how
the figures came about, one model update after another, are in
[QUEUE_HISTORY.md](QUEUE_HISTORY.md).

## The entries, in the order of the lists

### [ ] Year 54 - Terrain Leveler - speed 28 at size 200 📋

- **Paste-ready program:** [SolutionsToTry/Year 54 - Terrain Leveler - speed 28 at size 200.txt](<SolutionsToTry/Year 54 - Terrain Leveler - speed 28 at size 200.txt>)
- Goal: a speed record on the average, **28.2 s** against 29.3 s for the
  row's 190 commands (our own, kept by the game on 2026-12-30).
- **This program depends on the exact timing**, like the row's. One tick
  more or less at a hand-over changes the sum by one, and the round is
  lost. With the workers' turns shuffled it wins only 1 round of 300,
  the row's program 2 of 300. The game never shuffles them, and on the
  game's own code it wins all five deals tried, each at exactly the tick
  the model predicts. If it fails in the game even once at a tick that
  the model did not predict, it leaves this queue; the row stays as it
  is until the game has kept it.
- What is new: the plan is the row's. A worker waits one tick for every
  unit of the numbers it has seen and then lifts a cube, and the next
  one goes on with its own numbers. So a chain through six workers,
  twice from right to left, ends at a fixed tick plus the sum.
- Every hand-over is quicker. Waiting for a number means falling through
  a row of questions, one tick each. Here two of a worker's numbers have
  a row of questions each, and then a single question tells whether
  anything is left to do. So a turn takes 12 ticks beside the numbers
  themselves where it took 21, and 7 instead of 14 in the second round.
- The seventh worker, the clock that finds the average, now gives the
  word itself as soon as it knows the result; in the row the last one of
  the chain did it. By then everybody stands a row nearer to the cubes
  that are written last, so the writing takes about 20 ticks less.
- The runs vary. Over 4,000 rounds of the model (2027-01-01) it wins
  3,998 = 99.95%, at a mean of 28.21 s; the row's program wins as many,
  at 29.31 s.
- The panel shows the mean of the won rounds among its 25: by the model
  this program shows 28 s in two cases of three, else mostly 27, and the
  row's program 29 s in seven cases of ten, else mostly 28.
- On the game's own code, on five deals of the room, it completes after
  1,776, 1,641, 1,706, 1,635 and 1,713 ticks, the model's very ticks.
- It can only be pasted in, because `mem4 = set ne,se` names several
  directions, which the editor only allows on step and foreachdir.
- Result: _not yet tested in the game_.

### [ ] Year 62 - The Sorting Floor - speed 8-9 at size 182

- **Paste-ready program:** [SolutionsToTry/Year 62 - The Sorting Floor - speed 8-9 at size 182.txt](<SolutionsToTry/Year 62 - The Sorting Floor - speed 8-9 at size 182.txt>)
- Goal: a speed record on the average, **9.03 s** against 9.63 s for the
  row's 214 commands (our own, kept by the game on 2026-12-30), and with
  32 commands fewer.
- What is new: all five workers sort. In the record four of them put the
  four cubes of a stop in order, and the fifth helps only now and then.
  Here the five stand on four neighbouring squares and one beside them,
  and they put five cubes in order at most stops. So all nine are in
  order after fewer stops.
- The five do not decide at the same moment. Each one looks at what the
  one before has left and then takes its own cube. That costs a few
  ticks for every link of the chain, but nobody has to work out what the
  others will do, and one short rule per worker serves at every stop.
  Two who then hold their cubes the wrong way round change places on the
  way to the next stop.
- The runs vary. Over 4,000 rounds of the model (2027-01-01) it wins
  3,977 = 99.4%, at a mean of 9.03 s; the row's program wins 3,979, at
  9.63 s. With the workers' turns shuffled it wins 376 of 400 and the
  row's 379.
- The panel shows the mean of the won rounds among its 25: by the model
  this program shows 8 or 9 s, about as often, and the row's program 9 s
  in five cases of six, else mostly 10.
- On the game's own code, on five deals of the room, it completes after
  528, 532, 537, 529 and 528 ticks, the model's very ticks.
- Result: _not yet tested in the game_.

### [ ] Year 12 - Unzip - speed tie-break at size 36 📋

- **Paste-ready program:** [SolutionsToTry/Year 12 - Unzip - speed tie-break at size 36.txt](<SolutionsToTry/Year 12 - Unzip - speed tie-break at size 36.txt>)
- Goal: the speed row with **36** commands instead of 37, at the same
  2 s.
- What is new: nothing in the play, only commands that took no time are
  gone (see the list). In the model it plays 300 rounds tick for tick
  like the record, and wins them all.
- It can only be pasted in, like the record.
- Result: _not yet tested in the game_.

### [ ] Year 22 - Number Royale - speed tie-break at size 135

- **Paste-ready program:** [SolutionsToTry/Year 22 - Number Royale - speed tie-break at size 135.txt](<SolutionsToTry/Year 22 - Number Royale - speed tie-break at size 135.txt>)
- Goal: the speed row with **135** commands instead of 138, at the same
  4 s.
- What is new: nothing in the play, only commands that took no time are
  gone (see the list). In the model it plays 300 rounds tick for tick
  like the record: both win the same 296.
- Result: _not yet tested in the game_.

### [ ] Year 37 - Dangerous Spreadsheeting - speed tie-break at size 239 📋

- **Paste-ready program:** [SolutionsToTry/Year 37 - Dangerous Spreadsheeting - speed tie-break at size 239.txt](<SolutionsToTry/Year 37 - Dangerous Spreadsheeting - speed tie-break at size 239.txt>)
- Goal: the speed row with **239** commands instead of 242, at the same
  8 s.
- What is new: nothing in the play, only commands that took no time are
  gone (see the list). In the model it plays 300 rounds tick for tick
  like the record, and wins them all.
- It can only be pasted in, like the record.
- Result: _not yet tested in the game_.

### [ ] Year 38 - Seek and Destroy 3 - speed tie-break at size 174

- **Paste-ready program:** [SolutionsToTry/Year 38 - Seek and Destroy 3 - speed tie-break at size 174.txt](<SolutionsToTry/Year 38 - Seek and Destroy 3 - speed tie-break at size 174.txt>)
- Goal: the speed row with **174** commands instead of 180, at the same
  9-10 s.
- What is new: nothing in the play, only commands that took no time are
  gone (see the list). In the model it plays 300 rounds tick for tick
  like the record: both win the same 298.
- Result: _not yet tested in the game_.

### [ ] Year 57 - Neighborly Sweeper - speed tie-break at size 192

- **Paste-ready program:** [SolutionsToTry/Year 57 - Neighborly Sweeper - speed tie-break at size 192.txt](<SolutionsToTry/Year 57 - Neighborly Sweeper - speed tie-break at size 192.txt>)
- Goal: the speed row with **192** commands instead of 195, at the same
  12 s.
- What is new: nothing in the play, only commands that took no time are
  gone (see the list). In the model it plays 300 rounds tick for tick
  like the record, and wins them all.
- Result: _not yet tested in the game_.

### [ ] Year 61 - Lazy Pathways - speed tie-break at size 220

- **Paste-ready program:** [SolutionsToTry/Year 61 - Lazy Pathways - speed tie-break at size 220.txt](<SolutionsToTry/Year 61 - Lazy Pathways - speed tie-break at size 220.txt>)
- Goal: the speed row with **220** commands instead of 222, at the same
  14 s.
- What is new: nothing in the play, only commands that took no time are
  gone (see the list). In the model it plays 300 rounds tick for tick
  like the record, and wins them all.
- Result: _not yet tested in the game_.

### [ ] Year 23 - Sorting Hall - speed tie-break at size 104

- **Paste-ready program:** [SolutionsToTry/Year 23 - Sorting Hall - speed tie-break at size 104.txt](<SolutionsToTry/Year 23 - Sorting Hall - speed tie-break at size 104.txt>)
- Goal: the speed row with **104** commands instead of 110, at the same
  15-16 s.
- What is new: nothing in the play, only commands that took no time are
  gone (see the list). In the model it plays 300 rounds tick for tick
  like the record: both win the same 298.
- Result: _not yet tested in the game_.

### [ ] Year 21 - Big Data - speed tie-break at size 136

- **Paste-ready program:** [SolutionsToTry/Year 21 - Big Data - speed tie-break at size 136.txt](<SolutionsToTry/Year 21 - Big Data - speed tie-break at size 136.txt>)
- Goal: the speed row with **136** commands instead of 170, at the same
  16-18 s.
- What is new: nothing in the play, only commands that took no time are
  gone (see the list). In the model it plays 300 rounds tick for tick
  like the record, and wins them all.
- Result: _not yet tested in the game_.

### [ ] Year 43 - Multiplication Table - speed tie-break at size 208

- **Paste-ready program:** [SolutionsToTry/Year 43 - Multiplication Table - speed tie-break at size 208.txt](<SolutionsToTry/Year 43 - Multiplication Table - speed tie-break at size 208.txt>)
- Goal: the speed row with **208** commands instead of 209, at the same
  20 s.
- What is new: nothing in the play, only commands that took no time are
  gone (see the list). In the model it plays 300 rounds tick for tick
  like the record, and wins them all.
- Result: _not yet tested in the game_.

### [ ] Year 52 - The Mode Code - speed tie-break at size 218

- **Paste-ready program:** [SolutionsToTry/Year 52 - The Mode Code - speed tie-break at size 218.txt](<SolutionsToTry/Year 52 - The Mode Code - speed tie-break at size 218.txt>)
- Goal: the speed row with **218** commands instead of 219, at the same
  22 s.
- What is new: nothing in the play, only commands that took no time are
  gone (see the list). In the model it plays 300 rounds tick for tick
  like the record: both win the same 297.
- Result: _not yet tested in the game_.

### [ ] Year 36 - Seek and Destroy 2 - speed tie-break at size 207 📋

- **Paste-ready program:** [SolutionsToTry/Year 36 - Seek and Destroy 2 - speed tie-break at size 207.txt](<SolutionsToTry/Year 36 - Seek and Destroy 2 - speed tie-break at size 207.txt>)
- Goal: the speed row with **207** commands instead of 209, at the same
  33 s.
- What is new: nothing in the play, only commands that took no time are
  gone (see the list). In the model it plays 60 rounds tick for tick
  like the record, and wins them all.
- It can only be pasted in, like the record.
- Result: _not yet tested in the game_.

### [ ] Year 60 - Understaffed Sorting - speed tie-break at size 203

- **Paste-ready program:** [SolutionsToTry/Year 60 - Understaffed Sorting - speed tie-break at size 203.txt](<SolutionsToTry/Year 60 - Understaffed Sorting - speed tie-break at size 203.txt>)
- Goal: the speed row with **203** commands instead of 206, at the same
  41-42 s.
- What is new: nothing in the play, only commands that took no time are
  gone (see the list). In the model it plays 300 rounds tick for tick
  like the record: both win the same 298.
- Result: _not yet tested in the game_.

### [ ] Year 26 - Budget Brigade 2 - speed tie-break at size 140 📋

- **Paste-ready program:** [SolutionsToTry/Year 26 - Budget Brigade 2 - speed tie-break at size 140.txt](<SolutionsToTry/Year 26 - Budget Brigade 2 - speed tie-break at size 140.txt>)
- Goal: the speed row with **140** commands instead of 143, at the same
  58 s.
- What is new: nothing in the play, only commands that took no time are
  gone (see the list). In the model it plays 60 rounds tick for tick
  like the record, and wins them all.
- It can only be pasted in, like the record.
- Result: _not yet tested in the game_.

### [ ] Year 30 - Fill the Floor - speed tie-break at size 116

- **Paste-ready program:** [SolutionsToTry/Year 30 - Fill the Floor - speed tie-break at size 116.txt](<SolutionsToTry/Year 30 - Fill the Floor - speed tie-break at size 116.txt>)
- Goal: the speed row with **116** commands instead of 118, at the same
  62 s.
- What is new: nothing in the play, only commands that took no time are
  gone (see the list). In the model it plays 300 rounds tick for tick
  like the record: both win the same 299.
- Result: _not yet tested in the game_.

### [ ] Year 42 - Important Email Organization - speed tie-break at size 185 📋

- **Paste-ready program:** [SolutionsToTry/Year 42 - Important Email Organization - speed tie-break at size 185.txt](<SolutionsToTry/Year 42 - Important Email Organization - speed tie-break at size 185.txt>)
- Goal: the speed row with **185** commands instead of 191, at the same
  ~65 s.
- What is new: nothing in the play, only commands that took no time are
  gone (see the list). In the model it plays 60 rounds tick for tick
  like the record, and wins them all.
- It can only be pasted in, like the record.
- Result: _not yet tested in the game_.

### [ ] Year 25 - My First Shredding Memory - speed tie-break at size 164

- **Paste-ready program:** [SolutionsToTry/Year 25 - My First Shredding Memory - speed tie-break at size 164.txt](<SolutionsToTry/Year 25 - My First Shredding Memory - speed tie-break at size 164.txt>)
- Goal: the speed row with **164** commands instead of 180, at the same
  128 s.
- What is new: nothing in the play, only commands that took no time are
  gone (see the list). In the model it plays 60 rounds tick for tick
  like the record, and wins them all.
- Result: _not yet tested in the game_.

### [ ] Year 38 - Seek and Destroy 3 - 50 percent speed tie-break at size 83

- **Paste-ready program:** [SolutionsToTry/Year 38 - Seek and Destroy 3 - 50 percent speed tie-break at size 83.txt](<SolutionsToTry/Year 38 - Seek and Destroy 3 - 50 percent speed tie-break at size 83.txt>)
- Goal: the speed row of the table of 50 to 99 percent with **83**
  commands instead of 106, at the same ~5 s.
- What is new: nothing in the play, only commands that took no time are
  gone (see the list). In the model it plays 300 rounds tick for tick
  like the record: both win the same 180.
- Result: _not yet tested in the game_.

### [ ] Year 21 - Big Data - 50 percent speed tie-break at size 143 📋

- **Paste-ready program:** [SolutionsToTry/Year 21 - Big Data - 50 percent speed tie-break at size 143.txt](<SolutionsToTry/Year 21 - Big Data - 50 percent speed tie-break at size 143.txt>)
- Goal: the speed row of the table of 50 to 99 percent with **143**
  commands instead of 157, at the same 13-14 s.
- What is new: nothing in the play, only commands that took no time are
  gone (see the list). In the model it plays 300 rounds tick for tick
  like the record: both win the same 172.
- It can only be pasted in, like the record.
- Result: _not yet tested in the game_.

### [ ] Year 60 - Understaffed Sorting - 50 percent speed tie-break at size 203

- **Paste-ready program:** [SolutionsToTry/Year 60 - Understaffed Sorting - 50 percent speed tie-break at size 203.txt](<SolutionsToTry/Year 60 - Understaffed Sorting - 50 percent speed tie-break at size 203.txt>)
- Goal: the speed row of the table of 50 to 99 percent with **203**
  commands instead of 206, at the same ~40 s.
- What is new: nothing in the play, only commands that took no time are
  gone (see the list). In the model it plays 300 rounds tick for tick
  like the record: both win the same 213.
- Result: _not yet tested in the game_.

## Optional, after the lists

- The Year 15 community six and the Year 30 probabilistic four are
  published rows that stand on their authors' own live runs; a
  completion here only confirms them. Read the crash warning of the Year
  30 four first.
- The Year 30 alternate five is an unpublished edit of the size-5 row whose
  only claim is a speed edge too small for the model to tell from noise.

### [ ] Year 15 - Shred Lines - community size 6 📋

- **Paste-ready program:** [SolutionsToTry/Year 15 - Shred Lines - community size 6.txt](<SolutionsToTry/Year 15 - Shred Lines - community size 6.txt>)
- Goal: locally confirm abfipes12's public size-6 program, imported to
  Solutions50+ below our size-8 main row (found in the 2026-08-17 source
  audit; it was never in our tables).
- Public evidence: abfipes12 reports 16/25 real-game wins (64%) at about
  950 seconds.
- Measured here (2026-12-22, with the four squares closed that the
  manager's desk takes up in this room): **709/1,000 plain**, 968 s on
  average, a completion kept on about two attempts in three; and 426/1,000
  shuffled, since its `giveto s` can find a worker below, and the two then
  meet on a tick that depends on the order they take their turns.  On the
  game's own code the model follows all four of the game's runs of it tick
  for tick.
- Mechanism: a random seven-direction walk with a guarded pickup/give; the
  give lands on the south shredder row.
- Expected editor size: **6**; paste-only (multi-direction random step).
- The Solutions50+ row already rests on the public evidence, so a local
  confirmation is optional.  A mutation search for a five under the
  machine rules found nothing.  abfipes12's own five, in the table under
  50 percent since 2026-12-26, wins only 42 of 1,000.
- Result: _not tested locally; the row stands on public evidence_.

### [ ] Year 30 - Fill the Floor - probabilistic size 4 📋

- **Paste-ready program:** [SolutionsToTry/Year 30 - Fill the Floor - probabilistic size 4.txt](<SolutionsToTry/Year 30 - Fill the Floor - probabilistic size 4.txt>)
- Goal: live-confirm the size-4 Solutions50+ row (already published at
  ~1127) below the size-5 main entry.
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
  main table's size-4 row.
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

### [ ] Year 34 - Seek and Destroy 1 - low-percent speed tie-break at size 71

- **Paste-ready program:** [SolutionsToTry/Year 34 - Seek and Destroy 1 - low-percent speed tie-break at size 71.txt](<SolutionsToTry/Year 34 - Seek and Destroy 1 - low-percent speed tie-break at size 71.txt>)
- Goal: the speed row of the table under 50 percent (n05ucc4u's
  84 commands, about 6 s) with **71** commands, at the same seconds.
- What is new: nothing in the play. A `mem1 = nearest datacube` whose
  value nobody reads goes (that was the 83 commands that stood here
  before), and twelve commands that took no time (an `else` behind a
  jump, endings that stood twice, blocks that now stand where the only
  jump to them stood). In the model all three play the same rounds tick
  for tick.
- By the present model it wins 36.0% of 4,000 rounds, like the row, in
  432 to 440 ticks (2027-01-01). The game keeps a completion only if 14
  of its 25 random rounds are won, so at this rate it keeps about one
  attempt in ninety.
- Result: _not yet tested in the game_.

### [ ] Year 44 - Unique Fashion Party - transient-survivor size 3

- **Paste-ready program:** [SolutionsToTry/Year 44 - Unique Fashion Party - transient-survivor size 3.txt](<SolutionsToTry/Year 44 - Unique Fashion Party - transient-survivor size 3.txt>)
- Goal: establish a size-3 SolutionsLowPercent record below the main table's
  size-4 row.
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
- Goal: a size-3 row for the under-50% table; the shortest program in the
  50% table has 4 commands.
- Mechanism: every worker takes its own cube, then performs an independent
  north/south random walk until falling through the disposal hole.  The level
  wins when all non-maximum holders have died while at least one maximum holder
  remains alive, and the survivors, who walk on for ever, keep holding the
  maximum for more than a second; losing the last maximum cube ends the run.
- Emulator evidence (2026-10-18, with the game's own goal and its deal of
  ten different numbers): 93/1,000 plain and 95/1,000 shuffled, winning runs
  averaging 1,018 frames (about 16 s).  Re-measured
  2026-12-22, with the room's furniture in place: 181/2,000 plain and
  154/2,000 shuffled, the winning runs averaging 15.2 and 16.0 s.  Every
  win completes far before the deadline.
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
