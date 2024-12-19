**Context**

The benefit of using the GCRMN classification of MEOW Ecoregions into regional monitoring nodes and adhering to GCRMN data collection standards means that users can readily adopt the code in this repository to suit their particular **Area of Assessment**.

This repository provides an example data set of simulated data for the WIO (Western Indian Ocean) region to allow users to test the code and explore the workflow for the RLE analysis.

This wiki page provides an overview of the data template for the analysis, focused on *percent cover* data typical of coral reef monitoring.  The intent is that users can modify their data to adhere to a similar format (i.e. average percent cover by taxa and year for each site).


**Example data**

The basic template of coral reef monitoring data is organised by `Ecoregion`, `Year`, site position information, taxa codes (i.e. `level1_code`) and average `percent_cover`.  The example simulated data for the WIO region provided in this repository looks something like this:

<p align = "center">
  <img src="media/examples/regional_percent_cover.png" width = "600">
</p>

Note that in this example, there may be additional geographical information associated with the site, such as `Reef zone`, `Latitude`, `Longitude` and `Depth`, which can be included in the main data or organised in a separate table.  Organising data of site characteristics in a separate table can be helpful for retaining information not utilised in the regional RLE analysis or used for additional *processing* of analytical results (e.g. to evaluate the role of `Reef zone` or `Depth` in the risk of ecosystem collapse.

Similarly, taxonomic codes (i.e. `level1_code`) are likely to vary among regions depending on the characteristic reef organisms of a particular region.  This example aims to reflect standards of the GCRMN **Level 1** taxonomic resolution with `HC` = Hard coral, `ALG` = Macroalgae, `SC` = Soft coral and non-living categories (e.g. `RCK` = Rock, `RUB` = Rubble, `SND` = Sand).  Taxonomic and non-living substrata codes should be documented in a separate `*.xlsx` table or detailed in a `tribble()` to ensure the codes can be correctly interpreted.

Some regions may also include multiple monitoring periods within a year.  Users with this type of data structure can summarise their data to reflect the seasonal or yearly average as part of the RLE analysis.  This can be helpful for identifying seasonal patterns in the abundance of some organisms (e.g. `ATRF` = Algal Turf).

**Next steps**

After having a better understanding of the general **Context and Approach** and introduction to the **Workflow** and **Data**, we can move onto the [Evaluation of criteria](https://github.com/red-list-ecosystem/cordio-ea_iucn_regional-rle_coral_reefs/wiki/Data-pre-processing).

