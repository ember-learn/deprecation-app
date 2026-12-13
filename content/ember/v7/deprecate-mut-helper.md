---
title: The `mut` template helper
until: 8.0.0
since: 7.7.0
rfc: https://rfcs.emberjs.com/id/1253-deprecate-mut-helper
---

The `mut` template helper is deprecated. How you replace it depends on how you use it.

### As a setter with `fn`

Replace `(fn (mut this.prop) value)` with a method on the backing class.

Before:

```gjs
import Component from '@glimmer/component';
import { fn } from '@ember/helper';
import { on } from '@ember/modifier';

export default class Dropdown extends Component {
  isOpen = false;

  <template>
    <button {{on "click" (fn (mut this.isOpen) true)}}>Open</button>
  </template>
}
```

After:

```gjs
import Component from '@glimmer/component';
import { tracked } from '@glimmer/tracking';
import { on } from '@ember/modifier';

export default class Dropdown extends Component {
  @tracked isOpen = false;

  open = () => {
    this.isOpen = true;
  };

  <template>
    <button {{on "click" this.open}}>Open</button>
  </template>
}
```

Make sure that the property is `@tracked`. `mut` writes through Ember's `set`, which updates the template even for untracked properties. A plain assignment does not.

### On an argument, as in `(mut @value)`

This writes to the property of the caller. Have the caller pass a callback instead.

Before, the child writes to the property of the caller:

```handlebars
<button {{on "click" (fn (mut @isOpen) false)}}>Close</button>
```

After, the child asks the caller to change it:

```handlebars
<button {{on "click" @onClose}}>Close</button>
```

The caller passes the callback:

```handlebars
<Panel @isOpen={{this.isOpen}} @onClose={{this.close}} />
```

### On a classic component argument

Delete `mut`. Property paths passed to classic components are two-way bound without it.

Before:

```handlebars
{{my-input value=(mut this.name)}}
```

After:

```handlebars
{{my-input value=this.name}}
```

### As a getter

If the code only reads the result of `(mut this.prop)`, read `this.prop` directly.

Before:

```handlebars
{{#let (mut this.prop) as |prop|}}{{prop}}{{/let}}
```

After:

```handlebars
{{this.prop}}
```
