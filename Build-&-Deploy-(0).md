One might want to build **authoring.js** and/or **api** in a variety of contexts :
* In a development context. 

> At E&N, for dev, we use Mac OSX/Apache2 platforms. 

> * We pull the sources from GIT on the local machines in a source directory. 

> * We edit with Sublime Text and a variety of other dev tools, 

> * and finally, we build with Puke.

> The project can then be run locally. 

> The configuration of the local server can be a bit tricky and will probably require an internet connexion to pull data from the Mongo API or to pull such dependencies as airstrip, spitfire or jsboot from the production server. For example, see config-JB-darwin in **config.yaml**. On my dev machine , I run LEA (my local dev version of authoring.js) from '//dev.app.sn.ackitup.net/' which is declared in 'hosts' and 'sites-enabled' to point at '/Users/JB/sites/lxxl'.

> Eventually, when we have something worthwhile, we commit & push on GIT.  

* On the production server. Today, E&N runs on an OVH hosted dedicated server (Ubuntu / NGinx / Python / VirtualEnv - uWSGI / MongoDB). Here again, we have a folder with the GIT sources and we build the web folder with Puke. This folder is reachable with 

We also run an evaluation server next to the production server. We consider a good practice to never modify the sources on the production/evaluation servers so that they constantly reflect a specific GIT commit. No pending commit, no stash on the prod/eval servers !). Eval is usually synchronized with Master/Head and Prod can be a couple of commmits beyond.
The Eval server can be reached with  <https://dev.education-et-numerique.fr>




** Under dev, be patient ... **

