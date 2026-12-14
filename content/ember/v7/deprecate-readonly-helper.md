---
title: The `readonly` template helper
until: 7.9.0
since: 7.7.0
---

The `readonly` template helper is deprecated.

`readonly` only matters when you pass a value to a classic component (`@ember/component`).
It stops the child component from writing changes back to the caller.
The helper was private API, so it will be removed after the next LTS release.

### Glimmer components and template-only components

Delete `readonly`. The arguments of these components are already read-only.

Before:

```handlebars
<Counter @count={{readonly this.total}} />
```

After:

```handlebars
<Counter @count={{this.total}} />
```

### Classic components

First, find out if the child component changes the value that it gets.
Look in its class for calls such as `this.set('count', ...)` or `this.incrementProperty('count')`.
Look in its template for `{{mut this.count}}` or `<Input @value={{this.count}} />`.

If the child never changes the value, delete `readonly`.

If the child changes the value, give the child its own copy of the value.
The best way to do this is to convert the child to a Glimmer component, because classic components are [deprecated too](https://deprecations.emberjs.com/id/ember-component).

Before:

```handlebars
{{! the caller }}
<Counter @count={{readonly this.total}} />
```

```js
// app/components/counter.js
import Component from '@ember/component';

export default class Counter extends Component {
  click() {
    this.incrementProperty('count');
  }
}
```

```handlebars
{{! app/components/counter.hbs }}
{{this.count}}
```

After:

```handlebars
{{! the caller }}
<Counter @count={{this.total}} />
```

```gjs
// app/components/counter.gjs
import Component from '@glimmer/component';
import { tracked } from '@glimmer/tracking';
import { on } from '@ember/modifier';

export default class Counter extends Component {
  @tracked count = this.args.count;

  increment = () => {
    this.count++;
  };

  <template>
    <button type="button" {{on "click" this.increment}}>
      {{this.count}}
    </button>
  </template>
}
```

The child copies `@count` one time, when Ember creates it.
Later changes to `this.total` in the caller do not reach the child.
If the child must follow those changes, read `@count` directly in the child, and pass a function from the caller that changes `this.total`.

### If you cannot change the child yet

Wrap the value in a helper that returns its argument.
Ember runs the helper again when `this.total` changes, so the child still gets each new value.
The child cannot write back through a helper result. If the child sets `count`, only its own copy changes.
This is the same behavior that `readonly` gives.

```js
// app/helpers/one-way.js
export default function oneWay(value) {
  return value;
}
```

Before:

```handlebars
{{my-child count=(readonly this.total)}}
```

After:

```handlebars
{{my-child count=(one-way this.total)}}
```
