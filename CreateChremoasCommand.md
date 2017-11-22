# Walk through of building a command

In this walk through I'll attempt to point out the relevant bits of creating a command that Chremoas can find on your network and execute for your users.

First, a couple of things that you'll need:

1. A running instance of [consul](https://consul.io/)
    1. This is our chosen service registration platform and will be how Chremoas auto discovers your bot command
2. A running instance of [Chremoas](ChremoasConfiguration)
    1. Familiarize yourself with the configuration options available, specifically [this](https://github.com/abaeve/architecture/wiki/ChremoasConfiguration#namespace) option
3. A Discord or Slack playground.

Steps to get started:

1. Fire up consul

Consul should at least be started up in dev mode `consul agent -dev`.  This makes it simple, just make sure the latest release is in your path and execute it with those arguments.  Now... forget that it's actually running because we don't need it for anything else :P.

2. Fire up an instance of Chremoas

Hopefully you've gotten used to what options are available and have at least put a yaml together...  If not, here's one you can use.

```yaml
namespace: your.namespace.command
name: chremoas
inputs:
  - discord
registry:
  registerTtl: 20
  registerInterval: 20
chat:
  discord:
    token: Bot 123456
    prefix: "!"
```

Now call Chremoas `chremoas --configuration_file=/path/to/your/yaml`.  It will then interrogate consul for services that are running that have registered themselves inside the `your.namespace.command` namespace and see if they implement a CommandHandler interface:

```golang
type CommandHandler interface {
	Help(context.Context, *HelpRequest, *HelpResponse) error
	Exec(context.Context, *ExecRequest, *ExecResponse) error
}
```

# The ground work is laid, write your bot command

For the rest of this doc I'm going to refer to the command being written as: `your.namespace.command.sample`.  Or, for short (and how Chremoas will see it) we'll call it `sample`.

The first thing you need is an implementation of the above CommandHandler interface.  Communication from Chremoas to your bot command happen through the 2 main variables in the method args above.

The help command (called when `!help` is sent in a channel).  Write your implementation to modify the `HelpResponse` and then return nil.  Something along these lines:

```golang
// Help returns the command usage
func (c *Command) Help(ctx context.Context, req *proto.HelpRequest, rsp *proto.HelpResponse) error {
	// Usage should include the name of the command
	rsp.Usage = c.name
	rsp.Description = "Describe what your command does"
	return nil
}
```

The Exec command is when the command is actually called.  Someone typed `!sample` and Chremoas is now communicating to your command by executing Exec remotely.  Chremoas will give you 2 things inside the `ExecRequest` object instance.  These two things are the Sender and Args.  The sender is a `:` delimited string with `channel`:`userId` in it.  Args is an array of the strings that make up the full message that the user sent.

If the user typed `!sample how are you today` then you would get an ExecRequest request similar to:

```json
{
    "sender": "channel:userId",
    "args": ["how","are","you","today"]
}
```

Process this how you want keeping in mind that returning an error is really reserved for super serious issue's.  Return your result to Chremoas by setting the `ExecResponse.Result` byte array to whatever it should say.

Something similar to
```golang
sender := strings.Split(req.Sender, ":")
rsp.Result = []byte("<@" + sender[1] + ">, :octagonal_sign: I did not understand your command.")
```

# Registering your command handler

You register the command handler implementation with the micro service that you built or was built for you (if you're using the configuration helpers from the [services-common Micro helper](https://github.com/abaeve/services-common/blob/master/config/micro.go).

Import the Chremoas protobuf generated code:

```golang
import proto "github.com/abaeve/chremoas/proto"
```

Register your command handler

```golang
proto.RegisterCommandHandler(service.Server(),<an instance of your command handler here>)
```