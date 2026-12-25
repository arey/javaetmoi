---
author: Antoine Rey
categories:
  - experience-report
date: "2014-02-09T19:13:56+00:00"
toc: true
thumbnail: /logo/logo-angularjs.svg
usePageBundles: true
summary: |-
  In the post [Elastifiez la base MusicBrainz sur OpenShift](https://github.com/angular/angular-seed/blob/master/README.md)
  (Elastify the MusicBrainz database on OpenShift), I explained how to index the **MusicBrainz** music encyclopedia
  in **Elasticsearch** with **Spring Batch**. The index had then been deployed on RedHat's **OpenShift** Cloud.<br>
  An HTML 5 application was available to browse the music albums indexed this way.
  To help me with it, [Lucian Precup](https://twitter.com/lucianprecup) had allowed me to adapt the application they had built for the workshop
  [Construisons un moteur de recherche](http://agenda2013.scrumday.fr/event/149) (Let's build a search engine) at the Scrum Day 2013 conference.<br>
  To deepen my knowledge of the **JavaScript ecosystem**, I had fun recoding this **front-end application** from scratch.
  It was an opportunity to adopt the best practices of the day: JavaScript MV\* framework, build tools, tests, code quality, packaging...<br>
  In this article, I will show you how to:

  1. Set up an Angular project with **Angular Seed**, **Node.js** and **Bower**
  2. Develop in full **AngularJS** and **Angular UI Bootstrap**
  3. Use the **elasticsearch-js** framework
  4. **Internationalize** an Angular application
  5. Run unit and functional tests on a JS application with **Jasmine** and **Karma**
  6. Analyze JavaScript source code with **jshint**
  7. Package the deliverable to deploy with **Grunt**
  8. Use the JavaScript **software factory** available in the Cloud: Travis CI, Coveralls.io and David

  The source code of the application is of course [available on GitHub](https://github.com/arey/angular-musicbrainz)
  and [can be tried online](http://angular-musicbrainz.javaetmoi.com/).

  ![Angular MusicBrainz web app screenshot](/2014/02/developper-industrialiser-web-app-recherche-angularjs/angular-musicbrainz-screenshot.png)
tags:
  - angularjs
  - bootstrap
  - bower
  - elasticsearch
  - grunt
  - jasmine
  - javascript
  - jshint
  - karma
  - nodejs
  - npm
  - test
  - travis
title: Developing and industrializing a web app with AngularJS
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2014/02/developing-and-industrializing-a-web-app-with-angularjs/

---
![AngularJS logo:right](/logo/logo-angularjs.svg)In the post [Elastifiez la base MusicBrainz sur OpenShift](https://github.com/angular/angular-seed/blob/master/README.md)
(Elastify the MusicBrainz database on OpenShift), I explained how to index the **MusicBrainz** music encyclopedia
in **Elasticsearch** with **Spring Batch**. The index had then been deployed on RedHat's **OpenShift** Cloud.  
An HTML 5 application was available to browse the music albums indexed this way.
To help me with it, [Lucian Precup](https://twitter.com/lucianprecup) had allowed me to adapt the application they had built for the workshop
[Construisons un moteur de recherche](http://agenda2013.scrumday.fr/event/149) (Let's build a search engine) at the Scrum Day 2013 conference.  
To deepen my knowledge of the **JavaScript ecosystem**, I had fun recoding this **front-end application** from scratch.
It was an opportunity to adopt the best practices of the day: JavaScript MV\* framework, build tools, tests, code quality, packaging...  
In this article, I will show you how to:

1. Set up an Angular project with **Angular Seed**, **Node.js** and **Bower**
1. Develop in full **AngularJS** and **Angular UI Bootstrap**
1. Use the **elasticsearch-js** framework
1. **Internationalize** an Angular application
1. Run unit and functional tests on a JS application with **Jasmine** and **Karma**
1. Analyze JavaScript source code with **jshint**
1. Package the deliverable to deploy with **Grunt**
1. Use the JavaScript **software factory** available in the Cloud: Travis CI, Coveralls.io and David

The source code of the application is of course [available on GitHub](https://github.com/arey/angular-musicbrainz)
and [can be tried online](http://angular-musicbrainz.javaetmoi.com/).

![Angular MusicBrainz web app screenshot](angular-musicbrainz-screenshot.png)

## Starting a project with Angular Seed

Hosted on GitHub and maintained by the authors of Angular, the [**angular-seed**](https://github.com/angular/angular-seed) project
lets you start an Angular application quickly. Besides the **application skeleton**, this project provides:

- **sample tests**, both unit tests and so-called end-to-end tests,
- .sh or .bat **scripts** to **run** these different types of **tests**
- a JS **script** to **start a web server** under NodeJS

The [README.MD](https://github.com/angular/angular-seed/blob/master/README.md) explains in depth how the project is organized
and what each file is for.  
Once this repository has been cloned from GitHub or unzipped locally, you can customize it as you wish.

An alternative to angular-seed would be to use [Yo](https://github.com/yeoman/yo) to generate the application skeleton,
on a principle similar to Maven archetypes.

## Running the application

Since the blank application provided by Angular Seed is a full HTML application, there is no need to deploy it
in a JEE application server or a web container. **A simple web server** such as Apache or Nginx is required.  
**Firefox** users can even do without a web server and open the _app/index.html_ file directly from their disk.  
As Chrome does not have this ability (Ajax requests that fetch a file from the disk are blocked),
you can use the web server installed on your development machine.

As a web server, you can use the _scripts\\web-server.js_ script to start one written entirely in JavaScript.
The only prerequisite is [**installing NodeJS**](http://nodejs.org/), which embeds Google's V8 JavaScript engine.
Note that NodeJS and its package manager [**npm**](https://npmjs.org/) will be needed in the rest of this article
to install the tools, build the application, upgrade the dependencies or run the tests.

Once NodeJS is installed and added to the system PATH, run the following command to start the server:

```batch
D:\Dev\angular-musicbrainz>node scripts\web-server.js
Http Server running at http://localhost:8000/
```

Enter the URL [http://localhost:8000/app/index.html](http://localhost:8000/app/index.html) in the browser of your choice.
The HTTP requests appear on the console:

```batch
GET /app/index.html Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/31.0.1650.63 Safari/537.36
GET /app/lib/bootstrap/dist/css/bootstrap.css Mozilla/5.0d (Windows NT 6.1; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/31.0.1650.63 Safari/537.36
GET /app/lib/bootstrap/dist/css/bootstrap-theme.css Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/31.0.1650.63 Safari/53
GET /app/lib/angular-resource/angular-resource.js Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/31.0.1650.63 Safari/537.
…
```

## Project structure

The directory structure of the project follows that of Angular Seed. The table below lists the third-party libraries used by the application.

| Directories / files | Description |
|---|---|
| **app/** | Source code and resources of the application |
| **css/** | CSS style sheets |
| **i18n/** | JSON translation files of the application |
| **img/** | Images and icons |
| **index.html** | Main page of the Single Page Application |
| **js/** | JavaScript files specific to the application |
| **app.js** | Module declaration and application startup |
| **controllers.js** | Angular controllers specific to the application |
| **directives.js** | Angular directives specific to the application |
| **filters.js** | Angular filters / formatters specific to the application |
| **routes.js** | Route configuration |
| **services.js** | Services specific to the application |
| **lib/** | Third-party libraries declared in bower.json |
| **angular/** | Main Angular module |
| **angular-i18n/** | Translation files provided by Angular |
| **angular-mocks/** | Mocks used to stub Angular services |
| **angular-resource/** | REST access to server resources |
| **angular-route/** | View routing based on the URL |
| **angular-sanitize/** | Standard filters |
| **angular-scenario/** | DSL for end-to-end test scenarios |
| **angular-ui-boostrap-bower/** | Angular widgets based on Bootstrap |
| **bootstrap/** | Page layout and visual style |
| **elasticsearch-js/** | JavaScript client for Elasticsearch |
| **jquery/** | DOM manipulation |
| **partials/** | HTML templates of the application views |
| **directives/** | HTML templates of the application directives |
| **conf/** | Karma configuration of the unit and e2e tests |
| **dist/** | Destination directory of the production deliverable |
| **node\_modules/** | NodeJS modules used by Grunt |
| **scripts/** | Shell, JS and batch scripts used to run the tests and start a web server |
| **test/** | Source code of the tests |
| **e2e/** | End-to-end tests |
| **unit/** | Unit tests |

## Automation with Grunt

**[Grunt](http://gruntjs.com/)** can be compared to [Gradle](http://www.gradle.org/) in the JavaScript world.
It runs tasks under NodeJS and is particularly useful for automating certain development tasks.
Installing it takes a single command:

```sh
npm install -g grunt-cli
```

The **npm** package manager then downloads and installs the NodeJS modules that the Grunt script needs.
Command to run at the root of the directory, at the same level as
the [package.json](https://github.com/arey/angular-musicbrainz/blob/master/package.json "package.json") file:

```sh
npm install
```

The `node_modules` subdirectory is populated with the modules declared in
the [package.json](https://github.com/arey/angular-musicbrainz/blob/v1.0/package.json) file.

Since Angular Seed does not configure Grunt, I drew on [various examples](http://gruntjs.com/sample-gruntfile)
to put together the [Gruntfile.js script](https://github.com/arey/angular-musicbrainz/blob/v1.0/package.json).

Here are a few useful commands:

- **grunt test**: runs the unit tests and then the end-to-end tests
- **grunt server**: starts a web server, opens the application page and, just like JRebel, hot-reloads the code modified from your IDE.
- **grunt jshint**: checks the quality of the JavaScript production code
- **grunt build**: builds the deliverable to install on the web server. The generated files are made available in the `dist` subdirectory.
- **grunt karma:coverage**: generates the unit test coverage.
  The report, in HTML format, is available in the _coverage\\PhantomJS 1.9.2 (Windows 7)\\lcov-report_ subdirectory

During the development of the web application, for debugging purposes, the JavaScript code is not minified and is split into several files,
and so are the CSS style sheets.  
On a principle similar to what [Jawr](https://jawr.java.net/) offers in the Java world,
the build step produces the lightest possible deliverable. Here are the operations performed:

1. The JavaScript code and the CSS style sheets are concatenated and then minified. Example of a directive to place in the HTML code:  

   ```default
   build:js directive on the index.html page
   ```



1. Bitmap and vector images are reduced in size.
1. The HTML pages that reference these static resources are updated accordingly.

## Bower dependencies

As seen in the previous section, the modules needed by the Grunt-based build infrastructure are retrieved using npm and the package.json file.

The libraries needed to develop the application (Angular, Bootstrap) and its tests are managed by a second dependency system,
namely [**Bower**](http://bower.io/). This tool lets you search for libraries with the **`bower search <library-name>`** command.
The **`bower install <library-name> --save(-dev)`** instruction downloads the library and references it in
the **[bower.json](https://github.com/arey/angular-musicbrainz/blob/v1.0/bower.json)** file.
The libraries are installed in the _app/lib_ directory configured in
the [.bowerrc](https://github.com/arey/angular-musicbrainz/blob/v1.0/.bowerrc) file.

Relying on the [bower.json](https://github.com/arey/angular-musicbrainz/blob/master/bower.json "bower.json") file,
the **_bower install_** command retrieves all the dependencies used by the application.
It can also update the dependencies during a version upgrade.

In theory, there is no need to store these dependencies in the source code manager (here GitHub).
In practice, it is useful to be able to run the application without having to install either NodeJS or Bower.

## Application architecture

In April 2013, I discovered Angular at Devoxx France.
I [presented its mechanisms and key features right here](/2013/04/angularjs-devoxx-france-2013/).
After teaching myself and running a workshop on this framework, I couldn't wait to use it on a personal project
(while waiting for a future professional one). And I may as well tell you right away, I was not disappointed:
I really enjoyed developing the front end of my angular-musicbrainz search application.

From an application architecture point of view, this single page application is made up of **3 main HTML files**:

1. [index.html](https://github.com/arey/angular-musicbrainz/blob/v1.0/app/index.html): bootstraps the application
   by initializing the HTML layout (essentially the menu) and downloading the JavaScript, HTML and CSS files it needs to work
1. [partials\\search.html](https://github.com/arey/angular-musicbrainz/blob/v1.0/app/partials/search.html): the view for searching
   and displaying the results. The implementation of this view is what we will present in the rest of this post.
1. [partials\\info.html](https://github.com/arey/angular-musicbrainz/blob/v1.0/app/partials/info.html): a view listing a few useful URLs.

The JavaScript code of the application is split along technical lines.
Each technical layer (controllers, services, filters and directives) has its own JavaScript file and Angular module.  
This simple organization is convenient for small applications.
On larger applications, [a functional split is preferable](https://medium.com/opinionated-angularjs/9f01b594bf06s).

### Services

The application relies on 4 **services** implemented in
the [services.js](https://github.com/arey/angular-musicbrainz/blob/v1.0/app/js/services.js) file:

| Service name | Features |
|---|---|
| **es** | Creates and configures an Elasticsearch client. Relies on the factory provided by the [elasticsearch-js](http://www.elasticsearch.org/guide/en/elasticsearch/client/javascript-api/current/index.html) library. |
| **searchService** | Business code grouping the Elasticsearch JSON search queries. 2 methods are available: one for full text search and the other for autocompletion. |
| **userLanguage** | Gives access to the user's locale. |
| **translation** | Retrieves the application's translation file. |

### Filters

The HTML templates rely on 5 custom **filters**

| Filter name | Usage | Rendering |
|---|---|---|
| **interpolate** | `{ 'v%VERSION%' \| interpolate }` | V1.0 |
| **joinBy** | `{{hit._source.tags \| joinBy:' - '}}` | pop - rock - blues |
| **reverse** | `ng-repeat="rating in facets.rating.entries \| reverse"` | [![Number of albums per rating, best rating first](angular-musicbrainz-rating.png)](angular-musicbrainz-rating.png) |
| **artistTypeLabel** | `{{type.term \| artistTypeLabel}}` | Artiste (fr) or Artist (en) |
| **yearFormat** | `{{range \| yearFormat}}` | Avant 1970 (fr) |

For the implementation details, refer to the [filters.js](https://github.com/arey/angular-musicbrainz/blob/v1.0/app/js/filters.js)
source code and to the unit tests that document them:
[filterSpecs.js.](https://github.com/arey/angular-musicbrainz/blob/v1.0/test/unit/filtersSpec.js)

### Directives

2 **graphical widgets** were built using **directives**:

| Directive | Usage | Rendering |
|---|---|---|
| **Cover** | `<cover album-id="hit._source.id"> </cover>` | [![Album cover](angular-musicbrainz-cover.png)](angular-musicbrainz-cover.png) |
| **Rank** | `<rank score="hit._source.rating.score"> </rank>` | [![Star rating](angular-musicbrainz-rank1.png)](angular-musicbrainz-rank1.png) |

Note that the [Angular Bootstrap rating directive](http://angular-ui.github.io/bootstrap/#/rating) offers an alternative to the rank directive.
The latter reuses the [MusicBrainz](http://musicbrainz.org/artist/a3cb23fc-acd3-4ce0-8f36-1e5aa6a18432/ratings) CSS,
which makes it possible to adjust the shading of the stars down to the pixel.

To make the code of the directives more readable and maintainable, the HTML templates of these 2 directives
were moved out to dedicated HTML files.  
Example [rating.xml](https://github.com/arey/angular-musicbrainz/blob/v1.0/app/partials/directives/rating.html):

```markup
<span class="inline-rating">
  <span class="star-rating small-star">
     <span style="width:{{score+ceil}}%;" class="current-rating">{{score}}</span>
  </span>
</span>
```

The Karma unit test configuration had to be adjusted accordingly:

```java
// generate js files from html templates to expose them during testing.
   preprocessors : {
        'app/partials/directives/**/*.html': ['ng-html2js']
    },

```

### Controllers

Each view of the application has its own **controller**.
The [controller.js](https://github.com/arey/angular-musicbrainz/blob/v1.0/app/partials/directives/rating.html) file
therefore defines two of them: `SearchCtrl` and `InfoCtrl`.  
The trivial `InfoCtrl` controller puts into the scope of the **_info_ view** the 2 URLs that are displayed and formatted
with the Angular [ngLinky](http://docs.angularjs.org/api/ngSanitize.filter:linky) directive

Controller:

```js
$scope.demoUrl = 'http://angular-musicbrainz.javaetmoi.com/';
```

Template:

```xhtml
<li>Online Demo: <span ng-bind-html="demoUrl | linky"/></li>
```

The **`SearchCtrl` controller** holds all the application logic.
It provides both the **functions** that react to user actions and the **data** used by Angular when rendering the `search` view.
Here are the main ones:

| Property | Type | Description |
|---|---|---|
| **fullTextSearch** | function | Runs a full text search when the "MusicBrainz Search" button is clicked. |
| **autocomplete** | function | Runs an autocompletion query on every keystroke in the search field. |
| **selectPage** | Function | Lets the user select a range of results. Runs an Elasticsearch search on the given range. |
| **searchResp** | Data | Elasticsearch results of a full text search. |
| **pageSize** | Data | Number of results to display on the screen. |
| **currentPage** | Data | Range of results currently displayed. |
| **pageSizes** | Data | Range sizes the user can choose from. |

### Routes

Compared to the angular-seed template, the **route configuration** was moved to a dedicated file,
[routes.js](https://github.com/arey/angular-musicbrainz/blob/v1.0/app/js/routes.js).

### Application

The 6th and last Angular module is the `musicAlbumApp` **application module** declared in
the [app.js](https://github.com/arey/angular-musicbrainz/blob/v1.0/app/js/app.js) file.
Besides declaring the **Angular modules** the application needs, this module is responsible for determining
the language in which the interface should be displayed and then loading the appropriate data. We will come back to this later in this article.

## Using elasticsearch-js

To query the Elasticsearch cluster from the browser, I studied 3 options:
Angular's [native $http service](http://docs.angularjs.org/api/ng.$http), the [elastic.js](http://www.fullscale.co/elasticjs/) library
and the **[elasticsearch-js](https://github.com/elasticsearch/elasticsearch-js)** library.
I chose the latter, which was released in December 2013
and [promoted by Elasticsearch.org](http://www.elasticsearch.org/blog/client-for-node-js-and-the-browser/).
By creating [GitHub issues](https://github.com/elasticsearch/elasticsearch-js/issues/created_by/arey),
I was lucky enough to contribute to the improvement of this young but already very mature library.

The **esFactory module** lets you declare a JavaScript Elasticsearch client in a few lines. Here are the parameters I set:

```java
angular.module('musicAlbumApp.services', ['ngResource'])
    .value('version', '1.0')
    // elasticsearch.angular.js creates an elasticsearch
    // module, which provides an esFactory
    .service('es', ['esFactory', function (esFactory) {
        return esFactory({
            hosts: [
                // you may use localhost:9200 with a local Elasticsearch cluster
                'es.javaetmoi.com:80'
            ],
            log: 'trace',
            sniffOnStart: false
        });
    }])
```

I deliberately disabled the **sniffOnStart** feature.
Indeed, I configured the Nginx reverse proxy to let only _\_search_ requests through.
The HTTP HEAD requests sent by the client to determine the availability of the various cluster nodes were therefore rejected.

Calling the Elasticsearch search service is also very simple.
The `body` attribute of
the _[search](http://www.elasticsearch.org/guide/en/elasticsearch/client/javascript-api/current/api-reference-1-0.html#api-search-1-0)_
function provided by the API uses the standard JSON format for declaring queries.
In addition, the `index` and `type` attributes specify, respectively, on which Elasticsearch index and on which document type to run the search.
Here is an example of a call:

_Excerpt from the fullTextSearch method_

```java
.factory('searchService', ['es', function (es) {
        return {
            'fullTextSearch': function (from, size, text) {
                return es.search({
                    index: 'musicalbum',
                    type: 'album',
                    body: {
                        'from': from,
                        'size': size,
                        'query': {
                            'bool': {
                                'must': [
                                    {
                                        'fuzzy_like_this': {
                                            'fields': [
                                                'name',
                                                'artist.name',
                                                'year.string'
                                            ],
                                            'like_text': text,
                                            'min_similarity': 0.7,
                                            'prefix_length': 1
                                        }
                                    }
                                ]
                            }
                        },
                        'facets': {
                            'artist_type': {
                                'terms': {
                                    'field': 'artist.type_id'
                                }
                            },
                            'album_rating': {
                                'histogram': {
                                    'key_field': 'rating.score',
                                    'interval': 21
                                }
                            },
                            'album_year': {
                                'range': {
                                    'field': 'year',
                                    'ranges': [
                                        { 'to': 1970},
                                        {  'from': 1970, 'to': 1980},
                                        {  'from': 1980, 'to': 1990},
                                        {  'from': 1990, 'to': 2000},
                                        {  'from': 2000, 'to': 2010},
                                        {  'from': 2010 }
                                    ]
                                }
                            }
                        }
                    }
                });
            },
```

The _[search](http://www.elasticsearch.org/guide/en/elasticsearch/client/javascript-api/current/api-reference-1-0.html#api-search-1-0)_
function returns a promise of a response. To get the response returned by Elasticsearch, you can use the `then` method:

```js
searchService.fullTextSearch(from, $scope.pageSize.count, text).then(
                function (resp) {
                    $scope.searchResp = resp;
                    $scope.totalItems = resp.hits.total;
searchService.fullTextSearch(from, $scope.pageSize.count, text).then(
    function (resp) {
        $scope.searchResp = resp;
        $scope.totalItems = resp.hits.total;
    }
);
```

## Localization

Angular's **[$locale service](http://docs.angularjs.org/guide/i18n)** formats numbers and dates according to the user's language preferences.
There are as many JavaScript files as there are language / country combinations
(examples: _angular-locale\_fr-fr.js_, _angular-locale\_en-us.js_).

To load the appropriate file, the application must detect the language the user has set in their browser.
At first sight, the _window.navigator.userLanguage_ and _window.navigator.language_ DOM variables should have provided this information.
That would have been too easy.
The article
[Detecting a Browser's Language in Javascript](http://blog.dansingerman.com/post/909213798/detecting-a-browsers-language-in-javascript)
explains precisely why.  
The **_Accept-Language_** HTTP header can only be read on the web server side. Yet the application had been full JavaScript until then.
Converting the _index.html_ page to a PHP or JSP page would have been simple.
Nevertheless, I preferred to avoid any server-side installation.
So I used the [http://ajaxhttpheaders.appspot.com](http://ajaxhttpheaders.appspot.com) service hosted on Google App Engine.
Here is an example of how to use it:

```js
$http.jsonp('http://ajaxhttpheaders.appspot.com?callback=JSON_CALLBACK').
success(function (data) {
    var acceptLang = data['Accept-Language'];
    langRange = userLanguage.getFirstLanguageRange(acceptLang);
    language = userLanguage.getLanguage(langRange);
    if (sessionStorage) {
        sessionStorage.setItem('userLanguageRange', langRange);
    }
}).
finally(function () {
    loadI18nResources();
});
```

Once the user's language is known, jQuery's [$.getScript](http://api.jquery.com/jquery.getscript/) function
dynamically loads the corresponding Angular JavaScript file.  
To avoid excessive calls to the [http://ajaxhttpheaders.appspot.com](http://ajaxhttpheaders.appspot.com) service,
the language is kept in the browser's **sessionStorage**.  
For the sake of internationalization, the angular-musicbrainz application was translated into 2 languages: French and English.
The labels displayed on the screen therefore depend on the user's preferences.
The system I implemented is inspired by what is proposed in the articles
[Creating multilingual support using AngularJS](http://www.novanet.no/blog/hallstein-brotan/dates/2013/10/creating-multilingual-support-using-angularjs/)
and [Traduction des libellés dans les vues AngularJS](http://www.frangular.com/2012/12/traduction-des-libelles-dans-les-vues-angularjs.html)
(Translating labels in AngularJS views).
A **translation object** containing the translation of all the labels of a language is loaded from a JSON file
and then put into the parent scope ($rootScope).
This object can be accessed both in the HTML templates and on the JavaScript side:

```default
<label id="search-input-label" class="col-sm-3 control-label" ng-bind="translation.SEARCH_LABEL">Searching a music album</label>
```

```js
$scope.pageSizes = [
            {count: 5, label: '5 ' + $scope.translation.SEARCH_PAGE_RESULT},

```

## Graphical widgets

The [UI Bootstrap](http://angular-ui.github.io/bootstrap/) project provides a dozen Angular directives
based on [Bootstrap](http://getbootstrap.com/): date picker with calendar, accordion, tabs, progress bars, popup window, collapse,
image carousel...

Our search web app uses 3 of its directives:

Directive, visual and example of use in the HTML templates:

**typeahead**

[![Album suggestions while typing in the search field](angular-musicbrainz-typeahead.png)](angular-musicbrainz-typeahead.png)

```xhtml
<input type="text"
class="form-control"
ng-model="searchText"
typeahead="album for album
in autocomplete($viewValue)
| filter:$viewValue" />
```

**pagination**

[![Pagination widget](angular-musicbrainz-pagination.png)](angular-musicbrainz-pagination.png)

```xhtml
<pagination total-items="totalItems"
page="currentPage"
max-size="maxSize"
num-pages="numPages"
items-per-page="pageSize.count"
on-select-page="selectPage(page)">
</pagination>
```

**pager**

[![Previous and Next buttons](angular-musicbrainz-pager.png)](angular-musicbrainz-pager.png)

```xhtml
<pager total-items="totalItems"
page="currentPage"
on-select-page="selectPage(page)">
</pager>
```

As the examples above show, the UI Bootstrap directives extend HTML, either with new tags (e.g. `<pagination/>`),
or with attributes that enrich standard tags (e.g. typeahead on `<input/>`).

## Unit tests

With its **split** into modules, the ability to create **mocks** and the independence of the JavaScript code from the DOM,
Angular makes it possible to unit test every controller, service, filter, route and directive.
What's more, the blank [angular-seed](https://github.com/angular/angular-seed) application comes with all the test infrastructure:
**[Jasmine](http://pivotal.github.io/jasmine/)** specs to complete, **[Karma](http://karma-runner.github.io/)** configuration,
batch and shell scripts to run the tests. In other words, developers have no excuse for not **unit testing** their application.  
The angular-musicbrainz application has **36 unit tests**, covering **65%** of the source code.
Before you can run the unit tests, you need to install the following four Karma modules:

```sh
npm install -g karma karma-junit-reporter karma-ng-html2js-preprocessor karma-coverage
```

The unit tests can be run in 2 ways:

1. With the grunt command: `grunt karma`
1. Or with a script: `scripts\test.bat`

Karma runs the tests and then waits for changes.
Indeed, like [infinitest](http://infinitest.github.com/), Karma reruns the tests every time the source code or the tests change.
This proves very handy for catching any regression as early as possible, or for working in TDD.

Another aspect of Karma: it can run the tests simultaneously in one or more browsers.
In the [karma.conf.js](https://github.com/arey/angular-musicbrainz/blob/v1.0/config/karma.conf.js) configuration file,
I chose **Google Chrome** and the headless browser **[PhantomJS](http://phantomjs.org/)**.

Once you have got the hang of how a test case is structured (`describe`, `beforeEach` and `it` keywords),
writing the test code is more or less simple.
The main difficulty comes from the heavy configuration needed to stub the dependencies.
For example, here is how to test the `fullTextSearch` function of the `SearchCtrl` controller:

```javascript
it('fullTextSearch should put the searchResp variable into the scope', function () {

            expect(scope.searchResp).toBeUndefined();
            expect(scope.isAvailableResults()).toBeFalsy();
            expect(scope.isAtLeastOneResult()).toBeFalsy();

            scope.fullTextSearch('U2', 1);
it('fullTextSearch should put the searchResp variable into the scope', function () {

    expect(scope.searchResp).toBeUndefined();
    expect(scope.isAvailableResults()).toBeFalsy();
    expect(scope.isAtLeastOneResult()).toBeFalsy();

    scope.fullTextSearch('U2', 1);

    // scope.$digest() will fire watchers on current scope,
    // in short will run the callback function in the controller that will call anotherService.doSomething
    scope.$digest();

    expect(scope.searchResp).toBeDefined();
    expect(scope.totalItems).toBeDefined();
    expect(scope.isAvailableResults()).toBeTruthy();
    expect(scope.isAtLeastOneResult()).toBeTruthy();
});

```

The `SearchCtrl` controller relies on the `searchService` service, whose `fullTextSearch` function had to be stubbed.
In the end, the developer writes more test code than tested code.  
Let's hope the Karma / Jasmine duo matures over time.
In Java, using
the [`@Mock`](http://docs.mockito.googlecode.com/hg/latest/org/mockito/Mockito.html#mock_annotation)
and [`@InjectInto`](http://www.unitils.org/apidocs/org/unitils/inject/annotation/InjectInto.html) annotations
does drastically reduce this kind of code.

Last but not least, the final point to know when writing tests concerns assertions.
Jasmine comes with a number of [ready-to-use matchers](https://github.com/pivotal/jasmine/wiki/Matchers), and lets you write your own.

## End-to-end tests

Like [Selenium](http://docs.seleniumhq.org/) in the Java world, Karma lets you write and run functional scenarios.
A prerequisite for running them is that the web application must be started.

Here again, the blank [angular-seed](https://github.com/angular/angular-seed) application comes with all the necessary e2e test infrastructure.
As a prerequisite, the [karma-ng-scenario](https://github.com/karma-runner/karma-ng-scenario) module must be installed with npm:

```sh
npm install -g karma-ng-scenario
```

The e2e tests can be run from the command line: `scripts\e2e-test.bat`

For writing the test scenarios, the [angular-scenario](http://docs.angularjs.org/guide/dev_guide.e2e-testing) module provides a DSL
to select DOM elements and simulate user events.
Note that the [Protractor framework](https://github.com/angular/protractor) is due to replace this module eventually.  
As the code excerpt below shows, the code remains readable:

```javascript
describe('search', function () {

    beforeEach(function () {
        browser().navigateTo('#/search');
    });

    it('should render search when user navigates to /search', function () {
        expect(element('#search-input-label').text()).
        toContain('music');
    });

    it('U2 album search', function () {
        input('searchText').enter('U2');
        element(':button').click();
        expect(element('#result-number').text()).
        toContain('22');

    });

});
```

Created by one of the Angular developers, Karma has the advantage of knowing Angular's inner workings.
This ability lets it solve the Ajax request problems often encountered in Selenium tests.
Farewell to delays and other [`waitForElement`](http://agilesoftwaretesting.com/selenium-wait-for-ajax-the-right-way/) calls.

Running the end-to-end tests in Chrome:

![End-to-end tests running in Chrome with Karma](angular-musicbrainz-e2e.png)

## Quality control with JSHint

An active fork of [jslint](http://www.jslint.com/), **[JSHint](http://www.jshint.com/)** is akin to Checkstyle in the Java world.
This Open Source tool performs several types of checks on JavaScript files:

- Naming conventions
- Formatting rules
- Best practices to avoid potential bugs

The [.jshintrc](https://github.com/arey/angular-musicbrainz/blob/master/.jshintrc) configuration file lets you enable each of
[the dozens of rules](https://gist.github.com/haschek/2595796) offered by JSHint.
For example, the `curly` rule, which is enabled on our project, checks that no braces are missing in loops and conditions.

The JavaScript files can then be checked either from the command line:

```sh
D:\Dev\angular-musicbrainz>grunt jshint
Running "jshint:all" (jshint) task
Linting app/js/services.js ...ERROR
[L140:C17] W116: Expected '{' and instead saw 'return'.
return undefined;
```

Or directly from IntelliJ IDEA once configured:

![JSHint settings in IntelliJ IDEA](angular-musicbrainz-jshint.png)

![JSHint warning displayed in the IntelliJ IDEA editor](angular-musicbrainz-jshint2.png)

JSHint is right at home on a large project on which many developers work and will then take turns maintaining it.
On more modest applications such as angular-musicbrainz, it has the merit of training and warning junior JavaScript developers.

## JavaScript software factory

In the post [Ma petite usine logicielle](/2012/12/ma-petite-usine-logicielle-github-cloudbees/) (My little software factory),
I explained how to use [CloudBees](http://www.cloudbees.com/) and GitHub to industrialize your Java projects.
As you will have gathered, continuous integration and task automation are close to my heart.
So I naturally looked at what was available in the JavaScript world, which is not to be outdone.
Here is what I set up on angular-musicbrainz.

Already in place on my Java projects with Maven, **[Travis CI](https://travis-ci.org/)** is a continuous integration platform
available free of charge for Open Source projects.
This platform has the advantage of supporting NodeJS and can therefore integrate JavaScript applications.

The configuration of the Travis build is in
the [.travis.yml](https://github.com/arey/angular-musicbrainz/blob/master/.travis.yml) file:

```yaml
language: node_js
node_js:
  - 0.10

before_script:
  - npm install -g grunt-cli

script:
  - grunt karma:ci

after_success:
  - grunt coverage
```

We ask Travis to install the Grunt client before running the unit tests and publishing the code coverage.
The build is triggered on every commit to the GitHub repo. The console output is displayed in real time:

![Travis CI build of the angular-musicbrainz project](angular-musicbrainz-travis.png)


If the build fails, you can be notified by email, IRC, webhook...

Besides generating a code coverage report, the `grunt coverage` command sends this report to the **[Coveralls](https://coveralls.io/)** service.
Coveralls keeps a history of the coverage rate and provides a UI to browse through the analyzed files.

The [build history of the angular-musicbrainz project](https://coveralls.io/r/arey/angular-musicbrainz) is available online:

![Build history of angular-musicbrainz on Coveralls](angular-musicbrainz-coveralls1.png)


The [coverage rate of build no. 494581](https://coveralls.io/builds/494581) can also be viewed online:

![Build history of angular-musicbrainz on Coveralls](angular-musicbrainz-coveralls1.png)


Another interesting online service: being able to check quickly that an application's dependencies are up to date.
This is what **[David](https://www.david-dm.org/)** offers. Here is what David's summary looks like for
the [dev dependencies of angular-musicbrainz](https://david-dm.org/arey/angular-musicbrainz#info=devDependencies):

![Status of the angular-musicbrainz dev dependencies on David](angular-musicbrainz-david.png)

Note that a similar service for the dependencies used by Bower would be interesting.

Each of these services provides a dynamic **badge**. Conveniently, these badges can be displayed in the README.MD:

[![Travis, Coveralls and David badges in the README](angular-musicbrainz-build-status.png)](angular-musicbrainz-build-status.png)

## Conclusion

This long post has let me introduce you to the various facets of the JavaScript world
that I got to know throughout the development of this small search web application.  
**Using Angular is pleasant and reconciles me with** **JavaScript development**, which until then I did not find industrialized enough.
By reducing the number of lines of JavaScript code in favor of HTML, this framework lets you structure JavaScript code cleanly.
Those who have known applications where every page contains hundreds of lines of unorganized jQuery will undoubtedly appreciate it.

I am pleased to see that in just a few years the JavaScript ecosystem has caught up with Java's:
continuous integration, build tools, unit tests, functional tests, code quality metrics, dependency management, MVC, data-binding, POJO,
templating, dependency injection, modularization, a growing number of frameworks, an optimized execution engine, IDE support...
Hats off.
