---
title: 'EmberObject'
until: 9.0.0
since: 7.7.0
---

`EmberObject`, the default export of `@ember/object`, is deprecated. Use native JavaScript classes with `@tracked` properties and getters instead.

These APIs are deprecated:

- `EmberObject` (the default export of `@ember/object`)
- `this.get`, `this.set`, `setProperties`, `getProperties`, `incrementProperty`, `toggleProperty` and `notifyPropertyChange` on any class that extends `EmberObject`, including `Route`, `Controller` and `Service`
- `init`, `willDestroy`, `destroy`, `isDestroying` and `isDestroyed` as `EmberObject` methods
- `reopen` and `reopenClass`
- `computed` from `@ember/object`

Other parts of the classic object model have their own guides:

- [`.extend()` and `.create()`](/id/deprecate-classic-classes)
- [`this.get` and `this.set`](/id/deprecate-observable)
- [the `Observable` mixin](/id/deprecate-observable-mixin)
- [observers](/id/deprecate-ember-object-observers)
- [mixins](/id/deprecate-mixins)
- [`ObjectProxy`](/id/deprecate-object-proxy) and [`ArrayProxy`](/id/deprecate-array-proxy)
- [`Evented`](/id/deprecated-evented)
- [the computed macros](/id/deprecate-computed-macros) and [the array computed macros](/id/deprecate-array-computed-macros)
- [the classic `Component`](/id/ember-component)

The examples below are small. The [Octane migration guide](https://guides.emberjs.com/release/upgrading/current-edition/) has more before and after examples.

### Your own class extends `EmberObject`

Before:

```javascript
import EmberObject from '@ember/object';

export default class Cart extends EmberObject {
  items = [];

  init() {
    super.init(...arguments);
    this.total = 0;
  }
}

let cart = Cart.create({ currency: 'USD' });
```

After:

```javascript
export default class Cart {
  items = [];
  total = 0;

  constructor({ currency }) {
    this.currency = currency;
  }
}

let cart = new Cart({ currency: 'USD' });
```

`create()` copied every key of its argument onto the instance. A constructor gets the same object and copies only what it needs.

### `this.get` and `this.set`

Before:

```javascript
this.set('count', this.get('count') + 1);
this.setProperties({ name, email });
let { name, email } = this.getProperties('name', 'email');
this.incrementProperty('count');
this.toggleProperty('isOpen');
this.get('user.address.city');
```

After:

```javascript
this.count = this.count + 1;
Object.assign(this, { name, email });
let { name, email } = this;
this.count++;
this.isOpen = !this.isOpen;
this.user?.address?.city;
```

A plain assignment updates the template only when the property is `@tracked`. Add `@tracked` to each property that your code used to change with `set`.

`notifyPropertyChange` has no replacement. With `@tracked`, the assignment itself tells Ember about the change.

### `computed`

Before:

```javascript
import EmberObject, { computed } from '@ember/object';

export default class Cart extends EmberObject {
  @computed('items.@each.price')
  get total() {
    return this.items.reduce((sum, item) => sum + item.price, 0);
  }
}
```

After:

```javascript
import { tracked, cached } from '@glimmer/tracking';

class Item {
  @tracked price = 0;
}

export default class Cart {
  @tracked items = [];

  @cached
  get total() {
    return this.items.reduce((sum, item) => sum + item.price, 0);
  }
}
```

A getter has no dependent keys. It runs again when a `@tracked` value that it read changes. Use `@cached` only when the getter is expensive.

### `willDestroy` and `destroy()`

Before:

```javascript
import EmberObject from '@ember/object';

export default class Poller extends EmberObject {
  init() {
    super.init(...arguments);
    this.timer = setInterval(() => this.tick(), 1000);
  }

  willDestroy() {
    clearInterval(this.timer);
    super.willDestroy(...arguments);
  }
}

poller.destroy();
```

After:

```javascript
import { registerDestructor, destroy } from '@ember/destroyable';

export default class Poller {
  constructor() {
    this.timer = setInterval(() => this.tick(), 1000);
    registerDestructor(this, () => clearInterval(this.timer));
  }
}

destroy(poller);
```

`isDestroying` and `isDestroyed` are also functions in `@ember/destroyable`.

### `Route`, `Controller` and `Service`

These classes stay. Only the `EmberObject` methods on them are deprecated.

Before:

```javascript
import Service from '@ember/service';
import { computed } from '@ember/object';

export default class Session extends Service {
  init() {
    super.init(...arguments);
    this.set('user', null);
  }

  @computed('user')
  get isLoggedIn() {
    return Boolean(this.get('user'));
  }
}
```

After:

```javascript
import Service from '@ember/service';
import { tracked } from '@glimmer/tracking';

export default class Session extends Service {
  @tracked user = null;

  get isLoggedIn() {
    return Boolean(this.user);
  }
}
```

### `reopen` and `reopenClass`

Before:

```javascript
Cart.reopen({ currency: 'USD' });
Cart.reopenClass({
  fromJSON(json) {
    return new Cart(json);
  },
});
```

After:

```javascript
export default class Cart {
  currency = 'USD';

  static fromJSON(json) {
    return new Cart(json);
  }
}
```

Put the fields and methods in the class body. If the class comes from an addon, wrap its instances in your own class instead of changing the addon class.

### Preview the removal

Ember has an unstable build flag, `UNSTABLE_EMBER_DROP_CLASSIC_FEATURES`. When it is on, Ember leaves some classic APIs out of the build, for example `computed`. More APIs move behind the flag over time. The name and the behavior of the flag can change.

In a Vite app, turn it on in `vite.config.mjs`:

```javascript
export default defineConfig({
  define: {
    'import.meta.env.UNSTABLE_EMBER_DROP_CLASSIC_FEATURES': 'true',
  },
});
```

If your app builds and its tests pass with the flag on, your app does not use those APIs any more.
