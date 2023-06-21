# 🔥 Actions

Actions are how you handle events in your components.

```html
<hello-world>
  <button hello-world-action="click#something">…</button>
</hello-world>
```

```typescript
import Component from 'ShopUi/models/component';
import {actionable} from 'spryker-nos';

@actionable
export default class HelloWorld extends Component {

    protected readyCallback(): void {}

    something(event: Event) {
       //...
    }
}

```

# 🎯 Target and Targets

Target and Targets let you query for elements.

```html
<hello-world>
  <div hello-world-target="item">...</div>
  <div hello-world-targets="items">...</div>
  <div hello-world-targets="items">...</div>
</hello-world>
```

```typescript
import Component from 'ShopUi/models/component';
import {targetable, target, targets} from 'spryker-nos';

@targetable
export default class HelloWorld extends Component {
    @target
    declare item: HTMLDivElement;

    @targets
    declare items: HtmlDivElement[];

    protected readyCallback(): void {}

    something(event: Event) {
       //...
    }
}

```



# 🧩 Attributes
