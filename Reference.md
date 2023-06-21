# 🔥 Actions

Actions are how you handle events in your components.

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
    declare private bars: HtmlDivElement[];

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
