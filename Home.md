# ACCESS‐NRI MOM6 wiki
This is the [ACCESS-NRI](https://www.access-nri.org.au) fork of the MOM6 Ocean Model.

The canonical MOM6 repository is here: https://github.com/mom-ocean/MOM6

## Fork Management

The default `dev/access` branch in this fork tracks the canonical MOM6 repository. Changes are accumulated in `dev/access` prior to being proposed upstream. The process for proposing changes is as follows:
- Sync the `dev/access` branch with upstream
- Checkout a feature branch from `dev/access` and make your changes
- Submit a PR to merge your feature branch into `dev/access`.

The maintainers of this repo will periodically submit PRs to merge the accumulated changes in `dev/access` upstream to the canonical MOM6 repository.

Rejected changes cannot be included in `dev/access` since it is important that `dev/access` shares a common history with upstream and with other MOM6 development centres. Rejected changes will need to be maintained in other branches, forks or in patch files.
