This is page is written from the software development perspective. Your official project may have a set of requirements borrowed from different topics.

## DTaaS CLI

1. Better management of configuration and template files (see [issue](https://github.com/INTO-CPS-Association/DTaaS/issues/1455))
1. Add service version numbers (ex: `intocps/dtaas-web:1.1.0`) into dtaas.toml and make `dtaas admin upgrade`
1. Create gitlab project for new users
1. Add users with and without resource limits
1. Update OIDC config for services after install using `dtaas admin update --config`
1. Multiple iterations are needed for integrated GitLab-based installation

    ```bash
    (.venv) ➜ dtaas generate-deployment --type secure-server-gitlab --force
    Warning: 'your_client_id_here' not substituted in config/.env
    Warning: 'your_random_secret_key_here' not substituted in config/.env
    Warning: 'your_client_secret_here' not substituted in config/.env
    TLS certificates copied to certs: fullchain.pem, privkey.pem.
    Project files for 'secure-server-gitlab' generated successfully
    ```

    Same observation is true for Keycloak-based installation as well.

1. Use `dtaas admin update` to update the config of client, libms, traefik-forward-auth, traefik services.
1. Support `dtaas admin status` and `dtaas admin pause` (should this be `stop`)?
1. Selection of starting users from additional users. If this is not done,
   the add user is adding multiple containers for the same user

## DTaaS Services CLI

1. Update TLS certs
1. Backup and upgrade services
1. Create gitlab project for new users
1. GitLab OAuth integration for Thingsboard, Grafana
1. Migrate user addition from docker command execution to API calls

## Website frontend for DTaaS Platform

1. Add logger
1. Update profile based on OAuth details
1. A working OAuth server to be for testing project. Useful for tests of client and traefik-forward auth. Use either [node-oidc-provider](https://github.com/panva/node-oidc-provider) or Python [authlib](https://github.com/lepture/authlib). It might be best to just use Dex IdP.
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

1. Benchmark the performance of docker containers
1. Build docker stacks for different containers needed by the project
