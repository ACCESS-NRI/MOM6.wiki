# ACCESS‐NRI MOM6 wiki
This is the [ACCESS-NRI](https://www.access-nri.org.au) fork of the canonical MOM6 Ocean Model ["mom-ocean"](https://github.com/mom-ocean/MOM6). 

## Why is this needed?
This workflow has been developed to enable ACCESS-NRI to be a MOM6 node whilst having flexibility to have releases that differ from the Mom-ocean repository. The aspiration is to stay as close to the MOM-ocean upstream as possible, contributing to development and always having a common parent with mom-ocean.

### Potential issues and constraints:
* Acceptance of PRs on MOM-OCEAN takes time and we want to be able to add commits to our local configurations whilst we are waiting for feedback;
* MOM-OCEAN is updated whilst we are developing a new feature which creates conflicts;
* MOM-OCEAN doesn’t accept part of our pull request and we wish to retain some parts for ACCESS-NRI releases;
* Want to avoid re-writing history on release code.

## Fork Management

### Repository overview
There are four kind of repositories/branches:
1. [mom-ocean main branch](https://github.com/mom-ocean/MOM6). Upstream canonical MOM6 repository. Constraint: History must be “clean” (no re-writing), needs to be relatable to one of our branches such that we can do edits on it.
1. dev/access. The default `dev/access` branch in this fork tracks the `main` branch of canonical MOM6 repository. Changes are accumulated in `dev/access` prior to being proposed upstream ACCESS-NRI fork of mom-ocean main that is merged into from specialist dev forks when development work is done. **History will be re-written at times on this branch so code should not be released on it**. 
1. dev-access-candidate-YYYYMMDD. ACCESS-NRI development branch that points to commits in “dev/access” to facilitate development work of a specific feature. 
1. rel/0.nn.p. ACCESS-NRI branch that enables Australian releases of: i) mom-ocean rejected code and ii) allows work to progress whilst waiting for PR approval. Release branches must have a common parent on mom-ocean. nn is the major release and p is the “point” release, nn starts at 0 and p starts at 1.

