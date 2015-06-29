One might want to build **authoring.js** and/or **api** in a variety of contexts :
* In a development context. 

> At E&N, for dev, we use Mac OSX/Apache2 platforms. 

> * We pull the sources from GIT on the local machines in a source directory. 

> * We edit with Sublime Text and a variety of other dev tools, 

> * and finally, we build with Puke.

> The project can then be run locally. 

> The configuration of the local server can be a bit tricky and will probably require an internet connexion to pull data from the Mongo API or to pull such dependencies as airstrip, spitfire or jsboot from the production server. For example, see config-JB-darwin in **config.yaml**. On my dev machine , I run LEA (my local dev version of authoring.js) from '//dev.app.sn.ackitup.net/' which is declared in 'hosts' and 'sites-enabled' to point at '/Users/JB/sites/lxxl'.

* On the production server. Today, E&N runs on an OVH hosted dedicated server (Ubuntu / NGinx / Python / VirtualEnv - uWSGI / MongoDB). Here again, we have a folder with the GIT sources and we build the web folder with Puke. This folder is reachable with 

We also run an evaluation server next to the production server. We consider a good practice to never modify the sources on the production/evaluation servers so that they constantly reflect a specific GIT commit. No pending commit, no stash on the prod/eval servers !). Eval is usually synchronized with Master/Head and Prod can be a couple of commmits beyond.
The Eval server can be reached with  https://dev.education-et-numerique.fr