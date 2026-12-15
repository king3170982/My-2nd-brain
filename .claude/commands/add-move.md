---
description: Save a reusable edit move (e.g. rebuilt with reanimate) to the moves library
argument-hint: <move name> [source reel or URL]
---

Save this move to the library: $ARGUMENTS

1. Check `moves/` for an existing move that does the same thing. If one exists, say so and
   ask whether to update it instead.
2. Create `moves/<kebab-name>.md` from `moves/_template.md`. Fill the spec with real
   numbers (duration, easing, scale, timing) from the reanimate report or the project
   code, not adjectives.
3. Point **Implementation** at the actual component or settings so it can be reused
   without rebuilding.
4. Show me the file and confirm before treating the move as approved.
