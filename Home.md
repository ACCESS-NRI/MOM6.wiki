# ACCESS‐NRI MOM6 wiki
This is the [ACCESS-NRI](https://www.access-nri.org.au) fork of the canonical MOM6 Ocean Model ["mom-ocean"](https://github.com/mom-ocean/MOM6). Authored: @chrisb13, @dougiesquire, @anton-seaice

# Why is this needed?
This workflow has been developed to enable ACCESS-NRI to be a MOM6 node whilst having flexibility to have releases that differ from the Mom-ocean repository. The aspiration is to stay as close to the MOM-ocean upstream as possible, contributing to development and always having a common parent with mom-ocean.


# Fork management overview 

1. When upstream changes are needed in ACCESS, create a new release branch (named YYYY.MM) that branches from the latest `mom-ocean:main`. [Set this new branch to be the default branch](https://github.com/ACCESS-NRI/MOM6/settings). 

1. If there are any local changes from the previous release that have not since been included upstream, re-apply onto the new release branch (usually via cherry-picking). 

1. Additional local changes can be made to the current release branch, ideally via PRs from feature branches. Local changes that are candidates for inclusion upstream can be cherry picked into dedicated PR candidate branches “nri-to-main-YYYYMMDD”.  

1. A new release branch is created when upstream changes are needed in ACCESS (return to step 1). Release branches are never merged and are retained.

```mermaid
%%{init: { 'logLevel': 'debug', 'theme': 'base', 'gitGraph': {'showBranches': true, 'showCommitLabel':true,'mainBranchName': 'mom-ocean', 'mainBranchOrder': '50'}} }%%
      gitGraph
        checkout mom-ocean 
        commit
        commit id: "B"
        branch 2025.05 order: 10
        checkout 2025.05
        commit id: "D"
        commit id: "E" type: HIGHLIGHT tag: "2025.05.001"
        commit id: "F"
        commit id: "G" type: HIGHLIGHT tag: "2025.05.002"
        checkout mom-ocean
        commit
        branch "nri-to-main-20250702" order: 60
        cherry-pick id: "F"
        checkout mom-ocean
        merge nri-to-main-20250702 
        commit id: "H"
        branch 2025.08 order: 5
        checkout 2025.08
        cherry-pick id: "D"
        checkout mom-ocean
        commit
        checkout 2025.08
        cherry-pick id: "E"
        checkout mom-ocean
        commit
        checkout 2025.08
        cherry-pick id: "G" 
        checkout mom-ocean
        commit
        checkout 2025.08
        commit id: "I" type: HIGHLIGHT tag: "2025.08.001"
```


# Specific guidance on tasks
## Test PRs from upstream (dev node work) 
## Support community users to do PRs to MOM-ocean 
## Develop features and submit them upstream 
## periodic pulling in of updates/changes from MOM-ocean 



