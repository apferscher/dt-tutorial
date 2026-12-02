# Exercise 10: Defect Queries

## Tasks: 
Possible query 1: find digital components for which the stored
configuration contains no explicitly recorded reads_from connection.
```
query1(x) = Digital_component(x) and not (exists y: reads_from(x,y) and Endpoint(y)) 
```

Possible query 2: find sensors for which the stored configuration
contains no explicitly recorded observes relation to a plant.
```
query2(x) = Sensor(x) and not (exists y: observes(x,y) and Plant(y))
```

These are schematic, data-oriented examples; use predicates from the
selected signature and ensure neither defect is already ruled out
by the final theory. In a database/SPARQL setting, "no recorded
relation" can be tested with NOT EXISTS, subject to the intended
completeness assumptions. It is not automatically equivalent to
classical FOL negation under open-world semantics.


## Reflection
A returned component can guide diagnosis and a repair plan (e.g.,
restore a missing connection or revise the configuration), subject
to checks that the repair preserves the theory's constraints.