### workflow
The process for proposing changes is as follows:
- Open an issue describing the need and context for your changes.
- Sync the `dev/access` branch with `mom-ocean/MOM6:main`. If there are no conflicts, this can be done using the "Sync fork" button from the [Github web UI](https://github.com/ACCESS-NRI/MOM6/tree/dev/access). If there are conflicts, they will need to be resolved at the command line - see the [Github docs on syncing a fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork).
- Checkout a feature branch `dev-access-candidate-YYYYMMDD` from `dev/access` and make your changes.
- Submit a PR to merge your feature branch into `dev/access`.

The maintainers of this fork will periodically submit PRs to `mom-ocean/MOM6:main` to merge the accumulated changes in `dev/access`. 

Rejected changes cannot be included in `dev/access` since it is important that `dev/access` shares a common history with upstream and other MOM6 development centres. This means that in the case of rejected changes:
- those changes will need to be disregarded, released on a release branch or moved to a new dev branch.
- the `dev/access` branch will need to be reset to upstream.

## Worked examples
Here's some example with Git DAGs. MOM-Ocean has say 3 commits:
```mermaid
%%{init: { 'logLevel': 'debug', 'theme': 'base', 'gitGraph': {'showBranches': true, 'showCommitLabel':true,'mainBranchName': 'Mom-Ocean'}} }%%
      gitGraph
        branch dev/access
        checkout Mom-Ocean
        commit id:"A"
        commit id:"B"
        commit id:"C"
```

Sync the dev/access branch with mom-ocean/MOM6:main. Create a dev-access branch, e.g. `dev-access-candidate-20240901`, create changes and then merge back into `dev/access`
```mermaid
%%{init: { 'logLevel': 'debug', 'theme': 'base', 'gitGraph': {'showBranches': true, 'showCommitLabel':true,'mainBranchName': 'dev/access'}} }%%
      gitGraph
        checkout dev/access
        commit id:"A"
        commit id:"B"
        commit id:"C"
        branch dev-access-candidate-20240901
        checkout dev-access-candidate-20240901
        commit id: "D"
        commit id: "E"
        checkout dev/access
        merge dev-access-candidate-20240901

```

This may occur with multiple development branches, e.g.

```mermaid
%%{init: { 'logLevel': 'debug', 'theme': 'base', 'gitGraph': {'showBranches': true, 'showCommitLabel':true,'mainBranchName': 'mom-ocean'}} }%%
      gitGraph
        checkout mom-ocean
        commit id:"A"
        commit id:"B"
        commit id:"C"
        branch dev/access
        checkout dev/access
        branch dev-access-candidate-20240901
        branch dev-access-candidate-20241020
        checkout dev-access-candidate-20241020
        commit id: "D"
        commit id: "E"
        checkout dev/access
        merge dev-access-candidate-20241020
        checkout dev-access-candidate-20240901
        commit id: "F"
        commit id: "G"
        checkout dev/access
        merge dev-access-candidate-20240901
```

In the above example, what remains is to put a PR to put new features upstream, if all changes are accepted then:
```mermaid
%%{init: { 'logLevel': 'debug', 'theme': 'base', 'gitGraph': {'showBranches': true, 'showCommitLabel':true,'mainBranchName': 'mom-ocean'}} }%%
      gitGraph
        checkout mom-ocean
        commit id:"A"
        commit id:"B"
        commit id:"C"
        branch dev/access
        checkout dev/access
        branch dev-access-candidate-20240901
        branch dev-access-candidate-20241020
        checkout dev-access-candidate-20241020
        commit id: "D"
        commit id: "E"
        checkout dev/access
        merge dev-access-candidate-20241020
        checkout dev-access-candidate-20240901
        commit id: "F"
        commit id: "G"
        checkout dev/access
        merge dev-access-candidate-20240901
        checkout mom-ocean
        merge dev/access id:"H"
```

In the situation where some of the changes are rejected from the PR, if needed they can go back on a new dev branch (commit "I" below). Note that releases must be on their own branch and must have a common parent with Mom-Ocean:

```mermaid
%%{init: { 'logLevel': 'debug', 'theme': 'base', 'gitGraph': {'showBranches': true, 'showCommitLabel':true,'mainBranchName': 'mom-ocean'}} }%%
      gitGraph
        checkout mom-ocean
        commit id:"A"
        commit id:"B"
        commit id:"C"
        branch dev/access
        checkout dev/access
        branch dev-access-candidate-20240901
        branch dev-access-candidate-20241020
        checkout dev-access-candidate-20241020
        commit id: "D"
        commit id: "E"
        checkout dev/access
        merge dev-access-candidate-20241020
        checkout dev-access-candidate-20240901
        commit id: "F"
        commit id: "G"
        checkout dev/access
        merge dev-access-candidate-20240901
        branch rel/0.n
        checkout rel/0.n        
        commit id: "v0.1" tag: "v0.1"
        checkout mom-ocean
        merge dev/access id:"H"
        branch dev-access-candidate-20241120
        checkout dev-access-candidate-20241120
        commit id: "I"
        branch rel/1.n        
        commit id: "v1.1" tag: "v1.1"
        commit id: "v1.2" tag: "v1.2"
        checkout dev-access-candidate-20241120
        commit id: "J"

```   

As Mom-ocean receives updates from elsewhere, they will eventually be pulled into dev/access and the cycle can begin again:
`dev/access`
```mermaid
%%{init: { 'logLevel': 'debug', 'theme': 'base', 'gitGraph': {'showBranches': true, 'showCommitLabel':true,'mainBranchName': 'mom-ocean'}} }%%
      gitGraph
        checkout mom-ocean
        commit id:"A"
        commit id:"B"
        commit id:"C"
        branch dev/access
        checkout dev/access
        branch dev-access-candidate-20240901
        branch dev-access-candidate-20241020
        checkout dev-access-candidate-20241020
        commit id: "D"
        commit id: "E"
        checkout dev/access
        merge dev-access-candidate-20241020
        checkout dev-access-candidate-20240901
        commit id: "F"
        commit id: "G"
        checkout dev/access
        merge dev-access-candidate-20240901
        branch rel/0.n
        checkout rel/0.n        
        commit id: "v0.1" tag: "v0.1"
        checkout mom-ocean
        merge dev/access id:"H"
        branch dev-access-candidate-20241120
        checkout dev-access-candidate-20241120
        commit id: "I"
        branch rel/1.n        
        commit id: "v1.1" tag: "v1.1"
        commit id: "v1.2" tag: "v1.2"
        checkout dev-access-candidate-20241120
        commit id: "J"
        checkout mom-ocean
        commit id: "K"
        commit id: "L"
        checkout dev/access
        merge mom-ocean

```

Caveat, PRs to upstream are possibly submitted from "PR candidate" branches named `PRcandidate-YYYYMMDD` so that dev/access can continue during the review process (which can be slow).

## Reviewing/testing PR candidates from other centres

New temporary branches should be created for testing PRs submitted to `mom-ocean/MOM6:main` from other centres.

For example, to create a branch to test [this PR](https://github.com/mom-ocean/MOM6/pull/1621):

```bash
git remote add ncar git@github.com:NCAR/MOM6.git
git fetch ncar
git checkout dev/ncar-candidate-240319
git push origin dev/ncar-candidate-240319
```

Test branches should be deleted once the PR is closed.