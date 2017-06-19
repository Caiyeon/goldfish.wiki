# Configuration

There are two types of configurations to goldfish.
1. [Deploy-time configurations](https://github.com/Caiyeon/goldfish/wiki/Configuration#deploy-time-configurations)
2. [Run-time configurations](https://github.com/Caiyeon/goldfish/wiki/Configuration#run-time-configurations)

## Deploy-time configurations
**These settings are not changeable after launch**

#### Dev
* `-dev`: goldfish will launch a local dev vault instance, and then bootstrap to it
  * This is the only command you'll need for a consistent development environment 

#### Prod
* `-config`: path to the config file. [See this sample config for details](https://github.com/Caiyeon/goldfish/blob/master/config/sample.hcl)
* `-token`: a wrapped approle secret ID. 
  * See deployment instructions for how to obtain this from vault 
  * Why must this be wrapped? See FAQ. 



## Run-time configurations
**Goldfish will read these settings every minute** from the `runtime_config` deployment config. If well-formed, goldfish will hot-reload the settings, and write back `Last Updated` field**

See the online demo for examples of these settings. Some are optional.

#### Basic [required]
* `DefaultSecretPath`: the path that is loaded by default on Secrets page
* `TransitBackend`: the transit backend that goldfish will use for encryption/decryption
* `ServerTransitKey`: the key in TransitBackend used to encrypt/decrypt user credentials. 
  * Control this tightly (preferably, only allow goldfish to access this)
* `UserTransitKey`: the key in TransitBackend used by Transit page. 
  * Individual users must be granted access to this in order to use the tool.
* `BulletinPath`: the vault generic backend path that stores bulletins to be displayed. Check the demo for an example
* `LastUpdated`: when goldfish loads configuration without error, it will try to update this with a timestamp
  * Because this can be overwritten by other operators, it should not be considered a source of truth - it's only a feedback as to whether your configuration was well formed or not

#### Slack integration [optional]
* `SlackWebhook`: if a well-formed slack incoming webhook is placed here, new policy change requests will trigger the change ID to be sent to a specified channel. No secret details from the policy will be sent this way.
* `SlackChannel`: a singular channel or user to notify. E.g. `@tonyc` or `#teamA`

#### GitHub integration [optional]
* `GithubAccessToken`: for security reasons, either lock down the goldfish config path or create a technical github user with no write privileges to generate this access token. At minimum, this access token should be able to read the repo.
* `GithubRepoOwner`: this is either the account name or the org name in which the repo is under
  * E.g. `caiyeon`
* `GithubRepo`: self-explanatory
  * E.g. `goldfish`
* `GithubPoliciesPath`: path in the repo in which the `.hcl` files reside. 
  * E.g. on goldfish repo, this would be `vagrant/policies`. 
  * Only `.hcl` files will be scanned. Currently `.json` policy files are not supported. 
  * Overwriting default policy by having a `default.hcl` file is supported. However, if a file is called `root.hcl`, it will be ignored. _Why would you ever do that??_

Note: Currently, `GithubCurrentCommit` and `GithubTargetBranch` are not used. They are draft properties for a branch and timeline restriction, which is not yet implemented. Right now, it is entirely up to unseal admins to check that the hash matches the correct branch, which they should anyway.