** Puke **
Puke est l’outil de build utilisé par le projet LxxL d’Education & Numérique. 
Il a été écrit par E. Tabart (WebItUp). 
Il est conçu pour tourner dans un environnement Linux ou Darwin/Python.
Le projet Puke est sur GitHub : https://github.com/webitup/puke 
Le package d’installation (pip install --upgrade puke) est à : https://pypi.python.org/pypi/puke
Une fois Puke installé, on crée, (généralement dans un dépôt local GIT), un fichier pukefile.py et un fichier config.yaml qui définissent respectivement le build  et divers paramètres d’environnement du build. 
Dans le cas du projet LxxL d’Education & Numérique, les cinq constituants que l’on trouve dans le dépôt du projet  (https://github.com/Education-Numerique) comportent tous un pukefile.py et un config.yaml.
Pour builder un des composants du projet il suffit alors d’invoquer la commande 
$ puke, (éventuellement suivie d’un verbe tel que all, mint, lint, …) depuis le répertoire du projet. 
Puke va alors builder le projet en fonction des directives données dans pukefile.py et config.yaml.
https://github.com/Education-Numerique/authoring.js
Build d’authoring.js dans l'environnement de production et d’exploitation OVH

Selon la configuration définie dans le config.yaml pour le contexte de production (config-www-data-linux), les sources d’autoring.js (et du web service API) se trouvent à :
/home/lxxl-deploy/authoring.js
Ce répertoire appartient à l’utilisateur www-data.

L’utilisateur jbt utilise la commande jbt-update.sh pour déployer le projet :

$ cat jbt-update.sh
#!/bin/sh
sudo -u www-data ./jbt-delegate-update.sh

$ cat jbt-delegate-update.sh 
cd /home/lxxl-deploy/authoring.js
# Pull last revision (or another one)
git stash
git pull --rebase
git stash pop
puke build && puke deploy && puke mint && puke deploy

On peut également builder (Puke) en se plaçant directement dans le répertoire qui contient les sources du projet :
$ cd /home/lxxl-deploy/authoring.js
$ sudo –u www-data puke build && puke deploy && puke mint && puke deploy 

Une fois invoquée, la commande Puke fait son travail :
Lecture des fichiers de configuration (pukefile.py et config.yaml), build ... 
épendant des options choisies (debug/mint/lint, …) ça peut prendre entre une dizaine de secondes et plus d'une dizaine de minutes.

Pour avoir une meilleure compréhension de ce que fait Puke, on peut par exemple regarder les dernières lignes du fichier source de l'origine de l'application EA-E&N :
https://github.com/Education-Numerique/authoring.js/blob/master/src/miniboot/index.html
...
  <!-- jsBoot loader inclusion point -->
  <script type="text/javascript" src="{JSBOOT}"></script>
  <!-- Application script bootstrapper -->
  <script type="text/javascript" src="{MINIBOOT}"></script>

Après le build fait par Puke, ces lignes deviennent :
...
  <!-- jsBoot loader inclusion point -->
  <script type="text/javascript" src="https://www.education-et-numerique.fr/jsboot.js/0.2/there.is.only.jsboot-min.js"></script>
  <!-- Application script bootstrapper -->
  <script type="text/javascript" src="miniboot-min.js"></script>

Par ailleurs, Puke prend en charge la compilation des SCSS, la minification et l'assemblage des fichiers .js et pas mal d'autres choses pour builder le projet.
Dépendances
Dans le dossier /home/lxxl-deploy on trouve les sous dossiers suivants :
$ pwd
/home/lxxl-deploy
$ ls
airstrip.js  authoring.js    lxxl          virtualenv
api          jsboot.js  	spitfire.js	       

Mis à part le dossier authoring.js qui contient les sources récupérées sur le GIT, lxxl-deploy contient également :
•	lxxl est le répertoire pointé par le serveur web dans lequel se fait le build.
•	airstrip.js, jsboot.js et spitfire.js sont des dépendances du projet et ne devraient pas être modifiés souvent.
•	api et virtualenv abritent le Web Service (API) d’E&N.

La configuration config.yaml qui se trouve dans /home/lxxl-deploy/authoring.js utilisée pour ce build réalisé pour le compte de www-data sera donc :
	config-www-data-linux
dans laquelle on trouvera les différents chemins utilisés pour localiser les sources, les dépendances, les temps et le dossier contenant le projet buildé 
(sur le serveur de prod OVH : /home/lxxl-deploy/lxxl).
 
Nginx

RTFM : http://wiki.nginx.org/Configuration, et peut-être aussi
http://doc.ubuntu-fr.org/nginx
http://blog.martinfjordvald.com/2010/07/nginx-primer/
$ pwd
/etc/nginx
nginx.conf
Rien de particulier au niveau de /etc/nginx/nginx.conf, à l’exception peut être de la configuration multi-thread ... 
$ cat nginx.conf
user www-data;
worker_processes 4;
events {
	worker_connections 768;
	# multi_accept on;
}

...
	##
	# Virtual Host Configs
	##
	include /etc/nginx/conf.d/*.conf;
	include /etc/nginx/sites-enabled/*;
conf.d (vide…)
sites-available
Fichiers de configurations des sites/services
Ce dossier est un dépôt ; les fichiers de configuration qui y sont ne sont pas pris en compte. seuls sont prises en compte les configurations pointées par les liens symboliques qui se trouvent dans sites-enabled. On peut éditer les configurations en utilisant soit le lien direct, soit le lien symbolique. 
sites-enabled
Ne contient que default et lxxl.api

$ pwd
/etc/nginx/sites-available
$ ls
default  lxxl.api
Rien de particulier dans default.
Outre les configurations classiques d'accès à l'environnement auteur par http(s)://www.education-et-numerique.fr, la configuration lxxl.api met  également en œuvre les sockets du web service API Python dans un contexte virtualenv/uwsgi. 
Le fichier de configuration est donné en Annexe 1.1
/etc/nginx/sites-available/lxxl.api 
site-enabled
Contient les liens symboliques des sites activés. 
Attention aux erreurs dans les fichiers de configuration !
I use the following command to reload Nginx (version 1.5.9) only if a config test was successful:
/etc/init.d/nginx configtest && sudo /etc/init.d/nginx reload 
If you need to do this often, you may want to use an alias. I use the following:
alias n='/etc/init.d/nginx configtest && sudo /etc/init.d/nginx reload' 
The trick here is done by the "&&" which only executes the second command if the first was successful. You can see here a more detailed explanation of the use of the "&&" operator.
You can use "restart" instead of "reload" if you really want to restart the server.
 
authoring.js
Contexte
Cette partie du projet est construite sur jsboot, un framework de WebItUp. (https://github.com/jsBoot) qui propose :
•	une API destinée à simplifier la gestion du chargement des dépendances fournies par airstrip, 
•	la gestion des shims/polyfills (spitfire), 
•	un package/class manager,
•	quelques helpers,
•	quelques types de base (EventDispatcher, md5, et autres),
•	un services loader.

Il n'est pas nécessaire d'avoir une connaissance détaillée de jsboot pour gérer authoring.js.

Note : dans la configuration du  builder (Puke / config.yaml) présente sur GitHub, les dépendances sont servies par le serveur de production (ou par le serveur de développement).
  links:
    airstrip:
      version: '1.0'
      url: 'https://www.education-et-numerique.fr/airstrip.json'
    spitfire:
        version: '1.0'
        url: 'https://www.education-et-numerique.fr/spitfire.json'
    jsboot:
        version: '0.2'
        url: 'https://www.education-et-numerique.fr/jsboot.json'
    self:
      url: '//www.education-et-numerique.fr/'

L'accès aux données se fait par l'intermédiaire du Service Web LxxL auquel on accède ci-dessous sur le serveur de production :
service:
    port: ''
    host: 'api.education-et-numerique.fr'

Dépendances 
Outre jsBoot, le projet repose sur :
•	EmberJS (http://emberjs.com), framework MVC reposant sur jQuery et Handlebars,
•	jQuery,
•	I18n js - (mis en place, mais pas systématique),
•	Bootstrap, (framework html/css de Twitter),
•	 . 

À un moindre degré :
•	LABjs
•	ie7.js
•	normalize
•	h5bp (style only)
•	stacktrace
•	es5shim
•	XMLHttpRequest.js

À un second niveau, les composants suivants sont explicitement requis :
•	chosen
•	validate
•	uniform
•	datatable

On accède aux composants suivants, spécifiques au projet, par le dossier lib.
•	jQueryUI
•	unicorn, a bootstrap stylesheet customization
•	redactor, a wysiwyg component
•	mathjax
•	jquery.wizard

On utilise également :
•	jquery.flot
•	jquery.flot.pie
•	jquery.file-upload


Tous ces composants (à l'exception de Redactor) sont open-source (licenses AGPL).
