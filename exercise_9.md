# Exercise 9: Consistent Configurations

## Tasks: 
1. For a theory including physical/digital disjointness and endpoint
typing, a consistent example uses distinct constants `p`, `d`, `e` with
`Physical_Component(p)`, `Digital_Component(d)`, `Endpoint(e)`,
`writes_to(p,e)`, `reads_from(d,e)`, plus any facts required by the
chosen theory.
2. An inconsistent example asserts both
`Physical_Component(p)` and `Digital_Component(p)`, violating the
disjointness axiom. Do not claim that merely omitting `reads_from(d,e)`
makes a configuration inconsistent under ordinary open-world FOL:
the existential requirement may still be satisfiable in a model.

## Reflection
Yes; consistency alone need not ensure that all relevant
 connections are explicitly recorded or operationally discoverable.