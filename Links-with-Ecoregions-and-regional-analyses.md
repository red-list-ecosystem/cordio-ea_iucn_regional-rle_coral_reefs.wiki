**Context**

The IUCN RLE evaluation requires the **Area of Assessment** to be defined for the analysis.  As a focus on *coral reef* ecosystems, this workflow builds on the **Marine Ecosystems of the World** (MEOW) framework from Spalding, et al. 2007.  This provides a global standard for identifying spatial units for analysis and consistency in how spatial units for analysis identified.

This wiki page aims to provide an overview of the ecoregion framework adopted for regional RLE evaluations for coral reefs and guidance on how to use the ecoregion classifications in this workflow.

**Hierarchical classification of Ecoregions**

The MEOW ecoregion framework also provide a hierarchical classification of units, that are defined by **Realms** and **Provinces**, which can also aid in defining regions for analysis:

<p align = "center">
  <img src="media/ecoregions/ecoregions_meow.png" width = "600">
</p>

**Regional definitions from GCRMN**

As part of the GCRMN Global report on the [Status and Trends of Coral Reefs](https://gcrmn.net/2020-report-v1-2023/) (Souter, et al. 2021), the MEOW framework was used to organise ecoregions represented in the GCRMN regional nodes for monitoring:

<p align = "center">
  <img src="media/ecoregions/ecoregions_gcrmn.png" width = "600">
</p>

Using this as a standard for organising spatial units for RLE evaluations aims to facilitate the compilation and standardisation of regional monitoring data that can be directly used in a regional RLE evaluation process.

**Defining ecoregions in the analysis Workflow**

The workflow repository includes the shapefile (`*.shp`) of the MEOW ecoregions and a spreadsheet of the GCRMN regional classifications (`*.xlsx`) that allow users to import these data sources to define the area of assessment.

The code for creating the list of ecoregions for the GCRMN regional nodes can be found in:
`creation_code/spatial/ecoregions/create_ecoregion_list.R`

This script breaks down the steps into **Set up**, **Groom data** and **Generate outputs**.  For example, the importing of data and definition of the `region_of_interest` include:

```
##
## 1. Set up
##
 ## -- call to global ecoregions -- ##
  # point to data locale
    data_locale <- "data_raw/spatial/ecoregions/"

  # point to data file
    data_file <- "gcrmn_meow_ecoregions.xlsx"

  # import ecoregions
    meow_ecoregions <-
      paste0(data_locale, data_file) %>%
      read_xlsx()


##
## 2. Groom data
##
  # have a look
    meow_ecoregions
# # A tibble: 108 × 3
   # `GCRMN Region` `GRCRMN Subregion` `MEOW Ecoregion`                
   # <chr>          <chr>              <chr>                           
 # 1 Australia      Australia.1        142: Torres Strait Northern Gre…
 # 2 Australia      Australia.2        143: Central and Southern Great…
 # 3 Australia      Australia.3        202: Tweed-Moreton              
 # 4 Australia      Australia.2        140: Arnhem Coast to Gulf of Ca…
 # 5 Australia      Australia.3        141: Bonaparte Coast            
 # 6 Australia      Australia.4        144: Exmouth to Broome          
 # 7 Australia      Australia.5        145: Ningaloo                   
 # 8 Australia      Australia.6        210: Shark Bay                  
 # 9 Australia      Australia.7        211: Houtman                    
# 10 Australia      Australia.3        120: Cocos-Keeling/Christmas Is…
# # ℹ 98 more rows
# # ℹ Use `print(n = ...)` to see more rows


  # get list of gcrmn regions
    meow_ecoregions %>% pull(`GCRMN Region`) %>% unique()
 # [1] "Australia"  "Brazil"     "Caribbean"  "East Asia"  "ETP"       
 # [6] "PERSGA"     "ROPME"      "South Asia" "WIO"        "Pacific" 


 ## -- extract ecoregions -- ##
  # identify relevant ecoregions for wio
    region_of_interest <-
      c("WIO")

  # get list of ecoregions
    ecoregion_list <-
      meow_ecoregions %>%
        dplyr::filter(`GCRMN Region` %in% region_of_interest) %>%
        separate(`MEOW Ecoregion`,
                 into = c("id", "Ecoregion"),
                 sep  = ": ") %>%
        pull(Ecoregion) %>% unique()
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
```

This example shows the `region_of_interest` as "WIO" for the **Western Indian Ocean**.


Once the list of regional nodes is imported and `region_of_interest` defined, the resulting data object can be saved for further steps of the analysis:

```
##
## 3. Generate outputs
##
  # point to save locale
    save_locale <- "data_intermediate/spatial/ecoregions/"

  # save ecoregions to file
    save(ecoregion_list,
      file = paste0(save_locale, "ecoregion_list.rda"))
```

This data object is then used in the extraction of the relevant ecoregions from the MEOW shapefile in the script:
`creation_code/spatial/ecoregions/create_regional_ecoregions.R`

If users have a custom shapefile or classification of ecoregions for their **Area of Assessment**, the `*.xlsx` classification and `*.shp` can be substituted as data sources for these scripts.

