The ATDM Project maintains a number of builds of the Trilinos 'develop' branch on a number of different platforms used by the ATDM project.  Information about these builds can be found at the internal SNL Confluence page:

* [ATDM Builds of Trilinos](https://snl-wiki.sandia.gov/display/CoodinatedDevOpsATDM/ATDM+Builds+of+Trilinos)

The ATDM builds of Trilinos are shown on the open CDash site pages:

* [ATDM Trilinos builds summary on CDash](https://testing-dev.sandia.gov/cdash/index.php?project=Trilinos&filtercount=1&showfilters=1&field1=buildname&compare1=63&value1=-atdm-)

* [ATDM Trilinos builds failing tests on CDash](https://testing-dev.sandia.gov/cdash/queryTests.php?project=Trilinos&filtercount=3&showfilters=1&filtercombine=and&field1=groupname&compare1=62&value1=Experimental&field2=buildname&compare2=65&value2=Trilinos-atdm-&field3=status&compare3=62&value3=passed) ([filtered**](https://testing-dev.sandia.gov/cdash/queryTests.php?project=Trilinos&filtercount=10&showfilters=1&filtercombine=and&field1=groupname&compare1=62&value1=Experimental&field2=buildname&compare2=65&value2=Trilinos-atdm-&field3=status&compare3=62&value3=passed&field4=testoutput&compare4=94&value4=Error%20initializing%20RM%20connection.%20Exiting&field5=testoutput&compare5=94&value5=OPAL%20ERROR%3A%20Unreachable&field6=testoutput&compare6=96&value6=srun%3A%20error%3A%20s_p_parse_file%3A%20unable%20to%20read%20.%2Fetc%2Fslurm%2Fslurm.conf.%3A%20Permission%20denied&field7=testoutput&compare7=96&value7=cudaGetDeviceCount.*cudaErrorUnknown.*unknown%20error.*Kokkos_Cuda_Instance.cpp&field8=testoutput&compare8=96&value8=cudaMallocManaged.*cudaErrorUnknown.*unknown%20error.*Sacado_DynamicArrayTraits.hpp&field9=testoutput&compare9=94&value9=jsrun%20return%20value%3A%20255&field10=testoutput&compare10=96&value10=srun%3A%20error.*launch%20failed%3A%20Error%20configuring%20interconnect))

`**` The filtered list of non-passing tests filters out know system-related failures that are not due to bugs in Trilinos.

Information on reproducing ATDM Trilinos builds shown on CDash can be found at in the open page:

* [Local ATDM builds of Trilinos](https://github.com/trilinos/Trilinos/blob/develop/cmake/std/atdm/README.md)
