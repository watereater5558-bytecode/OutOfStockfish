# OutOfStockfish 19

**Stockfish 19, but it always plays the worst move it can find.**

OutOfStockfish is a joke fork of [Stockfish](https://github.com/official-stockfish/Stockfish)
that intentionally plays the worst legal move in every position. Instead of
maximizing its evaluation, it searches every root move with a full window and
picks the one with the lowest score. It will happily hang its queen, throw away
material, walk its king into mating nets, and avoid winning moves.

Do not use it for analysis, correspondence games, or anything where you want a
good chess move. It is a meme engine and it is supposed to lose.

## How it works

The engine has a UCI option called `Worst Mode`, enabled by default. While it is
on, the search evaluates every legal move with an exact score and plays the
worst-scoring move on the board. The engine reports its (usually very negative)
evaluation honestly in UCI `info` lines.

To turn the joke off and recover normal Stockfish behavior for a session:

```
setoption name Worst Mode value false
```

## Building

Build it like Stockfish. From the `src` directory:

```
make -j build
```

or, for a profile-guided release build:

```
make -j profile-build
```

The default NNUE network is downloaded automatically during the build. The
resulting binary is named `outofstockfish` (or `outofstockfish.exe` on Windows).

## UCI identity

```
id name OutOfStockfish 19
id author the OutOfStockfish developers (see AUTHORS file)
```

## License and attribution

OutOfStockfish is derived from Stockfish, which is free software distributed
under the GNU General Public License version 3. See `Copying.txt` for the full
license and `AUTHORS` for the original Stockfish authors. This fork keeps the
same license; the original copyright and license notices remain in the source
files.
