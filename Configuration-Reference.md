# Configuration Reference
Here you'll find documentation for Practice's config.yml, as well as for other configurations like kits.

***
# Parameters
The plugin uses Java's `String#format` method to format parameters. This means parameters are represented using this syntax:  
`%[n]$s`  
where `[n]` is the parameter ID.
So, for example,
* Parameter #1 is `%1$s`
* Parameter #2 is `%2$s`
and so on.

***

## Booleans (bool)
| Item | Description | Default |
|:----:|-------------|:-------:|
|**report**| Enable the use of the /report command | true |
|**ping**| Enable the use of the /ping command | true |
|**duel**| Enable the use of the /duel command | true |

## Errors (error)
| Item | Description | Parameters | Default |
|:----:|-------------|------------|:-------:|
|**permission**| Thrown when the user is missing the required permission to do the action. | `1`: The required/missing permission | Invalid permissions. (Missing `1`)
|**notfound**| Thrown when the plugin could not find the player specified. | `1`: The player | Could not find player `1`.
|**arena.kick**| Thrown when the player is kicked from an arena. | `1`: The reason for the kick | You have been kicked from the arena. Reason: `1`
|**arena.playernotfound**| Thrown when a player tries to spectate a player who isn't in an arena. | `1`: The player | Player `1` is not playing.
