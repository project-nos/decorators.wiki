What is Spryker NOS?

_Spryker NOS is a library to help you develop spryker frontend components fast and easy._

You no longer have to write all the boilerplate code needed to bring your components to life. Under the hood Spryker NOS uses typescript decorators to automatically bind attributes, actions and targets to your spryker frontend components. 

There is no better way to get a feel for what Spryker NOS is and what it can do, than by seeing it for yourself:

Imagine you create a `hello-world` component with the following html:

```html
<hello-world some-number="123" some-boolean some-string="baz">
  <button hello-world-action="click#foo" hello-world-target="bar">…</button>
  <div hello-world-targets="bazs">...</div>
  <div hello-world-targets="bazs">...</div>
</hello-world>
```


* [☝ Installation](https://github.com/andreaspenz/spryker-nos/wiki/Installation)
* [📖 Reference](https://github.com/andreaspenz/spryker-nos/wiki/Reference)