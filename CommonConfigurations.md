# All available configuration options

```yaml
namespace: your.namespace.to.register
name: yourappname
database:
  driver: mysql
  protocol: tcp
  host: hostname
  port: 3306
  database: database to use
  username: username to use
  password: password to use
  options: options to use ('parseTime=true' is required without the quotes)
  maxConnections: 5 <- tune to your liking, shouldn't need TOO many concurrent connections but ymmv
bot:
  botToken: You'r bot token here, do not prepend Bot... we'll do that for you
  authSrvNamespace: namespace that the auth-srv instance lives in
  discordServerId: https://support.discordapp.com/hc/en-us/articles/206346498-Where-can-I-find-my-server-ID-
oauth:
  clientId: client_id
  clientSecret: client_secret
  callBackUrl: callback_url
net:
  listenHost: localhost
  listenPort: 80
serviceNames:
  authSrv: auth-srv
discord:
  inviteUrl: url to be used for invitations
registry:
  hostname: localhost
  port: 8500
  registerTtl: 20
  registerInterval: 20
inputs:
  - slack
  - discord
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

I'm not going to go into detail about the common configurations as each service may interpret them differently or, in fact, present you with their own configuration options.

## Required configuration options

```yaml
namespace: your.namespace.to.register
name: yourappname
registry:
  hostname: localhost
  port: 8500
```

Unless otherwise specified by a specific service, these options are globally required.  They mean the following.

### namespace

Each service should live in the same namespace.  They use this to find other services that they know by name (they don't attempt to change the namespace of their dependencies)

### name

Be creative, this is whatever you want to call this service inside the above namespace.

### registry

Where the central registry lives that these services will register themselves with and use to find other services

#### hostname

The dns name or ip address of the registry

#### port

The port on which the registry is listening for registrations or queries.