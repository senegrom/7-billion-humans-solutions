# How the queue's figures came about

These notes stood at the head of [SOLUTIONS_TO_TRY.md](SOLUTIONS_TO_TRY.md)
until 2026-12-22, one for each time the model changed and the queued
programs were measured again.  They are kept as they were written, oldest
first; the entries of the queue carry the current figures.  Three entries
that such notes name first, the paste tests of Years 23, 16 and 15, left the
queue on 2026-12-22: the game refuses to paste them (see
REJECTED_APPROACHES.md).

**Speed-evidence downgrade (2026-08-15):** two live A/Bs (Years 39 and
40) showed that frame-identical simulator evidence does NOT establish the
displayed speed: diagonal step substitutions regressed 36 to 41 in both
tests.  (The cause is not wall time, as first thought: the game counts a
fixed 16 ms per tick, averaged over the 25 random rounds it plays after a
visible win, so these were timings the model got wrong.)  Every speed
tie-break below therefore requires a live incumbent control run first;
discard the candidate on any displayed-speed regression.  Win/loss and
size evidence is unaffected.  (Re-run on 2026-10-23, the corrected model
reads all three refuted candidates slower than their incumbents, the
Year 40 ones by about the live margins, so a candidate it reads slower
is now dropped without a live run; one it reads tied or faster still
needs the control.)  (Re-run on 2026-10-26, with the printer's serve
timed as the game's, the model reads the Year 40 incumbent and its two
refuted candidates at exactly their live 36, 38 and 41 s, but the Year
39 stack as a tie with its incumbent, 35 against 35, where the game
showed 41 against 36: a modelled tie still needs the control.)  (Re-run
on 2026-11-06, with the walks timed as the game's, the model still reads
the Year 40 three at 36, 38 and 41 s, and now the Year 39 stack slower
than its incumbent, 36 against 35, as the game showed.)

Rates are quoted at the live 1,400 s clock, measured plain and under the
shuffled-dispatch screen (the worker dispatch order shuffled every
frame).

**Queue refresh (2026-09-28):** the search fleet stays stopped, and the
list below runs from the cheapest attempt to the most expensive, with the
optional items last.

**Withdrawn for safety (2026-10-18):** the game cannot handle a take,
give, pickup or set whose direction list gathers six or more things
(walls, holes and cubes all count): it faults.  The Year 30 eight-sided
take does that beside the printer in every run, so it is withdrawn and
must not be pasted; the parked Year 06 eight-square pickup goes with it.
(Decoded exactly on 2026-10-19; see CLAUDE.md: a list holds five
things, and only some lists survive one wall, hole or cube past the
fifth.  The corrected model crashes the Year 30 take in every world.)

**Paste markers settled (2026-09-28):** the editor's limits are now
known from the game itself (see COMMANDS.md): several directions on
`step` only from Year 30, never on `pickup`, `giveto`, `takefrom` or
`set`, and `myitem` from Year 21, one level earlier than these notes
used to say.  So the housekeeping look at the editor is dropped, every
entry below that has to be pasted now carries 📋, and the Year 23 paste
test's reasoning is corrected: no operand or command missing from a
level's editor had in fact been shown to survive a paste.

**Goal checks corrected (2026-10-16):** several of the model's goal
checks were corrected, and three entries change with them.  Injection
Sites counts a row only when it is whole, Injection Sites and Good
Neighbors stay open while anybody still holds a cube, and Local Maximums
wants every shredded number to be the largest some group started with.
So the Year 13 six, the Year 56 tier check and the Year 58 four (now
0/1000, with its published Solutions50+ row) are withdrawn; see
REJECTED_APPROACHES.md.

**Model re-measured (2026-10-18, after a review of the emulator against
the game's own code):** every queued program was measured again on the
corrected model, and the entries below quote the new figures.  Two
working rules change with it (see CLAUDE.md and the 2026-10-18 section of
REJECTED_APPROACHES.md): no give or take list falls through, so a give
list that names a printer goes to the printer, and an empty-handed give
or take at a shredder kills in every room.  The Year 62 list merge at 213
is withdrawn: it now does materially worse than its incumbent.  The Year
44 transient-survivor three leaves the parked long shots.

**Two speed ladders parked (2026-10-20):** a second review of the
emulator against the game's own code shows that the Year 67 ladder's
deleted tells are the presser's clock rather than padding, and that the
Year 68 ladder can never get the passing control run it needs.  Both now
sit with the parked long shots at the end, and neither needs game time.
(Both have since left the queue, overtaken by rows taken from another
table: the Year 68 ladder on 2026-11-22 and the Year 67 ladder on
2026-12-15; see REJECTED_APPROACHES.md.)

**Completions count only once kept (2026-10-21):** after a visible win
the game plays 25 fresh random rounds and keeps the completion only if at
least 14 of them win; otherwise it says the solution failed more than 50
percent of the random tests and saves nothing.  This holds on every level
from Year 09 on, and on the earlier ones once Year 09 is beaten.
CLAUDE.md's floor is therefore now a 35% win rate per run (about one kept
completion per 100 attempts), and the low-percent leads, all well below
it, now sit with the parked long shots.  After any failed round the game
replays that room until you leave the level, so go back to the elevator
before counting another attempt.

**Model re-measured again (2026-10-23, after the second review's fixes
landed):** every queued program was measured again; the entries quote
the new figures where they moved.  The Year 62 ladder is withdrawn: both
rungs now win 779 runs in 1000 against the incumbent's 980.  The Year 23
low-percent speed tie-break comes back from the parked long shots: its
size-21 rung wins 43% of runs, a kept completion about once in 17
attempts.  Yifeixuer's Year 40 program now runs in the model, which
reads it about 2 s slower than the incumbent, and the Year 15 community
six reads 67%, near its public 64%.  A candidate of our own that the
model reads slower than its incumbent is now dropped without a live run
(CLAUDE.md); none of the remaining tie-breaks does.

