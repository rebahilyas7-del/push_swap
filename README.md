*This project has been created as part of the 42 curriculum by irebah, abchouir.*
 
# push_swap
 
## Description
 
**push_swap** sorts a list of integers using two stacks, `a` and `b`, and a restricted set of operations. The goal is to print the shortest possible list of operations that leaves stack `a` sorted in ascending order (smallest on top) and stack `b` empty.
 
At the start, `a` holds the input numbers (no duplicates) and `b` is empty.
 
| Operation | Effect |
|---|---|
| `sa` / `sb` / `ss` | Swap the first two elements of `a` / `b` / both |
| `pa` / `pb` | Push the top of `b` onto `a` / the top of `a` onto `b` |
| `ra` / `rb` / `rr` | Rotate up: the first element becomes the last |
| `rra` / `rrb` / `rrr` | Reverse rotate: the last element becomes the first |
 
The program implements **four strategies** and a **benchmark mode**:
 
| Strategy | Algorithm | Complexity (number of operations) |
|---|---|---|
| `--simple` | Selection sort (minimum extraction) | O(n²) |
| `--medium` | Chunk sort | O(n√n) |
| `--complex` | LSD radix sort on ranks | O(n log n) |
| `--adaptive` (default) | Measures the disorder, then picks one of the three above | depends on the input |
 
### Team and contributions
 
| Member | Work |
|---|---|
| **irebah** | `--simple` and `--medium` strategies, disorder computation (`compute_disorder`), benchmark mode (`--bench`) |
| **abchouir** | `--complex` strategy (radix), argument parsing, stack operations, `sort_three` and `sort_five` |
 
## Instructions
 
### Compilation
 
```bash
make        # builds ./push_swap  (flags: -Wall -Wextra -Werror)
make clean  # removes object files
make fclean # removes object files and the binary
make re     # fclean + all
```
 
### Execution
 
```bash
./push_swap --bench --simple | --medium | --complex | --adaptive <numbers...>
```
 
- Numbers can be passed as separate arguments or inside one quoted string: `./push_swap 3 2 1` and `./push_swap "3 2 1"` are equivalent.
- Without a strategy option, `--adaptive` is used.
- Only one strategy option is accepted, and `--bench` can appear only once.
- The operations are printed on **stdout**, one per line.
- On invalid input (non-numeric argument, duplicate, value outside the `int` range, empty argument) the program prints an error on **stderr**.
- If the input is already sorted (or empty), nothing is printed.
 
### Examples
 
```bash
./push_swap 2 1 3 6 5 8
./push_swap --medium 5 4 3 2 1 9 8 7
./push_swap --bench --complex $(shuf -i 1-100000 -n 100)
```
 
### Benchmark mode
 
With `--bench`, a report is printed on **stderr** (so stdout still contains only the operations):
 
```
[bench] disorder: 50.86%
[bench] strategy: Adaptive / O(n log n)
[bench] total_ops: 6784
[bench] sa:  0  sb:  0  ss:  0  pa:  ...  pb:  ...
[bench] ra:  ...  rb:  ...  rr:  0  rra:  ...  rrb:  ...  rrr:  0
```
 
### Checking the result
 
```bash
ARG="$(shuf -i 1-1000 -n 100 | tr '\n' ' ')"
./push_swap $ARG | wc -l            # number of operations
./push_swap $ARG | ./checker $ARG   # with the 42 checker, if available
```
 
## Algorithms: explanation and justification
 
Notation: `n` is the number of elements. Only the operations that are **printed** are counted (`pa`, `pb`, `ra`, ...). Time spent searching a list (for example `find_min`) is CPU time and is not counted.
 
### Common tools
 
- **Rank / index.** Before sorting, each value is replaced by its rank (the number of values smaller than it), so every element becomes a unique integer in `[0, n-1]`. Ranks make chunking and bit operations independent of the actual values, including negative numbers and `INT_MIN` / `INT_MAX`.
- **Rotation direction.** A stack behaves like a circle: `ra`/`rra` do not change the cyclic order, only which element is on top. Whenever an element at position `p` (in a stack of size `m`) must be brought to the top, we choose the cheaper direction: `min(p, m - p)` operations.
- **Linked lists.** Both stacks are singly linked lists. `pa` / `pb` only relink pointers (O(1)), no data is copied.
 
### Disorder metric
 
```
disorder = (number of inversions) / (number of pairs)
```
 
A pair `(i, j)` with `i < j` is an inversion when `a[i] > a[j]`. The value is `0` for a sorted list, `1` for a reversed list, and about `0.5` for random input. Computing it costs O(n²) CPU time but **zero operations**.
 
### Simple: selection sort, O(n²)
 
**How it works.** While `a` has more than one element: find the minimum, rotate it to the top by the cheapest direction, `pb`. When only one element is left, push everything back with `pa` (`b` is then in descending order from bottom, so `a` ends up ascending).
 
**Complexity.** Every round needs a number of rotations proportional to the size of `a`, and there are `n` rounds, which gives a quadratic number of operations: O(n²).
 
