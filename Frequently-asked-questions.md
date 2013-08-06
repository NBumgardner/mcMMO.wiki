Please read this if you have a question, it might have been answered before.

## <a name="top" href="#wiki-top">•</a>Index
1. [Why doesn't SuperBreaker insta-break Obsidian anymore!?](#wiki-superbreaker)
1. [Where can I translate mcMMO?](#wiki-translate)
1. [When will you update?](#wiki-update)
1. [How can I disable x?](#wiki-disable)
1. [How can I disable mcMMO in world x?](#wiki-worlds)
1. [How can I change my HUD?](#wiki-change_hud)
1. [How do the new Mob healthbars work?](#wiki-healthbars)

## <a name="update" href="#wiki-superbreaker">•</a>Why doesn't SuperBreaker insta-break Obsidian anymore!?
This is intended behavior, we have changed how SuperBreaker works. This ability used to instantly break blocks (including Obsidian). SuperBreaker is now adds an Enchantment- or Potion-based speed boost when Mining. This works a lot better in combination with already enchanted tools opposed to the old system.

## <a name="translate" href="#wiki-translate">•</a>Where can I translate mcMMO?
We use [GetLocalization.com](http://www.getlocalization.com/mcmmo/) for the translation of mcMMO. Create an account on [GetLocalization.com](http://www.getlocalization.com/mcmmo/) and start translating mcMMO! We will put your changes in one of the next mcMMO updates for everyone to enjoy!

## <a name="update" href="#wiki-update">•</a>When will you update mcMMO for CB x.x.x?
We will have a release build out when we feel it's finished. In the meantime you can use a [dev build](http://ci.mcmmo.info/job/mcMMO/).

## <a name="disable" href="#wiki-disable">•</a>How can  I disable feature X?
There are two ways of disabling certain features of mcMMO. The first and most used way is by giving users certain permissions, or by giving them certain negative permissions.

You can find a list of all the permission nodes [[here|List Of Permissions]].

## <a name="worlds" href="#wiki-worlds">•</a>How can I disable mcMMO in world x?
To disable mcMMO (or certain parts of mcMMO) in a specific world, you need to negate permission nodes. To disable all features you can negate the permission node `mcmmo.defaults` for that world.

You can find a list of all the permission nodes [[here|List Of Permissions]].

## <a name="change_hud" href="#wiki-change_hud">•</a>How can I change my HUD style? (Spoutcraft)
You can use `/mchud standard`, `/mchud small` or `/mchud retro` to change the HUD style. It is also possible to change your HUD style by pressing the M key. A UI will popup where you can change the HUD style as well.

## <a name="healthbars" href="#wiki-healthbars">•</a>How do the new Mob healthbars work?
"During combat, players will now see a healthbar appear over the head of hostile mobs when they are damaged.  
This healthbar will have two display options - HEARTS and BAR - which can be changed via the /mobhealth
command.

New Permissions:  
`mcmmo.mobhealthdisplay` - Allows viewing of mob health display, negate this permission node to disable health bars.  
`mcmmo.commands.mobhealth` - Allows access to the /mobhealth command

New Config Options (config.yml):  
`Mob_Healthbar.Display_Type` - the default health display type  
`Mob_Healthbar.Display_Time` - the amount of time to show health display
"