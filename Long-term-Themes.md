## Target Features

1. Integrate git modes for library microservice. See [discussion #951](https://github.com/INTO-CPS-Association/DTaaS/discussions/951).
1. Kasm Ubuntu-based docker container with five services: terminal, file server (cloudcmd), VSCode server, Jupyter Lab, and VNC. These are to be used as user workspaces.
1. Keep support for relative paths in DTs. This means that all of user assets need to be cloned when a DT is executed in DevOps pipeline.
1. Create examples of job and service DTs using DevOps features
    1. Potentially using runner + nanomq + piston + Apache airflow
1. Config generation and validation from dtaas pip package.
1. Support git and seaweed modes in libms. Integrate with gitlab for closed loop DevOps execution.
1. Runner server package
    1. Integrate async execution, reporting and clean up of orphan processes
    1 Integrate MQTT protocol
    1. Make runner package cross-platform [see issue #637](https://github.com/INTO-CPS-Association/DTaaS/issues/637)
    1. JWT-based authentication
    1. Integrate nanomq
    1. Clean up all the child processes
1. Fully functional runner client package (use MQTT).
1. Feature complete CLI for admin tasks. Tasks to be taken care of are: install, uninstall, backup and update. Python frameworks to be used for the CLI.
1. Complete code coverage for tests. Feature tests at the top-level of the application.
1. Feature complete DT Lifecycle manager and DT Configuration Validator microservices.
1. Gitlab compliant GraphQL API for library microservice
1. Kubernetes based execution manager. The execution manager should be able to manage DTs running inside docker containers.
1. Keep support for relative paths in DTs. This means that all of user assets need to be cloned when a DT is executed in DevOps pipeline.
1. Use [Beacon API](https://developer.mozilla.org/en-US/docs/Web/API/Beacon_API) to collect metrics especially from react client website. However, make it optional first at the admin level and second at the user level. User must have a choice for GDPR compliance.

## Client Features

1. **DT Execute** Tab
    * Bring out preview code into stable code base
    * Implement concurrent execution of same DT- write a driver file (to be useful for platform performance measurements)
    * Add UI for concurrent execution
    * Concurrent execution on
        * different runners
        * different backends - Gitlab DevOps and Azure / remote docker daemon / kubernetes / onrender
    * Download option for execution logs
1. Reconfigure and execute DTs while keeping old history
1. **DT Manage** Tab
    * Bring out preview code into stable code base
    * Add option to save DT version with **Reconfigure** button; the version information is to be saved as git tag.
    * Delete all versions (i.e. all related tags) when deleting a DT
1. Move the typescript code of **DT Manage** and **DT Execute** tabs into an npm package named `@into-cps-association/dt-gitlab`. Remember to place it inside `servers/execution/backends/gitlab`.
1. **DT Execute** Tab
    * Provide option to execute a specific version of a DT
1. **DT Create** Tab
    * Bring out preview code into stable code base
    * Clean up the interface of **DT Assets** (side bar)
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
1. Put in all the required installation files (`deploy/docker`, `deploy/config` and `deploy/services`) in templates directory of the CLI.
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

## ML Workspace

* Rebuild the docker image using the latest forks so that
    - the library are updated
    - use the slim version of ML workspace images to see if the problems are less
    - to only include Terminal, VS Code, Jupyter Lab, Jupyter Notebook (with required libraries, kernels reinstalled)
* Problems seen so far (only with ml-workspace but not with ml-workspace-minimal):
    - the docker container loses network connectivity after three days (this is not the case on vagrant machines)
    - the terminal tool doesn't seem to have the ability to refresh itself. If there is an issue, the only solution is to close and reopen the terminal from "open tools" drop down of notebook
    - terminal app does not show at all after some time: terminal always comes if it is open from drop-down menu of Jupyter Notebook, but not as a direct link.
* ml-workspace-minimal only slows down after ten days or so.
    * The completed processes within docker containers become zombies (defunct state). This is because of the absence of init service within docker containers which usually cleans up the zombie process.
* Tools that must run in the new container are: [Prosys OPC-UA server](https://www.prosysopc.com/opcua/apps/JavaServer/dist/5.4.6-148/prosys-opc-ua-simulation-server-linux-x64-5.4.6-148.sh), GNU Octave 8.4
* Add Jupyter debuggers and most useful VSCode server extensions in the docker image
* Build docker stacks for different workspace container images needed by the users

## Gitlab

* The logout on gitlab does not effect the logged in status on the react app. Gitlab does not have the capability to make a webhook call to oauth end points for logging them out.
* Two concurrent sessions at different instances of DTaaS do not work properly with OAuth. The OAuth for the instance launched next takes the OAuth configuration from the first application.

## Security

* Secure folders for all user folders. Generate security keys and use them to encrypt user folders on the server. Only users with their keys can see the files but no one else can.
* Provide SSH access to user workspaces. Users can complete the development on their desktops and then push assets to user workspace (use TCP proxy servers - HA Proxy or Traefik)
* Use port access feature of ml-workspace to provide access to different DT Runners running in user workspace.
* Create skeleton OAuth server (using authentik) for setting up authentication server to be used for 1) tests and 2) simpler local installation scenarios

## Documentation

* The markdown to html is good, but not markdown to html to pdf. The mathematical expressions are missing from the pdf documentation. The notices/warnings/tips etc. are not rendered correctly as well.

## Installation

* Complete application released as Kubernetes Helm Chart
* All installation managed through the python package
* Upgrade Windows installation scripts and fix pre-commit hooks (see [issue 635](https://github.com/INTO-CPS-Association/DTaaS/issues/635) and [PR 635](https://github.com/INTO-CPS-Association/DTaaS/pull/636))

## Other priorities

* Integrate **Thingsboard** and **thingsboard-gateway** into the DTaaS. Prefer these two over Eclipse Ditto / Hono.
