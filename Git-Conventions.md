# Branches:

###  main:
* The main branch is the branch where the Minimal Viable Product will be pushed to.
* The only branch allowed to merge to the main branch is develop.
* When merging from develop to main it must have been reviewed by at least two collaborators.
* When merging from develop to main there must be zero mergeconflicts.
* When merging from develop to main there must be zero open reviews on the pullrequest.

### develop:
* Develop is the default branch for adding everything together before it goes to main.
* All branches are allowed to merge to develop.
* When merging to develop the feature must have been tested on the feature branch with develop pulled.
* When merging to develop it must have been reviewed by at least one collaborator.
* When merging to develop there must be zero mergeconflicts.
* When merging to develop must be zero open reviews on the pullrequest.

### feature branch:
* Feature branches are the branches in which you create features from userstories.
* 

# Git naming conventions:
* Directory names are PascalCase, while the branch name is camelCase. 

***

* Feature branch names must have a capital on Feature and the name of the feature is in camelCase.
> Example:  Feature/featureName
* Bug branch names must have a capital on Bug and the name of the but is in camelCase.
> Example: Bug/bugName