---
author: Antoine Rey
categories:
  - conference
date: "2017-04-09T18:16:16+00:00"
toc: true
thumbnail: logo/logo_vuejs.svg
featureImage: vuejs-emmanuel.png
usePageBundles: true
summary: |-
  At previous editions of Devoxx France, I got acquainted with the JavaScript frameworks of the moment:
  [AngularJS](http://javaetmoi.com/en/2013/04/angularjs-at-devoxx-france-2013/) in 2013,
  then [Angular 2](http://javaetmoi.com/en/2016/04/angular-2-lab-at-devoxx-france-2016/)
  and [ReactJS](Devoxx_France-2016-Let_s_React.pdf) in 2016. This year, it was the turn of a newcomer, namely **Vue.js**.
  I tried it out in the [Hands-on Lab](http://cfp.devoxx.fr/2017/talk/USM-5688/Apres_Angular_et_React,_voici_..._VueJS)
  run by Emmanuel Demey and Aurélien Loyer. If you did not have the chance to attend, the humble **goal of this article is
  to help you complete this Lab on your own**, like a **tutorial**.
  It complements the code available in the [Lab's GitHub repository](https://github.com/Gillespie59/devoxx-vuejs/)
  as well as [the slides available online](http://slides.com/emmanueldemey-1/deck-13).
  You can also use it to see what a Vue.js application looks like and discover its main concepts.

  ![Vue.js presented by Emmanuel Demey at the Devoxx France 2017 Hands-on Lab](/2017/04/codez-lab-vue-js-devoxx-france-2017/vuejs-emmanuel.png)

  Emmanuel and Aurélien are web consultants at Zenika Lille. Already familiar with Angular, they discovered VueJS through a personal project.
  VueJS was presented to us as a library (and not a framework) dedicated to building HTML web interfaces.
  It aims to be **simple** and efficient, ideal for quickly creating a web application.
  Its main concepts are **Views** (it is not called Vue.js for nothing: "vue" is French for "view"), **Directives**, **Components** and **Binding**.
  Much like the **Shadow DOM** of Web Components, Vue.js lets you scope the CSS style of components.
  After this short introduction, on to the CodeLab.
tags:
  - devoxx
  - javascript
  - vue.js
title: Code the Vue.js lab from Devoxx France 2017
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2017/04/code-the-vue-js-lab-from-devoxx-france-2017/

---
At previous editions of Devoxx France, I got acquainted with the JavaScript frameworks of the moment:
[AngularJS](/en/2013/04/angularjs-at-devoxx-france-2013/) in 2013,
then [Angular 2](/en/2016/04/angular-2-lab-at-devoxx-france-2016/)
and [ReactJS](Devoxx_France-2016-Let_s_React.pdf) in 2016. This year, it was the turn of a newcomer, namely **Vue.js**.
I tried it out in the [Hands-on Lab](http://cfp.devoxx.fr/2017/talk/USM-5688/Apres_Angular_et_React,_voici_..._VueJS)
run by Emmanuel Demey and Aurélien Loyer. If you did not have the chance to attend, the humble **goal of this article is
to help you complete this Lab on your own**, like a **tutorial**.
It complements the code available in the [Lab's GitHub repository](https://github.com/Gillespie59/devoxx-vuejs/)
as well as [the slides available online](http://slides.com/emmanueldemey-1/deck-13).
You can also use it to see what a Vue.js application looks like and discover its main concepts.

Emmanuel and Aurélien are web consultants at Zenika Lille. Already familiar with Angular, they discovered VueJS through a personal project.
VueJS was presented to us as a library (and not a framework) dedicated to building HTML web interfaces.
It aims to be **simple** and efficient, ideal for quickly creating a web application.
Its main concepts are **Views** (it is not called Vue.js for nothing: "vue" is French for "view"), **Directives**, **Components** and **Binding**.
Much like the **Shadow DOM** of Web Components, Vue.js lets you scope the CSS style of components.
After this short introduction, on to the CodeLab.

## The Zenika Ecommerce application

During this CodeLab, you will develop a small e-commerce application dedicated to selling beer
(our speakers are not from Lille, in the beer-loving north of France, for nothing).
![Screenshot of the Zenika Ecommerce beer-selling application built with Vue.js](screenshot-zenika-ecommerce.png)

The page is split into 2 parts:

1. **a** top **menu** that gives access to the basket and shows some information about its contents,
1. **a list of beers** in stock that you can buy.

The HTML template and the static resources of this page are provided in the [step0 branch](https://github.com/Gillespie59/devoxx-vuejs/tree/step0).
The goal of the Lab is to make them dynamic by integrating them into Vue.js components.
The data (i.e. the beers) will first be hard-coded by hand in the JS, before being fetched from a Node.JS server through a REST API.

This Lab is developed in ECMAScript 6 (a.k.a. ECMAScript 2015). Using the shorthand syntax for method declarations is encouraged.

## Prerequisites

The **instructions** for the various exercises of the Lab are given in the [index.md](https://github.com/Gillespie59/devoxx-vuejs/blob/d3be134/docs/index.md) file.
Each exercise can be recognized by the pattern PW _`<Number>`_ (for Project Work?).

Before you start implementing an exercise, you should first refer to the theoretical part [**of the slides**](http://slides.com/emmanueldemey-1/deck-13).
Before going any further, you need the following prerequisites:

- A Git client
- Node.JS 7 or later
- Your favorite IDE
- The [Vue-devtools Chrome extension (optional)](https://github.com/vuejs/vue-devtools)

Installing the Vue CLI and bootstrapping the application will be part of exercise PW1.

## PW0 - Resources provided

This step boils down to cloning the repo [https://github.com/Gillespie59/devoxx-vuejs](https://github.com/Gillespie59/devoxx-vuejs)
and checking out the step0 branch.

Here are the files / directories you will be interested in:

- `docs/index.md`: instructions for completing the Lab
- `server/`: Express / Node.JS server used from exercise 5 onwards to expose the list of beers as a REST API.
  Note that the `server/beers.json` file will be used as early as step 2 to hard-code the array of beers to display as a JavaScript object.
- `static/`: static resources (CSS, fonts and images)
- `home.html`: static HTML template of the home page, used from step 2 onwards.
- `basket.html`: not used during the lab for lack of time, this template is a starting point for the page displaying the user's basket (PW7)

## PW1 - Blank Vue.JS application

Before creating your first application, you need a bit of theory to get familiar with the **main concepts of Vue.js**.
To do so, go through the following 5 slides:

- **Interpolation** [2-3](http://slides.com/emmanueldemey-1/deck-13#/2/3)
- **Bindings** [2-4](http://slides.com/emmanueldemey-1/deck-13#/2/4) and [2-5](http://slides.com/emmanueldemey-1/deck-13#/2/5)
- **Event Handlers** [2-6](http://slides.com/emmanueldemey-1/deck-13#/2/6) and [2-7](http://slides.com/emmanueldemey-1/deck-13#/2/7)

When designing the Vue.js binding, its creator chose not to use the **data- prefix** that W3C compliance would require.
Their point of view is that the code generated by Vue.js is itself W3C compliant.

To create a Vue.JS application, you can use the `vue-cli` command-line interface, much like ember-cli and angular-cli.
The `vue-cli` tool offers **different types of skeletons**: from the most basic one to the one based on webpack.
In the Lab, we will use the **webpack skeleton**.

At the end of PW1, the home page of the Vue.js template should open in your browser:
![Home page of the Vue.js webpack skeleton](screenshot-template-vue.png)

The **source code** of the application you are going to complete during the Lab is located in the `src/` directory.
The `main.js` file is the entry point of the application. It contains the declaration of the application's **root view**:

```js
new Vue({
   el: '#app',
   template: '<App/>',
   components: { App }
 })
```

The **Vue** object is the **main object** of the library. Its constructor takes as a parameter a JS object whose properties are standardized.
Here, our root view defines 3 of them:

- `el`: associates the view with a DOM element whose id is app
- `template`: the DOM element will be replaced by the HTML code of the template, here a custom tag `<App/>`
- `components`: Vue.js components needed to render the view. Here, the App component is referenced.
  It is the one in charge of interpreting the `<App/>` tag

In the `index.html` file, we find the `<div>` with the id "app", which will therefore be associated with the root view:

```xhtml
<body>
  <div id="app"></div>
</body>
```

This root view is particularly simple: it has neither data nor event handlers.

The source code of the App component is located in the `src/App.vue` file.
**The component approach of Vue.js is very strongly inspired by the Web Components standard**, of which Polymer is an implementation.
The purpose of a component is to **encapsulate code** (HTML + JS + CSS) so that it can be **reused**.
A component is associated with an HTML tag. Here, with the `<App/>` tag.
As you will have noticed, it is the name under which the component is registered (`components` property) that determines the name of the associated HTML tag.
A component can be declared programmatically with the `Vue.component()` method, or described in a dedicated file with the `.vue` extension.
The `App.vue` file is divided into 3 parts:

1. `<template>`: HTML code templated with the Mustache syntax.
1. `<script>`: JavaScript code of the component: name, data, behavior,
   callback methods called at the various stages of the component's lifecycle...
1. `<style>`: CSS style, either global or specific to the component. For a specific style, you have to add the `scoped` attribute.
   vue-loader then adds a unique attribute to the tags and CSS selectors of the component.

**Webpack loaders** are in charge of transforming the contents of the .vue files into JavaScript.
In the rest of the Lab, you will have to customize the `App.vue` file.

## PW2 - Make the page dynamic with a component

This exercise is without a doubt the hardest of the Lab. You will have to work with the main concepts of Vue.js for the first time:
components, binding and templating.
Before starting the exercise, please read the theoretical slides on components:

- **Global Components** [3-1](http://slides.com/emmanueldemey-1/deck-13#/3/1) to [3-6](http://slides.com/emmanueldemey-1/deck-13#/3/6)
- **Local component** [3-7](http://slides.com/emmanueldemey-1/deck-13#/3/7)
- **.vue files** [3-7](http://slides.com/emmanueldemey-1/deck-13#/3/7) and [3-8](http://slides.com/emmanueldemey-1/deck-13#/3/8)

The **communication mechanism between components** is similar to that of Angular 2: the parent component passes properties to its child components.
Children emit events to their parent.

**Solution**
Start by creating 2 files, Menu.vue and Beer.vue, in the components subdirectory.
The 2 components Beer and Menu are referenced in the root view App.vue:

```js
<script>
import Menu from './components/Menu'
import Beer from './components/Beer'

export default {
  name: 'app',
  components: {
    "v-menu": Menu,
    "v-beer": Beer
  },
```

Since the `<menu>` tag is already reserved by HTML 5, we prefix the tags with v-.
The HTML tag associated with the Menu component is thus `<v-menu>`.

The Menu component encapsulates the `<nav>` tag of the `home.html` file retrieved in PW0:

```xhtml
<template>
  <nav class="navbar navbar-inverse navbar-fixed-top" role="navigation">
    <div class="container">
      <div class="navbar-header">
        <a class="navbar-brand" href="/">Zenika Ecommerce</a>
      </div>
      <div class="navbar-collapse" id="bs-example-navbar-collapse-1">
        <ul class="nav navbar-nav">
          <li>
            <a href="#/basket.html">Go to your basket {{bieres.length}} items</a>
          </li>
        </ul>
      </div>
    </div>
  </nav>
</template>

<script>
export default {
  name: 'menu',
  props: ['bieres']
}
</script>

<style lang="css">
</style>
```

To dynamically display the number of beers added to the basket, we declare a `bieres` property ("beers" in French).
An array of beers can then be passed as an input parameter of the `<v-menu>` tag in the `App.vue` file:

```xhtml
<template>
  <div id="app">
    <v-menu :bieres="panier"></v-menu>
```

Here we use the shorthand syntax `:bieres`, equivalent to `v-bind:bieres`.
The _panier_ ("basket") passed as a parameter references the panier attribute of the App component's model (data attribute).
When the application starts, the customer's basket is empty:

```js
export default {
  name: 'app',
  ...
  data () {
   return {
     panier: []
     }
  }
}
```

The Beer component is responsible for displaying the details of a product/item (in our case a beer) and lets the user add it to their basket.
Its declaration is similar to that of the Menu component.
Its template is created from the "thumbnail" div taken from the `home.html` file.
The Beer component accepts the `item` property (which is none other than the beer to display).
An item has 5 properties: label, price, image, description and note (the rating).
These properties are displayed in the template with the `{{item.<property>}}` syntax

```xhtml
<template lang="html">
  <div class="thumbnail">
    <img :src="item.image" alt="">
    <div class="caption">
      <h4 class="pull-right">{{item.price}} €</h4>
      <h4><a href="#">{{item.label}}</a>
      </h4>
      <p>{{item.description}}</p>
    </div>
    <div class="ratings">
      <button @click="ajouter" type="button" class="pull-right btn btn-primary" aria-label="Add to basket">Add</button>
      <p>
        <span class="glyphicon glyphicon-star"></span>
        <span class="glyphicon glyphicon-star"></span>
        <span class="glyphicon glyphicon-star"></span>
        <span class="glyphicon glyphicon-star"></span>
        <span class="glyphicon glyphicon-star-empty"></span>
      </p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'produit',
  props: ['item'],
  methods: {
    ajouter () {
      this.$emit('ajout', this.item)
    }
  }
}
</script>

<style lang="css">
</style>
```

The `<img>` tag references the URL of the image representing the beer passed as item:

```xhtml
<img :src="item.image" alt="">
```

The HTML _src_ property is not used directly. Vue.JS forbids it.
The **:src syntax** makes it possible to set the HTML _src_ attribute only once the data is available.
The data may come from a REST API, and for a few ms or seconds it may be undefined. The same issue exists in Angular.

Besides dynamically displaying the properties of an item, the Beer component lets you add the beer to the basket.
When the user clicks the "Add" button, the component's `ajouter()` ("add") method is called:

```xhtml
<button @click="ajouter" type="button" >Add</button>
```

This uses a shorthand syntax for `v-on:click="ajouter"`.
The ajouter method emits an event to the parent component `App`:

```js
ajouter () {
  this.$emit('ajout', this.item)
}
```

`ajout` is the name of the event and `this.item` is the data associated with the event, here the beer to add to the basket.
In the parent component `App`, it is now possible to subscribe to the `ajout` event. We will come back to this.
Note that the `this` keyword refers to the Vue instance.

In the App component, the `<v-beer>` tag can now be used to display each of the beers.
To begin with, the array of beers is hard-coded as an array of JavaScript objects declared as the `produits` ("products") property of the `App` component:

```js
data () {
  return {
    panier: [],
    produits: [
      {
        'label': 'Queue de Charrue',
        'price': '3.70',
        'image': '/static/images/queuedecharrue.jpg',
        'description': 'Queue de Charrue is a family of beers brewed for the Vanuxeem brewery. The best known and most typical is the brown Queue de Charrue. Its name ...',
        'note': 4
      },
      ...
    ]
  }
```

The `produits` array is built by copying and pasting from the `beers.json` file.

In the template of the `App` component, since we have not yet learned how to iterate over an array, the `<v-beer>` tag is repeated 4 times:

```xhtml
<div class="col-sm-4 col-lg-4 col-md-4">
    <v-beer v-on:ajout="ajoutPanier" :item="produits[0]"></v-beer>
</div>
<div class="col-sm-4 col-lg-4 col-md-4">
    <v-beer v-on:ajout="ajoutPanier" :item="produits[1]"></v-beer>
</div>
…
```

Each beer is referenced by its index in the `produits` array. They are passed as parameters to the Beer component through the `item` property.

The `v-on` directive sets the `ajoutPanier` handler to listen for the _ajout_ event emitted by the Beer component.
Implementing the `ajoutPanier` method is straightforward:

```js
methods: {
 ajoutPanier: function (biere) {
   this.panier.push(biere)
 }
},
```

When a beer is added to the basket, the view's `panier` model is modified. On screen, the number of items in the basket is refreshed automatically.

Congratulations, you have just completed step PW2.

## PW3 - Using directives

Much simpler and shorter than the previous one, this 3rd exercise consists of using 3 directives offered by Vue.js.
Start by reading slides [4-1](http://slides.com/emmanueldemey-1/deck-13#/4/1) to [4-3](http://slides.com/emmanueldemey-1/deck-13#/4/3),
then follow the [instructions](https://github.com/Gillespie59/devoxx-vuejs/blob/d3be134/docs/index.md#pw3---les-directives).

**Solution**

The **v-for directive** lets you iterate over the list of beers in order to display as many Beer.vue components as there are elements in the array:

```xhtml
<div v-for="beer in produits" class="col-sm-4 col-lg-4 col-md-4">
  <v-beer v-on:ajout="ajoutPanier" :item="beer"></v-beer>
</div>
```

Like Angular 2, Vue.js lets you use directives directly on the `<v-beer>` tag (and not only on the enclosing `<div>`):

```xhtml
<v-beer v-for="beer in produits" v-on:ajout="ajoutPanier" :item="beer"></v-beer>
```

In the Beer array, adding a `stock` property initialized to 5 for all elements poses no difficulty:

```js
{
  'label': 'Queue de Charrue',
  'price': '3.70',
  'image': '/static/images/queuedecharrue.jpg',
  'description': '...',
  'note': 4,
  'stock': 5
},
```

When a beer is added to the basket, we decrement its stock:

```js
ajouter () {
  this.item.stock--;
  this.$emit('ajout', this.item)
}
```

Using the **v-if directive**, we can now show the user only the beers that are in stock:

```xhtml
<v-beer v-for="beer in produits" v-if="beer.stock > 0" v-on:ajout="ajoutPanier" v-bind:item="beer"></v-beer>
```

To change the background color of a product when its stock reaches 1, we start by declaring the `last` CSS class in the `<style>` section of `App.vue`:

```css
<style lang="css">
.last {
    background-color: rgba(255, 0, 0, 0.4)
}
</style>
```

On the div with the thumbnail class, using the `v-bind:class` directive, we can then add the _last_ class when the beer's stock is 1:

```xhtml
<div class="thumbnail" :class="{ last: item.stock == 1 }">
```

A second solution is to use **computed values**. A computed value is used like a property but defined like a method.
Its result is cached by Vue.js. We declare the computed value `thumbnailClass` in `Beer.vue`:

```js
export default {
  name: 'produit',
  props: ['item'],
  computed: {
    thumbnailClass() {
      return this.item.stock === 1 ? 'thumbnail last' : 'thumbnail';
    }
  },
...

```

It is used in the HTML template through binding:

```xhtml
<div :class="thumbnailClass">
```

Computed values can also be used to display the total cost of the basket in Menu.vue. The total is calculated from the price of each beer:

```js
<script>
export default {
  name: 'menu',
  props: ['bieres'],
  computed: {
    total: function () {
      let total = 0
      this.bieres.map((biere) => {
        total += parseFloat(biere.price)
      })
      return Math.round(total * 100) / 100
    }
  }
}
</script>
```

The computed value `total` is then used in the template as if it were a property:

```xhtml
<a href="#/basket.html">Go to your basket ({{bieres.length}} items - {{total}} €)</a>
```

To display a different label when the basket is empty, we use the **v-if** **directive** again:

```xhtml
<a v-if="bieres.length > 0" href="#/basket.html">Go to your basket ({{bieres.length}} items - {{total}} €)</a>
<a v-if="bieres.length === 0" href="#/basket.html">Go to your basket (empty)</a>
```

## PW4 - Filters

Slides [5-2](http://slides.com/emmanueldemey-1/deck-13#/5/2) and [5-3](http://slides.com/emmanueldemey-1/deck-13#/5/3)
explain how to create a filter that is global to the whole application and a filter that is local to the component.
During the Lab, we did not have time to code this exercise.
I will therefore only describe how to create and use the first filter requested, the **uppercase filter**.

Start by creating the src/filters/uppercase.js file:

```js
import Vue from 'vue'

Vue.filter('uppercase', function (value) {
  if (!value) return ''
  value = value.toString()
  return value.toUpperCase()
})
```

Import this file in `main.js`:

```js
import './filters/uppercase'
```

Then, with the same syntax as Angular, use the filter in `Beer.vue`:

```xhtml
<h4><a href="#">{{ item.label | uppercase }}</a>
```

## PW5 - Resources

[This exercise](https://github.com/Gillespie59/devoxx-vuejs/blob/d3be134/docs/index.md#pw5---les-ressources) asks you to **use a REST API**
to fetch the list of beers to display. The **vue-resource module** presented in slides [6-1](http://slides.com/emmanueldemey-1/deck-13#/6/1)
to [6-9](http://slides.com/emmanueldemey-1/deck-13#/6/9) will help you do so.
As you will see, the **$http** API is very similar to that of AngularJS. The get, head, delete and post methods return a promise.
They accept 2 callbacks: one for success and the other for errors.

Interceptors let you transform an http request, for example to add HTTP headers.

To solve this exercise, it will be useful to know that a component has a **lifecycle** and that you can plug code into each stage.
As its name suggests, the `created()` stage lets you run code that initializes the component's data.

**Solution**

Start by launching the REST server with Node.JS, then test its API from the browser.
Excerpt from the response observed for a GET on [http://localhost:1337/api/v1/beers](http://localhost:1337/api/v1/beers):

```js
[
  {
    "label": "Queue de Charrue",
    "description": "Queue de Charrue is a family of beers brewed for the Vanuxeem brewery. The best known and most typical is the brown Queue de Charrue. Its name ...",
    "image": "/static/images/queuedecharrue.jpg",
    "price": 3.7,
    "stock": 2
  },
…
```

Install the `vue-resource` module with the `npm` command:

```sh
npm install vue-resource --save
```

In the `main.js` file, import the `vue-resource` module:

```js
import VueResource from 'vue-resource';

Vue.use(VueResource);
```

In App.vue, implement the `getProduits()` method that calls the REST API.
This method is called during the component's lifecycle, once the component has been created:

```js
created() {
   this.getProduits();
},
methods: {
   getProduits() {
   this.$http.get('http://localhost:1337/api/v1/beers')
           .then(response => { this.produits = response.body; });
 },
```

The previously hard-coded array of beers is initialized as empty:

```js
produits: []
```

## Conclusion

The most motivated among you can carry on with exercises PW6, PW7 and PW8 of the Lab.
You will learn how to configure a **router**, **validate forms** and **manage the state of an application centrally**.
The various Git branches give you access to the solutions.

Vue.js aims to be simple. This Lab confirmed it. As it borrows many concepts from its peers, front-end developers will feel at home.
Vue.js also aims to be lightweight. That is true if you stick to its core.
However, as soon as you develop a web application of some size, you have to add third-party modules: vue-resource, vee-validate, vuex...
The advantage of Vue.js is that it is flexible and lets us choose these various building blocks. It is meant to be much less opinionated than Angular.

To finish, a big thank you to Aurélien and Emmanuel for this discovery. And see you next year for the new JS framework of the moment!!

Resources:

- [GitHub repository of the Hands-On Lab](https://github.com/Gillespie59/devoxx-vuejs/)
- [Slides accompanying the Hands-on Lab](http://slides.com/emmanueldemey-1/deck-13)
- [Official Vue.js website](https://vuejs.org/)
- [Very comprehensive Vue.js tutorial (in French)](http://laravel.sillo.org/vue-js/)
