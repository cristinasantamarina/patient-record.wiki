Meteor parses all of the HTML files in your app folder and identifies three top-level tags: /<head>, /<body>, and /<template>.

Head and body work like in any other browser application.
Everything inside /<template> tags is compiled by Meteor and can be used across the HTML with {{> templateName}} or in the JS code with Template.templateName

Meteor code is compiled using the [Spacebars compiler](https://github.com/meteor/meteor/blob/devel/packages/spacebars/README.md).
Double curly braces such as {{#each}} and {{#if}} are used when adding logic and data to views.

To pass data into templates from the JavaScript code we need to define helpers.

In this application the helper patient is used on Template.body to return an array. 

Inside the body tag of the HTML, we use {{#each patients}} to iterate over the array and insert a patient template for each value. Inside the #each block, we can display the text property of each array item using {{text}}