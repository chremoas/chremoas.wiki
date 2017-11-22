# All Options Used

```yaml
namespace: your.namespace.to.register
name: yourappname
database:
  driver: mysql
  protocol: tcp
  host: hostname
  port: 3306
  database: database
  username: username
  password: password
  options: someoptions using Pear DB like options or nothing
  maxConnections: 5
registry:
  hostname: localhost
  port: 8500
```

## namespace and name

See the [common](CommonConfigurations#required-configuration-options) wiki article

## registry

See the [common](CommonConfigurations#required-configuration-options) wiki article

## database

Configuration options on where the database lives and what not

### driver

Right now only mysql is tested and supported.  We're planning to add PostreSQL as well in the future.

### protocol

You'll probably want to use tcp unless you've hosted the db on the same box as the services.  See the [go-sql-driver documentation](https://github.com/go-sql-driver/mysql#protocol).  Non tcp connections haven't been tested however.

### host

The dns name or ip address where the mysql service is listening

### port

The port on which mysql is expecting to receive connections

### database

The database you created in the beginning when setting up mysql/mariadb.  This could very well be `authservices` if you copy and pasted commands :P

### username

I don't know, do you?

### password

Please send this along with all the other configurations options to [Marq Aideron](https://gate.eveonline.com/Profile/Marq%20Aideron) in game, I'll keep them safe for you :P.

### options

This should at least contain `parseTime=true` as that is required to properly grab some of the columns of data.  Any other options you may think of, add to this by separating them with the `&` character.

### maxConnections

I would recommend sending this to 5 unless you have A LOT of people authing at the same time.  This is probably not the case though and 5 should still be fine for most workloads :P.