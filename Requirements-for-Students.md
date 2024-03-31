This is page is written from the software development perspective. Your official project may have a set of requirements borrowed from different topics.

## Website frontend for DTaaS Platform

1. Add logger
1. Update profile based on OAuth details
1. A working OAuth server to be for the project. Useful for tests of client and traefik-forward auth. Use either [node-oidc-provider](https://github.com/panva/node-oidc-provider) or Python [authlib](https://github.com/lepture/authlib)
1. Reuse the state upon page refresh in the same tab or a different tab
1. Verify and automate playwright tests (use on-premise gitlab instance)
1. Make sure that the playwright results can be parsed by codecov
1. DT -> Analysis page: use asset-cart code to show display of twins. Have three buttons: README, more. When more is clicked, files show up on side panel and a preview iframe shows up on the right. Any selected file shows up on the right.
1. Link visualization notebooks and their outputs on the Digital Twins -> Analyze tab
1. Integrate the components created in [asset-cart](https://github.com/INTO-CPS-Association/DTaaS/tree/asset-cart) with the Digital Twins -> Analyze tab
1. Integrate the components created in [asset-cart](https://github.com/INTO-CPS-Association/DTaaS/tree/asset-cart) with the Digital Twins -> Execute tab
1. Validate build/env.js using [ajv](https://ajv.js.org/)
1. Make the react website work for single default user without authentication


## Visualization Techniques for Digital Twins

1. Convert co-sim notebook to Marimo
1. Show an editable table in the notebook
1. Create charts with two y-axes for the same sample data
1. Export the notebook as html. (These html files will be displayed in website frontend)
1. Setup an execution script for auto running the notebook

## Library (Reusable Assets) Microservice for Digital Twin as a Service Platform

1. Complete end-to-end tests on github actions. ([issue #218](https://github.com/INTO-CPS-Association/DTaaS/issues/218))
1. Make the microservice API compliant with Gitlab API.
1. Make sure that the gitlab mode works for library microservice.
1. Complete end-to-end tests with traefik on github actions.


## Execution Infrastructure

1. Docker compose for the project - core, services and combined
1. Create [vagrant](https://www.vagrantup.com/) or Virtualbox virtual machine for the project
1. Rebuild [kasmweb/desktop:1.11.0](https://hub.docker.com/r/kasmweb/desktop) for multi-user environment
1. Replace [ml-workspace-minimal](https://hub.docker.com/r/mltooling/ml-workspace-minimal) with [kasmweb/desktop:1.11.0](https://hub.docker.com/r/kasmweb/desktop)
1. Set [resource constraints](https://docs.docker.com/compose/compose-file/05-services/) on containers to support more users
1. Benchmark the performance of docker containers
1. Build docker stacks for different containers needed by the project
