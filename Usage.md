### Requirements
* **Node.js 6+**

A firm grasp of **ES6 + async/await** syntax is optional but recommended.

As the bot framework extends the [Eris](https://github.com/abalabahaha/Eris) client, please refer to the docs [here](https://abal.moe/Eris/docs).

### Usage
```bash
$ npm install --save pyraxo/iris
```

If you don't want to use any built-in plugins, you may run the above command with the `--no-optional` flag.

#### Example
```js
const Bot = require('iris')

const client = new Bot({
  token: 'your token here'
})

client.register('commands', 'path/to/commands')

client.run()
```
