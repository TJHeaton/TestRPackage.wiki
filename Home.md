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

7. Declare which packages you need to use functions from by calling `use_package(<package_name>)`. Note that all this does is add the package to the “Imports” section of `DESCRIPTION` so this can be removed at a later point if the package is not needed.

8. Create some R code e.g. to create the file containing a set of functions `use_r("walker_bivar_dirichlet")` and insert the function(s) in the files. 
* Note there should be no lines of script, everything should be contained within the function
* Make calls to functions in other packages using the notation `package_name::package_function`



