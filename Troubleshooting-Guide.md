# Troubleshooting Configuration Problems

## Using a Secretless version that doesn't support v2 config
### Symptoms
- You see an error in your Secretless logs that looks something like this
   ```
   2019/07/01 12:42:28 Trying to load configuration file: /etc/secretless/secretless.yml
   2019/07/01 12:42:28 Failed to initialize configuration manager 'configfile': Unable to parse configuration: 'yaml: unmarshal errors:
     line 1: field version not found in type config.Config
     line 3: field services not found in type config.Config'
   ```

### Known Causes
If you are using a v2 config file with an older version of Secretless, you will see an error and Secretless will be unable to start with your config.

### Resolution
You can update your deployment to use a version of Secretless with version greater than or equal to v0.8.0 and redeploy your application.

# Troubleshooting Connector Problems

# Troubleshooting Credential Provider Problems