1. In local, create a branch from `gh-pages-dev` with the name of the GitHub issue to be addressed. - 
2. Commit changes to the branch.
3. Push branch to `origin`.  
  a. When pushing branch for the first time, use `--set-upstream` flag to create the branch in `origin`.  
  b. That is, `git push --set-upstream origin <branch-name>`  
4. Create a PR (Pull Request) in Github from the branch.
5. Accept the pull request.
6. In the Pull Request, merge the branch to `gh-pages-dev`.
7. Delete branch, using the option within the Pull Request.
8. Pull `prod` branch to local.
9. Pull `gh-pages-dev` branch to local.
10. Locally, tag `gh-pages-dev` at the head of the branch with a new version number.
11. Rebase `prod` branch from `gh-pages-dev` branch with new version number.
12. Push `prod` branch to origin.
13. Push `gh-pages-dev` branch to origin.
14. Delete local issue branch.
