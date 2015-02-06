Pico should be lean, simple and fast. There are pull requests for all kinds of things but I see most of these as "customisations", which are fine for the sites you may be building, but they are not global functionality which should be included in Pico core.

Part of the idea behind Pico is that it is a base to build on top of. So customisations are actually exactly what you should do with Pico but I don't want to bloat the core with features that not everyone will use. So if you make a customisation that you think others will benefit from then consider making it into [a plugin](Pico-Plugins) first.

If you definitely think your feature should be in the core then feel free to add it to the "User Feature Requests" list below. Note that if you are submitting pull requests they should be small (i.e. one feature per request), stick to existing coding conventions and documentation should be updated if required.

**Approved Feature Requests**

* Better navigation structure
* Better way of splitting up "blog" content and normal pages
* Unit tests

**User Feature Requests**

* multiple column/block support see https://github.com/NeoBlack/Pico/tree/feature/multiColumnSupport
* optimize performance: e.g. do not parse content in get_pages call
* optimize performance: use singleton classes for objects like a page
* code refactoring: build model and repository classes for objects like pages
* code refactoring: code cleanup for Pico::__construct() split of in some init methods
* code refactoring: use a registry pattern instead of "passing by reference" e.g. for template engine
* better navigation concept: e.g. multi level navigations, navigation templates
* allow Markdown configuration. e.g set in config
* Add a RESTful API
* Make dedicated API Client with a UI akin to Ghost
* Command-line tool to control/administrate/deploy 
* Remove all {{ files }} scanning/parsing from core and put it into a plugin 