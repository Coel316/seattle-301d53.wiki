Partials are useful when you want to reuse HTML across multiple pages and views.  When you use partials you can have the same header and footer information across multiple views / pages.  I think that's cool.  It's like declaring a function once and calling it multiple times.
_____________________________________________________________________________
To begin using EJS partials you need to make sure you have the proper modules installed by typing -->>> "npm install ejs" in the terminal.


_____________________________________________________________________________

Example below:

<head>
    <% include ../partials/head %>
</head>
<body class="container">

<header>
    <% include ../partials/header %>
</header>
_____________________________________________________________________________


