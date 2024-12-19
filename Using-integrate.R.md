**Context**

The philosophy behind the use of `integrate.R` is that this script provides the order and documentation for each step needed to reproduce the results of the data standardisation, visualisation and reporting steps.  This script also helps with the **Set up** of the project, by loading the necessary packages needed for the project (e.g. data manipulation tools, importing, visualisation, mapping), sets the working directory for the project and creates special functions and/or parameters.  This approach streamlines the process for users to load the core functionality and not have to repeat `library()` across multiple scripts.

The main body of `integrate.R` sets out the sequence of data cleaning steps and analysis, by listing individual scripts.  By using the command `source()`, users are able to execute 100's of lines of code in a single line of code!

This wiki page provides an overview of the repository structure and `integrate.R` script for documenting the analysis steps in the workflow.  The intention is that if users from different regions utilise a similar project structure, this will facilitate collaboration and transferability of analyses and developments in code.


**Folder structure**

Upon cloning the data repository, you will notice that there is a high-level folder structure, with folders for data, code, and outputs, and a single `*.R` file (i.e. `integrate.R`).  The individual folders have a nested structure to separate different coding, analysis, and visualisation routines:

<!--![](media/workflow/workflow.jpg)-->

<p align = "center">
  <img src="media/workflow/workflow.jpg" width = "600">
</p>


This folder structure not only helps keep our data and code organised, it also reflects the **workflow** for the different steps in the project.  For example, data importation and cleaning process (i.e. `creation_code`) creates `*.rda` objects that are saved to the `data_intermediate` folder.  These data objects are then loaded into individual scripts in `analysis_code` to produce outputs (e.g. *.png) and saved to the `figures` folder.  Finally, a script in `reporting` will import `*.png` figures and other binary outputs for creating a report of results in a `*.pdf` format (for example).

While there are alternatives for setting up projects in `R`.  The philosophy of this approach is that individual, modular scripts of < 80-100 lines long are easier to proofread, troubleshoot (if there is a problem), and separate different tasks of data cleaning, analysis, visualisation and reporting.

The advantages of this particular approach will become more apparent as we progress in describing the workflow.


**Example Integrate.R**

In the project repository, we have set up an example `integrate.R` file to use for analysing the **Red List of Ecosystems** for coral reef ecosystems.

The script sets out basic information on the name of the project, purpose or objective, the approach, main authors, date and other *metadata* required for the project.  This is a good place to put warnings about confidentiality and responsible use of monitoring data.

```
##
##  Project Name:  Data sharing standards, online data and code repository
##                 for Global and Regional Coral Reef Red List of Ecosystems
##
##  Objective:     Analyse criteria and diagnostics for IUCN Red List of
##                 Ecosystems for coral reefs at regional and global levels
##
##  Approach:      1. Import raw data and standardise format
##                 2. Analyse individual criteria for:
##                      A. Reduction in geographic distribution
##                      B. Restricted geographic distribution
##                      C. Environmental degradation
##                      D. Biotic disruption
##                 3. Compile graphic and analytical output for
##                      standardised reporting at:
##                        i.   Ecoregion
##                        ii.  Regional levels
##
##  Authors:       Franz Smith, Mishal Gudka, James Mbugua, Swaleh Aboud,
##                 David Obura, Karin Moejes and others
##                 CORDIO East Africa
##
##  Date:          2023-12-15
```

As mentioned, the **Set up** for working on the project begins with cleaning the workspace `rm(list = ls())` and loading the necessary packages for the project.  Sometimes it is helpful to separate the list of packages into their broad functionality (e.g. data manipulation, visualisation):

```
##
##  1. Set up the core functionality
##
  # clean up
    rm(list=ls())

  # call to file system operations
    library(fs)

  # call to core packages for data manipulation
    library(dplyr)
    library(tidyr)
    library(magrittr)
    library(purrr)
    library(lubridate)
    library(hms)
    library(stringr)
    library(forcats)

  # for importing different formats
    library(readr)
    library(readxl)

  # call to visualisation & output generation
    library(ggplot2)
    library(GGally)
    library(Cairo)
    library(extrafont)
    library(RColorBrewer)
    library(viridis)
    library(wesanderson)

  # functionality for spatial analyses
    library(sf)
    library(terra)
    library(tidyterra)
```

It is also convenient to use `integrate.R` to set the working directory for the project, fonts & themes, and other settings necessary to have comparable results across collaborators and institutions.  Special functions (for example, `quickview()` which is a convenience function for viewing the top rows of a tibble) and other settings (e.g. projection details for mapping).

Without going into too much detail, this is just an example of how you can use `integrate.R` to manage routine settings for an individual project:

```
  # create helper function for reviewing data
    quickview <- function(x, n = 3L) {head(data.frame(x), n = n)}

  # point to working directory        ## -- need to adjust for local copy -- ##
    # setwd(paste0("/Users/franzinho/Desktop/research/",
    #              "cordio-ea_iucn_red-list-ecosystems_public"))


```

After the **Set up**, the remainder of `integrate.R` goes through the individual steps for creating data objects, cleaning and standardisation and analysis.  As a general strategy, we set out the location of the scripts separately as it saves repeated typing.  In addition, if the project structure changes (e.g. we might want to add a folder level in `formatting` to have separate `benthic` and `fish` folders for those examples), it means that only the top line of code needs to change and the rest of the steps of that sequence should run.

```
##
## 2. Generate core data objects
##
 ## -- create ecoregion list -- ##
  # point to creation locale
    creation_locale <- "creation_code/spatial/ecoregions/"

  # create ecoregion list
    source(paste0(creation_locale, "create_ecoregion_list.R"))

 ## -- extract coastline -- ##
  # point to creation locale
    creation_locale <- "creation_code/geophysical/coastline/"

  # create coastline
    source(paste0(creation_locale, "create_regional_coastline.R"))
```

**Next steps**

Now that we have covered how the project repository is set up & aspects of the workflow, we can explore the monitoring and [data standards](https://github.com/red-list-ecosystem/cordio-ea_iucn_regional-rle_coral_reefs/wiki/GCRMN-tier-data-model-and-standards) used in this project.

