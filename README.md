# CSE 143: Computer Programming II

**Institution:** University of Washington  
**Term:** Fall 2018

---

## About the Course

CSE 143 is the second course in UW's introductory CS sequence, picking up where CSE 142 leaves off and transitioning from procedural to object-oriented programming. The course focuses on the design and implementation of abstract data types and the classic data structures that underpin them: arrays, linked lists, stacks, queues, trees, maps, and priority queues.

A recurring theme is recursion — nearly every assignment uses it in a meaningful way, from generating sentences from a grammar to searching and mutating binary trees. The assignments are substantial standalone programs with real application domains (music synthesis, game AI, data compression), which makes the data structure choices feel motivated rather than academic.

---

## Assignments

| # | Assignment | Data Structure | Key Concepts |
|---|------------|---------------|--------------|
| 1 | [Letter Inventory](<(1) Letter Inventory>) | Fixed-size array (26 letters) | Character frequency counting, `Comparable` |
| 2 | [Guitar Hero](<(2) Guitar Hero>) | Ring buffer (circular queue) | Karplus-Strong synthesis, physical modeling |
| 3 | [Assassin Manager](<(3) Assassin Manager>) | Singly-linked list | List mutation, kill ring and graveyard management |
| 4 | [Evil Hangman](<(4) Evil Hangman>) | `Map<String, Set<String>>` | Adversarial word grouping, deferred commitment |
| 5 | [Grammar Solver](<(5) Grammar Solver>) | `Map<String, List<String>>` | BNF grammar parsing, recursive expansion |
| 6 | [Anagram Solver](<(6) Anagram Solver>) | `LetterInventory` + dictionary | Backtracking recursion with pruning |
| 7 | [20 Questions](<(7) 20 Questions>) | Binary tree | Tree traversal, serialization, learning from feedback |
| 8 | [Huffman Encoding](<(8) Huffman>) | Binary tree + priority queue | Huffman coding, bit I/O, lossless compression |

Assignment 8 also includes a **bonus variant** (`HuffmanTree2`) that embeds the frequency table as a self-describing header in the encoded file.

---

## Repository Structure

```
(143) Computer Programming II/
├── (1) Letter Inventory/
├── (2) Guitar Hero/
├── (3) Assassin Manager/
├── (4) Evil Hangman/
├── (5) Grammar Solver/
├── (6) Anagram Solver/
├── (7) 20 Questions/
└── (8) Huffman/        ← includes bonus (HuffmanTree2) in bonus/
```

Each folder contains a public README and a private `src/` submodule with all source code.

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Java | Implementation language for all assignments |
| `java.util` | `ArrayList`, `HashMap`, `PriorityQueue`, `TreeMap` |
| Custom bit I/O | `BitInputStream` / `BitOutputStream` for Huffman encoding |
