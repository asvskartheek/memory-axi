# PRD Draft: Memory AXI

## Goal
Design a completely local memory layer between Pi and the user so useful context can persist instead of being repeatedly restated.

## Notes from initial discussion

### Product intent
- Add a memory layer between Pi and the user.
- Keep it completely local.
- Introduce an "AXI" interface optimized for AI agents.
- Ensure v1 covers the full memory problem surface, then expands from there.
- Guarantee at least one universal retrieval path in v1; trivial keyword search is acceptable.

### Initial shape of v1
- Cover all memory classes, not a narrow subset.
- Unify memory access behind one interface.
- Support keyword search over all stored memory as a minimum baseline.

### Memory classes discussed
- Facts
- Decisions
- Episodes
- Artifacts
- Working state

### Write policy
- Default to mostly automatic writes with safeguards.
- Future TODO: design local key management / secret handling.

### Key management TODO
- Add a later design for local key management.
- Likely evaluate OS-native secret stores rather than inventing custom crypto UX.

### Open questions
- What should the unit of memory in AXI be?
- Should AXI use one universal schema or separate schemas/interfaces per memory type?
- How should memory retrieval be ranked beyond keyword search?
- What should be written automatically vs. only with confirmation?
- How should local storage be structured for portability, branching, and inspection?
