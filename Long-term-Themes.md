## Target Features

1. Keep support for relative paths in DTs. This means that all of user assets need to be cloned when a DT is executed in DevOps pipeline.
1. Create examples of job and service DTs using DevOps features
    1. Potentially using runner + nanomq + piston + Apache airflow
1. Config generation and validation from dtaas pip package.
1. Feature complete CLI for admin tasks. Tasks to be taken care of are: install, uninstall, backup and update. Python frameworks to be used for the CLI.
1. Feature complete DT Lifecycle manager and DT Configuration Validator microservices.
1. Support S3, git and seaweed modes in libms. Integrate with gitlab for closed loop DevOps execution.
1. Integrate git modes for library microservice. See [discussion #951](https://github.com/INTO-CPS-Association/DTaaS/discussions/951).
1. Runner server package
    1. Integrate async execution, reporting and clean up of orphan processes
    1 Integrate MQTT protocol
    1. Make runner package cross-platform [see issue #637](https://github.com/INTO-CPS-Association/DTaaS/issues/637)
    1. JWT-based authentication
    1. Integrate nanomq
    1. Clean up all the child processes
1. Fully functional runner client package (use MQTT).
1. Complete code coverage for tests. Feature tests at the top-level of the application.
1. Gitlab compliant GraphQL API for library microservice
1. Kubernetes based execution manager. The execution manager should be able to manage DTs running inside docker containers.
1. Keep support for relative paths in DTs. This means that all of user assets need to be cloned when a DT is executed in DevOps pipeline.
1. Use [Beacon API](https://developer.mozilla.org/en-US/docs/Web/API/Beacon_API) to collect metrics especially from react client website. However, make it optional first at the admin level and second at the user level. User must have a choice for GDPR compliance.
1. Explore container candidates for lightweight oauth server ([Ory](https://www.ory.com/open-source), [oauth2-proxy](https://oauth2-proxy.github.io/oauth2-proxy/), [casdoor](https://github.com/casdoor/casdoor), [oidc-server-mock](https://github.com/Soluto/oidc-server-mock), [listing](https://oauth.net/code/))
    * can also use lightweight servers such as [node-oidc-server](https://github.com/panva/node-oidc-provider), [node-oauth2-server](https://github.com/node-oauth/node-oauth2-server), [node-oauth-server](https://github.com/oauthjs/node-oauth2-server) - a bit outdated
1. Upgrade container images in DTaaS docker installation
1. Make DTaaS multi-architecture / platform

## Client Features

1. **DT Execute** Tab
    * Implement driver file for collecting performance measurements of concurrent execution of same and different DTs
1. **DT Manage** Tab
    * Bring out preview code into stable code base
1. Move the typescript code of **DT Manage** and **DT Execute** tabs into an npm package named `@into-cps-association/dt-automation`. Remember to place it inside `servers/execution/automation`.
1. **DT Execute** Tab
    * Provide option to execute a specific version of a DT
1. **DT Create** Tab
    * Bring out `preview/route/digitaltwins/editor` code into stable code base
    * Bring out preview code into stable code base
    * Clean up the interface of **DT Assets** (side bar)
1. **DT Manage** Tab
    * Add option to save DT version with **Reconfigure** button; the version information is to be saved as git tag.
    * Delete all versions (i.e. all related tags) when deleting a DT
1. **DT Execute** Tab
    * Concurrent execution on
        * different backends - Gitlab DevOps and Azure / remote docker daemon / kubernetes / onrender
    * Download option for execution logs
1. **DT Configuration** (business logic for **DT Create** and **DT Manage** pages)
    * Add yaml validator for all the `.gitlab-ci.yml` files
    * Validate yaml of DT config specific to DTaaS
    * Convert DT config of DTaaS to `.gitlab-ci.yml` files
1. **File Explorer** on **Workbench**
    * Uses gitlab backend
    * Reuse React components of the library page
    * Add **View** button for exploring directory of an asset
    * Use **glb viewer** for showing glb files

## CLI Features

1. Add compose and `dtaas.toml` files in `cli` package. See[this example](https://github.com/INTO-CPS-Association/simulation-bridge/blob/main/pyproject.toml#L11). Use these for generating the required files.
1. Update help text with emoji and examples.
1. Put all the required compose files in `templates/cli` directory and add it to the installation package.
1. Add the `tls=true` field to select appropriate compose files. The `server-dns=localhost` to distinguish production or localhost installations. Users don't need to select a compose file. CLI can select the right one. 
1. Use single compose file with different profiles. Use yaml [anchors, aliases and extensions](https://medium.com/@kinghuang/docker-compose-anchors-aliases-extensions-a1e4105d70bd) to remove duplication. This idea is applicable to compose files in other parts of the code base as well.
1. Put in all the required installation files (`deploy/docker`, `deploy/config` and `deploy/services`) in templates directory of the CLI. Use [copier](https://copier.readthedocs.io/en/stable/) for managing template copies.
1. Manage config file with 
   ```
   dtaas admin config generate [--output FILE]
   dtaas admin config validate [FILE]
   dtaas admin config show
   ```
   The client, compose, forward-auth, service configs need to be generated and validated.


Give a template config to use with the command `dtaas admin [-c | --config] [install | uninstall | status] `.
1. Use Gitlab API to create / delete new users.
1. Replace sub-process based user management with [python on whales](https://gabrieldemarmiesse.github.io/python-on-whales/sub-commands/compose/)

**Note**: The CLI follows design principles of [azure CLI](https://learn.microsoft.com/en-us/cli/azure/reference-index?view=azure-cli-latest), suggestions from [CLI guidelines](https://clig.dev/) and [12 factor CLI apps](https://www.charlesreid1.com/wiki/12_Factor_CLI_Apps).


## Gitlab

* The logout on gitlab does not effect the logged in status on the react app. Gitlab does not have the capability to make a webhook call to oauth end points for logging them out.
* Two concurrent sessions at different instances of DTaaS do not work properly with OAuth. The OAuth for the instance launched next takes the OAuth configuration from the first application.

## Security

* Secure folders for all user folders. Generate security keys and use them to encrypt user folders on the server. Only users with their keys can see the files but no one else can.
* Provide SSH access to user workspaces. Users can complete the development on their desktops and then push assets to user workspace (use TCP proxy servers - HA Proxy or Traefik). Perhaps a lightweight DTaaS (git) agent on user desktops can push the assets to gitlab which are then auto-downloaded into the user workspace.
* Migrate npm publish of GitHub Actions to [trusted publishing](https://docs.npmjs.com/trusted-publishers)

## Documentation

* The markdown to html is good, but not markdown to html to pdf. The mathematical expressions are missing from the pdf documentation. The notices/warnings/tips etc. are not rendered correctly as well.

## Installation

* Complete application released as Kubernetes Helm Chart
* All installation managed through the python package
* Upgrade Windows installation scripts and fix pre-commit hooks (see [issue 635](https://github.com/INTO-CPS-Association/DTaaS/issues/635) and [PR 635](https://github.com/INTO-CPS-Association/DTaaS/pull/636))

## Other priorities

* Integrate **Thingsboard** and **thingsboard-gateway** into the DTaaS. Prefer these two over Eclipse Ditto / Hono.
