The repository contains two folders: `small_instances` with 8 small, synthetic instances and `real_world_instances` with 10 real-world anonymized problem instances. Both sets of instances are used in the paper **Scheduling a Real-World Photolithography Area with Constraint Programming** by **Patrick Deenen, Wim Nuijten and Alp Akcay.** The instances are Excel files, because this allows for Defined Names Groups which can be used to import the instances into CPLEX, as explained below.

## Explanation on the problem instances

- `SETTING`
- `ORDER`
- `PRODUCT`
- `AUXILIARY_RESOURCE`
- `LAYER`
- `RESOURCE`

## How to import problem instances into CPLEX

The instances are used in a constraint programming model coded in the IBM ILOG CPLEX Optmization Studio Version 20.1.0.0.
Defined names group


