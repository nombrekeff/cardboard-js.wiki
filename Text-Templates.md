Interpolate state into strings:

```ts
const counter = state({ count: 0 });
div(text('Counter $counter', st));
div().text('Counter $counter', st);
```