**Context**

The Criterion B **Restricted geographic distribution** is based on the theory that the size of geographic distribution is related to the risk of collapse.  This includes two standardised measures for the geographic distribution, including:

* Extent of Occurrence (EOO) and;
* Area of Occupancy (AOO).

These measures represent *subcriteria* for **Criterion B** that represent predictors of the risk of ecosystem collapse from stochastic threats.

**Approach**

As **Coral reef** ecosystems are typically characterised by discrete patches that are distributed across a region, the evaluation of this criterion uses the distribution of **Coral Reefs** within `Ecoregions` for the region of the *Area of Assessment*.

Scripts for creating data objects for EOO (B1) and AOO (B2) can be found here:

```
 ## -- create data object -- ##
  # point to creation locale
    creation_locale <- "creation_code/criteria/criterion_b_restricted_geographic_distribution/"

  # evaluate criterion extent of occurrence
    source(paste0(creation_locale, "create_criterion_b1_extent_of_occurrence.R"))

  # evaluate area of occupancy
    source(paste0(creation_locale, "create_criterion_b2_area_of_occupancy.R"))
```

The base data for evaluating **Criterion A** is based on the distribution of coral reef ecosystems within each `Ecoregion` for the region of the *Area of Assessment*.  The analysis steps for this criterion uses functions of the `redlistr` package and is noted in the **Set up** of these scripts.  Note that the individual functions use the `namespace` convention (e.g. `redlistr::getAreaEOO()`), so it is not necessary to load the `redlistr` package.

```
##
## 1. Set up
##
  # call to additional functionality
    # library(redlistr)

 ## -- import coral reefs -- ##
  # point to data locale
    data_locale <- "data_intermediate/spatial/coral_reefs/"

  # set data file name
    data_file <- "regional_coral_reefs.rda"

  # call to data
    load(paste0(data_locale, data_file))
```

**Evaluation**

After some simple grooming steps (e.g. standardising `Ecoregion` names), **Criterion B** is evaluated by creating a list of ecoregions and calculating EOO or AOO for each ecoregion.  Note that spatial objects are projected to UTM using `st_transform()`.

For this example from the Western Indian Ocean (WIO), the projection used is 37°S [EPGS 32737](https://epsg.io/32737).  Users are encouraged to use a projection that can represent the majority of their region.

```
##
## 3. Calculate extent of occupancy & threat categories
##
  # get list of ecoregions
    ecoregion_list <-
      regional_coral_reefs %>% pull(Ecoregion) %>% unique()
 # [1] "Central Somali Coast"            
 # [2] "Northern Monsoon Current Coast"  
 # [3] "East African Coral Coast"        
 # [4] "Seychelles"                      
 # [5] "Cargados Carajos/Tromelin Island"
 # [6] "Mascarene Islands"               
 # [7] "Southeast Madagascar"            
 # [8] "Western and Northern Madagascar" 
 # [9] "Bight of Sofala/Swamp Coast"     
# [10] "Delagoa"

  # create empty object to hold results
    criterion_b1_extent_of_occurrence <- tibble()

  # loop ecoregions
    for(i in 1:length(ecoregion_list)){

      # create eeo object
        eco_eoo <-
          regional_coral_reefs %>%
          filter(Ecoregion %in% ecoregion_list[i]) %>%
          st_transform(32737) %>%
          as_Spatial() %>%
          redlistr::makeEOO()

      # calculate area
        eco_eoo_area <-
           eco_eoo %>%
             redlistr::getAreaEOO()

      # set name
        dat <-
          tribble(       ~Ecoregion,  ~`EOO Area`,
                  ecoregion_list[i], eco_eoo_area)

      # harvest results
        criterion_b1_extent_of_occurrence %<>%
          bind_rows(dat)

    }
```

The evaluation of AOO (B2) follows a similar routine, but creates a regular grid to evaluate the number of 10 km resolution cells occupied and a threshold for the percentage occupied:

```
     # calculate uncertainty and apply 1% rule
       aoo <-
         regional_coral_reefs %>%
           filter(Ecoregion %in% ecoregion_list[i]) %>%
           st_transform(32737) %>%
           as_Spatial() %>%
         redlistr::getAOO(grid.size        = grid_size,
                          min.percent.rule = TRUE,
                          percent          = p_thresh)
```

**Next Steps**

The resulting data object is then evaluated for **Status** and visualised in separate steps.

