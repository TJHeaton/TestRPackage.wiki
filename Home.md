Steps carried out to create this R package (following the steps in the tutorial [here](https://r-pkgs.org/Whole-game.html) closely)

1. Created this repository on github - see [here](https://happygitwithr.com/new-github-first.html#make-a-repo-on-github-2)
 * Set to MIT licence
 * Use .gitignore and choose R

2. Open RStudio, and type `library(devtools)`.

3. Ensured that there was a personal access token set up on my laptop (you might not need to do this, if you've already set one up in the past, so you can try the step below and come back to this if you get a "Bad credentials" error.
* From RStudio console `usethis::create_github_token()`, which opens a page in github on your browser for creating the token. Leave all the checkboxes default options.
* From the RStudio console `gitcreds::gitcreds_set()` and enter this token (or replace an existing token).

4. Created a project from the github repository by typing the following in the RStudio (change the path to your own):
`usethis::create_from_github("https://github.com/sara-amira-alassam/TestRPackage.git", destdir= "~/Documents/myRProjects")`, this will then open a new session in RStudio for your project.
* For the first argument, you can get this from the main github page for your repository, by clicking the green code button then the copy next to the URL.

5. You will need to enter `library(devtools)` again for the new session. Turn this into a package using the following command, confirming that you are happy to overwrite files:
`create_package("~/Documents/myRProjects/TestRPackage")`. This will open a new R window, the difference you will notice is the 'Build' tab in the top right, which was not present in your original window. Commit all the changes and push to the repo.

6. Set up an action to run the check package command on every push `usethis::use_github_action_check_standard()`. Commit and push to the repo. The actions to check should fail and you should receive and email. You can check on the progress of the checks if you go to the git hub page for the repository and click on the 'actions' tab.

7. Set the license type `use_mit_license()`. Commit and push to the repo. The actions to check should pass (no email).

8. Declare which packages you need to use functions from by calling `use_package(<package_name>)`. Note that all this does is add the package to the “Imports” section of `DESCRIPTION` so this can be removed at a later point if the package is not needed. Commit and push to the repo.

9. Create some R code e.g. to create the file containing a set of functions `use_r("walker_bivar_dirichlet")` and insert the function(s) in the files. Commit and push.
* Note there should be no lines of script, everything should be contained within the function
* Make calls to functions in other packages using the notation `package_name::package_function`
* You can test the function interactively using `load_all()` then calling the function in the console.

10. Document the functions which we want to expose in the package. In RStudio click on the function then use `Code > Insert roxygen skeleton` (which you can also get by clicking the magic wand icon) and fill in the sections. Then generate the documentation by typing `document()` into the console window. Commit and push.

11. Add tests for functions. First type `use_testthat()` which declares our intentions to write tests. Then for each test suite you want to write type e.g. `use_test("walker_bivar_dirichlet")`. See [here](https://r-pkgs.org/testing-basics.html#create-a-test) for examples of how to write tests. You can run the tests interactively or using `test()` in the console. Commit and push. Note the tests will now be run as part of the github actions, and you'll receive an email if they fail.

Some tips for debugging tests if they fail:
* If you want to skip some tests in a file you can type `skip("some reason for skipping")` at the beginning of the test (i.e. within the `test_that` block).
* If you want to use the debugging tools within a test, put the command `browser()` within the test wherever you want to bring up the debugging tool, then in the console window type `test_active_file()`. This will then enter debug mode so you can see what values the variables have mid test and proceed line by line.

12. Add a README file using `use_readme_rmd()`, edit the template README.Rmd then call `build_readme()` to generate the README.md file. The "README.Rmd" can contain code chunks that will be run when `build_readme()` with the output generated in the README.md file.

13. Run a final check using `check()`. Now we can use `install()` to install the package.


### There are some further steps needed to build the PDF manual:

1. Install the TinyTex package: `install.packages("tinytex")`.

2. Install tinytex: `tinytex::install_tinytex()`.

3. Install the makeindex LateX package: `tinytex::tlmgr_install("makeindex")`

4. Quit RStudio and start up again, the load the devtools package again (`library(devtools)`).

5. Call the command `build_manual()`. This should build a PDF manual at the same level as the root directory (i.e. outside of the root directory).


### To add a data set to the package:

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

### To add a vignette

1. Using the command `use_vignette("my-vignette")` with "my-vignette" replaced with the name. This will make some changes to the DESCRIPTION file, and creates a file vignettes/my-vignette.Rmd. 

2. Add prose and code chuncks to the vignette, in the same way as for the README.rmd file.

3. There are two ways to preview the vignette:
(a) The first way uses a _temporarily installed development version_ of the package. In the console, type `build_rmd("vignettes/my-vignette.Rmd")`
(b) The second way uses the latest installed version of the package. This means it doesn't use the version of the functions that you see when you use `load_all()` - instead you much first check and build the package using the build tools. Only then can you use the 'knit' button.

### Useful links:

[Formatting documentation](https://roxygen2.r-lib.org/articles/formatting.html)