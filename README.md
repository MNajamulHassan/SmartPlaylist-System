# 🎧 SmartPlaylist: a music playlist built from four data structures

**A terminal playlist manager where every feature maps to a classic data structure.** An AVL tree indexes songs for fast search, a doubly linked list keeps the play order, and two stacks give the player a real back/forward history. It's written in plain C++17 with no libraries.

<p align="center">
  <img alt="C++17" src="https://img.shields.io/badge/C%2B%2B-17-00599C?style=for-the-badge&logo=cplusplus&logoColor=white&labelColor=101826">
  &nbsp;
  <img alt="AVL tree" src="https://img.shields.io/badge/AVL%20tree-O(log%20n)-F2A541?style=for-the-badge&labelColor=101826">
  &nbsp;
  <img alt="CMake" src="https://img.shields.io/badge/build-CMake%20%C2%B7%20Visual%20Studio-00599C?style=for-the-badge&logo=cmake&logoColor=white&labelColor=101826">
  &nbsp;
  <img alt="No dependencies" src="https://img.shields.io/badge/dependencies-0-F2A541?style=for-the-badge&labelColor=101826">
</p>

## 🖥️ In action

This is real output from the program: add four songs, sort, search, play, skip, then delete one.

```text
Added: (1) Blinding Lights - The Weeknd
Added: (2) Levitating - Dua Lipa
Added: (3) Seven Nation Army - The White Stripes
Added: (4) As It Was - Harry Styles

Playlist sorted by title (AVL master).

--- Playlist: My Mix ---
1. (4) As It Was - Harry Styles
2. (1) Blinding Lights - The Weeknd
3. (2) Levitating - Dua Lipa
4. (3) Seven Nation Army - The White Stripes
Total songs: 4

Search title: Matches for "Levitating":
(2) Levitating - Dua Lipa

Now Playing: (4) As It Was - Harry Styles
Now Playing: (1) Blinding Lights - The Weeknd

Enter id to delete: Deleted: (2) Levitating - Dua Lipa
```

## 🧱 Which structure does what

```mermaid
flowchart LR
  subgraph Playlist
    direction LR
    H[head] --> S1[Song] <--> S2[Song] <--> S3[Song] --> T[tail]
  end
  AVL[(AVL tree<br/>keyed by title, id)] -. indexes .-> S1 & S2 & S3
  HS[[History stack]] -. previous .-> S2
  FS[[Forward stack]] -. next .-> S3
```

| Feature | Data structure | Cost |
|---|---|---|
| Search by title, sort | **AVL tree** keyed by *(title, id)*, self-balancing with rotations | O(log n) search; an in-order walk gives sorted order |
| Play order, reverse, shuffle | **Doubly linked list** of `Song` nodes (`prev`/`next`) | O(1) next/previous and append |
| Previous song | **History stack** | O(1) push/pop |
| Next after going back | **Forward stack** | O(1) push/pop |
| Delete by id | AVL delete plus unlinking from the list and both stacks (no dangling pointers) | O(n) to find the node by id |

**Validation:** titles and artists must be letters and spaces, duplicates (same title and artist) are rejected, and ids must be positive integers.

## 🚀 Build and run

**Any OS (CMake):**

```bash
cmake -S . -B build
cmake --build build
./build/smartplaylist
```

**Windows (Visual Studio):** open `src/DSA project.sln` and press **F5**.

## 🗂️ Structure

```
src/
├── DSA project.sln          # Visual Studio solution
└── DSA project/
    ├── main.cpp             # menu loop
    ├── Playlist.h           # doubly linked list + history/forward stacks
    ├── AVL.h                # self-balancing index keyed by (title, id)
    ├── Song.h               # song node (id, title, artist, prev, next)
    ├── SongStack.h          # linked stack
    └── SongQueue.h          # linked queue
CMakeLists.txt
```

<sub>Data Structures & Algorithms course project · BS Software Engineering, Riphah International University</sub>
