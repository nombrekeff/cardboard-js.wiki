
The core concept for Cardboard is the class `CTag`. It's designed so you don't need to use this class directly. 
But you might need to type something if you write with TS, so it's good to know it exists. 

To create a CTag you can use the [`tag`](https://nombrekeff.github.io/cardboard-js/functions/tag.tag.html) function
```ts
tag('div', tag('p', 'Hello!'));
```

While you can use the tag function directly, normally you will use the built-in tag function and not the `tag` function directly:
```ts
import { allTags } from 'cardboard-js';
const { div, p } = allTags;
div(p('Hello!'));
```
> `allTags` contains all the known HTML elements. 

A tag represents an element in the page. They can be a new element, or a wrapper over existing elements in the page.
When you create a tag, it will not be added to the DOM unless you manually add them. This can be done in a few ways.

* Adding as a child:
```ts
div(
  p('Hello!')
);
```
* Adding with `append` or `prepend`
```ts
div().append(
  p('Hello!')
);
div().prepend(
  p('Hello!')
);
```
* Attaching to attached tags. By calling `.attach`, the element will be added as a child of `div`.  
Read more about [Attaching](./Attaching).
```ts
attach(div());

p.attach('Hello!');
p.attach('Hello!');
```

➡️ Next: [Attaching](./Attaching).  
➡️ Next: [State](./State).  
➡️ Next: [Reusable Components](./Reusable-Components).  
