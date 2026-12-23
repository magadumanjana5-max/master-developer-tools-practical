# Memory — Heap Snapshots and Memory Leak Investigation

The Memory panel helps analyze the JavaScript heap and memory usage. Use heap snapshots to inspect retained objects. Allocation instrumentation or a timeline can help you observe allocations after an action. If repeating an action causes objects to remain unnecessarily and heap usage to grow, it may indicate a leak; a single snapshot does not prove that a leak exists.

## Practice

1. Choose an action on the page that you can repeat.
2. Take a heap snapshot before and after the action.
3. Compare the snapshots. Check whether similar objects accumulate and inspect their retaining paths.
4. If the result is inconclusive, record that further investigation is needed.

## My Findings

- Page/repeated action tested:
- Change observed between snapshots:
- Possible leak indicators and evidence:
- Limitations or next investigation step:
- Screenshot filename:
