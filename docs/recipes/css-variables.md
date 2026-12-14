# CSS Variables

## Check the element's CSS variable

<!-- fiddle Element's own CSS variable -->

```html
<div id="greeting" style="--greeting-color: red">Hello</div>
```

Let's confirm the value of the `--greeting-color` CSS variable.

```js
cy.get('#greeting')
  .should('have.prop', 'style') // yields the entire "style" object
  .invoke('getPropertyValue', '--greeting-color') // yields the CSS variable
  .should('equal', 'red') // checks the value
```

<!-- fiddle-end -->

## Ancestor's CSS variable

<!-- fiddle Ancestor's CSS variable -->

```html
<div style="--greeting-color: red">
  <div id="greeting" style="color: var(--greeting-color)">
    Hello
  </div>
</div>
```

Starting with the element, we need to find the ancestors that declares the `style` attribute `--greeting-color` and not simply uses it. Thus we will check the attribute "style" using the "--greeting-color:" string.

```js
cy.get('#greeting')
  .closest('[style*="--greeting-color:"]')
  .should('have.prop', 'style') // yields the entire "style" object
  .invoke('getPropertyValue', '--greeting-color') // yields the CSS variable
  .should('equal', 'red') // checks the value
```

<!-- fiddle-end -->
