# Details

The long-form documentation, moved out of the README so the front page stays short. [Back to README](../README.md)

## The hard part

My first bot won Hourglass 94% of the time and Cold Storage 85%, so both looked easy. It was
cheating: when it tried moves on a copy of the game it copied the RNG too, so it knew which pieces
would fall next. Look-ahead copies now get refills from a different seed
(`Game.CloneWithUnknownFuture`), with a test that the copy can't see the real spawn stream. That
cost the bot about 20 points on both levels
([decision 0003](decisions/0003-bots-and-the-foresight-bug.md)).

The simulator runs games in parallel and still gives the same result as a single thread: each
game's seed is its index and per-thread integer counts are merged by addition (`Simulator.cs`,
with a test).

## Layout

```
packages/com.rizgarozan.match3lab.core/   rules core, pure C#, no UnityEngine (the single source of truth)
  Runtime/Simulation/                     bots, simulator, move-budget tuner, layout evolver
src/Match3Lab.Core/                       .NET project that compiles the same files for tests and tools
tests/Match3Lab.Core.Tests/               xUnit: rules, determinism, simulator, tuner, evolver
tools/Match3Lab.Cli/                      m3lab: validate, show, sim, curve, check, tune
levels/                                   seven hand-written levels (07 came from a contributor)
docs/decisions/                           ADRs
unity/                                    Unity 6 project: playable board, editor windows, play-mode tests
```

Same level plus same seed gives the same game. Randomness is an in-repo PCG32 checked against its
reference outputs. CI checks this on .NET; nothing compares Mono and IL2CPP yet
([decision 0001](decisions/0001-pure-core-and-determinism.md)). `Game.Play(move)` returns the
events of a move grouped by phase, and the Unity board only replays them. The rules (rockets, bombs,
rainbows and their combos, grass, ice, boxes, holes) and the reasons behind them are in
[decision 0002](decisions/0002-resolution-rules.md).

In Unity, `Match3 Lab → Create Demo Scene` builds the playable scene and `Match3 Lab → Level Editor`
lets you paint a level, simulate it in place and auto-tune its moves. `Match3 Lab → Difficulty Curve`
charts the whole `levels/` folder against its bands
([decision 0004](decisions/0004-unity-presentation.md)).

## The level format

```
name 05 Hourglass
size 7 9
moves 18
band 50 70
colors 5
goal color 2 24
goal grass 6
grid
. . . . . . .
. . . . . . .
# . . . . . #
# # .g .g .g # #
# # # . # # #
# # .g .g .g # #
# . . . . . #
. . . . . . .
. . . . . . .
```

`.` random piece, `-` starts empty and is filled by the first gravity pass, `0-5` fixed colour,
`#` hole, `b`/`B` box with 1/2 hit points, `g`/`G` grass under, `i`/`I` ice over. `band 50 70` is
the greedy win rate (percent) the level should have. `m3lab check` and CI fail any level that plays
outside its band. The format round-trips through the parser and writer, and the validator tells
you what's wrong when a file is broken.

## What I'd change next

The bands are fitted to the bot. The next real step is 8 to 15 players on the WebGL build and a
bot-vs-human win rate per level. Then I'd give the greedy bot one move of
look-ahead for combos, add bounds checks to the `Board` indexer, and move `Parallel.For` out of the
package Unity loads, since WebGL can't run it.

`LevelEvolver` can already reshape a level's layout to hit a band
([decision 0005](decisions/0005-layout-evolver.md)), but it's core-only. Since it rewrites the
designer's grid, it needs a confirmation step before it goes into the CLI or the editor.

## Contributing

The easiest way in is a new level: one text file, and CI plays it 1000 times to check its `band`
line. Bots and rule fixes are welcome too. See [CONTRIBUTING.md](../CONTRIBUTING.md)
and the [`good first issue`](https://github.com/RizgarOzan/match3-lab/labels/good%20first%20issue) list.

Thanks to [@Shadow16Ua](https://github.com/Shadow16Ua) ([#8](https://github.com/RizgarOzan/match3-lab/pull/8))
and [@jay23606](https://github.com/jay23606), who added level 07 Rainfall ([#9](https://github.com/RizgarOzan/match3-lab/pull/9)).
