# Configuration

The configuration file for the SimplerAuth is located in the `config` folder, and is called `simplerauth-config.json`.

Below, you will see the descriptions of all the options in that config file.

***
### version
Do not touch that, as if you do, that will break your configuration!
***
### sessions-enabled
Default value: true  
Specifies if session feature is enabled.
***
### sessions-valid-hours
Default value: 6  
Specifies the duration in hours of how long sessions are valid.  
***
### skip-online-auth
Default value: true  
If enabled, players that are authenticated with Mojang or Microsoft account will skip the authentication.  
Works in both online and offline mode servers.
***
### password-type
Default value: local  
Specifies the password type that is set on the server.  

If set to `local`, every player will have their own password, and will have to registrate.  
If set to `global`, every player will have to enter the global password, that is set in `global-password` config parameter. 
***
### global-password
Default value: 123456  
Specifies the global password for all the players.  
That option is only active when `password-type` is set to `global`.  
***