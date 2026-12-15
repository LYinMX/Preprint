# Sorting X+Y in Quadratic Time

[Read the PDF](sort.pdf) · [LaTeX source](main.tex) · [All preprints](../README.md)

## Abstract

Given two lists of $n$ arbitrary real numbers, we seek to order all $n^2$ indexed pairs by their sums, retaining ties in lexicographic index order. We propose a Las Vegas algorithm with expected running time $O(n^2)$ and a deterministic algorithm with worst-case running time $O(n^2)$. Both bounds include preprocessing and the cost of writing the output. The randomized algorithm uses alternative representations of a sum to predict how rapidly its interval in the sorted order shrinks. An independent sample guides the search. We also give tail bounds and a variant that uses fewer random bits. The deterministic construction derives a hierarchy of intervals from ordered differences, selects anchors using discrepancy bounds, and uses witnesses from failed searches to refine subsequent predictions. The bounds assume unit-cost exact addition, subtraction and comparison on real registers. In particular, we use these registers to pack many integer fields into a single integer of polynomial bit length and add such integers in one operation. Addressing and word operations use $\Theta(\log n)$-bit words. The bounds do not cover a model that charges for every word of a packed integer.

## Citation

```bibtex
@misc{SortingXY2026,
  author = {Chen, Yanqiao and Yin, Mingxuan},
  title = {{Sorting X+Y in Quadratic Time}},
  year = {2026},
  note = {Preprint},
  url = {https://github.com/LYinMX/Preprint/tree/main/Sorting%20X%20%2B%20Y%20in%20Quadratic%20Time}
}
```
