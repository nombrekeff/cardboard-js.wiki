Welcome to Cardboard.js! This guide will walk you through the basics of setting up your environment, creating your first elements, and understanding core concepts. Cardboard.js allows you to build web applications using only JavaScript or TypeScript, saying goodbye to writing HTML and CSS files directly.

## Table of contents <!-- omit from toc -->
- [1. Installation](#1-installation)
- [2. Importing Cardboard.js](#2-importing-cardboardjs)
  - [As an ES Module](#as-an-es-module)
  - [As a Script Tag in HTML](#as-a-script-tag-in-html)
- [3. Initializing Your Application](#3-initializing-your-application)
- [4. Creating and Manipulating Elements](#4-creating-and-manipulating-elements)
  - [Creating Elements](#creating-elements)
  - [Adding Classes and Styles](#adding-classes-and-styles)
  - [Setting Attributes](#setting-attributes)
- [5. Using Mount Points](#5-using-mount-points)
  - [Setting a Mount Point](#setting-a-mount-point)
  - [Nesting and Switching Mount Points](#nesting-and-switching-mount-points)
- [6. Building a Simple Component with State](#6-building-a-simple-component-with-state)
- [7. Next Steps](#7-next-steps)


## 1. Installation

Currently, Cardboard.js is not on NPM or CDNs. This is a priority, will work on it soon.  
For now, you can install it directly from GitHub:

```sh
npm install https://github.com/nombrekeff/cardboard-js
```

## 2. Importing Cardboard.js

How you import Cardboard.js depends on your project setup.

### As an ES Module
If you're working in a project with a build system or native ES module support:

```ts
// Typically from node_modules if it were published
import { tag, init, allTags, p, div /*, etc. */ } from 'cardboard-js';

// Or, if you have a direct path after npm install from GitHub
import { tag, init, allTags, p, div } from './node_modules/cardboard-js/dist/cardboard.js';
```

### As a Script Tag in HTML
For quick experiments or simpler setups, you can include the bundled file. Make sure the path to `cardboard.bundle.js` is correct for your project structure after installation.

```html
<script src="node_modules/cardboard-js/dist/bundle/cardboard.bundle.js"></script>
<script>
  // Cardboard will be available as a global object
  const { div, p, button } = Cardboard.allTags;
  // Now you can use div(), p(), button(), etc.
</script>
```

## 3. Initializing Your Application

Before you can add any elements to the page, Cardboard.js needs to be initialized. The `init()` function does this for you.

```ts
import { init, p, allTags } from './node_modules/cardboard-js/dist/cardboard.js'; // Adjust path as needed
const { div } = allTags;

// Initializes Cardboard and mounts to document.body by default
const root = init();

// Now you can append elements to the root
root.append(
  p('Hello, Cardboard.js!'),
  div('This is a div element.')
);
```

- `init()` sets up Cardboard and by default, creates a root tag that references the `<body>` of your HTML document.
- You can specify a different root element: `init({ root: '#my-app-container' })`.

> **Important:**
> Using `init()` is crucial for Cardboard.js to function correctly.

> **Tip for Cleaner Code:**
> Destructure `allTags` to easily access tag creation functions:
> ```ts
> const { div, p, span, button, input, style, a, hr } = allTags;
> ```

## 4. Creating and Manipulating Elements

Cardboard.js provides functions for all standard HTML tags. Once an element (or "tag") is created, you can easily manipulate its properties.

### Creating Elements
Simply call the function corresponding to the HTML tag you want:
```ts
const myParagraph = p('This is a paragraph.');
const myButton = button('Click Me');
```

### Adding Classes and Styles
```ts
import { init, div, allTags } from './node_modules/cardboard-js/dist/cardboard.js'; // Adjust path
const { p } = allTags;

const root = init(); // Ensure Cardboard is initialized

const styledDiv = div()
  .addClass('main-content', 'highlighted')
  .addStyle('color', 'blue')
  .addStyle('fontSize', '16px');

const styledParagraph = p('Styled text.')
  .addStyle({
    fontWeight: 'bold',
    padding: '10px',
    border: '1px solid green'
  });

// Append them to the root (or another mounted tag)
root.append(styledDiv, styledParagraph);
```
> ❕**Note:** While you can use inline styles (`tag.addStyle, tag.setStyle`, etc...), like in HTML, use them sparely as it might lead to performance issues. 
> If the styles are going to be used multiple times, consider [adding a style block](./Styling.md) to the head.

### Setting Attributes
```ts
import { init, input, allTags } from './node_modules/cardboard-js/dist/cardboard.js'; // Adjust path
const { img } = allTags;

const root = init(); // Ensure Cardboard is initialized

const myInput = input()
  .addAttr('type', 'text')
  .addAttr('placeholder', 'Enter your name');

const myImage = img()
  .addAttr('src', '/path/to/image.jpg') // Replace with an actual image path
  .addAttr('alt', 'A descriptive alt text');

root.append(myInput, myImage);
```
For a full guide, see [Tag Manipulation](https://github.com/nombrekeff/cardboard-js/wiki/Manipulating-Tags).

## 5. Using Mount Points

Mount Points offer a flexible way to control where new elements are added to the DOM, without needing to pass parent elements around explicitly.

----
> **NOTICE:** Mount Points are a powerful feature, but their API might evolve. For the latest discussions, see [issue #37](https://github.com/nombrekeff/cardboard-js/issues/37).
----

### Setting a Mount Point
The `mountPoint()` function sets the "current parent." Any tags subsequently mounted using their `.mount()` method will become children of this parent.

**1. Using an existing element (e.g., body or a div selected by ID):**
```ts
import { init, mountPoint, tag, allTags } from './node_modules/cardboard-js/dist/cardboard.js'; // Adjust path
const { p } = allTags;

init(); // Initializes Cardboard

// Set the document body as the mount point
mountPoint(tag('body')); // You can also use selectors like tag('#my-existing-div')

p("I'm a child of the body.").mount();
```

**2. Using a newly created Cardboard tag as a mount point:**
```ts
import { init, mountPoint, getMountPoint, allTags } from './node_modules/cardboard-js/dist/cardboard.js'; // Adjust path
const { p, div } = allTags;

init();

const container = div().setId('my-container');
container.mount(); // Add container to the current mount point (e.g., body)
mountPoint(container); // Now, 'container' is the new current parent

p("I'm a child of the 'my-container' div.").mount();

// You can also use getMountPoint() to interact with the current mount point
getMountPoint().append(p("I'm also a child of 'my-container'."));
```
> - The `.mount()` method on a tag instance adds it to the *current* mount point.
> - `mountPoint(someTag)` sets `someTag` to *be* the current mount point.

### Nesting and Switching Mount Points
You can change the mount point as needed, and use `restoreMountPoint()` to go back to the previous one. This is useful for building nested structures.

```ts
import { init, mountPoint, restoreMountPoint, allTags } from './node_modules/cardboard-js/dist/cardboard.js'; // Adjust path
const { div, p } = allTags;

const rootTag = init(); // Initial mount point is 'rootTag' (e.g. body)

const wrapper = div("I'm the main wrapper");
wrapper.mount(); // Mount wrapper to rootTag
mountPoint(wrapper); // Set wrapper as the current mount point

const childDiv = div("I'm inside the wrapper");
childDiv.mount(); // Mount childDiv to wrapper
mountPoint(childDiv); // Set childDiv as the current mount point

p("I'm inside the child div!").mount(); // Mount p to childDiv

restoreMountPoint(); // Current mount point is now 'wrapper' again
p("I'm back inside the wrapper!").mount(); // Mount p to wrapper

restoreMountPoint(); // Current mount point is now 'rootTag' again
p("I'm at the root level now!").mount(); // Mount p to rootTag
```
Learn more in the [Mount Points Guide](./Mount-Points).

## 6. Building a Simple Component with State

Cardboard.js includes a simple state management system. Here's how to build a basic counter component:

```ts
import { init, state, button, allTags } from './node_modules/cardboard-js/dist/cardboard.js'; // Adjust path
// const { button } = allTags; // Or import directly if you prefer

const root = init();

// Define a reactive state variable
const count = state(0);

// Create a component (a function that returns a tag)
const Counter = () => {
  return button()
    .text(`Clicked $count times`, { count }) // Text updates when count changes
    .addStyle('color', 'purple')
    .addClass('clicker-button')
    .clicked(() => count.value++); // Update state on click
};

// Add the component to the page
root.append(Counter());
```
This example demonstrates:
- Creating a `state` variable.
- A function `Counter` that returns a UI element (`button`).
- Reactive text (using a template string and providing the state object) that updates when `count.value` changes.
- An event handler (`.clicked()`) that modifies the state.

Explore more about [State](./State) and [Reusable Components](./Reusable-Components).

## 7. Next Steps

You've now seen the basics of Cardboard.js! To dive deeper, check out these resources:
*   [Tags](./Tags): Comprehensive list of all available HTML tag functions.
*   [Manipulating Tags](./Manipulating-Tags): Detailed guide on modifying tag properties.
*   [Mount Points](./Mount-Points): In-depth explanation of the mount point system.
*   [State](./State): Learn more about reactive state management.
*   [Reusable Components](./Reusable-Components): How to build modular UI pieces.
*   **[Examples](./Examples):** See Cardboard.js in action with various examples.
*   **[Full API Documentation](https://nombrekeff.github.io/cardboard-js/)**
