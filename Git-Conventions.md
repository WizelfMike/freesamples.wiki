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
Directory names are PascalCase, while the branch name is camelCase. 

* When working on a feature the directory name is Feature. 
> Example:  Feature/featureName
* When working on art the directory name is Art.
> Example: Art/artName
* When working on a bug the directory name is Bug.
> Example: Bug/bugName

# Pull request conventions:
* Before making a pull request the feature must have been tested with develop pulled to the feature branch.
* 