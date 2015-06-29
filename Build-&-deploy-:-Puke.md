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

We also run an evaluation server next to the production server. We consider a good practice to never modify the sources on the production/evaluation servers so that they constantly reflect a specific GIT commit. No pending commit, no stash on the prod or on the eval servers !. Eval is usually synchronized with Master/Head and Prod can be a couple of commmits beyond.

The Eval server can be reached with  <https://dev.education-et-numerique.fr>

##and now let's build##

We build **authoring.js** with **puke** (Thanks Emmanuel, thanks Olivier)

Puke infos can be found at : [https://github.com/webitup/puke](github.com/webitup/puke).

And the install package is just as simple as:

    > pip install --upgrade puke

The project specific build & deploy parameters are in the two following files at root :
* **pukefile.json** (common project specific build & deploy instructions) 
* **config.yaml** (user specific environment parameters)

Two more files play a role but there is no need to consider them in a first approach :
* **.pukeignore** (quite self explanatory)
* **pukefile.py** (for the ones desiring to get a rather deep understanding of puke's internals)

After some editing (Sublime text ?), in a terminal window opened in the source directory (eg : lxxl-deploy/authoring.js), it may be time for a local build :
   
    > /usr/local/share/python/puke default

and puke spits out the following before it hopefully shouts its final verdict "build success" (on Mac) :

_It is quite important to understand how and where the following tasks operate. It starts in the first lines of **pukefile.json**, where one finds the definition of the default task (the above call) made of two distinct sub-tasks : build (Building the taupe!) and deploy (Deploy package). Then one will read carefully the list of build instructions in **pukefile.json** and follow the resulting bla-bla in what puke produces, remembering that some configuration &&|| user specific values are defined in **config.yaml** _

    /usr/local/Cellar/python/2.7.3/Frameworks/Python.framework/Versions/2.7/lib/python2.7/site-packages/scss/__init__.py:86: RuntimeWarning: Scanning acceleration disabled (_speedups not found)!
      RuntimeWarning
     Reading inline user configuration from main file ...
     Reading separate user configuration ...
     git info retrieved ...
     
     -------------------------------------
     * Executing task: default (Default task) 
     -------------------------------------
     
     -------------------------------------
     * Executing task: build (Building the taupe!) 
     -------------------------------------
     Reading manifest https://www.education-et-numerique.fr/jsboot.json
     
     - Combining files :
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/miniboot/common/miniboot.js 
       Generating /tmp/tmp-lxxl/lxxl.js/0.3/tmp/miniboot.js
     
     - Combining files :
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/miniboot/common/miniboot.js 
       Generating /tmp/tmp-lxxl/lxxl.js/0.3/tmp/miniboot-min.js
     
     - Combining files :
       + src/miniboot/index.html 
       Generating /tmp/tmp-lxxl/lxxl.js/0.3/tmp/index.html
     
     - copy to /tmp/tmp-lxxl/lxxl.js/0.3/tmp (97 files)
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/css/_notes/dwsync.xml
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/css/bootstrap.css
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/css/font-awesome.css
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/css/font-awesome.min.css
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/css/offline-language-french.css
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/css/offline-theme-chrome.css
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/css/offline.css
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/css/redactor.css
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/css/unicorn.grey.css
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/css/unicorn.main.css
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/001.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/002.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/003.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/_notes/dwsync.xml
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/breadcrumb.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/chosen-sprite.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/demo/_notes/dwsync.xml
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/demo/av1.jpg
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/demo/av2.jpg
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/demo/av3.jpg
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/demo/envelope.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/glyphicons-halflings-white.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/glyphicons-halflings.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/gritter-light.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/gritter-long.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/gritter.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/16/_notes/dwsync.xml
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/16/book.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/16/cabinet.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/16/calendar.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/16/client.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/16/database.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/16/download.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/16/graph.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/16/home.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/16/lock.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/16/mail.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/16/pdf.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/16/people.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/16/piechart.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/16/search.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/16/shopping-bag.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/16/survey.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/16/tag.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/16/user.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/16/wallet.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/16/web.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/32/_notes/dwsync.xml
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/32/book.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/32/cabinet.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/32/calendar.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/32/client.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/32/database.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/32/download.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/32/eye.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/32/graph.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/32/home.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/32/lock.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/32/mail.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/32/pdf.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/32/people.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/32/piechart.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/32/search.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/32/shopping-bag.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/32/survey.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/32/tag.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/32/user.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/32/wallet.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/icons/32/web.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/ie-spacer.gif
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/larrow.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/line.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/logo.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/menu-active.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/rarrow.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/sprite.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/img/star.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/js/_notes/dwsync.xml
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/js/chosen.jquery.js
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/js/file-upload/_notes/dwsync.xml
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/js/file-upload/canvas-to-blob.js
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/js/file-upload/jquery.fileupload-fp.js
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/js/file-upload/jquery.fileupload.js
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/js/file-upload/load-image.js
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/js/html2canvas.js
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/js/jquery.flot.js
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/js/jquery.flot.pie.js
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/js/jquery.ui.custom.js
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/js/jquery.ui.custom.min.js
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/js/jquery.ui.touch-punch.min.js
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/js/jquery.wizard.js
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/js/jszip.js
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/js/offline-0.7.2.js
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/js/offline-simulate.js
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/js/offline.min.js
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/js/reconnect.js
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/libs/js/redactor.js
       97 files updated
     
     - Combining files :
       + src/lxxl/data.js 
       + src/lxxl/mutable.js 
       + src/lxxl/service/activities.js 
       + src/lxxl/service/blob.js 
       + src/lxxl/service/user.js 
       + src/lxxl/model/model.js 
       + src/lxxl/factories.js 
       Generating /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/lxxl-standalone-library.js
     
     - Combining files :
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/helpers/applepie.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/helpers/behaviors-addons.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/helpers/ember-addons.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/helpers/ember-image.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/helpers/handlebars-addons.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/helpers/popover.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/helpers/redactorPlugins.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/i18n.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/root/application.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/states/application.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/models/application.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/controllers/account/login.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/controllers/account/register.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/controllers/account/reminder.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/controllers/account/user.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/controllers/account/validation.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/controllers/admin/activities.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/controllers/application.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/controllers/pages/activity.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/controllers/pages/dashboard.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/controllers/pages/myactivities.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/controllers/pages/qtis.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/controllers/pages/sandbox.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/views/0.application.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/views/account/login.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/views/account/profile.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/views/account/register.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/views/account/reminder.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/views/account/settings.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/views/account/validation.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/views/admin/activities.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/views/admin/users.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/views/pages/activity.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/views/pages/dashboard.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/views/pages/myactivities.js 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/views/pages/sandbox.js 
       + src/activity/apiwrapper.js 
       + src/activity/scoring.js 
       + src/activity/activity.js 
       Generating /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/lxxl.js
     
     - copy to /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3 (7 files)
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/scorm/LICENSE.txt
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/scorm/_notes/dwsync.xml
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/scorm/adlcp_rootv1p2.xsd
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/scorm/ims_xml.xsd
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/scorm/imscp_rootv1p1p2.xsd
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/scorm/imsmanifest.xml
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/scorm/imsmd_rootv1p2p1.xsd
       7 files updated
     
     - Combining files :
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/assets/common/css/application.scss 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/assets/common/css/preview.scss 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/assets/common/css/qti.scss 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/assets/common/css/redactor.scss 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/assets/common/css/sandbox.scss 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/assets/common/css/zcustomization.scss 
     The option 'compress' is deprecated. Please use 'style' instead.
       Generating /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/lxxl.css
     
     - copy to /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/images/ (20 files)
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/assets/common/images/default.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/assets/common/images/eye.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/assets/common/images/facebook.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/assets/common/images/fileicons/avi.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/assets/common/images/fileicons/doc.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/assets/common/images/fileicons/jpeg.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/assets/common/images/fileicons/mp3.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/assets/common/images/fileicons/pdf.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/assets/common/images/fileicons/pptx.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/assets/common/images/fileicons/text.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/assets/common/images/fileicons/wav.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/assets/common/images/fileicons/xlsx.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/assets/common/images/fileicons/zip.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/assets/common/images/home.jpg
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/assets/common/images/logo-lxxl.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/assets/common/images/logo-mini.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/assets/common/images/logo.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/assets/common/images/redactor/mathjax.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/assets/common/images/redactor/tat.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/assets/common/images/redactor/tooltip.png
       20 files updated
     
     - Combining files :
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/templates/account/login.tpl 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/templates/account/profile.tpl 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/templates/account/register.tpl 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/templates/account/reminder-validate.tpl 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/templates/account/reminder.tpl 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/templates/account/settings.tpl 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/templates/account/validation.tpl 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/templates/admin/activities.tpl 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/templates/admin/users.tpl 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/templates/application/footer.tpl 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/templates/application/header.tpl 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/templates/application/root.tpl 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/templates/pages/activity/editor/MixnMatch.tpl 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/templates/pages/activity/editor/informations.tpl 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/templates/pages/activity/editor/page.tpl 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/templates/pages/activity/editor/perf.tpl 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/templates/pages/activity/editor/quizz.tpl 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/templates/pages/activity/editor/tat.tpl 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/templates/pages/activity/editor.tpl 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/templates/pages/dashboard.tpl 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/templates/pages/myactivities.tpl 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/templates/pages/qtis.tpl 
       + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/templates/pages/sandbox.tpl 
       Generating /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/lxxl.tpl
     
     - copy to /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3 (45 files)
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/LICENSE.txt
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/_notes/dwsync.xml
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/activity.js
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/activity.json
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/activity.scss
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/activity.tpl
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/api.html
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/apiwrapper.js
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/embed.html
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/images/attachments/_notes/dwsync.xml
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/images/attachments/avi.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/images/attachments/doc.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/images/attachments/jpeg.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/images/attachments/mp3.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/images/attachments/pdf.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/images/attachments/pptx.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/images/attachments/text.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/images/attachments/wav.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/images/attachments/xlsx.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/images/attachments/zip.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/miniboot.ico
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/miniboot.js
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/miniboot.png
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/packer.js
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/rte.html
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/scoring.js
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/scorm/LICENSE.txt
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/scorm/_notes/dwsync.xml
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/scorm/adlcp_rootv1p2.xsd
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/scorm/ims_xml.xsd
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/scorm/imscp_rootv1p1p2.xsd
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/scorm/imsmanifest.xml
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/scorm/imsmd_rootv1p2p1.xsd
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/activity/scorm.html
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/controllers/pages/activity.js
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/templates/pages/activity/_notes/dwsync.xml
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/templates/pages/activity/editor/MixnMatch.tpl
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/templates/pages/activity/editor/_notes/dwsync.xml
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/templates/pages/activity/editor/informations.tpl
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/templates/pages/activity/editor/page.tpl
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/templates/pages/activity/editor/perf.tpl
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/templates/pages/activity/editor/quizz.tpl
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/templates/pages/activity/editor/tat.tpl
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/templates/pages/activity/editor.tpl
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/app/common/views/pages/activity.js
       45 files updated
     
     - Combining files :
       + src/lxxl/data.js 
       + src/lxxl/mutable.js 
       + src/lxxl/service/activities.js 
       + src/lxxl/service/blob.js 
       + src/lxxl/service/user.js 
       + src/lxxl/model/model.js 
       + src/lxxl/factories.js 
       Generating /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/lxxl-standalone-library.js
     
     - Combining files :
       + src/activity/activity.scss 
     The option 'compress' is deprecated. Please use 'style' instead.
       Generating /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/activity.css
     
     - Combining files :
       + src/activity/miniboot.js 
       Generating /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/miniboot-min.js
     
     - copy to /tmp/tmp-lxxl/lxxl.js/0.3/tmp/miniapp (6 files)
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/miniapp/_notes/dwsync.xml
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/miniapp/index.html
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/miniapp/miniapp.css
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/miniapp/miniapp.js
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/miniapp/miniboot.css
      + /Users/JB/Desktop/LEARoot/home/lxxl-deploy/authoring.js/src/miniapp/miniboot.js
       6 files updated
     
     -------------------------------------
     * Executing task: deploy (Deploy package) 
     -------------------------------------
     
     - copy to /Users/JB/Sites/LEA (187 files)
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/LICENSE.txt
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/_notes/dwsync.xml
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/activity.css
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/activity.js
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/activity.json
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/activity.scss
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/activity.tpl
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/api.html
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/apiwrapper.js
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/embed.html
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/images/attachments/_notes/dwsync.xml
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/images/attachments/avi.png
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/images/attachments/doc.png
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/images/attachments/jpeg.png
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/images/attachments/mp3.png
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/images/attachments/pdf.png
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/images/attachments/pptx.png
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/images/attachments/text.png
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/images/attachments/wav.png
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/images/attachments/xlsx.png
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/images/attachments/zip.png
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/lxxl-standalone-library.js
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/miniboot-min.js
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/miniboot.ico
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/miniboot.js
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/miniboot.png
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/packer.js
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/rte.html
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/scoring.js
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/scorm/LICENSE.txt
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/scorm/_notes/dwsync.xml
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/scorm/adlcp_rootv1p2.xsd
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/scorm/ims_xml.xsd
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/scorm/imscp_rootv1p1p2.xsd
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/scorm/imsmanifest.xml
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/scorm/imsmd_rootv1p2p1.xsd
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/activity/scorm.html
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/app/common/controllers/pages/activity.js
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/app/common/templates/pages/activity/_notes/dwsync.xml
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/app/common/templates/pages/activity/editor/MixnMatch.tpl
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/app/common/templates/pages/activity/editor/_notes/dwsync.xml
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/app/common/templates/pages/activity/editor/informations.tpl
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/app/common/templates/pages/activity/editor/page.tpl
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/app/common/templates/pages/activity/editor/perf.tpl
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/app/common/templates/pages/activity/editor/quizz.tpl
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/app/common/templates/pages/activity/editor/tat.tpl
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/app/common/templates/pages/activity/editor.tpl
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/app/common/views/pages/activity.js
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/lxxl-standalone-library.js
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/lxxl.css
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/lxxl.js
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/0.3/lxxl.tpl
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/index.html
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/miniapp/_notes/dwsync.xml
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/miniapp/index.html
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/miniapp/miniapp.css
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/miniapp/miniapp.js
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/miniapp/miniboot.css
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/miniapp/miniboot.js
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/miniboot-min.js
      + /tmp/tmp-lxxl/lxxl.js/0.3/tmp/miniboot.js
       61 files updated
    [Finished]

**Build success !!!** (audio, if MacOS)

If build fails, check the errors, be sure that the directories are writable and go back to work on your code. Building from GitHub sources should not fail. We try to push only good builds .... 