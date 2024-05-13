# Configuring command permissions in the config.yml
Open the config.yml file in `/plugins/DiscordSRV-Commands-Extension/` that was created automatically after [installing the plugin](https://github.com/DaCosySheeep/DiscordSRV-Commands-Extension/wiki/Installation).

It should look similar to this:
```
server-manager-roles: []
whitelist-manager-roles: []
whitelist-viewer-roles: []
```
Inside the [] you can place 1 or more role ids e.g. `server-manager-roles: [0000000000000]` or `whitelist-manager-roles: [00000000000, 11111111111]`

## What each permission does
### server-manager-roles
Server manager has permission to run all commands including `/stop` and `/restart`
Be careful who gets this permission!
### whitelist-manager-roles
Whitelist manager has permission to add, remove and list players on the whitelist using `/whitelist add`, `/whitelist remove` or `/whitelist list`
### whitelist-viewer-roles
Whitelist viewers have permissions to view the players in the whitelist using `/whitelist list`

# Configuring command viewability within discord
By default, all the commands are visible to everyone with permission to use application commands. 
To restrict which commands are visible to which users/roles within discord follow below steps

- Open server settings 
![image](https://github.com/DaCosySheeep/DiscordSRV-Commands-Extension/assets/119451670/be141c03-9e36-4794-954a-e0b6fc1d35d4)
![image](https://github.com/DaCosySheeep/DiscordSRV-Commands-Extension/assets/119451670/6a86807e-5d5a-4d20-87e2-953183f88e74)
- Open integrations
![image](https://github.com/DaCosySheeep/DiscordSRV-Commands-Extension/assets/119451670/f7cb4ab9-61c3-42c2-8670-c6e0be9f3dc1)
- Open the discord bot
![image](https://github.com/DaCosySheeep/DiscordSRV-Commands-Extension/assets/119451670/6ed70232-918e-41c9-b206-d6b8df388737)
- Adjust permissions for commands accordingly