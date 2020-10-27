

     # Don't delete repo and test roxygenize
     gitPush(PacFIN.Catch.Extraction, deleteRepoAfterPush = FALSE)
     roxygenize('PacFIN.Data.Extraction', clean = TRUE)
     
     
     # Worked so added roxygenize() to gitPush
     repoPath <- "John-R-Wallace-NOAA/rgit" 
     gitEdit(gitPush)
     gitPush(gitPush)
     update_rgit()
     
     
     # Test on PacFIN.Data.Extraction package
     repoPath <- "John-R-Wallace-NOAA/PacFIN.Data.Extraction"
     # gitPush(PacFIN.Catch.Extraction, roxygenize = TRUE)  # Without 
     gitPush(PacFIN.Catch.Extraction, roxygenize = TRUE, clean = TRUE) # or with roxygenize()'s 'clean' argument
     
     
     search() # Looking for PacFIN.Data.Extraction package to detach
     detach(2)
     remove.packages('PacFIN.Data.Extraction')
     lib("John-R-Wallace-NOAA/PacFIN.Data.Extraction")
     
     # Now help works!!!
     ?PacFIN.Catch.Extraction
     
     
     
