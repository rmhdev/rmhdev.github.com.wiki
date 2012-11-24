Display information about chemical elements.

## Requirements

* Must be web app:
  * First version must be for mobile device.
  * Maybe for desktop (in the future).
* Search using filters:
  * Name.
  * Category.
  * Others? (optional)
* View an specific element:
  * Show basic info.
  * Link to other elements (same category).
* View random element.
* Favorite elements (optional).
* Share elements (r u serious? optional).

## Resources

* [Periodic Table](http://en.wikipedia.org/wiki/Periodic_table): all the chemical elements.
* [Hydrogen](http://en.wikipedia.org/wiki/Hydrogen): example of one chemical element.
* [Element Categories](http://en.wikipedia.org/wiki/Collective_names_of_groups_of_like_elements): groups of elements.

## Basic proposal

**Home page:**
* Filter by:
  * Name (autocompleting input).
* "Random element" button.

**Show element**
* Name.
* Description.
* Basic properties.
* Group (with link).
* Related elements (with links).

**Group of elements**
* Name.
* Description.
* List of elements (with links).

## Infrastructure
* Chemical elements:
  * We need to obtain the information of chemical elements somewhere in the interwebz.
  * How? APIs, scrapping, ...
* RESTful web API:
  * We need it to consume the information.
  * It will let us create different apps.
  * How? Silex, Slim, ...