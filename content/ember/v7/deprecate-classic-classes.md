---
title: Classic class syntax
until: 8.0.0
since: 7.7.0
rfc: https://rfcs.emberjs.com/id/1117-deprecate-classic-classes
---

The classic class syntax is deprecated. These APIs are deprecated:

- `.extend()` on any Ember class, for example `Service.extend({ ... })`
- `reopen()` on a class, for example `Route.reopen({ ... })`
- `reopenClass()` on a class
- `reopen()` on an instance

Use native JavaScript class syntax instead. Native classes have worked with every Ember class since Ember 3.6.

Other parts of the classic object model have their own guides:

- [Mixins](/id/deprecate-mixins)
- [Observers](/id/deprecate-ember-object-observers)
- [`EmberObject`](/id/deprecate-ember-object), which also covers `create()`, `init` and `this.get` / `this.set` on plain objects

The [Octane migration guide](https://guides.emberjs.com/release/upgrading/current-edition/) has more before and after examples. The [ember-native-class-codemod](https://github.com/ember-codemods/ember-native-class-codemod) converts most `.extend()` calls for you.

### `.extend()`

Replace `.extend()` with `class ... extends`.

Before:

```javascript
import Service from '@ember/service';

export default Service.extend({
  items: null,

  init() {
    this._super(...arguments);
    this.items = [];
  },

  add(item) {
    this.items.push(item);
  },
});
```

After:

```javascript
import Service from '@ember/service';
import { trackedArray } from '@ember/reactive/collections';

export default class CartService extends Service {
  items = trackedArray();

  add(item) {
    this.items.push(item);
  }
}
```

Follow these rules when you convert:

1. Move each property into a class field. A class field gets a new value for each instance, so you do not need `init` to make a new array or object.
2. Move each method into the class body.
3. Replace `this._super(...arguments)` with `super.methodName(...arguments)`.
4. Replace `init` with a `constructor`. Framework classes get the owner as the first argument. Glimmer components also get `args` as the second argument.
5. If you used a mixin in `.extend(SomeMixin, { ... })`, see the [mixins guide](/id/deprecate-mixins).

An `init` that does more than set default values becomes a `constructor`:

```javascript
import Route from '@ember/routing/route';

export default class PostsRoute extends Route {
  constructor(owner) {
    super(owner);
    this.startedAt = Date.now();
  }
}
```

### Properties that merged in classic classes

Some properties merged with the parent class value in classic classes. Examples are `queryParams` on a controller and `classNames` on a classic component. In a native class, a class field replaces the parent value. Include the parent values yourself if you need them.

Before:

```javascript
import BaseController from './base';

export default BaseController.extend({
  queryParams: ['page'],
});
```

After:

```javascript
import BaseController from './base';

export default class PostsController extends BaseController {
  queryParams = ['sort', 'page'];
}
```

Here `sort` came from `BaseController`.

### `reopen()` on a class

`reopen()` changes a class after it is defined. Every user of the class sees the change. Put the properties and methods in the class definition instead.

Before:

```javascript
import Route from '@ember/routing/route';

Route.reopen({
  trackPageView() {
    // ...
  },
});
```

After: move the shared code into a base class or a plain function, and use it where you need it.

```javascript
// app/utils/track-page-view.js
export function trackPageView(routeName) {
  // ...
}
```

```javascript
// app/routes/posts.js
import Route from '@ember/routing/route';
import { trackPageView } from '../utils/track-page-view';

export default class PostsRoute extends Route {
  activate() {
    super.activate(...arguments);
    trackPageView(this.routeName);
  }
}
```

If the class is your own, add the properties and methods to its definition.

### `reopenClass()`

Replace `reopenClass()` with `static` fields and methods.

Before:

```javascript
import Model from '@ember-data/model';

const Post = Model.extend({});

Post.reopenClass({
  maxTitleLength: 120,
});

export default Post;
```

After:

```javascript
import Model from '@ember-data/model';

export default class Post extends Model {
  static maxTitleLength = 120;
}
```

### `reopen()` on an instance

Calling `reopen()` on an instance adds properties to that one object. Set the properties on the instance, or define them in the class.

Before:

```javascript
session.reopen({
  isAdmin: true,
});
```

After:

```javascript
session.isAdmin = true;
```

If templates or getters read the property, declare it with `@tracked` in the class.

### The `@classic` decorator

The `@classic` decorator from `ember-classic-decorator` marks native classes that still use classic features. After you convert a class, delete `@classic` from it. When no class uses it, remove `ember-classic-decorator` from your dependencies.
