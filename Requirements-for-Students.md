## DTaaS CLI

1. Create gitlab project for new users
1. Update TLS certs
1. Add users with and without resource limits
1. Add service version numbers (ex: `intocps/dtaas-web:1.1.0`) into dtaas.toml and make `dtaas admin upgrade`
1. Use `dtaas admin update --config` to update the config of client, libms, traefik-forward-auth, traefik services.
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

1. Support `dtaas admin status` and `dtaas admin pause` (should this be `stop`)?
1. Selection of starting users from additional users. If this is not done,
   the add user is adding multiple containers for the same user

## DTaaS Services CLI

1. Create gitlab project for new users
1. Update TLS certs
1. Backup and upgrade services
1. Create gitlab project for new users
1. GitLab OAuth integration for Thingsboard, Grafana
1. Migrate user addition from docker command execution to API calls

## Website frontend for DTaaS Platform

1. Update profile based on OAuth details
1. A working OAuth server to be for testing project. Useful for tests of client and traefik-forward auth. Use either [node-oidc-provider](https://github.com/panva/node-oidc-provider) or Python [authlib](https://github.com/lepture/authlib). It might be best to just use Dex IdP.
1. Reuse the state upon page refresh in the same tab or a different tab
1. Link visualization notebooks and their outputs on the Digital Twins -> Analyze tab
1. Make the react website work for single default user without authentication

## Library (Reusable Assets) Microservice for Digital Twin as a Service Platform

1. Make the microservice API compliant with Gitlab API.
1. Complete end-to-end tests with traefik on github actions.


## Execution Infrastructure

1. Benchmark the performance of docker containers
1. Build docker stacks for different containers needed by the project
