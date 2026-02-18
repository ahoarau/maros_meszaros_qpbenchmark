# Maros-Meszaros test set

| Number of problems | 138 |
|:-------------------|:--------------------|
| Benchmark version  | 2.5.0 |
| Date               | 2026-02-18 17:28:50.025614+00:00 |
| CPU                | [AMD Ryzen Threadripper PRO 7955WX 16-Cores](#cpu-info) |
| Run by             | [@qpbenchmark-user](https://github.com/qpbenchmark-user/) |

Benchmark reports are copious as we aim to document comparison factors as much as possible. You can also [jump to results](#results-by-settings) directly.

## Contents

* [Description](#description)
* [Solvers](#solvers)
* [Results by settings](#results-by-settings)
    * [Default settings](#default-settings)
    * [High accuracy settings](#high-accuracy-settings)
    * [Low accuracy settings](#low-accuracy-settings)
    * [Mid accuracy settings](#mid-accuracy-settings)
* [Results by metric](#results-by-metric)
    * [Success rate](#success-rate)
    * [Computation time](#computation-time)
    * [Optimality conditions](#optimality-conditions)
        * [Primal residual](#primal-residual)
        * [Dual residual](#dual-residual)
        * [Duality gap](#duality-gap)
* [Settings](#settings)
* [Known limitations](#known-limitations)
* [CPU info](#cpu-info)

## Description

Standard set of problems designed to be difficult.

## Solvers

| solver   | version               |
|:---------|:----------------------|
| clarabel | 0.11.1                |
| cvxopt   | 1.3.2                 |
| gurobi   | 13.0.1 (size-limited) |
| highs    | 1.13.1                |
| kvxopt   | 1.3.2.4               |
| piqp     | 0.6.2                 |
| proxqp   | 0.7.2                 |
| qpalm    | 1.2.6                 |
| scs      | 3.2.11                |

All solvers were called via [qpsolvers](https://github.com/qpsolvers/qpsolvers) v4.8.2.

## Results by settings

### Default settings

Solvers are compared over the whole test set by [shifted geometric mean](https://github.com/qpsolvers/qpbenchmark#shifted-geometric-mean) (shm). Lower is better, 1.0 is the best.

|          |   [Success rate](#success-rate) (%) |   [Runtime](#computation-time) (shm) |   [Primal residual](#primal-residual) (shm) |   [Dual residual](#dual-residual) (shm) |   [Duality gap](#duality-gap) (shm) |
|:---------|------------------------------------:|-------------------------------------:|--------------------------------------------:|----------------------------------------:|------------------------------------:|
| clarabel |                                89.1 |                                  4.3 |                                        10.9 |                                    11.1 |                                 2.3 |
| cvxopt   |                                52.2 |                                 59.7 |                                        54.5 |                                    54.9 |                                 3.4 |
| gurobi   |                                26.1 |                                250.5 |                                       104.5 |                                   105.5 |                                 1.3 |
| highs    |                                65.2 |                                 21.2 |                                        31.0 |                                    31.4 |                                 8.7 |
| kvxopt   |                                53.6 |                                 61.4 |                                        52.4 |                                    52.9 |                                 3.4 |
| piqp     |                                95.7 |                                  1.0 |                                         1.0 |                                     1.0 |                                 1.0 |
| proxqp   |                                72.5 |                                 34.9 |                                        33.0 |                                    33.3 |                                 1.6 |
| qpalm    |                                55.1 |                                  2.4 |                                        96.8 |                                    70.1 |                                65.8 |
| scs      |                                62.3 |                                  8.6 |                                       385.5 |                                    70.4 |                                19.1 |

### High accuracy settings

Solvers are compared over the whole test set by [shifted geometric mean](https://github.com/qpsolvers/qpbenchmark#shifted-geometric-mean) (shm). Lower is better, 1.0 is the best.

|          |   [Success rate](#success-rate) (%) |   [Runtime](#computation-time) (shm) |   [Primal residual](#primal-residual) (shm) |   [Dual residual](#dual-residual) (shm) |   [Duality gap](#duality-gap) (shm) |
|:---------|------------------------------------:|-------------------------------------:|--------------------------------------------:|----------------------------------------:|------------------------------------:|
| clarabel |                                62.3 |                                  1.3 |                                         1.5 |                                  5889.1 |                             11343.2 |
| cvxopt   |                                 4.3 |                                 10.8 |                                   4157465.9 |                                   304.8 |                        1597535653.3 |
| gurobi   |                                 8.0 |                                 35.4 |                                        11.0 |                                   219.2 |                              3914.1 |
| highs    |                                 0.0 |                                  4.6 |                                       253.2 |                               4367030.3 |                        6448485097.4 |
| kvxopt   |                                 4.3 |                                 10.9 |                                   4356218.5 |                                   304.8 |                        1597535670.3 |
| piqp     |                                77.5 |                                  1.0 |                                         1.0 |                                     1.0 |                              1332.2 |
| proxqp   |                                55.1 |                                  8.1 |                                         3.2 |                                     2.2 |                                38.6 |
| qpalm    |                                28.3 |                                  6.3 |                                         4.0 |                                     1.9 |                           1342717.1 |
| scs      |                                42.8 |                                 15.1 |                                         4.6 |                                     2.5 |                                 1.0 |

### Low accuracy settings

Solvers are compared over the whole test set by [shifted geometric mean](https://github.com/qpsolvers/qpbenchmark#shifted-geometric-mean) (shm). Lower is better, 1.0 is the best.

|          |   [Success rate](#success-rate) (%) |   [Runtime](#computation-time) (shm) |   [Primal residual](#primal-residual) (shm) |   [Dual residual](#dual-residual) (shm) |   [Duality gap](#duality-gap) (shm) |
|:---------|------------------------------------:|-------------------------------------:|--------------------------------------------:|----------------------------------------:|------------------------------------:|
| clarabel |                                89.1 |                                  1.8 |                                         1.6 |                                   281.9 |                                 2.0 |
| cvxopt   |                                42.0 |                                 39.7 |                                         4.8 |                                     4.7 |                              4738.3 |
| gurobi   |                                26.1 |                                194.3 |                                         3.8 |                                     5.9 |                                 2.2 |
| highs    |                                41.3 |                                 13.3 |                                         1.0 |                                     9.0 |                             14465.5 |
| kvxopt   |                                42.8 |                                 40.8 |                                         4.9 |                                     4.5 |                              5018.9 |
| piqp     |                                95.7 |                                  1.0 |                                         3.0 |                                     1.0 |                                 1.0 |
| proxqp   |                                70.3 |                                 25.6 |                                         1.5 |                                     2.1 |                                14.2 |
| qpalm    |                                30.4 |                                  2.4 |                                         1.7 |                                     1.0 |                             12870.0 |
| scs      |                                73.2 |                                 16.9 |                                        32.3 |                                     3.0 |                                 1.1 |

### Mid accuracy settings

Solvers are compared over the whole test set by [shifted geometric mean](https://github.com/qpsolvers/qpbenchmark#shifted-geometric-mean) (shm). Lower is better, 1.0 is the best.

|          |   [Success rate](#success-rate) (%) |   [Runtime](#computation-time) (shm) |   [Primal residual](#primal-residual) (shm) |   [Dual residual](#dual-residual) (shm) |   [Duality gap](#duality-gap) (shm) |
|:---------|------------------------------------:|-------------------------------------:|--------------------------------------------:|----------------------------------------:|------------------------------------:|
| clarabel |                                87.0 |                                  1.2 |                                         1.2 |                                   120.8 |                                16.7 |
| cvxopt   |                                23.9 |                                 13.6 |                                      8098.4 |                                    21.8 |                           3179606.1 |
| gurobi   |                                19.6 |                                 63.9 |                                        10.1 |                                     5.9 |                                 7.0 |
| highs    |                                19.6 |                                  5.2 |                                         3.6 |                                  8043.1 |                          10106196.6 |
| kvxopt   |                                24.6 |                                 14.0 |                                      8485.0 |                                    21.6 |                           3375367.9 |
| piqp     |                                92.0 |                                  1.0 |                                         1.0 |                                     1.0 |                                 2.5 |
| proxqp   |                                65.9 |                                 11.7 |                                         5.1 |                                     2.6 |                                 1.0 |
| qpalm    |                                30.4 |                                  1.4 |                                         4.6 |                                     1.4 |                           1710247.3 |
| scs      |                                59.4 |                                 12.2 |                                         8.6 |                                     3.3 |                                 1.1 |

## Results by metric

### Success rate

Precentage of problems each solver is able to solve:

|          |   default |   high_accuracy |   low_accuracy |   mid_accuracy |
|:---------|----------:|----------------:|---------------:|---------------:|
| clarabel |        89 |              62 |             89 |             87 |
| cvxopt   |        52 |               4 |             42 |             24 |
| gurobi   |        26 |               8 |             26 |             20 |
| highs    |        65 |               0 |             41 |             20 |
| kvxopt   |        54 |               4 |             43 |             25 |
| piqp     |        96 |              78 |             96 |             92 |
| proxqp   |        72 |              55 |             70 |             66 |
| qpalm    |        55 |              28 |             30 |             30 |
| scs      |        62 |              43 |             73 |             59 |

Rows are [solvers](#solvers) and columns are [settings](#settings). We consider that a solver successfully solved a problem when (1) it returned with a success status and (2) its solution satisfies optimality conditions within [tolerance](#settings). The second table below summarizes the frequency at which solvers return success (1) and the corresponding solution did indeed pass tolerance checks.

Percentage of problems where "solved" return codes are correct:

|          |   default |   high_accuracy |   low_accuracy |   mid_accuracy |
|:---------|----------:|----------------:|---------------:|---------------:|
| clarabel |        97 |              78 |             93 |             96 |
| cvxopt   |        91 |              49 |             78 |             61 |
| gurobi   |       100 |              82 |            100 |             93 |
| highs    |        88 |              30 |             61 |             42 |
| kvxopt   |        91 |              49 |             77 |             59 |
| piqp     |        96 |              90 |             97 |             99 |
| proxqp   |        96 |              95 |             96 |            100 |
| qpalm    |        57 |              67 |             34 |             38 |
| scs      |        74 |              97 |             97 |             98 |

### Computation time

We compare solver computation times over the whole test set using the shifted geometric mean. Intuitively, a solver with a shifted-geometric-mean runtime of Y is Y times slower than the best solver over the test set. See [Metrics](https://github.com/qpsolvers/qpbenchmark#metrics) for details.

Shifted geometric mean of solver computation times (1.0 is the best):

|          |   default |   high_accuracy |   low_accuracy |   mid_accuracy |
|:---------|----------:|----------------:|---------------:|---------------:|
| clarabel |       4.3 |             1.3 |            1.8 |            1.2 |
| cvxopt   |      59.7 |            10.8 |           39.7 |           13.6 |
| gurobi   |     250.5 |            35.4 |          194.3 |           63.9 |
| highs    |      21.2 |             4.6 |           13.3 |            5.2 |
| kvxopt   |      61.4 |            10.9 |           40.8 |           14.0 |
| piqp     |       1.0 |             1.0 |            1.0 |            1.0 |
| proxqp   |      34.9 |             8.1 |           25.6 |           11.7 |
| qpalm    |       2.4 |             6.3 |            2.4 |            1.4 |
| scs      |       8.6 |            15.1 |           16.9 |           12.2 |

Rows are solvers and columns are solver settings. The shift is $sh = 10$. As in the OSQP and ProxQP benchmarks, we assume a solver's run time is at the [time limit](#settings) when it fails to solve a problem.

### Optimality conditions

#### Primal residual

The primal residual measures the maximum (equality and inequality) constraint violation in the solution returned by a solver. We use the shifted geometric mean to compare solver primal residuals over the whole test set. Intuitively, a solver with a shifted-geometric-mean primal residual of Y is Y times less precise on constraints than the best solver over the test set. See [Metrics](https://github.com/qpsolvers/qpbenchmark#metrics) for details.

Shifted geometric means of primal residuals (1.0 is the best):

|          |   default |   high_accuracy |   low_accuracy |   mid_accuracy |
|:---------|----------:|----------------:|---------------:|---------------:|
| clarabel |      10.9 |             1.5 |            1.6 |            1.2 |
| cvxopt   |      54.5 |       4157465.9 |            4.8 |         8098.4 |
| gurobi   |     104.5 |            11.0 |            3.8 |           10.1 |
| highs    |      31.0 |           253.2 |            1.0 |            3.6 |
| kvxopt   |      52.4 |       4356218.5 |            4.9 |         8485.0 |
| piqp     |       1.0 |             1.0 |            3.0 |            1.0 |
| proxqp   |      33.0 |             3.2 |            1.5 |            5.1 |
| qpalm    |      96.8 |             4.0 |            1.7 |            4.6 |
| scs      |     385.5 |             4.6 |           32.3 |            8.6 |

Rows are solvers and columns are solver settings. The shift is $sh = 10$. A solver that fails to find a solution receives a primal residual equal to the full [primal tolerance](#settings).

#### Dual residual

The dual residual measures the maximum violation of the dual feasibility condition in the solution returned by a solver. We use the shifted geometric mean to compare solver dual residuals over the whole test set. Intuitively, a solver with a shifted-geometric-mean dual residual of Y is Y times less precise on the dual feasibility condition than the best solver over the test set. See [Metrics](https://github.com/qpsolvers/qpbenchmark#metrics) for details.

Shifted geometric means of dual residuals (1.0 is the best):

|          |   default |   high_accuracy |   low_accuracy |   mid_accuracy |
|:---------|----------:|----------------:|---------------:|---------------:|
| clarabel |      11.1 |          5889.1 |          281.9 |          120.8 |
| cvxopt   |      54.9 |           304.8 |            4.7 |           21.8 |
| gurobi   |     105.5 |           219.2 |            5.9 |            5.9 |
| highs    |      31.4 |       4367030.3 |            9.0 |         8043.1 |
| kvxopt   |      52.9 |           304.8 |            4.5 |           21.6 |
| piqp     |       1.0 |             1.0 |            1.0 |            1.0 |
| proxqp   |      33.3 |             2.2 |            2.1 |            2.6 |
| qpalm    |      70.1 |             1.9 |            1.0 |            1.4 |
| scs      |      70.4 |             2.5 |            3.0 |            3.3 |

Rows are solvers and columns are solver settings. The shift is $sh = 10$. A solver that fails to find a solution receives a dual residual equal to the full [dual tolerance](#settings).

#### Duality gap

The duality gap measures the consistency of the primal and dual solutions returned by a solver. A duality gap close to zero ensures that the complementarity slackness optimality condition is satisfied. We use the shifted geometric mean to compare solver duality gaps over the whole test set. Intuitively, a solver with a shifted-geometric-mean duality gap of Y is Y times less precise on the complementarity slackness condition than the best solver over the test set. See [Metrics](https://github.com/qpsolvers/qpbenchmark#metrics) for details.

Shifted geometric means of duality gaps (1.0 is the best):

|          |   default |   high_accuracy |   low_accuracy |   mid_accuracy |
|:---------|----------:|----------------:|---------------:|---------------:|
| clarabel |       2.3 |         11343.2 |            2.0 |           16.7 |
| cvxopt   |       3.4 |    1597535653.3 |         4738.3 |      3179606.1 |
| gurobi   |       1.3 |          3914.1 |            2.2 |            7.0 |
| highs    |       8.7 |    6448485097.4 |        14465.5 |     10106196.6 |
| kvxopt   |       3.4 |    1597535670.3 |         5018.9 |      3375367.9 |
| piqp     |       1.0 |          1332.2 |            1.0 |            2.5 |
| proxqp   |       1.6 |            38.6 |           14.2 |            1.0 |
| qpalm    |      65.8 |       1342717.1 |        12870.0 |      1710247.3 |
| scs      |      19.1 |             1.0 |            1.1 |            1.1 |

Rows are solvers and columns are solver settings. The shift is $sh = 10$. A solver that fails to find a solution receives a duality gap equal to the full [gap tolerance](#settings).

## Settings

There are 4 settings: *default*, *high_accuracy*, *low_accuracy* and *mid_accuracy*. They validate solutions using the following tolerances:

| tolerance   |   default |   high_accuracy |   low_accuracy |   mid_accuracy |
|:------------|----------:|----------------:|---------------:|---------------:|
| ``dual``    |         1 |           1e-09 |          0.001 |          1e-06 |
| ``gap``     |         1 |           1e-09 |          0.001 |          1e-06 |
| ``primal``  |         1 |           1e-09 |          0.001 |          1e-06 |
| ``runtime`` |      1000 |        1000     |       1000     |       1000     |

Solvers for each settings are configured as follows:

| solver   | parameter                        | default   |   high_accuracy |   low_accuracy |   mid_accuracy |
|:---------|:---------------------------------|:----------|----------------:|---------------:|---------------:|
| clarabel | ``max_threads``                  | 1         |           1     |          1     |          1     |
| clarabel | ``tol_feas``                     | -         |           1e-09 |          0.001 |          1e-06 |
| clarabel | ``tol_gap_abs``                  | -         |           1e-09 |          0.001 |          1e-06 |
| clarabel | ``tol_gap_rel``                  | -         |           0     |          0     |          0     |
| cvxopt   | ``feastol``                      | -         |           1e-09 |          0.001 |          1e-06 |
| gurobi   | ``FeasibilityTol``               | -         |           1e-09 |          0.001 |          1e-06 |
| gurobi   | ``OptimalityTol``                | -         |           1e-09 |          0.001 |          1e-06 |
| gurobi   | ``Threads``                      | 1         |           1     |          1     |          1     |
| gurobi   | ``TimeLimit``                    | 1000.0    |        1000     |       1000     |       1000     |
| highs    | ``dual_feasibility_tolerance``   | -         |           1e-09 |          0.001 |          1e-06 |
| highs    | ``primal_feasibility_tolerance`` | -         |           1e-09 |          0.001 |          1e-06 |
| highs    | ``threads``                      | 1         |           1     |          1     |          1     |
| highs    | ``time_limit``                   | 1000.0    |        1000     |       1000     |       1000     |
| kvxopt   | ``feastol``                      | -         |           1e-09 |          0.001 |          1e-06 |
| piqp     | ``check_duality_gap``            | -         |           1     |          1     |          1     |
| piqp     | ``eps_abs``                      | -         |           1e-09 |          0.001 |          1e-06 |
| piqp     | ``eps_duality_gap_abs``          | -         |           1e-09 |          0.001 |          1e-06 |
| piqp     | ``eps_duality_gap_rel``          | -         |           0     |          0     |          0     |
| piqp     | ``eps_rel``                      | -         |           0     |          0     |          0     |
| proxqp   | ``check_duality_gap``            | -         |           1     |          1     |          1     |
| proxqp   | ``eps_abs``                      | -         |           1e-09 |          0.001 |          1e-06 |
| proxqp   | ``eps_duality_gap_abs``          | -         |           1e-09 |          0.001 |          1e-06 |
| proxqp   | ``eps_duality_gap_rel``          | -         |           0     |          0     |          0     |
| proxqp   | ``eps_rel``                      | -         |           0     |          0     |          0     |
| qpalm    | ``eps_abs``                      | -         |           1e-09 |          0.001 |          1e-06 |
| qpalm    | ``eps_rel``                      | -         |           0     |          0     |          0     |
| qpalm    | ``time_limit``                   | 1000.0    |        1000     |       1000     |       1000     |
| scs      | ``eps_abs``                      | -         |           1e-09 |          0.001 |          1e-06 |
| scs      | ``eps_rel``                      | -         |           0     |          0     |          0     |
| scs      | ``time_limit_secs``              | 1000.0    |        1000     |       1000     |       1000     |

## Known limitations

The following [issues](https://github.com/qpsolvers/qpbenchmark/issues) have been identified as impacting the fairness of this benchmark. Keep them in mind when drawing conclusions from the results.

- [#60](https://github.com/qpsolvers/qpbenchmark/issues/60): Conversion to SOCP limits performance of ECOS
- [#88](https://github.com/qpsolvers/qpbenchmark/issues/88): CPU thermal throttling

## CPU info

| Property | Value |
|----------|-------|
| `arch` | X86_64 |
| `arch_string_raw` | x86_64 |
| `bits` | 64 |
| `brand_raw` | AMD Ryzen Threadripper PRO 7955WX 16-Cores |
| `count` | 32 |
| `family` | 25 |
| `flags` | `3dnow`, `3dnowprefetch`, `abm`, `adx`, `aes`, `apic`, `arat`, `avx`, `avx2`, `avx512_bf16`, `avx512_bitalg`, `avx512_vbmi2`, `avx512_vnni`, `avx512_vpopcntdq`, `avx512bitalg`, `avx512bw`, `avx512cd`, `avx512dq`, `avx512f`, `avx512ifma`, `avx512vbmi`, `avx512vbmi2`, `avx512vl`, `avx512vnni`, `avx512vpopcntdq`, `bmi1`, `bmi2`, `clflush`, `clflushopt`, `clwb`, `clzero`, `cmov`, `cmp_legacy`, `constant_tsc`, `cpuid`, `cr8_legacy`, `cx16`, `cx8`, `de`, `decodeassists`, `erms`, `extd_apicid`, `f16c`, `flushbyasid`, `fma`, `fpu`, `fsgsbase`, `fsrm`, `fxsr`, `fxsr_opt`, `gfni`, `ht`, `hypervisor`, `ibpb`, `ibrs`, `invpcid`, `lahf_lm`, `lm`, `mca`, `mce`, `misalignsse`, `mmx`, `mmxext`, `movbe`, `msr`, `mtrr`, `nonstop_tsc`, `nopl`, `npt`, `nrip_save`, `nx`, `osvw`, `osxsave`, `pae`, `pat`, `pausefilter`, `pcid`, `pclmulqdq`, `pdpe1gb`, `perfctr_core`, `pfthreshold`, `pge`, `pni`, `popcnt`, `pse`, `pse36`, `rdpid`, `rdrand`, `rdrnd`, `rdseed`, `rdtscp`, `rep_good`, `sep`, `sha`, `sha_ni`, `smap`, `smep`, `ssbd`, `sse`, `sse2`, `sse4_1`, `sse4_2`, `sse4a`, `ssse3`, `stibp`, `svm`, `syscall`, `topoext`, `tsc`, `tsc_known_freq`, `tsc_reliable`, `tsc_scale`, `umip`, `v_vmsave_vmload`, `vaes`, `vmcb_clean`, `vme`, `vmmcall`, `vpclmulqdq`, `xgetbv1`, `xsave`, `xsavec`, `xsaveerptr`, `xsaveopt`, `xsaves` |
| `l1_data_cache_size` | 524288 |
| `l1_instruction_cache_size` | 524288 |
| `l2_cache_associativity` | 6 |
| `l2_cache_line_size` | 1024 |
| `l2_cache_size` | 16777216 |
| `l3_cache_size` | 1048576 |
| `model` | 24 |
| `python_version` | 3.12.12.final.0 (64 bit) |
| `stepping` | 1 |
| `vendor_id_raw` | AuthenticAMD |

