
Cardboard offers a set of methods for adding logic to your apps. Some logic is handled in the [tag](./Tags), and some logic is handled using the functions mentioned on this page, like `each`.

### Tag Logic
Tag logic allows you to do things such as hiding, disabling, adding classes, styles, etc... in a reactive way. 

```typescript
const myElement = tag('div');
const isActive = state(true);

myElement.classIf(isActive, ['active', 'highlighted']);
myElement.hideIf(isActive);
```
See [Manipulating Tags](./Manipulating-Tags) for a more detailed explanation.

### Each
> [Documentation](https://nombrekeff.github.io/cardboard-js/functions/each.each.html)

When building interfaces you will often need to work with lists of data. So instead of having to manually add each item, you can use the `each` function to do the job for you. 

`each` can work with a good old array, or with a [`Consumable<any[]>`](./Consumables). If you provide a `Consumable`, the list will update whenever the `Consumable` changes.

### Static list
Let's look at the very simplest example, a static list, that will not change:

```typescript
const colors = ['red', 'orange', 'yellow', 'green', 'blue', 'indigo', 'violet'];

div(
    each(colors, (color) => 
        button(color).addStyle('color', color)
    )
);
```
This code will add a **button** for each color to the `div`. **Note** that if you change the **colors** array, the rendered content will stay the same. To update the content, you can by creating a [dynamic list](#dinamic-list).

### Dynamic list
If you want the content to update when the content changes, you must provide an array [Consumable](./Consumables) (_created with `state` in the example below_). By doing this, whenever the colors state changes, the content will be updated accordingly.

> You can also use [listState](./State#liststate) for better ergonomics.

Take a look at this example:

```typescript
const colors = state(['red', 'orange', 'yellow', 'green', 'blue', 'indigo', 'violet']);
const selectedColor = state('red');

div(
    each(colors, (color) => 
        button(color)
          .addStyle('color', color)
          .stylesIf(equalTo(selectedColor, color), { fontWeight: 'bold' });
    )
);
```

There are a couple of differences with the static example:
* On one hand we create a `state` (aka [Consumable](./Consumables)) instead of a regular array. 
* We create another `state` for the selected color.
* This allows us to use [`logic`](./Logic) like [`stylesIf`](./Manipulating-Tags#stylesif) in this case. We specify that, when the **color** is equal to the **selectedColor**, the text must be bold. This will happen each time the selected color is changed.

This is quite handy, we can then modify the **colors**, set the **selectedColor**, remove colors, etc...

You can add items to `colors.value` yourself, but note that using `push` and other methods will not work, you must assign a new value. Gladly Cardboard offers a few methods to handle this a bit better. So instead of having to do this:

```ts
colors.value = [...colors.value, newColor];
```

We can do this:

```ts
stateAdd(colors, 'black');
```

Take a look at the [State Utilities](./State#utilities) page for more information.