# repository-automator
A workflow-driven automator for repository setup through GitHub Actions

## What's this project about
`repository-automator` is an **Infrastructure-as-Code** agent that helps the setup of new GitHub repositories, in order to pre-configure a development environment.
Any repository generated from a suitable template will trigger a GitHub Actions workflow, that automatically provides the following features ready for use:
- Default values for *labels* and *milestones*
- GitHub Projects board with pre-configured *views*, *fields* and *automations*
- GitHub Wiki and GitHub Pages deployment environment:
    - Any Markdown (or similar) documentation file under the `docs` folder will be deployed to the Wiki
    - Any *code documentation* (generated via Doxygen, Javadocs or others) will be published to Pages

To allow for code documentation to be generated on any language/framework of choice, different dedicated templates (with pre-configured *docgen* toolchains that generate the HTML files) will be provided.
Other GitHub Actions workflows will also be provided, in order to allow manual sync-up requests to `repository-automator` or listen to updates from it when/if necessary.

## Automation
Any repository generated with a suitable template will run a setup configuration GitHub Actions workflow, used to trigger a `workflow_dispatch` trigger for another GitHub Action workflow in this repository, which in response generates the whole development environment.

The entire automation setup for a new repository is the following:

### Generate metadata
There's currently some level of duplication for defining a list of *default values* for the repository organization tools.
For this reason, any template used together with this automation agent will assume the following *single-source-of-truth* configuration values:
- **Issue fields** and **issue types** from the organization profile
- **Issue statuses** from the repository metadata
- *Default values* for **labels**, **milestones** and **views** from the respective YAML config files

> [!NOTE]
> **Issue status** values are currently statically defined and not customizable.
> However, they're *subject to change* and possibly *subject to extension of purpose*:
> - Pull requests already feature `planning_status` internal metadata, with the same values and meaning - the same internal system is possibly being extended to PRs already
> - Issue statuses can be fetched via GraphQL APIs, meaning they're probably intended to be used as *repository-level* configurable values
> 
> For this reason, a new YAML config file for such default values should be considered in the future.
> Alternatively, the currently configured values for *this* repository could be used instead, and reflected on the new repository during setup, replacing the whole YAML configuration system.

### Repository configuration
- Set the default values for issue/PR labels and milestones
- Set the default issue views

### GitHub Projects
- Create a new GitHub Projects board linked directly to the new repository
- Set the values for the default `Status` field on the GitHub Projects board using the issue types configured at *organization-profile level*
- Set every issue field as a valid field on the GitHub Projects board
- Set default views for the GitHub Projects board using YAML config files

### GitHub Pages
- Use the existing API to activate GitHub Pages on the new repository
