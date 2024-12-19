**Context**

The evaluation of status for each RLE criterion are based on the IUCN [guidelines 2024](https://portals.iucn.org/library/node/51533).  This project implements the threat categories according to these standardised measures.

This wiki page provides an overview of the status evaluation for the individual criteria for evaluating regional *coral reef* ecosystems.

**Evaluation of Status**

The status evaluations are provided for each of the criteria and follow a similar workflow.  In some cases, evaluations are contained within loops to create an assessment for each level.  For example, for the status evaluation for **Criterion A** for the *hard coral cover*:

```
     ## -- set threat categories -- ##
      # set threshold cover
        dat_collapse %<>%
          mutate(threshold = p)

      # set to long format
        dat_collapse %<>%
          rename(Unweighted = prop_collapse,
                 Weighted   = weighted_prop) %>%
          gather(Variable, prop_collapse,
                 -Ecoregion,
                 -threshold)

      # classify
        dat_collapse %<>%
          mutate(status = ifelse(prop_collapse >= 0.80,                        "CR",     NA),
                 status = ifelse(prop_collapse >= 0.50 & prop_collapse < 0.80, "EN", status),
                 status = ifelse(prop_collapse >= 0.30 & prop_collapse < 0.50, "VU", status),
                 status = ifelse(prop_collapse >= 0.27 & prop_collapse < 0.30, "NT", status),
                 status = ifelse(prop_collapse < 0.27,                         "LC", status))


      # harvest results
        criterion_a_reduction_geographic_distribution %<>%
          bind_rows(dat_collapse)

```

For **Criterion B**, the evaluations are conducted outside of the loop for each `Ecoregion`:

```
 ## -- set threat categories -- ##
  # classify
    criterion_b1_extent_of_occurrence %<>%
      mutate(Status = ifelse(`EOO Area` <= 2e3,                  "CR",     NA),
             Status = ifelse(`EOO Area` %>% between(2e3, 20e3),  "EN", Status),
             Status = ifelse(`EOO Area` %>% between(20e3, 50e3), "VU", Status),
             Status = ifelse(`EOO Area` > 50e3,               "NT/LC", Status))
```

The code also contains a number of conversion tables to translate the different status levels with numerical threat values:

```
      # create conversion object for threat values
        threat_conversions <-
          tribble(~threat_value, ~status,
                              0,    "LC",
                              1,    "NT",
                              2,    "VU",
                              3,    "EN",
                              4,    "CR",
                              5,    "CO")
```

**Next steps**

Once the threat status levels are evaluated for each criterion, results are evaluated in separate scripts and/or summaries for determining `Ecoregion` and regional threat levels.

