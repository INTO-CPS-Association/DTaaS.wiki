
## Nick Battle
 
1. ~~Make the external links open in a new tab/window.~~
2. ~~Remove Grafana from the software.~~ (Since the software is really being installed by user, we should be alright with respect to the licensing conditions. Make the grafana an optional install. A warning message needs to be added to `deploy/vagrant/two-machine/services.sh` and `script/grafana.sh` file. This idea can be used for all the services.)
3. ~~It is a good idea to have a "brief overview of the software" on the first page. Create a 5-minute or 5-slide overview that is really really simple for the front page. This video should cater to non-technical people. Move the existing presentation, research paper to the developer section and update the video to the latest presentation.~~
4. ~~Move the video into the INTO-CPS space, like the PDF.~~ (multimedia assets moved to [odin server](https://odin.cps.digit.au.dk))
5. ~~The PDF export (I'm guessing from a pptx?) seems to have problems with some of the transparencies - there are blocks of colour that highlight certain subsets of diagrams, but the transparency isn't sufficient to see through them.~~(the blocks are actually hiding the irrelevant components on a slide).
6. ~~There's a typo on the "Production" page: "You can run the Run the Traefik gateway server in both and HTTPS HTTPS mode".~~
7. The "Admin" tab is really "Installation", though there may be administrative (post-install) tasks there too. But it leaps into the detail of the installation without explaining that there are multiple stages and different bits of software that need to be installed in stages. This level of description may make sense for members of the development team, but to someone unfamiliar it is very difficult to follow/understand. 
8. There needs to be an overview of the installation in terms of "we're going to do this, then we're going to do that" so that an unfamiliar user can follow it more easily. Ideally, you need to be able to take a smart (but unfamiliar) person and put them in a room with this website, and have them follow your instructions to install the product. As it stands, I think they would be very confused very quickly.
9. The "User" tab has the same feel to it as the "Admin tab". That is, it was written by someone who understands the system deeply, but it also only makes sense to someone who has a good grasp of the system. For example, under the "User" tab and the "Digital Twins" section and the "Create" subsection, I finally find "The first step in digital twin creation is to use the available assets in your workspace."  I'm sure that's true, but this is the sort of top level statement that I would expect to see very early in some sort of overview of a user's "experience". So as with the installation, ideally you need to be able to put that smart person in a room with this site and have them do user tasks. As before, I think they would be confused very quickly.
10. The "Examples" and "Lifecycle" at the end of the User section are a good idea - that is, learning by evolving a simple example and discussing the lifecycle of things you can do to it is an effective way to learn a new system/product. But it's currently buried too deep in the description. Give people a walkthrough that takes them from "nothing" through to the most important things that they must be able to do.
11. The FAQ section question about "Can DTaaS create new DT models" (answer: no) seems at odds with the section under User,/Digital Twins/Create, titled "Create a Digital Twin" and the very first line of the site, "The Digital Twin as a Service (DTaaS) software is useful to create and run digital twins". I think I can see what you mean - DTaaS can only(?) compose models using existing assets, rather than creating assets per-se? But this is something fundamental that ought to be made crystal clear very early on, if true.
    * DTaaS as such doesn't help you create DTs; it loads and runs DTs that you create using tools and services that are available via DTaaS. (DTaaS can help you create DTs only if your DT or DT asset authoring tools can work in user workspace containing terminal / Desktop / Jupyter / VSCode services)
12. Prioritize seamless install over the examples/support sessions.
13. The "create" page seemed upside down - that is, the downloading of the example was at the end. The page should start by explaining what the example did (roughly) and then first guiding the user through the example download and installation. Then it would look at the folder hierarchy and explain what was in each part. Then finally it shows them how to run it and find the output. And it should probably link to the lifecycle page somehow, rather than just imply that the example is executed without other steps.
14. Update the lifecycle diagram and explanation. Make a "information box" on the lifecycle page saying that user runs commands corresponding to each of the lifecycle phases.
15. What does DTaaS do?
    1. DTaaS is a web based interface to allow you to invoke various tools related to work you want to perform with one or more DTs. (true)
    1. DTaaS as such doesn't help you create DTs; it loads and runs DTs that you create using tools and services that are available via DTaaS. (DTaaS can help you create DTs only if your DT or DT asset authoring tools can work in user workspace containing terminal / Desktop / Jupyter / VSCode services)
    1. DTaaS as such won't help you to install DTs that you get from elsewhere. (true)
    1. DTs are just executables, as far as DTaaS is concerned. There is no "DTaaS" way of doing this or configuring DTs; every one could be different. (true)
    1. DTaaS doesn't help you to run DTs, other than by providing a terminal, though this may have something to do with Jupyter, and it may have something to do with the Execute section on the web service? (DT provides terminal / Desktop / Jupyter / VSCode interfaces to run DTs. The Create / Execute / Analyze sections all point to Jupyter lab. Web interface for these pages is still under development. This needs to be made clear to user on User --> Digital Twins page.)
16. Convert [the video](https://odin.cps.digit.au.dk/into-cps/dtaas/assets/videos/DTaaS-overview.mkv) into mp4 so that it can play within the browser.
17. Create a GUI example using the INTO-CPS Toolchain and use it in the short demo.
18. Remove the opaque feature on the presentation transparencies (DTaaS-overview.pptx).

**Keep thinking about that smart guy who doesn't know much, but has to use this site to get up and running. Make your user's lives as simple as possible. If we can keep him happy, we've done a good job :-)**

## Port changes

Port all the changes from `release-v0.2` branch to `feature/distributed-demo`.

## Other Issues

The instructions and install.sh need to be updated for basepath. All the ml-workspace containers need to have basepath as well.

Fix HTTP queries in User -> Lirary -> Microservice

add notes of E2E testing of lib microservice (under developer documentation)

```txt
Documentation

  User
    add documentation for the oauthentication
    Lib microservice
      HTTP queries
    representative network diagrams on all installation and example pages
    post videos and explanation of examples
  
  Admin
    Guides
      create a `docs/admin/guides` to add notes on modifications to the standard deployment scenarios. Currently known scenarios:
      add self-signed / LetsEncrypt certificates
      add more users
      add other services
      link services to local ports using SSH port mappingm
      admin user with read-write permissions to common/ directory
      add or remove TLS certificates to gateway
      hosting the site without SSL certificates

  Examples
    DTaaS-oriented explanation of examples
    fault injection and modelswap
    mass spring damper
    CPSens demo video
    demonstrate service usage in DTaaS
      InfluxDB, Grafana, RabbitMQ, Mosquitto

  Admin
    cookbook for special situations
      add more users
      services

  FAQ
    - user: download directory from jupyter 
        - notebook
          https://cacarer.com/tip/downloading-all-files-in-a-directory-from-a-jupyter-notebook-server/
        - lab
          https://stackoverflow.com/questions/61710897/downloads-folder-from-jupyterlab
          https://stackoverflow.com/questions/43042793/download-all-files-in-a-path-on-jupyter-notebook-server

remove TEST_PATH in docs/admin/servers/lib/LIB-MS.md

deploy/linux
* Update servers/config/gateway/README.md to include auth in the volume mapping of docker container

Update the servers/config/gateway/README.md for traefik-gateway launch command to use auth.
```

```bash
docker run -d \
 --name "traefik-gateway" \
 --network=host -v "$PWD/traefik.yml:/etc/traefik/traefik.yml" \
 -v "$PWD/auth:/etc/traefik/auth" \
 -v "$PWD/dynamic:/etc/traefik/dynamic" \
 -v /var/run/docker.sock:/var/run/docker.sock \
 traefik:v2.5
```


1. Document basepath installations and possibility of multiple installations. See [issue #88](https://github.com/INTO-CPS-Association/DTaaS/issues/88)
1. Private and LetsEncrypt installation. Use of code in `ssl/` for installation with self-signed certificates.
1. Parse plantuml documents into the documentation, or change them to use mermaid which can be parsed by mkdocs.

## FAQ Section

#### Can DTaaS support only the information models (or behavioral models) or some other kind of models?
The DTaaS as such is agnostic to the kind of models you use. DTaaS can run all kinds of models. This includes behavioral and data models.
As long as you have models and the matching solvers that can run in Linux OS, you are good to go in DTaaS.

In some cases, models and solvers (tools) are bundled together to form monolithic DTs. The DTaaS does not limit you from running such DTs as well.

DTaaS does not provide dedicated solvers. But if you can install a solver in your workspace, then you don't need the platform to provide one. 

#### All the DT platforms seem to provide different features. Is there a comparison chart?

Here is a qualitative comparison of different DT integration platforms: 
* H - high performance
* M - mid performance
* L - low performance

| DT Platforms | License | DT Development Process | Connectivity | Security | Processing power, performance and Scalability | Data Storage | Visualization | Modeling and Simulation |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| Microsoft Azure DT | Commercial Cloud | H | H | H | M | H | H | H |
| AWS IOT Greengrass | Open source commercial | H | H | H | M | H | H | H |
| Eclipse Ditto | Open source | M | H | M | H | H | L | L |
| Asset Administration Shell | Open source | H | H | L | H | M | L | M |
| PTC Thingworx | Commercial | H | H | H | H | H | M | M |
| GE Predix | Commercial | M | H | H | M | L | M | L |
| AU's DTaaS | Open source | H | H | L | L | M | M | M |

Adopted by Tanusree Roy from Table 4 and 5 of the following paper.

Ref: Naseri, F., Gil, S., Barbu, C., Cetkin, E., Yarimca, G., Jensen, A. C., ... & Gomes, C. (2023). Digital twin of electric vehicle battery systems: Comprehensive review of the use cases, requirements, and platforms. Renewable and Sustainable Energy Reviews, 179, 113280.

#### All the comparisons between DT platforms seems so confusing. Why?
The fundamental confusion comes from the fact that different DT platforms (Azure DT, GE Predix) provide different kind of DT capabilities. You can run all kinds of models natively in GE Predix. In fact you can run models even next to (on) PTs using GE Predix. But you cannot natively do that in Azure DT service. You have to do the leg work of integrating with other Azure services or third-party services to get the kind of capabilities that GE Predix natively provides in one interface.
The takeaway is that we pick horses for the courses.
