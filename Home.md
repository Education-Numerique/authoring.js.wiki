# Internationalization : I18N

There is a modest beginning of implementation of I18N in the sources of `authoring.js`.
However, at the present stage - we are still running on the V0 prototype - lots of french messages are still hard coded.

As for the rest of authoring.js, the strategies for internationalization are quite different in the two main sections of authoring.js:
* the activity player (authoring.js / src / activity)
* the authoring environment (the rest of the code)

## Usage
Syntax for localization: `title="{{localize nav.register.tip}}"`

The translation of the 'nav.register.tip' string in the file `authoring.js/src/app/common/i18n.js`.
 
## Implementation

The localize est implémentée dans 

authoring.js/src/app/common/helpers/handlebars-addons.js:
   19:   Ember.Handlebars.registerHelper('localize', function(key, options) {
/Users/JB/Desktop/authoring.js/src/app/common/i18n.js:
    9:     fr: 

/Users/JB/Desktop/authoring.js/src/app/common/helpers/ember-addons.js:
  264:                 lang: 'fr',

/Users/JB/Desktop/authoring.js/src/app/common/helpers/handlebars-addons.js:
   16:   I18n.defaultLocale = 'fr';
   17:   I18n.locale = 'fr';
  104:   moment.lang('fr', {

/Users/JB/Desktop/authoring.js/src/app/common/root/application.js:
   18:     fr: I18n.translations.fr.redactor
