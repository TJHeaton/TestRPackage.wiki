Steps carried out to create this R package (following the steps in the tutorial [here](https://r-pkgs.org/Whole-game.html) closely)

1. Created this repository on github - see [here](https://happygitwithr.com/new-github-first.html#make-a-repo-on-github-2)

2. Ensured that there was a personal access token set up on my laptop
* From RStudio console `usethis::create_github_token()`, which opens a page in github for creating the token. 
* From the RStudio console `gitcreds::gitcreds_set()` and enter this token.

3. Created a project from the github repository by typing the following in the RStudio (change the path to your own):
`usethis::create_from_github("https://github.com/sara-amira-alassam/TestRPackage.git", destdir= "~/Documents/myRProjects")`

4. Turn this into a package using the following command, confirming that you are happy to overwrite files:
`create_package("~/Documents/myRProjects/TestRPackage")`. Commit and push to the repo.

5. Set up an action to run the check package command on every push `usethis::use_github_action_check_standard()`. Commit and push to the repo.

6. Set the license type `use_mit_license()`. Commit and push to the repo.



