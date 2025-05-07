----
> NOTICE: I'm thinking of removing attaching, take a look at this issue for more information on why and how it will be done: 
> https://github.com/nombrekeff/cardboard-js/issues/37
----

When you first create cardboard tags nothing will appear on the page. If you want to add items to some element, you must first initialize Carboard by calling the [`init()`](https://nombrekeff.github.io/cardboard-js/functions/tag.init.html) function, or select an element yourself.

**Using `init`**
Init is a handy function that will select the body (by default), and will also `attach` it (more on attaching below).
You can also pass a selector of the element you want to initialize to.

```ts
init();
init({ root: '#app-root' });
```

**Manually selecting**
If you want to manually do this, you can do it like this:
```ts
attach(tag('(#app-root)'));
```
> `attach` returns the tag

### Attaching
Now that we've got a root point for our app, we can start adding elements to the page. Currently, we can only add items to the body, so let's try that. 

**`tag.attach`
Tags have a `.attach` method, that, in case there is a tag attached, it will be added as a child, without having a reference to the parent.

```ts
div.attach();
```
> This `div` will be a child of the body (the currently attached tag).

Another way of doing this is by calling the `attached()` function, which returns the attached tag:
```ts
attached(div());
```

### Attaching more than once

It's also possible to attach more than once, and then detach back: 

```ts
init();
const wrapper = div.attach();

attach(wrapper);
const childDiv = div.attach("I'm inside wrapper");

attach(childDiv);
p.attach("I'm inside child div!");
detach();

p.attach("I'm now inside wrapper!");
```


➡️ Next: [State](./State).  
➡️ Next: [Reusable Components](./Reusable-Components).  
➡️ Next: [Conditionals](./Conditionals).  

