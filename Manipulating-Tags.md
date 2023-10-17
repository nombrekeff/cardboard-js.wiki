You can modify anything with cardboard, and if not, report it and I will try to add it. You can change anything from the text of an element, to if it's on the page or not. Most things that you can change by hand can be changed based on a [state](./State).

Here is a sample of what can be done, but check the [documentation page](https://nombrekeff.github.io/cardboard-js/) for more technical docs:

```ts
div()
  .text('I will improve the docs, I promise!')
  .setStyle({ color: 'red' })
  .addClass(['test'])
  .rmClass('test')
  .hide()
  .show()
  .disable()
  .enable()
  .disableIf(state)
  .addAttr();
```
