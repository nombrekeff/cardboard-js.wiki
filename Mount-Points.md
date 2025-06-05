----
> NOTICE: I'm thinking of removing mount points, take a look at this issue for more information and to join the conversation: 
> https://github.com/nombrekeff/cardboard-js/issues/37
----

# Mount Points in Cardboard.js

Mount points let you control where new elements are added by setting a _"current parent"_ with `mountPoint(tag)`. Any tags you mount afterward become children of this parent. 

You should **use mount points with care**—they require you to keep track of the current hierarchy in your head, which can get tricky in complex layouts. Use them when you need dynamic or deeply nested structures, but prefer explicit parent-child relationships when possible for clarity.

## Manually Setting the Mount Point

If you want to manually set the mount point, use the `mountPoint()` function:

```ts
mountPoint(myTag);
```
> `mountPoint` returns the tag you pass in.

---

### Mounting Tags

Once you have a mount point, you can start adding elements to it.  
Tags have a `.mount()` method, which adds them as children to the current mount point:

```ts
div.mount();
```
> This `div` will be a child of the current mount point (e.g., `<body>` or your custom root).

Alternatively, you can use the `getMountPoint()` function, which returns the mounted tag:

```ts
getMountedPoint().append(div());
```

---

### Nesting and Switching Mount Points

You can change the mount point multiple times and then restore previous mount points as needed:

```ts
init();
const wrapper = div.mount();

mountPoint(wrapper);
const childDiv = div.mount("I'm inside wrapper");

mountPoint(childDiv);
p.mount("I'm inside child div!");

restoreMountPoint();

p.mount("I'm now inside wrapper!");
```

- `mountPoint(tag)` sets a new mount point.
- `restoreMountPoint()` restores the previous mount point.
- `clearMountPoints()` clears all the mount point.
- `resetMountPoints()` pops to the first mount point.

---

➡️ Next: [State](./State).  
➡️ Next: [Reusable Components](./Reusable-Components).  
➡️ Next: [Conditionals](./Conditionals).  

