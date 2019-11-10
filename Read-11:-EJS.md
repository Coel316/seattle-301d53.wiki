EJS is used to make quick Node applications.  It can also be used to template the application.

Below is an example of using EJS:

<!-- views/pages/index.ejs -->

<!DOCTYPE html>
<html lang="en">
<head>
    <% include ../partials/head %>
</head>
<body class="container">

___________________________________________________________________________

To get started with EJS you need to:
(1)  Run ejs -->>> npm install ejs
(2)  Pass EJS a template string -->>> let ejs = require('ejs')

Another example is below:
<% if (user) { %>
  <h2><%= user.name %></h2>
<% } %>
___________________________________________________________________________

There are various options and tags that can be used with EJS.
Some tags are <%= OR <%- OR <%# OR <%%

EJS has fast execution and caching of templates.  EJS also has a very active development.