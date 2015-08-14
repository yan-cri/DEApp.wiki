#Welcome to the DEApp wiki! An interactive web interface application for differential expression analysis. 

###The execution of this application in your local PC consists of below steps:
    1. If 'Download ZIP', upzip the downloaded file to the Desktop, if 'Clone in Desktop' via git, the entire DEApp application folder ("DEAPP-shiny") should be downloaded to the Desktop. 
    2. Open R or RStudio (if installed) with R version >= 3.2.
    3. Set your working directory to where this App are unzipped or downloaded. 
       For example, I downloaded this App via 'Download ZIP' and unzipped it to the Desktop, then I need to set the working directory in R by `setwd("~/Desktop/DEAPP-shiny-master")`.
    4. Install all depended CRAN R packages (shiny, shinydashboard, DT, ggplot2) and R Bioconductor packages (edgeR, limma, DESeq2) by sourcing the R installation program with `source("install/prep.R")`. 
       If all depended packages are successfully installed, logical value “TRUE” should be returned and printed on the R Console pane for each package after sourcing the installation program. Otherwise, please check whether you have the R version >=3.2 installed.  
    5. run this App by `shiny::runApp()`
    6. A web page will be open in you Browser to display all DE analysis results with initial provided test data, and the "Data Input" tab could allow you to uploaded you own count results together with the experimental factor information for fast efficient DE analysis with 3 different analysis methods.

###Feedback
If you have further questions or suggestions regarding this App, please contact Yan Li at yli22@bsd.uchicago.edu from the bioinformatics core at the Center for Research Informatics (CRI), biological science division (BSD), University of Chicago.

