## Fetch list of files and directories
```
{
  project(fullPath: "gitlab-org/gitlab-foss") {
    repository {
      paginatedTree(recursive: true) {
        nodes {
          blobs {
            nodes {
              type
              name
              path
            }
          }
          trees {
            nodes {
              type
              name
              path
            }
          }
        }
      }
    }
  }
}

```