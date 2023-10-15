### Getting Started

Guide on how to get started with Cardboard. How to install, how to use and more resources.


#### Installing

For now, Cardboard is not published on NPM or on any CDN sites. This is a priority for v1.0.0. For now, you can install from github:

```
npm install https://github.com/nombrekeff/cardboard-js
```

#### Importing
Then you can import the package, like any other. 

```ts
import { tag, init, allTags } from 'cardboard-js';
```

I recommend destructuring [allTags](), for cleaner code:

```ts
const { div, p, span, b, script, button, style, a, hr } = allTags;
```

By calling `init`, any new [tag]() added will be added to the "body" (passing root selector is optional, 'body' by default)
```ts
const root = init({ root: 'body' });
```

What that means is, that we can now dow this:
```ts
root.append(p("I'm a child of body"));
p.attach("I'm also a child of body");
p("I'm NOT a child");
```

By default, if you create a tag, it's not added to the page directly. You must do it as shown above.

!TODO: Work in progress!