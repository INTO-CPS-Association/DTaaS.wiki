This is page is written from the software development perspective. Your official project may have a set of requirements borrowed from different topics.

## Website frontend for DTaaS Platform
1. Update the library page with tabs ([issue #98](https://github.com/INTO-CPS-Association/DTaaS/issues/98))
    * Contributors: Emre and Cesar
1. Create react website package step ([issue #277](https://github.com/INTO-CPS-Association/DTaaS/issues/277))
    * Contributors: Emre and Cesar
1. Upgrade all the npm packages.  ([issue #108](https://github.com/INTO-CPS-Association/DTaaS/issues/108))
1. Make the yarn commands cross-platform. ([issue #298](https://github.com/INTO-CPS-Association/DTaaS/issues/298))
1. Remove terminal icon from Workbench page.
1. Make the react website work for single default user without authentication
1. Link visualization notebooks and their outputs on the Digital Twins -> Analyze tab
1. Integrate the components created in [asset-cart](https://github.com/INTO-CPS-Association/DTaaS/tree/asset-cart) with the Digital Twins -> Analyze tab
1. Integrate the components created in [asset-cart](https://github.com/INTO-CPS-Association/DTaaS/tree/asset-cart) with the Digital Twins -> Execute tab
1. Validate build/env.js using [ajv](https://ajv.js.org/)


## Visualization Techniques for Digital Twins
1. Create sample notebook ([issue #99](https://github.com/INTO-CPS-Association/DTaaS/issues/99))
    * Contributors: Yohan and Ramon
1. Create charts with two y-axes for the same sample data
1. Export these plots to disk in png and pdf format
1. Show an editable table in the notebook
1. Export the notebook as html. (These html files will be displayed in website frontend)
1. Setup an execution script for auto running the notebook

## Library (Reusable Assets) Microservice for Digital Twin as a Service Platform

1. Document HTTP queries ([issue #104](https://github.com/INTO-CPS-Association/DTaaS/issues/104)) - **Completed by Linda**
1. Upgrade all the npm packages ([issue #109](https://github.com/INTO-CPS-Association/DTaaS/issues/109)) - **Completed by Oliver, Mads and Nicklas**
1. Publish npm package on verdaccio/verdaccio private npm registry ([issue #106](https://github.com/INTO-CPS-Association/DTaaS/issues/106))  - **Completed by Linda and Mads**
1. Publish npm package from github action to github registry. The package need to be published as "@into-cps-association/libms" on github registry. ([issue #217](https://github.com/INTO-CPS-Association/DTaaS/issues/217)) - **Completed by Linda and Mads**
1. Complete end-to-end tests on github actions. ([issue #218](https://github.com/INTO-CPS-Association/DTaaS/issues/218))
    * Contributors: Oliver and Nicklas
1. Add .git-hooks for libms, [markdownlint](https://stackoverflow.com/questions/74319856/how-to-handle-wide-markdown-tables-and-line-length-checks-in-pre-commit). Remember to fix [issue #111](https://github.com/INTO-CPS-Association/DTaaS/issues/111)
    * Contributors: Linda and Mads
1. Integrate traditional file server into the microservice using [cloudcmd](https://cloudcmd.io/)
1. Make the microservice API compliant with Gitlab API.
1. Serve large file upon request.
1. Save large files sent by the users.
1. Complete end-to-end tests with traefik on github actions.

## Execution Infrastructure

1. Replace [ml-workspace](https://hub.docker.com/r/mltooling/ml-workspace) with [ml-workspace-minimal](https://hub.docker.com/r/mltooling/ml-workspace-minimal) ([issue #107](https://github.com/INTO-CPS-Association/DTaaS/issues/107))
    * Contributors: Manzoor, and Omar
1. Rebuild [kasmweb/desktop:1.11.0](https://hub.docker.com/r/kasmweb/desktop) for multi-user environment
1. Replace [ml-workspace-minimal](https://hub.docker.com/r/mltooling/ml-workspace-minimal) with [kasmweb/desktop:1.11.0](https://hub.docker.com/r/kasmweb/desktop)
1. Docker compose for the project - core, services and combined
1. Benchmark the performance of docker containers
1. Build docker stacks for different containers needed by the project
1. Create [vagrant](https://www.vagrantup.com/) virtual machine for the project