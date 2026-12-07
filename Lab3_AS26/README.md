# Algorithm Analysis: Multiplication and Searching

This repository compares classic algorithms with their divide-and-conquer versions:

- Integer multiplication: traditional (grade-school) vs Karatsuba
- Matrix multiplication: traditional vs Strassen's
- Searching: Binary Search vs Ternary Search

All programs are written in plain Python with no external libraries.

## Project Structure

```
.
├── int_mult.py          # Traditional vs Karatsuba integer multiplication
├── matrix_mult.py       # Traditional vs Strassen's matrix multiplication
├── search_analysis.py   # Binary vs Ternary search with step counts
├── test.py              # Test file (placeholder, empty for now)
├── images/              # Screenshots of test runs
└── README.md
```

## How to Run

Requires Python 3.

```bash
python3 int_mult.py
python3 matrix_mult.py
python3 search_analysis.py
```

`matrix_mult.py` and `search_analysis.py` are interactive and ask for input in the terminal.

---

## 1. Integer Multiplication (`int_mult.py`)

Multiplies large numbers stored as strings using the traditional method and Karatsuba's method. Karatsuba falls back to the traditional method when a number has 32 digits or fewer (`CUTOFF = 32`).

The script runs three checks:

1. Manual test cases, compared between both methods
2. 15 random test cases (1 to 60 digits each)
3. A benchmark counting single-digit multiplications for 8 to 1024 digits

### Test Output

![Integer multiplication test output](images/int_mult_test.png)

### Results

- All manual and random cases matched.
- Up to 32 digits, both methods do the same work because Karatsuba uses the traditional method below the cutoff.
- From 64 digits onward, Karatsuba needs fewer operations (for 1024 digits: 790,912 vs 1,048,576).

---

## 2. Matrix Multiplication (`matrix_mult.py`)

Multiplies two n x n matrices using the traditional O(n^3) method and Strassen's method, which uses 7 recursive multiplications instead of 8. The size n must be a power of 2.

### Test Input

The test below first enters an invalid size (3) to check the input validation, then uses n = 4:

```
A = [ 2  3  4  5 ]      B = [ 1  2  3  4 ]
    [ 4  6  7  8 ]          [ 5  6  7  8 ]
    [ 3  4  5  6 ]          [ 9  10 11  12 ]
    [ 1  2  3  4 ]          [ 13 14 15  16 ]
```

### Test Output

![Matrix multiplication test output](images/matrix_mult_test.png)

### Results

- The invalid size was rejected with an error message.
- Both methods gave the same result matrix, and `Results match: True` was printed.

---

## 3. Binary vs Ternary Search (`search_analysis.py`)

A menu-driven program that generates a sorted array of random numbers and counts the comparisons made by Binary Search and Ternary Search.

### Generating and Displaying the Array (Options 1 and 2)

![Generate and display array](images/search_generate_display.png)

### Searching for a Key (Options 3 and 4)

Tested with a key that exists (6028) and a key that does not (5000).

![Binary and ternary search](images/search_binary_ternary.png)

| Key | Binary Search | Ternary Search |
|-----|---------------|----------------|
| 6028 (found at index 12) | 4 comparisons | 7 comparisons |
| 5000 (not found) | 5 comparisons | 9 comparisons |

### Best and Worst Case (Options 5 and 6)

![Best and worst case](images/search_best_worst.png)

### Comparison Table Across Increasing n (Option 7)

![Comparison table](images/search_comparison_table.png)

### Results

- In the best case, both searches need only 1 comparison.
- In the worst case, Binary Search always used fewer comparisons than Ternary Search (for n = 10000: 14 vs 27).
- Ternary Search shrinks the array faster, but it does up to 3 comparisons per step instead of 1, so it ends up doing more work overall.

---

## Summary

| Problem | Traditional | Divide and Conquer | Outcome |
|---------|-------------|--------------------|---------|
| Integer multiplication | O(n^2) | Karatsuba, O(n^1.585) | Karatsuba uses fewer operations for large inputs |
| Matrix multiplication | O(n^3) | Strassen, O(n^2.807) | Same result; Strassen is better only for large matrices |
| Searching | Binary, O(log2 n) | Ternary, O(log3 n) | Binary Search makes fewer comparisons in practice |
