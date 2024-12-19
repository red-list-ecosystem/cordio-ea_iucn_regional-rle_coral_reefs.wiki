**Context**

The IUCN *Red List of Ecosystems* evaluation criteria include a number of different data sources, including those related to the geographic distribution and status of the ecosystem of interest, aspects of the physical environment, biotic processes and relationships that determine the probability of ecosystem collapse.

In order to synthesise these distinct data sources, the analysis workflow for this project includes a number of steps for *pre-processing* data (i.e. to shape them into a standardised format for analysis) and separate steps for deriving each criterion and determining their status.  Once evaluated, there are a number of scripts used to create visualisations for bioregional assessments and regional summaries.

The workflow for this analysis is controlled and documented in a single file, called `integrate.R`, which provides the sequence of data *pre-processing*, analysis and visualisation steps that are detailed in individual scripts.  Individual scripts are executed using the command `source()`, which allows users to execute 100's of lines of code in a single step.

**Workflow overview**

The RLE analysis workflow is organised into a number of *pre-processing* steps for `Biological`,  `Spatial` and `Physical` data which serve as the base information for evaluating the 4 main criteria:

* **Criterion A** - Reduction in geographic distribution
* **Criterion B** - Restricted geographic distribution
* **Criterion C** - Environmental degradation
* **Criterion D** - Biotic disruption

As some data sources are used to inform the evaluation of a single criterion, this diagram illustrates the main relationships between `Biological`,  `Spatial` and `Physical` data for individual criteria:

<!--![](media/workflow/rle_workflow.png)-->

<p align = "center">
  <img src="media/workflow/rle_workflow.png” 
       alt="Schematic of the general workflow for the RLE evaluation for coral reefs showing links between biological, spatial and physical (e.g. Degree Heating Weeks (DHW), Representative Concentration Pathways (RCP)) data and analytical steps." width = "600">
</p>

For several criteria, there is a calculation of *weighted* and *unweighted* criteria based on the amount of coral reef habitat in each area of analysis (i.e. in this case, the **Ecoregion** based on the Marine Ecosystems of the World (MEOW).

Once individual criteria are evaluated, there are a number of scripts for output visualisations, including individual **Ecoregions** as well as regional overviews.


**Next steps**

Now that we have a better idea of the analysis workflow, we can dive into the [details](https://github.com/red-list-ecosystem/cordio-ea_iucn_regional-rle_coral_reefs/wiki/Using-integrate.R) for using `integrate.R` to guide you through the analysis sequence.

