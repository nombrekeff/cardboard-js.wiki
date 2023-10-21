
### Examples

Check out the [`examples`](https://github.com/nombrekeff/cardboard-js/tree/main/examples) folder for a variety of examples on how to use Cardboard. 
But here are a couple of examples that highlight what Cardboard can do:

#### Clicker Example
<details>

<summary>Click for a breakdown of a simple Counter example</summary>

```ts
const Counter = () => {
  let counter = state({ count: 0 });

  return button()
    .text(`Clicked $count times`, counter)
    .addStyle('color', 'gray')
    .stylesIf(counter.count, { color: 'black' }) // If count > 0, it will make the color black
    .clicked((_) => counter.count++);
};

// Counter will be added to the body
tag('(body)').append(Counter());
```

1. We create a [Reusable Component](./Reusable-Component) `Counter`
2. The Counter first declares a counter [`state`](./State). 
3. We return a `button` [tag](./Tags) - this will create a button element in the page.
4. We set some initial styles by using [`.addStyle`](./Manipulating-Tags)
5. We conditionally set some styles by using [`.stylesIf`](./Manipulating-Tags#conditional-element-manipulation-methods) and passing in the count, and some styles.
  5.1. `stylesIf` can receive any [Consumable](./Consumable#Intersecting). When the consumable changes, the styles will update accordingly.
  5.2. If you want to do more concrete checks, like if the count is 2, take a look at how to [Intersect](./Consumable#Intersecting) consumers.
6. Listen to `click` event on the button by calling the [`.clicked`](./Event-Handling) function.
  6.1. When the button is clicked, increase the state count directly, like you do any variable.
7. Finally, we append a `Counter` instance to the **body** element.
  2.1 By padding in `(body)` we're saying that we want to select the tag from the page instead of creating one.

</details>

#### Todo Example
<details>

<summary>Click for a detailed explanation of a TODO app example</summary>

```ts
const todos = state([]);
const Todo = (value) => 
  li(value)
    .clicked(
      (self) => self.remove() && removeFromList(value, todos)
    ); 

const list = ul(
  p('There are no to-dos')
    .hideIf(todos.length),
).addAttrs({ id: 'list' });

const addItem = (input) => {
  const value = input.consumeValue;

  if (value) {
    list.append(Todo(value));
    todos.push(value);
  }
};

const itemInput = hinput({ 
  placeholder: 'Enter item content', 
  submit: (self) => addItem(self),
});

attached().append(
  itemInput, button('Add item').clicked(_ => addItem(itemInput)),
  list,
);
```

Let me explain:
```ts
const list = ul(
  p('There are no items')
    .hideIf(todos.length),
).addAttrs({ id: 'list' });
```
Creates a `ul` list, with an id of **"list"**. To that list a `p` tag is added as a child with the text _'There are no items'_. 
The `p` tag will be hidden if there are items in the todos [`state`](https://nombrekeff.github.io/cardboard-js/functions/state.state.html). 

[`hideIf`](https://nombrekeff.github.io/cardboard-js/classes/tag.CTag.html#hideIf) will listen to changes in `todos.length`.  
If there are items (_`length > 0`_), the tag `p` will be hidden, removed from the DOM basically.  
Whenever the length goes back to 0, it will be automatically added again to the DOM. It will even figure out exactly where to be added relative to its siblings and parent (i.e. _If a sibling before is also hidden, it will figure that out, and calculate its position based on that_). So you can show/hide without fear, and please let me know if you encounter any issues with this.

----

```ts
const addItem = (input: CTag) => {
  const value = input.consumeValue;

  if (value) {
    list.append(Todo(value));
    todos.push(value);
  }
};
```
The `addItem` function will add a new `Todo` with the value of the passed **input**, if the input has a value. It will also add the value to the state.

```ts
const itemInput = Input({ 
  placeholder: 'Enter item content', 
  submit: (self) => addItem(self),
});
```
`Input` is a custom component (code showed further down) that makes working with inputs easier. It internally generates an `input` element, configured with the options provided.
In this case, we set the **placeholder** and set the `submit` event, which will be triggered when the enter key is pressed.

----

```ts
attached().append(
  itemInput, button('Add item').clicked(_ => addItem(itemInput)),
  list,
);
```

`attached()` returns the currently attached element (body by default), read more about it i nthe [Attaching](#attaching) section below.
`.append()` adds items as children of the attached tag. You can append on any tag.
`button` creates a new button, which will add an item when it's clicked.

#### Component Example
You can also create reusable components very easily, as you've seen previoulsy with the `Todo` item, or the `Counter` in the [Getting Started](#getting-started) section.
But here is a more complex example, it's the component `Input` used in the todo example above.

```ts
export type Options = {
  value?: string;
  placeholder?: string;
  tooltip?: string;
  attach?: boolean;
  change?: EventCallback<'change'>;
  submit?: (tag: HoboTag, evt: Event) => void;
};

export function Input(options: Options = {}) {
  const inputTag = options.attach == true ? input.attach() : input();

  return inputTag.config({
    attr: { tooltip: options.tooltip, placeholder: options.placeholder },
    on: {
      change: options.change,
      submit: options.submit,
      keypress: (tag, evt) => {
        if (evt.key == 'Enter') {
          options.submit(tag, evt);
        }
      },
    },
    value: options.value ?? '',
  });
}
```
> It basically simplifies the creation of an input element and adds some logic. 
</details>
