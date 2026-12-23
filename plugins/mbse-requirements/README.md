# MBSE Requirements Authoring

A Claude Code skill that teaches your agent to write requirements that survive a
design review.

Your agent already writes code. Ask it for requirements and what comes back is
compound `shall` statements, performance claims with no units or measurement
conditions, and design decisions dressed up as requirements. It reads well
enough to circulate, which is the problem: you find out in review, and review
is expensive.

This skill covers:

- the five EARS patterns, and which one a given requirement wants;
- permanent ID schemes that survive renumbering;
- a banned-word list that rejects "robust", "user-friendly" and the rest on
  sight, with the reason attached;
- splitting compound requirements without losing intent;
- a repair workflow that shows you the diff rather than silently rewriting your
  specification.

And, for reviewing a set rather than writing one, where the expensive findings
actually are:

- a conflict sweep that catches the same quantity carrying two different values
  in two different documents, which is the defect that survives every
  per-requirement check because both halves look correct alone;
- window arithmetic, so "99.95 % uptime during the event" gets multiplied out to
  the 5.4 seconds it actually permits before anyone commits to it;
- budget closure, checking that the children sum under the parent *and* that the
  parent's measurement window is the one the budget measures;
- coverage matrices driven from the hazard log and anchor catalog inward, because
  a missing safety requirement is invisible from inside the requirements file;
- a disposition ledger for the re-review, which separates "closed" from "closed
  on an assumption I made and you have not confirmed".

## Install

```
/plugin marketplace add radsilent/mbestudio-skills
/plugin install mbse-requirements@vector-stream-systems
```

## Checking requirements against a model

This skill works on plain files with nothing installed. To check requirements
against a system model, connect the
[MBEstudio MCP server](https://github.com/radsilent/mbestudio-mcp) (paid plan):
`requirement_quality` checks the wording, `trace_gaps` finds requirements nothing
satisfies, and `evaluate` returns each verdict with its margin.

## Licence

MIT. See [LICENSE](LICENSE). Use it, change it and redistribute it, as long as
the copyright and licence notice stay with it.

Its guidance on MIL-STD-882E, ARP4761, DO-178C and ISO 26262 is a working
summary. It is not a substitute for the standards as issued, for a certified
process, or for a qualified engineer.

Questions: streamline@vectorstreamsystems.com
