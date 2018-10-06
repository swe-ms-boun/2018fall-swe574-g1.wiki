In the production there will always be `master` and `develop` branches. These branches will always be there and will not be merged directly into any other branch or to one other.

## Feature/Fix


Features or fixes have to start with `feature/` / `fix/` and must always follow with `/`. If feature has to be assigned to a person directly, `feature/name/` has to be the start and must continue with the definition of the feature. For example: `feature/user_behavior` or `feature/tugcan/user_behavior`. A feature has to be branched from `develop` branch.


`git checkout -b feature/this_new_algorithm develop`


### To merge the feature


`git checkout develop`


Switched to branch 'develop'


`git merge --no-ff feature/this_new_algorithm develop`


Updating ea1b82a..05e9557


(Summary of changes)


`git branch -d feature/this_new_algorithm`


Deleted branch feature/this_new_algorithm (was 05e9557).


`git push origin develop`


## Release


Release branches has to be branched from develop. They must either increase the current version or add/change a letter. Ex: 1.2a


`git checkout -b release-1.2 develop`


`git commit -a -m "Bumped version number to 1.2"`


### To merge the release branch


`git checkout master`


Switched to branch 'master'


`git merge --no-ff release-1.2`


Merge made by recursive.
(Summary of changes)


> Tag has to be given for the new release
> `git tag -a 1.2`
>
>
> Same release branch has to be merged to develop branch as well!
> `git checkout develop`

Switched to branch 'develop'


`git merge --no-ff release-1.2`


`git branch -d release-1.2`


## Hotfix


Hotfixes are the last minute changes that may occur in master branch. It should not involve any new feature. Only bug fixes or syntax changes.


`git checkout -b hotfix-1.2a master`


`git commit -a -m "Bumped version number to 1.2a"`


`git commit -m "Fixed severe production problem"`


### To merge hotfix branch


Merge to master


`git checkout master`


`git merge --no-ff hotfix-1.2a`


`git tag -a 1.2a`


Merge to develop


`git checkout develop`


`git merge --no-ff hotfix-1.2a`


Delete hotfix branch


`git branch -d hotfix-1.2a`