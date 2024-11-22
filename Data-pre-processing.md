**Context**

The IUCN *Red List of Ecosystems* evaluation criteria include a number of different data sources, including biological, geographic and abiotic environmental variables.  In order to synthesise these distinct data sources, the analysis workflow for this project includes a number of steps for *pre-processing* data (i.e. to shape them into a standardised format for analysis).  These steps are necessary for evaluating each criterion and determining ecosystem status.

This wiki page provides an overview of the *pre-processing* steps for key data sources required for **Criteria A-D**.

**Pre-processing spatial data**

As the definition of the **Area of Assessment** is the first step for the RLE assessment, users will need to define the ecoregions of their region, obtain a coastline for the region and extract the relevant ecoregions from the MEOW shapefile.  These are documented in the initial steps in `integrate.R`:

```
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


 ## -- create ecoregional boundaries -- ##
  # point to creation locale
    creation_locale <- "creation_code/spatial/ecoregions/"

  # create ecoregions for wio region -- ##
    source(paste0(creation_locale, "create_regional_ecoregions.R"))
```

Once the ecoregions and coastline objects are created, users will need to extract the coral reef areas from their region:

```
 ## -- create coral reef layer for defined ecoregions -- ##
  # point to creation locale
    creation_locale <- "creation_code/spatial/coral_reefs/"

  # create coral reefs for region -- ##
    source(paste0(creation_locale, "create_regional_coral_reefs.R")) ## -- takes a while to download -- ##

  # calculate reef area by ecoregion
    source(paste0(creation_locale, "create_reef_area_ecoregions.R"))
```

This routine downloads the global coral reef area map from [UNEP-WCMC](https://data-gis.unep-wcmc.org/portal/home/item.html?id=0613604367334836863f5c0c10e452bf), extracts the coral reefs from the region of interest, discards the remaining data and saves the relevant data to an `*.rda` file.

Finally, the processing of biological data, in the form of *percent cover* is processed for the region of interest:

```
 ## -- create biological objects -- ##
  # point to creation locale
    creation_locale <- "creation_code/biological/regional_percent_cover/"

  # create gcrmn benthic cover data
    source(paste0(creation_locale, "create_regional_percent_cover.R"))
```

Example simulated data for the WIO region are provided as part of this repository to allow users to test how the code works and can replace the `*.xlsx` files with their own data to support the analysis.

