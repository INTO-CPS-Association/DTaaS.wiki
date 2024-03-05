## Inspirations

[codimd](https://hackmd.io/c/codimd-documentation/%2Fs%2Fcodimd-documentation), [ubuntu desktop install](https://ubuntu.com/tutorials/install-ubuntu-desktop#1-overview)

## Nick Battle

**Keep thinking about that smart guy who doesn't know much, but has to use this site to get up and running. Make your user's lives as simple as possible. If we can keep him happy, we've done a good job :-)**


Based on feedback from Nick Battle

### Done

1. Make the external links open in a new tab/window.
1. Remove Grafana from the software. (**Since the software is really being installed by user, we should be alright with respect to the licensing conditions. Make the grafana an optional install. A new page containing license of all the included software has been created**)
1. The "Admin" tab is really "Installation", though there may be administrative (post-install) tasks there too. But it leaps into the detail of the installation without explaining that there are multiple stages and different bits of software that need to be installed in stages. This level of description may make sense for members of the development team, but to someone unfamiliar it is very difficult to follow/understand. (**The admin cookbook is created. The cookbook addresses potential admin tasks and their solutions.**)
1. There needs to be an overview of the installation in terms of "we're going to do this, then we're going to do that" so that an unfamiliar user can follow it more easily. Ideally, you need to be able to take a smart (but unfamiliar) person and put them in a room with this website, and have them follow your instructions to install the product. As it stands, I think they would be very confused very quickly. (**A graphical illustration of different installation scenarios are supplemented with step-by-step instructions**)
1. The "Examples" and "Lifecycle" at the end of the User section are a good idea - that is, learning by evolving a simple example and discussing the lifecycle of things you can do to it is an effective way to learn a new system/product. But it's currently buried too deep in the description. Give people a walkthrough that takes them from "nothing" through to the most important things that they must be able to do. (**There is a feature walkthrough video on the front page which explains a single example. There is now dedicated documentation for seven examples.**)
1. The FAQ section question about "Can DTaaS create new DT models" (answer: no) seems at odds with the section under User,/Digital Twins/Create, titled "Create a Digital Twin" and the very first line of the site, "The Digital Twin as a Service (DTaaS) software is useful to create and run digital twins". I think I can see what you mean - DTaaS can only(?) compose models using existing assets, rather than creating assets per-se? But this is something fundamental that ought to be made crystal clear very early on, if true. (**The top-level pages have been rewritten. Hopefully the message comes across more clearly now**)
    * DTaaS as such doesn't help you create DTs; it loads and runs DTs that you create using tools and services that are available via DTaaS. (DTaaS can help you create DTs only if your DT or DT asset authoring tools can work in user workspace containing terminal / Desktop / Jupyter / VSCode services)
1. The "User" tab has the same feel to it as the "Admin tab". That is, it was written by someone who understands the system deeply, but it also only makes sense to someone who has a good grasp of the system. For example, under the "User" tab and the "Digital Twins" section and the "Create" subsection, I finally find "The first step in digital twin creation is to use the available assets in your workspace."  I'm sure that's true, but this is the sort of top level statement that I would expect to see very early in some sort of overview of a user's "experience". So as with the installation, ideally you need to be able to put that smart person in a room with this site and have them do user tasks. As before, I think they would be confused very quickly. (**The top-level pages have been rewritten. Hopefully the message comes across more clearly now**)
1. The "create" page seemed upside down - that is, the downloading of the example was at the end. The page should start by explaining what the example did (roughly) and then first guiding the user through the example download and installation. Then it would look at the folder hierarchy and explain what was in each part. Then finally it shows them how to run it and find the output. And it should probably link to the lifecycle page somehow, rather than just imply that the example is executed without other steps. (**There is an example immediately following the create page and there are dedicated examples pages. Please check the updates and let me know of potential improvements.**)
1. Move the videos and pdfs in the INTO-CPS space.
1. There's a typo on the "Admin/Host Install/Production" page: "You can run the Run the Traefik gateway server in both and HTTPS HTTPS mode"
1. Convert the videos into mp4 so that it can play within the browser.
1. What does DTaaS do? (**TO FAQ**)
    1. DTaaS is a web based interface to allow you to invoke various tools related to work you want to perform with one or more DTs. (true)
    1. DTaaS as such doesn't help you create DTs; it loads and runs DTs that you create using tools and services that are available via DTaaS. (DTaaS can help you create DTs only if your DT or DT asset authoring tools can work in user workspace containing terminal / Desktop / Jupyter / VSCode services)
    1. DTaaS as such won't help you to install DTs that you get from elsewhere. (true)
    1. DTs are just executables, as far as DTaaS is concerned. There is no "DTaaS" way of doing this or configuring DTs; every one could be different. (true)
    1. DTaaS doesn't help you to run DTs, other than by providing a terminal, though this may have something to do with Jupyter, and it may have something to do with the Execute section on the web service? (DT provides terminal / Desktop / Jupyter / VSCode interfaces to run DTs. The Create / Execute / Analyze sections all point to Jupyter lab. Web interface for these pages is still under development. This needs to be made clear to user on User --> Digital Twins page.)
1. Update the lifecycle diagram and explanation. Make a "information box" on the lifecycle page saying that user runs commands corresponding to each of the lifecycle phases.
1. Prioritize seamless install over the examples/support sessions. (**As far as I know, we have cut down the installation complexity by half in the v0.4.0 release. A completely dockerization of the application is in user testing phase; docker version will have just three configuration files. We hope to release this package in the next release**).
1. A warning message needs to be added to `deploy/services/services.js`. This idea can be used for all the services. --> A [list of third-party software](https://into-cps-association.github.io/DTaaS/development/third-party.html) and their licenses has been compiled into the documentation.
1. The PDF export (I'm guessing from a pptx?) seems to have problems with some of the transparencies - there are blocks of colour that highlight certain subsets of diagrams, but the transparency isn't sufficient to see through them.(**the blocks are actually hiding the irrelevant components on a slide**).
1. Remove the opaque feature on the presentation transparencies (DTaaS-overview.pptx) --> **A completely new presentation has been made. The new presentation does not have any transparencies**.

### TODO



## Developer Notes

The instructions and install.sh need to be updated for basepath. All the ml-workspace containers need to have basepath as well.

add notes of E2E testing setup (under developer documentation)

```txt
Documentation

  User
  Examples
    incubator with mock PT
    GUI example using the INTO-CPS Toolchain

    demonstrate service usage in DTaaS
      InfluxDB, Grafana, Mosquitto

    Other Examples
        Runtime Verification Examples
  
  Admin
    Cookbook
      add self-signed / LetsEncrypt certificates. Use of code in ssl/ for installation with self-signed certificates.
      add or remove TLS certificates to gateway

  FAQ
    - user: download directory from jupyter 
        - notebook
          https://cacarer.com/tip/downloading-all-files-in-a-directory-from-a-jupyter-notebook-server/
        - lab
          https://stackoverflow.com/questions/61710897/downloads-folder-from-jupyterlab
          https://stackoverflow.com/questions/43042793/download-all-files-in-a-path-on-jupyter-notebook-server

```