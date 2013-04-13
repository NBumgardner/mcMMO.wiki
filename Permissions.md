## About mcMMO and permissions
mcMMO has tons of cool features, so you might be confused as to what permissions you should grant default users and admins. Well it's actually really easy!   
[[List Of Permissions]]

### Default settings
Bukkit plugins are able to define a default setting for permission nodes. This means that if a certain permission node state is not modified by a Permissions plugin, it have this value.

For example, mcMMO has a permission node which is defaulted to any OP'ed player. Which is:   
`mcmmo.defaultsop`   
This permission is a so called "parent" permission node, this is essentially a group of permissions.

### Now what do I need to setup with permission nodes?
Well, because mcMMO has default settings for permission nodes you don't **need** to configure anything!

However, if you feel like `mcmmo.defaults` is giving users access to features of mcMMO you don't want (e.g. a certain skill you want to disable) you can easily negate this particular permission!

### My admins don't have OP, what permission should I give them?
`mcmmo.defaultsop` Implies access to all op features of mcMMO.