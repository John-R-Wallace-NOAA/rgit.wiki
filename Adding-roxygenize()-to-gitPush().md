

     # Don't delete repo and test roxygenize
     gitPush(PacFIN.Catch.Extraction, deleteRepoAfterPush = FALSE)
     roxygenize('PacFIN.Data.Extraction', clean = TRUE)
     
     
     # Worked so added roxygenize() to gitPush
     getwd() # Check
     repoPath <- "John-R-Wallace-NOAA/rgit" 
     # gitEdit(gitPush)
     gitPush(gitPush)
     update_rgit()
     
     
     # Test on PacFIN.Data.Extraction package
     getwd() # Check
     repoPath <- "John-R-Wallace-NOAA/PacFIN.Data.Extraction"
     gitPush(PacFIN.Catch.Extraction, PacFIN.BDS.Extraction, roxygenize = TRUE, deleteRepoAfterPush = FALSE)  # Without 
     # gitPush(PacFIN.Catch.Extraction, PacFIN.BDS.Extraction, roxygenize = TRUE, clean = TRUE) # or with roxygenize()'s 'clean' argument
     
     

     detach(pos = grep("package:PacFIN.Data.Extraction", search()))
     remove.packages('PacFIN.Data.Extraction')
     # detach() and remove.packages() doesn't always work correctly - somtimes need to restart R 
     #   (and perhaps remove the package manually before the restart).
     lib("John-R-Wallace-NOAA/PacFIN.Data.Extraction") 
     # lib(PacFIN.Data.Extraction) # For after the restart of R.
     
     # Now help works!!!
     ?PacFIN.Catch.Extraction
     ?PacFIN.BDS.Extraction
     
     
