##An ethical foreword##

The following opens a number of doors which will allow you to fiddle around with almost all contents publicly proposed by Education et Numérique's authors.

Please always remember that when you joined the project (logging in as an author or else), you, just as any other author, agreed to share your work under the Creative Commons BY-NC-SA licence.

Using the following indications, you will find yourself in situations where you could clone someone else's work. If you wish to make it part of your own, please keep in mind what you have agreed upon when you joined. <br />If you are unsure, read again the licence:<br /><https://creativecommons.org/licenses/by-nc-sa/3.0/><br />or contact us: <mailto://contact@education-et-numerique.org> 

A rule of the thumb: **do not use someone else's creations in a way you would not approve if it were your's**

##Looking inside an E&N activity##
There are different ways to explore E&N's activities internal formats.

###The API approach###
If you open an activity in your browser and follow what happens with your developper's tools, you will see a number of calls made on *api.education-et-numerique.fr*. They pull directly from the mongo database, some require digest auth and others are public, some give blobs (pictures, pdfs, ...) and some give json files.

<https://api.education-et-numerique.fr/1.0/activities/510eaff63361eb667e4c26f7/public/>

<https://api.education-et-numerique.fr/1.0/blob/514eb6e73361eb5bc69119b0/published>

Some other verbs exists and may requite auth. Namely writing operations. You will discover in the source code, server side at : 

###The SCORM approach###
Write an activity, publish it and export it as a SCORM package or ask another author to send you the SCORM package of one of his activities that you like.
Unzip and look for *activity.json* file in the *activity* folder.

###The console approach###
If you are familiar with the JavaScript Console of your browser you can easily access to all of the elements of your activities, and edit them at will with some hacker mind.

###OK, I get a JSON source. And now what ?###
I suppose that if you swim aroud here, you know enough Javascript to be quite comfortable with JSON files. You will find the activity model from the authoring point of view in the file:

<https://github.com/Education-Numerique/authoring.js/blob/master/src/lxxl/model/model.js>

and from the python web service at:

<https://github.com/Education-Numerique/api/blob/master/lxxl/model/activities.py>

<https://github.com/Education-Numerique/authoring.js/blob/master/src/lxxl/data.js>

where a number of values for such keys as matter, level, page flavor, ... are defined.

For more api calls, you can check the footer of file: 
<https://github.com/Education-Numerique/authoring.js/blob/master/src/lxxl/service/activities.js>

With this alone, you can begin to customize the aspect of your activities. It's only a starting point, and if youy wish to join us to develop new templates/functionalities, do not hesitate to call.
  