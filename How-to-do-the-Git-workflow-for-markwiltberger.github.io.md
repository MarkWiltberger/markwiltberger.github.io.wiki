1. In local, create a branch from `gh-pages-dev` with the name of the GitHub issue to be addressed. - 
2. Commit changes to the branch.
3. `git pull origin gh-pages-origin` to ensure local has the latest commits.
4. `git pull origin prod` to ensure local has the latest commits.
5. Push branch to `origin`.  
  a. When pushing branch for the first time, use `--set-upstream` flag to create the branch in `origin`.  
  b. That is, `git push --set-upstream origin <branch-name>`  
6. Create a PR (Pull Request) in Github from the branch.  
  a. Make sure the branch is being merged into `gh-pages-dev` and not the default branch `prod`.  
  b. When creating the PR, add the Issue number as four digits at the end of the title.  
  c. In the PR description, use a space-dash-space (` - `) for an unordered list line, the word "Closes" and a hash sign and select the issue from the dropdown to automatically close the issue.  
7. Merge the pull request, then confirm the merge.
8. In the Pull Request, merge the branch to `gh-pages-dev`.  
9. Delete branch, using the option within the Pull Request.
10. Pull `prod` branch to local.  
  a. To pull from a specific branch, use `git pull origin <branch-name>`
11. Pull `gh-pages-dev` branch to local.
12. Locally, tag `gh-pages-dev` at the head of the branch with a new version number.  
  a. Checkout the `gh-pages-dev` branch.  
  b. Tag using the following example, replacing with the new version number: `git tag -a 0.0.3 -m "Release v0.0.3"`.  
13. Rebase `prod` branch from `gh-pages-dev` branch with new version number.  
  a. Checkout the `prod` branch.  
  b. Use the following command, replacing with the new version number: `git rebase refs/tags/0.0.3`.  
14. Push `prod` branch to origin.  
  a. In order to push to `prod` you must use `--force` flag.  
  b. Use the following command, replacing with the new version number: `git push origin prod --force`.
15. Push `gh-pages-dev` branch to origin.
16. Delete local issue branch.
