# 🔥 Actions

Actions are how you handle events in your components.

```html
<hello-world>
  <button hello-world-action="click#something">…</button>
</hello-world>
```

```typescript
import Component from 'ShopUi/models/component';
import {actionable} from "spryker-nos";

@actionable
export default class HelloWorld extends Component {

    protected readyCallback(): void {}

    something(event: Event) {
       //...
    }
}

```


# 🎯 Targets

# 🧩 Attributes
