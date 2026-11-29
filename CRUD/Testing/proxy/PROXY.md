# Proxy

A JavaScript `Proxy` is an object that wraps another object (the **target**) and lets you intercept and customize fundamental operations on it, such as reading a property, setting a property, deleting a property, or calling a function. You define the custom behavior in a second object called the **handler**, whose methods are called **traps**.

```javascript
const proxy = new Proxy(target, handler);
```

### Basic example

```javascript
const user = { name: "Ana", age: 25 };

const proxy = new Proxy(user, {
  get(target, prop) {
    console.log(`Reading ${prop}`);
    return target[prop];
  },
  set(target, prop, value) {
    console.log(`Setting ${prop} to ${value}`);
    target[prop] = value;
    return true; // must return true, or strict mode throws
  }
});

proxy.name;        // logs "Reading name", returns "Ana"
proxy.age = 26;    // logs "Setting age to 26"
```

Any access goes through the proxy, which can log, validate, transform, or block it before it reaches the original object.

### Common traps

| Trap | Intercepts |
|---|---|
| `get` | reading a property (`obj.x`) |
| `set` | writing a property (`obj.x = 1`) |
| `has` | the `in` operator (`"x" in obj`) |
| `deleteProperty` | `delete obj.x` |
| `ownKeys` | `Object.keys(obj)`, `for...in` |
| `apply` | calling a function (`fn()`) |
| `construct` | `new Fn()` |
| `getPrototypeOf`, `defineProperty`, etc. | other low-level operations |

### Practical use cases

1. **Validation**

```javascript
const validator = {
  set(target, prop, value) {
    if (prop === "age" &amp;&amp; typeof value !== "number") {
      throw new TypeError("Age must be a number");
    }
    target[prop] = value;
    return true;
  }
};
const person = new Proxy({}, validator);
person.age = 30;     // ok
person.age = "old";  // TypeError
```

2. **Default values**

```javascript
const withDefaults = new Proxy({}, {
  get: (target, prop) =&gt; (prop in target ? target[prop] : 0)
});
withDefaults.count;  // 0 instead of undefined
```

3. **Hiding private properties**

```javascript
const hidden = new Proxy({ _secret: 1, visible: 2 }, {
  has: (t, p) =&gt; !p.startsWith("_") &amp;&amp; p in t,
  get: (t, p) =&gt; (p.startsWith("_") ? undefined : t[p])
});
```

4. **Reactivity**: Vue 3 uses proxies to detect when data changes and re-render the UI automatically.

5. **Logging, caching, and API wrappers**: wrap functions or objects to add behavior without modifying the original code.

**Using `Reflect`**

`Reflect` has methods matching each trap, and it's the recommended way to forward the default behavior:

```javascript
const proxy = new Proxy(target, {
  get(target, prop, receiver) {
    console.log(`Reading ${prop}`);
    return Reflect.get(target, prop, receiver);
  }
});
```

This keeps behavior correct with getters, inheritance, and `this`.

**Things to keep in mind**

- A proxy is not the same object as its target. `proxy === target` is `false`, and the original object stays unproxied if you access it directly.
- Proxies add some performance overhead, so avoid them in hot code paths.
- Some built-ins, like `Map`, `Set`, and `Date`, rely on internal slots, so calling their methods through a proxy can fail with "incompatible receiver" errors unless you bind the methods to the target.
- Traps must respect certain invariants. For example, you can't report a non-configurable, non-writable property as having a different value.
- Proxies can't be polyfilled in old browsers like Internet Explorer.

### Revocable proxies

```javascript
const { proxy, revoke } = Proxy.revocable(target, handler);
revoke();  // any further use of proxy throws a TypeError
```

This is useful when you want to grant temporary access to an object and cut it off later.

If you'd like, I can show a more advanced example, such as a reactive state system or a deep-observing proxy for nested objects.