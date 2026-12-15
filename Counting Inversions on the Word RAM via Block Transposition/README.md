# Counting Inversions on the Word RAM via Block Transposition

[Read the PDF](inversion.pdf) · [LaTeX source](main.tex) · [All preprints](../README.md)

## Abstract

We give a deterministic algorithm for counting inversions in a sequence of $n$ word-sized integers on a word RAM with $\Theta(\log n)$-bit words. Its worst-case running time, including preprocessing, is at most $n\sqrt{\log n}\,(\log\log n)^{-1/4+o(1)}$, and it uses $O(n)$ words of space. The algorithm processes several bits of each key in a single stable partition. The current digits of a batch fit in one word, even though the records occupy many words. A table indexed by the digits specifies three rounds of permutations within words. Two fixed block transpositions between these rounds suffice to realize the partition. We implement the transpositions by simulating a fixed multitape Turing machine. The time bound follows from the transposition reduction of Harvey and van der Hoeven and the uniform multiplication bound stated in a preprint by OpenAI. The same bounds hold for counting bichromatic dominance pairs in the plane.

## Citation

```bibtex
@misc{Yin2026Inversions,
  author = {Yin, Mingxuan},
  title = {{Counting Inversions on the Word RAM via Block Transposition}},
  year = {2026},
  note = {Preprint},
  url = {https://github.com/LYinMX/Preprint/tree/main/Counting%20Inversions%20on%20the%20Word%20RAM%20via%20Block%20Transposition}
}
```
