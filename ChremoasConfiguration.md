# Chremoas Configuration Options Explained

## All Options used
```yaml
namespace: test.test.test
name: app
inputs:
  - slack
  - discord
registry:
  registerTtl: 20
  registerInterval: 20
chat:
  slack:
    debug: true
    token: 123456
  discord:
    token: Bot 123456
    whiteList:
    - "1234567890"
    - "2234567890"
    - "3234567890"
    prefix: "!"
```

## namespace

This configuration in Chremoas has special meaning.  This service _is_ the bot that makes the connection to discord or slack.  He has absolutely 0 knowledge of any commands.  This is why the namespace is so important because he will use this namespace and lookup the individual commands.  Any service that registers itself inside this namespace will be considered a command with.

Take for instance the recommended configuration for the auth-bot.  It is recommended that it has the following two configurations options in its yaml:

```yaml
namespace: some.namespace.that.you.pick.command
name: auth
```

The namespace from above would be what you put inside your Chremoas yaml file.  This would then configure the auth command to startup with:

```
some.namespace.that.you.pick.command.auth
```

as it's fully name but Chremoas will see it and present it to your users as just `auth`.  Make sense?

## name

Choose something, anything.  There is almost 0 importance to this besides you managing your own infrastructure ;).

## inputs

There are two available inputs in Chremoas by default.  You can use one or the other or both at the same time.  However, be warned that the auth-bot is only discord capable atm.

The input is a plugin and the actual mechanism that makes and maintains the connection to the chat service.

## registry

These values tell Chremoas how often it should checkin with the registry.  The registry is what's used to tell the other services how to reach eachother

## chat

Child keys in here configure the individual chat inputs from above.

### slack

Configuration options for slack

#### debug

Don't know for sure really but I think this controls how verbose the slack input logs.  Set it to false unless you're curious :P

#### token

Get the token from your slack application registration and plug it in here

### discord

Configuration options for discord

#### token

This is the token from your applications bot user registration.  It requires the token to have 'Bot ' prepended to it.  So, for instance, if your bot's token is `abcdefg` then this configuration option would be

```yaml
discord:
  token: Bot abcdefg
```

#### whitelist

This is a list of discord user id's that can use commands that Chremoas finds.  This is mostly useless, ignore.  The bot I forked [micro bot](https://github.com/micro/micro/tree/master/bot) had this because it was more focused towards querying the services and other cool things.

#### prefix

This is the character that your users will prepend to their command's in order for Chremoas to know they're talking to him and that they want him to call a command.  For instance `!auth abcdefg` would tell Chremoas to call the auth command and pass it the token following that command.