# Contributing

Thanks for helping collect the best 7 Billion Humans solutions! Anyone is welcome to submit an improvement, either as
a [pull request](https://help.github.com/articles/about-pull-requests/) or on
the [Steam thread](https://steamcommunity.com/app/792100/discussions/0/1739968490573286109/).

## Submitting a solution

1. Copy the solution out of the game and save it as a `.txt` file in the folder that matches how reliable it is
   (see the [folder table](README.md#solutions-folders) in the README, which also says when a less reliable
   solution is listed).
2. Name the file `Year NUM - NAME (TYPE).txt`, where `NUM` is the two digit year, `NAME` is the puzzle's name and
   `TYPE` is `speed`, `size` or `both`.
3. Add or update the row in the matching README table, keeping the rows in year order.
4. Run the checks:

```bash
python check_names.py && python check_readme.py
```

Both run automatically, with the linters, on every pull request and every push to master.

## How size and speed are measured

**Size** is the number of commands the game counts, which is what its editor shows. Labels (`a:`), block ends
(`endif`, `endfor`) and comments are free; every other line costs one command, including `else` and `end`,
and a condition split over several lines still only costs one. `check_readme.py` counts this for you and fails if the
README disagrees with the file.

**Speed** is the time in seconds the game reports when the solution finishes. Solutions that rely on randomness do not
have a fixed speed: write the range of speeds seen over several runs (`10-11`, `516-701`), or a typical value with a
`~` prefix (`~155`) when only one run was timed.

## How solutions are ranked

The size and speed the game reports are the only numbers used. Two solutions with the same reported speed are
considered equally fast, even though one may finish a fraction of a second sooner: the game does not show that
difference, and there is no way to record it that a contributor could check. When two solutions tie on the value being
optimised, the one that is better in the other column wins, and if they tie in both then the existing entry stays.

Where the runs vary, two solutions can show the same range. Then the average over many rounds decides, but a longer
solution takes the row only if the game would show its lead within about a dozen kept runs of each.

## Solutions that have to be pasted in

Some solutions give a command several directions where the game's editor allows only one, so they can only be entered
by pasting the text in. Those rows are marked with 📋 in the README so you can tell before you try to reproduce them.
A command that a level does not offer at all cannot be pasted there either: the game refuses the whole program.
[COMMANDS.md](COMMANDS.md) lists what each level's editor offers and refuses, and
`check_readme.py` checks every program and marker against it.

If you submit a solution that has to be pasted in, please say so in your pull request and add the marker. If you spot
a marker that looks wrong, open a pull request or post on the [Steam thread](https://steamcommunity.com/app/792100/discussions/0/1739968490573286109/) and say which command you could
or could not build, and at which level.

## Credit

The **Contributor** column records who provided the solution to this repository, which is not always the person who
first discovered it. Many of these solutions were found independently by several people, and some were posted
elsewhere first.

If you know of an earlier public posting of a solution, give a dated link to it (a Steam thread, a Twitch VOD, a
forum post) in a pull request or on the Steam thread, and the credit will be updated.

Each row names whoever produced the current record; rows carried over from the original repository keep the names
they were published with.  When an existing solution is improved (for example fewer commands at the same reported
speed), the improver's name joins those of the earlier authors.  A solution that goes a way of its own names its own
author only.

If you would rather be credited under a different name or link, say so in your pull request or on the Steam thread.
