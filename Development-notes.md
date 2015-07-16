There are a few sample files in the package path extdata. To find where the package is installed use `.libPaths()` and browse to the first path.

```r
* devtools::load_all()
* devtools::document()
* devtools::test()
* runShiny("nyc")

library(devtools)
library(dplyr)
load_all()
get_connection("columbiaBike","spatial",  host="localhost",
    port=5433, user="postgres")
    
I include testing code in JUNK.R
```

For creating the vignette for the wiki I use:

`knitr::knit("D:/work/r_packages/sensorDataImport/vignettes/how-to.Rmd", "D:/work/r_packages/sensorDataImport.wiki/Examples.md")`
    