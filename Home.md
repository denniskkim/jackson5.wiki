# Welcome to the jackson5 wiki!
### What is handlebars.js?
[handlebars.js](http://handlebarsjs.com/) is a templating engine based on the Mustache templating engine that adds [a number of features](https://github.com/wycats/handlebars.js#differences-between-handlebarsjs-and-mustache).
### How did your team use the tool?
Receptional uses handlebars.js to make dynamic pages for the frontend portions of the application to display information from the backend portions of the application.
### How did you set it up?
Download handlebars.js from [here](http://handlebarsjs.com/installation.html), then put it in the `node_modules` directory. In `app.js`, load handlebars.js with `var handlebars = require('express-handlebars');`, then set it as the view engine with `app.engine('handlebars', handlebars({defaultLayout: 'layout'}));`
`app.set('view engine', 'handlebars');`.

Then, duplicate all the `.html` views if any have been made already, and change the `.html` extensions to `.handlebars`, and link the views and controllers with routes in `app.js`.
### What advice or tips do you have for a future team to adopt?
Handlebars partials save a lot of code duplication, and Handlebars helpers include some very convenient features such as iteration with the `{{#each}} {{/each}}` block and conditionals with the `{{#if}} {{/if}}`, `{{#else if}}`, and `{{#else}}` blocks.