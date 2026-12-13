---
title: dependentKeyCompat
until: 9.0.0
since: 7.7.0
rfc: https://rfcs.emberjs.com/id/1234-deprecate-ember-object
---

`dependentKeyCompat` from `@ember/object/compat` is deprecated.

`dependentKeyCompat` lets classic code watch a native getter. Classic code is `computed`, the computed macros and observers. These are deprecated too, so `dependentKeyCompat` has nothing left to connect to.

Remove `dependentKeyCompat` in two steps:

1. Change the classic code that depends on the getter. The sections below show how.
2. When no classic code depends on the getter, delete `@dependentKeyCompat`. The getter stays.

Do not delete `@dependentKeyCompat` before step 1. If a `computed` property or an observer still depends on the getter, it stops updating.

### A `computed` property depends on the getter

Before:

```javascript
import { tracked } from '@glimmer/tracking';
import { computed } from '@ember/object';
import { dependentKeyCompat } from '@ember/object/compat';

class Person {
  @tracked firstName = 'Tom';
  @tracked lastName = 'Dale';

  @dependentKeyCompat
  get givenName() {
    return this.firstName;
  }

  @computed('givenName', 'lastName')
  get fullName() {
    return `${this.givenName} ${this.lastName}`;
  }
}
```

After:

```javascript
import { tracked } from '@glimmer/tracking';

class Person {
  @tracked firstName = 'Tom';
  @tracked lastName = 'Dale';

  get givenName() {
    return this.firstName;
  }

  get fullName() {
    return `${this.givenName} ${this.lastName}`;
  }
}
```

A native getter updates when any `@tracked` property that it reads changes. It needs no list of dependent keys.

A computed macro, such as `alias('givenName')` or `not('isOpen')`, is a `computed` property too. The [computed macros guide](/id/deprecate-computed-macros) shows the getter for each macro.

### An observer watches the getter

Before:

```javascript
import { tracked } from '@glimmer/tracking';
import { addObserver } from '@ember/object/observers';
import { dependentKeyCompat } from '@ember/object/compat';

class Session {
  @tracked user = null;

  @dependentKeyCompat
  get isLoggedIn() {
    return this.user !== null;
  }
}

// Somewhere else
addObserver(session, 'isLoggedIn', this, 'loginDidChange');
```

After: remove the observer first. The [observers guide](/id/deprecate-ember-object-observers) shows how. Then delete `@dependentKeyCompat`:

```javascript
import { tracked } from '@glimmer/tracking';

class Session {
  @tracked user = null;

  get isLoggedIn() {
    return this.user !== null;
  }
}
```

### Code that you do not own depends on the getter

An addon can have a `computed` property or an observer that depends on a getter in your app. For example, an addon can watch a property of a service that you give it.

Keep `@dependentKeyCompat` until the addon has a version without `computed` and observers. Then update the addon and delete `@dependentKeyCompat`.

### Try the removal early

The unstable build flag `UNSTABLE_EMBER_DROP_CLASSIC_FEATURES` removes `dependentKeyCompat` and other classic APIs. The [`EmberObject` guide](/id/deprecate-ember-object) shows how to turn it on.
