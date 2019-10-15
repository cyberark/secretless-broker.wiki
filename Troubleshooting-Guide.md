**Note:** devs work to maintain the following pages with up-to-date content as much as possible. If you are a Secretless user, your best bet for current info is to read the [Secretless docs](https://docs.secretless.io). The content below may be up-to-date with the code on master, or it may be lagging slightly behind. The documentation will always have up-to-date content for the latest stable release.

# Table of Contents
- [Configuration Problems](#troubleshooting-configuration-problems)
  - [General Configuration Problems](#general-configuration-problems)
  - [File Configuration Manager Problems](#file-configuration-manager-problems)
  - [Kubernetes Configuration CRD Problems](#kubernetes-configuration-crd-problems)
- [Connector Problems](#troubleshooting-connector-problems)
  - [General Connector Problems](#general-connector-problems)
  - [PostgreSQL Connector Problems](#postgresql-connector-problems)
  - [MySQL Connector Problems](#mysql-connector-problems)
- [Credential Provider Problems](#troubleshooting-credential-provider-problems)
  - [Conjur Provider Problems](#conjur-provider-problems)
  - [Kubernetes Secrets Provider Problems](#kubernetes-secrets-provider-problems)

# Introduction
In each of the troubleshooting scenarios below, we describe the symptoms of the problem, the known causes, and
strategies for resolution. Diagnosing the problem often requires looking at the client logs or at the Secretless
logs. If you are running Secretless in a container, you access the logs the same way you access any container logs -
by running `docker logs [container ID]` if you are running locally, or using `kubectl logs` if you are running in
a Kubernetes-based environment.

# Troubleshooting Configuration Problems

## General Configuration Problems

### Using a Secretless version that doesn't support v2 config
#### Symptoms
- You see an error in your Secretless logs that looks something like:
   ```
   2019/07/01 12:42:28 Trying to load configuration file: /etc/secretless/secretless.yml
   2019/07/01 12:42:28 Failed to initialize configuration manager 'configfile': Unable to parse configuration: 'yaml: unmarshal errors:
     line 1: field version not found in type config.Config
     line 3: field services not found in type config.Config'
   ```

#### Known Causes
If you are using a v2 config file with an older version of Secretless, you will see an error and Secretless will be unable to start with your config.

#### Resolution
You can update your deployment to use a version of Secretless with version greater than or equal to v0.8.0 and redeploy your application.

### Configuration not specified and no configuration file found in expected locations
#### Symptoms
-  In the Secretless logs, you can see that it attempts to find the configuration file
   but is unsuccessful, and the process dies on `Failed to initialize configuration manager`
   ```
   2019/05/28 12:38:48 Secretless starting up...
   2019/05/28 12:38:48 Loading internal plugins...
   2019/05/28 12:38:48 - ConfigurationManagers: [configfile k8s/crd]
   2019/05/28 12:38:48 - ConnectionManagers: []
   2019/05/28 12:38:48 - Providers: [keychain kubernetes literal vault aws conjur env file]
   2019/05/28 12:38:48 - Handlers: [http/conjur mysql pg ssh sshagent http/aws http/basic_auth]
   2019/05/28 12:38:48 - Listeners: [ssh-agent http mysql pg ssh]
   2019/05/28 12:38:48 Completed loading internal plugins.
   2019/05/28 12:38:48 Loading external library plugins...
   2019/05/28 12:38:48 open /usr/local/lib/secretless: no such file or directory
   2019/05/28 12:38:48 Registering shutdown signal listeners...
   2019/05/28 12:38:48 Initializing configuration manager 'configfile'...
   2019/05/28 12:38:48 Trying to load ./secretless.yml...
   2019/05/28 12:38:48 WARN: Could not load ./secretless.yml. Skipping...
   2019/05/28 12:38:48 Trying to load /Users/srdjan/.secretless.yml...
   2019/05/28 12:38:48 WARN: Could not load /Users/srdjan/.secretless.yml. Skipping...
   2019/05/28 12:38:48 Trying to load /etc/secretless.yml...
   2019/05/28 12:38:48 WARN: Could not load /etc/secretless.yml. Skipping...
   2019/05/28 12:38:48 Failed to initialize configuration manager 'configfile': ERROR: Unable to locate any working configuration files
   ```

#### Known Causes
No configuration file was provided in an expected location accessible to the Secretless
process, and no alternative configuration mechanism was specified.

#### Resolution
Ensure that you have a readable and valid configuration in one of these paths:
- `./secretless.yml`
- `$HOME/.secretless.yml`
- `/etc/secretless.yml`


### Configuration data in wrong format
#### Symptoms
- You see an error in your Secretless logs that looks something like:
  ```
  2019/05/28 12:41:01 Secretless starting up...
  2019/05/28 12:41:01 WARN: Config file and config manager specified - forcing 'configfile' configuration manager!
  2019/05/28 12:41:01 Loading internal plugins...
  2019/05/28 12:41:01 - ConfigurationManagers: [configfile k8s/crd]
  2019/05/28 12:41:01 - ConnectionManagers: []
  2019/05/28 12:41:01 - Providers: [kubernetes literal vault aws conjur env file keychain]
  2019/05/28 12:41:01 - Handlers: [sshagent http/aws http/basic_auth http/conjur mysql pg ssh]
  2019/05/28 12:41:01 - Listeners: [ssh-agent http mysql pg ssh]
  2019/05/28 12:41:01 Completed loading internal plugins.
  2019/05/28 12:41:01 Loading external library plugins...
  2019/05/28 12:41:01 open /usr/local/lib/secretless: no such file or directory
  2019/05/28 12:41:01 Registering shutdown signal listeners...
  2019/05/28 12:41:01 Initializing configuration manager 'configfile'...
  2019/05/28 12:41:01 Trying to load configuration file: README.md
  2019/05/28 12:41:01 Failed to initialize configuration manager 'configfile': Unable to parse configuration: 'yaml: unmarshal errors:
  line 1: cannot unmarshal !!seq into config.Config'
  ```

#### Known Causes
The configuration you've provided to Secretless is in an unexpected format.

#### Resolution
Ensure that you have a valid configuration in the provided path that was passed to Secretless Broker (`-f <path>` parameter). Log output should indicate what location the broker is trying to read.


## File Configuration Manager Problems

###  Configuration specified but file not found
#### Symptoms
- You see an error in your Secretless logs that looks something like:
  ```
  2019/05/28 12:40:44 Secretless starting up...
  2019/05/28 12:40:44 WARN: Config file and config manager specified - forcing 'configfile' configuration manager!
  2019/05/28 12:40:44 Loading internal plugins...
  2019/05/28 12:40:44 - ConfigurationManagers: [configfile k8s/crd]
  2019/05/28 12:40:44 - ConnectionManagers: []
  2019/05/28 12:40:44 - Providers: [file keychain kubernetes literal vault aws conjur env]
  2019/05/28 12:40:44 - Handlers: [ssh sshagent http/aws http/basic_auth http/conjur mysql pg]
  2019/05/28 12:40:44 - Listeners: [http mysql pg ssh ssh-agent]
  2019/05/28 12:40:44 Completed loading internal plugins.
  2019/05/28 12:40:44 Loading external library plugins...
  2019/05/28 12:40:44 open /usr/local/lib/secretless: no such file or directory
  2019/05/28 12:40:44 Registering shutdown signal listeners...
  2019/05/28 12:40:44 Initializing configuration manager 'configfile'...
  2019/05/28 12:40:44 Trying to load configuration file: notthere.yml
  2019/05/28 12:40:44 Failed to initialize configuration manager 'configfile': Error reading config file 'notthere.yml': 'open notthere.yml: no such file or directory'
  ```

#### Known Causes
Your configuration file is missing, is located at an unexpected path, or is unreadable by the Secretless process. Alternatively, you may have
intended to provide an alternate file location or configuration source, but did not specify to the Secretless process using command line flags.

#### Resolution
Ensure that you have a readable and valid configuration in the provided path that was passed to secretless broker (`-f <path>` parameter). Log output should indicate what location the broker is trying to read.


## Kubernetes Configuration CRD Problems

### Missing custom resource (CR)
#### Symptoms
- You see an error in your Secretless logs that looks something like:
  ```
  2019/05/28 12:41:50 Secretless starting up...
  2019/05/28 12:41:50 Loading internal plugins...
  2019/05/28 12:41:50 - ConfigurationManagers: [configfile k8s/crd]
  2019/05/28 12:41:50 - ConnectionManagers: []
  2019/05/28 12:41:50 - Providers: [aws conjur env file keychain kubernetes literal vault]
  2019/05/28 12:41:50 - Handlers: [pg ssh sshagent http/aws http/basic_auth http/conjur mysql]
  2019/05/28 12:41:50 - Listeners: [ssh ssh-agent http mysql pg]
  2019/05/28 12:41:50 Completed loading internal plugins.
  2019/05/28 12:41:50 Loading external library plugins...
  2019/05/28 12:41:50 open /usr/local/lib/secretless: no such file or directory
  2019/05/28 12:41:50 Registering shutdown signal listeners...
  2019/05/28 12:41:50 Initializing configuration manager 'k8s/crd'...
  2019/05/28 12:41:50 k8s/crd: Using home dir config...
  2019/05/28 12:41:50 k8s/crd: CRD was uccessfully added!
  2019/05/28 12:41:50 k8s/crd: Registering CRD watcher...
  2019/05/28 12:41:50 k8s/crd: Using home dir config...
  2019/05/28 12:41:50 Configuration manager 'k8s/crd' initialized (configSpec: 'cr_name').
  2019/05/28 12:41:50 Initializing connection managers...
  2019/05/28 12:41:50 Initialization of plugins done.
  2019/05/28 12:41:50 Initializing the proxy...
  2019/05/28 12:41:50 Initializing health check on :5335...
  2019/05/28 12:41:50 Initialization of health check done. You can access the endpoint at `/live` and `/ready`.
  2019/05/28 12:41:50 Waiting for valid configuration to be provided...
  ```

#### Known Causes
Your configuration CRD is not accessible to Secretless or is not avaiilable under the expected name.

#### Resolution
- Ensure that you have a Secretless CRD defined and accessible in the same namespace as the Secretless broker (kubectl get crd configurations.secretless.io).
- Ensure that the name provided as the custom resource (CR) name matches the one defined in Kubernetes.

Note: Secretless broker will wait until a readable configuration matching the exact name is available and readable.


### Custom resource (CR) configuration is not valid
#### Symptoms
- You see an error in your Secretless logs that looks something like:
  ```
  2019/05/28 12:43:29 Secretless starting up...
  2019/05/28 12:43:29 Loading internal plugins...
  2019/05/28 12:43:29 - ConfigurationManagers: [configfile k8s/crd]
  2019/05/28 12:43:29 - ConnectionManagers: []
  2019/05/28 12:43:29 - Providers: [aws conjur env file keychain kubernetes literal vault]
  2019/05/28 12:43:29 - Handlers: [ssh sshagent http/aws http/basic_auth http/conjur mysql pg]
  2019/05/28 12:43:29 - Listeners: [ssh ssh-agent http mysql pg]
  2019/05/28 12:43:29 Completed loading internal plugins.
  2019/05/28 12:43:29 Loading external library plugins...
  2019/05/28 12:43:29 open /usr/local/lib/secretless: no such file or directory
  2019/05/28 12:43:29 Registering shutdown signal listeners...
  2019/05/28 12:43:29 Initializing configuration manager 'k8s/crd'...
  2019/05/28 12:43:29 k8s/crd: Using home dir config...
  2019/05/28 12:43:29 k8s/crd: Registering CRD watcher...
  2019/05/28 12:43:29 k8s/crd: Using home dir config...
  2019/05/28 12:43:29 Configuration manager 'k8s/crd' initialized (configSpec: 'cr_name').
  2019/05/28 12:43:29 Initializing connection managers...
  2019/05/28 12:43:29 Initialization of plugins done.
  2019/05/28 12:43:29 Initializing the proxy...
  2019/05/28 12:43:29 Initializing health check on :5335...
  2019/05/28 12:43:29 Initialization of health check done. You can access the endpoint at `/live` and `/ready`.
  2019/05/28 12:43:29 Waiting for valid configuration to be provided...
  2019/05/28 12:43:29 k8s/crd: Add configuration event
  2019/05/28 12:43:29 cr_name
  2019/05/28 12:43:29 k8s/crd: WARN: New CRD could not be turned into a config.Config!
  ```

#### Known Causes
The configuration you've provided to Secretless is in an unexpected format.

#### Resolution
Ensure that the custom resource (CR)definition provided to Secretless broker is a valid configuration. You can use `kubectl get configurations.secretless.io <name> --output=yaml` to see what the current CR looks like to ensure validity.

# Troubleshooting Connector Problems

## General Connector Problems

### Socket/port in use
#### Symptoms
- You see an error in your Secretless logs that looks something like:
  ```
  2019/05/28 20:59:57 Secretless starting up...
  2019/05/28 20:59:57 WARN: Config file and config manager specified - forcing 'configfile' configuration manager!
  2019/05/28 20:59:57 Loading internal plugins...
  2019/05/28 20:59:57 - ConfigurationManagers: [configfile k8s/crd]
  2019/05/28 20:59:57 - ConnectionManagers: []
  2019/05/28 20:59:57 - Providers: [literal vault aws conjur env file keychain kubernetes]
  2019/05/28 20:59:57 - Handlers: [http/conjur mysql pg ssh sshagent http/aws http/basic_auth]
  2019/05/28 20:59:57 - Listeners: [http mysql pg ssh ssh-agent]
  2019/05/28 20:59:57 Completed loading internal plugins.
  2019/05/28 20:59:57 Loading external library plugins...
  2019/05/28 20:59:57 Registering shutdown signal listeners...
  2019/05/28 20:59:57 Initializing configuration manager 'configfile'...
  2019/05/28 20:59:57 Trying to load configuration file: /secretless/test/pg_handler/fixtures/secretless.yml
  2019/05/28 20:59:58 Configuration manager 'configfile' initialized (configSpec: '/secretless/test/pg_handler/fixtures/secretless.yml').
  2019/05/28 20:59:58 Initializing connection managers...
  2019/05/28 20:59:58 Initialization of plugins done.
  2019/05/28 20:59:58 Initializing the proxy...
  2019/05/28 20:59:58 Configuration manager 'configfile' provided new configuration...
  2019/05/28 20:59:58 Reloading...
  2019/05/28 20:59:58 ----------------------------
  2019/05/28 20:59:58 Registering reload signal listeners...
  2019/05/28 20:59:58 Initializing health check on :5335...
  2019/05/28 20:59:58 Initialization of health check done. You can access the endpoint at `/live` and `/ready`.
  2019/05/28 20:59:58 Starting all listeners and handlers...
  2019/05/28 20:59:58 listen unix /sock/mysql.sock: bind: address already in use
  exit status 1
  ```

#### Known Causes
Secretless is unable to configure itself to listen on a socket in its configuration because that socket is
already in use by some other process.

#### Resolution
Ensure that the noted socket file or port is not in use already by another program


### Unable to open socket/port
#### Symptoms
- You see an error in your Secretless logs that looks something like:
  ```
  2019/05/28 16:06:10 Secretless starting up...
  2019/05/28 16:06:10 WARN: Config file and config manager specified - forcing 'configfile' configuration manager!
  2019/05/28 16:06:10 Loading internal plugins...
  2019/05/28 16:06:10 - ConfigurationManagers: [k8s/crd configfile]
  2019/05/28 16:06:10 - ConnectionManagers: []
  2019/05/28 16:06:10 - Providers: [kubernetes literal vault aws conjur env file keychain]
  2019/05/28 16:06:10 - Handlers: [http/aws http/basic_auth http/conjur mysql pg ssh sshagent]
  2019/05/28 16:06:10 - Listeners: [http mysql pg ssh ssh-agent]
  2019/05/28 16:06:10 Completed loading internal plugins.
  2019/05/28 16:06:10 Loading external library plugins...
  2019/05/28 16:06:10 open /usr/local/lib/secretless: no such file or directory
  2019/05/28 16:06:10 Registering shutdown signal listeners...
  2019/05/28 16:06:10 Initializing configuration manager 'configfile'...
  2019/05/28 16:06:10 Trying to load configuration file: moo.yml
  2019/05/28 16:06:10 Configuration manager 'configfile' initialized (configSpec: 'moo.yml').
  2019/05/28 16:06:10 Initializing connection managers...
  2019/05/28 16:06:10 Configuration manager 'configfile' provided new configuration...
  2019/05/28 16:06:10 Reloading...
  2019/05/28 16:06:10 Initialization of plugins done.
  2019/05/28 16:06:10 Initializing the proxy...
  2019/05/28 16:06:10 ----------------------------
  2019/05/28 16:06:10 Registering reload signal listeners...
  2019/05/28 16:06:10 Initializing health check on :5335...
  2019/05/28 16:06:10 Initialization of health check done. You can access the endpoint at `/live` and `/ready`.
  2019/05/28 16:06:10 Starting all listeners and handlers...
  2019/05/28 16:06:10 listen tcp 0.0.0.0:1: bind: permission denied
  ```

#### Known Causes
Secretless attempted to open the socket specified in its configuration, but was unable to.

#### Resolution
- Ensure that the user has sufficient permissions to create files (if using socket files) and permissions to open ports (if using TCP ports). You must have root privileges on \*nix platforms to open ports lower than 1024.
- Ensure that listening address and port combinations are valid in the configuration


### Unreachable backend server
#### Symptoms
- You see an error in your Secretless logs that looks something like:
  ```
  2019/05/29 12:32:45 Secretless starting up...
  2019/05/29 12:32:45 Loading internal plugins...
  2019/05/29 12:32:45 - ConfigurationManagers: [configfile k8s/crd]
  2019/05/29 12:32:45 - ConnectionManagers: []
  2019/05/29 12:32:45 - Providers: [literal vault aws conjur env file keychain kubernetes]
  2019/05/29 12:32:45 - Handlers: [http/basic_auth http/conjur mysql pg ssh sshagent http/aws]
  2019/05/29 12:32:45 - Listeners: [pg ssh ssh-agent http mysql]
  2019/05/29 12:32:45 Completed loading internal plugins.
  2019/05/29 12:32:45 Loading external library plugins...
  2019/05/29 12:32:45 open /usr/local/lib/secretless: no such file or directory
  2019/05/29 12:32:45 Registering shutdown signal listeners...
  2019/05/29 12:32:45 Initializing configuration manager 'configfile'...
  2019/05/29 12:32:45 Trying to load ./secretless.yml...
  2019/05/29 12:32:45 Configuration file ./secretless.yml loaded
  2019/05/29 12:32:45 Configuration manager 'configfile' initialized (configSpec: '').
  2019/05/29 12:32:45 Initializing connection managers...
  2019/05/29 12:32:45 Configuration manager 'configfile' provided new configuration...
  2019/05/29 12:32:45 Reloading...
  2019/05/29 12:32:45 Initialization of plugins done.
  2019/05/29 12:32:45 Initializing the proxy...
  2019/05/29 12:32:45 ----------------------------
  2019/05/29 12:32:45 Registering reload signal listeners...
  2019/05/29 12:32:45 Initializing health check on :5335...
  2019/05/29 12:32:45 Initialization of health check done. You can access the endpoint at `/live` and `/ready`.
  2019/05/29 12:32:45 Starting all listeners and handlers...
  2019/05/29 12:32:45 pg listener 'pg_listener' listening at: [::]:5555
  2019/05/29 12:32:45 Shutting down 'pg' listener...
  2019/05/29 12:32:45 Shutting down listener's handlers...
  2019/05/29 12:32:45 Starting all listeners and handlers...
  2019/05/29 12:32:45 pg listener 'pg_listener' listening at: [::]:5555
  2019/05/29 12:32:52 Handling connection &{{0xc000285680}}
  2019/05/29 12:32:52 h.Client version : 196608, (SSL mode: false)
  2019/05/29 12:32:52 Instantiating provider 'literal'
  2019/05/29 12:32:52 pg_handler backend connection parameters: [sslmode address username password]
  ```
- Sample PostgreSQL client log output messages:
  ```
  psql: FATAL:  dial tcp 127.0.0.1:5436: connect: connection refused
  ```
  ```
  psql: FATAL:  dial tcp: missing address
  ```
- Sample MySQL client log output messages:
  ```
  ERROR: MySQL Error 2000 (HY000): #HY000dial tcp: lookup localhosts: no such host
  ```
  ```
  ERROR: MySQL Error 2000 (HY000): #HY000dial tcp 127.0.0.1:5433: connect: connection refused
  ```

#### Known Causes
The target service is unreachable at the expected location.

#### Resolution
- Ensure that `host` and `port` fields in Secretless configuration point to a reachable server by connecting directly to it
- Ensure that Secretless outgoing connections are not blocked


## PostgreSQL Connector Problems

### Bad/incompatible PostgreSQL client settings
#### Symptoms
- You see an error in your Secretless logs that looks something like:
  ```
  2019/05/29 12:16:46 Secretless starting up...
  2019/05/29 12:16:46 WARN: Config file and config manager specified - forcing 'configfile' configuration manager!
  2019/05/29 12:16:46 Loading internal plugins...
  2019/05/29 12:16:46 - ConfigurationManagers: [configfile k8s/crd]
  2019/05/29 12:16:46 - ConnectionManagers: []
  2019/05/29 12:16:46 - Providers: [file keychain kubernetes literal vault aws conjur env]
  2019/05/29 12:16:46 - Handlers: [http/aws http/basic_auth http/conjur mysql pg ssh sshagent]
  2019/05/29 12:16:46 - Listeners: [ssh-agent http mysql pg ssh]
  2019/05/29 12:16:46 Completed loading internal plugins.
  2019/05/29 12:16:46 Loading external library plugins...
  2019/05/29 12:16:46 open /usr/local/lib/secretless: no such file or directory
  2019/05/29 12:16:46 Registering shutdown signal listeners...
  2019/05/29 12:16:46 Initializing configuration manager 'configfile'...
  2019/05/29 12:16:46 Trying to load configuration file: test/pg_handler/fixtures/secretless.yml
  2019/05/29 12:16:46 Configuration manager 'configfile' initialized (configSpec: 'test/pg_handler/fixtures/secretless.yml').
  2019/05/29 12:16:46 Initializing connection managers...
  2019/05/29 12:16:46 Configuration manager 'configfile' provided new configuration...
  2019/05/29 12:16:46 Reloading...
  2019/05/29 12:16:46 Initialization of plugins done.
  2019/05/29 12:16:46 Initializing the proxy...
  2019/05/29 12:16:46 Initializing health check on :5335...
  2019/05/29 12:16:46 ----------------------------
  2019/05/29 12:16:46 Registering reload signal listeners...
  2019/05/29 12:16:46 Initialization of health check done. You can access the endpoint at `/live` and `/ready`.
  2019/05/29 12:16:46 Starting all listeners and handlers...
  2019/05/29 12:16:46 pg listener 'pg_listener' listening at: [::]:5555
  2019/05/29 12:16:46 Shutting down 'pg' listener...
  2019/05/29 12:16:46 Shutting down listener's handlers...
  2019/05/29 12:16:46 Starting all listeners and handlers...
  2019/05/29 12:16:46 WARN: Failed to accept incoming pg connection: %!(EXTRA *net.OpError=accept tcp [::]:5555: use of closed network connection)
  2019/05/29 12:16:46 pg listener 'pg_listener' listening at: [::]:5555
  2019/05/29 12:16:59 Handling connection &{{0xc0003d0080}}
  2019/05/29 12:16:59 h.Client version : 80877103, (SSL mode: true)
  ```
- Sample client log output messages:
  ```
  psql: FATAL:  SSL not supported
  ```

#### Known Causes
Generally you see an error like this if you attempt to open the client to Secretless connection without disabling SSL.

#### Resolution
PG connections to Secretless from the client _must_ have `sslmode` set to disabled (e.g. `psql "host=pg-host port=5555 sslmode=disable dbname=postgres"`). Ensure that `sslmode` is set to connect in this manner.


### Incompatible PostgreSQL server settings
#### Symptoms
- You see an error in your Secretless logs that looks something like:
  ```
  2019/05/29 12:46:58 Secretless starting up...                                                                                                                                                                                 
  2019/05/29 12:46:58 Loading internal plugins...
  2019/05/29 12:46:58 - ConfigurationManagers: [configfile k8s/crd]
  2019/05/29 12:46:58 - ConnectionManagers: []
  2019/05/29 12:46:58 - Providers: [aws conjur env file keychain kubernetes literal vault]
  2019/05/29 12:46:58 - Handlers: [http/basic_auth http/conjur mysql pg ssh sshagent http/aws]
  2019/05/29 12:46:58 - Listeners: [mysql pg ssh ssh-agent http]
  2019/05/29 12:46:58 Completed loading internal plugins.
  2019/05/29 12:46:58 Loading external library plugins...
  2019/05/29 12:46:58 open /usr/local/lib/secretless: no such file or directory
  2019/05/29 12:46:58 Registering shutdown signal listeners...
  2019/05/29 12:46:58 Initializing configuration manager 'configfile'...
  2019/05/29 12:46:58 Trying to load ./secretless.yml...                                                                                                                                                                                
  2019/05/29 12:46:58 Configuration file ./secretless.yml loaded
  2019/05/29 12:46:58 Configuration manager 'configfile' initialized (configSpec: '?watch=true').
  2019/05/29 12:46:58 Initializing connection managers...
  2019/05/29 12:46:58 Configuration manager 'configfile' provided new configuration...
  2019/05/29 12:46:58 Reloading...
  2019/05/29 12:46:58 Initialization of plugins done.
  2019/05/29 12:46:58 Initializing the proxy...
  2019/05/29 12:46:58 Initializing health check on :5335...
  2019/05/29 12:46:58 ----------------------------
  2019/05/29 12:46:58 Initialization of health check done. You can access the endpoint at `/live` and `/ready`.
  2019/05/29 12:46:58 Attaching filesystem notifier onto ./secretless.yml
  2019/05/29 12:46:58 Starting all listeners and handlers...
  2019/05/29 12:46:58 Registering reload signal listeners...
  2019/05/29 12:46:58 pg listener 'pg_listener' listening at: [::]:5555
  2019/05/29 12:46:58 Shutting down 'pg' listener...
  2019/05/29 12:46:58 Shutting down listener's handlers...
  2019/05/29 12:46:58 Starting all listeners and handlers...                                                                                                                                                                            
  2019/05/29 12:46:58 WARN: Failed to accept incoming pg connection: %!(EXTRA *net.OpError=accept tcp [::]:5555: use of closed network connection)                                                                                      
  2019/05/29 12:46:58 pg listener 'pg_listener' listening at: [::]:5555
  2019/05/29 12:47:03 Handling connection &{{0xc0003dc000}}
  2019/05/29 12:47:03 h.Client version : 196608, (SSL mode: false)
  2019/05/29 12:47:03 Instantiating provider 'literal'
  2019/05/29 12:47:03 pg_handler backend connection parameters: [username password sslmode address]
  2019/05/29 12:47:03 Sending startup message
  ```
- Sample client log output messages:
  ```
  psql: FATAL:  the backend does not allow SSL connections
  ```

#### Known Causes
These errors can occur when the PostgreSQL server is unreachable at the configured host/port or when its configuration
is incompatible with the configuration you provided the client and/or Secretless.

#### Resolution
- Ensure that the backend details for PG in the Secretless configuration match the connection details for your database.
- Attempt to connect directly to your database using the credentials to ensure that the backend is working properly.


### Bad PostgreSQL authentication details
#### Symptoms
- You see an error in your Secretless logs that looks something like:
  ```
  2019/05/29 12:53:25 Secretless starting up...
  2019/05/29 12:53:25 Loading internal plugins...
  2019/05/29 12:53:25 - ConfigurationManagers: [configfile k8s/crd]
  2019/05/29 12:53:25 - ConnectionManagers: []
  2019/05/29 12:53:25 - Providers: [literal vault aws conjur env file keychain kubernetes]
  2019/05/29 12:53:25 - Handlers: [http/basic_auth http/conjur mysql pg ssh sshagent http/aws]
  2019/05/29 12:53:25 - Listeners: [ssh ssh-agent http mysql pg]
  2019/05/29 12:53:25 Completed loading internal plugins.
  2019/05/29 12:53:25 Loading external library plugins...
  2019/05/29 12:53:25 open /usr/local/lib/secretless: no such file or directory
  2019/05/29 12:53:25 Registering shutdown signal listeners...
  2019/05/29 12:53:25 Initializing configuration manager 'configfile'...
  2019/05/29 12:53:25 Trying to load ./secretless.yml...
  2019/05/29 12:53:25 Configuration file ./secretless.yml loaded
  2019/05/29 12:53:25 Configuration manager 'configfile' initialized (configSpec: '?watch=true').
  2019/05/29 12:53:25 Initializing connection managers...
  2019/05/29 12:53:25 Configuration manager 'configfile' provided new configuration...
  2019/05/29 12:53:25 Reloading...
  2019/05/29 12:53:25 Initialization of plugins done.
  2019/05/29 12:53:25 Initializing the proxy...
  2019/05/29 12:53:25 ----------------------------
  2019/05/29 12:53:25 Initializing health check on :5335...
  2019/05/29 12:53:25 Attaching filesystem notifier onto ./secretless.yml
  2019/05/29 12:53:25 Initialization of health check done. You can access the endpoint at `/live` and `/ready`.
  2019/05/29 12:53:25 Starting all listeners and handlers...
  2019/05/29 12:53:25 Registering reload signal listeners...
  2019/05/29 12:53:25 pg listener 'pg_listener' listening at: [::]:5555
  2019/05/29 12:53:25 Shutting down 'pg' listener...
  2019/05/29 12:53:25 Shutting down listener's handlers...
  2019/05/29 12:53:25 Starting all listeners and handlers...
  2019/05/29 12:53:25 pg listener 'pg_listener' listening at: [::]:5555
  2019/05/29 12:53:29 Handling connection &{{0xc000380400}}
  2019/05/29 12:53:29 h.Client version : 196608, (SSL mode: false)
  2019/05/29 12:53:29 Instantiating provider 'literal'
  2019/05/29 12:53:29 pg_handler backend connection parameters: [sslmode address username password]
  2019/05/29 12:53:29 Sending startup message
  2019/05/29 12:53:29 Authenticating to the backend
  ```
- Sample client log output messages
  ```
  psql: FATAL:  Expected 82 message type, got 69
  ```

#### Known Causes
This error can occur when you have provided Secretless with invalid credentials for the service in the configuration.

#### Resolution
- Ensure that authentication details for your connection to Secretless in the configuration are valid.
- Attempt to connect directly to the database using those connection details to ensure that they are correct.


### Unsupported PostgreSQL version
#### Symptoms
- You see an error in your Secretless logs that looks something like:
  ```
  2019/05/29 13:00:00 Secretless starting up...
  2019/05/29 13:00:00 Loading internal plugins...
  2019/05/29 13:00:00 - ConfigurationManagers: [configfile k8s/crd]
  2019/05/29 13:00:00 - ConnectionManagers: []
  2019/05/29 13:00:00 - Providers: [file keychain kubernetes literal vault aws conjur env]
  2019/05/29 13:00:00 - Handlers: [pg ssh sshagent http/aws http/basic_auth http/conjur mysql]
  2019/05/29 13:00:00 - Listeners: [ssh ssh-agent http mysql pg]
  2019/05/29 13:00:00 Completed loading internal plugins.
  2019/05/29 13:00:00 Loading external library plugins...
  2019/05/29 13:00:00 open /usr/local/lib/secretless: no such file or directory
  2019/05/29 13:00:00 Registering shutdown signal listeners...
  2019/05/29 13:00:00 Initializing configuration manager 'configfile'...
  2019/05/29 13:00:00 Trying to load ./secretless.yml...
  2019/05/29 13:00:00 Configuration file ./secretless.yml loaded
  2019/05/29 13:00:00 Configuration manager 'configfile' initialized (configSpec: '?watch=true').
  2019/05/29 13:00:00 Initializing connection managers...
  2019/05/29 13:00:00 Initialization of plugins done.
  2019/05/29 13:00:00 Initializing the proxy...
  2019/05/29 13:00:00 Initializing health check on :5335...
  2019/05/29 13:00:00 Configuration manager 'configfile' provided new configuration...
  2019/05/29 13:00:00 Reloading...
  2019/05/29 13:00:00 ----------------------------
  2019/05/29 13:00:00 Initialization of health check done. You can access the endpoint at `/live` and `/ready`.
  2019/05/29 13:00:00 Starting all listeners and handlers...
  2019/05/29 13:00:00 Attaching filesystem notifier onto ./secretless.yml
  2019/05/29 13:00:00 Registering reload signal listeners...
  2019/05/29 13:00:00 pg listener 'pg_listener' listening at: [::]:5555
  2019/05/29 13:00:00 Shutting down 'pg' listener...
  2019/05/29 13:00:00 Shutting down listener's handlers...
  2019/05/29 13:00:00 Starting all listeners and handlers...
  2019/05/29 13:00:00 pg listener 'pg_listener' listening at: [::]:5555
  ```
- Sample client log output messages
  ```
  psql: FATAL:  EOF 
  ```

#### Known Causes
You are using a version of PostgreSQL that is not currently supported by Secretless.

#### Resolution
Ensure that your backend is a supported version of Postgres by Secretless


### Missing or Invalid Port for PostgreSQL
#### Symptoms
- Your client displays an error because the port is not provided in the configuration:
  ```
  $ psql "host=localhost port=5432 sslmode=disable dbname=my_db"
  psql: FATAL:  dial tcp: address HOST: missing port in address
  ```

- Your client hangs as Secretless tries to connect. It eventually times out and displays
  an error because an invalid port was provided in the configuration:
  ```
  $ psql "host=localhost port=5432 sslmode=disable dbname=my_db"
  psql: FATAL:  dial tcp HOST:INVALID_PORT: connect: operation timed out
  ```

#### Known Causes
You have not provided a valid port to Secretless.

#### Resolution
Ensure that the address provided in the Secretless configuration is of the form `host:port` where `port` is nonempty and valid for the PostgreSQL server


## MySQL Connector Problems

### Bad/incompatible MySQL client settings
#### Symptoms
- You see an error in your Secretless logs that looks something like:
  ```
  2019/05/29 14:06:49 Secretless starting up...
  2019/05/29 14:06:49 Loading internal plugins...
  2019/05/29 14:06:49 - ConfigurationManagers: [configfile k8s/crd]
  2019/05/29 14:06:49 - ConnectionManagers: []
  2019/05/29 14:06:49 - Providers: [literal vault aws conjur env file keychain kubernetes]
  2019/05/29 14:06:49 - Handlers: [sshagent http/aws http/basic_auth http/conjur mysql pg ssh]
  2019/05/29 14:06:49 - Listeners: [ssh-agent http mysql pg ssh]
  2019/05/29 14:06:49 Completed loading internal plugins.
  2019/05/29 14:06:49 Loading external library plugins...
  2019/05/29 14:06:49 open /usr/local/lib/secretless: no such file or directory
  2019/05/29 14:06:49 Registering shutdown signal listeners...
  2019/05/29 14:06:49 Initializing configuration manager 'configfile'...
  2019/05/29 14:06:49 Trying to load ./secretless.yml...
  2019/05/29 14:06:49 Configuration file ./secretless.yml loaded
  2019/05/29 14:06:49 Configuration manager 'configfile' initialized (configSpec: '?watch=true').
  2019/05/29 14:06:49 Initializing connection managers...
  2019/05/29 14:06:49 Configuration manager 'configfile' provided new configuration...
  2019/05/29 14:06:49 Initialization of plugins done.
  2019/05/29 14:06:49 Initializing the proxy...
  2019/05/29 14:06:49 Initializing health check on :5335...
  2019/05/29 14:06:49 Initialization of health check done. You can access the endpoint at `/live` and `/ready`.
  2019/05/29 14:06:49 Waiting for valid configuration to be provided...
  2019/05/29 14:06:49 Reloading...
  2019/05/29 14:06:49 ----------------------------
  2019/05/29 14:06:49 Attaching filesystem notifier onto ./secretless.yml
  2019/05/29 14:06:49 Starting all listeners and handlers...
  2019/05/29 14:06:49 Registering reload signal listeners...
  2019/05/29 14:06:49 mysql listener 'mysql_listener' listening at: [::]:3307
  2019/05/29 14:07:07 Instantiating provider 'literal'
  ```
- Sample client log output messages
  ```
  ERROR: MySQL Error 2026 (HY000): SSL connection error: SSL is required but the server doesn't support it
  ```

#### Known Causes
Generally you see an error like this if you attempt to open the client to Secretless connection without disabling SSL.

#### Resolution
MySQL connections to Secretless from the client must have ssl-mode set to disabled (e.g. `mysql --ssl-mode=DISABLED ...`). Ensure that ssl-mode is set to connect in this manner.


### Incompatible MySQL server settings
#### Symptoms
- You see an error in your Secretless logs that looks something like:
  ```
  2019/05/29 14:11:04 Secretless starting up...
  2019/05/29 14:11:04 Loading internal plugins...
  2019/05/29 14:11:04 - ConfigurationManagers: [configfile k8s/crd]
  2019/05/29 14:11:04 - ConnectionManagers: []
  2019/05/29 14:11:04 - Providers: [file keychain kubernetes literal vault aws conjur env]
  2019/05/29 14:11:04 - Handlers: [pg ssh sshagent http/aws http/basic_auth http/conjur mysql]
  2019/05/29 14:11:04 - Listeners: [http mysql pg ssh ssh-agent]
  2019/05/29 14:11:04 Completed loading internal plugins.
  2019/05/29 14:11:04 Loading external library plugins...
  2019/05/29 14:11:04 open /usr/local/lib/secretless: no such file or directory
  2019/05/29 14:11:04 Registering shutdown signal listeners...
  2019/05/29 14:11:04 Initializing configuration manager 'configfile'...
  2019/05/29 14:11:04 Trying to load ./secretless.yml...
  2019/05/29 14:11:04 Configuration file ./secretless.yml loaded
  2019/05/29 14:11:04 Configuration manager 'configfile' initialized (configSpec: '?watch=true').
  2019/05/29 14:11:04 Configuration manager 'configfile' provided new configuration...
  2019/05/29 14:11:04 Initializing connection managers...
  2019/05/29 14:11:04 Initialization of plugins done.
  2019/05/29 14:11:04 Initializing the proxy...
  2019/05/29 14:11:04 Reloading...
  2019/05/29 14:11:04 ----------------------------
  2019/05/29 14:11:04 Initializing health check on :5335...
  2019/05/29 14:11:04 Attaching filesystem notifier onto ./secretless.yml
  2019/05/29 14:11:04 Initialization of health check done. You can access the endpoint at `/live` and `/ready`.
  2019/05/29 14:11:04 Starting all listeners and handlers...
  2019/05/29 14:11:04 Registering reload signal listeners...
  2019/05/29 14:11:04 mysql listener 'mysql_listener' listening at: [::]:3307
  2019/05/29 14:11:04 Shutting down 'mysql' listener...
  2019/05/29 14:11:04 Shutting down listener's handlers...
  2019/05/29 14:11:04 Starting all listeners and handlers...
  2019/05/29 14:11:04 mysql listener 'mysql_listener' listening at: [::]:3307
  2019/05/29 14:11:07 Instantiating provider 'literal'
  ```
- Sample client log output messages
  ```
  ERROR: MySQL Error 2000 (HY000): x509: certificate signed by unknown authority
  ```

#### Known Causes
These errors can occur when the MySQL server is unreachable at the configured host/port or when its configuration
is incompatible with the configuration you provided the client and/or Secretless.

#### Resolution
- Ensure that the backend details for MySQL in Secretless configuration match the connection details for your database.
- Attempt to connect directly to your database using the credentials to ensure that the backend is working properly.


### Bad MySQL authentication details
#### Symptoms
- You see an error in your Secretless logs that looks something like:
  ```
  2019/05/29 14:13:32 Secretless starting up...
  2019/05/29 14:13:32 Loading internal plugins...
  2019/05/29 14:13:32 - ConfigurationManagers: [configfile k8s/crd]
  2019/05/29 14:13:32 - ConnectionManagers: []
  2019/05/29 14:13:32 - Providers: [conjur env file keychain kubernetes literal vault aws]
  2019/05/29 14:13:32 - Handlers: [sshagent http/aws http/basic_auth http/conjur mysql pg ssh]
  2019/05/29 14:13:32 - Listeners: [http mysql pg ssh ssh-agent]
  2019/05/29 14:13:32 Completed loading internal plugins.
  2019/05/29 14:13:32 Loading external library plugins...
  2019/05/29 14:13:32 open /usr/local/lib/secretless: no such file or directory
  2019/05/29 14:13:32 Registering shutdown signal listeners...
  2019/05/29 14:13:32 Initializing configuration manager 'configfile'...
  2019/05/29 14:13:32 Trying to load ./secretless.yml...
  2019/05/29 14:13:32 Configuration file ./secretless.yml loaded
  2019/05/29 14:13:32 Configuration manager 'configfile' initialized (configSpec: '?watch=true').
  2019/05/29 14:13:32 Initializing connection managers...
  2019/05/29 14:13:32 Configuration manager 'configfile' provided new configuration...
  2019/05/29 14:13:32 Initialization of plugins done.
  2019/05/29 14:13:32 Initializing the proxy...
  2019/05/29 14:13:32 Reloading...
  2019/05/29 14:13:32 ----------------------------
  2019/05/29 14:13:32 Initializing health check on :5335...
  2019/05/29 14:13:32 Attaching filesystem notifier onto ./secretless.yml
  2019/05/29 14:13:32 Initialization of health check done. You can access the endpoint at `/live` and `/ready`.
  2019/05/29 14:13:32 Starting all listeners and handlers...
  2019/05/29 14:13:32 Registering reload signal listeners...
  2019/05/29 14:13:32 mysql listener 'mysql_listener' listening at: [::]:3307
  2019/05/29 14:13:32 Shutting down 'mysql' listener...
  2019/05/29 14:13:32 Shutting down listener's handlers...
  2019/05/29 14:13:32 WARN: Failed to accept incoming mysql connection: %!(EXTRA *net.OpError=accept tcp [::]:3307: use of closed network connection)
  2019/05/29 14:13:32 Starting all listeners and handlers...
  2019/05/29 14:13:32 mysql listener 'mysql_listener' listening at: [::]:3307
  2019/05/29 14:13:37 Instantiating provider 'literal'
  ```
- Sample client log output messages
  ```
  ERROR: MySQL Error 2000 (HY000): Malformed packet
  ```

#### Known Causes
This error can occur when you have provided Secretless with invalid credentials for the service in the configuration.

#### Resolution
- Ensure that authentication details for your connection to Secretless in the configuration are valid.
- Attempt to connect directly to the database using those connection details to ensure that they are correct.


### Unsupported MySQL version
#### Symptoms
- You see an error in your Secretless logs that looks something like:
  ```
  2019/05/29 14:16:45 Secretless starting up...
  2019/05/29 14:16:45 Loading internal plugins...
  2019/05/29 14:16:45 - ConfigurationManagers: [configfile k8s/crd]
  2019/05/29 14:16:45 - ConnectionManagers: []
  2019/05/29 14:16:45 - Providers: [aws conjur env file keychain kubernetes literal vault]
  2019/05/29 14:16:45 - Handlers: [http/basic_auth http/conjur mysql pg ssh sshagent http/aws]
  2019/05/29 14:16:45 - Listeners: [ssh ssh-agent http mysql pg]
  2019/05/29 14:16:45 Completed loading internal plugins.
  2019/05/29 14:16:45 Loading external library plugins...
  2019/05/29 14:16:45 open /usr/local/lib/secretless: no such file or directory
  2019/05/29 14:16:45 Registering shutdown signal listeners...
  2019/05/29 14:16:45 Initializing configuration manager 'configfile'...
  2019/05/29 14:16:45 Trying to load ./secretless.yml...
  2019/05/29 14:16:45 Configuration file ./secretless.yml loaded
  2019/05/29 14:16:45 Configuration manager 'configfile' initialized (configSpec: '?watch=true').
  2019/05/29 14:16:45 Initializing connection managers...
  2019/05/29 14:16:45 Initialization of plugins done.
  2019/05/29 14:16:45 Initializing the proxy...
  2019/05/29 14:16:45 Initializing health check on :5335...
  2019/05/29 14:16:45 Initialization of health check done. You can access the endpoint at `/live` and `/ready`.
  2019/05/29 14:16:45 Configuration manager 'configfile' provided new configuration...
  2019/05/29 14:16:45 Reloading...
  2019/05/29 14:16:45 ----------------------------
  2019/05/29 14:16:45 Attaching filesystem notifier onto ./secretless.yml
  2019/05/29 14:16:45 Starting all listeners and handlers...
  2019/05/29 14:16:45 Registering reload signal listeners...
  2019/05/29 14:16:45 mysql listener 'mysql_listener' listening at: [::]:3307
  2019/05/29 14:16:45 Shutting down 'mysql' listener...
  2019/05/29 14:16:45 Shutting down listener's handlers...
  2019/05/29 14:16:45 Starting all listeners and handlers...
  2019/05/29 14:16:45 WARN: Failed to accept incoming mysql connection: %!(EXTRA *net.OpError=accept tcp [::]:3307: use of closed network connection)
  2019/05/29 14:16:45 mysql listener 'mysql_listener' listening at: [::]:3307
  2019/05/29 14:16:47 Instantiating provider 'literal'
  ```
- Sample client log output messages
  ```
  ERROR: MySQL Error 2000 (HY000): #HY000EOF
  ```

#### Known Causes
You are using a version of MySQL that is not currently supported by Secretless.

#### Resolution
Ensure that your backend is a supported version of MySQL by Secretless


### Missing or Invalid Port for MySQL
#### Symptoms
- You see an error in your Secretless logs because the port was not provided that looks something like:
  ```
  2019/06/04 10:49:02 Secretless starting up...
  2019/06/04 10:49:02 WARN: Config file and config manager specified - forcing 'configfile' configuration manager!
  2019/06/04 10:49:02 Loading internal plugins...
  2019/06/04 10:49:02 - ConfigurationManagers: [configfile k8s/crd]
  2019/06/04 10:49:02 - ConnectionManagers: []
  2019/06/04 10:49:02 - Providers: [aws conjur env file keychain kubernetes literal vault]
  2019/06/04 10:49:02 - Handlers: [sshagent http/aws http/basic_auth http/conjur mysql pg ssh]
  2019/06/04 10:49:02 - Listeners: [ssh-agent http mysql pg ssh]
  2019/06/04 10:49:02 Completed loading internal plugins.
  2019/06/04 10:49:02 Loading external library plugins...
  2019/06/04 10:49:02 open /usr/local/lib/secretless: no such file or directory
  2019/06/04 10:49:02 Registering shutdown signal listeners...
  2019/06/04 10:49:02 Initializing configuration manager 'configfile'...
  2019/06/04 10:49:02 Trying to load configuration file: secretless-v1-literal.yml
  2019/06/04 10:49:02 Configuration manager 'configfile' initialized (configSpec: 'secretless-v1-literal.yml').
  2019/06/04 10:49:02 Initializing connection managers...
  2019/06/04 10:49:02 Initialization of plugins done.
  2019/06/04 10:49:02 Initializing the proxy...
  2019/06/04 10:49:02 Initializing health check on :5335...
  2019/06/04 10:49:02 Configuration manager 'configfile' provided new configuration...
  2019/06/04 10:49:02 Reloading...
  2019/06/04 10:49:02 ----------------------------
  2019/06/04 10:49:02 Registering reload signal listeners...
  2019/06/04 10:49:02 Initialization of health check done. You can access the endpoint at `/live` and `/ready`.
  2019/06/04 10:49:02 Starting all listeners and handlers...
  2019/06/04 10:49:02 pg listener 'pg' listening at: 127.0.0.1:5432
  2019/06/04 10:49:02 mysql listener 'mysql' listening at: 127.0.0.1:3306
  2019/06/04 10:49:02 Listener 'mysql' is invalid : HandlerConfigs: (0: must have credential 'port'.).
  ```
- Your client returns an error because though the `port` credential was provided in the configuration,
  it was set to an empty value (eg `host` set to `HOST` but `port` left empty). Secretless attempts to connect to port 0:
  ```
  $ mysqlsh -h localhost -P 3306 -D my_db
  Creating a Session to 'myuser@localhost:3306/my_db'
  Enter password:
  ERROR: 2000 (HY000): #HY000dial tcp HOST:0: connect: can't assign requested address
  ```
- Your client hangs as Secretless tries to connect and eventually times out with an error, because Secretless was provided
  with an invalid port in its configuration:
  ```
  $ mysql -h localhost -P 3306 -D my_db
  Creating a Session to 'myuser@localhost:3306/my_db'
  Enter password:
  ERROR: 2000 (HY000): #HY000dial tcp HOST:INVALID_PORT: connect: operation timed out
  ```

#### Known Causes
You have not provided a valid port to Secretless.

#### Resolution
Ensure that `port` is provided in the Secretless configuration and is nonempty and valid for the MySQL server


# Troubleshooting Credential Provider Problems

## Conjur Provider Problems

### Conjur provider improperly configured
#### Symptoms
- You see an error in your Secretless logs that looks something like:
  ```
  2019/05/29 14:28:33 Secretless starting up...
  2019/05/29 14:28:33 Loading internal plugins...
  2019/05/29 14:28:33 - ConfigurationManagers: [k8s/crd configfile]
  2019/05/29 14:28:33 - ConnectionManagers: []
  2019/05/29 14:28:33 - Providers: [literal vault aws conjur env file keychain kubernetes]
  2019/05/29 14:28:33 - Handlers: [pg ssh sshagent http/aws http/basic_auth http/conjur mysql]
  2019/05/29 14:28:33 - Listeners: [ssh ssh-agent http mysql pg]
  2019/05/29 14:28:33 Completed loading internal plugins.
  2019/05/29 14:28:33 Loading external library plugins...
  2019/05/29 14:28:33 open /usr/local/lib/secretless: no such file or directory
  2019/05/29 14:28:33 Registering shutdown signal listeners...
  2019/05/29 14:28:33 Initializing configuration manager 'configfile'...
  2019/05/29 14:28:33 Trying to load ./secretless.yml...
  2019/05/29 14:28:33 Configuration file ./secretless.yml loaded
  2019/05/29 14:28:33 Configuration manager 'configfile' initialized (configSpec: '?watch=true').
  2019/05/29 14:28:33 Configuration manager 'configfile' provided new configuration...
  2019/05/29 14:28:33 Reloading...
  2019/05/29 14:28:33 Initializing connection managers...
  2019/05/29 14:28:33 Initialization of plugins done.
  2019/05/29 14:28:33 Initializing the proxy...
  2019/05/29 14:28:33 Initializing health check on :5335...
  2019/05/29 14:28:33 ----------------------------
  2019/05/29 14:28:33 Attaching filesystem notifier onto ./secretless.yml
  2019/05/29 14:28:33 Initialization of health check done. You can access the endpoint at `/live` and `/ready`.
  2019/05/29 14:28:33 Starting all listeners and handlers...
  2019/05/29 14:28:33 Registering reload signal listeners...
  2019/05/29 14:28:33 mysql listener 'mysql_listener' listening at: [::]:3307
  2019/05/29 14:28:33 Shutting down 'mysql' listener...
  2019/05/29 14:28:33 Shutting down listener's handlers...
  2019/05/29 14:28:33 Starting all listeners and handlers...
  2019/05/29 14:28:33 WARN: Failed to accept incoming mysql connection: %!(EXTRA *net.OpError=accept tcp [::]:3307: use of closed network connection)
  2019/05/29 14:28:33 mysql listener 'mysql_listener' listening at: [::]:3307
  2019/05/29 14:28:34 Instantiating provider 'literal'
  2019/05/29 14:28:34 Instantiating provider 'conjur'
  2019/05/29 14:28:34 ERROR: Provider 'conjur' could not be used! ERROR: Unable to construct a Conjur provider client from the available credentials # Program exit
  ```
  or
  ```
  ...
  2019/05/29 14:35:14 ERROR: Resolving variable 'simple/basic/variable' from provider 'conjur' failed: Post https://localhost/authn/myorg/admin/authenticate: x509: certificate signed by unknown authority
  ```
- Sample client log output messages
  ```
  ERROR: MySQL Error 2003 (HY000): Can't connect to MySQL server on 'localhost' (61)
  ```
  ```
  ERROR: MySQL Error 2000 (HY000): #HY000ERROR: Resolving variable 'simple/basic/variable' from provider 'conjur' failed: Post https://localhost/authn/myorg/admin/authenticate: x509: certificate signed by unknown authority
  ```

#### Known Causes
You have failed to provide Secretless with a valid configuration to enable it to connect to the Conjur server.

#### Resolution
Ensure that you have all the required details needed for Conjur-based credential retrieval


### Conjur server is unreachable
#### Symptoms
- You see an error in your Secretless logs that looks something like:
  ```
  2019/05/29 14:36:45 Secretless starting up...
  2019/05/29 14:36:45 Loading internal plugins...
  2019/05/29 14:36:45 - ConfigurationManagers: [k8s/crd configfile]
  2019/05/29 14:36:45 - ConnectionManagers: []
  2019/05/29 14:36:45 - Providers: [kubernetes literal vault aws conjur env file keychain]
  2019/05/29 14:36:45 - Handlers: [http/basic_auth http/conjur mysql pg ssh sshagent http/aws]
  2019/05/29 14:36:45 - Listeners: [ssh-agent http mysql pg ssh]
  2019/05/29 14:36:45 Completed loading internal plugins.
  2019/05/29 14:36:45 Loading external library plugins...
  2019/05/29 14:36:45 open /usr/local/lib/secretless: no such file or directory
  2019/05/29 14:36:45 Registering shutdown signal listeners...
  2019/05/29 14:36:45 Initializing configuration manager 'configfile'...
  2019/05/29 14:36:45 Trying to load ./secretless.yml...
  2019/05/29 14:36:45 Configuration file ./secretless.yml loaded
  2019/05/29 14:36:45 Configuration manager 'configfile' initialized (configSpec: '?watch=true').
  2019/05/29 14:36:45 Initializing connection managers...
  2019/05/29 14:36:45 Initialization of plugins done.
  2019/05/29 14:36:45 Initializing the proxy...
  2019/05/29 14:36:45 Configuration manager 'configfile' provided new configuration...
  2019/05/29 14:36:45 Reloading...
  2019/05/29 14:36:45 ----------------------------
  2019/05/29 14:36:45 Initializing health check on :5335...
  2019/05/29 14:36:45 Initialization of health check done. You can access the endpoint at `/live` and `/ready`.
  2019/05/29 14:36:45 Starting all listeners and handlers...
  2019/05/29 14:36:45 Attaching filesystem notifier onto ./secretless.yml
  2019/05/29 14:36:45 Registering reload signal listeners...
  2019/05/29 14:36:45 mysql listener 'mysql_listener' listening at: [::]:3307
  2019/05/29 14:36:45 Shutting down 'mysql' listener...
  2019/05/29 14:36:45 Shutting down listener's handlers...
  2019/05/29 14:36:45 Starting all listeners and handlers...
  2019/05/29 14:36:45 mysql listener 'mysql_listener' listening at: [::]:3307
  2019/05/29 14:36:47 Instantiating provider 'literal'
  2019/05/29 14:36:47 Instantiating provider 'conjur'
  2019/05/29 14:36:47 Info: Conjur provider using API key-based authentication
  2019/05/29 14:36:47 ERROR: Resolving variable 'simple/basic/variable' from provider 'conjur' failed: Post https://nopelocalhost/authn/myorg/admin/authenticate: dial tcp: lookup nopelocalhost: no such host
  ```
- Sample client log output messages
  ```
  ERROR: MySQL Error 2000 (HY000): #HY000ERROR: Resolving variable 'simple/basic/variable' from provider 'conjur' failed: Post https://nopelocalhost/authn/myorg/admin/authenticate: dial tcp: lookup nopelocalhost: no such host
  ```

#### Known Causes
You have provided an invalid address for the Conjur server and/or the Conjur server is currently unreachable by Secretless.

#### Resolution
- Ensure that the Conjur server is configured properly.
- Ensure that `CONJUR_APPLIANCE_URL` is set to the correct and accessible server destination.


### Specified Conjur variable not found
#### Symptoms
- You see an error in your Secretless logs that looks something like:
  ```
  2019/05/29 14:53:25 Secretless starting up...
  2019/05/29 14:53:25 Loading internal plugins...
  2019/05/29 14:53:25 - ConfigurationManagers: [configfile k8s/crd]
  2019/05/29 14:53:25 - ConnectionManagers: []
  2019/05/29 14:53:25 - Providers: [literal vault aws conjur env file keychain kubernetes]
  2019/05/29 14:53:25 - Handlers: [ssh sshagent http/aws http/basic_auth http/conjur mysql pg]
  2019/05/29 14:53:25 - Listeners: [http mysql pg ssh ssh-agent]
  2019/05/29 14:53:25 Completed loading internal plugins.
  2019/05/29 14:53:25 Loading external library plugins...
  2019/05/29 14:53:25 open /usr/local/lib/secretless: no such file or directory
  2019/05/29 14:53:25 Registering shutdown signal listeners...
  2019/05/29 14:53:25 Initializing configuration manager 'configfile'...
  2019/05/29 14:53:25 Trying to load ./secretless.yml...
  2019/05/29 14:53:25 Configuration file ./secretless.yml loaded
  2019/05/29 14:53:25 Configuration manager 'configfile' initialized (configSpec: '?watch=true').
  2019/05/29 14:53:25 Configuration manager 'configfile' provided new configuration...
  2019/05/29 14:53:25 Reloading...
  2019/05/29 14:53:25 Initializing connection managers...
  2019/05/29 14:53:25 Initialization of plugins done.
  2019/05/29 14:53:25 Initializing the proxy...
  2019/05/29 14:53:25 Initializing health check on :5335...
  2019/05/29 14:53:25 ----------------------------
  2019/05/29 14:53:25 Initialization of health check done. You can access the endpoint at `/live` and `/ready`.
  2019/05/29 14:53:25 Starting all listeners and handlers...
  2019/05/29 14:53:25 Attaching filesystem notifier onto ./secretless.yml
  2019/05/29 14:53:25 Registering reload signal listeners...
  2019/05/29 14:53:25 mysql listener 'mysql_listener' listening at: [::]:3307
  2019/05/29 14:53:25 Shutting down 'mysql' listener...
  2019/05/29 14:53:25 Shutting down listener's handlers...
  2019/05/29 14:53:25 Starting all listeners and handlers...
  2019/05/29 14:53:25 mysql listener 'mysql_listener' listening at: [::]:3307
  2019/05/29 14:53:29 Instantiating provider 'literal'
  2019/05/29 14:53:29 Instantiating provider 'conjur'
  2019/05/29 14:53:29 Info: Conjur provider using API key-based authentication
  2019/05/29 14:53:29 ERROR: Resolving variable 'simple/basic/variables' from provider 'conjur' failed: 404 Not Found. Variable 'simple/basic/variables' not found in account 'myorg'
  ```
- Sample client log output messages
  ```
  ERROR: MySQL Error 2000 (HY000): #HY000ERROR: Resolving variable 'simple/basic/variables' from provider 'conjur' failed: 404 Not Found. Variable 'simple/basic/variables' not found in account 'myorg'.
  ```

#### Known Causes
The Conjur variable referenced in the Secretless configuration does not exist, or the Secretless configuration
refers to a variable with Secretless is not entitled to access.

#### Resolution
- Ensure that Conjur has the specified variable ID stored.
- Ensure that the API key can retrieve the specified variable ID


### Insufficient permissions to read specified Conjur variable
#### Symptoms
- You see an error in your Secretless logs that looks something like:
  ```
  2019/05/29 15:01:41 Secretless starting up...
  2019/05/29 15:01:41 Loading internal plugins...
  2019/05/29 15:01:41 - ConfigurationManagers: [configfile k8s/crd]
  2019/05/29 15:01:41 - ConnectionManagers: []
  2019/05/29 15:01:41 - Providers: [env file keychain kubernetes literal vault aws conjur]
  2019/05/29 15:01:41 - Handlers: [ssh sshagent http/aws http/basic_auth http/conjur mysql pg]
  2019/05/29 15:01:41 - Listeners: [ssh-agent http mysql pg ssh]
  2019/05/29 15:01:41 Completed loading internal plugins.
  2019/05/29 15:01:41 Loading external library plugins...
  2019/05/29 15:01:41 open /usr/local/lib/secretless: no such file or directory
  2019/05/29 15:01:41 Registering shutdown signal listeners...
  2019/05/29 15:01:41 Initializing configuration manager 'configfile'...
  2019/05/29 15:01:41 Trying to load ./secretless.yml...
  2019/05/29 15:01:41 Configuration file ./secretless.yml loaded
  2019/05/29 15:01:41 Configuration manager 'configfile' initialized (configSpec: '?watch=true').
  2019/05/29 15:01:41 Initializing connection managers...
  2019/05/29 15:01:41 Initialization of plugins done.
  2019/05/29 15:01:41 Initializing the proxy...
  2019/05/29 15:01:41 Initializing health check on :5335...
  2019/05/29 15:01:41 Configuration manager 'configfile' provided new configuration...
  2019/05/29 15:01:41 Reloading...
  2019/05/29 15:01:41 ----------------------------
  2019/05/29 15:01:41 Initialization of health check done. You can access the endpoint at `/live` and `/ready`.
  2019/05/29 15:01:41 Starting all listeners and handlers...
  2019/05/29 15:01:41 Attaching filesystem notifier onto ./secretless.yml
  2019/05/29 15:01:41 Registering reload signal listeners...
  2019/05/29 15:01:41 mysql listener 'mysql_listener' listening at: [::]:3307
  2019/05/29 15:01:41 Shutting down 'mysql' listener...
  2019/05/29 15:01:41 Shutting down listener's handlers...
  2019/05/29 15:01:41 Starting all listeners and handlers...
  2019/05/29 15:01:41 WARN: Failed to accept incoming mysql connection: %!(EXTRA *net.OpError=accept tcp [::]:3307: use of closed network connection)
  2019/05/29 15:01:41 mysql listener 'mysql_listener' listening at: [::]:3307
  2019/05/29 15:01:44 Instantiating provider 'literal'
  2019/05/29 15:01:44 Instantiating provider 'conjur'
  2019/05/29 15:01:44 Info: Conjur provider using API key-based authentication
  2019/05/29 15:01:44 ERROR: Resolving variable 'simple/basic/variables' from provider 'conjur' failed: 404 Not Found. Variable 'simple/basic/variables' not found in account 'myorg'.
  ```
- Sample client log output messages
  ```
  ERROR: MySQL Error 2000 (HY000): #HY000ERROR: Resolving variable 'simple/basic/variables' from provider 'conjur' failed: 404 Not Found. Variable 'simple/basic/variables' not found in account 'myorg'.
  ```

#### Known Causes
Secretless does not have permissions to read the Conjur variable specified in its configuration.

#### Resolution
- Ensure that the user specified for Conjur has the appropriate permissions on the requested variable ID.
- Connect directly to Conjur with specified credentials to ensure that your backend configuration is correct.


### Conjur Kubernetes authenticator configured with unreachable Conjur endpoint
#### Symptoms
- You see an error in your Secretless logs that looks something like:
  ```
  2019/05/30 16:06:00 Secretless starting up...
  2019/05/30 16:06:00 WARN: Config file and config manager specified - forcing 'configfile' configuration manager!
  2019/05/30 16:06:00 Loading internal plugins...
  2019/05/30 16:06:00 - ConfigurationManagers: [configfile k8s/crd]
  2019/05/30 16:06:00 - ConnectionManagers: []
  2019/05/30 16:06:00 - Providers: [keychain kubernetes literal vault aws conjur env file]
  2019/05/30 16:06:00 - Handlers: [sshagent http/aws http/basic_auth http/conjur mysql pg ssh]
  2019/05/30 16:06:00 - Listeners: [mysql pg ssh ssh-agent http]
  2019/05/30 16:06:00 Completed loading internal plugins.
  2019/05/30 16:06:00 Loading external library plugins...
  2019/05/30 16:06:00 Registering shutdown signal listeners...
  2019/05/30 16:06:00 Initializing configuration manager 'configfile'...
  2019/05/30 16:06:00 Trying to load configuration file: /etc/secretless/secretless.yml
  2019/05/30 16:06:00 Configuration manager 'configfile' initialized (configSpec: '/etc/secretless/secretless.yml').
  2019/05/30 16:06:00 Initializing connection managers...
  2019/05/30 16:06:00 Initialization of plugins done.
  2019/05/30 16:06:00 Initializing the proxy...
  2019/05/30 16:06:00 Initializing health check on :5335...
  2019/05/30 16:06:00 Initialization of health check done. You can access the endpoint at `/live` and `/ready`.
  2019/05/30 16:06:00 Waiting for valid configuration to be provided...
  2019/05/30 16:06:00 Configuration manager 'configfile' provided new configuration...
  2019/05/30 16:06:00 Reloading...
  2019/05/30 16:06:00 ----------------------------
  2019/05/30 16:06:00 Registering reload signal listeners...
  2019/05/30 16:06:00 Starting all listeners and handlers...
  2019/05/30 16:06:00 pg listener 'test-app-pg-listener' listening at: [::]:5432
  2019/05/30 16:06:00 mysql listener 'test-app-mysql-listener' listening at: [::]:3306
  2019/05/30 16:06:14 Instantiating provider 'conjur'
  2019/05/30 16:06:14 Info: Conjur provider using Kubernetes authenticator-based authentication
  2019/05/30 16:06:14 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretless.
  2019/05/30 16:06:14 making login request to http://nopehttps://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:06:16 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretless.
  2019/05/30 16:06:16 making login request to http://nopehttps://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:06:21 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretless.
  2019/05/30 16:06:21 making login request to http://nopehttps://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:06:26 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretless.
  2019/05/30 16:06:26 making login request to http://nopehttps://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:06:42 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretless.
  2019/05/30 16:06:42 making login request to http://nopehttps://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:06:55 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretless.
  2019/05/30 16:06:55 making login request to http://nopehttps://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:07:17 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretless.
  2019/05/30 16:07:17 making login request to http://nopehttps://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:07:36 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretless.
  2019/05/30 16:07:36 making login request to http://nopehttps://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:07:43 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretless.
  2019/05/30 16:07:43 making login request to http://nopehttps://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:07:53 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretless.
  2019/05/30 16:07:53 making login request to http://nopehttps://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:08:13 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretless.
  2019/05/30 16:08:13 making login request to http://nopehttps://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:08:23 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretless.
  2019/05/30 16:08:23 making login request to http://nopehttps://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:08:23 ERROR: Provider 'conjur' could not be used! ERROR: Conjur provider could not retrieve access token using the authenticator client: Error: Conjur provider unable to log in to Conjur: Post http://nopehttps//conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert: dial tcp: lookup nopehttps on 10.7.240.10:53: no such host
  ```

#### Known Causes
You have provided an invalid address for the Conjur server and/or the Conjur server is currently unreachable by Secretless.

#### Resolution
- Ensure that `CONJUR_APPLIANCE_URL` and `CONJUR_AUTHN_URL` are valid in Secretless sidecar configuration.
- Ensure that there is network connectivity between sidecar containers and Conjur


### Conjur Kubernetes authenticator configured with invalid authentication details
#### Symptoms
- You see an error in your Secretless logs that looks something like:
  ```
  2019/05/30 16:16:38 Secretless starting up...
  2019/05/30 16:16:38 WARN: Config file and config manager specified - forcing 'configfile' configuration manager!
  2019/05/30 16:16:38 Loading internal plugins...
  2019/05/30 16:16:38 - ConfigurationManagers: [k8s/crd configfile]
  2019/05/30 16:16:38 - ConnectionManagers: []
  2019/05/30 16:16:38 - Providers: [aws conjur env file keychain kubernetes literal vault]
  2019/05/30 16:16:38 - Handlers: [http/basic_auth http/conjur mysql pg ssh sshagent http/aws]
  2019/05/30 16:16:38 - Listeners: [mysql pg ssh ssh-agent http]
  2019/05/30 16:16:38 Completed loading internal plugins.
  2019/05/30 16:16:38 Loading external library plugins...
  2019/05/30 16:16:38 Registering shutdown signal listeners...
  2019/05/30 16:16:38 Initializing configuration manager 'configfile'...
  2019/05/30 16:16:38 Trying to load configuration file: /etc/secretless/secretless.yml
  2019/05/30 16:16:38 Configuration manager 'configfile' initialized (configSpec: '/etc/secretless/secretless.yml').
  2019/05/30 16:16:38 Initializing connection managers...
  2019/05/30 16:16:38 Initialization of plugins done.
  2019/05/30 16:16:38 Initializing the proxy...
  2019/05/30 16:16:38 Initializing health check on :5335...
  2019/05/30 16:16:38 Initialization of health check done. You can access the endpoint at `/live` and `/ready`.
  2019/05/30 16:16:38 Waiting for valid configuration to be provided...
  2019/05/30 16:16:38 Configuration manager 'configfile' provided new configuration...
  2019/05/30 16:16:38 Reloading...
  2019/05/30 16:16:38 ----------------------------
  2019/05/30 16:16:38 Registering reload signal listeners...
  2019/05/30 16:16:38 Starting all listeners and handlers...
  2019/05/30 16:16:38 pg listener 'test-app-pg-listener' listening at: [::]:5432
  2019/05/30 16:16:38 mysql listener 'test-app-mysql-listener' listening at: [::]:3306
  2019/05/30 16:16:49 Instantiating provider 'conjur'
  2019/05/30 16:16:49 Info: Conjur provider using Kubernetes authenticator-based authentication
  2019/05/30 16:16:49 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretlessnope.
  2019/05/30 16:16:49 making login request to https://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:16:50 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretlessnope.
  2019/05/30 16:16:50 making login request to https://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:16:54 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretlessnope.
  2019/05/30 16:16:54 making login request to https://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:17:03 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretlessnope.
  2019/05/30 16:17:03 making login request to https://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:17:19 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretlessnope.
  2019/05/30 16:17:19 making login request to https://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:17:36 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretlessnope.
  2019/05/30 16:17:36 making login request to https://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:17:56 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretlessnope.
  2019/05/30 16:17:56 making login request to https://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:18:05 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretlessnope.
  2019/05/30 16:18:05 making login request to https://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:18:16 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretlessnope.
  2019/05/30 16:18:16 making login request to https://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:18:25 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretlessnope.
  2019/05/30 16:18:25 making login request to https://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:18:45 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretlessnope.
  2019/05/30 16:18:45 making login request to https://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:18:56 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretlessnope.
  2019/05/30 16:18:56 making login request to https://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:18:56 ERROR: Provider 'conjur' could not be used! ERROR: Conjur provider could not retrieve access token using the authenticator client: Error: Conjur provider unable to log in to Conjur:
  ```

#### Known Causes
The Conjur Kubernetes authenticator configuration provided to Secretless may be invalid.

#### Resolution
- Ensure that the authenticator `authn-k8s/<id>` is enabled on Conjur.
- Ensure that the host is defined as one that can log in through this authenticator.
- Ensure that `CONJUR_AUTHN_LOGIN` and `CONJUR_ACCOUNT` variables for Secretless match expected values in Conjur.


### Conjur Kubernetes authenticator configured with bad/invalid Conjur SSL certificate
#### Symptoms
- You see an error in your Secretless logs that looks something like:
  ```
  2019/05/30 16:34:39 Secretless starting up...
  2019/05/30 16:34:39 WARN: Config file and config manager specified - forcing 'configfile' configuration manager!
  2019/05/30 16:34:39 Loading internal plugins...
  2019/05/30 16:34:39 - ConfigurationManagers: [configfile k8s/crd]
  2019/05/30 16:34:39 - ConnectionManagers: []
  2019/05/30 16:34:39 - Providers: [file keychain kubernetes literal vault aws conjur env]
  2019/05/30 16:34:39 - Handlers: [pg ssh sshagent http/aws http/basic_auth http/conjur mysql]
  2019/05/30 16:34:39 - Listeners: [http mysql pg ssh ssh-agent]
  2019/05/30 16:34:39 Completed loading internal plugins.
  2019/05/30 16:34:39 Loading external library plugins...
  2019/05/30 16:34:39 Registering shutdown signal listeners...
  2019/05/30 16:34:39 Initializing configuration manager 'configfile'...
  2019/05/30 16:34:39 Trying to load configuration file: /etc/secretless/secretless.yml
  2019/05/30 16:34:39 Configuration manager 'configfile' initialized (configSpec: '/etc/secretless/secretless.yml').
  2019/05/30 16:34:39 Initializing connection managers...
  2019/05/30 16:34:39 Initialization of plugins done.
  2019/05/30 16:34:39 Initializing the proxy...
  2019/05/30 16:34:39 Initializing health check on :5335...
  2019/05/30 16:34:39 Initialization of health check done. You can access the endpoint at `/live` and `/ready`.
  2019/05/30 16:34:39 Waiting for valid configuration to be provided...
  2019/05/30 16:34:39 Configuration manager 'configfile' provided new configuration...
  2019/05/30 16:34:39 Reloading...
  2019/05/30 16:34:39 ----------------------------
  2019/05/30 16:34:39 Registering reload signal listeners...
  2019/05/30 16:34:39 Starting all listeners and handlers...
  2019/05/30 16:34:39 pg listener 'test-app-pg-listener' listening at: [::]:5432
  2019/05/30 16:34:39 mysql listener 'test-app-mysql-listener' listening at: [::]:3306
  2019/05/30 16:34:45 Instantiating provider 'conjur'
  2019/05/30 16:34:45 Info: Conjur provider using Kubernetes authenticator-based authentication
  2019/05/30 16:34:45 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretless.
  2019/05/30 16:34:45 making login request to https://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:34:48 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretless.
  2019/05/30 16:34:48 making login request to https://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:34:52 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretless.
  2019/05/30 16:34:52 making login request to https://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:35:04 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretless.
  2019/05/30 16:35:04 making login request to https://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:35:13 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretless.
  2019/05/30 16:35:13 making login request to https://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:35:35 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretless.
  2019/05/30 16:35:35 making login request to https://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:35:48 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretless.
  2019/05/30 16:35:48 making login request to https://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:36:02 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretless.
  2019/05/30 16:36:02 making login request to https://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:36:21 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretless.
  2019/05/30 16:36:21 making login request to https://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:36:37 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretless.
  2019/05/30 16:36:37 making login request to https://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:36:56 logging in as host/conjur/authn-k8s/dev/apps/sgnn7-demo/service_account/test-app-secretless.
  2019/05/30 16:36:56 making login request to https://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert
  2019/05/30 16:36:56 ERROR: Provider 'conjur' could not be used! ERROR: Conjur provider could not retrieve access token using the authenticator client: Error: Conjur provider unable to log in to Conjur: Post https://conjur-follower.conjur-0xx9.svc.cluster.local/api/authn-k8s/dev/inject_client_cert: x509: certificate signed by unknown authority
  ```
  or
  ```
  2019/05/30 16:30:27 Secretless starting up...
  2019/05/30 16:30:27 WARN: Config file and config manager specified - forcing 'configfile' configuration manager!
  2019/05/30 16:30:27 Loading internal plugins...
  2019/05/30 16:30:27 - ConfigurationManagers: [k8s/crd configfile]
  2019/05/30 16:30:27 - ConnectionManagers: []
  2019/05/30 16:30:27 - Providers: [vault aws conjur env file keychain kubernetes literal]
  2019/05/30 16:30:27 - Handlers: [pg ssh sshagent http/aws http/basic_auth http/conjur mysql]
  2019/05/30 16:30:27 - Listeners: [ssh ssh-agent http mysql pg]
  2019/05/30 16:30:27 Completed loading internal plugins.
  2019/05/30 16:30:27 Loading external library plugins...
  2019/05/30 16:30:27 Registering shutdown signal listeners...
  2019/05/30 16:30:27 Initializing configuration manager 'configfile'...
  2019/05/30 16:30:27 Trying to load configuration file: /etc/secretless/secretless.yml
  2019/05/30 16:30:27 Configuration manager 'configfile' initialized (configSpec: '/etc/secretless/secretless.yml').
  2019/05/30 16:30:27 Initializing connection managers...
  2019/05/30 16:30:27 Initialization of plugins done.
  2019/05/30 16:30:27 Initializing the proxy...
  2019/05/30 16:30:27 Initializing health check on :5335...
  2019/05/30 16:30:27 Initialization of health check done. You can access the endpoint at `/live` and `/ready`.
  2019/05/30 16:30:27 Waiting for valid configuration to be provided...
  2019/05/30 16:30:27 Configuration manager 'configfile' provided new configuration...
  2019/05/30 16:30:27 Reloading...
  2019/05/30 16:30:27 ----------------------------
  2019/05/30 16:30:27 Registering reload signal listeners...
  2019/05/30 16:30:27 Starting all listeners and handlers...
  2019/05/30 16:30:27 pg listener 'test-app-pg-listener' listening at: [::]:5432
  2019/05/30 16:30:27 mysql listener 'test-app-mysql-listener' listening at: [::]:3306
  2019/05/30 16:30:33 Instantiating provider 'conjur'
  2019/05/30 16:30:33 Info: Conjur provider using Kubernetes authenticator-based authentication
  2019/05/30 16:30:33 ERROR: Provider 'conjur' could not be used! ERROR: Conjur provider could not retrieve access token using the authenticator client: At least one of CONJUR_SSL_CERTIFICATE and CONJUR_CERT_FILE must be provided
  ```

#### Known Causes
The Conjur SSL certificate provided to Secretless is invalid for the Conjur server it is attempting to access.

#### Resolution
- Ensure that the SSL certificate for Conjur matches exactly the one in `CONJUR_SSL_CERTIFICATE` or `CONJUR_CERT_FILE` env variable.
- Ensure that if there are load balancers in front of the follower that you use the balancer's SSL certificate as the one to use in Secretless configuration


## Kubernetes Secrets Provider Problems

### Invalid Kubernetes secret ID format
#### Symptoms
- You see an error in your Secretless logs that looks something like:
  ```
  2019/05/30 10:04:27 Secretless starting up...
  2019/05/30 10:04:27 Loading internal plugins...
  2019/05/30 10:04:27 - ConfigurationManagers: [configfile k8s/crd]
  2019/05/30 10:04:27 - ConnectionManagers: []
  2019/05/30 10:04:27 - Providers: [env file keychain kubernetes literal vault aws conjur]
  2019/05/30 10:04:27 - Handlers: [ssh sshagent http/aws http/basic_auth http/conjur mysql pg]
  2019/05/30 10:04:27 - Listeners: [ssh ssh-agent http mysql pg]
  2019/05/30 10:04:27 Completed loading internal plugins.
  2019/05/30 10:04:27 Loading external library plugins...
  2019/05/30 10:04:27 open /usr/local/lib/secretless: no such file or directory
  2019/05/30 10:04:27 Registering shutdown signal listeners...
  2019/05/30 10:04:27 Initializing configuration manager 'configfile'...
  2019/05/30 10:04:27 Trying to load ./secretless.yml...
  2019/05/30 10:04:27 Configuration file ./secretless.yml loaded
  2019/05/30 10:04:27 Configuration manager 'configfile' initialized (configSpec: '').
  2019/05/30 10:04:27 Configuration manager 'configfile' provided new configuration...
  2019/05/30 10:04:27 Reloading...
  2019/05/30 10:04:27 Initializing connection managers...
  2019/05/30 10:04:27 Initialization of plugins done.
  2019/05/30 10:04:27 Initializing the proxy...
  2019/05/30 10:04:27 Initializing health check on :5335...
  2019/05/30 10:04:27 ----------------------------
  2019/05/30 10:04:27 Registering reload signal listeners...
  2019/05/30 10:04:27 Initialization of health check done. You can access the endpoint at `/live` and `/ready`.
  2019/05/30 10:04:27 Starting all listeners and handlers...
  2019/05/30 10:04:27 mysql listener 'mysql_listener' listening at: [::]:3307
  2019/05/30 10:04:27 Shutting down 'mysql' listener...
  2019/05/30 10:04:27 Shutting down listener's handlers...
  2019/05/30 10:04:27 Starting all listeners and handlers...
  2019/05/30 10:04:27 mysql listener 'mysql_listener' listening at: [::]:3307
  2019/05/30 10:04:32 Instantiating provider 'literal'
  2019/05/30 10:04:32 Instantiating provider 'kubernetes'
  2019/05/30 10:04:32 ERROR: Resolving variable 'kube-password' from provider 'kubernetes' failed: Kubernetes secret id must contain secret name and field name in the format secretName#fieldName, received 'kube-password'
  ```
- Sample client log output messages
  ```
  ERROR: MySQL Error 2000 (HY000): #HY000ERROR: Resolving variable 'kube-password' from provider 'kubernetes' failed: Kubernetes secret id must contain secret name and field name in the format secretName#fieldName, received 'kube-password'
  ```

#### Known Causes
The specified Kubernetes secret ID is in an invalid format, and cannot be parsed by Secretless.

#### Resolution
Ensure that the kubernetes is specified in the `<secret_id>#<key>` format


### Kubernetes API server unreachable
#### Symptoms
- You see an error in your Secretless logs that looks something like:
  ```
  2019/05/30 10:12:24 Secretless starting up...
  2019/05/30 10:12:24 Loading internal plugins...
  2019/05/30 10:12:24 - ConfigurationManagers: [configfile k8s/crd]
  2019/05/30 10:12:24 - ConnectionManagers: []
  2019/05/30 10:12:24 - Providers: [env file keychain kubernetes literal vault aws conjur]
  2019/05/30 10:12:24 - Handlers: [ssh sshagent http/aws http/basic_auth http/conjur mysql pg]
  2019/05/30 10:12:24 - Listeners: [ssh ssh-agent http mysql pg]
  2019/05/30 10:12:24 Completed loading internal plugins.
  2019/05/30 10:12:24 Loading external library plugins...
  2019/05/30 10:12:24 open /usr/local/lib/secretless: no such file or directory
  2019/05/30 10:12:24 Registering shutdown signal listeners...
  2019/05/30 10:12:24 Initializing configuration manager 'configfile'...
  2019/05/30 10:12:24 Trying to load ./secretless.yml...
  2019/05/30 10:12:24 Configuration file ./secretless.yml loaded
  2019/05/30 10:12:24 Configuration manager 'configfile' initialized (configSpec: '').
  2019/05/30 10:12:24 Initializing connection managers...
  2019/05/30 10:12:24 Initialization of plugins done.
  2019/05/30 10:12:24 Initializing the proxy...
  2019/05/30 10:12:24 Initializing health check on :5335...
  2019/05/30 10:12:24 Initialization of health check done. You can access the endpoint at `/live` and `/ready`.
  2019/05/30 10:12:24 Waiting for valid configuration to be provided...
  2019/05/30 10:12:24 Configuration manager 'configfile' provided new configuration...
  2019/05/30 10:12:24 Reloading...
  2019/05/30 10:12:24 ----------------------------
  2019/05/30 10:12:24 Registering reload signal listeners...
  2019/05/30 10:12:24 Starting all listeners and handlers...
  2019/05/30 10:12:24 mysql listener 'mysql_listener' listening at: [::]:3307
  2019/05/30 10:12:26 Instantiating provider 'literal'
  2019/05/30 10:12:26 Instantiating provider 'kubernetes'
  2019/05/30 10:12:56 ERROR: Resolving variable 'mysql#password' from provider 'kubernetes' failed: Get https://192.168.99.100:8443/api/v1/namespaces/default/secrets/mysql: dial tcp 192.168.99.100:8443: i/o timeout
  ```
- Sample client log output messages
  ```
  ERROR: MySQL Error 2000 (HY000): #HY000ERROR: Resolving variable 'mysql#password' from provider 'kubernetes' failed: Get https://192.168.99.100:8443/api/v1/namespaces/default/secrets/mysql: dial tcp 192.168.99.100:8443: i/o timeout
  ```

#### Known Causes
Secretless is unable to communicate with the Kubernetes API to access the specified Kubernetes secret value.

#### Resolution
- Ensure that Secretless can access the Kubernetes server
- Connect to Kubernetes over kubectl to ensure that you have the provider works


### Specified Kubernetes secret not found
#### Symptoms
- You see an error in your Secretless logs that looks something like:
  ```
  2019/05/30 10:17:28 Secretless starting up...
  2019/05/30 10:17:28 Loading internal plugins...
  2019/05/30 10:17:28 - ConfigurationManagers: [k8s/crd configfile]
  2019/05/30 10:17:28 - ConnectionManagers: []
  2019/05/30 10:17:28 - Providers: [aws conjur env file keychain kubernetes literal vault]
  2019/05/30 10:17:28 - Handlers: [pg ssh sshagent http/aws http/basic_auth http/conjur mysql]
  2019/05/30 10:17:28 - Listeners: [http mysql pg ssh ssh-agent]
  2019/05/30 10:17:28 Completed loading internal plugins.
  2019/05/30 10:17:28 Loading external library plugins...
  2019/05/30 10:17:28 open /usr/local/lib/secretless: no such file or directory
  2019/05/30 10:17:28 Registering shutdown signal listeners...
  2019/05/30 10:17:28 Initializing configuration manager 'configfile'...
  2019/05/30 10:17:28 Trying to load ./secretless.yml...
  2019/05/30 10:17:28 Configuration file ./secretless.yml loaded
  2019/05/30 10:17:28 Configuration manager 'configfile' initialized (configSpec: '').
  2019/05/30 10:17:28 Configuration manager 'configfile' provided new configuration...
  2019/05/30 10:17:28 Reloading...
  2019/05/30 10:17:28 Initializing connection managers...
  2019/05/30 10:17:28 Initialization of plugins done.
  2019/05/30 10:17:28 Initializing the proxy...
  2019/05/30 10:17:28 Initializing health check on :5335...
  2019/05/30 10:17:28 ----------------------------
  2019/05/30 10:17:28 Initialization of health check done. You can access the endpoint at `/live` and `/ready`.
  2019/05/30 10:17:28 Starting all listeners and handlers...
  2019/05/30 10:17:28 Registering reload signal listeners...
  2019/05/30 10:17:28 mysql listener 'mysql_listener' listening at: [::]:3307
  2019/05/30 10:17:28 Shutting down 'mysql' listener...
  2019/05/30 10:17:28 Shutting down listener's handlers...
  2019/05/30 10:17:28 Starting all listeners and handlers...
  2019/05/30 10:17:28 mysql listener 'mysql_listener' listening at: [::]:3307
  2019/05/30 10:17:28 WARN: Failed to accept incoming mysql connection: %!(EXTRA *net.OpError=accept tcp [::]:3307: use of closed network connection)
  2019/05/30 10:17:35 Instantiating provider 'literal'
  2019/05/30 10:17:35 Instantiating provider 'kubernetes'
  2019/05/30 10:17:35 ERROR: Resolving variable 'mysql#password' from provider 'kubernetes' failed: could not find Kubernetes secret from 'mysql#password'
  ```
- Sample client log output messages
  ```
  ERROR: MySQL Error 2000 (HY000): #HY000ERROR: Resolving variable 'mysql#password' from provider 'kubernetes' failed: could not find Kubernetes secret from 'mysql#password'
  ```

#### Known Causes
The secret you referenced in the Secretless configuration either does not exist, or Secretless does not have access to it.

#### Resolution
- Ensure that the wanted Kubernetes secret and its identifier match the specified configuration in Secretless configuration.
- Ensure that Secretless has enough permissions to list and read the specified secret.
- Ensure that Secretless is trying to read the secret from the correct namespace.
- Connect to Kubernetes over `kubectl` to ensure that the secret is readable and accessible.


### Kubernetes secret does not contain the expected key
#### Symptoms
- You see an error in your Secretless logs that looks something like:
  ```
  2019/05/30 10:25:43 Secretless starting up...
  2019/05/30 10:25:43 Loading internal plugins...
  2019/05/30 10:25:43 - ConfigurationManagers: [k8s/crd configfile]
  2019/05/30 10:25:43 - ConnectionManagers: []
  2019/05/30 10:25:43 - Providers: [kubernetes literal vault aws conjur env file keychain]
  2019/05/30 10:25:43 - Handlers: [sshagent http/aws http/basic_auth http/conjur mysql pg ssh]
  2019/05/30 10:25:43 - Listeners: [http mysql pg ssh ssh-agent]
  2019/05/30 10:25:43 Completed loading internal plugins.
  2019/05/30 10:25:43 Loading external library plugins...
  2019/05/30 10:25:43 open /usr/local/lib/secretless: no such file or directory
  2019/05/30 10:25:43 Registering shutdown signal listeners...
  2019/05/30 10:25:43 Initializing configuration manager 'configfile'...
  2019/05/30 10:25:43 Trying to load ./secretless.yml...
  2019/05/30 10:25:43 Configuration file ./secretless.yml loaded
  2019/05/30 10:25:43 Configuration manager 'configfile' initialized (configSpec: '').
  2019/05/30 10:25:43 Initializing connection managers...
  2019/05/30 10:25:43 Configuration manager 'configfile' provided new configuration...
  2019/05/30 10:25:43 Reloading...
  2019/05/30 10:25:43 Initialization of plugins done.
  2019/05/30 10:25:43 Initializing the proxy...
  2019/05/30 10:25:43 ----------------------------
  2019/05/30 10:25:43 Registering reload signal listeners...
  2019/05/30 10:25:43 Initializing health check on :5335...
  2019/05/30 10:25:43 Initialization of health check done. You can access the endpoint at `/live` and `/ready`.
  2019/05/30 10:25:43 Starting all listeners and handlers...
  2019/05/30 10:25:43 mysql listener 'mysql_listener' listening at: [::]:3307
  2019/05/30 10:25:43 Shutting down 'mysql' listener...
  2019/05/30 10:25:43 Shutting down listener's handlers...
  2019/05/30 10:25:43 WARN: Failed to accept incoming mysql connection: %!(EXTRA *net.OpError=accept tcp [::]:3307: use of closed network connection)
  2019/05/30 10:25:43 Starting all listeners and handlers...
  2019/05/30 10:25:43 mysql listener 'mysql_listener' listening at: [::]:3307
  2019/05/30 10:25:49 Instantiating provider 'literal'
  2019/05/30 10:25:49 Instantiating provider 'kubernetes'
  2019/05/30 10:25:49 ERROR: Resolving variable 'mysql#password' from provider 'kubernetes' failed: could not find field 'password' in Kubernetes secret 'mysql'
  ```
- Sample client log output messages
  ```
  ERROR: MySQL Error 2000 (HY000): #HY000ERROR: Resolving variable 'mysql#password' from provider 'kubernetes' failed: could not find field 'password' in Kubernetes secret 'mysql'
  ```
#### Known Causes
You have provided a reference to a Kubernetes secret key in the Secretless configuration that cannot be found by Secretless.

#### Resolution
- Ensure that the wanted Kubernetes secret and its identifier match the specified configuration in Secretless configuration.
- Connect to Kubernetes over `kubectl` to ensure that the secret has the appropriate key id and a value assigned.




# Template for Adding New Troubleshooting Scenarios
Please copy/paste the template below if you are adding a new troubleshooting scenario to this wiki.

### Title
#### Symptoms
-
  ```

  ```

#### Known Causes

#### Resolution
