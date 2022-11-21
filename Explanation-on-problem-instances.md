The repository contains two folders: `small_instances` with 8 small, synthetic instances and `real_world_instances` with 10 real-world anonymized problem instances. Both sets of instances are used in the paper **Scheduling a Real-World Photolithography Area with Constraint Programming** by **Patrick Deenen, Wim Nuijten and Alp Akcay.** The instances are Excel files, because this allows for Defined Names Groups which can be used to import the instances into CPLEX, as explained below.

## Explanation on the problem instances

`SETTING` This contains the minimal transfer time needed for the auxiliary resources. The `timeLimit` can be ignored.

`ORDER` These are the jobs in the scheduling problem. Each job is from a certain `PRODUCT`, which determines what auxiliary resources are needed. The `QUANTITY` states the number wafers in the lot of job $j$, $n_j$(maximum 25). This number $n_j$ is used to calculate the processing time with $p_{jm} = \frac{n_{j}}{25} \cdot p_{jm}^{25}$, where $p_{jm}$ is the processing time of job $j$ on machine $m$ and $p_{jm}^{25}$ is the processing time if the lot contains 25 wafers. $p_{jm}^{25}$ is obtained from `MODE`. The `WEIGHTDUEDATE` can be ignored. The `DUEDATE` is the due date is seconds relative to the $t = 0$ of the schedule. A negative due date is in the past, positive due date is in the future.

`PRODUCT` A product type determines which auxiliary resource have to be used. In the paper, the auxiliary resources are referred to as the reticles and pods. In the data instances this corresponds to the `AUX_RESOURCE` and `LAYER`, respectively.

`MODE` This states the processing time for each `PRODUCT` on each `RESOURCE` (machine). Using the `PRODUCT_ID` from each `ORDER`, $p_{jm}^{25}$ can be obtained. The machine eligibilities are included in this. Only the feasible `RESOURCE_ID` per `PRODUCT_ID` are shown.

`AUXILIARY_RESOURCE`. The first auxiliary resource needed: the reticle (as referred to in the paper).

`LAYER`. The second auxiliary resource needed: the pod (as referred to in the paper).

`RESOURCE` These are the machines (as referred to in the paper). `INITIAL_PRODUCT_ID` and `END_PROCESSING_INTIAL_PRODUCT_ID` can be ignored.

`SETUP_MATRIX` Contains all the sequence and machine-dependent setup times. Using the `PRODUCT_ID` of each `ORDER`, all the setup times $s_{r\hat{r}m}$ (as referred to in the paper) from a job with reticle $r$ to a job with reticle $\hat{r}$ on machine $m$ can be obtained. 

`COSTWEIGHT` Can be ignored.

## How to import problem instances into CPLEX

The instances are used in a MIP and CP model coded in the IBM ILOG CPLEX Optmization Studio Version 20.1.0.0.
The Excel contains Defined Named Groups (found in Name Manager), and can be used to import data to CPLEX.

Using IBM ILOG CPLEX Optimization Studio, this can be done in the data (.dat) file as follows:

![](https://github.com/paatrickd/Lithography_scheduling_problem_instances/blob/main/Images/DataFileSnippet.JPG)

and in the model (.mod) file as follows:

![](https://github.com/paatrickd/Lithography_scheduling_problem_instances/blob/main/Images/ModelFileSnippet.JPG)







