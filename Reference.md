# 🔥 Actions

Actions are how you handle events in your components.

```html
<hello-world>
  <button hello-world-action="click#foo">…</button>
</hello-world>
```

```typescript
import Component from 'ShopUi/models/component';
import {actionable} from '@project-nos/decorators';

@actionable
export default class HelloWorld extends Component {
    protected readyCallback(): void {}

    foo(event: Event) {
       //...
    }
}

```

### Pattern

To enable an action for your component you need to add an attribute `component-name` with a value of `event#method`.

* `component-name` is the tag name of the component followed by `-action`.
* `event` must be the name of a [DOM Event](https://developer.mozilla.org/en-US/docs/Web/Events).
* `method` must be a public method inside your component. If no method is specified it will default to `handleEvent`.

### Examples

* ```<button hello-world-action="click#foo">...</button>```: `click` events will call the function `foo` on the `hello-world` component
* ```<button hello-world-action="submit#foo">...</button>```: `submit` events will call the function `foo` on the `hello-world` component
* ```<button hello-world-action="submit">...</button>```: `submit` events will call the function `handleEvent` on the `hello-world` component

### Shorthand

You can shorten the action value certain elements by omitting the event name:

* ```<button hello-world-action="#foo">...</button>```: `click` events will call the function `foo` on the `hello-world` component 
* ```<input hello-world-action="#bar">...</input>```: `input` events will call the function `foo` on the `hello-world` component 

**The full list of these shorthands is as follows:**


| Element    | Action |
| -------- | ------- |
| a  | click    |
| button | click     |
| details    | toggle    |
| form    | submit    |
| input    | input    |
| input type=submit    | click    |
| select    | change    |
| textarea    | input    |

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
import {targetable, target, targets} from '@project-nos/decorators';

@targetable
export default class HelloWorld extends Component {
    @target
    declare private foo: HTMLDivElement;

    @targets
    declare private bars: HTMLDivElement[];

    protected readyCallback(): void {}
}

```

### Pattern

Target and Targets follows a pattern of ```component-name-target(s)="target(s)"```. 

Under the hood NOS decorators uses `querySelector` or `querySelectorAll` to attach a target or multiple targets to your component. 

* `component-name` is the tag name of the component followed by `-target` or `targets`.
* the value represents the property inside your component 

### Examples

* ```<button hello-world-target="foo">...</button>```: attach this `button` element to the `hello-world` component as `foo`
* ```<button hello-world-target="bars">...</button>```: attach this `button` element to the `hello-world` component as `bars`


# 🧩 Attributes

Read and write HTML attributes in components as typed properties.

```html
<hello-world some-number="123" some-boolean some-string="baz" some-array="[4,5,6]" some-object="{"foo":"bar"}"/>
```

```typescript
import Component from 'ShopUi/models/component';
import {attributable, attribute} from '@project-nos/decorators';

@attributable
export default class HelloWorld extends Component {
    @attribute
    private someNumber = Number(); // 123 

    @attribute
    private someBoolean = Boolean(); // true

    @attribute
    private someString = String(); // "baz"

    @attribute
    private someArray = Array(); // [1, 2, 3]

    @attribute
    private someObject = Object(); // { foo: "bar" }

    protected readyCallback(): void {}
}

```

### Types

An attribute is one of `Number`, `Boolean`, `String`, `Array` or `Object`. The initial value is required and determines how the attribute is transcoded between Javascript and HTML. Since it is not always possible to set these values directly within the JavaScript it is recommended to initialize the values with `Number()`, `Boolean()`, `String()`, `Array()` or `Object()`. 
 


