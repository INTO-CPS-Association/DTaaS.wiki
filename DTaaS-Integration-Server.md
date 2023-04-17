It's best to have an integration server for developing the application. Once you have the server up and running, you can develop and test your code within the complete application. You can spawn one using the latest release.

## Checklist for Correct State of DTaaS

The following applications must be running:

### From the terminal of the integration server
* React website: localhost:4000
* ML Workspace: localhost:8090
* Grafana: localhost:3000

### From web browser
* React website: foo.com
* ML Workspace: foo.com/user1
* Grafana: foo.com/vis

## Troubleshooting
Some of the trouble shooting tips:

#### You can't see the webpage
Check if the webpage server is up
```
wget localhost:4000
```

Check if the Traefik gateway is up
```
docker ps -a
```
you should see `traefik-gateway` in running stage. Otherwise, do
```
docker start traefik-gateway
```


