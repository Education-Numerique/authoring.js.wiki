**Sharable Content Object Reference Model**<br />
Old story !!! Lots of writings about it. Great ideas; not so many working implementations. 

##The stand-alone zip package##
A .zip with html, css, js, xml and media files. The content, entry point, logical and physical structure of the package are described in the manifest: imsmanifest.xml.<br />
Please be aware of the SCORM's general "stand alone" limitations and drawbacks:

1. **any external link will still require an internet connection**<br />
Obvious, but still worth some thinking: As far as E&N is concerned, it should be reminded that the authors often embed such media as YouTube online videos, SoundCloud streamed audio, ... and that most of the E&N activities media are pulled from E&N's web service. Therefore, the SCORM "stand-alone" may very well miss some contents if not designed carefully.<br />If you wish to dig this a bit further, you may be interested by E&N EduPi project, conduced with the Fondation Orange.<br />
<http://www.fondationorange.com/Le-Raspberry-Pi-coeur-des-ecoles>

2. **no more updates !**<br />
Also obvious but ... Once you make a stand-alone package, the link with it's source is broken and there will be no magic to update this copy made at a specific date.

##The SCORM API##
If played in an a SCORM compatible LMS (Learning Management System), a SCORM compliant activity can exchange info with the LMS. This second aspect of SCORM packages is, from our point of view, it's most interesting concept. However, here again, even though the SCORM API specifications are rather well thought, careful design is needed for best results in the LMS/activities interactions. Experience shows that the dialog between the package and the LMS might be somewhat disappointing if they are not conceived together. Its is worth reading what the Moodle team says on this chapter: <https://docs.moodle.org/29/en/SCORM_module>. Needless to say that despite the brilliant ideas which can be found in TinCan (Rustici's latest: <http://scorm.com/>) they will not spend thousands of hours of dev to be TinCan compliant ...

IMHO, the SCORM, LOM, QTI, ... standards are very good design guidelines, but the gap between the quite lonely end user teacher/author and the administrative standards and recommendations producer is still huge and maybe not be really reducing. It is quite obvious that despite its great design principles, SCORM will not fulfill it's interoperability ambitions outside of very constrained environments. Compliance to such web standards as HTML5/CSS3, responsive design and javascript impressive capacities seem to be better choices. 

However, it would have been very difficult for E&N to ship 500 activities in the Fondation Orange Edupi project in a couple of months if E&N activities design had not been largely inspired by the SCORM/LOM/QTI standards. 

 






