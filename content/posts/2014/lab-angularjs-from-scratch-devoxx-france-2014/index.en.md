---
author: Antoine Rey
categories:
  - conference
date: "2014-04-19T08:41:24+00:00"
toc: true
thumbnail: /logo/logo-angularjs.svg
usePageBundles: true
summary: |-
  At Devoxx France 2013, I discovered AngularJS during the University session on AngularJS led by Thierry Chatel.
  Won over by this framework, I published [a write-up of that University session](http://javaetmoi.com/en/2013/04/angularjs-at-devoxx-france-2013/) right here.
  Over the past year, I have continued learning it by coding a
  [front end for Elasticsearch with Angular](http://javaetmoi.com/en/2014/02/developing-and-industrializing-a-web-app-with-angularjs/).
  When I found out that [Matthieu Lux](http://swiip.github.io/) and [Olivier Huber](https://twitter.com/@olivierhuber) were running the
  [**Hands-on Lab** **"Angular JS from scratch: understanding Angular by rebuilding it from zero"**](http://cfp.devoxx.fr/devoxxfr2014/talk/FWA-551/AngularJS%20from%20scratch%20:%20comprendre%20Angular%20en%20le%20re-faisant%20de%20z%C3%A9ro)
  at [Devoxx France 2014](http://www.devoxx.fr/), I saw a now-or-never opportunity to deepen my knowledge
  and discover the mechanisms hidden behind the magic of Angular.


  This workshop was a great success: a packed room 10 minutes before it started and
  [a place on the podium of the best sessions of the morning](https://twitter.com/Swiip/status/456721029897781248/photo/1).
  To code the various exercises without regularly having to turn to the solutions, solid JavaScript knowledge was needed:
  prototypal inheritance, constructors, the scope of this, the underscore Swiss Army knife (each, clone, isEqual)...
  Besides, to appreciate the approach, a minimal knowledge of Angular also seemed essential to me.
  During the 3 hours of the Lab, we managed to implement 11 of the 12 steps initially planned (the last one being a bonus). The schedule was kept to perfectly.
  If you did not have the chance to attend this session and if you have 3 hours ahead of you, I recommend trying to do it at home.
  The workshop slides, the starting source code, the solutions and the Jasmine unit tests are available
  in Zenika's [angular-from-scratch](https://github.com/zenika/angular-from-scratch) GitHub repo.

  ![angular-from-scratch-devoxx-france-2014](/2014/04/lab-angularjs-from-scratch-devoxx-france-2014/2014-04-comprendre-AngularJS-en-le-recodant-photo.jpg)
tags:
  - angularjs
  - devoxx
title: Understanding AngularJS by recoding it at Devoxx France 2014
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2014/04/understanding-angularjs-by-recoding-it-at-devoxx-france-2014/

---
At Devoxx France 2013, I discovered AngularJS during the University session on AngularJS led by Thierry Chatel.
Won over by this framework, I published [a write-up of that University session](/en/2013/04/angularjs-at-devoxx-france-2013/) right here.
Over the past year, I have continued learning it by coding a
[front end for Elasticsearch with Angular](/en/2014/02/developing-and-industrializing-a-web-app-with-angularjs/).
When I found out that [Matthieu Lux](http://swiip.github.io/) and [Olivier Huber](https://twitter.com/@olivierhuber) were running the
[**Hands-on Lab** **"Angular JS from scratch: understanding Angular by rebuilding it from zero"**](http://cfp.devoxx.fr/devoxxfr2014/talk/FWA-551/AngularJS%20from%20scratch%20:%20comprendre%20Angular%20en%20le%20re-faisant%20de%20z%C3%A9ro)
at [Devoxx France 2014](http://www.devoxx.fr/), I saw a now-or-never opportunity to deepen my knowledge
and discover the mechanisms hidden behind the magic of Angular.

[![angular-from-scratch-devoxx-france-2014](2014-04-comprendre-AngularJS-en-le-recodant-photo.jpg)](2014-04-comprendre-AngularJS-en-le-recodant-photo.jpg)

This workshop was a great success: a packed room 10 minutes before it started and
[a place on the podium of the best sessions of the morning](https://twitter.com/Swiip/status/456721029897781248/photo/1).
To code the various exercises without regularly having to turn to the solutions, solid JavaScript knowledge was needed:
prototypal inheritance, constructors, the scope of this, the underscore Swiss Army knife (each, clone, isEqual)...
Besides, to appreciate the approach, a minimal knowledge of Angular also seemed essential to me.
During the 3 hours of the Lab, we managed to implement 11 of the 12 steps initially planned (the last one being a bonus). The schedule was kept to perfectly.
If you did not have the chance to attend this session and if you have 3 hours ahead of you, I recommend trying to do it at home.
The workshop slides, the starting source code, the solutions and the Jasmine unit tests are available
in Zenika's [angular-from-scratch](https://github.com/zenika/angular-from-scratch) GitHub repo.

The goal of this post is to guide you through the Lab. I will focus on the mechanisms needed to recode
[Angular's traditional "Hello World"](http://igorminar.github.io/ng-slides/angular-intro/#16).
You will therefore find a watered-down version of the Lab code here. Safeguards against infinite loops and comparisons by value will not be covered.
To better understand where the various steps of reimplementing Angular fit in, I will regularly rely on the diagram Olivier presented
at the beginning of the Lab:

[![angular-from-scratch-devoxx-france-2014-schema](2014-04-comprendre-AngularJS-en-le-recodant-digest.png)](2014-04-comprendre-AngularJS-en-le-recodant-digest.png)

The complete code of this post is [available on jsfiddle](http://jsfiddle.net/Elryk/gkk4m/) and also as a [gist](https://gist.github.com/arey/11011876).
To make it easier to refer to the Angular source code, the methods and objects used in this Lab deliberately have the same names as Angular's.

## Step 1: the $scope

Known to every Angular developer, the **scope** is the central object of the framework.
It makes the application's data model available to views and controllers.
Unlike other frameworks such as Backbone, you can put standard JavaScript objects (POJSO) in it.
What is special about the scope is that it can be observed. As in the Observer pattern, watchers can register and listen
for any change to the model, either as a whole or to a given part of it. Watchers are simply represented by a JavaScript array:

```js
function Scope() {
    this.$$watchers = [];
}
```

In general, Angular instantiates the scope of the various views making up a page for you.
For the purposes of the Lab, we instantiate it manually:

```js
var scope = new Scope();
```

In it, we define a labs object with 2 properties:

```js
scope.labs = {
    titre: "AngularJS from scratch",
    date: new Date()
}
```

The HTML page references the title of the labs object:

```xhtml
<h1 class="page-header" ng-bind="labs.titre">AngularJS from scratch</h1>
<input type="text" ng-model="labs.titre"/>
```

We will come back to the _ng-bind_ and _ng-model_ directives in steps 10 and 11.

## Step 2: Scope.$watch

As seen in the previous step, the scope contains an array of watchers. The goal of this step is to implement a **$watch function**
that adds a watcher to the scope's _$$watchers_ array. Anyone who wants to will then be able to monitor a piece of data in the scope.

```js
Scope.prototype.$watch = function (watcherFn, listenerFn) {
    var watcher = {
        watcherFn: watcherFn,
        listenerFn: listenerFn,
        last: undefined
    };
    this.$$watchers.push(watcher);
}
```

The `$watch` function is added to the prototype of `Scope`. Every `Scope` instance thus inherits this function.
The line `this.$$watchers.push(watcher);` poses no difficulty.

A watcher is characterized by 3 elements:

1. a `watcherFn` function indicating which piece of model data the caller wants to observe,
1. a `listenerFn` callback function called when a change is detected,
1. an internal `last` variable used to save the previous value of the model and to perform dirty checking.

Here is an example of a call to the `$watch` function:

```js
scope.$watch(function (scope) {
    return scope.labs.titre;
}, function (newValue, oldValue, scope) {
    console.log("The title changed from", oldValue, "to", newValue);
});
```

In practice, an Angular developer rarely calls this method explicitly.

## Steps 3 and 5: Scope.$digest and the digest loop

The **`$digest` function** is at the heart of Angular. On the diagram above, it represents the **digest loop**.
As its name suggests, its main algorithm consists of looping over the array of watchers until all the events have been processed.
By event, we mean a change in the model.
Here is an example implementation:

```js
Scope.prototype.$digest = function () {
    var dirty;
    do {
        dirty = false;
        _.each(this.$$watchers, function (watcher) {
            var newValue = watcher.watcherFn(this);
            if (watcher.last !== newValue) {
                watcher.listenerFn(newValue, watcher.last, this);
                watcher.last = newValue;
                dirty = true;
            }
        }.bind(this));
    } while (dirty);
}
```

A few explanations may be needed to understand this code:

- The iteration over the _$$watchers_ array is done with Underscore's each method
- The `watcherFn` method accepts the scope to observe as an argument. Here, a `this` is passed as a parameter.
  Without `bind(this)`, it would be the `this` of the inner function that would have been passed to `watcherFn`,
  and not the scope on which the `$digest` method is called. `bind(this)` is a native JavaScript technique I did not know about.
  It lets you force the value of `this`. A more widespread technique is to use a `var self=this;` before the declaration of the inner function.
  Underscore could also have been used to handle this recurring JavaScript issue.
- When a change is detected, the `listenerFn` callback function is called with the new value, the old value and the scope.

Each time a `$digest` is called, the `watcherFn` function of every watcher is called. This has a cost.
And that is why the authors of Angular encourage you to keep this function as lightweight as possible.
Network calls and complex algorithms are to be banned from it.

During the Lab, we added 3 improvements:

1. A first safeguard that prevents an infinite call by throwing an error after 10 iterations
1. A second safeguard that prevents recursive calls to the $digest method (step 7).
1. The ability to perform comparisons by value and not only by reference. Comparing arrays or object graphs then becomes possible (step 6).

## Step 4: Scope.$apply

The **_$apply_ function** executes an expression passed as an argument, then triggers a `$digest` no matter what:

```js
Scope.prototype.$apply = function (exprFn) {
    try {
        exprFn();
    } finally {
        this.$digest();
    }
}
```

This method is called internally by Angular when it needs to bind a piece of data, for example when the _ng-model_ directive is used in templates.
All Angular components call it.

Outside an Angular context, this method must be called explicitly by the developer. This is typically the case from a jQuery callback.
Since step 5 was covered at the same time as step 3, and steps 6 and 7 are optional for the goal we initially set, we move straight on to step 8.

## Step 8: make way for directives

In the HTML fragment shown at the beginning of the post, 2 directives enrich the HTML in the form of attributes: _ng-model_ and _ng-bind_.
In Angular, a directive is nothing more than a function or an object with well-defined properties.
For the purposes of the Lab, we will stick to the simple case: the function.
The **$$directives object** must make it possible to register the functions associated with these directives.
As a reminder, a JavaScript object can be used in the same way as an associative array (a Map in Java):
from the key (the string _'ng-bind'_), you retrieve the value (the _ng-bind_ function).
As for the **$directive** function, it lets you add a directive to the _$$directives_ object and read one from it.

```js
var $$directives = {};
var $directive = function (name, directiveFn) {
    if (directiveFn) {
        $$directives[name] = directiveFn;
    }
    return $$directives[name];
}
```

The _$directive_ function acts as both getter and setter for _$$directives_. The implementation uses a widespread JavaScript technique:
when only the name of a directive is passed as a parameter, the function acts as a getter.
When the name and the code of a directive are passed as parameters, the function registers the function before returning it.

Note that Angular developers never manipulate these 2 objects directly. They are used by Angular's dependency injection engine.

## Step 9: $compile the DOM

This step consists of writing the **$compile function**, in charge of recursively traversing the elements of the DOM.
The attributes of each element are traversed too.
When an attribute matches the name of a directive, the function implementing the directive is executed.
The code is easy to understand:

```js
var $compile = function(element, scope) {
    _.each(element.children, function (child) {
       $compile(child, scope);
    });
    _.each(element.attributes, function(attribute) {
        var directiveFn = $directive(attribute.name);
        if (directiveFn) {
            directiveFn(scope, element, element.attributes);
        }
    });
}
```

Two remarks about the code:

1. Contrary to what one might expect,
   all the attributes of the element on which the directive is placed are passed as a parameter to the `directiveFn` function.
1. The recursion over the child elements is launched before traversing the attributes of the element.
   Angular offers the choice with the `pre` and `post` properties. Generally speaking, `post` is to be preferred.

To ask our homemade framework to traverse the whole DOM, a single line of code is needed:

```js
$compile(document.body, scope);
```

Now that the framework knows how to discover directives in the DOM and call the corresponding function, it is time to implement a first directive.

## Step 10: ng-bind

The **ng-bind directive** listens to the data pointed to by the value of the _ng-bind_ attribute.
When the value changes, the DOM element (in our example, `<h1>`) is updated with the new value.

```js
$directive('ng-bind', function (scope, element, attributes) {
    scope.$watch(function(scope) {
        return eval('scope.' + attributes['ng-bind'].value);    // 'scope.labs.titre'
    }, function(newValue) {
        element.innerHTML = newValue;
    });
});
```

Although controversial, using the `eval` function simplifies the code here. During the Lab, Matthieu gave us its functional equivalent.
Based on the `split` and `reduce` functions, the code becomes unreadable for developers who do not practice this paradigm.

## Step 11: ng-model

**ng-model** is a directive that handles two-way data binding. Applied to the `<input/>` tag, it displays the content of the model in it,
even when that content changes, and updates the model when the user types data into the input field.
As this is a ++ version of the _ng-bind_ directive, the beginning of their implementations, corresponding to the first direction of the binding, is similar:

```js
$directive('ng-model', function(scope, element, attributes) {
    scope.$watch(function() {
        return eval('scope.' + attributes['ng-model'].value);
    }, function(newValue) {
        element.value = newValue;
    });
    element.addEventListener('keyup', function() {
        scope.$apply(function() {
            eval('scope.' + attributes['ng-model'].value + ' = \"' + element.value + '\"');
        });
    });
});
```

The _ng-model_ directive adds a JavaScript event listener. When the _'keyup'_ event occurs, the model is updated inside the _$apply_ function.
The latter triggers the digest loop, which notifies the _ng-bind_ tag.
It is through this mechanism that, when the user types text into the input, the `<h1>` title is updated accordingly.
The `eval` function is used here again. Angular does not call it because it has its own parser.

## Hello World

Once these 2 directives are registered, a change to the title of the labs simultaneously updates the `<h1>` title and the `<input>` field:

```js
scope.$apply(function () {
    scope.labs.titre = "Hello World";
})
```

[![angular-hello-world](2014-04-comprendre-AngularJS-en-le-recodant-hello-world.png)](http://jsfiddle.net/Elryk/gkk4m/)

## Conclusion

[92 lines of JavaScript](http://jsfiddle.net/Elryk/gkk4m/) were all it took to reimplement a minimalist version of the core of AngularJS.
You can try it out: the code works on IE 11, Firefox 28 and Chrome 34. Underscore helped make the code clearer and saved a few lines.
With only a few dozen hours of Angular under my belt, I hope that what I have shared with you here is free of errors.
If not, I am counting on the speakers and on you to correct me.
