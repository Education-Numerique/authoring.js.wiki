##An ethical foreword##

The following opens a number of doors which will allow you to fiddle around with almost all contents publicly proposed by Education et Numérique's authors.

Please always remember that when you joined the project (logging in as an author or else), you, just as any other author, agreed to share your work under the Creative Commons BY-NC-SA licence.

Using the following indications, you may very well find yourself in a situation where you could clone someone else's work with the will to make it part of your own. Please keep in mind what you have agreed on when you joined. 

If you are unsure, read again the licence : <https://creativecommons.org/licenses/by-nc-sa/3.0/> 

or contact us <mailto://contact@education-et-numerique.org> 

As a rule of the thumb: **do not use someone else's creations in a way you would not approve if it were your's**

##Looking inside an E&N activity##
There are different ways to explore E&N's activities internal formats.

###Playing with API###
If you open an activity in your browser and follow what happens with your developper's tools, you will see a number of calls made on *api.education-et-numerique.fr*. They pull directly from the mongo database, some require digest auth and others are public, some give blobs (pictures, pdfs, ...) and some give json files.

<https://api.education-et-numerique.fr/1.0/activities/53b46a3b3361eb3a376ebfbf/ target="_blank">

<https://api.education-et-numerique.fr/1.0/blob/514eb6e73361eb5bc69119b0/published target="_blank">

Some other verbs exists and may requite auth. Namely all writing operations.

###The SCORM approach###
Write an activity, publish it and export it as a SCORM package or ask another author to send you the SCORM package of one of his activities that you like.
Unzip and look for *activity.json* file in the *activity* folder.
