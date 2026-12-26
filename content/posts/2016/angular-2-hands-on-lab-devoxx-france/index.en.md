---
author: Antoine Rey
categories:
  - conference
date: "2016-04-30T15:04:09+00:00"
toc: true
thumbnail: logo/logo-devoxx-france.png
featureImage: 2016-04-20_Hands-on-lab-Angular2_Devoxx_France_2016.jpg
featureImageAlt: "The three speakers of the Angular 2 Hands-on Lab at Devoxx France 2016"
usePageBundles: true
summary: |-
  At the 2013 edition of Devoxx France,
  [I discovered how simple it was to code a full JavaScript application with AngularJS](http://javaetmoi.com/en/2013/04/angularjs-at-devoxx-france-2013/).
  At the 2014 edition,
  [I recoded its flagship two-way binding feature from scratch](http://javaetmoi.com/en/2014/04/understanding-angularjs-by-recoding-it-at-devoxx-france-2014/).
  Two years have gone by. Ever since it was announced, version 2 of Angular has been stirring up passions in the front-end community.
  Run by Wassim Chegham, Emmanuel Demey and Cyril Balit, the [**Hands-on Lab on Angular 2**](http://cfp.devoxx.fr/2016/talk/ROC-7855/Angular_2_hands_on)
  was an opportunity for me to discover what's new and, above all, to find out whether this new vintage is as appealing as the first.

  This post is for those of you who could not attend this Lab and who **want to discover** [**Angular 2**](https://angular.io/).
  It relies on the resources made available by the speakers.
  In 7 steps, you will develop a Quiz application with beta 11 of Angular 2.

  ![The three speakers of the Angular 2 Hands-on Lab at Devoxx France 2016](/2016/04/angular-2-hands-on-lab-devoxx-france/2016-04-20_Hands-on-lab-Angular2_Devoxx_France_2016.jpg)
tags:
  - angular2
  - devoxx
  - typescript
title: Angular 2 lab at Devoxx France 2016
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2016/04/angular-2-lab-at-devoxx-france-2016/

---
At the 2013 edition of Devoxx France,
[I discovered how simple it was to code a full JavaScript application with AngularJS](/en/2013/04/angularjs-at-devoxx-france-2013/).
At the 2014 edition, [I recoded its flagship two-way binding feature from scratch](/en/2014/04/understanding-angularjs-by-recoding-it-at-devoxx-france-2014/).
Two years have gone by. Ever since it was announced, version 2 of Angular has been stirring up passions in the front-end community.
Run by Wassim Chegham, Emmanuel Demey and Cyril Balit, the [**Hands-on Lab on Angular 2**](http://cfp.devoxx.fr/2016/talk/ROC-7855/Angular_2_hands_on)
was an opportunity for me to discover what's new and, above all, to find out whether this new vintage is as appealing as the first.

This post is for those of you who could not attend this Lab and who **want to discover** [**Angular 2**](https://angular.dev/).
It relies on the resources made available by the speakers.
In 7 steps, you will develop a Quiz application with beta 11 of Angular 2.

### Setting up the dev machine

The [**angular2-codelab**](https://github.com/manekinekko/angular-codelab) GitHub repository provides the final application on master,
as well as 2 branches per step:

1. A starting branch (e.g. step-1)
1. A branch providing the solution to the step (e.g. step-1-solution)

Watch out: the content of the step-2 branch does not match that of the step-1-solution branch.
When moving on to the next step, you will therefore need to check out the corresponding branch.

The [README.md](https://github.com/manekinekko/angular-codelab/blob/master/README.md) file gives the instructions to:

1. Fork and then fetch the repo
1. Build the application (JavaScript modules downloaded via npm)
1. Start the application with the `ng serve` command

The `ng` command calls the command-line client provided by Angular 2. It replaces build tools such as gulp and can also generate components.
Eventually, it is meant to be able to package the application and deploy it to the server.

As for the IDE, a simple text editor may be enough. However, Visual Studio, Atom or IntelliJ IDEA are preferable, as they offer completion and compilation.
The web server started by `ng` supports live reload: every time the code changes, the page is refreshed.

Although [the slides](http://slides.com/wassimchegham/getting-started-with-angular-2#/) show what the final application looks like,
I recommend checking out master and browsing to [http://localhost:4200/](http://localhost:4200/).
This will give you a more precise idea of the goal to reach during the hands-on part.

### A word about TypeScript

Before starting to play with Angular 2, we need to pause on an important detail.
Although Angular 2 is a front-end framework, its primary language is not JavaScript/ECMAScript but [**TypeScript**](https://www.typescriptlang.org/).
Invented by Microsoft, TypeScript is a superset of ES5, ES2015 (ES6), ES2016 (ES7) and those to come.
In the browser or via a build tool, TypeScript is transpiled to JavaScript.
Angular 2 does not force you to use TypeScript. You can use ES5, ES6 and even Dart. But using TypeScript makes Angular 2 simpler to use.
At the very least, Wassim advises using ES6. To run ES6 on browsers that do not support it, you need to go through a transpiler such as **Babel**.
Using TypeScript for your Angular 2 development does not force you to stick with it. Going back to full JavaScript will remain possible.

This lab is coded in TypeScript. A minimal knowledge of it or, failing that, of ES6 is recommended.
I did manage without it, though: take a stroll through the step1 source code to learn the import syntax, how to define a class, how annotations are used...

In case you are wondering, the files with the `.d.ts` suffix found in the Lab's workspace make it possible to use third-party JavaScript libraries
from TypeScript (e.g. Jasmine and Selenium).

### What Angular 2 brings

Angular 2 is [presented as a development platform](http://slides.com/wassimchegham/getting-started-with-angular-2#/7/4) (and not a framework).
It covers far more [features](http://slides.com/wassimchegham/getting-started-with-angular-2#/8/5) than Angular 1 (NG1).

Interestingly, you can run an Angular 2 application on the server side with Node.
Like React, Angular 2 can work without a DOM (thanks to the `Renderer` abstraction), which opens it up to native applications.

### Step 1 - Components

This first step will have you create **your first component** and bootstrap the web application.

An Angular 2 application is a [tree of components](http://slides.com/wassimchegham/getting-started-with-angular-2#/9/11) (in the Web Components sense),
whereas Angular 1 checked for changes in a loop until it reached a stable state (dirty checking).
This is the main concept of Angular 2. An Angular 2 component combines the directive, controller and scope of Angular 1.

The Quiz application is made up of the following 7 components:

1. **![Structure of the angular2-codelab project with its 7 Angular 2 components in the IDE](lab-docker1.png)Ng2CodelabApp**:
   an Angular 2 application is itself a component. It is the parent component of all the other components.
1. **Toolbar**: navigation bar located at the top of the screen
1. **Home**: home page displaying a list of themes (TypeScript, ECMAScript 6, Angular 2 and React).
   The details of each theme are handled by the ThemeCard component.
1. **ThemeCard**: displays the theme's name, an image and its description, and offers a button to start the associated quiz.
1. **Technology**: page displaying a question (QuestionCard component) and letting you navigate to the previous / next questions.
1. **QuestionCard**: displays the question and receives the user's answers
1. **Summary**: page listing the results of a quiz's questions

Apart from `Ng2CodelabApp` (`src/app/ng2-codelab.ts` file), these components are all located in the `src/app/components` directory of your project.
Each component has its own directory.
Technically, a component is a JavaScript class decorated with the `@Component` annotation and explicitly exported (ES6 **export** keyword).

A component can have a **view**. It is declared as the `template` or `templateUrl` property of @Component.
The `templateUrl` attribute references an external HTML template (as in Angular 1) and `template` lets you use TS backquotes to declare an inline template.

Through the `selector` property of `@Component`, a component can also be associated with an HTML tag, and even more broadly with a **CSS 3 selector**.

To start an Angular 2 application, you have to call the `bootstrap` function, passing it the class of the parent component, in this case `Ng2CodelabApp`.

The information above should help you **implement step-1** by following the instructions given in the
[STEPS.md](https://github.com/manekinekko/angular-codelab/blob/master/STEPS.md) file. Over to you.
Before starting step-2, here are a few explanations about the solution.

In the `ng2-codelab.ts` file, the declaration of the `selector`: `'app'` lets Angular 2 recognize the `<app>` tag that you added to the
[index.html](https://github.com/manekinekko/angular-codelab/blob/master/src/index.html) file:

```xhtml
<app>
  <div class="mdl-grid">
    <div class="mdl-cell mdl-cell--12-col">
      <div class="mdl-spinner mdl-js-spinner is-active"></div>
    </div>
  </div>
</app>
```

Still in `index.html`, we tell Angular 2 which JS file to use to bootstrap the application through the call to `System.import("app.js")`.
The app.js file is the transpiled version of app.ts.

```js
<script>
System.config({
  packages: {
    app: {
      format: 'register',
      defaultExtension: 'js'
    }
  }
});

System.import('app.js').then(null, console.error.bind(console));
</script>
```

In Angular 2 jargon, the `Ng2CodelabApp` component created in this step is called a **"dumb" component**.

Finally, in [`app.ts`](https://github.com/manekinekko/angular-codelab/blob/step-1-solution/src/app.ts),
the `Ng2CodelabApp` class exported earlier is imported:
`import { Ng2CodelabApp } from './app/ng2-codelab';`

At the end of this step, the home page only displays a simple spinner.
![Green loading spinner displayed on the home page at the end of step 1](lab2-angular2-devoxxfr2016.png)

### Step 2 - Templates and life cycle

In step 1, the HTML files we handled contained no Angular-specific syntax.
Step 2 aims to use some of the syntactic notations specific to Angular 2, which are presented to you in
[the Template Syntax slide](http://slides.com/wassimchegham/getting-started-with-angular-2#/8/16) and which are briefly explained here.
Angular 2 shorthand syntax:

- Double curly braces **{{**: display a property of the component (same syntax as Angular 1)
- Square brackets **\[\]**: **one-way binding** of a DOM property (e.g. classList), a property of a class, a CSS class, a CSS style, a DOM attribute
- Parentheses **()**: binding to a browser event (e.g. _(click)_) or a custom event, and even to future HTML events
  (in Angular 1 the list of events was hard-coded)
- Square brackets + parentheses **\[()\]**: two-way binding. Unlike in Angular 1, two-way binding is no longer the norm in Angular 2.
- Asterisk **\***: directives that modify the DOM.

At first glance, this new syntax can be confusing. The speakers make no secret of it. But they assured us that, with practice, it improves readability.

**Components have a life cycle**. Angular 2 lets developers hook into it with callback functions:
_[ngOnInit, ngDoCheck, ngOnChanges...](http://slides.com/wassimchegham/getting-started-with-angular-2#/8/18)_
These functions are to be declared in the components. Angular 2 will call them at the appropriate time. Details of 3 of the 8 available functions:

- `ngOnInit`: called only once, after the first `ngOnChanges`, when the input properties of the component are initialized
- `ngOnChanges(records)`: listens for state changes made by a parent component
- `ngAfterViewInit`: called when the view has been loaded

**Each component manages its own state**. This is one of the reasons why Angular 2 performs better than its predecessor.

In practice, the **Parent** passes information to its **Child** (`@Input` property). It is the Child that updates its state.
The Child can communicate with its Parent via event binding (`@Output` property).
[The State Management slide](http://slides.com/wassimchegham/getting-started-with-angular-2#/8/21) illustrates this behavior.
There are similarities with the [Flux architecture](https://facebook.github.io/react/blog/2014/05/06/flux.html).

In the [example slide](http://slides.com/wassimchegham/getting-started-with-angular-2#/8/22),
the `ThemeCard` component implements the `AfterViewInit` interface.
Although optional, using this TypeScript interface lets the IDE warn developers if they forget to implement the `ngAfterViewInit()` function.

The following naming convention must be followed for two-way data binding:

```js
@Input() <propertyName>
@Output() <propertyName>Change
```

The theory part ends here. In practice, step 2 asks you to create the new **ThemeCard** component and then use it in the Home component.
As input, ThemeCard will accept a parameter of type `ITechnology`.
The ThemeCard template will display the `title`, the `description` and the `logo` of this technology.
The Home component will be responsible for loading the list of technologies to display.
It will rely on the `TechnologiesStore` provided to you. The notions of module and dependency injection will be covered later on.
For now, just add the `themeCards` property and the following constructor to the Home class:

```js
private themeCards: any[];

constructor(technologiesStore: TechnologiesStore){
    technologiesStore.fetch().then((themes) => this.themeCards = themes);
}
```

Note: to use the `TechnologiesStore`, you have to declare it in `providers` in the `@Component` annotation.
Armed with this information,
**you can start [step 2](https://github.com/manekinekko/angular-codelab/blob/master/STEPS.md#step-2-home-and-theme-card-components)**.
Before moving on to step 3, let's pause for a moment on the solution.

The Home template is interesting:

```xhtml
<theme-card
    *ngFor="#card of themeCards"
    [theme]="card"
    class="mdl-cell mdl-cell--6-col"
></theme-card>
```

It loops over the `themeCards` collection loaded by the constructor of the Home component.
The `#card` hash syntax lets you declare a local template variable that references the current item of the collection.

As for the `theme-card.html` template, it references the component's properties:

```xhtml
<h2 class="mdl-card__title-text">{{ theme.title }}</h2>
…
<img [src]="theme.logo" alt="" width="200" height="200">
<p>{{ theme.description }}</p>
```

### Step 3 - Routing

The goal of this step is to get you up and running with the **angular2/router** component.
Although it is a module external to Angular 2, it is the official module for managing **navigation**.
What is important to understand is that **every component can be routable**. In Angular 2, **routes go between components and not between views**.
Although there are application-wide rules, each component manages its own routing rules.

The [Component Router slide](http://slides.com/wassimchegham/getting-started-with-angular-2#/8/25)
illustrates how routes are configured and used in an inline template.
Used in the template, the `[routerLink]` attribute creates a hyperlink to another component.
The `<router-outlet>` element is the equivalent of Angular 1's `ng-view`.
The `@RouteConfig` annotation is used to declare the routes.
The ellipsis syntax in the path (e.g. '/details/ **...'**) lets you delegate routing to another component.
In a component's constructor, you can retrieve the URL parameter via the `RouteParams` class.

The [Bootstrapping the Router slide](http://slides.com/wassimchegham/getting-started-with-angular-2#/8/26)
illustrates the initialization of the router, which takes place in the main file (app.ts).
3 components need to be imported:

1. `ROUTER_PROVIDERS`: gives access to the router's services
1. `PathLocationStrategy` or `HashLocationStrategy`: navigation type, by hash or URL
1. `LocationStrategy`: specifies the navigation strategy to use in the application

According to the speakers, the ambition of this router module is to reach the same level as [UI Router](https://github.com/angular-ui/ui-router)
with nested routes (abstract routes). It can in fact already be [used in Angular 1](https://docs.angularjs.org/guide/component-router).
The goal of [**step3**](https://github.com/manekinekko/angular-codelab/blob/master/STEPS.md#step-3-setting-up-the-router-and-question-component)
is to create the QuestionCard component and then set up navigation between Home, ThemeCard and QuestionCard. Over to you.

In the solution, 2 routes are declared in the parent component `Ng2CodelabApp`:

1. a main route `/` handled by the `Home` component and configured to be the default route,
1. and a `/question` route handled by the `QuestionCard` component.

```js
@Component({
  selector: 'app',
  templateUrl: 'app/ng2codelab.html',
  directives : [Home, ROUTER_DIRECTIVES]
})
@RouteConfig([
    {
      path: '/',
      component: Home,
      name: 'Home',
      useAsDefault: true
  },
 {
  path: '/question',
    component: QuestionCard,
    name: 'QuestionCard'
 }
])
export class Ng2CodelabApp {
```

In the `theme-card.html` template, the `[routerLink]` directive generates the `/question` hyperlink.

```xhtml
<a [routerLink]="[ '/QuestionCard' ]" class="mdl-button mdl-button--colored mdl-js-button mdl-js-ripple-effect">
  Start test
</a>
```

Clicking the link triggers routing to the QuestionCard component. In the DOM, the `<home>` tag is replaced with `<question-card>`.

### Step 4 - Providers

Glimpsed in step 2 when we used the `TechnologiesStore`, the **provider** is the central theme of this 4th step.
A provider is in charge of making a JavaScript class available to a component.
Typically, a component will need a service that interacts with the backend to fetch / update data.
They are wired together through **dependency injection** (IoC). As a reminder, Angular 1 was the first front-end framework to use IoC.
Its implementation was rather rudimentary. Angular 2 improves on this first attempt by giving developers more control.
For example, a child component can redefine its parent's providers.

Angular 2 offers 2 types of providers:

1. [**Local**](http://slides.com/wassimchegham/getting-started-with-angular-2#/8/29): lets you use a provider in a component.
   In ES6, you need to use the `@Inject` annotation
1. [**Global**](http://slides.com/wassimchegham/getting-started-with-angular-2#/8/30): injection at the root of the application.
   Warning: as in Angular 1, every provider is a singleton.

The `provide()` function from angular-core is used to configure providers.
[The Providers Configuration slide](http://slides.com/wassimchegham/getting-started-with-angular-2#/8/32) shows 3 different syntaxes.

[**step-4**](https://github.com/manekinekko/angular-codelab/blob/master/STEPS.md#step-4-technology-component)
consists of displaying the questions of a technology, keeping track of the user's choices and navigating between the questions.
To help you, the `QuestionsStore` service is provided:

```js
@Injectable()
export class QuestionsStore {

 private questions: IQuestion[];

 constructor(questions: IQuestion[] = QUESTIONS){
  this.questions = questions.map( (question: IQuestion) => new Question(question));
 }…
}
```

This service is injected into the `Technology` component, which is also provided to you.

Once step-4 is complete, the QuestionCard component is relatively concise:

```js
@Component({
  selector: 'question-card',
  encapsulation: ViewEncapsulation.None,
  templateUrl: './app/components/question-card/question-card.html',
  directives: [ROUTER_DIRECTIVES]
})
export class QuestionCard implements AfterViewInit {

 @Input() question: IQuestion;
 @Output() checked: EventEmitter<IChoice>;

 constructor() {
  this.checked = new EventEmitter();
 }

 onCheckedChange($event, choice: IChoice) {
  this.checked.emit(choice);
 }

 ngAfterViewInit() {
  console.log(this.question);
 }
}
```

The question to display is passed to it as an `@Input` parameter.
And every time the user selects / deselects an answer, the `checked` event is sent to the parent component, namely `Technology`.
The template of the latter binds the event to the toggle function:

```js
template: `
  <question-card (checked)="toggle($event)" [question]="currentQuestion" class="mdl-cell mdl-cell--4-col" ></question-card>
  …
`,
…
private toggle(choice: IChoice) {
  this.questions[this.currentQuestionId].toggle(choice);
}
```

### Step 5 - Smart components

No "Break time" slide precedes step 5. It requires no new concepts.
However, you are going to implement another type of component: the `Summary` **"smart" component**.
Smart components do not just exchange data with their parent component, they also read / write data through services.
In this step, you will access the `QuestionsStore` service from the `Summary` component.
The `QuestionsStore` will be made available by a `Provider` of type `Factory`.

Your turn to implement [**step-5**](https://github.com/manekinekko/angular-codelab/blob/master/STEPS.md#step-5-summary-component).

The solution presents no particular difficulty. The `QuestionsStore` is injected through the constructor.
And the questions are fetched asynchronously via a promise.

```js
@Component({
 providers: [
  new Provider(QuestionsStore, {
   useFactory: () => new QuestionsStore(SessionStore.read())
  })
 ],
 selector: 'summary',
 template: `
  <div>
   <div class="mdl-cell mdl-cell--9-col-desktop mdl-cell--6-col-tablet mdl-cell--4-col-phone">
    <div class="mdl-card__supporting-text">
     <h4>Your score is {{ score }}/{{ total }}</h4>
    </div>
   </div>
  </div>
  <question-card [question]="question" *ngFor="#question of questions"></question-card>
 `,
 directives: [QuestionCard],
 encapsulation: ViewEncapsulation.None
})
export class Summary implements OnInit{

private questions: IQuestion[];
private score: number;
private total: number;
private questionsStore: IQuestionsStore;

constructor(questionsStore: QuestionsStore) {
 this.questionsStore = questionsStore;
 this.questionsStore
  .fetch()
  .then( (questions) => this.questions = questions );
}
…
}

```

### Step 6 - Pipes

Angular 1 filters have been renamed **pipes**. The concept and the syntax remain unchanged. The way they work is inspired by Linux pipes.
They are used in templates to transform or format a piece of data. A pipe can accept parameters.
Angular 2 comes with a number of [built-in pipes](http://slides.com/wassimchegham/getting-started-with-angular-2#/8/37): `DatePipe`, `UpperCasePipe`...
Step 6 consists of creating your own Pipe.
The [Custom Pipes](http://slides.com/wassimchegham/getting-started-with-angular-2#/8/36) slide shows how to use the `@Pipe` annotation to declare a Pipe.
Use this example as a basis for implementing
[**step-6**](https://github.com/manekinekko/angular-codelab/blob/master/STEPS.md#step-6-add-a-pipe).

As you can see, the implementation of **MarkPipe** is concise:

```js
import { Pipe } from 'angular2/core';
import { IChoice } from '../../services/question-store/question-store';

@Pipe({
 name: 'mark'
})
export class  MarkPipe {
 transform(choice: IChoice) {
  return choice.isCorrect() ? '✔' : '✘';
 }
}
```

Here is how this pipe is used in the template of the QuestionCard component:

```xhtml
<span *ngIf="preview" class="answer" >{{ choice | mark }}</span>
```

### Step 7 - Directives

This last step of the Lab shows you how to create your own **Directive**.
The concept of a directive has not changed since Angular 1: a directive lets you attach behaviors to custom DOM elements.
An example will speak for itself: [MyHighlightDirective](http://slides.com/wassimchegham/getting-started-with-angular-2#/8/41).
Using the `Renderer` interface instead of accessing the DOM directly makes the application portable (e.g. server-side rendering).

I will let you implement [**step-7**](https://github.com/manekinekko/angular-codelab/blob/master/STEPS.md#step-7-add-a-directive).
And here is an excerpt from the solution:

```js
import { Directive, ElementRef, Renderer, Input, AfterViewInit } from 'angular2/core';

@Directive({
  selector: '[status]'
})
export class StatusDirective implements AfterViewInit {

  @Input('status') status: boolean;

  constructor(
    private el: ElementRef,
    private renderer: Renderer
  ) {}

  ngAfterViewInit() {
    let color = this.status ? 'green' : 'red';
    this.renderer.setElementStyle(this.el.nativeElement, 'color', color);
  }
}
```

## Conclusion

This Lab will have let you build a quiz application step by step while discovering the flagship features of Angular 2.

Personally, I found this Lab quite advanced. To get unstuck, you often end up looking at the solution.
And the number of lines of code to produce for each step is fairly substantial. Knowing neither TypeScript nor ES6 was an additional difficulty.
Getting to grips with Angular 2 took me a much bigger investment than Angular 1 did.
The component-based approach does not come naturally when you are used to thinking in terms of pages.
In my view, you need to master this framework well before you can use it effectively.

It remains to be seen whether Angular 2 will manage to establish itself against lighter frameworks such as ReactJS.
At Devoxx France, I heard through the grapevine that Google Evangelists considered it already dead...
Is this just trolling? Only time will tell!
