## UVM Removal:  interface changes and deprecation  FY21
* [**2021 TUG Talk:  Using Tpetra without CUDA UVM**](2021_TUG_Tpetra.pdf) (November 30, 2021)
* [Tpetra MultiVector and BlockMultiVector](Tpetra_Multivector_NoUVM.pdf) (revised March 23, 2021)
* [Tpetra CrsMatrix and CrsGraph](Tpetra_CRS_NoUVM.pdf) (revised November 23, 2021)
* [Building without UVM](https://github.com/trilinos/Trilinos/wiki/Build-without-UVM)

## Interface changes and Deprecation FY20
* [Changes to template parameters](Deprecation1)  
* [Removal of DynamicProfile construction for CrsGraph and CrsMatrix](Deprecation2)  
* [**Trilinos v12 Deprecated Code Document**](Trilinos_v12_code_deprecation.pdf)

## Performance
* [Tpetra vs Epetra](https://github.com/trilinos/Trilinos/wiki/Tpetra-vs-Epetra)
* Tpetra performance testing  
  - [Vortex](https://jenkins-son.sandia.gov/view/Trilinos/job/Trilinos-atdm-ats2-cuda-perf-mirror/performanceReports/)
  - [Vortex CUDA_LAUNCH_BLOCKING=0](https://jenkins-son.sandia.gov/view/Trilinos/job/Trilinos-atdm-ats2-cuda-no-launch-blocking-perf-mirror/performanceReports/)
  - [Vanguard](https://jenkins-son.sandia.gov/view/Trilinos/job/Trilinos-atdm-van1-tx2-serial-perf-mirror/performanceReports/?path=root&page=1)
  - [Eclipse](https://jenkins-son.sandia.gov/view/Trilinos/job/Trilinos-atdm-cts1-serial-perf-mirror/performanceReports/)

## Tpetra Development Plans
[FY18](Tpetra-FY18-Plan)

## Benchmarks  
* [Finite Element Assembly](Finite-Element-Assembly-Benchmark)  
* [Block CRS Matrix](BlockCRS-Benchmark)  
* [MueLu Setup](MueLu-Benchmark)  
* [ConjugateGradient](Conjugate-Gradient-Benchmark)  
* [Import/Export](Import-Benchmark)  
* [Overlap](Overlap-Benchmark) 

## Documentation
* [How do I add a feature to Tpetra that should not be enabled by default?](https://github.com/trilinos/Trilinos/wiki/How-do-I-add-a-feature-to-Tpetra-that-should-not-be-enabled-by-default%3F)
* [Using the Tpetra multi-platform test script](Tpetra-test-script)
* [Getting an upper bound on the number of entries per row of a CrsGraph or CrsMatrix resulting from an Export](Tpetra-row-count-post-Export)
* [CUDA UVM transfer profiling using Caliper](https://github.com/trilinos/Trilinos/wiki/Profiling-CUDA-UVM-host-device-memory-transfers-using-Caliper)

 