**Model re-measured for the game's hand-off (2026-10-26):** the model
now hands a cube from one worker to another as the game does (the giver
or taker meets its partner, then a throw, the cube's flight and a
catch), hands a printer's sheet over a tick sooner, grades the shredding
rooms on the cubes left in them, and keeps a worker that reaches into a
shredder on its square until the shredder has it.  Every queued program
was measured again, and four entries move.  The Year 15 community six
now wins 76% of plain runs and the Year 30 probabilistic four 76% on
both screens; yifeixuer's Year 40 program reads 3 s slower than the
incumbent, which the model now reads at its live 36; the Year 30
alternate five still reads about 8 s faster than the size-5 row plain,
but slower shuffled.  A give to a worker, or a take from one, meets its
partner on a tick that depends on the order the two take their turns,
which the shuffled screen redraws every frame and the game never does,
so a program that hands cubes between workers can lose far more runs
shuffled than plain: the Year 15 six wins about 45% there (see
CLAUDE.md's jitter rule).

**Model re-measured for the trade (2026-10-28):** a walker in the model
now trades places with a worker standing idle at its pin's stop, as in
the game, and pushes a worker aside from the tick its program reaches
its end.  Every queued program was measured again, and two entries move,
by little: the Year 30 probabilistic four wins 154/200 plain and 151/200
shuffled (301/400 on both screens), and yifeixuer's Year 40 program runs
a frame faster, still 3 s slower than the incumbent by the game's rule.
The Year 15 community six keeps its figures.

**Model re-measured for the approach square (2026-10-31):** a giver or
taker walking up to its partner in the model now heads, stride by
stride, for the floor square beside the partner nearest it, whoever
stands there, as the game does.  It waits for a worker it cannot push
aside, where it used to walk round to another square, and a worker
waiting there on the same partner holds all three until a fourth
worker's walk trades squares with the walker.  Every queued program was
measured again, and two entries move: the Year 30 probabilistic four
wins 131/200 plain and 130/200 shuffled (250/400 and 243/400 over 400
runs), and the Year 15 community six 142/200 plain and 93/200 shuffled
(730/1000 and 185/400).  On the game's own code, on the real levels, the
walk takes the new square wherever the old and new walks part, 20 times
in 20, and stands still in the same shapes.  Both programs stay above
the floor and keep their places in the list.

**Model re-measured for the look (2026-11-01):** a take aimed by direction
that finds a printer in the model now looks at its squares first and
walks to the printer's front only once the look is over, as the game
does; it used to set off at once and pay what was left of the look on
arrival.  Every queued program was measured again, and one entry moves:
the Year 30 probabilistic four wins 119/200 plain and 125/200 shuffled
(238/400 and 243/400 over 400 runs).  The fall over 200 runs is the
seeds, not the change: over 2,000 runs it wins 1,262 plain, against
1,273 before.  On the game's own code, on the real levels, each of the
222 printer takes by direction in its runs of eight published programs
ends its look 33 ticks after it came up, before the worker moves.  The
four stays above the floor and keeps its place in the list.

**Model re-measured for the list draw (2026-11-02):** a step naming several
directions in the model now picks its square at random as the game
does, passing over a square with a body or a claim on it, and gives way
to a walker it blocks while it waits, keeping the square it picked; a
step at a remembered thing gives way too once it has set out; and the
model draws the game's random numbers for a look aimed by several
directions, and twice at a printer's serve, as the game does.  Every
queued program was measured again, and four entries above the parked
long shots move.  The Year 15 community six wins 146/200 plain and
77/200 shuffled (698/1000 and 165/400), 68.5% of 8,000 plain runs
against 74.3% before; the Year 30 probabilistic four 115/200 and
123/200 (240/400 and 215/400; 1,198/2,000 plain against 1,262);
yifeixuer's Year 40 program now reads level with the incumbent, 36 s by
the game's rule; and the Year 30 alternate five reads slower than the
size-5 row over 200 worlds on both screens but faster over 1,000.  On
the game's own code, on the real levels, the model now follows all four
runs of the Year 15 six tick for tick, every square it draws included,
and the three whole runs of the Year 30 four for 1,617 to 9,527 ticks.
No entry falls below the floor, and the order stands.  Four parked long
shots move a little.

**Model re-measured for the bodies' paths (2026-11-03):** a worker's
body in the model now takes the game's path through a stride.  A
direction step that swings round a floor cube curves out through the
game's points, and one rising diagonally onto a cube climbs through the
square straight above the one it leaves; a walk along a route steers
each stride's body through its points and leaves it short of a square's
centre where a stride ends in the middle of the route, walking it on to
the centre while the next stride is refused; and a `foreachdir` look
finds whoever stood on its square as the game's tick began.  Every
queued program was measured again, and six entries above the parked long
shots move, by little.  The Year 15 community six wins 147/200 plain and
76/200 shuffled (691/1000 and 162/400), 68.8% of 8,000 plain runs
against 68.5%; the Year 30 probabilistic four 125/200 and 106/200
(249/400 and 208/400), 60.1% of 8,000 plain runs as before but 2,065 of
4,000 shuffled against 2,194, and about 1 run in 70 now crashes (see its
warning); the Year 38 speed tie-break wins 989/1000, and its fallback
and the incumbent 997/1000, from 992 and 998; the Year 40 incumbent now
runs a frame faster than yifeixuer's program, both still 36 s by the
game's rule; the Year 38 community six-seven averages 438 frames, from
437; and the Year 30 alternate five reads 4 s faster than the size-5 row
over 1,000 plain worlds and level with it shuffled.  Every rate and
average over 200 to 1,000 runs moves within noise.  On the game's own
code, on the real levels, the model still follows all four runs of the
Year 15 six tick for tick, and the three whole runs of the Year 30 four
now for 1,617 to 19,923 ticks.  No entry falls below the floor, and the
order stands.  One parked long shot moves a little.

**Model re-measured for the walks' timing (2026-11-06):** the model now
times a worker's walks as the game does.  A walk along a route that ends
short of its last square's centre leaves the next walk a tick late; a
step at a remembered worker that ends beside it once its stride is
refused, and an errand given up where it stands, forget the refused
stride, so the worker stands and walkers go round it; every item command
that walks to its thing sets out a tick after it comes up, and a feed
hands its cube to the shredder a tick or two sooner; a worker that lands
from a direction step, or from a step at a remembered thing on its
walk's last square, stands on its square to the other workers' routes
from the tick it lands, unless another direction step comes next; and a
walk refused while its body stands short of its square's centre walks
the body on to the centre first, claiming its next square only once the
body is there.  Every queued program was measured again, and six entries
above the parked long shots move.  The Year 15 community six wins
146/200 plain and 75/200 shuffled (691/1000 and 160/400), 68.8% of 8,000
plain runs as before; the Year 30 probabilistic four 120/200 and 106/200
(228/400 and 214/400), 58.4% of 8,000 plain runs against 60.1%, and
about 1 run in 53 now crashes, against 1 in 70 (see its warning); the
Year 38 speed tie-break wins 988/1000 plain and 989 shuffled, and its
fallback and the incumbent 997/1000 as before; yifeixuer's Year 40
program runs 2,298 frames and wins 223/1000 shuffled, from 263, while
the incumbent runs 2,295, as on the game's own code, both still 36 s by
the game's rule; the Year 38 community six-seven averages 437 frames,
from 438; and the Year 30 alternate five now reads faster than the
size-5 row on both screens over 200 and over 1,000 worlds, within noise.
Every other rate and average over 200 to 1,000 runs moves within noise.
The model now reads the Year 39 diagonal stack slower than its
incumbent, as the game showed (see the speed note above).  On the game's
own code, on the real levels, the model now follows all three whole runs
of the Year 30 four and the Year 40 incumbent's run to their ends, and
matches every worker's hands in the four runs of the Year 15 six too.
No entry falls below the floor, and the order stands.  Two parked long
shots move a little.

**Model re-measured for the first stride and the bodies' reads
(2026-11-09):** the model now follows six more of the game's rules.  A
shredder counts a cube as its blades take it in, 20 ticks after the
hand-over, and a room graded on how many cubes its shredders took is won
then; a walker asks for its next square only with its first stride, so a
walk taken up and not yet set out trades places with nobody and gives
way to nobody, and chooses its first square as it sets out; a walker's
fall into a hole begins as its body nears the hole's middle, two ticks
before a straight stride into it ends, and frees its squares then; a
step at a remembered worker looks for that worker where its body is;
`nearest worker` measures every worker's body where it is, as the bodies
stand at the reader's turn in the tick it takes the command up; and a
calc that divides by zero kills its worker 79 ticks after it is taken
up, the worker staying in the room while it dies.  Every queued program
was measured again, and seven entries above the parked long shots move.
The Year 38 speed tie-break wins 994/1000 plain and 995 shuffled at 617
frames, and its fallback and the incumbent 997/1000 at 627 to 628, still
9 s against 10; the Year 59 tie-break runs 444 frames against its
incumbent's 429, 7 s against 6 by the game's rule, the incumbent at its
live 6, so the model now reads it a second slower, and it leaves the
queue (CLAUDE.md's speed rule; see REJECTED_APPROACHES.md); the Year 58
list merge and its incumbent run 187 frames, 2 s by the game's rule, the
record's live speed, and both win 844/1000 shuffled, the same runs, from
1000; yifeixuer's Year 40 program runs 2,311 frames, where its last cube
lands on the game's own code, 16 frames behind the incumbent, both still
36 s by the game's rule; the Year 38 community six-seven wins 670/1000
at 439 frames; the Year 30 probabilistic four 117/200 plain and 106/200
shuffled (228/400 and 219/400), 58.3% of 8,000 plain runs against 58.4%,
and still about 1 run in 53 crashes (see its warning); and the Year 30
alternate five still reads faster than the size-5 row on both screens
over 200 and over 1,000 worlds, now by 1 to 12 seconds, within noise.
The Year 15 community six keeps its figures.  On the game's own code, on
the real levels, the model still follows all three whole runs of the
Year 30 four, the Year 40 incumbent's run and the four runs of the Year
15 six to their ends, and now the Year 59 speed record's run too.  No
entry falls below the floor, and the order of the rest stands.  Three
parked long shots move: the Year 44 four and three a few runs in 1,000,
and the Year 68 ladder's incumbent, which the model now wins every plain
run at its live 16 s.

**Model re-measured for the trades, the walk-ups and the glances
(2026-11-13):** the model now follows thirteen more of the game's rules.
A walker with a route that a swap, a give-way or a rotation moves
strides as on a walk of its own, from where its body stands, and lands
as after a stride of its own, settling a tick before it acts again and
still wanting the square it was bound for; the walker whose step closes
a swap or a rotation sets off on that tick, whatever it was doing, and
the others on their next turns; a printer serves every sheet it is asked
for, in a room graded on what its shredders took too; a step at a
remembered thing is over on the tick its walk lands where it finds its
thing; a step that gives way round a floor cube, its own square still to
walk on to, lands at the last point before the centre and walks on from
there; a direction stride's points are laid from the square the worker
held as it set out; a give's or a take's walk up to its partner heads
for the floor square beside the partner nearest the walker's body, asks
for its first square only as it sets out, and stands to the other
workers' routes from the tick it lands; a `foreachdir` glance at a
square where a worker stands with no cube names the worker, and a glance
reads its square's floor a tick sooner, so it still finds a cube that a
worker earlier in the turn lifts as the glance is taken up; and a memory
slot reads a cube's number wherever the cube is, in a falling worker's
hands or in the air between two workers.  Every queued program was
measured again, and two entries above the parked long shots move, both
on Year 30 and both within noise.  The probabilistic four wins 111/200
plain and 120/200 shuffled (223/400 and 232/400), 58.4% of 8,000 plain
runs against 58.3%, and about 1 run in 58 crashes, against 1 in 53 (see
its warning); and the alternate five still reads faster than the size-5
row on both screens over 200 and over 1,000 worlds, now by 2 to 15
seconds.  Every other entry keeps its figures as quoted: the Year 15
nearest loop five runs 994 frames, from 992, still about 15 s, and the
Year 38 speed tie-break loses one run more in 2,000 on each screen,
neither in its first 1,000.  On the game's own code, on the real levels,
the model still follows all three whole runs of the Year 30 four, the
Year 40 incumbent's run and the four runs of the Year 15 six to their
ends, and now the Year 30 speed record's run, the Year 59 size record's
and the Year 50 size record's too.  No entry falls below the floor, and
the order stands.  No parked long shot moves.

**Model re-measured for the take-up tick, the machines and the rooms'
goals (2026-12-03):** the model now follows over twenty more of the
game's rules.  A walk whose last stride stops short of its square's
centre leaves the body resting there until its worker next walks:
`nearest` measures from that body, for a cube, a wall, a hole or a
machine as for a worker, and a cube thrown between two workers flies 8
ticks, not 18, when their bodies stand at different heights.  An item
command looks at the floor on the tick the game takes it up, in its
worker's own turn, so a cube that a worker later in the turn lifts or
sets down on that tick is still as it was; and a pickup aimed by
direction is bound to the cube its look found: it waits while another
worker holds that cube, and where the cube comes down on another square
it is over with empty hands, and no pickup lifts that cube again.  A
worker falling into a hole is still seen on the tick its fall begins,
and its fall ends in its own turn; a calc reads its operands as it is
taken up; and a command reached behind a `foreachdir` header's wait is
taken up at once, an item command settling there what it is aimed at.  A
give at a remembered worker that has left the room waits for good, and a
take at a memory slot that names only a cube is the error bubble as it
comes up.  A worker that tries to lift a printer or a shredder is found
by nothing that looks at its square once it is at work on the machine; a
cube handed to a shredder stays in the slot that remembers it through
its 20-tick flight, and a step at that slot goes after it; and a step
that names only the worker's own square takes no time.  On Cubical
Communication a fed shredder is busy for 81 ticks; Budget Brigade 2's
printer serves its fixed sheet, a 50, once a run; Uniquely Disposed
judges a give as it is taken up and is won 82 ticks after the last
hand-over; and on Biometric Access and Identify Yourselves a worker's
explosion no longer ends the run.  Welcome, Transport Squad, Intro to
Shredding and Number Royale want every worker still in the room to have
finished its program, a worker counting as finished from the tick the
game takes its `end` up; Collation Station is won once its line has
stood for more than two seconds, or when every worker still in the room
has finished; and Automated Pleasantries is won on the tick the last
greeting is heard, each worker's first word at least half a second after
its western neighbour's.  Every queued program was measured again, and
four entries above the parked long shots move.  The Year 30
probabilistic four still wins 111/200 plain and 120/200 shuffled
(226/400 and 232/400), 58.6% of 8,000 plain runs against 58.4%, within
noise, and still about 1 run in 58 crashes (see its warning); the
alternate five still reads faster than the size-5 row on both screens
over 200 and over 1,000 worlds, now by 1 to 15 seconds; the Year 29
tie-break and its incumbent each make one item action more, 141, in the
same frames; and the Year 66 tie-break wins 184 shuffled runs in 1,000,
from 340, beside its incumbent's 185, from 358, both still winning every
plain run: a drop or a pickup that comes up on the tick another worker
lifts or sets down the cube on its square is now settled in its own
worker's turn, as in the game, and the shuffled screen deals the turns
afresh every frame.  Every other entry keeps its figures as quoted.
Among the published rows, the model now wins the Year 43 speed row every
plain run at 1,302 frames, its live 20 s, where it won none, and it
reads the Year 02, Year 03, Year 07 size and Year 47 speed rows at their
live 1, 2, 15 and 6 s, where it read 0, 1, 14 and 7.  And the
Solutions50+ Year 62 size program wins 92.4% of 4,000 plain runs, from
97.5%: a pickup takes its cube where another worker has just set it
down, and a later pickup at that cube waits to the clock.  On the game's
own code, on the real levels, the model still follows all three whole
runs of the Year 30 four and the four runs of the Year 15 six to their
ends, and now the whole run of the 241-command program that held the
Year 43 speed row until 2026-11-22, the runs of the two that held Year
26's rows, and eight runs of the two Year 62 size programs through that
pickup, a refused drop or a ring of workers waiting on one another,
three of them to the game's own 1,400 s, where the sort is still
unfinished.  No entry falls below the floor, and the order stands.  No
parked long shot moves in a figure its entry quotes.

**Model re-measured for the errand's walk, the two rooms' wait and the
pasted numbers (2026-12-12):** the model now follows ten more of the
game's rules.  A pickup aimed at a remembered cube asks after that cube
on every tick of its walk, in its worker's own turn: when another worker
lifts the cube first, a slot that `nearest` filled looks again at once,
and the walk turns to the next cube or stops where its body is, while a
slot that still names the cube walks its stride out and gives up there.
A worker left with its claim on a square its body does not stand on acts
from where its body is, and its next walk takes the body to the claimed
square first.  On Reverse Line and Understaffed Sorting a condition that
compares a direction with a kind of thing waits while a worker is
walking into the square it looks at, or while the worker on it is in the
middle of a drop or of a condition of its own.  A worker whose command
is over, with a direction step next, counts as under way to the others'
routes, which no longer go round it.  A walker that a trade sent off its
way keeps wanting the square it was refused and claims it once nobody
holds it.  A last command that is over as it is taken up holds its
worker two ticks before a walker may push it aside.  `nearest worker`
measures a printer's customer where its body leans into the printer.
Two memory slots that both hold things are compared by what they hold,
so a memory of a worker standing on a cube equals a memory of that
worker alone.  On Goodbye Humans a worker whose fall begins after the
goodbye is delivered still counts as standing.  On Biometric Access a
shredder killed by another worker's cube is out of sight from the 71st
tick after the hand-over, and a give or a take at it fails or waits for
good.  And a pasted number above 255 is kept as one byte (300 reads as
44), a number pasted on a condition's left reads 0 against a number, and
words between an assignment's target and its `=` are skipped.  Every
queued program was measured again, and seven entries above the parked
long shots move in a figure they quote.  The Year 30 probabilistic four
wins 114/200 plain, from 111, and 120/200 shuffled as before (231/400
and 228/400), 58.5% of 8,000 plain runs against 58.6%, within noise, and
still about 1 run in 58 crashes (see its warning); the alternate five
now reads level with the size-5 row over 1,000 plain worlds, 0.6 seconds
slower where it read 3 faster, and still faster on the other three
screens, all within noise; the Year 38 tie-break, its fallbacks and its
record move in the third decimal of their mean seconds, the two newer
trims by one shuffled win as well; the Year 42 tie-break and its record
each run a little over a tenth of a second longer on average, the trim
still 0.07 s sooner on the plain screen; the Year 29 tie-break's
incumbent averages 55.2 s shuffled, from 55.1; the Year 30 speed
tie-break's fallback at 216 wins 780 shuffled runs in 1,000, from 777;
and the smaller trim named in the Year 68 entry, which the game's own
code refuses, is now lost by the model too.  Every other entry keeps its
figures as quoted.  Among the published rows, the model now reads the
Year 20 size row at its live 11 s, where it read 15, and the Year 25
size row at its live 139, where it read 138.  On the game's own code, on
the real levels, the model now follows to their ends the whole runs of
the Year 20, Year 25 and Year 29 size records, 731, 8,714 and 3,780
ticks, and of the Year 25 speed record; five runs of the Year 42 speed
record and three of its queued tie-break, each begun on the cube numbers
of one world, end on the model's tick, seven of the eight followed
square for square; and a whole run of the Year 60 size record, 36,519
ticks, is followed through 273 waits.  That last run also shows a gap
the model still has: it counts Understaffed Sorting's row as sorted
while a cube is still in a worker's hands or lies outside the row, 880
ticks before the game does on that run, so its seconds for Year 60
programs may read early (see the caution in the Year 60 tie-break).  And
the Year 29 trim that failed live with one worker left holding a cube
(Y29 size 182 in REJECTED_APPROACHES.md), which the model used to win
every plain run, it now loses every plain run the same way.  No entry
falls below the floor, and the order stands.  No parked long shot moves
in a figure its entry quotes.

**Rows taken from another table (2026-11-22):** twenty-two rows of the
record table now carry programs from the abfipes12 table, whose times
are read from the game to the tick, and three entries leave this queue
with them.  The Year 09 tie-break at size 14 is settled: that table
lists this very program, its labels renamed, at 3.68 s, so it is the
Year 09 speed row now.  The Year 58 list merge at 102 and the parked
Year 68 ladder at 170 and 171 are overtaken by rows of 99 and 153
commands (see REJECTED_APPROACHES.md).  Yifeixuer's Year 40 program now
stands against a 126-command row.

**Search resumed (2026-11-22):** a scan for speed rows at fewer commands
runs again.  It trims each published speed program, one or two commands
at a time, and keeps what the model runs in the same shown second,
world for world, with the same item count and no worse shuffled.  Its
first entry is the Year 21 tie-break at size 40 below; the Year 29
tie-break at size 199 and the Year 58 and Year 40 ones followed on
2026-11-23, the Year 59, Year 30 and Year 66 ones on 2026-11-24.
Where a level's runs do not vary, a candidate is also run on the
game's own code; the entries say where that has been done, and Year
38's and Year 66's rest on the model alone.  On 2026-12-03 the scan ran
again on the re-measured model, wider (any two commands, three in a
short program), and found no further trim.  Since 2026-12-04 a second
search rewrites the programs of the levels whose runs do not vary
(a test changed, two branches joined, a command moved) and keeps what
the model runs in the incumbent's frames or fewer; it led to the
Year 59 tie-break.  Since 2026-12-05 the scan itself joins tests (two
branches under one `or`, a nested pair under one `and`), and the Year
59 tie-break at 124 is its first result.  The Year 30 tie-break at 214
came from the second search the same day: a flag that the record sets
and tests later gives way to a direct look.  The scan also had a blind
spot until that day: of each level's trims it verified only the three
smallest, so a sound trim behind three unsound ones was never looked
at, and the "no further trim" of 2026-12-03 was wrong.  With that fixed
it found the seven entries from Year 36 to Year 62 below, the newer of
the two Year 38 trims and the Year 68 tie-break at 150.  The first
eight are on levels whose runs vary, so they rest on the model alone
(Year 68's runs do not vary, and its entry has the counts of the
game's own code); where an entry says "measured, not derived", the
record does run what is removed, and the claim is only that 1000 plain
and 1000 shuffled worlds end as before.  The second search's pass
over every level, the same day, gave three more: the Year 30 tie-break
went from 214 to 213, and the Year 41 and Year 61 entries are new.  In
each a worker looks at the board where the record had it remember an
answer, and every worker still runs the record's commands in the
record's order.  On 2026-12-13 both searches ran again on the model
re-measured the day before.  The second search found what it had found
before, and so did the scan on every level but two.  On Year 68 its
smallest sound trim is now the 150 queued below: the smaller one that
the game's own code refuses is no longer won by the model.  On Year 42
it ended on trims of 122 to 130 commands whose item counts lie a few
tenths above the record's, which its own rule does not pass; measured
further, those tried lose a world in a thousand or so, or run slower
than the record.  Read by hand they led further: most of what the
record's walk north works out is read by one test only, and the Year
42 entry is now a 115 for the record's 145, with fallbacks at 130 and
139, each winning every one of 10,000 worlds and run on the game's own
code on the cube numbers of five.  The 140 queued on 2026-12-05 gave
way to them (see REJECTED_APPROACHES.md).

**Runs on the game's own code for the levels whose runs vary
(2026-12-15):** the entries of Years 36, 37, 38, 52, 55 and 62 no longer
rest on the model alone.  Each record and each queued trim was run on
the game's own code in five worlds, each run begun on one world's cube
numbers.  Every program completes in every world, and the model counts
the game's ticks on every run but in Year 38's room, which it calls won
20 ticks early (see that entry).  Each pair was also measured over 5000
plain and 5000 shuffled worlds, where 1000 and 1000 had hidden or
understated the worlds some trims lose; the entries give the new figures
and say which worlds those are.  Two entries changed their programs.
Year 36 leads with a 176 made by hand from the scan's results, with
fallbacks at 179 and 182; the 176 adds one look whose answer was read
from the game's own code before it was queued.  Year 38 leads with a 134
and a fallback at 135: the 123 and the 125 queued on 2026-12-05 win
97.8% and 98.4% of their plain worlds, under the README's 99% for the
main table, and stay in the entry marked so; the 140 and the 141 gave
way to the new pair (see REJECTED_APPROACHES.md).  Year 60's entry got
its runs on the game's own code later the same day: the record and the
trim complete in five worlds each, the trim two to six ticks sooner, and
the game counts the row sorted 54 to 217 ticks after the model does
(see its caution).  The rooms of Years 61, 66 and 67, which gave no
verdict on the game's own code here, run there since the same day: the
Year 61 and Year 66 tie-breaks complete on the model's ticks, beside
records that complete on their published ones (see the entries), and
the five parked Year 67 files do not complete.

**Year 67 speed row taken from another table (2026-12-15):** the record
table's Year 67 speed row is now the abfipes12 table's 221-command
program, motlin and commonnickname's, timed there at 40.608 s.  On the
game's own code here it completes after 2,538 ticks, that very time, a
second under the 41 s of the 210-command row it replaces.  The parked
Year 67 ladder at 205 to 209 was cut from that 210-command program to
keep its 41 s, so it can take no row any more, and on the game's own
code none of its rungs completes.  It leaves the queue with its five
files (see REJECTED_APPROACHES.md).

**Two search nights (2026-12-22 to 24):** after the five new records of
2026-12-22 the first night brought Year 21's and the second fifteen
more: Years 12, 23, 25, 26, 36, 37, 38, 42, 52, 53, 54, 60, 61, 62 and
67. They are new plans, not trims, so each entry says what is new in it.
Two of them were queued in a slower form first and replaced before the
morning, Year 36 at 44 s and Year 60 at 49 s. The speed rows for which
the two nights found nothing are listed at the end of
REJECTED_APPROACHES.md.

The first Year 36 program won in the model and hung on the game's own
code. It refreshed a remembered cube by copying a slot onto itself, and
the game empties a slot that is copied onto itself unless it holds a
number; the model kept the cube. Since 2026-12-24 the model empties it
too. No published or queued program copies a slot onto itself, so no
older figure changes.

**Four rows changed after a look at the web (2026-12-24 and 25):** a
search through GitHub, the game's Steam forum with most of the topics
its list hides, the Steam guides, videos and pages in a dozen languages
found two programs and one screenshot that beat a row here.

Year 60 has a row in the table of 50 to 99 percent now: OilyMac's 8
commands, posted on 2018-08-31 in a topic that the forum's list no
longer shows
([Year 60 in 8 commands](https://steamcommunity.com/app/792100/discussions/0/1735463620086580069/)).
They worked for the author in two of eight attempts, once at 1,091 s,
which the result panel shows, and once at 1,203 s; another player's test
took 1,109 s with 9 of 25 rounds lost. The model wins 1,645 of 3,000
rounds, at 1,141 s.

The Year 21 speed row of the same table is now the abfipes12 table's
program of 91 commands. It wins 50.7% of 30,000 rounds of the model at
14.7 s on average, and on the game's own code it does on four deals what
the model does. The 53 commands it replaces win more often, 68.4% of
38,000 rounds, but take 16.5 s.

The Year 65 size row keeps its 14 commands and drops from 369 to 365 s.
The 369 s were dmr's program of January 2019, which commonnickname
copied out from a picture for the table, so the row names dmr again in
place of commonnickname. A screenshot of yifeixuer's from 2018-09-28
([Year 65 14i](https://steamcommunity.com/sharedfiles/filedetails/?id=1524689934))
shows 14 commands at 366 s and, behind the panel, the end of the
program: a worker at the end of a line first walks back west and then
steps down, where dmr's steps down first. In that order dmr's program
takes 365 s, and on the game's own code it completes after 22,822 ticks,
the model's very number. Nobody has played this text in the game yet.

The Year 53 program of 7 commands moves from the low-percent table to
that of 50 to 99 percent: the present model wins 821 of 1,500 rounds
with it. n05ucc4u's 23 commands for the speed of Year 23 follow it for
the same reason: the model wins 22,488 of 44,000 rounds with them,
51.1%, more than four standard errors over one half. Both rates come
from the model. Two queued cuts of the Year 23 program lose their aim
with that and leave the queue (see REJECTED_APPROACHES.md).

**The tables' numbers checked against the model (2026-12-25):** every
row with a fixed speed shows the model's very second. Twelve rows
changed.

Year 61's 8 commands stood at ~473 s, which belonged to the 9 commands
listed before them. The abfipes12 table notes 573 and 645 s for the 8,
and in the model they take 595 s on average. The mean of 25 rounds,
which the game shows, did not fall below 487 s once in 200,000 draws.

Nine rows showed one timed run where more are known. They now give the
spread of all the speeds the game has shown, ours and those in the
abfipes12 table's files: Year 10 size, Year 30 at 5 commands, Year 38 at
8, Year 43 at 9 and 8, Year 52 size, Year 61 at 8 and 7, and Year 22 at
4.

The low-percent row of Year 54, 37 commands at ~10 s, is gone. In the
model it wins 2,987 of 6,000 rounds, the very rounds that the row of 50
to 99 percent wins with as many commands. No winning round takes less
than 16.6 s, and it is a second slower than that row on average.

Year 44's 4 commands had no speed yet. They win 444 of 6,000 rounds of
the model, and such a round takes about 20 s.

**motlin named on nineteen rows (2026-12-25):** the rows taken from the
abfipes12 table in November named that table's authors only. Its history
shows that motlin made the present, shorter version of nineteen of them,
Year 39's 115 commands from 173 for example, so those rows name motlin
as well: the speed rows of Years 9, 26, 30, 39, 40, 41, 56 to 61, 63,
64, 66 and 68, Year 66's size row, and Years 22 and 34 in the table of
50 to 99 percent. Year 40 names abfipes12 too, whose 148 commands came
between the 176 and motlin's 126.

**Six speed rows and a rare one change (2026-12-26):** every program
known to us was tried in the model, the old versions in the histories of
both public tables and the programs posted on the game's forum included.
Those that came near a row were run against it on the same rounds.
Better ones take these rows, and for each the game's own time is known:

- Year 36: commonnickname's program, shortened to 214 commands by
  motlin, takes 46.84 s on average. The row so far, senegrom's cut of
  the same program from 215 to 210 commands, takes 47.67 s (3,000
  rounds).
- Year 37: motlin and commonnickname's 243 commands take 10.15 s,
  senegrom's cut of commonnickname's 246 to 243, the row so far, 10.77 s
  (3,000 rounds). The authors measured 9.8 to 10.3 s in the game, so the
  panel shows 9 or 10. This one can be typed in the editor as well.
- Year 23: eiTTio's program, shortened to 9 commands by abfipes12, takes
  17.02 s, the 8 commands so far 17.43 s (8,000 rounds). The 9 held this
  row until 2026-08-17. The 8 are the 9 without their first question,
  and the row named senegrom for them, but n05ucc4u had published the
  same program in the original table in 2018.
- Year 38: abfipes12 and commonnickname's program, shortened to 135
  commands by motlin, takes 10.28 s, the 142 so far 10.39 s. Both win
  99.8% of their rounds. The abfipes12 table has gone on to 139
  commands, which lose even fewer rounds but take 10.55 s; this table
  takes everything from 99% on.
- Year 40: yifeixuer's 93 commands of 2018
  ([Year 40 36s](https://steamcommunity.com/app/792100/discussions/0/1728711392737304334/))
  show the same 36 s as the 126 so far. They had waited in the queue for
  a run of our own.
- Year 22, 50 to 99 percent: eiTTio's 7 commands, which the original
  table has listed since February 2019, show the same 2 s as the 9
  commands so far. Those are 0.4 s faster on average, but it would take
  some 25 kept runs of each to see it.

The first four come from the abfipes12 table. On the game's own code
they complete on the model's very tick: Year 36 after 3,000 and 2,731
ticks, Year 37 after 727, 602 and 724, Year 23 after 1,110 and 1,046 and
Year 38 after 631 and 697, each on another deal of the room.

Where two programs show the same seconds, a longer one takes the row
only if the game would show its lead within about a dozen kept runs of
each. Year 36's 214 commands need two, Year 23's 9 commands twelve. Year
21 keeps its 41 commands: the abfipes12 table had 82 that are 0.33 s
faster on average (8,000 rounds), but there the panel varies by several
seconds from one kept run to the next, and it would take well over a
hundred. The same measure ends the queued Year 23 program: its 20
commands are 0.22 s faster than the new row's 9, which takes about
forty. It leaves the queue together with four others that the new rows
overtake (see REJECTED_APPROACHES.md).

The table under 50 percent has a new row, abfipes12's 5 commands for
Year 15, one fewer than in the table above it. They won 3 of 25 rounds
for the author in the game and win 42 of 1,000 in the model, at about
1,170 s. The game itself never keeps so rare a success.

**Corrections after a review (2026-12-26):**

- Year 30's 4 commands stand at ~1127 s, the one time their authors note
  from the game. The 1211 s that stood beside it, and alone before, came
  from an old state of the model.
- Year 40's 7 commands show 404-488 s and Year 22's 4 commands 243-321
  s: the abfipes12 table has more runs of both than the row showed.
- Year 25's 5 commands are hingston's. A clean-up of the original table
  in 2019 exchanged the names of its two rows. The 32 commands of the
  speed row name abfipes12 as well, who cut them from 47.
- Thirty-six files carried the game version 2214M, which a clean-up of
  2026-08-17 had written over the version their programs were copied
  from. They show the version of their source again, 2235 in most.

**A hunt with what the game had confirmed (2026-12-27):** on the evening
before, nine programs of the queue had been played, and all nine did in
the game what the model had said. So its times can be trusted, and that
opened three fields that had hardly been searched.

The first are size rows that keep their number of commands and get
faster. Labels, `endif`, further terms of a condition and further
directions of a list cost nothing in the size, so a blind search moves
just these and lets the model time every program. It found the new forms
of Years 12, 14, 16 and 63; the ones for Years 24, 33, 50, 52, 53, 55,
57 and 65 came from a closer look at what each command does.

The second is the table of 50 to 99 percent. Lost rounds do not count
for the time there, so a program may bet on the usual case or give up as
soon as a round gets slow. The third are speed rows by a new plan: Year
52 in pairs, Year 22 with an end, Year 54 where waiting a tick for every
unit does the adding, Year 30 with an earlier change of places at the
printer. Year 58 keeps its two seconds with 26 commands, because one
long condition can tell several workers apart.

Every new entry was run on the game's own code, and the model counts the
same ticks on all of them. The one exception is Year 33: outside the
game its room stops at a `pickup` of the record's own program, so
nothing can be said there. A program for Year 58 in one second was
looked for and ruled out: no set of twenty cubes can be carried far
enough apart in 124 ticks.

In the evening the model moved into the search program itself. Before,
the two had talked to each other line by line, and nearly all the time
went into waiting. Now a search tries ten times as many programs, and
that paid most where a program is long and its time is fixed: Year 32
keeps its 30 s with 33 commands, where the row has 128 and the queue had
66, and Years 12, 43, 57, 59 and 65 got shorter too. A find must win
every one of twelve deals, and then 200, because a program with a random
step can win one deal by luck and look like a record.

New plans brought the seconds. In the two rooms with a decimal counter
the last digit changes at every press. In Year 67 three workers now take
turns at it, so the numbers up to 512 come in an even beat, and the
row's 40 s become 36. In Year 66 the record's workers take turns
already, and a better opening saves the second: 23 s instead of 24.

In the night to 2026-12-28 the quick change of workers at the printer,
by which Years 39 and 40 had come down before, reached the very first
change in Year 40: two workers push a third across the square in front
while the first sheet is still being printed, and the 29 s become 28,
the least that printer allows. A second kind of search helped there. It
may pass through programs that fail, at a price, and it took the plan
from 541 lines to 184 in eight minutes. Year 21 got a program half as
long for the same average, and Year 25 one with 180 commands in place of
241, because forty of them had never been run. For ten more levels it
was shown that the next second is out of reach; the list stands in
REJECTED_APPROACHES.md.

Programs that left the queue again within the day, overtaken by better
ones before anybody had tried them in the game: Year 58 at 77 commands,
now 26; Year 52 at 220 for the 23 s, then 207; Year 22 at 26, now 25;
Year 32 at 66, now 33; Year 43 at 223, now 209; Year 57 at 210, now 195;
Year 59 at 77, now 73; Year 61 at 228 for the 14 s, now 222; Year 65 at
114, now 113. In the night after it: Year 21 at 160, now 84; Year 25 at
241, now 180; Year 29 at 240, then 237; Year 30 at 126, now 118; Year 36
at 195, now 191; Year 39 at 203, now 143; Year 40 at 158 and 154 for the
29 s, now 153. Year 67's 38 s and Year 66's 24 s and Year 40's 29 s are
second choices now. On 2026-12-28: Year 36 at 191 and at 178 for the 41
s and at 204 for the 38 s, then 197 for the 36 s; Year 42 at 211, now
202. On 2026-12-29: Year 52 at 207 for the 23 s, now 219 for the 22 s;
Year 42 at 202 for the 68 s, then another 202 for the 67 s, then 207 for
the 66 s, then 212 for the 65 s, now 170 for the same; Year 29 at 237
for the 51 s, then 247 for the 50 s, now 248 for the 49 s; Year 36 at
197 for the 36 s, then 194 for the 34 s, now 209 for the 33 s; Year 37
at 246 for the 9 s, now 242 for the 8 s. Year 22 at 130 for 4.4 s on
average, now 138 for 4.3 s; the 25 commands are a second choice now.
Year 62 at 213 for 9.9 s on average, now 214 for 9.6 s. Year 60 at 205
for 43 s and at 206 for 42 s, now 205 for 41 s. Year 26 at 127, now 143
for 58 s practically always. Year 29 at 248 for 49 s, now 251 for 48 s.
Year 42 at 170 for 65.4 s on average, now 191 for 65.0 s. Year 60 at 205
for 41.7 s on average, now 206 for 41.5 s. Year 23 at 80 for 16.3 s, now
110 for 16.1 s. Year 54 at 195 for 30 s, now 190 for 29 s. Also on
2026-12-29 one word was changed in the 118 and the 134 commands of Year
30 and in the 219 of Year 52. They emptied a memory slot by asking for
the nearest of a thing that the room does not have. But a level's
`nearest` knows only the things of its own room, and a paste that names
another gets one from that list in its place. So the texts that stood
here before would not have won in the game, or only in 67 s.

**New records that the game has kept:** programs of the queue that the
maintainer has played since 2026-12-26, with the seconds the panel
showed and why they are faster or shorter.

- **Year 12 - Unzip, speed** (2026-12-26): 43 commands, 2 s, where the
  row stood at 19 commands and 3 s (n05ucc4u). In the old record four of
  the twelve workers need a fourth question to find their place, and
  there is time for three. Here the two at the ends, who know their
  place after one question, leave their cube lying and walk off with
  empty hands at once. The next two or three colleagues see them pass
  and know one question earlier which way their own cube goes. At the
  end the two turn back and lift a cube from the square beside them; the
  cubes all look alike. The run takes 187 ticks, 2.99 s, the very last
  that show 2, and every run takes the same time.
- **Year 44 - Unique Fashion Party, size** (2026-12-26): 4 commands, 11
  s, where the row stood at 5 commands and 10 s (dmr). One question of
  seven parts sorts out who may stay. The numbers 0 to 6 lie on the five
  cubes of the first column and the top two of the second, so the seven
  workers who pick those up must live and the other 38 must go. The last
  part spares the first column by its wall. Everybody else goes as soon
  as a neighbour on one side is gone, which clears the room in waves
  from its edges, and the two of the second column stay because their
  neighbours do. Every run takes the same time.
- **Year 30 - Fill the Floor, speed** (2026-12-26): 193 commands, 63 s,
  where the row stood at 218 commands and 81 s (commonnickname, motlin).
  The workers change more quickly at the printer: the next one already
  stands on the square in front while the one before is still being
  served, so a sheet leaves every 65 or 66 ticks where the old record
  needs 86, and that 56 times in a row. Four workers come in from the
  east and fill the right side, three fill the left side from the
  corners of the front, each in rows of its own. The run takes 3,963
  ticks, 63.41 s, and every run takes the same time.
- **Year 43 - Multiplication Table, size** (2026-12-26): 7 commands,
  ~635 s, where the row stood at 9 commands and 426-458 s (motlin). It
  writes first and calculates afterwards. Each of the nine workers walks
  up and down its own column at random. Where the cube under it is
  smaller than the one above, it lifts the cube, writes the number it
  remembers, sets the cube down and only then works out the next number,
  the cube above minus this one. So every cube but the first is written
  twice: first the header's negative, which is wrong on purpose, and on
  the next visit the right number, the difference to the cube above. The
  walk is random, so the runs vary a lot; ~635 s is the model's average,
  and the panel's own number is not noted here yet.
- **Year 52 - The Mode Code, speed** (2026-12-26): 222 commands, 29 s,
  where the row stood at 213 commands and 33 s (commonnickname). Six
  workers count one number each and step on every one of the 64 cubes.
  In the old record their way climbs the field row by row and ends at
  the top, so everybody walks back down past it. Here it is a closed
  round, up the left four columns, along the top and down the right
  four, and each worker ends where it began, just above the row of
  answers. So nobody has to walk to a common start either: four of the
  six begin to count on the bottom row, and stop one cube before the one
  they began with. A round takes 29.8 s on average; the model loses
  about one in 170, when one number lies more than 20 times in the
  field.
- **Year 54 - Terrain Leveler, speed** (2026-12-26): 232 commands, 39 s,
  where the row stood at 101 commands and 42 s (commonnickname). The
  seven workers add up the 49 numbers without ever meeting. A worker
  that has once looked at a colleague, or at the cube the colleague will
  lift, can read the number in its hands from anywhere in the room. So
  everyone writes the sum of its own seven cubes on the one it holds and
  walks on, and whoever needs that sum adds it from afar. The average is
  known after 1,581 ticks; in the old record, where one worker adds
  eleven times in a row, after 1,743. The writing is quicker too: seven
  chains of seven cubes, laid so that each worker moves on to the square
  it has just cleared. The run takes 2,488 ticks, 39.81 s, or up to five
  ticks less.
- **Year 60 - Understaffed Sorting, speed** (2026-12-26): 201 commands,
  ~46 s, where the row stood at 145 commands and 54-62 s
  (commonnickname, motlin). Six workers sort twenty cubes in one row.
  The old record sorts groups of three neighbours until nothing changes
  any more, and a small cube at the far end comes back only two squares
  at a time. Here an opening comes first: each worker looks at three
  cubes that lie side by side; the three in the west carry the greatest
  of theirs about eleven squares east, the three in the east carry the
  least about as far west, and each sets it into a gap that another one
  has left. In each half a second, shorter exchange of the same kind
  follows. By then the row is roughly in order, and the old record's own
  sorting, in a shorter form, has much less to do. The runs vary with
  the numbers: the panel showed 46 s, and by the model it shows 43 to
  50. The model loses about one round in 150.
- **Year 26 - Budget Brigade 2, speed** (2026-12-26): 139 commands, ~59
  s, where the row stood at 54 commands and 60 s (psam, n05ucc4u,
  motlin). Nobody may walk here, so each of the twenty cubes goes from
  hand to hand, up a column of four workers and then left or right along
  a row to a shredder. The worker at the top of the column sets the pace
  for the whole room, with 157 ticks a cube in the old record. Here the
  neighbour on its left takes the small cubes out of its hands without
  being asked. The one at the top can stand still for that, and a small
  cube after a great one costs only 142 to 150 ticks. If the neighbour
  has taken a cube for the other side, it goes back by way of a third
  worker. The runs vary a little with the numbers printed: 59.97 s on
  average, so by the model the panel shows 59 s in seven cases of ten
  and else 60. A take with two directions is why it can only be pasted
  in.
- **Year 63 - Defrag Disordered, size** (2026-12-30): 9 commands, 149 s,
  where the row stood at 10 commands and 110 s (commonnickname, dmr). Up
  once and down once. In the row a worker goes up its column to lift, up
  again to set down, and then has a third loop that only brings it back.
  Here it lifts on the way up, seven squares, and sets its cube down on
  the way back, in the first gap from the top. So the loop for the way
  back is gone. On the way up it reaches out twice on every square, to
  the west and north and then to the east. The second `pickup` costs one
  of the two commands that the lost loop saves. It costs time too,
  because most of these reaches find nothing.
- **Year 36 - Seek and Destroy 2, speed** (2026-12-30): 209 commands, 33
  s, where the row stood at 214 commands and 46-47 s (commonnickname,
  motlin). Everybody goes up its column only once, in the longest
  columns too. Every shredder must get the smallest cube of its own
  column first and after that never a smaller one than before, so a
  worker has to know its cubes before it brings the first. Here a worker
  reads them on its way up: `nearest` names the cube it is standing on,
  and that costs no time. It keeps up to four of them sorted in its
  memory, lifts the uppermost cube from the square below it and walks
  back down with it in one go. Next to the shredder it feeds that cube
  if it is the smallest of all, else it puts it down there for later.
  The two longest columns hold seven cubes, three more than fit into the
  memory. Four workers with shorter columns each take one of their
  uppermost cubes right at the start, reaching over from the
  neighbouring column, and put it down in the last squares before the
  shredder. The owner passes these squares on every trip, so it reads
  what lies there on the way and takes each cube when its turn has come.
  Before, it went up a second time to look for the rest. One memory slot
  can hold several cubes at once. It shows the number of the first one,
  and a cube that has been shredded falls out of it, so the slot works
  like a queue. The second helper lays its cube down on the side that
  brings the pair into the right order, and then one look is enough for
  both. When the owner comes down with the cube from the top, it settles
  at once where that one belongs among them, so no later trip has to
  look again. Nobody asks any more in which column it stands: the cubes
  on the first three squares tell it for nothing.
- **Year 54 - Terrain Leveler, speed** (2026-12-30): 190 commands, 28 s,
  where the row stood at 232 commands and 39 s (senegrom). Time does the
  adding. In the row two numbers are added by a calculation, and that
  takes 122 ticks. Here a worker waits one tick for every unit of the
  numbers it has seen and then lifts a cube. The next one sees it at
  once and goes on with its own numbers. So a chain through the workers
  ends at a fixed tick plus the sum. The chain runs through six workers
  twice, both times from right to left. In the program that stood here
  before it turned round at the end of the line, and the one at the turn
  held up all the others while he fetched his next numbers. Now the one
  at the left end calls out when the first round is over. By then the
  first worker has long had his next numbers ready and begins the second
  round at once. The seventh worker is the clock. It asks every 49 ticks
  whether the chain has come to its end, because 49 more in the sum of
  the 49 cubes is one more in the average. For the last nine cubes,
  which only the clock has seen, it waits the less the greater their
  numbers are, so that they are in the count already when the chain
  ends. The last one in the chain calls out to all at once and does not
  wait for the clock, which finds the average in the meantime. Then
  everybody copies it from the left neighbour in one and the same tick
  and writes it down its own column.
- **Year 42 - Important Email Organization, speed** (2026-12-30): 191
  commands, 65 s, where the row stood at 145 commands and 72-74 s
  (abfipes12). It is the same program, laid out anew and shortened by
  -46 commands; the run stays within the same second.
- **Year 40 - Printing Etiquette 2, speed** (2026-12-30): 174 commands,
  28 s, where the row stood at 93 commands and 36 s (yifeixuer). The
  printer hardly ever waits. It needs 65 ticks for a sheet; in the
  record the next worker steps onto the square in front only when the
  one before has left it, which costs 21 more each time. Here a worker
  who waits beside the printer is pushed across that square by a
  colleague while another is still being served there, and it is served
  as it passes. So the 25 sheets come 65 to 72 ticks apart. The Year 39
  entry above and the 29-second program below work so too, but only from
  the third sheet on. Here two workers go straight to the north and the
  west of the square in front and push a third one across it while the
  first sheet is still being printed. That saves the second for the 28.
  Up to 1,812 ticks show 28 s. Its fallback, the next entry, shows 29 s
  with 153 commands.
- **Year 39 - Printing Etiquette 1, speed** (2026-12-30): 143 commands,
  27 s, where the row stood at 115 commands and 35 s (commonnickname,
  motlin). The way the workers change at the printer. In the record a
  sheet leaves it every 86 ticks, 65 for the printing and 21 for the
  next worker's step onto the square in front. Here the next worker
  already stands on that square while the one before is still being
  served, so a sheet leaves every 65 or 66 ticks. How two workers share
  that square: a worker with its sheet steps off the front onto the
  square where another waits. The two trade places, and the newcomer,
  whose place on the far side is already given away, slides across the
  front and is served as it passes. From the third sheet on the workers
  come in by turns from the east and from the north, and each leaves the
  way it came. The published Year 31 speed record changes its workers so
  too; the two Printing Etiquettes and Year 30 did not. Up to 1,749
  ticks show 27 s. A blind search over small changes took sixty commands
  out of the first version, mostly waits and pieces of the way that two
  workers can share. Its fallback, the next entry, keeps the record's 35
  s with 102 commands.
- **Year 52 - The Mode Code, speed** (2026-12-30): 219 commands, 22 s,
  where the row stood at 222 commands and 29 s (senegrom). Pairs. In the
  row each of the six workers counts one number and steps on every one
  of the 64 cubes. Here two workers share two numbers, and each walks a
  closed round over its half of the field, 32 cubes, and counts both
  numbers at once. The number in its hands tells a worker which pair it
  belongs to, so one condition decides at every cube whether it counts.
  The start is quicker than in the former entry. One of the three pairs
  keeps the cube as it is, so its two workers need not write and go
  first. They enter the round one square later than the others and count
  the square they left out at the very end. At the end the partners
  exchange what they know, and nobody looks for the other any more. A
  worker waits beside its place until the nearest colleague shows the
  number of its own pair. It remembers that colleague, writes its part
  of the other's number on its own cube, and as soon as the partner's
  number changes it knows the part it was waiting for, from afar and for
  nothing. Now and then a round is lost, because a neighbour from
  another pair shows the same number at the wrong moment and is taken
  for the partner, or because a number occurs more than 13 times.
- **Year 60 - Understaffed Sorting, speed** (2026-12-30): 206 commands,
  41-42 s, where the row stood at 201 commands and ~46 s (senegrom). A
  third round of long carries before the sorting begins. Six workers put
  twenty cubes in order. They walk along the row and set every three
  neighbours right, and that is slow for a small cube that lies far in
  the east: it comes only two squares west whenever a worker passes it.
  So the program first lets the workers trade in pairs. The western one
  of a pair carries the greatest of its three cubes east, the eastern
  one the smallest of its three west, and each sets its cube down in the
  hole that the other has left. The record does this twice, over eleven
  squares and then over three to six. Here it happens three times, twice
  over some ten squares and once over six. The third round takes about
  four seconds and saves nearly seven in the sorting. It also leaves the
  workers evenly spread along the row, and that is where the sorting
  begins best. The lines for it come from a loop: all three rounds are
  one piece of program inside a `foreachdir` with three directions. The
  loop counts the rounds by itself, and the square it shows tells a
  worker which round has begun. Against the 42 s that stood here at
  first the sorting is shorter: the five ways to set three cubes right
  share more of their lines. The lines won go into the trades, where
  three of the workers now choose their cube among four squares instead
  of three. And nobody takes a cube any more on which a colleague still
  stands; that had cost most of the lost rounds. The newest gain comes
  from the way of the traders: who carries his cube west walks in the
  row above and meets nobody.
- **Year 67 - Decimal Doubler, speed** (2026-12-30): 222 commands, 36 s,
  where the row stood at 221 commands and 40 s (motlin, commonnickname).
  Three workers take turns at the last digit. One comes to its sensor
  from the north and leaves it to the north-east, the next comes from
  the north-east and leaves to the north. So every new number is a swap
  of two neighbours, and the third worker writes its next number
  meanwhile. From 4 to 512 a number comes every 63 ticks, in the record
  more and more slowly. The other four pass the tens, hundreds,
  thousands and ten-thousands on in a chain that hardly ever waits: a
  step to a square where somebody stands waits by itself until that
  square is free. Two of them do the same work, one digit apart and one
  beat after each other, and share their commands. So 16,384 is shown
  after 1,164 ticks, in the record after 1,430. From there on every
  digit is changed in place, as in the record, and one tree of questions
  serves all the digits: it knows for every number, with and without a
  carry, what comes next. 13 ticks are left before the panel would show
  37 s. Two waits are lifts with full hands, which cost 95 ticks and do
  nothing else. A few cubes change hands with one or two ticks to spare;
  the record has such places too. The next entry, 38 s, is its second
  choice.
- **Year 29 - Biometric Access, speed** (2026-12-30): 251 commands, 48
  s, where the row stood at 200 commands and 52 s (motlin). Who fetches
  what, and in which order. Eleven workers feed eleven shredders, each
  one only its own, and the round ends with the last of the 69 cubes.
  All of them have to pass a neck two squares wide on every trip. In the
  record some are done long before the others. A search that played the
  whole room through for every idea has shared the cubes out anew, so
  that all are done at nearly the same time and stand less in each
  other's way at the neck. Landmarks save the detours. In the record a
  worker finds its way back into the hall by the one cube it saw at the
  start. Here a worker who walks past a cube remembers it, which costs
  no time, and later walks straight back to where that cube lay. Two
  workers often run the same lines and still lift different cubes: a
  `pickup` with two directions takes for each of them the one that is
  there. That makes room for the new plan. Three workers are done early.
  Each of them reaches for a cube once more, finds none, gives with
  empty hands and so falls into its own shredder, in the last second or
  so before the round is won. Nobody's work is missing then: the model
  counts these losses in and wins every run, and so does the game's own
  code. Up to 3,062 ticks show 48 s. Its fallback, the next entry, keeps
  the record's 52 s with fewer commands.
- **Year 62 - The Sorting Floor, speed** (2026-12-30): 214 commands, 9
  s, where the row stood at 216 commands and 9-12 s (commonnickname).
  The fifth worker has something to do. Four workers sort nine cubes. At
  every stop they stand on four neighbouring squares and put these four
  cubes in order at once. Two pairs of cubes lie across the end of a row
  and so never belong to one stop, and the record makes a stop of its
  own for them. Here the four ask, with a single condition, at the stop
  next to such a pair whether it is the wrong way round. If so, they put
  it right in the same stop: everybody takes one step between lifting
  and setting down. That costs 30 ticks instead of nearly 100. After
  such a stop the four stand on other squares than usual, and one of the
  next places would stay empty. The fifth worker, who is idle in the
  record, waits beside the field, sees by the cube that is missing under
  his feet what has happened, and takes that place. In between he puts
  the two cubes beside him in the right order while the four work in the
  upper rows, so that one of their stops often has nothing left to do.
- **Year 22 - Number Royale, speed** (2026-12-30): 138 commands, 4 s,
  where the row stood at 20 commands and 5-6 s (abfipes12,
  martinez8859). The numbers become waiting times. All ten stand side by
  side. Whoever has less than 55 or a greater neighbour to the east is
  out and only pushes to the west. The others wait one tick longer for
  every step of their number and then push to the west as well. In a
  full row nobody can move as long as somebody further west still stands
  and waits, however far away he is. So a worker who sees his neighbour
  move in the very same tick as himself knows that somebody with a
  greater number stood in the way: he goes into the hole. The same
  question to the other side, asked a row further down, settles the
  rest. Those who are out make room for it early: each sees from the
  colleague to the east whether that one is beaten too, and leaves for
  the hole alone instead of waiting to be let through. In the record
  everybody walks to the wall, and only then do they compare. Its second
  choice, the next entry, does not lean on exact timing.
- **Year 37 - Dangerous Spreadsheeting, speed** (2026-12-30): 242
  commands, 8 s, where the row stood at 243 commands and 9-10 s (motlin,
  commonnickname). No look is wasted. Every worker does its own row
  alone, from the first number to the answer cube. One look after two
  steps tells it which kind of row it is in and shows it the row's first
  number as well. After that it looks exactly once for every further
  number, always from a square that lies on its way, and walks on as
  soon as the number is added. The adding is done with questions, about
  five ticks a number. A search has found a much shorter tree of
  questions for it: one condition asks up to eight things at once and
  still costs a single tick. The worker keeps the last digit of the sum
  in one slot and the rest in another, so the first number needs no
  adding at all. The room won that way went into the list of answers. A
  sum up to 44 is written straight from the list; the slow way, a
  calculation of 122 ticks, is hardly ever needed.
- **Year 26 - Budget Brigade 2, speed** (2026-12-30): 143 commands, 58
  s, where the row stood at 139 commands and ~59 s (senegrom). In the
  two rows the workers take instead of giving. Nobody may walk in this
  room. Every cube goes from hand to hand, up a column and then left or
  right along a row to its shredder. In the record everybody gives, and
  every hop costs about 90 ticks. Here each worker of a row takes from
  the neighbour nearer to the middle, and a take costs only 67 ticks if
  it comes up while the neighbour is just catching his cube. An ask that
  finds nothing costs 33, so they all ask again every 39 ticks, four
  times to one beat of the printer, and stay in step with the cubes that
  come. The one at the crossing gives away every great cube, and every
  small one that follows another small one. Only the first small cube
  after a great one is taken from him. That evens out his rounds, and
  small delays in the rows no longer hold up the column. The two rows
  keep a beat of their own: on the right the workers ask a tick or two
  later than on the left. So both sides stay in step with the crossing
  to the end, and hardly a round has a cube that waits for a whole turn.
  Nobody knows at the start on which side of the room he stands. The
  workers of the row ask to both sides in turn until their first cube
  comes.
- **Year 53 - 100 Cubes on the Floor, speed** (2026-12-30): 167
  commands, 23 s, where the row stood at 241 commands and 24 s
  (n05ucc4u). How the ten workers learn which ten numbers are theirs.
  The lifting, writing, setting down and walking takes each of them the
  same time, and nobody can shorten it. In the record they ask one
  question after the other at 33 ticks each, those at the cubes five of
  them. Here everybody looks at four squares at once, for the same 33
  ticks, and then asks what it saw: a cube, a colleague, a wall,
  nothing. Each of these questions takes one tick, and five of the ten
  know their part. Two more tell themselves apart for nothing: does the
  colleague I remember hold a cube by now? The last three look a second
  time, and the one of them with the longest way has only nine numbers
  to write, because one cube may stay 0. The numbers wait in memory four
  at a time, and one short loop does the writing for all ten. The last
  number written tells a worker which four come next.
- **Year 61 - Lazy Pathways, speed** (2026-12-30): 222 commands, 14 s,
  where the row stood at 231 commands and 15 s (commonnickname, motlin).
  Who corrects which square. Sixteen workers have 81 numbers to correct,
  and each number costs 123 ticks plus the way to it, so everything
  hangs on the one who is ready last. A search over the ways of all
  sixteen, which also reckons how they get past each other, found a plan
  in which nobody needs more than 936 ticks; in the record the last one
  needs 994. Six of them go west along a row each, three go north side
  by side at the western edge, and the others take a column or what is
  left near their way. Those who do the same moves share the same lines,
  or the plan would never fit into 255. Up to 937 ticks show 14 s, so
  one tick is left. The fallback, the next entry, keeps the record's 15
  s with 225 commands.
- **Year 25 - My First Shredding Memory, speed** (2026-12-30): 180
  commands, 128 s, where the row stood at 32 commands and 129 s
  (n05ucc4u, commonnickname, abfipes12). A plan of its own for each of
  the workers. The shredder takes one cube every 100 ticks, 76 cubes in
  all, so the time lies in how seldom it has to wait. In the record
  everybody always fetches the cube nearest to the shredder. The room
  empties from right to left, and at the end the ways are long and the
  shredder stands idle. Here some workers look, while they lift a cube,
  for the one nearest to it, remember it and come back for that one on
  the next trip. So far cubes go early, mixed with near ones. A search
  over the order of the trips found the plan. Up to 8,062 ticks show 128
  s. In one round of a hundred two workers happen to hold cubes with the
  same number, a colleague is taken for another, and the round takes 131
  s; it is won as well. Its fallback, the next entry, keeps the record's
  129 s with 26 commands.
- **Year 66 - Decimal Counter, speed** (2026-12-30): 230 commands, 23 s,
  where the row stood at 232 commands and 24 s (commonnickname, motlin).
  The opening. Everybody steps down and takes the cube to its west in
  one go. So the one spare cube is at the last digit from the start, and
  999,989 is shown 33 ticks earlier than in the record. The room has
  seven cubes, and up to 999,999 every number needs six of them on the
  sensors, or five where it holds a 0. So the last digit has only two
  cubes to change with, and three workers take turns with them: every
  change is a swap, one worker steps off the sensor and the next steps
  on with the new number. In the middle that gives a number every 72 or
  73 ticks, as in the record, and no program with two cubes can be
  faster there. At the end a second worker makes the last two presses:
  the one that has just lifted the 9 of the hundreds. So 1,000,001 and
  1,000,002 follow after 22 and 42 ticks. Six ticks are left before the
  panel would show 24 s. At a few presses a cube is set down or lifted
  on the very tick that still counts. The next entry has a tick to spare
  at each of the first 21 presses and is its second choice.
- **Year 30 - Fill the Floor, speed** (2026-12-30): 118 commands, 62 s,
  where the row stood at 193 commands and 63 s (senegrom). The double
  entry at the printer begins one sheet earlier. In the row two workers
  share the printer's front from the fourth sheet on, and the third
  still takes 88 ticks. Here the crossing takes place while the second
  sheet is being served, so every sheet from the third to the last comes
  65 or 66 ticks after the one before. The last sheets are handed out
  anew: the worker with the very last one sets it down right on the
  front, the moment it has it. The three workers of the west share one
  loop and the four of the east another. They tell their parts from what
  they remember, the nearest wall or the nearest cube before and after a
  step, which costs nothing. There is no further second in this room:
  the second sheet cannot be had before tick 164, and 57 more at 65
  ticks each end at 3,896 at best, where 61 s needs 3,874.
- **Year 23 - Sorting Hall, speed** (2026-12-30): 110 commands, 15-16 s,
  where the row stood at 9 commands and 15-17 s (eiTTio, abfipes12). One
  blind step, and the order in which everybody looks about. Twenty
  workers stand in a row, each with a cube, and two neighbours change
  places when both step towards each other. So a change waits until both
  have looked, and a look takes half a second. In the record a worker
  looks to one side as long as that helps, then to the other, for ever.
  Here everybody has a list. It begins with the side where the cube
  belongs, west for the small half and east for the great one, looks
  there twice and then by turns. After a step it goes on in the same
  direction, with a glance back in between. The lists come from a search
  over many thousand orders. Before the first look everybody takes one
  step blindly, to the side of its cube: neighbours who want to pass
  each other change places at once, and no look is spent on it. The
  holes which that leaves at the ends of the row are closed by a rule of
  their own: a small cube steps into every free square to its east, a
  great one into every free square to its west. After eleven looks
  without a step a worker's program ends. That helps the others: a
  worker who has ended changes places with everybody who steps towards
  him, at once and without a look of his own.
- **Year 21 - Big Data, speed** (2026-12-30): 84 commands, 17-18 s,
  where the row stood at 41 commands and 16-22 s (commonnickname,
  abfipes12). A worker with a good sheet does not always stop. Four
  workers share a printer, and in the record the last of them without a
  good sheet draws alone and needs more than 200 ticks for every new
  one. Here the first good sheet of a group goes down on the square
  north of the printer's front, and the one who found it goes on
  drawing. So to the end two draw by turns, and a sheet comes every 122
  ticks. Nobody counts, the floor does. Whoever finds a good sheet later
  walks north across that square and ends a little further on, and a
  worker whose program has ended is pushed on by the next one. So a
  worker standing on the stored sheet means three good ones, and a good
  sheet at the printer as well means that the group is complete. Then
  the last one takes the stored sheet from under the other's feet. Its
  fallback, the next entry, keeps the record's time with 32 commands.
- **Year 38 - Seek and Destroy 3, speed** (2026-12-30): 180 commands,
  9-10 s, where the row stood at 135 commands and 9-10 s (abfipes12,
  commonnickname, motlin). Nobody asks around at the shredder any more.
  Only the first cube shredded counts, and it must be the smallest of
  all 64. In the 142 commands that held the row until 2026-12-26 each
  worker finds the smallest of its column and compares it on the way
  with the colleagues it remembers; in front of the shredder five short
  steps with further questions follow, which cost about 90 ticks and
  settle only one round in sixteen. Here the workers of the nearest
  columns, who come too early, notice it by a step that the wall
  refuses. They wait right there, look around and compare; one with a 0,
  1 or 2 does not wait. The others walk straight on and give. And the
  ninth worker, who only steps aside in the record, looks after the row
  nearest to the start. So nobody else has to come back that far, and
  all lift sooner.
- **Year 57 - Neighborly Sweeper, size** (2026-12-30): 9 commands, 194
  s, where the row stood at 9 commands and 514-663 s (danrudmin, dmr,
  abfipes12). One question outside the loop. In the row a worker looks
  at its own square again before each of the eight neighbours, to see
  whether the cube there still needs its number, and every look takes 33
  ticks. Here it asks that once, when it comes to a square, and walks on
  if the cube is done. Inside the loop it only asks what the loop itself
  has seen, and that takes one tick. The count lives on the cube in its
  hand: at the first neighbour the hand is still empty and counts as 0,
  so nothing has to be set to 0 first.
- **Year 50 - Cubical Communication, size** (2026-12-30): 5 commands, 70
  s, where the row stood at 5 commands and 174 s (abfipes12). Only the
  numbers. No two shredders may run at the same time. Each of the four
  workers adds the number on its label, 1 to 4, to a count whenever it
  has reached for a sheet, and feeds its shredder when the count is one
  of those in the condition. So the condition is a timetable for all
  four. A search over such timetables found one with far less waiting
  between two shredders.
- **Year 14 - Intro to Shredding, size** (2026-12-30): 4 commands, 3 s,
  where the row stood at 4 commands and 4 s (hingston). Six workers
  stand before five cubes, and the one without a cube used to hold up
  the room: it reached into the empty, then tried to give nothing, 222
  ticks in all. Here everybody first walks both steps and then reaches
  for a cube to the north or the south. Five find theirs behind them.
  The one that has none finds the shredder before it and is drawn in,
  which takes 150. The level does not ask that all survive.
- **Year 65 - Defrag Ordered, size** (2026-12-30): 14 commands, 281 s,
  where the row stood at 14 commands and 365 s (yifeixuer, dmr). Where
  the `drop` stands. In the row a worker tries to set something down on
  every square it crosses, and with empty hands that costs 95 ticks each
  time. Here the drop stands inside the block that lifts, and the block
  serves twice: with empty hands at the next cube, where it lifts and
  walks to the cube it set down last, and with a full hand on a bare
  square, where the lift fails and the cube goes down. One condition
  covers both cases, because `c != myitem` holds when exactly one of the
  two, the square or the hand, has a number.
- **Year 12 - Unzip, size** (2026-12-30): 5 commands, 107 s, where the
  row stood at 5 commands and 118-157 s (abfipes12). The walk. The
  workers go about at random, and where the condition allows it they
  lift the cube above or below them and set it down where they stand. In
  the record they only step north and south, so each stays in its
  column, and the last ones wait long for their neighbours. Here they
  step north-west, south or east, so somebody comes by much sooner
  wherever something is left to do.
- **Year 33 - Data Backup Day, size** (2026-12-30): 7 commands, 13 s,
  where the row stood at 7 commands and 14-16 s ($uppenbaer, main-gi).
  `set c,e` in place of `set c`. A worker goes back and forth between
  its two cubes until it happens to hold the greater one and knows the
  lesser one's number. With one look at its own square and the one
  beside it, it knows that number a visit earlier.
- **Year 52 - The Mode Code, size** (2026-12-30): 15 commands, 240 s,
  where the row stood at 15 commands and 280-282 s (dmr). In the row
  every worker asks three questions on every square, among them whether
  it is time to go home and write. Here that question stands inside the
  block for the end of a line, so it comes up only there, and two
  questions a square are enough. The same block brings the workers into
  the field at the start and adds one to the number they look for.
- **Year 53 - 100 Cubes on the Floor, size** (2026-12-30): 8 commands,
  459 s, where the row stood at 8 commands and 509 s (Mrdoogey).
  `calc 10 + nw` in place of `calc nw + 10`. The sum is the same, but
  with the look on the right a calculation takes 32 ticks less, and
  every worker makes hundreds of them. By itself that change loses,
  because an old sum can then meet the new count at 10. So the condition
  asks `mem1 > 10` where it asked `nw != 0`.
- **Year 55 - Data Flowers, size** (2026-12-30): 7 commands, 144 s,
  where the row stood at 7 commands and 159 s (n05ucc4u). The lift comes
  before the step. In the row a worker leaves its own blank cube behind
  and climbs with empty hands, and every `write` on its way fails, which
  costs 95 ticks. Here it takes the blank cube along, and the writes
  work and cost 57.
- **Year 16 - Little Exterminator 2, size** (2026-12-30): 6 commands, 24
  s, where the row stood at 6 commands and 26 s (AlexMBrennan, n05ucc4u,
  abfipes12). `giveto n,se` in place of `giveto se`. On their way to the
  shredder the workers try to give at every stop, and a try that finds
  nobody costs 127 ticks. Beside the hole the list meets the hole first,
  and the try is over after 33. The first worker arrives earlier, and
  the others follow it.
- **Year 24 - Budget Brigade 1, size** (2026-12-30): 5 commands, 67 s,
  where the row stood at 5 commands and 70 s (n05ucc4u). Who does the
  work of handing on. In the row the workers take the cubes out of each
  other's hands. Here only the second in the line takes, from the one at
  the printer; all the others are given theirs. A full hand that tries
  to take is a cheap way to wait for the right moment. A search over the
  two conditions found the pair.
- **Year 58 - Good Neighbors, speed** (2026-12-30): 26 commands, 2 s,
  where the row stood at 99 commands and 2 s (commonnickname, motlin).
  All twenty workers go through the same few commands, and five long
  conditions tell them apart. Looking around is free here: the program
  jumps into three loops of one direction each, and their slots fill
  without a tick. A condition of any length costs one tick. So each
  worker walks a square or two, lifts one cube out of a list of
  directions, and ends itself with a division by zero, as in the row,
  because the level only asks that no living worker holds a cube at the
  end.
- **Year 12 - Unzip, speed** (2026-12-30): 37 commands, 2 s, where the
  row stood at 43 commands and 2 s (senegrom). The ends of the two ways
  are shared. In the row each way has its own `drop`, and the ways that
  need a pause have a chain of empty questions of their own, a tick
  each. Here one `drop` serves two of the three places, and one side
  step serves both kinds of worker that need it. A blind search over
  small changes found it.
- **Year 55 - Data Flowers, speed** (2026-12-30): 222 commands, 5 s,
  where the row stood at 234 commands and 5 s (commonnickname). It is
  the same program, laid out anew and shortened by 12 commands; the run
  stays within the same second.
- **Year 63 - Defrag Disordered, speed** (2026-12-30): 53 commands, 5 s,
  where the row stood at 56 commands and 5 s (n05ucc4u, commonnickname,
  motlin). A blind search over small changes found it, from the row's
  program.
- **Year 41 - Image Decrypter, speed** (2026-12-30): 42 commands, 6 s,
  where the row stood at 44 commands and 6 s (commonnickname, abfipes12,
  motlin). It is the same program, laid out anew and shortened by 2
  commands; the run stays within the same second.
- **Year 59 - Glory Hole, speed** (2026-12-30): 73 commands, 6 s, where
  the row stood at 134 commands and 6 s (commonnickname, motlin). A
  blind search over small changes found it, from the program that stood
  here before.
- **Year 64 - Binary Counter, speed** (2026-12-30): 92 commands, 8 s,
  where the row stood at 98 commands and 8 s (commonnickname, motlin).
  It is the same program, laid out anew and shortened by 6 commands; the
  run stays within the same second.
- **Year 65 - Defrag Ordered, speed** (2026-12-30): 113 commands, 11 s,
  where the row stood at 119 commands and 11 s (motlin, commonnickname).
  A blind search over small changes found it, from the program that
  stood here before.
- **Year 57 - Neighborly Sweeper, speed** (2026-12-30): 195 commands, 12
  s, where the row stood at 223 commands and 12 s (commonnickname,
  motlin). The ten workers share more of their ways. Each number is
  known beforehand, so the program is a list of `pickup`, `write`,
  `drop` and steps for every worker. Where two of these lists go on
  alike, the second now jumps into the first. A blind search over small
  changes found the places.
- **Year 10 - Emergency Escapades, speed** (2026-12-30): 32 commands, 12
  s, where the row stood at 33 commands and 12 s (martinez8859,
  landfillbaby, abfipes12). The workers who have to go round step north
  once and not twice, because they ask what lies to the north-west of
  them and no longer what lies to the south. A blind search over small
  changes found it.
- **Year 68 - Goodbye Humans, speed** (2026-12-30): 136 commands, 16 s,
  where the row stood at 153 commands and 16 s (commonnickname, motlin).
  It is the same program, laid out anew and shortened by 17 commands;
  the run stays within the same second.
- **Year 43 - Multiplication Table, speed** (2026-12-30): 209 commands,
  20 s, where the row stood at 225 commands and 20 s (motlin). Workers
  whose ways go on alike share the commands. A blind search over small
  changes found the places, and a few pauses that nobody needs.
- **Year 50 - Cubical Communication, speed** (2026-12-30): 14 commands,
  26 s, where the row stood at 31 commands and 26 s (n05ucc4u). One word
  and one `listenfor` for all four workers. After its own cube each is
  busy until the two next ones have spoken, with its word, with a give
  that finds no hands, with the next print and a step. So the next word
  it hears is the one of the worker before it, and nobody needs to know
  who speaks.
- **Year 32 - Creative Writhing, speed** (2026-12-30): 33 commands, 30
  s, where the row stood at 128 commands and 30 s (n05ucc4u). One line
  of commands for all four workers. A blind search over small changes
  found it, from the program that stood here before. Which way a worker
  goes on is asked only twice: at the start by a look to the south-west,
  and later by a lift to the south-east. If that lift finds nothing, the
  hands stay empty, and that is the answer.
- **Year 31 - Checkerboard Organization, speed** (2026-12-30): 174
  commands, 31 s, where the row stood at 183 commands and 31 s (motlin).
  It is the same program, laid out anew and shortened by 9 commands; the
  run stays within the same second.
- **Year 24 - Budget Brigade 1, speed** (2026-12-30): 31 commands, 41 s,
  where the row stood at 43 commands and 41 s (n05ucc4u). The first
  worker of the line sets the beat, 163 ticks a cube; a worker in the
  middle needs 156 and the last one 157. They need a pause of six or
  seven ticks, which the row's program has in many places. Here each
  kind of worker has one loop, and the middle ones enter it at the
  pause. The first worker needs no pause of its own: it asks its hands
  until they are full.
- **Year 21 - Big Data, speed** (2027-01-01): 170 commands, 16-18 s,
  where the row stood at 84 commands and 17-18 s (senegrom). The order
  in which everybody goes about. As in the row, the first good sheet of
  a group of four goes down on the square north of the printer, so that
  two can go on drawing to the end, and the floor says how many good
  ones there are. Here the three who draw at first no longer take the
  same way: each of them has a round of its own past the printer, the
  shredder and the squares beside it, with its own places for the bad
  sheets, so that fewer of them wait for each other. A search tried many
  thousand such orders in a model of one group and kept the best.
- **Year 57 - Neighborly Sweeper, size, 50 to 99 percent** (2027-01-01):
  8 commands, ~728 s, a first row in the table of 50 to 99 percent; the
  main table's stands at 9 commands and ~194 s (danrudmin, dmr,
  abfipes12, senegrom). The count lives on the cube in the hand. In the
  row a worker sets its count to 0 and then lifts, writes and sets down
  again for every neighbour. Here it adds 1 to the number in its hand.
  At the first neighbour the hand is still empty and counts as 0, so
  nothing has to be set first, and the cube stays in the hand until all
  eight sides are done. The lost rounds are slow ones: the game stops a
  run after 1,400 s.
- **Year 62 - The Sorting Floor, size, 50 to 99 percent** (2027-01-01):
  10 commands, ~680 s, where the row stood at 10 commands and 751-806 s
  (dmr). Three terms of its two conditions. A worker that wants the cube
  to its east now makes sure that nobody stands to the north-east, where
  the row's program looks to the south-east. It takes an equal number
  from the west too, and it no longer asks about its own hands. The way
  of the workers is the same: up through the grid, comparing with the
  neighbours, and then five squares back at once. Most of the lost
  rounds are lost because two workers reach for the same cube: the one
  that comes too late waits for ever.
- **Year 60 - Understaffed Sorting, speed, 50 to 99 percent**
  (2027-01-01): 206 commands, ~40 s, a first row in the table of 50 to
  99 percent; the main table's stands at 206 commands and 41-42 s
  (senegrom). It is the main table's program with one question less
  careful. When three neighbouring cubes would be in order but one of
  them is still in the hands of a colleague below, the worker walks on
  at once and does not wait until it lies there. Now and then the two
  then wait for each other for good, and the round is lost. That happens
  most often in long rounds, and lost rounds do not count for the time.
- **Year 56 - Local Maximums, speed, 50 to 99 percent** (2027-01-01): 88
  commands, ~11 s, a first row in the table of 50 to 99 percent; the
  main table's stands at 61 commands and 12 s (commonnickname, motlin).
  Bets. The greatest number of each of the seven groups must go into the
  one shredder, and the whole round waits for the first cube there. One
  worker sees three of its group's eight cubes from the start. If the
  best of them is 74 or more, it runs with it at once and does not look
  at the rest. If not, a second worker does the same with its own three
  from 62 up, and else they go the sure way. The sure way is quicker as
  well. The first cube in the shredder need not be the greatest of its
  group: the worker may write a colleague's greatest number on it, which
  it reads from afar in the colleague's hands.
- **Year 38 - Seek and Destroy 3, speed, 50 to 99 percent**
  (2027-01-01): 106 commands, ~5 s, where the row stood at 122 commands
  and 6-7 s (abfipes12, commonnickname). Less certainty. The row's
  program looks through most of the 64 cubes, and in front of the
  shredder the workers compare once more what they carry, 90 ticks that
  settle few rounds. Here nobody compares at the shredder, and a worker
  that has seen a small number walks no further north. The thresholds,
  10, 20 and 31, come from a search.
- **Year 54 - Terrain Leveler, speed, 50 to 99 percent** (2027-01-01):
  69 commands, ~21 s, where the row stood at 37 commands and 22-27 s
  (commonnickname). It looks before it bets. The average is a whole
  number, and it depends on how the room was dealt: in half of the
  rounds the numbers run from 0 to 6 and the average is 2 or 3, in a
  third they run to 20 and it is 8 to 11. The row writes 3 everywhere
  and then 2. Here everybody looks at two to five cubes before it writes
  for the first time: one number above 6 means that 10 is the better
  bet, and else it is 3 and afterwards 2. And the last step, from 3 to
  2, is only taken if the last number seen was 4 or less, because rounds
  that are lost do not count for the time.
- **Year 21 - Big Data, speed, 50 to 99 percent** (2027-01-01):
  157 commands, 13-14 s, where the row stood at 91 commands and 12-15 s
  (abfipes12, commonnickname, yifeixuer). Played side by side in the
  real game it took 13.75 s on average (13, 14, 13 and 13 s), the row's
  program 14.83 (14 and 15 s). It gives up. Every group of four workers
  needs four sheets of 50 or more, and the slowest of the three groups
  decides how long a round takes. Rounds that are lost do not count for
  the speed, so this program is made for the better half of the deals.
  Each worker draws five sheets at most, and a clock ends what takes too
  long. The clock: the first worker of a group that has its good sheet
  steps aside and tries to take another one, five or six times over.
  With full hands that does nothing but pass the time, two seconds a
  try. After about 17 seconds, or 20 if only its second sheet was good,
  it drops the sheet, and the round cannot be won any more. Where the
  bad sheets go is new as well. A worker takes its first one out of the
  way or to the shredder while the others queue. The third goes down
  right at the printer: by then the worker is mostly alone there, and
  nothing is quicker.
- **Nineteen speed rows with fewer commands** (2027-01-01): Year 12 36
  (from 37), Year 21 136 (from 170), Year 22 135 (from 138), Year 23 104
  (from 110), Year 25 164 (from 180), Year 26 140 (from 143), Year 30
  116 (from 118), Year 36 207 (from 209), Year 37 239 (from 242),
  Year 38 174 (from 180), Year 42 185 (from 191), Year 43 208 (from
  209), Year 52 218 (from 219), Year 57 192 (from 195), Year 60 203
  (from 206), Year 61 220 (from 222), Year 21 under 99 percent 143 (from
  157), Year 38 under 99 percent 83 (from 106), Year 60 under 99 percent
  203 (from 206). The workers do the same at every tick as before, and
  the game showed the same seconds. Labels, jumps and `else` take no
  time in the game. So an `else` behind a jump can go, an ending that
  stands in two places needs to stand only once, and a block that only
  one jump leads to can stand where the jump stood.
- **Year 62 - The Sorting Floor, speed** (2027-01-01): 169 commands, ~8
  s, where the row stood at 214 commands and ~9 s (senegrom). All five
  workers sort. In the record four of them put the four cubes of a stop
  in order, and the fifth helps only now and then. Here the five stand
  on four neighbouring squares and one beside them, and they put five
  cubes in order at most stops. So all nine are in order after fewer
  stops. The five do not decide at the same moment. One after the other
  lifts, and each knows from a neighbour's hands when it is its turn. It
  looks at what the ones before have left and takes its own cube. That
  costs a few ticks for every link of the chain, but nobody has to work
  out what the others will do, and one short rule per worker serves at
  every stop. Then neighbours compare their hands, and two who hold
  their cubes the wrong way round change places. Five workers share two
  texts: one for the two in the upper row, one for the three in the
  lower. Who is who each of them asks anew on every arrival.
- **Year 54 - Terrain Leveler, speed** (2027-01-01): 201 commands, ~27
  s, where the row stood at 190 commands and ~28 s (senegrom). The plan
  is the row's. A worker waits one tick for every unit of the numbers it
  has seen and then lifts a cube, and the next one goes on with its own
  numbers. So a chain through six workers, twice from right to left,
  ends at a fixed tick plus the sum. Every hand-over is quicker. Waiting
  for a number means falling through a row of questions, one tick each.
  Here two of a worker's numbers have a row of questions each, and then
  a single question tells whether anything is left to do. So a turn
  takes 12 ticks beside the numbers themselves where it took 21, and 7
  instead of 14 in the second round. The seventh worker, the clock that
  finds the average, gives the word itself as soon as it knows the
  result; in the row the last one of the chain did it. The last one now
  lifts its cube before its last turn and not behind it, so the clock
  does not have to wait for it any more.
- **Year 60 - Understaffed Sorting, speed, 50 to 99 percent**
  (2027-01-01): 204 commands, 38-39 s, where the row stood at 203
  commands and 39-40 s (senegrom). A clock. Lost rounds do not count for
  the time that the panel shows, so a program for this table may give up
  slow rounds on purpose. The mean of the rounds that are left is the
  mean of the quick ones. The clock costs nobody anything. All six walk
  along the row of cubes from west to east and put neighbours in the
  right order. The second one to reach the end has nothing left to do
  there, and from then on it is the clock. It has counted how often it
  had to put cubes right on its way, and the fewer times it was, the
  longer it waits now. So it strikes at nearly the same moment in every
  round, after about 42 s: it lifts a cube and keeps it, and the round
  cannot be won any more. Apart from that it is the main table's
  program, somewhat bolder in its opening.
- **Year 62 - The Sorting Floor, speed** (2027-01-01): 191 commands, 7-8
  s, where the row stood at 169 commands and ~8 s (senegrom). The plan
  is the row's. All five workers sort at every stop, one after the
  other, each by what the ones before have left. Two things are quicker.
  If the smallest cube begins two squares away from its place, the first
  two cubes of all used to be the wrong way round after the third stop,
  and that cost a whole stop more. Now the two workers next to them put
  them right at once, while the others wait. And the worker at the lower
  right leaves the second stop early. It can see both of the cubes that
  decide whether its neighbours will still change places, so it need not
  wait for them.
- **Year 60 - Understaffed Sorting, speed, 50 to 99 percent**
  (2027-01-01): 201 commands, ~38 s, where the row stood at 204 commands
  and 38-39 s (senegrom). The sorting itself. A worker walks along the
  row of cubes and puts three neighbours in the right order wherever
  they are not. So far it set all three down again. Now it looks at the
  next ones, and if they are out of order too it keeps the greatest in
  its hand and goes straight on. That saves a setting down and a lifting
  each time. The clock is the row's: a worker who has nothing left to do
  counts, and after about 42 s it lifts a cube and keeps it, so that
  slow rounds are lost. Lost rounds do not count for the time that the
  panel shows.
- **Year 60 - Understaffed Sorting, speed** (2027-01-01): 203 commands,
  37-41 s, where the row stood at 203 commands and 41-42 s (senegrom). A
  worker walks along the row of cubes and puts three neighbours in the
  right order wherever they are not. So far it set all three down again.
  Now it looks at the next ones, and if they are out of order too it
  keeps the greatest in its hand and goes straight on. That saves a
  setting down and a lifting each time. Two things keep it safe. Before
  a worker goes on like this it asks whether a colleague is at work on
  the next cubes, and waits with the cube in its hand until he is done.
  And if somebody else has taken the cube it wanted, it puts its own
  back where it came from.
- **Year 42 - Important Email Organization, speed** (2027-01-01): 194
  commands, ~64 s, where the row stood at 185 commands and ~65 s
  (senegrom). The start. Two of the five workers stand nearer to the
  cubes and begin their first lift a few ticks before the others. So
  everybody learns with a single question, whether the neighbour already
  carries a cube, who it is and in which column it stands, and nobody
  loses time over it. One of them goes straight for the top cube of a
  column in the east, and the others lift what lies beside them with one
  and the same command. The columns empty more evenly as well. In the
  row the east side was always the last, and the ways there are the
  longest.
- **Year 42 - Important Email Organization, speed, 50 to 99 percent**
  (2027-01-01): 198 commands, ~63 s, a first row in the table of 50 to
  99 percent; the main table's stands at 194 commands and ~64 s
  (senegrom). It gives slow rounds up, because lost rounds do not count
  for the time that the panel shows. Nobody can know early how long a
  round will take, and nobody has time to count. But in a slow round
  somebody walks in vain: it finds everything around it empty, or the
  cube it was heading for has just been taken. Then it sets itself a
  mark. If it finds everything empty a second time, it lifts a label,
  which this level forbids, and the round is lost at once. Apart from
  that it is the new program of the main table, somewhat bolder.
- **Year 60 - Understaffed Sorting, speed, 50 to 99 percent**
  (2027-01-01): 200 commands, ~38 s, where the row stood at 201 commands
  and ~38 s (senegrom). A few small steps. One choice of four squares in
  the opening has gone, and the last waits are set anew.
- **Year 62 - The Sorting Floor, speed, 50 to 99 percent** (2027-01-01):
  198 commands, ~7 s, a first row in the table of 50 to 99 percent; the
  main table's stands at 191 commands and 7-8 s (senegrom). The order in
  which the five workers pick their cubes at every stop. So far they
  went one after the other, five in a row. Now two shorter rows run side
  by side. The worker on the right takes the greatest cube at once,
  without waiting for anybody, and two more follow from that end, while
  the other two begin at the small end. It gives slow rounds up as well.
  Most rounds are sorted after four stops. One that is not would need a
  fifth, so then a worker walks into a hole. Lost rounds do not count
  for the time that the panel shows.

## Entries with their readings through every model update

These four entries were shortened in the queue on 2026-12-22.  This is how
they read until then.

### Year 40 - Printing Etiquette 2 - yifeixuer's speed program at size 93

- **Paste-ready program:** now the row itself, [Solutions99+/Year 40 - Printing Etiquette 2 (speed).txt](<Solutions99+/Year 40 - Printing Etiquette 2 (speed).txt>)
- Goal: match the speed record of 36 at size **93**, against the
  incumbent's 126 (176 until 2026-11-22).
- Source: yifeixuer's Steam post "Year 40 36s" of 2018-10-06
  ([thread](https://steamcommunity.com/app/792100/discussions/0/1728711392737304334/)),
  from game version 2145.  The same day commonnickname withdrew the
  176-command edit (upstream pull request #92) in its favour: "Solution
  by yifeixuer looks much better and he got it first."  It never reached
  either repository.
- Emulator evidence: until 2026-10-18 the model lost it every run.  With
  the second review's fixes (2026-10-23) it wins 1000/1000 plain at 2,478
  frames, 39 s by the game's rule, but only 262/1000 shuffled, while the
  incumbent wins 1000/1000 on both screens at 2,322 frames (37 s; live
  36).  So the model reads it about 2 s slower and far more fragile, and
  under the speed rule a candidate of our own would be dropped.  With the
  printer's serve timed as the game's (2026-10-26) it runs 2,457 frames,
  still 39 s, and wins 263/1000 shuffled, while the incumbent runs 2,302
  frames, 36 s, its live speed, and wins every run on both screens: 3 s
  slower by the game's rule.  With walkers trading places with a worker
  idle at its pin's stop (2026-10-28) it runs 2,456 frames, still 39 s,
  and still wins 263/1000 shuffled.  With steps at a remembered thing
  giving way once they have set out, as the game's do (2026-11-02), it
  runs 2,292 frames, 36 s by the game's rule, against the incumbent's
  2,302 frames, also 36 s, and still wins 263/1000 shuffled; on the
  game's own code its last cube lands at about frame 2,311 (36.98 s).
  With the bodies following the game's paths (2026-11-03) it still runs
  2,292 frames and wins 263/1000 shuffled, while the incumbent now runs
  2,291 frames, its walkers refused in the middle of a route walking on
  toward their squares' centres as the game's do: a frame faster than
  this program, both 36 s by the game's rule.  With the walks timed as
  the game's (2026-11-06) it runs 2,298 frames and wins 223/1000
  shuffled, its errands now setting out a tick after they come up, while
  the incumbent runs 2,295 frames, as its run on the game's own code
  does, which the model now follows to the end: 3 frames faster than
  this program, both 36 s by the game's rule.  With the first stride and
  the bodies' reads as the game's (2026-11-09) it runs 2,311 frames, the
  frame its last cube lands at on the game's own code, and still wins
  223/1000 shuffled, while the incumbent still runs 2,295 frames: 16
  frames faster than this program, both 36 s by the game's rule.  Since
  2026-11-22 the table's row is a 126-command program (commonnickname
  and senegrom's, timed at 36.672 s in the game by the table it comes
  from): the model runs it in 2,292 frames, that very time, and wins
  every run on both screens, 19 frames faster than this program, both
  36 s by the game's rule.  It stays queued at the maintainer's request
  as the live test of the 36 s its author reported.
- Suggested live test: run the incumbent once as the control, then this
  program a few times; capture the completion panel, the displayed speed
  and the editor size.  A completion at 36 s or faster takes the speed
  row at size 93.
- Result: _not yet tested in the game_.

### Year 15 - Shred Lines - community size 6 📋

- **Paste-ready program:** [SolutionsToTry/Year 15 - Shred Lines - community size 6.txt](<SolutionsToTry/Year 15 - Shred Lines - community size 6.txt>)
- Goal: locally confirm abfipes12's public size-6 program, imported to
  Solutions50+ below our size-8 main row (found in the 2026-08-17 source
  audit; it was never in our tables).
- Public evidence: abfipes12 reports 16/25 real-game wins (64%) at about
  950 seconds.  Those wins were the anchor for the Year 15 machine
  rules, settled in the game on 2026-09-06: a step aimed at a shredder
  is a fence (the worker stays put), and an empty-handed give at a
  shredder hands the worker over.  Our own Year 15 four and five, which
  relied on the old model, failed live that day and are archived in
  REJECTED_APPROACHES.md; this six is now the level's smallest published
  program.
- Measured here under the machine rules: **82.5%** at the live cap
  (95.5% before them), about 54,600 frames; re-measured 2026-10-18 at
  163/200 plain and 175/200 shuffled, and again after the same day's
  review corrections at 162/200 plain and 165/200 shuffled, about 58,600
  frames.  With the second review's fixes (2026-10-23) it wins **134/200
  plain and 146/200 shuffled**, about 61,500 frames, near the public 64%;
  a completion is kept on about 61% of attempts.  Three of the review's
  corrections each cost it some runs: the directional `if` reading its
  squares later, the look a give aimed by direction pays first, and
  lists finding workers where their bodies are.  With the game's hand-off
  (2026-10-26) it wins **152/200 plain** (756/1000), about 62,300 frames,
  a completion kept on about 75% of attempts, but only **91/200
  shuffled** (180/400; kept on about 9%): when its `giveto s` finds a
  worker below, the two meet on a tick that depends on the order they
  take their turns, which the shuffled screen redraws every frame and
  the game never does.  With givers heading for the square beside the
  receiver nearest them (2026-10-31) it wins **142/200 plain** (730/1000),
  about 61,800 frames, a completion kept on about 69% of attempts (72%
  over 1000 runs), and **93/200 shuffled** (185/400; kept on about 10%).
  With its step drawing its square as the game does (2026-11-02) it wins
  **146/200 plain** (698/1000), about 61,600 frames, a completion kept on
  about 72% of attempts (67% over 1000 runs), and **77/200 shuffled**
  (165/400; kept on about 2%).  The rise over 200 runs is the seeds: over
  8,000 runs it wins 68.5%, against 74.3% before, more of its workers fed
  to the shredders on the way.  On the game's own code, on the real
  level, the model now follows all four of the game's runs of this
  program tick for tick.  With the bodies following the game's paths
  (2026-11-03) it wins **147/200 plain** (691/1000), about 61,900
  frames, a completion kept on about 72% of attempts (65% over 1000
  runs), and **76/200 shuffled** (162/400; kept on about 2%), within
  noise of the figures before: over 8,000 plain runs it wins 68.8%,
  against 68.5%.  On the game's own code the model still follows the
  game's four runs of this program tick for tick.  With the walks timed
  as the game's (2026-11-06) it wins **146/200 plain** (691/1000), about
  61,900 frames, a completion kept on about 72% of attempts (65% over
  1000 runs), and **75/200 shuffled** (160/400; kept on about 2%),
  within noise: over 8,000 plain runs it wins 68.8%, as before.  On the
  game's own code the model now matches every worker's hands in those
  four runs too, where a feed used to let its cube go a tick or two
  late.
- Mechanism: a random seven-direction walk with a guarded pickup/give; the
  give lands on the south shredder row.  No `myitem` anywhere, so the
  refuted Year 15 gated-form class does not apply.
- Expected editor size: **6**; paste-only (multi-direction random step).
- The Solutions50+ row already rests on the public evidence, so a local
  confirmation is optional — after the size candidates above.  A
  mutation search for a five under the machine rules found nothing.
- Result: _not tested locally; the row stands on public evidence_.

### Year 30 - Fill the Floor - probabilistic size 4 📋

- **Paste-ready program:** [SolutionsToTry/Year 30 - Fill the Floor - probabilistic size 4.txt](<SolutionsToTry/Year 30 - Fill the Floor - probabilistic size 4.txt>)
- Goal: live-confirm the size-4 Solutions50+ row (already published at
  ~1211) below the size-5 main entry.
- The eight-sided four that superseded it on 2026-09-14 was withdrawn on
  2026-10-18 (see REJECTED_APPROACHES.md: never paste it), so this is the
  Year 30 four to run.
- Machine-reach note: this program takes from printers diagonally
  (`takefrom nw,sw,ne`), and its 15/25 public wins show that a diagonal
  printer take is safe.  Year 21's givers died for another reason: their
  diagonal shredder give walked them onto the shredder's front, where
  their next `takefrom s` named the shredder.
- Public evidence: abfipes12 and martinez8859 report 15/25 wins (60%).
- Current emulator evidence: 114/200 plain and 120/200 shuffled
  (2026-12-12, with a worker whose direction step is due counted as
  under way by the others' routes, as in the game; 231/400 and 228/400
  over 400 runs; 111/200 and 120/200 on 2026-12-03, with a sheet thrown
  to or from a worker resting where its walk stopped short flying 8
  ticks for 18, as in the game, 226/400 and 232/400 over 400 runs;
  111/200 and 120/200 on 2026-11-13, with walkers that trade places
  striding and landing as the game's do, 223/400 and 232/400 over 400
  runs; 117/200 and 106/200 on 2026-11-09, with the first stride and the
  bodies' reads as the game's, 228/400 and 219/400 over 400 runs;
  120/200 and 106/200 on 2026-11-06, with the walks timed as the game's,
  228/400 and 214/400 over 400 runs; 125/200 and 106/200 on 2026-11-03,
  with the bodies following the game's paths, 249/400 and 208/400 over
  400 runs; 115/200 and 123/200 on 2026-11-02, with its step drawing its
  square as the game does and giving way while it waits, 240/400 and
  215/400 over 400 runs; 119/200 and 125/200 on 2026-11-01, with a take
  by direction at a printer looking before it walks to the front,
  238/400 and 243/400 over 400 runs; 131/200 and 130/200 on 2026-10-31,
  with takers heading for the square beside the partner nearest them and
  waiting for it, 250/400 and 243/400 over 400 runs; 154/200 and 151/200
  on 2026-10-28, with walkers trading places with a worker its take has
  pinned, 301/400 on both screens over 400 runs; 152/200 and 152/200 on
  2026-10-26, with the game's hand-off: its take also takes sheets from
  other workers' hands, 301/400 and 309/400 over 400 runs; 146/200 and
  133/200 on 2026-10-23, 147/200 and 149/200 on 2026-10-18, 618/1000 and
  616/1000 on 2026-09-14), a completion kept on about 36% of attempts
  (38% over 400 runs).  Over 2,000 runs the program wins 1,186 plain,
  against 1,180 before (1,179 before 2026-12-03, 1,178 before
  2026-11-13, 1,176 before 2026-11-09, 1,216 before 2026-11-06 and 1,262
  before 2026-11-02), a completion kept on about 42% of attempts, and
  58.5% of 8,000 runs, against 58.6%, within noise: the routes that now
  pass a worker whose step is due deal some of its long runs afresh, 62
  of the 8,000 lost and 60 gained, and it loses them in the kinds it
  lost before.  That 58.6% stood against 58.4% on 2026-12-03, when the
  shorter flights dealt some of its long runs afresh, 28 of the 8,000
  lost and 41 gained; the 58.4% against 58.3% on 2026-11-13, when the
  trades dealt its long runs afresh, 555 of the 8,000 lost and 565
  gained, and the 58.3% against 58.4% on 2026-11-09, within noise each
  time; that 58.4% fell from 60.1% on 2026-11-06: more of its runs end
  in a standstill the game's own code shows on the real level too, a
  worker walking up to its partner bound for a square held by a worker
  waiting in its own take on that partner, and more of them crash
  (below).  The 60.1% fell from 64.3% on 2026-11-02, more of its runs
  ending with a worker on its step, holding a cube, waiting for a square
  that a worker waiting in its own take on it holds, a standstill the
  game's own code shows on the real level too.  Shuffled it wins 2,108
  of 4,000 runs, against 2,127, 39 lost and 20 gained, which a second
  4,000 did not repeat (2,135 against 2,128): 4,243 of 8,000 against
  4,255, within noise (2,127 against 2,125 on 2026-12-03, 2,125 before
  2026-11-13 too, 2,110 before 2026-11-09, 2,065 before 2026-11-06 and
  2,194 before 2026-11-03).  Winning runs average about 1,171 s (1,156 s
  over 400), so they often finish only just before the game deadline.
- **Crash warning (2026-10-31, re-measured 2026-12-12), not tested by
  the maintainer:** a walker on a rising diagonal onto a cube passes
  through a third square for about ten ticks, so one square can hold two
  bodies, and this program's `takefrom nw,sw,ne` can then reach six
  things with no printer among the first five.  On the game's own code,
  on the real level, that overruns the list at the take's first tick,
  which would end the game.  This has not been run in the real game, and
  what a crash would do to the save is unknown.  How often it happens is
  a model figure: with a worker whose direction step is due counted as
  under way by the others' routes (2026-12-12) it crashes 138 of 8,000
  plain runs, about 1 in 58, as before, 137 of them the runs that
  crashed before, and 58 of 4,000 shuffled, as before, 56 of them the
  same runs, so about one attempt in four or five over the visible run
  and its 25 rounds.  The rates above count those runs as lost, but the
  kept figures do not allow for a crash ending the attempt.  (On
  2026-10-31 a model whose bodies followed the game's swing forecast
  about 1 run in 65, while the model then behind the rates, whose bodies
  did not, read about 1 in 1,000; 7 of 8,000 plain runs on 2026-11-02,
  115, about 1 in 70, on 2026-11-03, once the bodies followed the game's
  paths, 150, with 52 of 4,000 shuffled, on 2026-11-06, with the walks
  timed as the game's, 150, about 1 in 53, with 56 of 4,000 shuffled, on
  2026-11-09, with the first stride and the bodies' reads as the game's,
  139, about 1 in 58, with 56 of 4,000 shuffled, on 2026-11-13, with
  walkers that trade places striding and landing as the game's do, and
  139, with 58 of 4,000 shuffled, on 2026-12-03, with a sheet's flight
  to or from a resting worker timed as the game's.)  The confirmation
  only re-checks a row that is already published, so copy the save aside
  first, or skip it.  CLAUDE.md's rule against a list that can crash was
  written for one that crashes in every run; this entry stays queued
  with this warning by the maintainer's choice.
- Expected editor size: **4**; paste-only because of the multi-direction
  `takefrom`.
- Suggested live test: 10 uninterrupted runs, allowing every run to reach the
  game's own deadline.
- Result: _not yet tested locally in the game_.

### Year 30 - Fill the Floor - alternate size 5

- **Paste-ready program:** [SolutionsToTry/Year 30 - Fill the Floor - alternate size 5.txt](<SolutionsToTry/Year 30 - Fill the Floor - alternate size 5.txt>)
- Goal: tie the size-5 record with a faster typical run.
- Exact edit: in the size-5 record, change the step set
  `nw,w,sw,s,ne,e,se` to `nw,sw,n,e,se`.
- Emulator A/B evidence (frame-derived, so it cannot settle displayed
  speed; the live A/B below decides), 300 worlds at the live clock: plain,
  candidate 299/300 averaging 615 seconds against the incumbent's 299/300
  at 649; shuffled, candidate 299/300 at 619 against 300/300 at 627.  The
  win rates match on both screens, but the edge shrinks from about 33
  seconds to about 8 under the shuffled screen, and the incumbent's actual
  game score is about 588, so the improvement may not carry over.
  Re-measured 2026-10-18 over 200 worlds: plain, candidate 197/200 at 616
  seconds against the incumbent's 200/200 at 647; shuffled, 199/200 at
  641 against 199/200 at 647, an edge of about 6 seconds.  Re-measured
  2026-10-23 over 200 worlds: plain, candidate 199/200 at 607 seconds
  against the incumbent's 200/200 at 617; shuffled, 199/200 at 609
  against 198/200 at 629.  Re-measured 2026-10-26, with the printer's
  serve timed as the game's: plain, candidate 200/200 at 617 seconds
  against the incumbent's 200/200 at 625; shuffled, 200/200 at 621
  against 198/200 at 599, so under the shuffled screen the incumbent
  now runs faster.  Re-measured 2026-11-02, with list steps picking their
  squares at random as the game does: plain, candidate
  200/200 at 615 seconds against the incumbent's 200/200 at 603;
  shuffled, 200/200 at 638 against 197/200 at 634, so over 200 worlds the
  candidate now reads slower on both screens.  Over 1,000 worlds it reads
  faster on both: plain 614 against 631 seconds, shuffled 618 against
  632 (998/1000 on both screens, against 997 and 992).  The 200-world
  difference is within noise: its standard error is about 17 seconds.
  Re-measured 2026-11-03, with the bodies following the game's paths:
  over 200 worlds, plain, candidate 200/200 at 624 seconds against the
  incumbent's 198/200 at 615; shuffled, 198/200 at 623 against 199/200
  at 614.  Over 1,000 worlds, plain, 998/1000 at 620 seconds against
  995/1000 at 624; shuffled, 995/1000 at 623 against 991/1000 at 623.
  Every difference is within noise (a standard error of about 17 seconds
  over 200 worlds and 8 over 1,000).  Re-measured 2026-11-06, with the
  walks timed as the game's: over 200 worlds, plain, candidate 200/200
  at 622 seconds against the incumbent's 200/200 at 637; shuffled,
  198/200 at 628 against 199/200 at 644.  Over 1,000 worlds, plain,
  999/1000 at 613 seconds against 993/1000 at 627; shuffled, 994/1000 at
  619 against 994/1000 at 632.  It now reads faster on both screens over
  200 and over 1,000 worlds, by 13 to 16 seconds, each time within two
  standard errors (about 18 seconds over 200 worlds and 8 over 1,000).
  Re-measured 2026-11-09, with the first stride and the bodies' reads as
  the game's: over 200 worlds, plain, candidate 199/200 at 608 seconds
  against the incumbent's 199/200 at 619; shuffled, 199/200 at 620
  against 199/200 at 627.  Over 1,000 worlds, plain, 997/1000 at 615
  seconds against 993/1000 at 616; shuffled, 999/1000 at 616 against
  998/1000 at 620.  It still reads faster on both screens over 200 and
  over 1,000 worlds, now by 1 to 12 seconds, each time within one
  standard error: the size-5 row now runs about 11 seconds faster over
  1,000 plain worlds, the candidate about where it was.  Re-measured
  2026-11-13, with walkers that trade places striding and landing as the
  game's do: over 200 worlds, plain, candidate 200/200 at 609 seconds
  against the incumbent's 199/200 at 623; shuffled, 199/200 at 628
  against 199/200 at 630.  Over 1,000 worlds, plain, 998/1000 at 615
  seconds against 993/1000 at 618; shuffled, 999/1000 at 616 against
  996/1000 at 622.  It still reads faster on both screens over 200 and
  over 1,000 worlds, now by 2 to 15 seconds, each time within one
  standard error.  Re-measured 2026-12-03, with a sheet's flight to or
  from a resting worker timed as the game's: the candidate's own runs do
  not move, and the size-5 row's averages move by a second or less.
  Over 200 worlds, plain, candidate 200/200 at 609 seconds against the
  incumbent's 199/200 at 623; shuffled, 199/200 at 628 against 199/200
  at 628, half a second apart.  Over 1,000 worlds, plain, 998/1000 at
  615 seconds against 993/1000 at 618; shuffled, 999/1000 at 616 against
  996/1000 at 622.  It still reads faster on both screens over 200 and
  over 1,000 worlds, now by 1 to 15 seconds, each time within one
  standard error.  Re-measured 2026-12-12, with a worker whose direction
  step is due counted as under way by the others' routes, as in the
  game: over 200 worlds, plain, candidate 200/200 at 615 seconds against
  the incumbent's 197/200 at 618; shuffled, 200/200 at 618 against
  198/200 at 633.  Over 1,000 worlds, plain, 998/1000 at 617 seconds
  against 992/1000 at 616; shuffled, 1000/1000 at 618 against 996/1000
  at 623.  Over 1,000 plain worlds it now reads 0.6 seconds slower than
  the size-5 row, where it read 3 seconds faster, and on the other three
  screens faster by 3 to 14 seconds, every difference within one
  standard error (about 17 seconds over 200 worlds and 8 over 1,000).
  It stays queued for now by the maintainer's choice (2026-11-02).
- Suggested live test: five alternating fresh runs of the incumbent and this
  candidate; compare medians and timeout count.
- Result: _not yet tested in the game_.

## Shorter programs that replaced earlier trims

Until 2026-12-22 the queue carried speed tie-breaks cut by hand or by a
scan for commands that can be left out, each with fallbacks.  The search
of 2026-12-22 found shorter programs for the same shown second, and these
left the queue with their files.  None had been tried in the game.

| Left | Replaced by |
|:-----|:------------|
| Year 58 - Good Neighbors at 97, 98 | 77 |
| Year 59 - Glory Hole at 124, 126, 130 | 78 |
| Year 29 - Biometric Access at 199 | 153 |
| Year 30 - Fill the Floor at 213, 214, 215, 216 | 212 |
| Year 36 - Seek and Destroy 2 at 176, 179, 182 | 173 |
| Year 37 - Dangerous Spreadsheeting at 233 | 224 |
| Year 38 - Seek and Destroy 3 at 123, 125, 134, 135 | 125 |
| Year 42 - Important Email Organization at 115, 130, 139 | 103 |
| Year 52 - The Mode Code at 200 | 185 |
| Year 55 - Data Flowers at 228 | 222 |
| Year 59 - Glory Hole at 78 | 77 |
| Year 60 - Understaffed Sorting at 139 | 132 |
| Year 61 - Lazy Pathways at 229, 230 | 225 |
| Year 62 - The Sorting Floor at 212 | 193 |
| Year 66 - Decimal Counter at 231 | 222 |
| Year 68 - Goodbye Humans at 150, 151, 152 | 136 |

## How the short programs were made

Labels, jumps, `else` and `endif` take no time in the game, but a `jump`
and an `else` count as commands.  So a program can be laid out again with
fewer of them and still run tick for tick as before.  Beyond that, workers
who do the same things in the same order can share the commands for them,
two steps or a step and a pickup can become one command, and a command or
a test that nobody needs can go, as long as the run stays inside the
second the record shows.  The entries dated 2026-12-22 were made from the
records' own programs in that way, by a search that tries one such change
after another in the model and keeps those that still win in time.  The
choreography is the record's, so its authors keep the credit for it.  The
programs are pasted, not typed: they jump a good deal.
