Page Editor: [@paigemiller](https://github.com/paigemiller)  
To request edits to this page, open an issue, and tag @paigemiller
***

## Introduction to data manipulation

> 80% of time spent on data analysis is for cleaning and preparing the data (Dasu and Johnson, 2003)

You have a data set and you want to get started preparing, summarizing, plotting, analyzing, and modeling...  What should we be keeping in mind with respect to the process? Hopefully this section will point us to links for specific data manipulation tasks that we encounter from time to time. 

## Some notes on Tidy data

Hadley Wickham, developer of R packages like `reshape`, `ggplot2`, `stringr`, and probably others, has advocated for scientists to strive for "tidy" data. He says, "Tidy datasets are all alike but every messy dataset is messy in its own way". Here's a link to his paper on [Tidy Data](http://www.ncbi.nlm.nih.gov/entrez/query.fcgi?db=PubMed&cmd=Search&doptcmdl=Citation&defaultField=Title+Word&term=Wickham%5Bauthor%5D+AND+Tidy+Data) and here is a tutorial on [data tidying](http://r4ds.had.co.nz/tidy.html). Tidy data make summarizing, data visualization, and analysis nice and friendly. 

Which R packages help you achieve Tidy Data? 

* [magrittr](http://blog.revolutionanalytics.com/2014/07/magrittr-simplifying-r-code-with-pipes.html) -- piping functions to simplify and make code easier to read. We highly recommend learning the piping function early in your coding career even if you don't always use it. For example `my.data %>% my.function` is the same as `my.function(my.data)` and sometimes when you want to string a few functions together to summarize and then plot using ggplot, you might not necessarily have to save the changes to the data. But if you do want to save the changes to the data your manipulating, you can use `my.data %<>% my.function` is the same as `my.new.data <- my.function(my.data)`. 
* [dplyr](https://cran.r-project.org/web/packages/dplyr/vignettes/dplyr.html) -- lots of functions that you can also do in base R, but dplyr provides a small number of verb/functions that you can remember and return to often without having to look up what they do each time. My favorite cheat sheet is found [here](https://www.rstudio.com/wp-content/uploads/2015/02/data-wrangling-cheatsheet.pdf) and it helps show you how to use the functions on an example data set. 
* tidyr -- the cheat sheet above also helps with tidyr functions but here are [some](https://rpubs.com/bradleyboehmke/data_wrangling) [more](https://www.youtube.com/watch?v=RbUWwuJeUC8) [resources](https://community.rstudio.com/t/base-r-and-the-tidyverse/2965). The last link brings you to an R community discussion about using Base R vs the tidyverse. 

#### Some notes on google's style guide

#### Preparing data

#### Summarizing data

#### Analyzing data

#### Modeling data



A summary of the [rules](https://google.github.io/styleguide/Rguide.xml) below were designed in collaboration with the R user community at Google. 