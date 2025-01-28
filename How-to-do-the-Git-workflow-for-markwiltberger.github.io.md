1. In local, create a branch from `gh-pages-dev` with the name of the GitHub issue to be addressed. - 
2. Commit changes to the branch.
3. Push branch to `origin`.
4. Merge branch to `gh-pages-dev`.
5. Delete branch.
6. Tag `gh-pages-dev` at the head of the branch with a new version number.
7. Rebase `prod` branch from `gh-pages-dev` branch with new version number.
8. Delete local issue branch.
