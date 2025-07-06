### The best way to learn is by example. <!-- omit in toc -->

This guide shows practical examples and explanations for the basics of Cardboard, a minimal JavaScript UI library for building web apps without HTML or JSX.

- [Cardboard Basics](#cardboard-basics)
    - [0. Initializing Cardboard](#0-initializing-cardboard)
    - [1. Creating a tag](#1-creating-a-tag)
    - [2. Adding text to a tag](#2-adding-text-to-a-tag)
    - [3. Creating nested elements](#3-creating-nested-elements)
    - [4. Setting attributes](#4-setting-attributes)
    - [5. Adding and removing classes](#5-adding-and-removing-classes)
    - [6. Setting styles](#6-setting-styles)
    - [7. Adding event listeners](#7-adding-event-listeners)
- [Advanced Cardboard](#advanced-cardboard)
    - [1. Using state for reactivity](#1-using-state-for-reactivity)
    - [2. Dynamic lists with state and each](#2-dynamic-lists-with-state-and-each)
    - [3. Conditional rendering (show/hide elements)](#3-conditional-rendering-showhide-elements)
    - [4. Two-way binding with input](#4-two-way-binding-with-input)
    - [5. Styling with classes and dynamic styles](#5-styling-with-classes-and-dynamic-styles)
    - [6. Composing reusable components](#6-composing-reusable-components)
- [More on Styling](#more-on-styling)
    - [7. Using `.styled()` for reusable component styles](#7-using-styled-for-reusable-component-styles)
    - [8. Adding global styles with the `style` tag](#8-adding-global-styles-with-the-style-tag)
    - [9. Avoiding inline styles for performance](#9-avoiding-inline-styles-for-performance)
  - [More examples](#more-examples)

---

## Cardboard Basics

---

#### 0. Initializing Cardboard

Every Cardboard app starts by calling `init()`. This sets up the framework and creates a root element (by default, the `<body>` tag) to which you can append your UI.

```ts
import { init } from '@nkeff/cardboard-js';

const root = init(); // The <body> is now your root element
```

You can also specify a different selector if you want to mount your app to a different element:

```ts
const root = init({ selector: '#app-root' });
```

This is the first step in any Cardboard app. The [`init`](https://nombrekeff.github.io/cardboard-js/functions/cardboard.init.html) function returns the root element for your UI.

[↑ Go to top](#the-best-way-to-learn-is-by-example-)

---

#### 1. Creating a tag

Use the `allTags` object to create any HTML tag as a function. This is the core of Cardboard's declarative API.

```ts
import { init, allTags } from '@nkeff/cardboard-js';

const { div } = allTags;

init().append(
  div() // creates a <div></div>
);
```

- [`allTags`](https://nombrekeff.github.io/cardboard-js/functions/all-tags.allTags.html) provides factory functions for all standard HTML tags.

[↑ Go to top](#the-best-way-to-learn-is-by-example-)

---

#### 2. Adding text to a tag

You can add text directly as a string, or use the `text` function for dynamic or templated text.

```ts
import { init, allTags, text } from '@nkeff/cardboard-js';
const { p } = allTags;

init().append(
  p('Hello, Cardboard!'),                            // <p>Hello, Cardboard!</p>
  p(text('Hello, ${name}!', { name: 'world!' })),    // <p>Hello, world!</p>
);
```

- Direct string: `p('Hello, Cardboard!')`
- Dynamic: [`text`](https://nombrekeff.github.io/cardboard-js/functions/text.text.html) for string templates and reactivity.

> See: [Managing Text](./Managing-Text.md)

[↑ Go to top](#the-best-way-to-learn-is-by-example-)

---

#### 3. Creating nested elements

Tags can take other tags as children, allowing you to build complex structures.

```ts
import { init, allTags } from '@nkeff/cardboard-js';

const { ul, li } = allTags;
init().append(
  ul(
    li('Item 1'),
    li('Item 2'),
    li('Item 3')
  )
);
```

> See: [Tags](https://nombrekeff.github.io/cardboard-js/classes/tag.CTag.html)

[↑ Go to top](#the-best-way-to-learn-is-by-example-)

---

#### 4. Setting attributes

Set HTML attributes using `.setAttrs()`.

```ts
import { init, allTags } from '@nkeff/cardboard-js';

const { input } = allTags;
init().append(
  input().setAttrs({ placeholder: 'Type here', type: 'text' })
);
```

> See: [Manipulating Tags](./Manipulating-Tags.md#setattrs)

[↑ Go to top](#the-best-way-to-learn-is-by-example-)

---

#### 5. Adding and removing classes

Add or remove CSS classes using `.addClass()` and `.rmClass()`.

```ts
import { init, allTags } from '@nkeff/cardboard-js';

const { div } = allTags;
const box = div('Box').addClass('my-class');
box.rmClass('my-class');

init().append(box);
```

> See: [Manipulating Tags](./Manipulating-Tags.md#addclass)

[↑ Go to top](#the-best-way-to-learn-is-by-example-)

---

#### 6. Setting styles

Apply inline styles with `.setStyle()`. This is best for quick prototyping or dynamic changes.

```ts
import { init, allTags } from '@nkeff/cardboard-js';

const { div } = allTags;
init().append(
  div('Styled box').setStyle({
    color: 'white',
    background: 'blue',
    padding: '16px',
    borderRadius: '8px',
  })
);
```

> See: [Styling](./Styling.md)

[↑ Go to top](#the-best-way-to-learn-is-by-example-)

---

#### 7. Adding event listeners

Attach event listeners to tags using `.on()` or convenience methods like `.clicked()`.

```ts
import { init, allTags } from '@nkeff/cardboard-js';

const { button } = allTags;
init().append(
  button('Click me').on('click', (self, evt) => {
    self.text('Clicked!');
  })
);
```

> See: [.on](https://nombrekeff.github.io/cardboard-js/classes/tag.CTag.html#on), [once](https://nombrekeff.github.io/cardboard-js/classes/tag.CTag.html#once), [when](https://nombrekeff.github.io/cardboard-js/classes/tag.CTag.html#when)

[↑ Go to top](#the-best-way-to-learn-is-by-example-)

---

## Advanced Cardboard

---

#### 1. Using state for reactivity

Cardboard's `state` function creates reactive values. When you update a state, the UI updates automatically.

```ts
import { init, allTags, state } from '@nkeff/cardboard-js';

const { button, p } = allTags;
const count = state(0);

init().append(
  p().text('Count: $count', { count }),
  button('Increase').clicked(() => count.value++)
);
```

> See: [State](./State.md)

[↑ Go to top](#the-best-way-to-learn-is-by-example-)

---

#### 2. Dynamic lists with state and each

Render dynamic lists using `each` and a reactive state array.

```ts
import { init, allTags, state, each } from '@nkeff/cardboard-js';

const { ul, li, button, input } = allTags;
const items = state(['Apple', 'Banana']);

const addItem = (item) => {
  if (item) items.value = [...items.value, item];
};

let inputRef;
init().append(
  input().on('input', (self) => (inputRef = self.value)),
  button('Add').clicked(() => addItem(inputRef)),
  ul(
    each(items, (item) => li(item))
  )
);
```

> See: [Rendering Lists](./rendering-lists.md)

[↑ Go to top](#the-best-way-to-learn-is-by-example-)

---

#### 3. Conditional rendering (show/hide elements)

Show or hide elements based on state using `.hideIfNot()`.

```ts
import { init, allTags, state } from '@nkeff/cardboard-js';

const { div, button, p } = allTags;
const show = state(true);

init().append(
  button('Toggle').clicked(() => (show.value = !show.value)),
  div(
    p('This is conditionally visible!')
  ).hideIfNot(show)
);
```

> See: [Conditional Rendering](https://nombrekeff.github.io/cardboard-js/classes/tag.CTag.html#hideifnot)

[↑ Go to top](#the-best-way-to-learn-is-by-example-)

---

#### 4. Two-way binding with input

Bind an input's value to state and reflect changes in the UI.

```ts
import { init, allTags, state } from '@nkeff/cardboard-js';

const { input, p } = allTags;
const textValue = state('');

init().append(
  input().setAttrs({ placeholder: 'Type...' })
    .on('input', (self) => (textValue.value = self.value)),
  p().text('You typed: $textValue', { textValue })
);
```

> See: [State](./State.md)

[↑ Go to top](#the-best-way-to-learn-is-by-example-)

---

#### 5. Styling with classes and dynamic styles

Dynamically add or remove classes based on state using `.classIf()`.

```ts
import { init, allTags, state } from '@nkeff/cardboard-js';

const { button, div } = allTags;
const active = state(false);

init().append(
  button('Toggle highlight').clicked(() => (active.value = !active.value)),
  div('Highlight me!')
    .addClass('highlight')
    .classIf(active, ['active'])
    .setStyle({ padding: '16px', border: '1px solid #ccc' })
);

// Add your own CSS for .highlight and .active in your stylesheet
```

> See: [Styling](./Styling.md)

[↑ Go to top](#the-best-way-to-learn-is-by-example-)

---

#### 6. Composing reusable components

Build reusable components by composing tags and state.

```ts
import { init, allTags, state } from '@nkeff/cardboard-js';
const { div, button, p } = allTags;

function Counter(label = 'Counter') {
  const count = state(0);

  return div(
    p(`${label}: $count`, count),
    button('Increment').clicked(() => count.value++)
  );
}

init().append(
  Counter('A'),
  Counter('B')
);
```

> See: [Reusable Components](https://nombrekeff.github.io/cardboard-js/classes/tag.CTag.html)

[↑ Go to top](#the-best-way-to-learn-is-by-example-)

---

## More on Styling

While inline styles (`setStyle`) are convenient for quick prototyping or dynamic changes, it's best to use CSS classes and the `.styled()` method or `<style>` tags for reusable or large-scale components. This keeps your styles organized, efficient, and avoids unnecessary duplication in the DOM.

---

#### 7. Using `.styled()` for reusable component styles

```ts
import { init, allTags } from '@nkeff/cardboard-js';
const { div } = allTags;

// Define a style object for reuse
const cardStyle = {
  backgroundColor: '#466187',
  borderRadius: '16px',
  color: 'white',
  padding: '16px',
  margin: '10px',
  ':hover': {
    color: 'lightblue',
  }
};

function Card(content: string) {
  return div(content).styled(cardStyle, 'my-card');
}

init().append(
  Card('Reusable styled card'),
  Card('Another card')
);
```

This example uses the `.styled()` method to apply a CSS class with the given styles. The style is injected only once, no matter how many components use it.

> See: [styled](https://nombrekeff.github.io/cardboard-js/classes/tag.CTag.html#styled)

[↑ Go to top](#the-best-way-to-learn-is-by-example-)

---

#### 8. Adding global styles with the `style` tag

```ts
import { init, allTags } from '@nkeff/cardboard-js';
const { div, style } = allTags;

init().append(
  style({
    '.fancy': {
      background: 'linear-gradient(90deg, #f3ec78, #af4261)',
      color: '#222',
      padding: '12px 24px',
      borderRadius: '8px',
      fontWeight: 'bold',
    }
  }),
  div('This uses a global class!').addClass('fancy')
);
```

Here, a global style is defined using the `style` tag and then applied via `addClass`. This is the most efficient way to style many elements.

> See: [style tag](https://nombrekeff.github.io/cardboard-js/functions/all-tags.allTags.html#style)

[↑ Go to top](#the-best-way-to-learn-is-by-example-)

---

#### 9. Avoiding inline styles for performance

Inline styles (via `.setStyle`) are best for dynamic, one-off, or state-driven changes. For static or repeated styles, prefer `.styled()` or global classes. This reduces DOM bloat and improves performance, especially with many elements.

```ts
import { allTags } from '@nkeff/cardboard-js';
const { div } = allTags;

// BAD: Each instance gets its own inline style
const cmp1 = () => div('Not recommended').setStyle({ color: 'red', fontWeight: 'bold' });

// GOOD: Use a class or .styled() for shared styles
const cmp2 = () => div('Recommended').addClass('my-shared-style');
```

Define `.my-shared-style` in a global style block or with `.styled()`.

---

> See also: [Styling Guide](./Styling.md), [styled](https://nombrekeff.github.io/cardboard-js/classes/tag.CTag.html#styled), [setStyle](https://nombrekeff.github.io/cardboard-js/classes/tag.CTag.html#setstyle)

### More examples
* [Examples](./Examples.md)