## Fetch list of files and directories
```
query fileslist {
  project(fullPath: "gitlab-org/gitlab-foss") {
    repository {
      tree(recursive: true) {
        blobs {
          edges {
            node {
              type
              name
              path
            }
          }
        }
        trees {
          edges {
            node {
              type
              path
              name
            }
          }
        }
      }
    }
  }
}

query filecontents {
  project(fullPath: "gitlab-org/gitlab-foss") {
    repository {
      blobs(paths: [".codeclimate.yml"]) {
        nodes {
          name
          rawBlob
          rawTextBlob
        }
      }
    }
  }
}
```

## References
1. [gitlab graphql api](https://docs.gitlab.com/ee/api/graphql/reference/index.html), [sample project for queries](https://gitlab.com/gitlab-org/gitlab-foss)