---
title: 'isArray, makeArray, uniqBy and removeAt from @ember/array'
until: 8.0.0
since: 7.7.0
---

The `isArray`, `makeArray`, `uniqBy` and `removeAt` functions from `@ember/array` are deprecated. This includes `makeArray` from `@ember/array/make`.

Each function has a native JavaScript replacement.

### `isArray`

Use `Array.isArray`:

```javascript
// Before
import { isArray } from '@ember/array';

if (isArray(value)) {
  // ...
}
```

```javascript
// After
if (Array.isArray(value)) {
  // ...
}
```

`isArray` is not the same as `Array.isArray`. It also returns `true` for any object with a numeric `length`, for example `{ length: 0 }`, `arguments` or a `NodeList`. Before you replace it, look at the values that the code receives. If the code must accept array-like objects, convert them with `Array.from`:

```javascript
let items = Array.from(nodeList);
```

Or check for them directly:

```javascript
function isArrayLike(value) {
  return (
    Array.isArray(value) ||
    (typeof value === 'object' && value !== null && typeof value.length === 'number')
  );
}
```

### `makeArray`

Write the check in your code:

```javascript
// Before
import { makeArray } from '@ember/array';

let list = makeArray(value);
```

```javascript
// After
function makeArray(value) {
  if (value === null || value === undefined) {
    return [];
  }

  return Array.isArray(value) ? value : [value];
}

let list = makeArray(value);
```

### `uniqBy`

Keep a `Set` of the keys that you already saw. The first item with each key stays, the same as with `uniqBy`:

```javascript
// Before
import { uniqBy } from '@ember/array';

let people = uniqBy(allPeople, 'id');
```

```javascript
// After
let seen = new Set();
let people = allPeople.filter((person) => {
  if (seen.has(person.id)) {
    return false;
  }

  seen.add(person.id);
  return true;
});
```

### `removeAt`

Use `splice`:

```javascript
// Before
import { removeAt } from '@ember/array';

removeAt(list, 2, 1);
```

```javascript
// After
list.splice(2, 1);
```

`removeAt` updated templates that read an Ember array. A plain array does not do this. If a template reads the array, use `trackedArray`, whose `splice` updates the template:

```javascript
import { trackedArray } from '@ember/reactive/collections';

let list = trackedArray(['a', 'b', 'c', 'd']);

list.splice(2, 1);
```

Or assign a new array to a `@tracked` property:

```javascript
this.list = this.list.toSpliced(2, 1);
```

For more background, read [RFC 1270](https://github.com/emberjs/rfcs/pull/1270).
