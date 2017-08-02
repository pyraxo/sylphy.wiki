# Requirements
* **Node.js 8.0.0+**

A firm grasp of **ES6 + async/await** syntax is optional but recommended.

As the bot framework extends the [Eris](https://github.com/abalabahaha/Eris) client, please refer to the docs [here](https://abal.moe/Eris/docs).

# Usage
```bash
$ npm install --save sylphy
```

## Optional Dependencies
* `bluebird` - faster Promise library
* `eventemitter3` - better EventEmitter library
* and other optional Eris libraries

## Example
```js
const Bot = require('sylphy')

const client = new Bot({
  token: 'your token here'
  // add Eris Client options here
})

client.register('commands', 'path/to/commands')

client.run()
```
