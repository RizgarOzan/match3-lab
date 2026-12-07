# Match3 Lab

[![tests](https://github.com/RizgarOzan/match3-lab/actions/workflows/tests.yml/badge.svg)](https://github.com/RizgarOzan/match3-lab/actions/workflows/tests.yml)

[Play in the browser](https://rizgarozan.github.io/match3-lab/) (WebGL build, 8.96 MB gzipped, nothing to install).

A bot simulator for match-3 levels: it plays each level thousands of times in seconds and ranks
levels by how hard they are for the bot. That ranks levels against each other; it doesn't predict
human win rates. Rules live in a plain C# core with no Unity reference, levels are text files.

```
git clone https://github.com/RizgarOzan/match3-lab.git && cd match3-lab && dotnet run --project tools/Match3Lab.Cli -- curve levels --runs 1000
```

Needs the .NET 10 SDK. 60 core tests pass, plus 2 Unity play-mode tests.

The command plays every level in `levels/` 1000 times with each bot (greedy and random) and prints the table shown under [What it does](#what-it-does). Other commands (`validate`, `show`, `sim`, `check`, `tune`) are listed under [Running it](#running-it).

<p align="center">
  <img src="docs/media/bot-plays-level-2.gif" width="300" alt="The greedy bot plays level 2, Mow the Lawn: two moves set off long cascades, a rocket appears and the grass goal drops from 21 to 6">
</p>
<p align="center"><sub>The greedy bot playing level 2 in the WebGL build, 2.4× speed.</sub></p>

<p align="center">
  <img src="docs/media/level-02-midgame.png" width="30%" alt="Level 2 mid-game: a vertical and a horizontal rocket on the board, pieces falling">
  <img src="docs/media/level-05-hourglass.png" width="30%" alt="Level 5 Hourglass: holes shape the board, grass under the neck">
  <img src="docs/media/level-06-cold-storage.png" width="30%" alt="Level 6 Cold Storage: boxes, two-layer ice and grass at once">
</p>
<p align="center"><sub>Screenshots from the WebGL build with the bot playing (<code>?auto=1</code>). Every sprite is generated at start-up, so the project ships no art.</sub></p>

## What it does

```
$ dotnet run --project tools/Match3Lab.Cli -- curve levels --runs 1000

level                 bot     win%    ±     left  casc  shuf  runs/s
01-first-steps        greedy  100.0   0.0   6.3   2.38  0     3106
01-first-steps        random  70.1    1.4   2.9   1.11  0     15625
02-mow-the-lawn       greedy  98.0    0.4   5.9   2.17  0     2320
02-mow-the-lawn       random  16.7    1.2   2.3   1.12  0     11765
03-crates             greedy  90.8    0.9   7.2   1.25  1     2451
03-crates             random  27.3    1.4   4.0   0.70  3     10309
04-thin-ice           greedy  80.0    1.3   5.3   0.62  242   2833
04-thin-ice           random  29.7    1.4   3.2   0.41  374   9174
05-hourglass          greedy  59.7    1.6   3.9   0.75  49    2525
05-hourglass          random  9.1     0.9   2.5   0.47  73    9434
06-cold-storage       greedy  49.7    1.6   4.3   0.77  72    2105
06-cold-storage       random  3.1     0.5   3.2   0.48  123   6494
07-rainfall           greedy  74.1    1.4   3.6   1.44  0     1221
07-rainfall           random  4.2     0.6   1.4   0.71  0     7463
```

14,000 games in about 4.3 seconds on a laptop (AMD Ryzen 9 270, all cores). Columns: win rate and
its standard error, moves left on a win, cascades per move, shuffles out of 1000 games, throughput.
I used a greedy bot rather than a trained ML agent because with a fixed seed it gives the same
number every run, and a CI check needs that.

## Running it

You need the .NET 10 SDK. The Unity project needs Unity 6000.3 with the WebGL module.

```
git clone https://github.com/RizgarOzan/match3-lab.git && cd match3-lab
dotnet test tests/Match3Lab.Core.Tests
dotnet run --project tools/Match3Lab.Cli -- validate levels
dotnet run --project tools/Match3Lab.Cli -- show levels/05-hourglass.txt --seed 7
dotnet run --project tools/Match3Lab.Cli -- sim levels/06-cold-storage.txt --runs 2000
dotnet run --project tools/Match3Lab.Cli -- curve levels --runs 1000 --csv curve.csv
dotnet run --project tools/Match3Lab.Cli -- check levels
dotnet run --project tools/Match3Lab.Cli -- tune levels/01-first-steps.txt --band 0.55:0.80
```

`tune` binary-searches the move budget for a band (First Steps: 5 moves instead of 11, 70.2%).
`--write` saves it back into the file.

Play-mode tests load the demo scene and let the bot play it headless:
`Unity -batchmode -projectPath unity -runTests -testPlatform PlayMode`.

## Known issues

`MoveBudgetTuner` assumes win rate goes up with the move budget. That's very nearly true, but the
bot re-plans when the budget changes, so the binary search can land one move outside the band. The
rule bugs fixed so far are in [CHANGELOG.md](CHANGELOG.md).

## License

MIT, see [LICENSE](LICENSE).

## More

Architecture, design notes, full measurements and everything else: **[docs/DETAILS.md](docs/DETAILS.md)**.
