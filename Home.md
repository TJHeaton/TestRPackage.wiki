Steps carried out to create this R package (following the steps in the tutorial [here](https://r-pkgs.org/Whole-game.html) closely)

1. Created this repository on github - see [here](https://happygitwithr.com/new-github-first.html#make-a-repo-on-github-2)

2. Ensured that there was a personal access token set up on my laptop
* From RStudio console `usethis::create_github_token()`, which opens a page in github for creating the token. 
* From the RStudio console `gitcreds::gitcreds_set()` and enter this token.

3. Created a project from the github repository by typing the following in the RStudio (change the path to your own):
`usethis::create_from_github("https://github.com/sara-amira-alassam/TestRPackage.git", destdir= "~/Documents/myRProjects")`

4. Turn this into a package using the following command, confirming that you are happy to overwrite files:
`create_package("~/Documents/myRProjects/TestRPackage")`. Commit and push to the repo.

5. Set up an action to run the check package command on every push `usethis::use_github_action_check_standard()`. Commit and push to the repo. The actions to check should fail and you should receive and email.

6. Set the license type `use_mit_license()`. Commit and push to the repo. The actions to check should pass (no email).

7. Declare which packages you need to use functions from by calling `use_package(<package_name>)`. Note that all this does is add the package to the “Imports” section of `DESCRIPTION` so this can be removed at a later point if the package is not needed. Commit and push to the repo.

8. Create some R code e.g. to create the file containing a set of functions `use_r("walker_bivar_dirichlet")` and insert the function(s) in the files. Commit and push.
* Note there should be no lines of script, everything should be contained within the function
* Make calls to functions in other packages using the notation `package_name::package_function`
* You can test the function interactively using `load_all()` then calling the function in the console.

9. Document the functions which we want to expose in the package. In RStudio click on the function then use `Code > Insert roxygen skeleton` and fill in the sections. Then generate the documentation using `document()`. Commit and push.

10. Add tests for functions. First type `use_testthat()` which declares our intentions to write tests. Then for each test suite you want to write type e.g. `use_test("walker_bivar_dirichlet")`. See [here](https://r-pkgs.org/testing-basics.html#create-a-test) for examples of how to write tests. You can run the tests interactively or using `test()` in the console. Commit and push. Note the tests will now be run as part of the github actions, and you'll receive an email if they fail.

11. Add a README file using `use_readme_rmd()`, edit the template README.Rmd then call `build_readme()` to generate the README.md file.

12. Run a final check using `check()`. Now we can use `install()` to install the package.


### There are some further steps needed to build the PDF manual:

1. Install the TinyTex package: `install.packages("tinytex")`.

2. Install tinytex: `tinytex::install_tinytex()`.

3. Install the makeindex LateX package: `tinytex::tlmgr_install("makeindex")`

4. Quit RStudio and start up again, the load the devtools package again (`library(devtools)`).

5. Call the command `build_manual()`. This should build a PDF manual at the same level as the root directory (i.e. outside of the root directory).