**Why we chose it.** It is the easiest algorithm to reason about, it performs well when the input is almost sorted (the minimum is usually near the top), and it gives a clean O(n²) reference to compare against the other strategies.
 
### Medium: chunk sort, O(n√n)
 
**How it works.**
 
1. Compute the rank of each element and set `w = ⌈√n⌉` (chunk size). Chunk `k` contains the ranks `[k·w, (k+1)·w)`.
2. **Phase 1 (a → b).** For each chunk, in increasing order, walk once over `a`: if the top belongs to the current chunk, `pb`, otherwise `ra`. Chunks pushed earlier are already gone from `a`, so `rank < limit` means "in the current chunk".
3. **Phase 2 (b → a).** Repeatedly find the largest rank in `b`, bring it to the top with the cheapest of `rb` / `rrb`, then `pa`.
 
**Complexity.** Phase 1 makes about `√n` passes over `a`, and phase 2 brings each element back with a number of rotations that stays around `√n`. Overall this gives O(n√n) operations.
 
**Why we chose it.** It is a good compromise: much faster than selection sort, with a simple implementation (two nested loops) and a complexity that is easy to explain. Chunk size `√n` balances the two phases: smaller chunks mean more passes over `a`, larger chunks mean longer searches in `b`.
 
### Complex: radix sort, O(n log n)
 
**How it works.** LSD (least significant digit first) radix sort in base 2, applied to the ranks. For each bit `i` from 0 to `⌈log₂ n⌉ - 1`: go over `a` once, `pb` if bit `i` is 0, `ra` if it is 1; then `pa` everything back.
 
**Why it works.** Each pass sorts the elements by one bit while keeping the order obtained from the previous bits. After the last bit, the list is sorted.
 
**Complexity.** The number of passes is the number of bits needed to write `n - 1`, about `log₂ n`, and each pass goes over every element a constant number of times. Overall: O(n log n). The number of operations depends only on `n`, not on the actual values.
 
**Why we chose it.** It is the fastest of the three for random data and it is deterministic: the cost barely changes between inputs of the same size. It needs no search in `b`, only bit tests.
 
### Adaptive
 
```
disorder < 0.2          -> simple   (O(n²))
0.2 <= disorder < 0.5   -> medium   (O(n√n))
disorder >= 0.5         -> complex  (O(n log n))
```
 
**Justification.** When the list is close to sorted, the minimum is often near the top of `a`, so selection sort is cheap and has no setup cost. Mostly shuffled lists benefit from the more scalable algorithms. The thresholds are the ones given in the subject.
 
### Special cases
 
- **3 elements:** a fixed case analysis on the position of the largest element (at most 2 operations).
- **5 elements:** push the two smallest elements to `b` (cheapest rotation), sort the remaining three with the 3-element routine, then `pa` twice.
- Already sorted input: no operation.
 
### Measured results
 
Average over random inputs (operations):
 
| Strategy | 100 numbers | 500 numbers |
|---|---|---|
| `--simple` | ~1480 | ~32100 |
| `--medium` | ~852 | ~8290 |
| `--complex` | 1084 | 6784 |
| `--adaptive` | ~964 | ~7200 |
 
Remark: on fully random input the measured cost of our chunk sort is higher than radix sort. `--adaptive` still selects medium when the disorder is between 0.2 and 0.5, as required by the subject.
 
## Technical choices
 
- **Data structure:** singly linked list (`t_stack`), with the fields `content`, `rank`, `index`, `next`.
- **Operation counters:** a `t_sum_op` structure counts every operation printed, which feeds `--bench`.
- **Output:** operations are written with `write(1, ...)`, the benchmark with `write(2, ...)`.
- **Parsing:** each argument is split on whitespace, converted with an overflow-safe `ft_atoi`, and checked for duplicates. Any invalid input stops the program and frees everything allocated so far.
 
## Resources
 
### References
 
- Wikipedia: [Selection sort](https://en.wikipedia.org/wiki/Selection_sort), [Radix sort](https://en.wikipedia.org/wiki/Radix_sort), [Sorting algorithm](https://en.wikipedia.org/wiki/Sorting_algorithm), [Big O notation](https://en.wikipedia.org/wiki/Big_O_notation), [Inversion (discrete mathematics)](https://en.wikipedia.org/wiki/Inversion_(discrete_mathematics))
- The 42 `push_swap` subject
- `man 2 write`, `man 3 malloc`, `man 3 free`
- GNU Make manual: https://www.gnu.org/software/make/manual/
 
### Use of AI
 
AI assistants (Claude, ChatGPT) were used for:
 
- **Explaining concepts**: how to reason about complexity in terms of operations (O(n√n), O(n²), O(n log n)) and how to present those arguments in an evaluation.
- **Reviewing the complexity** of each strategy.
- **Code review and testing**: finding edge cases (overflow in `ft_atoi`, memory leaks on parsing errors, off-by-one in `write` lengths in the benchmark output) and running the program against a simulator of the stack operations to check that the output sorts the input.

All the code was written, read, and tested by the team, and every team member can explain it.