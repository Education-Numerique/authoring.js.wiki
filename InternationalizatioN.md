# Internationalization : I18N

There is a modest beginning of implementation of I18N in **authoring.js**.
However, at the present stage - as are still running on the V0 - lots of french messages are still hard coded.

The strategies for internationalization are quite different in the two main sections of authoring.js:
* the activity player,
* the authoring environment.

## Usage
Syntax for localization using handlebars/ember
    title="{{localize nav.register.tip}}"

The translation of the 'nav.register.tip' string sits in the dictionary file **authoring.js/src/app/common/i18n.js** under line
    9 fr: 

The translations for the rich text editor (Redactor) are in **authoring.js/src/app/common/root/application.js**
    18:     fr: I18n.translations.fr.redactor

## Declarations
the declarations 

**authoring.js/src/app/common/helpers/handlebars-addons.js**
* 19:   Ember.Handlebars.registerHelper('localize', function(key, options) {

**authoring.js/src/app/common/helpers/ember-addons.js**
* 264:   lang: 'fr',

**authoring.js/src/app/common/helpers/handlebars-addons.js**
*  16:   I18n.defaultLocale = 'fr';
*  17:   I18n.locale = 'fr';
* 104:   moment.lang('fr', {


