# ETCCDS202: Data Structures — Unit 3: Sorting Algorithms

**Name:** Anvesha Saxena
**Roll No:** 2501010144
**Branch:** B.Tech CSE Core
**Subject:** Data Structures (ETCCDS202)
**Unit:** Unit 3 — Sorting Algorithms

---

## Overview

This repository contains lab solutions for Unit 3 of the Data Structures course. It covers O(n²) sorts, O(n log n) sorts, stability analysis, space complexity, and a full benchmark harness comparing all three major algorithms across different input types and sizes.

---

## Files

| File | Experiment | Algorithm |
|------|-----------|-----------|
| `exp14_bubble_sort.py` | Experiment 14 | Bubble Sort + Comparison/Swap Counter |
| `exp15_insertion_sort.py` | Experiment 15 | Insertion Sort (Nearly Sorted Advantage) |
| `exp16_merge_sort.py` | Experiment 16 | Merge Sort (Stable, O(n log n)) |
| `exp17_quick_sort.py` | Experiment 17 | Quick Sort (Partition + Worst Case) |
| `exp18_heap_sort.py` | Experiment 18 | Heap Sort (Heapify + Sorting) |
| `exp19_benchmark.py` | Experiment 19 | Benchmark Harness (Datasets + Timing Table) |

---

## Experiment Summaries

### Exp 14 — Bubble Sort + Counting
Implements bubble sort and counts comparisons and swaps on both random and already-sorted inputs. Demonstrates that best case has zero swaps while comparisons remain O(n²).

### Exp 15 — Insertion Sort
Implements insertion sort with optional pass-wise output. Shows nearly sorted input approaches O(n) time. Handles duplicates correctly. Stable and in-place, O(1) space.

### Exp 16 — Merge Sort
Divide and conquer sort using a separate merge function. Stable because left subarray elements are always placed before right when values are equal. Uses O(n) auxiliary space.

### Exp 17 — Quick Sort
Last-element pivot partition scheme. Demonstrates worst-case degradation on already sorted input — pivot always lands at the edge, producing O(n²) behaviour. Not stable.

### Exp 18 — Heap Sort
Builds a max-heap using heapify, then extracts elements to produce a sorted array. In-place with O(1) space. Not stable due to non-adjacent swaps during heapify. Includes comparison with BST for top-k queries and real priority queue usage.

### Exp 19 — Benchmark Harness
Times Insertion, Merge, and Quick sort on random, sorted, and reverse-sorted datasets of sizes 1000, 5000, and 10000 (27 values total). Results confirm theoretical predictions — insertion sort collapses on reverse input, quick sort degrades on sorted input with bad pivot, and merge sort stays consistently O(n log n).

---

## How to Run

```bash
python3 exp14_bubble_sort.py
python3 exp15_insertion_sort.py
python3 exp16_merge_sort.py
python3 exp17_quick_sort.py
python3 exp18_heap_sort.py
python3 exp19_benchmark.py
```

No external libraries required. Uses only Python standard library (`random`, `time`, `sys`).

---

## Algorithm Comparison

| Algorithm | Time (Best) | Time (Average) | Time (Worst) | Space | Stable |
|-----------|-------------|----------------|--------------|-------|--------|
| Bubble Sort | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) | No |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) | No |

---

## Key Concepts

**Stable sort** — preserves relative order of equal elements. Merge sort and insertion sort are stable; quick sort and heap sort are not.

**In-place sort** — sorts without requiring significant extra memory. Bubble, insertion, quick, and heap sort are in-place. Merge sort requires O(n) auxiliary space.

**Quick sort worst case** — occurs when the pivot is always the smallest or largest element (e.g., sorted array with last-element pivot), reducing partitioning to O(n) levels instead of O(log n).

**Insertion sort on nearly sorted data** — each element shifts by at most a constant number of positions, making it effectively O(n) — better than merge or quick sort for small or nearly sorted inputs.
