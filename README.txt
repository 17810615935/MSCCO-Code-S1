Code S1. MATLAB source code for the MSCCO manuscript

Software
  MATLAB R2025a
  The MathWorks, Inc., Natick, MA, USA
  https://www.mathworks.com

Computer used to identify the installed environment
  13th Gen Intel Core i9-13900H, 16 GB RAM, 64-bit Windows 11 Home

What is included
  CEC2017_comparison/Dim30, Dim50, Dim100
    Benchmark comparison in Section 4. Entry script: run_tol1.m
    Algorithms: GWO, PSO, SO, DBA, NDO, CCO, SBOA, BKA, MSCCO.
    Population size 30, maximum 2e4 function evaluations, 30 independent runs.
    The script evaluates F1-F30. The manuscript excludes F2 from ranks
    and statistical comparisons because that function is unstable.

  Ablation/RelativeEffectiveness/Dim30, Dim50, Dim100
    Sequential ablation in Section 4.4.1. Entry script: run_tol1.m
    CCO baseline, then
      MSCCO-I   = CCO + adaptive social migration
      MSCCO-II  = MSCCO-I + quadratic-interpolation guided search
      MSCCO-III = MSCCO-II + low-diversity-triggered update (full MSCCO)
    Same population size, evaluation budget, and run count as the benchmark.
    F2 is omitted. The script writes the w/t/l relative-effectiveness table.

  Ablation/Convergence/Dim30, Dim50, Dim100
    Convergence curves in Section 4.4.2. Entry script: run_tol1.m
    Same four algorithms as the relative-effectiveness experiment
    (CCO, MSCCO-I, MSCCO-II, MSCCO-III). The manuscript figure uses Dim=30
    and functions F1, F5, F8, F14, F15, F16, F18, F19, and F20.

  MultiUAV
    Four urban delivery scenarios in Section 5.
    Entry scripts:
      main.m          one scenario, serial comparison
      run_all.m       four scenarios
      RunMain.m       equal-FE main comparison used in the revision
      run_weights.m   16 single-UAV path-cost weight configurations (C1-C16)
    Population size 30, maximum 500 iterations in the scenario experiments.
    RunMain.m uses a parallel pool when the Parallel Computing Toolbox is
    installed; main.m and run_all.m run serially.

  input_data17
    CEC2017 shift, rotation, and shuffle data required by cec17_func.mexw64.
    One copy is supplied at the zip root. Each CEC2017 or ablation entry
    script copies this folder beside run_tol1.m on the first run.

Not included
  Previously generated result workbooks, figures, and .mat result files.
  Published numerical results are given in the article and Tables S1-S8.
