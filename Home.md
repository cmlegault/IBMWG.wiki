## Welcome to the IBMWG wiki!
The Index Based Methods Working Group is using this webpage to help guide the development of our simulation project to examine the performance of different index based methods on stock assessment data that would show a strong retrospective pattern in an age based assessment. 

### Workflow

To conduct some simulations, you first need to copy the files from the GitHub repository to your computer. The file structure is assumed within the calls, so you need to have the R code in the code directory, the input and tracking files in the settings directory, and have available an output directory to save the results. This is most easily accomplished by cloning the repository.

You'll next want to install the latest version of wham using `devtools::install_github("timjmiller/wham", dependencies=TRUE)`. Note wham has a lot of package dependencies and you'll need to install all of them. This may take a while.

Once you have the files on your computer and the latest version of wham installed, you're ready to start running simulations. In R you need to open the do_mse.R file and run the code there. This will prepare you to be able to conduct the actual simulations. Once you've run the code in do_mse.R, you are ready to conduct some simulations. To do so, you simply need to provide three arguments to the do_mse function:  
* nsim = the number of simulations you would like to run (an integer greater than zero)
* user = your initials (just for tracking purposes)
* write_to_google = TRUE or FALSE to determine whether to automatically write the output to the Google Drive, if you select FALSE you need to do so by hand  

Note that it is best _NOT_ to run the call to `do_mse()` from `do_mse.R` itself.

@gavinfay has created a `run_script.R` in the root folder of the repo that can be used to run simulations from the command line.  
There isn't a need to change the script for the user and simulation numbers, but currently this is hardwired to set `write_to_google = FALSE`.  
This can be run at the command line by typing something like:  

`$ Rscript run_script.R 10 GF`  
 
This will run 10 simulations for user "GF".  


[[note: I could use some help here with directions for how to do this]]  

[[note: I could use some help here with how to note that files are uploaded in the progress table]]  

### Under the Hood

So how did we get to the point where a single function call can conduct a number of simulations and keep us from repeating or missing runs? Teamwork! There are a series of codes that were run to set up the scenarios and control files for these simulations. 
* rseed_list created the 1000 random seeds used for the 1000 realizations in each scenario
* design_matrix created the 224 factorial scenarios (and will eventually also create all the one offs)
* setup_scenarios created the 3 rds files in the settings directory that keep track of all the scenarios that are needed and which have already been run

WHAM is the R package used as the operating model to simulate the data according to each scenario's specifications, a lot of prior work was needed using this package to define the simulations to achieve the desired Mohn's rho for SSB for each retrospective source and other settings

There are a number of files sourced by do_mse.R that allow easy definition of each scenario and calculation of desired metrics:
* base_input defines the all the basic biological and fishery characteristics used in the simulations
* change_input allows easy access to all the scenario combinations
* IBM_options sets the defaults for all the index based methods
* performance_metrics collects the summary statistics of interest (catch, SSB, and F mainly) that will be used to compare the different IBMs
* summarize_results is used after the runs are completed
* wham_mse_functions contains the code for all the index based methods
* wham_retro_functions contains the code needed to create the different sources of retrospective patterns

### File structure for this site
This section describes how to find files or place new files on the GitHub repository. If you clone the project, you should see these folders and files on your computer.

* **code**: how to run the simulations as well as all the functions needed to do so

* **demonstrations**: contains a number of sub-folders with code from working group members to demonstrate specific features of local data or simulation approaches

* **output**: where tibbles of runs will be stored, note due to the large size of the files, they are not stored on GitHub. Instead they are stored in a Google Drive folder (approximately 300 GB total).

* **plots**: all the nice figures summarizing either individual runs or comparing scenarios

* **results**: files containing performance metrics from all runs separated by base, scaa, and noretro situations. Note the raw base files are cleaned to remove duplicate runs. Two database files for each set show the filename and path as well as the scenario and simulations run to allow back tracking of specific simulations.

* **settings**: files used to define different scenarios to be run, contains biological, fishery, and uncertainty parameters that create the base period of a simulation

* **tables_figs**: just what the name suggests, uses final cleaned data

