This document shall be placed at docs/INSTALL.md.

## System Diagram

The following diagram illustrates the current implementation of the system.

## Suggested Environment

- Hardware and software setup
- script/install.bash
- docker images and their sizes

## System Configuration

### Environment Variables

Each section shall have a table of the format:
| Variable Name | Explanation | Default Value | Possible Values | More Information (optional field) |
|:---|:---|:---|:---|:---|
| MODE | indicates location of library files | ?? | local, gitlab | ?? |

#### Web Client

#### Gateway

#### ML-Workspace

#### Lib Microservice

### Network Configuration

| Component | External URL | Internal Hostname | Internal Port | Internal URL |
|:---|:---|:---|:---|:---|
| Web Client | https://foo.com | localhost | 4000 | localhost:4000 |
| Gateway | Not available | localhost | Not available | Not available |
| User workspace | https://foo.com/user1 | localhost | 8090 | localhost:8090 |
| Library Microservice | https://foo.com/lib/graphql | localhost | 3000 | localhost:3000/graphql |

Note: `foo.com` is the external hostname / DNS name of the server. If the server also has a proper internal DNS name, you can use it in place of `localhost`.


