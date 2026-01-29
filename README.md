# Optimizing Medicine Inventory in Public Healthcare Logistics

This project formulates and solves a large-scale optimization model for a public hospital, focusing on **medicine inventory and ordering decisions** under budget, capacity, and service-level constraints.

The work was developed for an Operations Research assignment where the student must design a **continuous linear optimization model** with at least 100 decision variables and 20 constraints, and then extend it with integer variables.

## Repository contents

- `Medicine_Optimization.ipynb`  
  Jupyter notebook containing the full assignment:
  - Mathematical formulation of a linear program for hospital medicine inventory (sets, parameters, decision variables, objective function, and constraints).
  - Pyomo implementation and solution of the base LP for a coherent set of parameter values (realistic or randomly generated).
  - Sensitivity analysis for each constraint and interpretation of the most relevant shadow prices.
  - Derivation and Pyomo implementation of the **dual problem**, and verification of **Strong Duality** between primal and dual solutions.
  - Extension of the model with logical/conditional (linear) constraints requiring **binary/integer variables**, reflecting more realistic decision rules (e.g., minimum order quantities, activation decisions, or capacity triggers).
  - Comparison between the integer model and its **LP relaxation** (continuous version without integrality), discussing differences in objective value and solution structure.
  - Experiments on **scalability**: solving several instances of the integer model with increasing numbers of variables, using randomly generated data, and commenting on the impact of problem size on solution time.
  - Parametric analysis: solving multiple instances of the integer model for increasing values of a selected parameter (e.g., budget, service-level requirement, or storage capacity), collecting, printing, and plotting the resulting optimal objective values and discussing the observed behavior.

## Assignment context

The notebook addresses the following tasks:

- (a) Formal LP formulation.  
- (b) Implementation and solution in Pyomo.  
- (c) Computation and interpretation of constraint sensitivities.  
- (d) Dual problem derivation and solution, checking Strong Duality.  
- (e) Mixed-integer extension with logical constraints and Pyomo implementation.  
- (f) Comparison with the relaxed LP version.  
- (g) Analysis of solution times for increasing problem sizes.  
- (h) Parametric study on a key model parameter and its effect on the optimal value.

