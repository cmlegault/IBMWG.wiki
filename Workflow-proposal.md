Suggested draft workflow for running scenarios.  

The file [scenario_workflow.Rmd](https://github.com/cmlegault/IBMWG/blob/master/demonstrations/gavin/scenario_workflow.Rmd) goes through a scenario implementation.  

Steps include:
1. read in the `input` list object that forms the basis for a WHAM OM.

> 
`
base_input <- get_base_input()
`

2. Reading in scenario specifications that will modify the base input settings.

Currently set up through a series of `.csv` files that contain tables for the settings. Potential downsides of this approach are that a) entries need to be made across inputs for all scenarios (i.e. even if a particular scenario has no change, there needs to be a blank column), and b) entries that are not scalars need their own files in addition to a specification setting (example shown is the time series of F, where `base-scenarios.csv` details the ID of a F vector, and `base_f_vecs.csv` contains the vectors). This 'messiness' is mitigated once the scenario setting tables are created in R through the use of list columns.  
[An alternative approach would be to specify the scenarios entirely using R code that details the list object for each scenario. This would be less user-friendly].  
Scenario specification files:  
* `base-scenarios.csv` : contains settings for the Operating Model during the base period.  
* `base_f_vecs.csv` : time series of fully selected Fishing Mortality for the base period.  
* `proj-scenarios.csv` : contains settings for the projection period, which could include how frequent assessments are conducted, and which Index-based method is to be used (possibly a separate lookup could allow for providing the different types of settings for each IBM).  

The tibble object `base_specs` then contains the combined inputs of settings changes for the base period.  
![example of base_specifications tibble](https://github.com/cmlegault/IBMWG/blob/master/demonstrations/gavin/img/base_specs.png)

3. Select some scenarios to be run   

This creates a tibble `mse_setup` for the chosen scenarios.  
![example of base_specifications tibble](https://github.com/cmlegault/IBMWG/blob/master/demonstrations/gavin/img/mse_setup1.png)

4. Modify the base input list based on the chosen scenarios. 

Adjusts the `mse_setup` object.  
![example of base_specifications tibble](https://github.com/cmlegault/IBMWG/blob/master/demonstrations/gavin/img/mse_setup2.png)

5. Create inputs for each reealization of each scenario

Creates a `mse_sim_setup` tibble that has  1 row for each realization of each scenario (unique seeds for each realization, same seeds across scenarios). 
![example of base_specifications tibble](https://github.com/cmlegault/IBMWG/blob/master/demonstrations/gavin/img/mse_sim_setup1.png). 


6. run the MSE over each row of the mse_sim_setup

uses `furrr::pmap` to perform the MSE projection of base+projection period for each row of the `mse_sim_setup`
saves last instance of wham object (which has the full history), and will save each application of the relevant index-based method
creates `mse_output` object

7. then can save the resulting object

----

following are post-processing:

8. Pull out some parts of the output object. 

9. Calculate some performance metrics for each row of the output object.  

e.g.  take out OM SSB and compare to the reference points in the wham object, 
and run `get_ssb_metrics` to calculate the SSB performance metrics.  

`mse_results` is now a tibble containing the results, and vectors of the OM SSB, and a list of SSB performance metrics (fudging using SSBlim as SSBMSY for this demo)

10. Pull out the metrics of interest and summarize them

e.g. ssb metrics in `ssb_results` object

Then can summarize across simulations by scenario, 
e.f. `ssb_summary` contains quantiles of performance metric distributions by scenario



