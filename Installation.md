# 🎁 Installing NOS

NOS is available as an npm module [spryker-nos](https://www.npmjs.com/package/spryker-nos). 

To install NOS in your spryker application, use the command ```npm i --save-dev spryker-nos```.

# 🛠 Configure Babel

NOS is build on typescripts ["stage 3 decorators"](https://devblogs.microsoft.com/typescript/announcing-typescript-5-0/#decorators) and therefore needs some special babel configurations.

1. Turn on `experimentalDecorators` in your tsconfig.json
2. Install the ```[@babel/plugin-proposal-decorators](https://www.npmjs.com/package/@babel/plugin-proposal-decorators)``` package and change the configuration in ```frontend/configs/development``` as follows: 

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
