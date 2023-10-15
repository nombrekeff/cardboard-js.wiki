
It's very easy to create reusable components in Cardboard. They're plain functions, that return a [Tag](./Tags). We capitalize them to keep with common practices in other frameworks.

**Counter component**
```ts
const Counter = () => {
  let counterState = state({ count: 0 });

  return button(
    text(`Clicked $count times`, counterState)
  ).clicked((_) => counterState.count++);
};
```

They can be used as any other tag:
```ts
div(Counter());
```

### Lifecycle events

In some cases, you might want to do stuff when the element is added to the page, or when it's removed. For that, Cardboard offers the function `withLifecycle(tag, { start, removed, beforeRemove }).

```ts
const Clock = () => {
  const st = state({
    seconds: '00',
    minutes: '00',
    hours: '00',
  });

  const setTime = () => {
    const currentDate = new Date();
    st.seconds = currentDate.getSeconds().toString().padStart(2, '0');
    st.minutes = currentDate.getMinutes().toString().padStart(2, '0');
    st.hours = currentDate.getHours().toString().padStart(2, '0');
  };

  let interval: number;
  
  return withLifecycle(
    div(
      span().text('$hours', st),
      ':',
      span().text('$minutes', st),
      ':',
      span().text('$seconds', st),
    ),
    {
      start() {
        // Add the interval when the element is added
        setTime();
        clearInterval(interval);
        interval = setInterval(setTime, 500);
      },
      beforeRemove() {
        // You can return a Promise<boolean>, that if false, it will cancel the remove operation
        // Or if it's true or not return anything, the element will be removed
      },
      removed() {
        // Clear the interval when the element is removed
        clear interval(interval);
      },
    },
  );
};
``` 

It's handy to do this, as you don't want the interval to keep going if the element is not on the page.

#### `start`
It fires whenever the element is added to the page. This can be handy when you want to make an action when the element is added to the page. For example, running an animation, [Tween](./Tweening), etc...

#### `beforeRemove`
It fires before the element is removed from the page. If you return a promise that's false, the element will not be removed. If the promise returns true, or you don't return anything, the element will be removed as normal. 

This can be very useful when you want to perform an action before the element is removed. For example, if you want to animate an element being removed from the page. You can return a promise that resolves when the animation or [Tween](./Tweening) ends. This way, the animation ends and then the element is removed.

#### `removed`
It fires whenever the element is removed from the page. A good place to remove side effects that might stay running even if the element is removed. Like in the example above, where we need to stop the interval when the element is removed. Otherwise, it stays running infinitely.


#### Request/recommend more events
If you miss any event, please let me know by dropping an issue [here](https://github.com/nombrekeff/cardboard-js/issues/new) with your suggestion.


