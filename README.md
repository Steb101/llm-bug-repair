# LLM Bug Repair

Prompting an LLM to repair ten seeded bugs in classic graph and list algorithms, with the patch it produced for each.

**Write-up and live demo:** https://steb.inc/projects/llm-bug-repair

## About

An experiment in automated program repair. Ten classic algorithms (topological sort, shortest paths, minimum spanning tree, BFS/DFS, linked-list reversal, cycle detection) were each seeded with a bug, and an LLM was prompted to find and fix it. The final patch it produced for each bug is kept here as-is. Not every repair is right: the Floyd-Warshall and Kruskal patches still fail on simple inputs, which is the kind of result this experiment was there to surface.

## Highlights

- Graph algorithms: topological ordering, Dijkstra / Bellman-Ford / Floyd-Warshall style shortest paths, Kruskal MST, BFS, DFS
- Linked lists: in-place reversal and cycle detection

## Tech

Python · LLM prompting · Program repair

## Run it

```bash
python -c "from patches.BUG007 import reverse_linked_list"
```

## Credits

Author: Youssef Dessouky.

---

Built at UC Irvine (2025).
