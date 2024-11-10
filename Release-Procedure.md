1. Fix the docker versions in `deploy/docker` files
1. Update SECURITY.md
1. Update `docs/redirect-page.html` to have an entry for the new release version
1. Create zip files from barebones installation (remember to adjust links)
   ```txt
    dtaas.png
    ./cli:
        dtaas.toml
        README.md
        README.pdf
        users.local.yml
        users.server.yml

    README.md
    README.pdf

    deploy/  
        config: (all the directory)
        docker:
            .env.local
            .env.server
            compose.local.yml
            compose.server.yml
            conf.server
            LOCALHOST.md
            LOCALHOST.pdf
            localhost.png
            traefik-forward-auth.png
        services: (all the directory)
        vagrant: (all the directory)

    ./files: (all the directory)
   ```

1. Create zip files from documentation
1. Create Github release
    1. Upload both zip files
1. Update documentation
    1. Replace clone code sections with links to the zip files from the release page
    1. Publish new documentation