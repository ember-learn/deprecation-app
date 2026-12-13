---
title: Observers
until: 8.0.0
since: 7.7.0
rfc: https://rfcs.emberjs.com/id/1115-deprecate-observable
---

These observer APIs are deprecated:

- `observer` from `@ember/object`
- `addObserver` and `removeObserver` from `@ember/object/observers`

An observer runs a function when a property changes.
Autotracking replaced observers in Octane.
No single API replaces them.
The fix depends on what the observer does.

The `addObserver` and `removeObserver` methods on `EmberObject` instances (`this.addObserver(...)`) have their own deprecations.
See the [`Observable` mixin](/id/deprecate-observable-mixin) and [`this.get` and `this.set`](/id/deprecate-observable) guides.

### Observers that derive state

Before:

```js
import EmberObject, { observer } from '@ember/object';

const Person = EmberObject.extend({
  firstName: null,
  lastName: null,
  fullName: null,

  fullNameDidChange: observer('firstName', 'lastName', function () {
    this.set('fullName', `${this.firstName} ${this.lastName}`);
  }),
});
```

After:

```js
import { tracked } from '@glimmer/tracking';

class Person {
  @tracked firstName;
  @tracked lastName;

  get fullName() {
    return `${this.firstName} ${this.lastName}`;
  }
}
```

The getter computes `fullName` when something reads it.
There is no stored copy to keep up to date.

### Observers that run a side effect

Before:

```js
import EmberObject, { observer } from '@ember/object';

const User = EmberObject.extend({
  lastLogin: null,

  lastLoginDidChange: observer('lastLogin', function () {
    this.analytics.track('login', this.lastLogin);
  }),
});

user.set('lastLogin', new Date());
```

After:

```js
import { tracked } from '@glimmer/tracking';

class User {
  @tracked lastLogin;

  login() {
    this.lastLogin = new Date();
    this.analytics.track('login', this.lastLogin);
  }
}

user.login();
```

Run the side effect in the code that makes the change.
Do not run it in a callback that watches for the change.

### Observers on component arguments

Before:

```js
import Component from '@ember/component';
import { observer } from '@ember/object';

export default Component.extend({
  titleDidChange: observer('title', function () {
    document.title = this.title;
  }),
});
```

After:

```gjs
function setTitle(title) {
  document.title = title;
}

<template>
  {{setTitle @title}}
</template>
```

The template calls `setTitle` again each time that `@title` changes.

Do not set tracked state in a function like `setTitle`.
The template reads that state, so the change can cause an infinite render loop.

### `addObserver` and `removeObserver`

Before:

```js
import { addObserver, removeObserver } from '@ember/object/observers';

addObserver(session, 'user', this, 'userDidChange');
removeObserver(session, 'user', this, 'userDidChange');
```

If the observer updates the UI, make `user` a `@tracked` property.
Then read it in a template or in a getter.
The template renders again when `user` changes:

```gjs
<template>
  {{#if @session.user}}
    <Dashboard @user={{@session.user}} />
  {{else}}
    <Login />
  {{/if}}
</template>
```

If the observer runs other code when the value changes, call that code where the value is set.
You can also call it from a template that reads the value, as in the section above.
