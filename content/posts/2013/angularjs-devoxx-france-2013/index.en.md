---
author: Antoine Rey
categories:
  - conference
date: "2013-04-02T16:44:53+00:00"
toc: true
thumbnail: /logo/logo-angularjs.svg
usePageBundles: true
summary: |-
  Two weeks before teaching an in-company course on **AngularJS** for the first time, Thierry Chatel held a dress rehearsal in front of 200 developers
  eager to learn a little more about the latest addition to **Google**'s family of JavaScript frameworks.
  A Java / Swing developer at IBM in the early 2000s, Thierry then moved into architecture consulting before discovering AngularJS in the summer of 2011.
  Since then, Thierry has devoted a lot of energy to it and, in particular, runs [FrAngular.com](http://www.frangular.com/),
  the first French-language blog dedicated to this framework.
  But enough about our speaker, who would be only too embarrassed by it.

  Like many of the developers who came to this talk, I was curious to discover for myself the framework that had caused such a stir at Devoxx World 2012.
  And I might as well tell you right away: I was not disappointed.

  This 3-hour University session, entitled
  **[AngularJS, ou le futur du développement Web](http://www.devoxx.com/display/FR13/AngularJS%2C+ou+le+futur+du+developpement+Web)**
  (AngularJS, or the future of web development), was split into a theoretical first part followed by a more practical second one
  based on different types of applications: [Last Tweets](http://jsfiddle.net/tchatel/4FNeB/),
  a [Google Maps directive](http://plnkr.co/edit/gn1jVW?p=preview) and [Game Store](https://github.com/tchatel/angular-gamestore).
  Live coding and demos were on the menu.
  As a side note, [the slides of the presentation](https://tchatel.github.io/slides-angularjs/) are written in Markdown syntax
  and interpreted by the [Angular Showoff](https://github.com/tchatel/angular-showoff) tool which, as you will have guessed, is built on Angular.
  The main benefit is that they can embed Angular code, which is handy for in-slide demos such as:

  ```xhtml
  Your name: <input ng-model="me">
  Hello {{me}}!
  ```

  ![University session "AngularJS, or the future of web development" at Devoxx France 2013](/2013/04/angularjs-devoxx-france-2013/devoxxfr-2013-angularjs.jpg)
tags:
  - angularjs
  - devoxx
  - javascript
title: AngularJS at Devoxx France 2013
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2013/04/angularjs-at-devoxx-france-2013/

---
[![University session "AngularJS, or the future of web development" at Devoxx France 2013](devoxxfr-2013-angularjs.jpg)](devoxxfr-2013-angularjs.jpg)

Two weeks before teaching an in-company course on **AngularJS** for the first time, Thierry Chatel held a dress rehearsal in front of 200 developers
eager to learn a little more about the latest addition to **Google**'s family of JavaScript frameworks.
A Java / Swing developer at IBM in the early 2000s, Thierry then moved into architecture consulting before discovering AngularJS in the summer of 2011.
Since then, Thierry has devoted a lot of energy to it and, in particular, runs [FrAngular.com](http://www.frangular.com/),
the first French-language blog dedicated to this framework.
But enough about our speaker, who would be only too embarrassed by it.

Like many of the developers who came to this talk, I was curious to discover for myself the framework that had caused such a stir at Devoxx World 2012.
And I might as well tell you right away: I was not disappointed.

This 3-hour University session, entitled
**[AngularJS, ou le futur du développement Web](http://www.devoxx.com/display/FR13/AngularJS%2C+ou+le+futur+du+developpement+Web)**
(AngularJS, or the future of web development), was split into a theoretical first part followed by a more practical second one
based on different types of applications: [Last Tweets](http://jsfiddle.net/tchatel/4FNeB/),
a [Google Maps directive](http://plnkr.co/edit/gn1jVW?p=preview) and [Game Store](https://github.com/tchatel/angular-gamestore).
Live coding and demos were on the menu.
As a side note, [the slides of the presentation](https://tchatel.github.io/slides-angularjs/) are written in Markdown syntax
and interpreted by the [Angular Showoff](https://github.com/tchatel/angular-showoff) tool which, as you will have guessed, is built on Angular.
The main benefit is that they can embed Angular code, which is handy for in-slide demos such as:

```xhtml
Your name: <input ng-model="me">
Hello {{me}}!
```

## The key feature

The flagship feature our speaker was looking for in a JavaScript framework was **two-way data binding** between the model and the views.
So this is what Thierry particularly liked in Angular and highlighted from the very start of the presentation.
Two-way data binding means that an update of the JavaScript model is reflected in the UI and, conversely,
that a user interaction (e.g. typing in a text field) is immediately reflected in the model.
This is the behavior you typically find on the server side with technologies such as JSF, between the xhtml view and the managed beans.
Most of its JavaScript competitors only provide binding in one direction: from the model data to the HTML view.
In general, the reverse operation has to be implemented by hand in JavaScript by subscribing to DOM events, for example with jQuery.
Angular natively handles this binding, which HTML had been lacking until then.
In practice, this means drastically **less JavaScript code manipulating the DOM** and, implicitly, code that is easier to understand and to maintain.
I can confirm that, in the applications presented during this show, we did not see a single line of this type of code.
Another point in Angular's favor: neither the JavaScript model nor the various JS services written by the developer require any coupling with Angular.
This is reminiscent of the POJO side of Java and Spring beans. This is what gives the framework its little touch of magic.

## The mechanism

Thierry introduced the mechanism underlying data binding through Angular's slogan: **"HTML enhanced for webapps"**.
AngularJS chose to extend HTML, to enrich it with Angular **directives**, namely additional tags and attributes,
as well as expressions between {{double curly braces}}. The HTML page itself acts as the template.
When the application starts, during a compilation phase, the framework walks through the DOM looking for these tags,
then instruments the HTML code to provide the binding. From this point on, models and views are continuously synchronized.
Angular's strength lies in the fact that there is no need to use JavaScript to declare a template. It is the HTML page that is extended to play this role.

Under Angular's hood, change detection on the view side relies on events that come from the DOM (e.g. `onclick`, `onkeyup`)
or from outside (e.g. timeout, Ajax response).
Model changes, on the other hand, are detected by a very specific mechanism: **dirty checking**.
From what I understood, it makes it possible to watch any JavaScript object, to detect that a value has changed and then to execute JS code.
I can see a similarity with the way Hibernate works: it monitors the changes made to the objects attached to its session
in order to reflect them in the database.

Dirty checking relies on **watches**, listeners on the lookout for changes.
When compiling the template, Angular automatically sets watches on the expressions and HTML tags bound to a model.
For performance reasons, Thierry warned us that the watched expression must not be too expensive to evaluate.
For objects "not managed" by Angular (coming from third-party APIs, for example), the developer can declare watches imperatively.
This possibility was illustrated during the development of an Angular directive using the Google Maps API.
The goal was to watch the center of the map being moved with the user's mouse and, where applicable,
to update the 2 input fields for the latitude and the longitude, fields that can also be edited with the keyboard.

Syntax used to add a watcher:

```js
scope.$watch('center', function () { map.setCenter(scope.center); }, true);
```

As the center object has 2 properties, the boolean parameter `true` tells Angular that it must watch the object deeply.

To finish on this subject, our speaker left us dreaming by announcing that this dirty checking mechanism is being studied by the TC39 committee
(ECMAScript) under the name `Object.observe()`, and that some cutting-edge versions of browsers such as Chrome Canary or Chromium already implement it natively,
thus multiplying the current performance of Angular's dirty checking by 20.

## The other concepts

Of course, Angular's strength is not limited to two-way data binding alone.
The framework provides many concepts that Java developers know well:

- **MVC**: the Model View Controller pattern is an integral part of Angular. The enriched HTML represents the view.
  Actions placed on the view make it possible to call JavaScript controllers.
  These execute the application code and then make the data available to the view through a **context**.
  Thierry explained that controllers can work without the view, which is useful for testing.
  Manipulating the DOM in the controller is therefore a bad practice.
  Thierry also reminded us that the MVC pattern makes it possible to have several views for the same controllers / data;
  one view can thus be dedicated to mobile devices.
- **Dependency injection**: fans of Spring, Guice or CDI will be pleased to find this pattern in Angular.
  When a controller is instantiated, Angular injects the services it needs as parameters.
  These services can be provided by Angular (e.g. `$http` for REST calls) or by the developer, who will have configured them beforehand using a provider.
  For the curious, Thierry went into the details of the implementation, explaining that Angular relies on the method signature
  to determine which service to inject. The name of a parameter is interpreted as the name of the service to inject.
  This approach is a problem when the JS code is minified.
  It then becomes necessary to explicitly declare the names of the services to inject by means of an array of strings.
- **Service**: any JS object can be made available to the rest of the application as a service.
  Besides making it possible to share code that calls backend REST services, for example, services let you keep data between 2 controllers.
  Thierry took the example of a shopping cart from the [Game Store](https://github.com/tchatel/angular-gamestore) application.
- **Navigation**: navigation between the different views relies on the **routes** mechanism that PlayFramework developers know well.
  Back buttons, forward buttons and bookmarks are handled natively.
- **Scope**: in Java, whether in JSF or with Spring, beans have a scope. In Angular, this notion takes on another meaning.
  It should be seen as an execution context that can be specific to an Angular directive. Scopes are used when evaluating {{ expressions }}.
  When the referenced object is not present in the current context, Angular looks for it in the enclosing context,
  and so on, going up the hierarchy in the DOM.
  This reminds me of the EL of the Servlet API, which uses the page, request, session and application scopes in that order.
- **Filter**: in Angular, filters should not be compared to JavaEE or Spring Security filters, but to Unix pipes.
  Thierry used a filter to parse the text of a tweet and add an `<a>` tag to it when a URL is detected.
  Angular seems to come with a set of ready-to-use filters.

## Tests

Testing tools were not forgotten during this presentation.
For functional tests, [Karma](https://karma-runner.github.io/) (formerly Testacular) makes it possible to run tests in the browsers connected to the tool.
A demo was performed before our eyes with Chrome, Firefox, IE and from a smartphone.
Karma has the advantage of using the JavaScript engine of the various connected browsers.
Like [infinitest](https://infinitest.github.io/), Karma reruns the tests every time the code is saved.
Created by Vojta Jína, a lead developer of Angular, Karma knows how AngularJS works.
This allows it to transparently solve the problem of Ajax requests often encountered in Selenium tests.

As far as unit tests are concerned, Angular makes it possible to test JS controllers and services that need to call a server.
To do this, Angular provides the `$httpBackend` mock object, which can simulate a call to the server
and return the dataset required by the test (e.g. in JSON format).

Finally, when debugging, the [Batarang plugin for Chrome](https://chrome.google.com/webstore/detail/angularjs-batarang/ighdmehidhipcmcojjgiloacoafjmpfk)
makes it easier to inspect the DOM and the scopes.

## The target

According to our speaker, Angular primarily targets business applications, which usually make use of many input fields.
As it is dedicated to single-page applications (SPA), Thierry does not recommend it for websites, all the more so as they could not be indexed by Google.
A paradox.
Note that Angular is a framework used only on the client side, i.e. in the browser,
and that it therefore makes no sense to embed it on the server side (e.g. in Node.JS).

As Angular is still young, very few applications visible on the Net are based on it. Thierry nevertheless gave us a few examples:

- the new manager (customer control panel) of OVH, the French hosting provider,
- Google's "Doubleclick for publisher" site, dedicated to advertising professionals,
- and the YouTube site for the PS3.

## Limitations

Thierry told us about the limit of 2000 watches. A limit that is easy to exceed if you are not careful and if you have a powerful machine.
This threshold is all the more relevant on mobile devices.
One trick is to watch only the data visible to the user and to disable watches on expressions that will never change.

The Angular framework does not have any UI components. It makes it possible to reuse jQuery UI components, but an adapter is required.
External libraries such as [AngularUI](https://angular-ui.github.io/) or [AngularStrap](https://mgcrea.github.io/angular-strap/) are starting to appear.

Moreover, as a framework, Angular imposes a lot of structure. jQuery, a simple library, imposes much less.
An application based on Angular must therefore fully embrace its philosophy; there is no point in using only some of its building blocks.
Note, however, that it is possible to use Angular on only one part of your web application and to place it, for example, only on a simple div.

During the Q&A session, a developer in the audience pointed out that Angular requires a specific syntax to work under IE 7.
Making it work on old browsers therefore seems to require some adaptations.
Some features that are essential to any UI were not covered during this session. This is the case, for example, of the validation of data entered in forms.

## Conclusion

Despite its youth, AngularJS seems to be shaking up the abundant ecosystem of JavaScript frameworks (Backbone.js, Knockout, Ember.js).
Some already see it as the inspiration for HTML 6.
With DART, GWT and Angular, Google has several horses in the race. It remains to be seen which one will have the most stamina!

For my part, apart from the omnipresent jQuery, I had never taken the time to study one of these JavaScript frameworks
that are gradually dethroning server-side technologies.
This University session confirmed my choice to take a closer look at what AngularJS has to offer.
According to Thierry, learning JavaScript properly is a prerequisite. Liking it is a second one.
Before tackling the [Angular tutorials](http://docs.angularjs.org/tutorial), I will therefore start by digging out the book
[JavaScript, gardez le meilleur](http://www.amazon.fr/JavaScript-Gardez-meilleur-Crockford-Douglas/dp/2744023280)
(JavaScript: The Good Parts) by Douglas Crockford.

References:

- The slides of the University session on AngularJS at Devoxx France 2013:
  [https://tchatel.github.io/slides-angularjs/](https://tchatel.github.io/slides-angularjs/)
- French-language blog on the AngularJS framework: [http://www.frangular.com/](http://www.frangular.com/)
- Tutorial from the AngularJS site: [http://docs.angularjs.org/tutorial](http://docs.angularjs.org/tutorial)
- Concepts of the framework, from the official site: [http://docs.angularjs.org/guide/concepts](http://docs.angularjs.org/guide/concepts)
- Series of short videos made by John Lindquist: [http://egghead.io/](http://egghead.io/)
- Thierry Chatel's Last Tweets application: [http://jsfiddle.net/tchatel/4FNeB/](http://jsfiddle.net/tchatel/4FNeB/)
- Thierry Chatel's example of a Google Maps directive: [http://plnkr.co/edit/gn1jVW?p=preview](http://plnkr.co/edit/gn1jVW?p=preview)
- Thierry Chatel's Game Store application: [https://github.com/tchatel/angular-gamestore](https://github.com/tchatel/angular-gamestore)
- Angular Showoff tool used to create the slides: [https://github.com/tchatel/angular-showoff](https://github.com/tchatel/angular-showoff)
- Angular JS France Google+ community:
  [https://plus.google.com/communities/109984348857296908402](https://plus.google.com/communities/109984348857296908402)
