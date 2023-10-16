Another key aspect of Cardboard is the state. States hold data and offer a way of reacting to it. It works mostly like any other state you might've used. It might be different to use but it does the same thing. 

To create a state you just need to call the `state` function and pass in an object or an array.
```ts
const list = state([]);
const data = state({ count: 0, nested: { name: 'hey' }});
```

#### Manually listening to state changes

You can manually listen to the whole state changes:
```ts
data.changed((newData) => {...});
```
Or to individual values:
```ts
data.count.changed((newCount) => {...});
data.nested.name.changed((newName) => {...});
```

#### Reacting

Tags can also use states for things such as: 
* **disabling** an element based on some state
* **removing** or adding elements (from the DOM) based on some state
* **toggling classes** based on some state
* **modifying attributes** based on some state
* **text templates** with some state values interpolated that will change when the state changes

Here are some examples:
```ts
const data = state({ count: 0, hide: false, disable: false });

// Hides/shows based on data.hide, item is removed from DOM if hidden
div().hideIf(data.hide);

// Set classes and disabled based on data.disabled state
input()
  .classIf(data.disable, 'disabled', () => 'strike')
  .disableId(data.disable);

// Text will update with the new state values interpolated into the template
p(text('Count is: $count', data));
p().text('Count is: $count', data);

// Create a custom reaction to a state change, you can do modify the element inside the callback.
div().consume(data.hide, (self, hide) => {});
```

➡️ Next: [Reusable Components](./Reusable-Components).  
➡️ Next: [Conditionals](./Conditionals).  
