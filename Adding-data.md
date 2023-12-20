
1. Think of a name for your dataset e.g. `kerr`.

2. Type the command `library(devtools)` into the console to load the functions we'll need.

3. Type the command `use_data_raw("kerr")` (with `kerr` replaced by the name of your dataset) into the console. This should open up a new file in the editor at data-raw/kerr.R with comment telling you to add code to generate your data, and a final line `usethis::use_data(kerr, overwrite = TRUE)`

4. If there are any csv or other raw data files you need to generate the dataset, move them into the data-raw directory

5. Type in the lines to generate a dataframe called `kerr` (or your dataset name), with the columns populated with the required data. These lines of code should all come before the line `usethis::use_data(kerr, overwrite = TRUE)`

6. Once this is complete, source the file you have just edited. This will generate the data, and put kerr.rda in the data/ directory in your package. It may also cause some changes to the DESCRIPTION file. 

7. Clear your local enviroment then load_all(), and check that you can see your dataset when you type the name in the console, and that it looks as you expect.

8. To document your data, create an R script in the R directory R/data.R. You can add documentation as follows:

```
#' Example real-life data - Irish Rath
#'
#' 255 radiocarbon determinations collated by Kerr and McCormick related to the
#' building and use of raths in Ireland in the early-medieval period. Ref:
#' Kerr, T., McCormick, F., 2014. Statistics, sunspots and settlement:
#' influences on sum of probability curves.
#' Journal of Archaeological Science 41, 493 – 501.
#'
#' @format ## `kerr`
#' A data frame with 255 rows and 4 columns:
#' \describe{
#'   \item{c14_age}{The 14C age (yr BP)}
#'   \item{c14_sig}{The uncertainty in the 14C age reported by the radiocarbon laboratory}
#'   \item{f14c}{The F14C concentration}
#'   \item{f14c_sig}{The uncertainty in the F14C concentration reported by the radiocarbon laboratory}
#' }
#' @source <http://doi.org/10.1016/j.jas.2013.09.002>
"kerr"
```
9. Make sure to remember to commit and push your changes.