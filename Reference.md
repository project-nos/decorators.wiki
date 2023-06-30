# 🔥 Actions

Actions are how you handle events in your components.

### Pattern

To enable an action for your component you need to add an attribute `component-name` with a value of `event#method`.

* `component-name` is the tag name of the component followed by `-action`.
* `event` must be the name of a [DOM Event](https://developer.mozilla.org/en-US/docs/Web/Events).
* `method` is optional and must be a public method inside your component. If no method is specified it will default to `handleEvent`.

### Examples

* ```<button hello-world-action="click#foo">...</button>```: `click` events will call the function `foo` on the `hello-world` component
* ```<button hello-world-action="submit#foo">...</button>```: `submit` events will call the function `foo` on the `hello-world` component
* ```<button hello-world-action="submit">...</button>```: `submit` events will call the function `handleEvent` on the `hello-world` component


```html
<hello-world>
  <button hello-world-action="click#foo">…</button>
</hello-world>
```

```typescript
import Component from 'ShopUi/models/component';
import {actionable} from 'spryker-nos';

@actionable
export default class HelloWorld extends Component {
    protected readyCallback(): void {}

    foo(event: Event) {
       //...
    }
}

```

# 🎯 Target and Targets

Target and Targets lets you query for elements.

```html
<hello-world>
  <div hello-world-target="foo">...</div>
  <div hello-world-targets="bars">...</div>
  <div hello-world-targets="bars">...</div>
</hello-world>
```

```typescript
import Component from 'ShopUi/models/component';
import {targetable, target, targets} from 'spryker-nos';

@targetable
export default class HelloWorld extends Component {
    @target
    declare private foo: HTMLDivElement;

    @targets
    declare private bars: HTMLDivElement[];

    protected readyCallback(): void {}
}

```

# 🧩 Attributes

Read and write HTML attributes in components as typed properties.

```html
<hello-world some-foo="123" some-bar some-baz="baz"/>
```

```typescript
import Component from 'ShopUi/models/component';
import {attributable, attribute} from 'spryker-nos';

@attributable
export default class HelloWorld extends Component {
    @attribute
    private someFoo = Number(); // 123 

    @attribute
    private someBar = Boolean(); // true

    @attribute
    private someBaz = String(); // "baz"

    protected readyCallback(): void {}
}

```
