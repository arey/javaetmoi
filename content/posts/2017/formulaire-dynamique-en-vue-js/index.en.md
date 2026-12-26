---
author: Antoine Rey
categories:
  - experience-report
date: "2017-05-18T16:15:36+00:00"
toc: true
thumbnail: logo/logo_vuejs.svg
usePageBundles: true
summary: |-
  In this post, we are going to put into practice the introduction to Vue.js I attended last month.
  I suggest we **code a pseudo Google Form** with the help of [**Vue.js**](https://vuejs.org/), **Bootstrap**
  and the [**VeeValidate**](http://vee-validate.logaretm.com/) validation framework.
  The **HTML form** is generated automatically from a **JSON configuration** retrieved through a REST API. We will not cover the server side here.
  Users can save their form as a draft and finish filling it in later. The form to display may therefore be pre-filled.
  **Validation** is **dynamic**: it happens as the form is being filled in.
  Here is an example of a form:

  ![Dynamic form in Vue.js](/2017/05/formulaire-dynamique-en-vue-js/2017-05-Formulaire-dynamique-en-Vue.js.png)
tags:
  - javascript
  - vue.js
title: Dynamic form with Vue.js
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2017/05/dynamic-form-with-vue-js/

---

![Vue framework logo:right](logo_vuejs.png)
In this post, we are going to put into practice the introduction to Vue.js I attended last month.
I suggest we **code a pseudo Google Form** with the help of [**Vue.js**](https://vuejs.org/), **Bootstrap**
and the [**VeeValidate**](http://vee-validate.logaretm.com/) validation framework.
The **HTML form** is generated automatically from a **JSON configuration** retrieved through a REST API. We will not cover the server side here.
Users can save their form as a draft and finish filling it in later. The form to display may therefore be pre-filled.
**Validation** is **dynamic**: it happens as the form is being filled in.
Here is an example of a form:

[![Example of a dynamic form with validation in Vue.js](2017-05-Formulaire-dynamique-en-Vue.js.png)](2017-05-Formulaire-dynamique-en-Vue.js.png)

## Live demo

Before moving on to the explanations, let's see this form in action.
The HTML, the JavaScript code and the rendered result are available in [this JSFiddle snippet](https://jsfiddle.net/Elryk/dz3m4mpv/),
coded with Vue 2.2, VeeValidate 2.0 and Bootstrap 3.3.

## The form's object model

Since Vue.js is inspired by the **MVVM pattern**, let's look at the **object model** underlying our form:

- A **form** is made up of a **list of questions**.
- Each **question** has a **label** followed by an **input field**.
- The input field can vary depending on the question type: single-line input, radio button, drop-down list, multi-line text area...

The form configuration (and its current state) is described as an array of questions in JavaScript literal notation:

```js
var formParameters =
    [ { id: 1, label: 'First Name', type: 'input', answer: 'Antoine' },
      { id: 2, label: 'Last Name', type: 'input' },
      { id: 3, label: 'Email', type: 'input'},
      { id: 4, label: 'Job', type: 'select', options: ['...', 'Developer', 'Ops', 'Project Manager'], answer: 'Developer' },
      { id: 5, label: 'Gender', type: 'radio', options: ['Male', 'Female'], answer: 'Male'},
      { id: 6, label: 'Address', type: 'textarea', placeholder: 'Your zip code and city'}
    ];
```

In practice, the form configuration will be retrieved through a REST API when the page loads. To keep our example self-contained, it is hard-coded here.
Here is what the entry point of our Vue.js application looks like:

```js
var app = new Vue({
        el: '#dynform',
        data: {
            questions: []
        },
        created: function () {
            // Dynamic Form could be loaded from a REST API
            this.questions = formParameters;
        }
    });
```

The array of questions (our model) is stored in the data object of the Vue instance.

## Component tree

Being component-oriented, **Vue.js lets you structure the generation of the form with several components**.
The generic `<form-question>` component is responsible for displaying the question's label, then selecting the appropriate sub-component for the input area.
Example: a `<form-radio>` when the question is of type radio. It also handles the display of the `*` wildcard character when the question is mandatory.

## The HTML page

Most of the HTML code is located in the Vue.js templates of the sub-components.
The HTML code of the form page boils down to a simple `<form>` that generates as many `<form-question>` tags as there are questions
configured in the form model:

```xhtml
<form id="dynform" class="panel-body form-horizontal" v-on:submit.prevent="displayForm">
    <div class="row">
        <div class="col-md-12 ">
            <form-question v-for="question in questions" :question="question"
                           :key="question.id"></form-question>
        </div>
    </div>
    <button type="submit" class="btn btn-primary">Submit</button>
</form>
```

Submitting the form triggers the `displayForm` function, whose implementation we will see later.

## The `<form-question>` component

The **`<form-question>` component** accepts one of our form's questions as a parameter.
Being conditional, **its template is generated dynamically in JavaScript** by String concatenation.
Since it cannot use the `template` property, it is initialized in the **`created` function** through the **`this.$options.template`** property.

```js
Vue.component('form-question', {
    props: ['question'],
    created: function () {
        this.$options.template = '<div class="form-group"> ' +
            '<label :for="question.id" class="col-sm-3 col-lg-2 control-label">' +
            '{{question.label}}';
        if (this.question.required || ((this.question.validate !== undefined) && this.question.validate.match("required"))) {
            this.$options.template += '<em>*</em>'
        }
        this.$options.template += '</label>' +
            '<div class="col-sm-9 col-lg-10">';
        switch (this.question.type) {
            case 'input'  :
                this.$options.template += '<form-input :question="question"></form-input>';
                break;
            case 'select' :
                this.$options.template += '<form-select :question="question"></form-select>';
                break;
            ...
        }
        this.$options.template +=
            '</div>' +
            '</div>';
    }
});
```

The switch case selects the Vue sub-component to display: `<form-input>`, `<form-select>`, `<form-radio>` and `<form-textarea>`.
Each of them accepts a single parameter: the current question to display.

## Form Input

Using `<form-input>`, let's take a closer look at what a **sub-component** looks like. Here is a version stripped of validation:

```js
Vue.component('form-input', {
    props: ['question'],
    template: '<div class="form-group">' +
    '<input :name="question.label" :id="question.id" type="text" class="form-control"' +
    '       v-model="question.answer"  :placeholder="question.placeholder"/>' +
    '</div>'
});
```

The `id`, `name` and `placeholder` attributes are assigned through **binding**, using the shorthand syntax of `v-bind:name="question.label"`.
The value of the input field references the question.answer model.

The other sub-components are designed along the same lines.

## Form validation

Form validation is implemented with the [VeeValidate](http://vee-validate.logaretm.com/) library.
Each question in the model is given a **`validate` attribute** that specifies the **validation constraints** using the VeeValidate syntax.
Example with the last name, which is required, must contain only alphabetic characters and be at least 2 characters long:

```js
{id: 2, label: 'Last Name', type: 'input', validate: "required|alpha|min:2"}
```

The template of each sub-component is enhanced with a **_v-validate_ attribute** bound to the `validate` model.
When there is a validation error, the error message is displayed in a `<span>` and the Bootstrap `has-error` CSS class is added
to the enclosing `<div>` of type `form-group`.
Let's complete our `<form-input>` sub-component example accordingly:

```js
Vue.component('form-input', {
    props: ['question'],
    template: '<div class="form-group" :class="{\'input\': true, \'has-error\': errors.has(question.label) }">' +
    '<input type="text" v-validate="question.validate || \'\'" :id="question.id" :name="question.label"'+
    ' class="form-control" v-model="question.answer" :placeholder="question.placeholder"/>' +
    '    <span v-show="errors.has(question.label)" class="help-block">{{ errors.first(question.label) }}</span>' +
    '</div>'
});
```

## Factoring out the error handling template

The handling of **validation errors** is identical in every sub-component.
The `<div class="form-group">` is given the Bootstrap `has-error` CSS class when VeeValidate detects one or more errors.
The **`<span>`** displays the first **error message** detected.
Since both of them need to access the `errors` property local to the sub-component, these HTML tags cannot be moved up into the `<form-question>` component.
To avoid duplicating HTML code in the templates, it is nevertheless possible to factor the code out into a `questionTemplate` function:

```js
function questionTemplate(customField) {
    return '<div class="form-group" :class="{\'input\': true, \'has-error\': errors.has(question.label) }">' +
        customField +
        '<span v-show="errors.has(question.label)" class="help-block">{{ errors.first(question.label) }}</span>' +
        '</div>'
}

Vue.component('form-input', {
    props: ['question'],
    template: questionTemplate('<input v-validate="question.validate || \'\'" :name="question.label" :id="question.id" type="text" class="form-control" v-model="question.answer" :placeholder="question.placeholder"/>')
});
```

Note that this refactoring has not been applied in the JSFiddle snippet.

## Global validation

Before the form is submitted to the server, a global validation is performed on the client side.
On success, the snippet displays the data to send in JSON format. On error, it displays the number of errors,
and the error messages next to each invalid field.

Validating a form made up of several sub-components is not natively supported by VeeValidate, as shown by the issue
[Can't validate form with multiple child components](https://github.com/logaretm/vee-validate/issues/56).
Rather than going through a component acting as a message bus, I chose to use the [validation API](http://vee-validate.logaretm.com/api.html).
The `$validator` instance of the Vue application is reused. The validation constraints of each field are attached to it (`attach` method).
The _data_ object references the form data to validate. This object is passed to the `validateAll` validation method,
which returns a promise that 2 callback functions are attached to:

1. On success (`then` method), an array containing the data to submit to the server is built
   and then, for the purposes of the demo, simply displayed in a popup.
1. When one or more fields are invalid (`catch` method), a trick that consists of iterating over all the sub-components and triggering
   their individual validation makes it possible to display the local error message and enable the appropriate CSS style.
   The number of invalid fields is displayed in a popup.

```js
methods: {
    displayForm: function(event) {
        var $this = this;
        var $validator = this.$validator;
        var data = {};
        this.questions.forEach(function(question) {
            if (question.validate !== undefined) {
                $validator.attach(question.label, question.validate);
                data[question.label] = question.answer;
            }
        });
        var $questions = this.questions;
        $validator.validateAll(data).then(function() {
            var form = [];
            $questions.forEach(function(question) {
                form.push({
                    id: question.id,
                    label: question.label,
                    answer: question.answer
                });
            });
            alert("Valid form: "+JSON.stringify(form));
        }).catch(function(error) {
            $this.$children.forEach(function(child) {
                child.$children.forEach(function(child) {
                    child.$validator.validateAll().then(function() {}).catch(function() {});

                });
            });
            alert("Invalid form. Error count:  " + $validator.getErrors().count());
        })
    }
}
```

## Conclusion

In **about a hundred lines of JavaScript code**, we have a web application capable of displaying any **form described in JSON**.
Limited for now, the set of input fields is just waiting to be extended: multiple selection, date with a calendar, file upload...

For security and data integrity reasons, the **validation** performed on the client side must be duplicated on the **server side**.
