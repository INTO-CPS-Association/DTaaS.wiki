This is page is written from the software development perspective. Your official project may have a set of requirements borrowed from different topics.

## DTaaS CLI

1. Add pyright and other quality checks
1. Adding setup for reading configuration from ____ and generating client, docker compose and traefik forward-auth config files
1. Better management of configuration and template files (see [issue](https://github.com/INTO-CPS-Association/DTaaS/issues/1455))
1. Release DTaaS application via CLI python package

## DTaaS Services CLI

1. Add pyright and other quality checks
1. Integrate Gitlab
1. Reset passwords for admin users
1. Add users to MongoDB and PostgreSQL
1. Move templates into CLI and remove unused code from parent directory of CLI (only `runner` directory remains)
1. Cross-platform package build
1. Add publish step to GitHub Actions

## Website frontend for DTaaS Platform

1. Add logger
1. Update profile based on OAuth details
1. A working OAuth server to be for the project. Useful for tests of client and traefik-forward auth. Use either [node-oidc-provider](https://github.com/panva/node-oidc-provider) or Python [authlib](https://github.com/lepture/authlib)
1. Reuse the state upon page refresh in the same tab or a different tab
1. Link visualization notebooks and their outputs on the Digital Twins -> Analyze tab
1. Make the react website work for single default user without authentication


## Visualization Techniques for Digital Twins

1. Convert co-sim notebook to Marimo
1. Show an editable table in the notebook
1. Create charts with two y-axes for the same sample data
1. Export the notebook as html. (These html files will be displayed in website frontend)
1. Setup an execution script for auto running the notebook

## Library (Reusable Assets) Microservice for Digital Twin as a Service Platform

1. Make the microservice API compliant with Gitlab API.
1. Complete end-to-end tests with traefik on github actions.


## Execution Infrastructure

1. Create [vagrant](https://www.vagrantup.com/) or Virtualbox virtual machine for the project
1. Rebuild [kasmweb/desktop:1.11.0](https://hub.docker.com/r/kasmweb/desktop) for multi-user environment
1. Replace [ml-workspace-minimal](https://hub.docker.com/r/mltooling/ml-workspace-minimal) with [kasmweb/desktop:1.11.0](https://hub.docker.com/r/kasmweb/desktop)
1. Benchmark the performance of docker containers
1. Build docker stacks for different containers needed by the project
