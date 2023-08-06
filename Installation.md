# 🎁 Installing NOS

Project NOS decorators is available as an npm module [@project-nos/decorators](https://www.npmjs.com/package/@project-nos/decorators). 

To install NOS in your spryker application, use the command ```npm i --save-dev @project-nos/decorators```.

# 🛠 Configure Babel

Project NOS decorators is build on typescripts ["stage 3 decorators"](https://devblogs.microsoft.com/typescript/announcing-typescript-5-0/#decorators) and therefore needs some special babel configurations.

1. Turn on `experimentalDecorators` in your tsconfig.json
2. Install the `@babel/plugin-proposal-decorators` package and change the configuration in `frontend/configs/development.js` as follows: 

```javascript
// ...
plugins: [
    //...
    ['@babel/plugin-proposal-decorators', {
        version: '2023-05',
    }],
]} 
//...
```
3. You will also need the ```[@babel/core](https://www.npmjs.com/package/@babel/core)``` package in a version higher than `7.22.5`.
