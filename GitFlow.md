# GitFlow

Is a branching model for Git, a distributed version control system. GitFlow provides a structured and organized workflow for managing software development using Git. It is designed to facilitate maintenance, integration and the release of new versions of a project.

### Main Branches

* master: This is the main production branch, representing the official release history.
* develop: This is the main development branch, where all the new features are merged.

### Workflow

The GitFlow workflow follows these steps:
#### **Feature** 
1. Start a new feature: When starting a new feature, branch off from the develop branch.
2. Finish a feature: When the feature is complete, merge it back into the develop branch.
   ##### Example
   `feature/nueva-caracteristica` a partir de:  `develop` se fusiona en `develop`

#### **Release** 

1. Start a release: When it's time to prepare for a new release, branch off from develop to create a release branch.
2. Finish a release: Once the release is ready, merge the release branch into both master and develop, and tag the master branch with the release version.
   ##### Example
   `release/x.y.z` a partir de: `develop` y se fusiona en `master`y`develop`

#### **Hotfix** 

1. Start a hotfix: If a critical issue is found in the production environment, branch off from master to create a hotfix branch.
2. Finish a hotfix: Once the hotfix is complete, merge it back into both master and develop, and tag the master branch with the hotfix version.

   ##### Example
   `hotfix/x.y.z+1` a partir de `master` y se fusiona en `master` y `develop`

### Benefits
The GitFlow workflow offers several benefits:

* Parallel Development: The develop and master branches allow for parallel development, with the develop branch being the integration point for new features.
* Release Staging: The release branch provides a dedicated environment for preparing, testing, and finalizing a new release.
* Hotfix Branching: The hotfix branch allows for quickly addressing critical issues in the production environment without interrupting the regular development process.
* Traceability: The clear branching structure and merge patterns make it easier to understand the development history and track the evolution of the codebase.