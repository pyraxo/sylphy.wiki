# Components
Plugins handle certain components that players can choose to add. For example, the **Commander** plugin makes use of **Commands**, which could be a class, function or object depending on the user's preference.

**All built-in components are utility classes containing various special methods. Do read the documentation for more information.**

## Commands
Text commands are specially formatted messages that Discord users can send. Bots will then carry out tasks according to the issued command. Most commands follow this format:

```
<prefix><trigger> <suffix>
e.g. !help ping
```

Each **Command** component corresponds to a text command. Commands can be a class, function or object.

Commands must include:
* `triggers` - An array of triggers, where the first is the main trigger (i.e. command name) while the rest are aliases
* `execute` - A function that should accept a **Container** object as the first argument
* `group` - An *optional* string referencing the group of the command, defaults to 'none'

### Command Utility
```js
const { Command } = require('sylphy')

class TestCommand extends Command {
  constructor (...args) {
    super(...args, {
      name: 'test',
      aliases: ['t', 'testing'],
      cooldown: 5
    }
  }
}
```

## Modules
**Modules** are classes or objects containing methods that listen to specific events the client emits.

Modules must include:
* `name` - A string containing the name of the middleware
* `events` - An object mapping an event name to a function name

Example module object:
```js
{
  name: 'guilds:logger',
  events: {
    guildCreate: 'newGuild',
    guildDelete: 'delGuild'
  },
  newGuild: (guild) => console.log(`New guild: ${guild.name}`),
  delGuild: (guild) => console.log(`Deleted guild: ${guild.name}`)
}
```

## Middleware
**Middleware** are objects that receive a **Container** object, insert or modify its elements, and resolve the container. Middleware are chained together and executed according to their priority number.

**IMPORTANT**: The purpose of middleware is to investigate the *nature of a message*, that is, how it's run, whether it's a command, etc. It should not be used for checking the *nature of the command*, such as whether a user has enough permissions to execute the message's respective text command - such checks should be done in the **Command** components themselves.

In other words, middleware are used to check *if a user is executing a command, not if a user can execute the command*.

Middleware must include:
* `name` - A string containing the name of the middleware
* `priority` - A number referencing the priority to run the middleware. A lower number means it will be run earlier.
* `process` - A function that should a **Container** object as the first argument.

## Container
**Containers** are special objects containing properties that are passed around as a context. Among the default plugins, the **Commander** and **Bridge** plugins use them, and the **Commands** and **Middleware** components will be passed a **Container** as an argument, where they can modify and add properties to the container.

A default unmodified container will contain:
* `msg` - A message object
* `client` - The client instance

Optionally, it may also contain some of the built-in plugins:
* `commands` - A **Commander** instance
* `modules` - A **Router** instance
* `middleware` - A **Bridge** instance