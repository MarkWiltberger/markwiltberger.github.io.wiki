1. In local, create a branch from `gh-pages-dev` with the name of the GitHub issue to be addressed. - 
2. Commit changes to the branch.
3. `git pull` `gh-pages-origin` to ensure local has the latest commits.
4. `git pull` `prod` to ensure local has the latest commits.
5. Push branch to `origin`.  
  a. When pushing branch for the first time, use `--set-upstream` flag to create the branch in `origin`.  
  b. That is, `git push --set-upstream origin <branch-name>`  
6. Create a PR (Pull Request) in Github from the branch.
7. Accept the pull request.
8. In the Pull Request, merge the branch to `gh-pages-dev`.
9. Delete branch, using the option within the Pull Request.
10. Pull `prod` branch to local.
11. Pull `gh-pages-dev` branch to local.
12. Locally, tag `gh-pages-dev` at the head of the branch with a new version number.
13. Rebase `prod` branch from `gh-pages-dev` branch with new version number.
14. Push `prod` branch to origin.
15. Push `gh-pages-dev` branch to origin.
16. Delete local issue branch.
