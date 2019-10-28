# General information

If you plan to contribute to the project, first a big thank you :1st_place_medal:. 
To be able to handle Pull requests (PRs) and other contributions, please adhere to the following rules and hints:

## Issues

- Please perform a basic search if a similar issue already exists. If this is the case please add additional information to the already existing issue, instead of creating a new one
- Every issue should follow the given templates
- Don't hesitate to create new issues, regardless if it is a feature or a bug

_Additional [internal steps and flows](https://confluence-public.open-xchange.com/display/COIPublic/Ticket+Flow) for Open Xchange employees._
 
## Git  

### Branch names

Please use the following naming scheme for branches:

- develop - Branch for continuous development (no direct pushes allowed)
- master- Stable branch for releases (no direct pushes allowed)
- issue-###_xxYyZz - Feature branches (### = issue number, xxYyZz = short camel case description of the issue)
- app-issue-###_xxYyZz - Feature branches in the plugin repository, which are only created because of an issue in the app (if no issue for the plugin exist, ### = issue number in the app repository, xxYyZz = short camel case description of the issue)
- plugin-issue-###_xxYyZz - Feature branches in the app repository, which are only created because on an issue in the plugin (if no issue for the app exists, ### = issue number in the plugin repository, xxYyZz = short camel case description of the issue)

_Open Xchange employees please be aware of this special case:_
- OT-### - Feature branches with no issue in the GitHub repository, but only a JIRA issue number (### = issue number in JIRA)

### Commit messages

Please use one of the following prefixes for commit messages:

- #123 - For ticket implementation (123 = GitHub ticket number)
- If no ticket exists (shouldn't be the case normally)
  - CLEANUP - For smaller ad hoc adjustments
  - BUILD - For build related issues
  - HOTFIX - For important bug fixes
  - DOCU - For documentation fixes

## Pull requests

TODO