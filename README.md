# Step 1 (required): Unzip the entire archive

**Do this before anything else.** Everything in this replication package is inside **_Code Review of Build Specifications.zip_**. Extract the **whole** archive, not individual files or folders, and keep the folder structure exactly as it is. The scripts and notebooks in the sections below expect to find each other at their original relative paths, so a partial extraction will break them.

- **Windows (File Explorer):** right-click the zip file, choose **Extract All...**, and pick a destination folder.
- **Windows (PowerShell):**

  ```
  > Expand-Archive -Path "Code Review of Build Specifications.zip" -DestinationPath .
  ```

- **macOS / Linux (Bash):**

  ```
  > unzip "Code Review of Build Specifications.zip"
  ```

Run every command in the rest of this document from inside the extracted folder. Do not run anything from within the zip preview window.

# How to use this document?

This replication package enables replication of the study "Code Review of Build Specifications: Prevalence, Purposes, Patterns, and Percentions", accepted to ICSE2023, in two ways:

- Evaluation of the artifacts:

  - To reproduce results from the quantitative analysis (**RQ1**), follow the instructions in section [0. Dockerized Quantitative Analysis](#0-dockerized-quantitative-analysis).
    In practice, this is an easy way to run the [3. Quantitative Analysis](#3-quantitative-analysis) by skipping the data collection ([1. Data Collection](#1-data-collection)) and data cleaning ([2. Data Cleaning](#2-data-cleaning)) steps and using a ready-to-use environment in a Docker container.

  - All labelled code review comments from the qualitative analysis (**RQ2** and **RQ3**) are included in section [4. Qualitative Analysis](#4-qualitative-analysis). The file containts **Tables IV and V** from the paper with more details.

  - The interview (**RQ4**) protocol is included in section [5. Interviews](#5-interviews), however, the transcibed interviews are not provided due to confidentiality concerns.

- Replication of the study in subsequent research:

  > **_NOTE:_** This is not required for artifact evaluation. It is provided to facilitate future reuse and repurposing of the replication package and is equivalent to running the same analysis in the evaluation of the artifacts in users' customized environments.

  - To do this, follow the instructions from section [1. Data Collection](#1-data-collection) to section [5. Interviews](#5-interviews) in the listed order.

# Replication package guide

> **_NOTE:_** All sections below assume you have already completed [Step 1 (required): Unzip the entire archive](#step-1-required-unzip-the-entire-archive).

0. [Dockerized Quantitative Analysis](#0-dockerized-quantitative-analysis)
1. [Data Collection](#1-data-collection)
2. [Data Cleaning](#2-data-cleaning)
3. [Quantitative Analysis](#3-quantitative-analysis)
4. [Qualitative Analysis](#4-qualitative-analysis)
5. [Interviews](#5-interviews)

## 0. Dockerized Quantitative Analysis

The content of this folder is a dockerized version of the quantitative analysis for easy evaulation of the artifacts.

> **_NOTE:_** We have included the outputs in [3. Quantitative Analysis](#3-quantitative-analysis) for verification of our results.

0. **To prepare your environment**, make sure go through the installation steps from the _INSTALL.md_ file under **_Installation > Evaluation of the artifacts_**.

1. In your Bash command line and under the same directory, run the following commands to generate the content of **Table II** of the paper and the input data for subsequent steps:

   ```
   > mountpoint=`pwd`
   > docker run -it -v "$mountpoint:/analysis/" --rm --entrypoint bash mattienejati/cr4bss-pppp:latest -c 'python3 ./scripts/analysis_and_prep_for_R.py'
   ```

   > **_NOTE:_** Depending on your machine's resources, this step might take up to an hour.
   > The output of this step is provided in the [3.1. analysis_and_prep_for_R.ipynb](#31-analysis_and_prep_for_ripynb) section.
   > You can copy the **_outputs/basic_statistics_data/_** and **_outputs/statistical_significance_data/_** folders from section [3. Quantitative Analysis](#3-quantitative-analysis) into a folder named **_outputs/_** in this directory and skip this step.

   The output of the script is two folders, **_basic_statistics_data/_** and **_statistical_significance_data/_**, which will be stroed in an **_outputs/_** folder under your selected **WORKING_DIRECTORY**.

   - The content of the **_outputs/basic_statistics_data/_** folder is the detailed results considering each or both projects over all changes as well as discussed changes, i.e., changes with comments.
     The **_outputs/basic_statistics_data/_** folder is also the input for the **_analyzer_odds_ratio.R_** script.

     > **_NOTE:_** **Table II** is compiled with content of the **_both_all_results.csv_** file (considering _both_ projects and _all_ changes as opposed to _discussed_ changes).

   - The **_outputs/statistical_significance_data/_** folder is the input for the **_analyzer_statistical_significance.R_** script.

2. In your Bash command line and under the same directory, run the following commands to generate the content of **Table III** of the paper:

   ```
   > mountpoint=`pwd`
   > docker run -it -v "$mountpoint:/analysis/" --rm --entrypoint bash mattienejati/cr4bss-pppp:latest -c 'Rscript ./scripts/analyzer_odds_ratio.R'
   ```

   The output is the **_outputs/R_odds_ratio_analysis_output.txt_** file.

   > **_NOTE:_** The content of the **_outputs/R_odds_ratio_analysis_output.txt_** file is used to compile **Table III** of the paper.

3. In your Bash command line and under the same directory, run the following commands to generate the statistical significance analysis results presented in **Section IV.A.** of the paper:

   ```
   > mountpoint=`pwd`
   > docker run -it -v "$mountpoint:/analysis/" --rm --entrypoint bash mattienejati/cr4bss-pppp:latest -c 'Rscript ./scripts/analyzer_statistical_significance.R'
   ```

   The output is the **_outputs/R_statistical_significance_analysis_output.txt_** file.

   > **_NOTE:_** The content of the **_outputs/R_statistical_significance_analysis_output.txt_** file is presented in **Section IV.A.** of the paper.

## 1. Data Collection

The **_PyGer.ipynb_** notebook.
This notebook contains the script that scrapes data from the communities' gerrit instance.
To run this:

1. Open the notebook and run cells sequentially, following the intructions in the notebook to collect the data.

   > **_NOTE:_** Make sure to initialize the values of the variables under **_Initilize the process > Variables_**, especially the _WORKING_DIRECTORY_ variable (otherwise, it will be set to the location of the **_PyGer.ipynb_** file).

The collected data will be stored in a **_data/_** folder under your selected **_WORKING_DIRECTORY_**.
If the process is interupted and the _RESET_ variable is set to _False_, the scripts continues collecting details of the changes and appends the results to the previously collected data.

> **_NOTE:_** The code might require minor modifications based on the current configurations of the Gerrit instance of the project on the server side, e.g., if the _no_limit_ option is not longer supported, you might need to paginate to get the list of changes.

## 2. Data Cleaning

This folder contains the **_data_cleaning.ipynb_** notebook.
This notebook takes the **_{WORKING_DIRECTORY}/data/_** folder (the output of the data collection step) as input and cleans the data based on project-specific heauristics.
The script also tags the files with file types (production/test/build).
To run this:

0. Install [JupyterLab](https://jupyter.org/) and open the notebook.

   > **_NOTE:_** You may choose to open the notebook using your preferred IDE that supports _.ipynb_ files.

1. Place the _data/_ folder (output of the data collection step) under your desired _WORKING_DIRECTORY_.

   > **_NOTE:_** _WORKING_DIRECTORY_ must be set in the script as described in the following.

2. Run cells sequentially, following the intructions in the notebook to collect the data.

   > **_NOTE:_** Make sure to initialize the values of the variables under **_Initilize the process > Variables_**, especially the _WORKING_DIRECTORY_ variable (otherwise, it will be set to the location of the **_data_cleaning.ipynb_** file).

   > **_NOTE:_** Modify the helper functions as instructed in the notebook to follow project-specific heauristics.

The cleaned data will be stroed in a folder under your selected **_{WORKING_DIRECTORY}/cleaned_data/_**.

> **_NOTE:_** The _./Bot Accounts/\*\_bots.csv_ files contain lists of the detected bots for each community. We detect these bots by inspecting the list of accounts through applying regular expressions that only match non-user accounts for each project. These files will be stored in the _cleaned_data/_ folder.

## 3. Quantitative Analysis

This folder contains the **_analysis_and_prep_for_R.ipynb_** notebook, as well as **_analyzer_odds_ratio.R_** and **_analyzer_statistical_significance.R_** R scripts.

> **_NOTE:_** The outputs are already included for easy verification of the results.

To run each of the scripts, refer to the following sections:

- [3.1. analysis_and_prep_for_R.ipynb](#31-analysis_and_prep_for_ripynb)
- [3.2. analyzer_odds_ratio.R](#32-analyzer_odds_ratior)
- [3.3. analyzer_statistical_significance.R](#33-analyzer_statistical_significancer)

### 3.1. analysis_and_prep_for_R.ipynb

The **_analysis_and_prep_for_R.ipynb_** notebook takes the **_{WORKING_DIRECTORY}/cleaned_data/_** folder (the output of the data cleaning step) as input and produces two folders, **_basic_statistics_data/_** and **_statistical_significance_data/_**, both stored in a folder named **_outputs/_**.
To run this:

1. Place the _cleaned_data/_ folder (output of the data cleaning step) under your desired _WORKING_DIRECTORY_.

   > **_NOTE:_** _WORKING_DIRECTORY_ must be set in the script as described in the following.

2. Run cells sequentially, following the intructions in the notebook to collect the data.

   > **_NOTE:_** Make sure to initialize the values of the variables under **_Initilize the process > Variables_**, especially the _WORKING_DIRECTORY_ variable (otherwise, it will be set to the location of the **_analysis_and_prep_for_R.ipynb_** file).

The output of the script is two folders, **_basic_statistics_data/_** and **_statistical_significance_data/_**, which will be stroed in an **_outputs/_** folder under your selected **WORKING_DIRECTORY**.

- The content of the **_outputs/basic_statistics_data/_** folder is the detailed results considering each or both projects over all changes as well as discussed changes, i.e., changes with comments.
  The **_outputs/basic_statistics_data/_** folder is also the input for the **_analyzer_odds_ratio.R_** script.

  > **_NOTE:_** **Table II** is compiled with content of the **_both_all_results.csv_** file (considering _both_ projects and _all_ changes as opposed to _discussed_ changes).

- The **_outputs/statistical_significance_data/_** folder is the input for the **_analyzer_statistical_significance.R_** script.

### 3.2. analyzer_odds_ratio.R

The **_analyzer_odds_ratio.R_** script takes the **_both_all_results.csv_** file in the **_outputs/basic_statistics_data/_** folder as input and produces the **_outputs/R_odds_ratio_analysis_output.txt_** file.
To run this:

0. Install [**R version 4.2.1 (2022-06-23)**](https://www.r-project.org/). Then, install the _funr_ and _questionr_ packages by running the following commands in your Bash command line:

   ```
       > Rscript -e 'install.packages("funr", repos="http://cran.us.r-project.org")'
       > Rscript -e 'install.packages("questionr", repos="http://cran.us.r-project.org")'
   ```

1. Place the **_outputs/_** folder (containing the **_basic_statistics_data/_** folder) under the directory in which the **_analyzer_odds_ratio.R_** script is located.

   > **_NOTE:_** If you prefer to store the input and output of this script in another direcotry, use the _setwd()_ method on top of the script to select your preferred location.

2. In your Bash command line, cd to the directory where the **_analyzer_odds_ratio.R_** is located and run the following command to run the script:

   ```
       > Rscript analyzer_odds_ratio.R
   ```

The output is the **_outputs/R_odds_ratio_analysis_output.txt_** file.

> **_NOTE:_** The content of the **_outputs/R_odds_ratio_analysis_output.txt_** file is used to compile **Table III** of the paper.

### 3.3. analyzer_statistical_significance.R

The **_analyzer_statistical_significance.R_** script takes the **_outputs/statistical_significance_data/_** folder as input and produces the **_outputs/R_statistical_significance_analysis_output.txt_** file.
To run this:

0. Install [**R version 4.2.1 (2022-06-23)**](https://www.r-project.org/). Then, install the _funr_ and _effsize_ packages by running the following commands in your Bash command line:

   ```
       > Rscript -e 'install.packages("funr", repos="http://cran.us.r-project.org")'
       > Rscript -e 'install.packages("effsize", repos="http://cran.us.r-project.org")'
   ```

1. Place the **_outputs/_** folder (containing the **_statistical_significance_data/_** folder) under the directory in which the **_analyzer_statistical_significance.R_** script is located.

   > **_NOTE:_** If you prefer to store the input and output of this script in another direcotry, use the _setwd()_ method on top of the script to select your preferred location.

2. In your Bash command line, cd to the directory where the **_analyzer_statistical_significance.R_** is located and run the following command to run the script:

   ```
       > Rscript analyzer_statistical_significance.R
   ```

The output is the **_outputs/R_statistical_significance_analysis_output.txt_** file.

> **_NOTE:_** The content of the **_outputs/R_statistical_significance_analysis_output.txt_** file is presented in **Section IV.A.** of the paper.

## 4. Qualitative Analysis

This folder contains the **_data_cleaning.ipynb_** spreadsheet file.
The file presents the results in three sheets:

1. Manual Coding: contains the samples and their assigned lables.
2. Purposes: presents the content of **Table IV** from the paper in more detail (calculated based on the Manual Coding sheet).
3. Issue Patterns: presents the content of **Table V** from the paper (calculated based on the Manual Coding sheet).

## 5. Interviews

This folder contains our interview protocol.

> **_NOTE:_** For confidentiality reasons, the transcriptions of the interviews are unavailable.
