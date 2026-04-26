1. Have different zip files produced from GitHub Actions.
   1. one zip file per directory in `deploy/docker`
   1. one zip file per directory in `deploy/workspace`
1. Update SECURITY.md
1. Create zip files from documentation and upload as release artifact
1. Update documentation
    1. Replace clone code sections with links to the zip files from the release page
    1. Publish new documentation
    1. Update `docs/redirect-page.html` to have an entry for the new release version
1. Publish new `dtaas` and `dtaas-services` python packages