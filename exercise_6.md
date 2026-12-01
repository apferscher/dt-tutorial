# Exercise 6: Adjust the water controller

## Tasks: 
1. Compare observed soil moisture with the plant's expected suitable
   range; NDVI may provide supporting evidence about plant condition,
   but is not a unique diagnosis of water stress.
2. Identify persistently excessive moisture relative to plant needs;
   interpret NDVI and other observations with appropriate caution.
3. Example Planner logic (illustrative, not executable code):

    ```
   IF moisture is below the suitable range, propose increasing
        watering frequency or duration within safety constraints;
   ELSE IF moisture is above the suitable range, propose reducing
        watering frequency or duration;
   ELSE retain the current profile.
   ```
   The planner proposes an adjustment; execution applies it.

## Reflection
A safety invariant is a condition that must not be violated;
a growing-condition goal is something the controller aims to achieve.