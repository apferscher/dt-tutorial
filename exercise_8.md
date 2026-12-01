# Exercise 8: Theory of GreenhouseDT Configurations

## Tasks: 
Example axioms (notation is schematic and should match the manuscript):

(1) `For all x: Physical_Component(x) -> Component(x)`.

(2) `For all x: Digital_Component(x) -> Component(x)`.

(3) `For all x: not(Physical_Component(x) and Digital_Component(x))`.

(4) `For all x,y: reads_from(x,y) -> (Digital_Component(x) and Endpoint(y))`.

(5) `For all x: Digital_Component(x) -> exists y (reads_from(x,y) and Endpoint(y))`.

## Reflection
