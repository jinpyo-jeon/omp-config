---
name: swarm
description: Use when the user requests a swarm or asks to spin up N subagents. Launch exactly the requested number in one parallel batch. Deep swarms apply completion gates to research and implementation.
---

# Swarm

- Treat `10-swarm`, `swarm 10`, and `spin up 10 subagents` as requests for exactly 10 workers, not counting the parent. If no count is given, use one worker per meaningful independent slice.
- Use full general-purpose `task` agents with normal execution tools, not read-only scouts or single-purpose workers. A worker's assignment scopes its work, not its capabilities. Respect any explicit model or agent choices from the user.

## Plan and launch

- Resolve shared prerequisites before launch. Split by independent inputs, sources, or ownership; use independent checks only when they can resolve a material uncertainty. If the requested count would require filler or exceeds a tool limit, say so rather than silently changing it.
- Launch one `tasks[]` batch. Put shared goals and constraints in `context`. Make each assignment self-contained: objective, inputs, in/out of scope, acceptable evidence, output format, and stop condition. Bound exploration by the evidence needed, not by a quota of tool calls.
- Give each mutable resource one owner; the parent integrates shared decisions. If a shared tool serializes requests or has unsafe concurrent setup, serialize that operation only. For Opera Neon, apply its skill, establish the connector once, and assign each worker one exclusive primary tab and a cleanup owner.

## Collect and integrate

- Keep working while workers run; consume delivered results without polling. Workers return findings, source links or file references, verification, and specific blockers. Large outputs go to separate artifacts; report the path instead of relaying the whole payload.
- Verify consequential claims against the original evidence, reconcile overlaps and contradictions, and check the combined result against the user’s acceptance criteria. On a failed slice, preserve useful partial results and recover only the missing work. Never repeat a side effect with an uncertain outcome.

## Deep mode

- When the user requests a deep swarm, read `skill://deep` and apply its completion gates to the parent and each worker. For example: `deep 4-swarm: implement and verify this migration`.
- Preserve the requested count and launch one initial batch. Use `deep-investigator` for research and `deep-implementer` for authorized edits; fall back to `task` with the corresponding contract if the named agent is unavailable. Put the contract in each brief; workers do not inherit the parent conversation.
- A worker turn ending is not acceptance. Reuse the same worker for targeted follow-ups when possible. For research, cap evidence follow-ups at two per worker and label remaining gaps. For implementation, continue while an authorized, materially different repair or verification step remains. Follow-ups do not add workers to the swarm.

Sources: [Anthropic’s multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system) on task contracts, effort scaling, and artifact handoffs; [LangChain on multi-agent systems](https://www.langchain.com/blog/how-and-when-to-build-multi-agent-systems) on context and avoiding conflicting writes.
