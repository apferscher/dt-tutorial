# Exercise 4: Refinement of Requirements

## Tasks: 
1. Uncertainties include changing environmental conditions, variation
   in plant water needs, noisy/incomplete sensor readings, and potential
   mismatch between models and actual plant behaviour.
2. Application goals: maintain suitable growing conditions for basil,
   including adequate moisture while avoiding overwatering.
3. Adaptation goals: adjust watering behaviour when observations suggest
   it is inadequate; at the DT level, update models or knowledge when
   they no longer adequately represent the greenhouse.
4. Example invariant: pump activation remains within specified safe
   operating limits, including after adaptation. The manuscript does
   not provide numerical thresholds.

## Reflection
Layer 1 behavioural adaptation changes the managed
greenhouse/controller; Layer 2 structural adaptation changes the DT's
models, architecture or adaptation logic. See Fig. 4.