Page Editor: [@paigemiller](https://github.com/paigemiller)  
To request edits to this page, open an issue, and tag @paigemiller
***

## Introduction to data manipulation

You have a data set and you want to get started summarizing, plotting, analyzing, and modeling... What should we be keeping in mind with respect to the process? Hopefully this section will point us to links for specific data manipulation tasks that we encounter from time to time. 

## A note on Tidy data

Hadley Wickham, developer of R packages like `reshape`, `ggplot2`, `stringr`, and probably others, has advocated for scientists to strive for "tidy" data. He says, "Tidy datasets are all alike but every messy dataset is messy in its own way". Here's a link to his paper on [Tidy Data](http://www.ncbi.nlm.nih.gov/entrez/query.fcgi?db=PubMed&cmd=Search&doptcmdl=Citation&defaultField=Title+Word&term=Wickham%5Bauthor%5D+AND+Tidy+Data) and here is a tutorial on [data tidying](http://r4ds.had.co.nz/tidy.html). Tidy data make summarizing, data visualization, and analysis much friendlier. 

Which R packages help you make Tidy Data? 

* `[magrittr](http://blog.revolutionanalytics.com/2014/07/magrittr-simplifying-r-code-with-pipes.html)` -- piping functions to simplify and make code easier to read. For example `my.data %>% my.function` is the same as `my.function(my.data)`
* `dplyr` -- relevant functions/links
* `tidyr` -- 

Note that you can save intermediate data cleaning steps, or you can clean as you as part of the data management process. Either is fine. See Good Enough Practices for a discussion.  

#### Google coding style

A summary of the [rules](https://google.github.io/styleguide/Rguide.xml) below were designed in collaboration with the R user community at Google. 