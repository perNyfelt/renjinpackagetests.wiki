The reasons for why a package does not yet work in Renjin can be several. In many cases it is because some obscure FORTRAN or assembly code is used which the [gcc bridge](http://www.renjin.org/blog/2016-01-31-introducing-gcc-bridge.html) cannot handle. In other cases a package might require a version of r-lang that is not yet supported in Renjin. There are several other reasons as well. 

Here is an example:

The following works in GNU R
````
library(downloader)
url <- "https://raw.githubusercontent.com/genomicsclass/dagdata/master/inst/extdata/femaleControlsPopulation.csv"
filename <- basename(url)
download(url, destfile=filename)
````

But in Renjin Studio (and in the scriptengine) it gives the following error:
````
Renjin 0.9.2716
Copyright (C) 2018 The R Foundation for Statistical Computing
Copyright (C) 2018 BeDataDriven

library(downloader)
url <- "https://raw.githubusercontent.com/genomicsclass/dagdata/master/inst/extdata/femaleControlsPopulation.csv"
filename <- basename(url)
download(url, destfile=filename)
Error: missing value where TRUE/FALSE needed
````
If we dig into the example above we will fiund that the download() function calls if(capabilities("libcurl")) which fails indirectly because we hadn't added the "libcurl" capability to Renjin yet. Because the result is a zero-length vector, the if statement evaluation fails.

The most helpful would be to post this kind of bug and test case to the Renjin project, though I understand that it's not always easy to identify the root cause of a problem affecting a package.

To do this, create a hamcrest test similar to the following
````
library("hamcrest")
library("org.renjin.cran:downloader")

url <- "http://raw.githubusercontent.com/genomicsclass/dagdata/master/inst/extdata/femaleControlsPopulation.csv"
filename <- basename(url)
print(filename)
download(url, destfile=filename)
assertThat(file.exists(filename), identicalTo(TRUE))
````
And supply that with the [issue](https://github.com/bedatadriven/renjin/issues)
 
The next best thing is to open a place holder bug mentioning the package, and we'll rename the issue once the root cause is identified. But it may take longer to fix in this case.