Handlebars is a powerful template engine.  Using handlebars you can write cleaner code, code that looks good.  Handlebars can help you to separate the generation of HTML from JavaScript code.

With template there's templates, expression, context, helpers and block helpers.

An example of a helper function is below:
<script id="built-in-helpers-template" type="text/x-handlebars-template">
  {{#each animals}}
    <p>
      The {{capitalize this.name}} says
      {{#if this.noise}}  "{{this.noise}}".
      {{else}}  nothing since its a {{this.name}}.
      {{/if}}
    </p>  {{/each}}  </script>
<div class="content-placeholder"></div>
__________________________________________

Flexbox is an efficient way to layout and distribute space among items in a container.  Flex allows a container to alter its height or width in order to fill available space.

Example: 
.child {
  display: flex;
  height: 300px;
}

So many things you can do with Flexbox - like flex-direction, flex-wrap, flex-grow, flex-basis, flex-start, and many more.