As always, refer to the [documentation](https://pyraxo.github.io/sylphy/index.html) to see a full list of options.

## Command
```js
const { Command } = require('sylphy')

class TestCommand extends Command {
  constructor (...args) {
    super(...args, {
      name: 'test',
      aliases: ['t', 'testing'],
      cooldown: 5,
      usage: [
        { name: 'arg1', displayName: 'someString', type: 'string', choices: ['test'] },
        { name: 'arg2', displayName: 'someNumber', type: 'int', max: 10, optional: true }
      ]
    }
  }

  handle ({ msg, client, args, commands }, responder) {
    if (args.arg2 === 4) {
      console.log(client.user.id)
    } else if (args.arg2 === 5) {
      console.log(commands.size)
    }
    return responder.format('emoji:information_source').reply('testing')
  }
}
```

The command's class most important parts lie in the `usage` options and `responder` helper.

First of all, this command is run like `!test <someArg> [someNumber]`

If the first argument isn't a string matching `test`, the bot will reply an error without `handle()` needing to check. Likewise, the bot will give an error response without you needing to check if the second *optional* argument isn't a number less than or equal than 10.

Once the command is executed successfully, the responder will send a response like this:<br/>
`ℹ️  |  **pyraxo**, testing`

## Module
Modules are classes that route events to their methods. They may also contain methods that can be called on by commands (via `modules.get('moduleName')`).

```js
events: {
  eventName: 'methodName'
}

// client.on('eventName', ...) will route to Module[eventName]
```