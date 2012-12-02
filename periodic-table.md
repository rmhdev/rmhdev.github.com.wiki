Display information about chemical elements.

## Requirements

* App must be for mobile devices.
  * For ALL devices.
  * Maybe for desktop (optional).
* Language: must be in english.
  * In the future, multilingual: es, eu, ... (optional)
* Search using filters:
  * Name.
  * Category.
  * Others? (optional).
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
  * How? Silex, Slim, Nodejs (very interested in this one).
  * Info must be in a database: MongoDB, PostgreSQL.
* Frontend:
  * Lungojs (mobile framework).
  * Angularjs.
  * JQuery mobile (already worked with it months ago).


## API calls

`GET /categories`

```json
{
  "categories": [
    {
      "name": "Alkali Metals",
      "slug": "alkali-metal",
      "numberOfElements": "7",
      "_links": [
        {
          "self": "/categories/alkali-metal"
        }
      ]
    },
    {
      "name": "Alkaline earth metals",
      "slug": "alkaline-earth-metal",
      "numberOfElements": "12",
      "_links": [
        {
          "self": "/categories/alkaline-earth-metal"
        }
      ]
    }
  ]
}
```

`GET /categories/alkali-metal`

```json
{
  "name": "Alkali Metals",
  "slug": "alkali-metal",
  "elements": [
    {
      "name": "Lithium",
      "number": "3",
      "symbol": "Li",
      "slug": "li",
      "_links": [
        {
          "self": "elements/li"
        }
      ]
    }
  ],
  "_links": [
    {
      "self": "/categories/alkali-metal"
    }
  ]
}
```

`GET /elements`

```json
{
  "page": "1",
  "totalPages": "12",
  "elementsPerPage": "10",
  "elements": [
    {
      "name": "Hydrogen",
      "symbol": "H",
      "slug": "h",
      "number": 1,
      "group": 1,
      "period": 1,
      "_links": [
        {
          "self": "elements/h",
          "category": "categories/non-metal"
        }
      ]
    }
  ]
}
```

`GET /elements/h`

```json
{
  "name": "Hydrogen",
  "symbol": "H",
  "slug": "h",
  "number": 1,
  "group": 1,
  "period": 1,
  "_links": [
    {
      "self": "elements/h",
      "category": "categories/non-metal"
    }
  ]
}
```