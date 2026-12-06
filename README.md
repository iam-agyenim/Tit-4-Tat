# Iterated Prisoner's Dilemma (Tit for Tat)

A C++ console game that plays the **iterated Prisoner's Dilemma** between two
players, each using one of four strategies, and prints the scores and every
move. Written as a class exercise in object-oriented C++ (classes,
constructors and destructors, a static member, dynamic arrays).

`TODO(you):` name the course and year.

## The game

Each round, both players choose to cooperate (`0`) or defect (`1`) at the
same time. Points per round:

| Player 1 | Player 2 | Points (P1, P2) |
|---|---|---|
| cooperate | cooperate | 3, 3 |
| defect | cooperate | 5, 0 |
| cooperate | defect | 0, 5 |
| defect | defect | 1, 1 |

Defecting always pays more in a single round, but two players who both
cooperate score more over many rounds than two who both defect. That
tension is what the game is about.

## Strategies

| Code | Strategy | Move |
|---|---|---|
| 1 | Evil | always defect |
| 2 | Cooperate | always cooperate |
| 3 | Tit for Tat | cooperate in round 1, then copy the opponent's previous move |
| 4 | Random | 50/50 each round (`rand() % 2`) |

## Run it

```bash
g++ -o titfortat main1.cpp
./titfortat
```

Then use the menu in order:

1. **Number of players** (must be 2)
2. **Strategies** for player 1 and player 2 (two numbers, 1–4)
3. **Number of moves** (rounds)
4. **Game result:** plays the rounds, prints each round's two moves, the
   scores and both move lists
5. Drop player
6. Exit

## Code structure

| Class | Job |
|---|---|
| `STRATEGY` | holds a strategy code and returns a move for it (`cooperateOrDefect`) |
| `PLAYER` | ID (from a static counter), score, move history on the heap |
| `Game` | creates the players, runs the rounds, scores them, prints results |

## Known problems

Found by reading and running the code:

- **"Random" is the same every run.** `srand(time_t(NULL))` seeds with 0,
  not the clock, so the random player makes the same moves each time you
  start the program. `srand(time(NULL))` (with `#include <ctime>`) would fix
  it.
- **Drop player (menu 5) is unreliable.** `dropplayer` is given the number of
  players to drop but treats it as a player ID, and the loop that shifts
  players reads one past the end of the array. The menu text promises
  "play against the computer" after a drop, but no such mode exists.
- **Choosing option 4 twice** replays the game on top of the old scores,
  and because the move counter is never reset, the second game writes past
  the end of each player's move array.
- The input checks for strategies and move count only re-ask once; a second
  bad value is accepted.

`TODO(you):` if you used AI coding assistants on this, add the line "Built with help from AI coding assistants."
