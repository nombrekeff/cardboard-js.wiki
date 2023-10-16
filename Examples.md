
### Examples

Check out the [`examples`](https://github.com/nombrekeff/cardboard-js/tree/main/examples) folder for a variety of examples on how to use Cardboard. 
But here are a couple of examples that highlight what Cardboard can do:

#### Clicker Example

```ts
let counterState = state({ count: 0 });

button()
  .consume(counterState.count, (self, count) => self.text(`Clicked ${count} times`))
  .clicked((_) => counterState.count++);
```

Let me explain:

```ts
let counterState = state({ count: 0 });
```
Creates a [state](#state) that can be listened to, globally or per property: 
```ts 
counterState.changed((newState) => handleStateChange());
counterState.count.changed((newValue) => handleValueChange());
```  

They can also be used to make tags react to state changes, as is explained below, where I explain `consume`.

----

```ts
button()
```
Cardboard offers a list of `allTags`, which allows you to create [tags](#ctag-aka-tag) by calling the tagName as a function: i.e. `div()`, `p()`, `ul()`, etc...
In the above snippet, `button()`, or any other tag method for that matter, generates an HTMLElement. But it's **not added directly** to the DOM. 
You can manually add children `div().append(p())`, or if there's a tag attached, you can simply do: `p.attach()`. Check the [Attaching](#attaching) section for more information.

----

```ts
button()
  .consume(counterState.count, (self, count) => self.text(`Clicked ${count} times`))
```
the [`.consume`](https://nombrekeff.github.io/cardboard-js/classes/tag.CTag.html#consume) method, reacts to changes in the state, and triggers the **callback**.
For example in the snippet above, whenever `counterState.count` changes, we set the **text** to `"Clicked ${count} times"`.
The callback will automatically change the **innerContent** of the HTMLElement by using `.text()`.

This can also be done in a simpler way by using [`text()`](https://nombrekeff.github.io/cardboard-js/functions/text.text.html) as seen in the sneak peek.
Instead of using [`.consume`](https://nombrekeff.github.io/cardboard-js/classes/tag.CTag.html#consume), we can do it like this:

```ts
button(
  text(`Clicked $count times`, counterState)
);
```
> `text` will interpolate the variables (i.e. `$count`) in the string template, with the values in `counterState`. Whenever the property changes, it will update the text with the newly interpolated string. So, for better performance, if a property in the state is not referenced in the template and it changes, it will not update the template.
> Passing in a state is optional, you can also create text nodes for later modifying.

```ts
const tnode = text(`I will not react to anything!`);
div(tnode);
tnode.nodeValue = 'But I can be later changed';
```

Additionally, this can also be done by using the `.text` method of the tag:
```ts
button().text(`Clicked $count times`, counterState);
```
> It's up to you to decide when to use each option!

----

```ts
button()
  .clicked((_) => counterState.count++);
```
The [`.clicked`](https://nombrekeff.github.io/cardboard-js/classes/tag.CTag.html#clicked) method will be called whenever the element is clicked. Quite straightforward!
It's a shortcut for [`.on('click', callback)`](https://nombrekeff.github.io/cardboard-js/classes/tag.CTag.html#on), a couple of shorthands are provided. 
If the event you want to listen to does not have a shorthand, you can either, leave an issue for me to add it, send a PR or just use `.on(evtName, callback);`.

```ts
button('Not clicked')
  .on('click', (self, evt) => self.text('Clicked'));
```

#### Todo Example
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
