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
```

## Exploration of a directory path
```
query directorylist {
  project(fullPath: "gitlab-org/gitlab-foss") {
    webUrl
    path
    repository {
      paginatedTree(path: ".gitlab/ci", recursive: true) {
        nodes {
          trees {
            nodes {
              path
            }
          }
        }
      }
      diskPath
    }
  }
}


query directorylist {
  project(fullPath: "gitlab-org/gitlab-foss") {
    webUrl
    path
    repository {
      paginatedTree(path: "config", recursive: true) {
        nodes {
          trees {
            nodes {
              path
            }
          }
        }
      }
      diskPath
    }
  }
}
```
__recursive: true__ is an optional argument. If this argument is not given, only the contents of the directory are given. 

## Fetch the contents of a file
```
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
1. [gitlab REST API for files](https://docs.gitlab.com/ee/api/repository_files.html)