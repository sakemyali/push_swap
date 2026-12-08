# push_swap

A C program that takes a list of distinct integers and prints the stack operations that sort them, using two stacks and eleven allowed moves.

![Stacks a and b during a real 615-move sort of 100 random numbers, bars sized by value](assets/sort-100.gif)

The animation replays the exact output of `./push_swap` on 100 random numbers, drawing every second move. Longer bars are larger numbers, and the top of each stack is at the top.

## Example

```
$ ./push_swap 4 67 3 87 23
ra
ra
pb
ra
ra
pb
rra
pa
pa
$ ARG=$(seq 1 100 | sort -R | tr '\n' ' '); ./push_swap $ARG | wc -l
```

The last command prints a different count on each shuffle. One run printed 639; the table below gives the average.

The moves are `sa sb ss` (swap the top two), `pa pb` (push the top of one stack onto the other), `ra rb rr` (rotate, top goes to the bottom) and `rra rrb rrr` (reverse rotate). Numbers can be separate arguments or one quoted string. Sorted input prints nothing.

A token that is not a signed integer, does not fit in an int, or repeats prints `Error` to stderr and exits with status 1. The range check parses into a `long`, so a number of 20 or more digits can overflow it before the check. A single empty or spaces-only argument exits with status 1 without printing `Error`.

## Move counts

Measured on a macOS build: every order of 3 and 5 numbers, 1000 random inputs of 100 and 300 of 500. A separate checker replayed each output and found stack a sorted and stack b empty every time.

| numbers | inputs tested | average moves | worst |
|---|---|---|---|
| 3 | all 6 orders | 1.2 | 2 |
| 5 | all 120 orders | 7.3 | 10 |
| 100 | 1000 random | 608.8 | 692 |
| 500 | 300 random | 5486.8 | 5941 |

## How it works

The stacks are doubly linked lists. Before every insertion the code recomputes each node's position and half (top half when `position <= length / 2`), and for every node in b a target and a price.

- Two, three or five numbers: Two get `sa`. Three use a fixed rule: `ra` if the largest is on top, `rra` if it is second, then `sa` if the top two are out of order, so never more than 2 moves. For five, the smallest number is rotated to the top the shorter way and pushed to b, twice, then the remaining three are sorted and the two are pushed back.
- Push phase: For four numbers or six and more, every number but the bottom three is pushed to b, top first, with no pre-sorting, and the three left in a are sorted with the rule above.
- Target: Each number in b targets the smallest number in a that is larger than it. If none is larger, it targets the smallest number in a, because a stays a sorted ring that may be rotated.
- Price: A b number's price is the moves to bring it to the top of b plus the moves to bring its target to the top of a: forward rotations from the top half, reverse rotations from the bottom half. The cheapest goes next. When the b number and its target are both in the top half of their stacks (or both in the bottom half), `rr` or `rrr` turns the two stacks together first (the price does not count that saving), single-stack rotations finish, then `pa`.
- Finish: Once b is empty, a is sorted but rotated, so the smallest number is turned to the top the shorter way.

## Build and run

```sh
make
./push_swap 3 2 1 6 5
./push_swap "3 2 1 6 5"
```
