This list covers every permission explicitly or implicitly used by mcMMO. Within, you will find detailed explanations of each permissions' effects, as well as a list of permissions with children, and what those children are. Each list is in fully alphabetical order, which should allow for easy perusal.

## A Note on PermissionsEx
While mcMMO will work with PermissionsEx, we would like to note that we do not support its use. More specifically, we do not support the use of any permissions with an asterisk (the * character) in them. This is due to how PermissionsEx treats such permissions. If you use that character, it has the alarming tendency to treat any child permission as automatically inherited by that parent, regardless of whether or not you have subsequently denied that child permission. Note that while we have explicitly defined permissions with * characters in them, these permissions all inherit a related permission that replaces the asterisk with the word all. If you are using PermissionsEx, we highly recommend that if you must use such a permission, you use the ones that end in .all rather than the ones that end with an asterisk. This will not trigger the same effect, and will thus allow you to properly deny any child permissions you do not want players to have access to.

## Base Permissions
These permission nodes are used to determine whether or not a player has access to specific features of mcMMO. While some of these permissions may have children, they are all explicitly checked by some part of the plugin. Parent permissions will be covered by another section.

<table>
<tr><th>Permission Node</th><th>Default</th><th>Effect</th></tr>
<tr><td><code>mcmmo.ability.acrobatics.dodge</code></td><td>Everyone</td><td>Allows access to the acrobatics ability [[Dodge|Acrobatics]].</td></tr>
<tr><td><code>mcmmo.ability.acrobatics.gracefulroll</code></td><td>Everyone</td><td>Allows access to the acrobatics ability [[Graceful Roll|Acrobatics]].</td></tr>
<tr><td><code>mcmmo.ability.acrobatics.roll</code></td><td>Everyone</td><td>Allows access to the acrobatics ability [[Roll|Acrobatics]].</td></tr>
<tr><td><code>mcmmo.ability.archery.bonusdamage</code></td><td>Everyone</td><td>Allows access to the archery ability [[Skill Shot|Archery]].</td></tr>
<tr><td><code>mcmmo.ability.archery.daze</code></td><td>Everyone</td><td>Allows access to the archery ability [[Daze|Archery]].</td></tr>
<tr><td><code>mcmmo.ability.archery.trackarrows</code></td><td>Everyone</td><td>Allows access to the archery ability [[Arrow Retrieval|Archery]].</td></tr>
<tr><td><code>mcmmo.ability.axes.bonusdamage</code></td><td>Everyone</td><td>Allows access to the axes ability [[Axe Mastery|Axes]].</td></tr>
<tr><td><code>mcmmo.ability.axes.criticalhit</code></td><td>Everyone</td><td>Allows access to the axes ability [[Critical Strikes|Axes]].</td></tr>
<tr><td><code>mcmmo.ability.axes.greaterimpact</code></td><td>Everyone</td><td>Allows access to the axes ability [[Greater Impact|Axes]].</td></tr>
<tr><td><code>mcmmo.ability.axes.impact</code></td><td>Everyone</td><td>Allows access to the axes ability [[Armor Impact|Axes]].</td></tr>
<tr><td><code>mcmmo.ability.axes.skullsplitter</code></td><td>Everyone</td><td>Allows access to the axes ability [[Skull Splitter|Axes]].</td></tr>
<tr><td><code>mcmmo.ability.excavation.gigadrillbreaker</code></td><td>Everyone</td><td>Allows access to the excavation ability [[Giga Drill Breaker|Excavation]].</td></tr>
<tr><td><code>mcmmo.ability.excavation.treasures</code></td><td>Everyone</td><td>Allows access to the excavation ability [[Treasure Hunter|Excavation]].</td></tr>
<tr><td><code>mcmmo.ability.fishing.fishermansdiet</code></td><td>Everyone</td><td>Allows access to the fishing ability [[Fisherman's Diet|Fishing]].</td></tr>
<tr><td><code>mcmmo.ability.fishing.magic</code></td><td>Everyone</td><td>Allows access to the fishing ability [[Magic Hunter|Fishing]]. Has no effect if the player does not have access to the fishing ability [[Treasure Hunter|Fishing]].</td></tr>
<tr><td><code>mcmmo.ability.fishing.shakemob</code></td><td>Everyone</td><td>Allows access to the fishing ability [[Shake|Fishing]].</td></tr>
<tr><td><code>mcmmo.ability.fishing.treasures</code></td><td>Everyone</td><td>Allows access to the fishing ability [[Treasure Hunter|Fishing]].</td></tr>
<tr><td><code>mcmmo.ability.fishing.vanillaxpboost</code></td><td>Everyone</td><td>Allows players to gain enchanting experience from fishing.</td></tr>
<tr><td><code>mcmmo.ability.herbalism.doubledrops</code></td><td>Everyone</td><td>Allows access to the herbalism ability [[Double Drops|Herbalism]].</td></tr>
<tr><td><code>mcmmo.ability.herbalism.farmersdiet</code></td><td>Everyone</td><td>Allows access to the herbalism ability [[Farmer's Diet|Herbalism]].</td></tr>
<tr><td><code>mcmmo.ability.herbalism.greenterra</code></td><td>Everyone</td><td>Allows access to the herbalism ability [[Green Terra|Herbalism]].</td></tr>
<tr><td><code>mcmmo.ability.herbalism.greenthumbblocks</code></td><td>Everyone</td><td>Allows access to the herbalism ability [[Green Thumb|Herbalism]] for carrots.</td></tr>
<tr><td><code>mcmmo.ability.herbalism.greenthumbcarrots</code></td><td>Everyone</td><td>Allows access to the herbalism ability [[Green Thumb|Herbalism]] for wheat.</td></tr>
<tr><td><code>mcmmo.ability.herbalism.greenthumbcocoa</code></td><td>Everyone</td><td>Allows access to the herbalism ability [[Green Thumb|Herbalism]] for cocoa.</td></tr>
<tr><td><code>mcmmo.ability.herbalism.greenthumbnetherwart</code></td><td>Everyone</td><td>Allows access to the herbalism ability [[Green Thumb|Herbalism]] for netherwart.</td></tr>
<tr><td><code>mcmmo.ability.herbalism.greenthumbpotatoes</code></td><td>Everyone</td><td>Allows access to the herbalism ability [[Green Thumb|Herbalism]] for potatoes.</td></tr>
<tr><td><code>mcmmo.ability.herbalism.greenthumbwheat</code></td><td>Everyone</td><td>Allows access to the herbalism ability [[Green Thumb|Herbalism]] for wheat.</td></tr>
<tr><td><code>mcmmo.ability.herbalism.hylianluck</code></td><td>Everyone</td><td>Allows access to the herbalism ability [[Hylian Luck|Herbalism]].</td></tr>
<tr><td><code>mcmmo.ability.mining.blastmining.biggerbombs</code></td><td>Everyone</td><td>Allows access to the mining ability [[Bigger Bombs|Mining]].</td></tr>
<tr><td><code>mcmmo.ability.mining.blastmining.demolitionsexpertise</code></td><td>Everyone</td><td>Allows access to the mining ability [[Demolitions Expertise|Mining]].</td></tr>
<tr><td><code>mcmmo.ability.mining.blastmining.detonate</code></td><td>Everyone</td><td>Allows access to the mining ability [[Blast Mining|Mining]].</td></tr>
<tr><td><code>mcmmo.ability.mining.doubledrops</code></td><td>Everyone</td><td>Allows access to the mining ability [[Double Drops|Mining]].</td></tr>
<tr><td><code>mcmmo.ability.mining.superbreaker</code></td><td>Everyone</td><td>Allows access to the mining ability [[Super Breaker|Mining]].</td></tr>
<tr><td><code>mcmmo.ability.repair.arcaneforging</code></td><td>Everyone</td><td>Allows access to the repair ability [[Arcane Forging|Repair]].</td></tr>
<tr><td><code>mcmmo.ability.repair.armorrepair</code></td><td>Everyone</td><td>Allows players to repair armor. Lack of this permission prevents the repair of any armor, regardless of whether or not the player has the material-based permissions.</td></tr>
<tr><td><code>mcmmo.ability.repair.diamondrepair</code></td><td>Everyone</td><td>Allows players to repair diamond tools and armor.</td></tr>
<tr><td><code>mcmmo.ability.repair.goldrepair</code></td><td>Everyone</td><td>Allows players to repair gold tools and armor.</td></tr>
<tr><td><code>mcmmo.ability.repair.ironrepair</code></td><td>Everyone</td><td>Allows players to repair iron tools and armor.</td></tr>
<tr><td><code>mcmmo.ability.repair.leatherrepair</code></td><td>Everyone</td><td>Allows players to repair leather armor.</td></tr>
<tr><td><code>mcmmo.ability.repair.othermaterialrepair</code></td><td>Everyone</td><td>Allows players to repair items in the mod config with no material, the material other, an invalid material, or a material that does not have a specific permission.</td></tr>
<tr><td><code>mcmmo.ability.repair.otherrepair</code></td><td>Everyone</td><td>Allows players to repair items in the mod config with no type, the type other, an invalid type, or a type aside from tools or armor.</td></tr>
<tr><td><code>mcmmo.ability.repair.repairbonus</code></td><td>Everyone</td><td>Allows access to the repair ability [[Super Repair|Repair]].</td></tr>
<tr><td><code>mcmmo.ability.repair.repairmastery</code></td><td>Everyone</td><td>Allows access to the repair ability [[Repair Mastery|Repair]].</td></tr>
<tr><td><code>mcmmo.ability.repair.salvage</code></td><td>Everyone</td><td>Allows access to the repair ability [[Salvage|Repair]].</td></tr>
<tr><td><code>mcmmo.ability.repair.stonerepair</code></td><td>Everyone</td><td>Allows players to repair stone tools.</td></tr>
<tr><td><code>mcmmo.ability.repair.stringrepair</code></td><td>Everyone</td><td>Allows players to repair bows and fishing rods.</td></tr>
<tr><td><code>mcmmo.ability.repair.toolrepair</code></td><td>Everyone</td><td>Allows players to repair tools. Lack of this permission prevents the repair of any tool, regardless of whether or not the player has the material-based permissions.</td></tr>
<tr><td><code>mcmmo.ability.repair.woodrepair</code></td><td>Everyone</td><td>Allows players to repair wood tools.</td></tr>
<tr><td><code>mcmmo.ability.smelting.fluxmining</code></td><td>Everyone</td><td>Allows access to the smelting ability [[Flux Mining|Smelting]].</td></tr>
<tr><td><code>mcmmo.ability.smelting.fuelefficiency</code></td><td>Everyone</td><td>Allows access to the smelting ability [[Fuel Efficiency|Smelting]].</td></tr>
<tr><td><code>mcmmo.ability.smelting.secondsmelt</code></td><td>Everyone</td><td>Allows access to the smelting ability [[Second Smelt|Smelting]].</td></tr>
<tr><td><code>mcmmo.ability.smelting.vanillaxpboost</code></td><td>Everyone</td><td>Allows players to receive boosted enchanting experience from smelting.</td></tr>
<tr><td><code>mcmmo.ability.swords.bleed</code></td><td>Everyone</td><td>Allows access to the swords ability [[Bleed|Swords]].</td></tr>
<tr><td><code>mcmmo.ability.swords.counterattack</code></td><td>Everyone</td><td>Allows access to the swords ability [[Counter Attack|Swords]].</td></tr>
<tr><td><code>mcmmo.ability.swords.serratedstrikes</code></td><td>Everyone</td><td>Allows access to the swords ability [[Serrated Strikes|Swords]].</td></tr>
<tr><td><code>mcmmo.ability.taming.beastlore</code></td><td>Everyone</td><td>Allows access to the taming ability [[Beast Lore|Taming]].</td></tr>
<tr><td><code>mcmmo.ability.taming.callofthewild</code></td><td>Everyone</td><td>Allows access to the taming ability [[Call of the Wild|Taming]].</td></tr>
<tr><td><code>mcmmo.ability.taming.environmentallyaware</code></td><td>Everyone</td><td>Allows access to the taming ability [[Environmentally Aware|Taming]].</td></tr>
<tr><td><code>mcmmo.ability.taming.fastfoodservice</code></td><td>Everyone</td><td>Allows access to the taming ability [[Fast Food Service|Taming]].</td></tr>
<tr><td><code>mcmmo.ability.taming.gore</code></td><td>Everyone</td><td>Allows access to the taming ability [[Gore|Taming]].</td></tr>
<tr><td><code>mcmmo.ability.taming.sharpenedclaws</code></td><td>Everyone</td><td>Allows access to the taming ability [[Sharpened Claws|Taming]].</td></tr>
<tr><td><code>mcmmo.ability.taming.shockproof</code></td><td>Everyone</td><td>Allows access to the taming ability [[Shock Proof|Taming]].</td></tr>
<tr><td><code>mcmmo.ability.taming.thickfur</code></td><td>Everyone</td><td>Allows access to the taming ability [[Thick Fur|Taming]].</td></tr>
<tr><td><code>mcmmo.ability.unarmed.berserk</code></td><td>Everyone</td><td>Allows access to the unarmed ability [[Berserk|Unarmed]].</td></tr>
<tr><td><code>mcmmo.ability.unarmed.bonusdamage</code></td><td>Everyone</td><td>Allows access to the unarmed ability [[Iron Arm Style|Unarmed]].</td></tr>
<tr><td><code>mcmmo.ability.unarmed.deflect</code></td><td>Everyone</td><td>Allows access to the unarmed ability [[Arrow Deflect|Unarmed]].</td></tr>
<tr><td><code>mcmmo.ability.unarmed.disarm</code></td><td>Everyone</td><td>Allows access to the unarmed ability [[Disarm|Unarmed]].</td></tr>
<tr><td><code>mcmmo.ability.unarmed.irongrip</code></td><td>Everyone</td><td>Allows access to the unarmed ability [[Iron Grip|Unarmed]].</td></tr>
<tr><td><code>mcmmo.ability.woodcutting.doubledrops</code></td><td>Everyone</td><td>Allows players to receive double drops when woodcutting.</td></tr>
<tr><td><code>mcmmo.ability.woodcutting.leafblower</code></td><td>Everyone</td><td>Allows access to the woodcutting ability [[Leaf Blower|Woodcutting]].</td></tr>
<tr><td><code>mcmmo.ability.woodcutting.treefeller</code></td><td>Everyone</td><td>Allows access to the woodcutting ability [[Tree Feller|Woodcutting]].</td></tr>
<tr><td><code>mcmmo.bypass.arcanebypass</code></td><td>False</td><td>Allows a user to bypass [[Arcane Repair|Repair]] so that they will never lose or damage enchantments.</td></tr>
<tr><td><code>mcmmo.bypass.hardcoremode</code></td><td>False</td><td>Allows a user to bypass the negative penalties of hardcore mode.</td></tr>
<tr><td><code>mcmmo.chat.adminchat</code></td><td>Op</td><td>Allows access to admin chat.</td></tr>
<tr><td><code>mcmmo.chat.partychat</code></td><td>Op</td><td>Allows access to party chat.</td></tr>
<tr><td><code>mcmmo.commands.acrobatics</code></td><td>Everyone</td><td>Allows access to the [[acrobatics|Acrobatics]] command.</td></tr>
<tr><td><code>mcmmo.commands.addlevels</code></td><td>Op</td><td>Allows access to the addlevels command.</td></tr>
<tr><td><code>mcmmo.commands.addlevels.others</code></td><td>Op</td><td>Allows access to use the addlevels command on other players. Will not work without access to the basic addlevels command.</td></tr>
<tr><td><code>mcmmo.commands.addxp</code></td><td>Op</td><td>Allows access to the addxp command.</td></tr>
<tr><td><code>mcmmo.commands.addxp.others</code></td><td>Op</td><td>Allows access to use the addxp command on other players. Will not work without access to the basic addxp command.</td></tr>
<tr><td><code>mcmmo.commands.archery</code></td><td>Everyone</td><td>Allows access to the [[archery|Archery]] command.</td></tr>
<tr><td><code>mcmmo.commands.axes</code></td><td>Everyone</td><td>Allows access to the [[axes|Axes]] command.</td></tr>
<tr><td><code>mcmmo.commands.excavation</code></td><td>Everyone</td><td>Allows access to the [[excavation|Excavation]] command.</td></tr>
<tr><td><code>mcmmo.commands.fishing</code></td><td>Everyone</td><td>Allows access to the [[fishing|Fishing]] command.</td></tr>
<tr><td><code>mcmmo.commands.herbalism</code></td><td>Everyone</td><td>Allows access to the [[herbalism|Herbalism]] command.</td></tr>
<tr><td><code>mcmmo.commands.inspect</code></td><td>Everyone</td><td>Allows access to the inspect command.</td></tr>
<tr><td><code>mcmmo.commands.inspect.far</code></td><td>Op</td><td>Allows access to use the inspect command on far players. Will not work without access to the basic inspect command.</td></tr>
<tr><td><code>mcmmo.commands.inspect.offline</code></td><td>Op</td><td>Allows access to use the inspect command on offline players. Will not work without access to the basic inspect command.</td></tr>
<tr><td><code>mcmmo.commands.mcability</code></td><td>Everyone</td><td>Allows access to the mcability command.</td></tr>
<tr><td><code>mcmmo.commands.mcability.others</code></td><td>Op</td><td>Allows access to use the mcability command on other players. Will not work without access to the basic mcability command.</td></tr>
<tr><td><code>mcmmo.commands.mcc</code></td><td>Everyone</td><td>Allows access to the mcc command.</td></tr>
<tr><td><code>mcmmo.commands.mcgod</code></td><td>Op</td><td>Allows access to the mcgod command.</td></tr>
<tr><td><code>mcmmo.commands.mcgod.others</code></td><td>Op</td><td>Allows access to use the mcgod command on other players. Will not work without access to the basic mcgod command.</td></tr>
<tr><td><code>mcmmo.commands.mchud</code></td><td>Everyone</td><td>Allows access to the mchud command.</td></tr>
<tr><td><code>mcmmo.commands.mcmmo</code></td><td>Everyone</td><td>Allows access to the mcmmo command.</td></tr>
<tr><td><code>mcmmo.commands.mcpurge</code></td><td>Op</td><td>Allows access to the mcpurge command.</td></tr>
<tr><td><code>mcmmo.commands.mcrank</code></td><td>Everyone</td><td>Allows access to the mcrank command.</td></tr>
<tr><td><code>mcmmo.commands.mcrank.others</code></td><td>Op</td><td>Allows access to use the mcrank command on other players. Will not work without access to the basic mcrank command.</td></tr>
<tr><td><code>mcmmo.commands.mcrank.others.far</code></td><td>Op</td><td>Allows access to use the mcrank command on far players. Will not work without access to the basic mcrank command.</td></tr>
<tr><td><code>mcmmo.commands.mcrank.others.offline</code></td><td>Op</td><td>Allows access to use the mcrank command on offline players. Will not work without access to the basic mcrank command.</td></tr>
<tr><td><code>mcmmo.commands.mcrefresh</code></td><td>Op</td><td>Allows access to the mcrefresh command.</td></tr>
<tr><td><code>mcmmo.commands.mcrefresh.others</code></td><td>Op</td><td>Allows access to use the mcrefresh command on other players. Will not work without access to the basic mcrefresh command.</td></tr>
<tr><td><code>mcmmo.commands.mcremove</code></td><td>Op</td><td>Allows access to the mcremove command.</td></tr>
<tr><td><code>mcmmo.commands.mcstats</code></td><td>Everyone</td><td>Allows access to the mcstats command.</td></tr>
<tr><td><code>mcmmo.commands.mctop</code></td><td>Everyone</td><td>Allows access to the mctop command.</td></tr>
<tr><td><code>mcmmo.commands.mctop.acrobatics</code></td><td>Everyone</td><td>Allows access to the mctop command for [[acrobatics|Acrobatics]]. Will not work without access to the basic mctop command.</td></tr>
<tr><td><code>mcmmo.commands.mctop.archery</code></td><td>Everyone</td><td>Allows access to the mctop command for [[archery|Archery]]. Will not work without access to the basic mctop command.</td></tr>
<tr><td><code>mcmmo.commands.mctop.axes</code></td><td>Everyone</td><td>Allows access to the mctop command for [[axes|Axes]]. Will not work without access to the basic mctop command.</td></tr>
<tr><td><code>mcmmo.commands.mctop.excavation</code></td><td>Everyone</td><td>Allows access to the mctop command for [[excavation|Excavation]]. Will not work without access to the basic mctop command.</td></tr>
<tr><td><code>mcmmo.commands.mctop.fishing</code></td><td>Everyone</td><td>Allows access to the mctop command for [[fishing|Fishing]]. Will not work without access to the basic mctop command.</td></tr>
<tr><td><code>mcmmo.commands.mctop.herbalism</code></td><td>Everyone</td><td>Allows access to the mctop command for [[herbalism|Herbalism]]. Will not work without access to the basic mctop command.</td></tr>
<tr><td><code>mcmmo.commands.mctop.mining</code></td><td>Everyone</td><td>Allows access to the mctop command for [[mining|Mining]]. Will not work without access to the basic mctop command.</td></tr>
<tr><td><code>mcmmo.commands.mctop.repair</code></td><td>Everyone</td><td>Allows access to the mctop command for [[repair|Repair]]. Will not work without access to the basic mctop command.</td></tr>
<tr><td><code>mcmmo.commands.mctop.smelting</code></td><td>Everyone</td><td>Allows access to the mctop command for [[smelting|Smelting]]. Will not work without access to the basic mctop command.</td></tr>
<tr><td><code>mcmmo.commands.mctop.swords</code></td><td>Everyone</td><td>Allows access to the mctop command for [[swords|Swords]]. Will not work without access to the basic mctop command.</td></tr>
<tr><td><code>mcmmo.commands.mctop.taming</code></td><td>Everyone</td><td>Allows access to the mctop command for [[taming|Taming]]. Will not work without access to the basic mctop command.</td></tr>
<tr><td><code>mcmmo.commands.mctop.unarmed</code></td><td>Everyone</td><td>Allows access to the mctop command for [[unarmed|Unarmed]]. Will not work without access to the basic mctop command.</td></tr>
<tr><td><code>mcmmo.commands.mctop.woodcutting</code></td><td>Everyone</td><td>Allows access to the mctop command for [[woodcutting|Woodcutting]]. Will not work without access to the basic mctop command.</td></tr>
<tr><td><code>mcmmo.commands.mining</code></td><td>Everyone</td><td>Allows access to the [[mining|Mining]] command.</td></tr>
<tr><td><code>mcmmo.commands.mmoedit</code></td><td>Op</td><td>Allows access to the mmoedit command.</td></tr>
<tr><td><code>mcmmo.commands.mmoedit.others</code></td><td>Op</td><td>Allows access to use the mmoedit command on other players. Will not work without access to the mmoedit command.</td></tr>
<tr><td><code>mcmmo.commands.mmoupdate</code></td><td>Op</td><td>Allows access to the mmoupdate command.</td></tr>
<tr><td><code>mcmmo.commands.party</code></td><td>Everyone</td><td>Allows access to the party command.</td></tr>
<tr><td><code>mcmmo.commands.party.accept</code></td><td>Everyone</td><td>Allows access to the party accept command. Will not work without access to the basic party command.</td></tr>
<tr><td><code>mcmmo.commands.party.create</code></td><td>Everyone</td><td>Allows access to the party create command. Will not work without access to the basic party command.</td></tr>
<tr><td><code>mcmmo.commands.party.disband</code></td><td>Everyone</td><td>Allows access to the party disband command. Will not work without access to the basic party command.</td></tr>
<tr><td><code>mcmmo.commands.party.expshare</code></td><td>Everyone</td><td>Allows access to the party expshare command. Will not work without access to the basic party command.</td></tr>
<tr><td><code>mcmmo.commands.party.invite</code></td><td>Everyone</td><td>Allows access to the party invite command. Will not work without access to the basic party command.</td></tr>
<tr><td><code>mcmmo.commands.party.itemshare</code></td><td>Everyone</td><td>Allows access to the party itemshare command. Will not work without access to the basic party command.</td></tr>
<tr><td><code>mcmmo.commands.party.join</code></td><td>Everyone</td><td>Allows access to the party join command. Will not work without access to the basic party command.</td></tr>
<tr><td><code>mcmmo.commands.party.kick</code></td><td>Everyone</td><td>Allows access to the party kick command. Will not work without access to the basic party command.</td></tr>
<tr><td><code>mcmmo.commands.party.lock</code></td><td>Everyone</td><td>Allows access to the party lock command. Will not work without access to the basic party command.</td></tr>
<tr><td><code>mcmmo.commands.party.owner</code></td><td>Everyone</td><td>Allows access to the party owner command. Will not work without access to the basic party command.</td></tr>
<tr><td><code>mcmmo.commands.party.password</code></td><td>Everyone</td><td>Allows access to the party password command. Will not work without access to the basic party command.</td></tr>
<tr><td><code>mcmmo.commands.party.quit</code></td><td>Everyone</td><td>Allows access to the party quit command. Will not work without access to the basic party command.</td></tr>
<tr><td><code>mcmmo.commands.party.rename</code></td><td>Everyone</td><td>Allows access to the party rename command. Will not work without access to the basic party command.</td></tr>
<tr><td><code>mcmmo.commands.party.unlock</code></td><td>Everyone</td><td>Allows access to the party unlock command. Will not work without access to the basic party command.</td></tr>
<tr><td><code>mcmmo.commands.ptp</code></td><td>Everyone</td><td>Allows access to the ptp command.</td></tr>
<tr><td><code>mcmmo.commands.ptp.accept</code></td><td>Everyone</td><td>Allows access to the ptp accept command. Will not work without access to the basic ptp command.</td></tr>
<tr><td><code>mcmmo.commands.ptp.acceptall</code></td><td>Everyone</td><td>Allows access to the ptp acceptall command. Will not work without access to the basic ptp command.</td></tr>
<tr><td><code>mcmmo.commands.ptp.toggle</code></td><td>Everyone</td><td>Allows access to the ptp toggle command. Will not work without access to the basic ptp command.</td></tr>
<tr><td><code>mcmmo.commands.ptp.world.[[Worldname]</code></td><td>Op</td><td>Allows access to use the ptp command to teleport to, from, or within the world specified by [[Worldname]. Will not work without access to the basic ptp command. Not checked by default, checks can be enabled in the config.</td></tr>
<tr><td><code>mcmmo.commands.repair</code></td><td>Everyone</td><td>Allows access to the [[repair|Repair]] command.</td></tr>
<tr><td><code>mcmmo.commands.skillreset</code></td><td>Op</td><td>Allows access to the skillreset command.</td></tr>
<tr><td><code>mcmmo.commands.skillreset.acrobatics</code></td><td>Op</td><td>Allows access to use the skillreset command on [[acrobatics|Acrobatics]]. Will not work without access to the basic skillreset command.</td></tr>
<tr><td><code>mcmmo.commands.skillreset.archery</code></td><td>Op</td><td>Allows access to use the skillreset command on [[archery|Archery]]. Will not work without access to the basic skillreset command.</td></tr>
<tr><td><code>mcmmo.commands.skillreset.axes</code></td><td>Op</td><td>Allows access to use the skillreset command on [[axes|Axes]]. Will not work without access to the basic skillreset command.</td></tr>
<tr><td><code>mcmmo.commands.skillreset.excavation</code></td><td>Op</td><td>Allows access to use the skillreset command on [[excavation|Excavation]]. Will not work without access to the basic skillreset command.</td></tr>
<tr><td><code>mcmmo.commands.skillreset.fishing</code></td><td>Op</td><td>Allows access to use the skillreset command on [[fishing|Fishing]]. Will not work without access to the basic skillreset command.</td></tr>
<tr><td><code>mcmmo.commands.skillreset.herbalism</code></td><td>Op</td><td>Allows access to use the skillreset command on [[herbalism|Herbalism]]. Will not work without access to the basic skillreset command.</td></tr>
<tr><td><code>mcmmo.commands.skillreset.mining</code></td><td>Op</td><td>Allows access to use the skillreset command on [[mining|Mining]]. Will not work without access to the basic skillreset command.</td></tr>
<tr><td><code>mcmmo.commands.skillreset.others</code></td><td>Op</td><td>Allows access to use the skillreset command on other players.</td></tr>
<tr><td><code>mcmmo.commands.skillreset.others.acrobatics</code></td><td>Op</td><td>Allows access to use the skillreset command on another player's [[acrobatics|Acrobatics]] skill. Will not work without access to the basic skillreset command and the ability to use the skillreset command on other players.</td></tr>
<tr><td><code>mcmmo.commands.skillreset.others.archery</code></td><td>Op</td><td>Allows access to use the skillreset command on another player's [[archery|Archery]] skill. Will not work without access to the basic skillreset command and the ability to use the skillreset command on other players.</td></tr>
<tr><td><code>mcmmo.commands.skillreset.others.axes</code></td><td>Op</td><td>Allows access to use the skillreset command on another player's [[axes|Axes]] skill. Will not work without access to the basic skillreset command and the ability to use the skillreset command on other players.</td></tr>
<tr><td><code>mcmmo.commands.skillreset.others.excavation</code></td><td>Op</td><td>Allows access to use the skillreset command on another player's [[excavation|Excavation]] skill. Will not work without access to the basic skillreset command and the ability to use the skillreset command on other players.</td></tr>
<tr><td><code>mcmmo.commands.skillreset.others.fishing</code></td><td>Op</td><td>Allows access to use the skillreset command on another player's [[fishing|Fishing]] skill. Will not work without access to the basic skillreset command and the ability to use the skillreset command on other players.</td></tr>
<tr><td><code>mcmmo.commands.skillreset.others.herbalism</code></td><td>Op</td><td>Allows access to use the skillreset command on another player's [[herbalism|Herbalism]] skill. Will not work without access to the basic skillreset command and the ability to use the skillreset command on other players.</td></tr>
<tr><td><code>mcmmo.commands.skillreset.others.mining</code></td><td>Op</td><td>Allows access to use the skillreset command on another player's [[mining|Mining]] skill. Will not work without access to the basic skillreset command and the ability to use the skillreset command on other players.</td></tr>
<tr><td><code>mcmmo.commands.skillreset.others.repair</code></td><td>Op</td><td>Allows access to use the skillreset command on another player's [[repair|Repair]] skill. Will not work without access to the basic skillreset command and the ability to use the skillreset command on other players.</td></tr>
<tr><td><code>mcmmo.commands.skillreset.others.smelting</code></td><td>Op</td><td>Allows access to use the skillreset command on another player's [[smelting|Smelting]] skill. Will not work without access to the basic skillreset command and the ability to use the skillreset command on other players.</td></tr>
<tr><td><code>mcmmo.commands.skillreset.others.swords</code></td><td>Op</td><td>Allows access to use the skillreset command on another player's [[swords|Swords]] skill. Will not work without access to the basic skillreset command and the ability to use the skillreset command on other players.</td></tr>
<tr><td><code>mcmmo.commands.skillreset.others.taming</code></td><td>Op</td><td>Allows access to use the skillreset command on another player's [[taming|Taming]] skill. Will not work without access to the basic skillreset command and the ability to use the skillreset command on other players.</td></tr>
<tr><td><code>mcmmo.commands.skillreset.others.unarmed</code></td><td>Op</td><td>Allows access to use the skillreset command on another player's [[unarmed|Unarmed]] skill. Will not work without access to the basic skillreset command and the ability to use the skillreset command on other players.</td></tr>
<tr><td><code>mcmmo.commands.skillreset.others.woodcutting</code></td><td>Op</td><td>Allows access to use the skillreset command on another player's [[woodcutting|Woodcutting]] skill. Will not work without access to the basic skillreset command and the ability to use the skillreset command on other players.</td></tr>
<tr><td><code>mcmmo.commands.skillreset.repair</code></td><td>Op</td><td>Allows access to use the skillreset command on [[repair|Repair]]. Will not work without access to the basic skillreset command.</td></tr>
<tr><td><code>mcmmo.commands.skillreset.smelting</code></td><td>Op</td><td>Allows access to use the skillreset command on [[smelting|Smelting]]. Will not work without access to the basic skillreset command.</td></tr>
<tr><td><code>mcmmo.commands.skillreset.swords</code></td><td>Op</td><td>Allows access to use the skillreset command on [[swords|Swords]]. Will not work without access to the basic skillreset command.</td></tr>
<tr><td><code>mcmmo.commands.skillreset.taming</code></td><td>Op</td><td>Allows access to use the skillreset command on [[taming|Taming]]. Will not work without access to the basic skillreset command.</td></tr>
<tr><td><code>mcmmo.commands.skillreset.unarmed</code></td><td>Op</td><td>Allows access to use the skillreset command on [[unarmed|Unarmed]]. Will not work without access to the basic skillreset command.</td></tr>
<tr><td><code>mcmmo.commands.skillreset.woodcutting</code></td><td>Op</td><td>Allows access to use the skillreset command on [[woodcutting|Woodcutting]]. Will not work without access to the basic skillreset command.</td></tr>
<tr><td><code>mcmmo.commands.smelting</code></td><td>Everyone</td><td>Allows access to the [[smelting|Smelting]] command.</td></tr>
<tr><td><code>mcmmo.commands.swords</code></td><td>Everyone</td><td>Allows access to the [[swords|Swords]] command.</td></tr>
<tr><td><code>mcmmo.commands.taming</code></td><td>Everyone</td><td>Allows access to the [[taming|Taming]] command.</td></tr>
<tr><td><code>mcmmo.commands.unarmed</code></td><td>Everyone</td><td>Allows access to the [[unarmed|Unarmed]] command.</td></tr>
<tr><td><code>mcmmo.commands.woodcutting</code></td><td>Everyone</td><td>Allows access to the [[woodcutting|Woodcutting]] command.</td></tr>
<tr><td><code>mcmmo.commands.xplock</code></td><td>Everyone</td><td>Allows access to the xplock command.</td></tr>
<tr><td><code>mcmmo.commands.xplock.acrobatics</code></td><td>Everyone</td><td>Allows access to use the xplock command on [[acrobatics|Acrobatics]]. Will not work without access to the basic xplock command.</td></tr>
<tr><td><code>mcmmo.commands.xplock.archery</code></td><td>Everyone</td><td>Allows access to use the xplock command on [[archery|Archery]]. Will not work without access to the basic xplock command.</td></tr>
<tr><td><code>mcmmo.commands.xplock.axes</code></td><td>Everyone</td><td>Allows access to use the xplock command on [[axes|Axes]]. Will not work without access to the basic xplock command.</td></tr>
<tr><td><code>mcmmo.commands.xplock.excavation</code></td><td>Everyone</td><td>Allows access to use the xplock command on [[excavation|Excavation]]. Will not work without access to the basic xplock command.</td></tr>
<tr><td><code>mcmmo.commands.xplock.fishing</code></td><td>Everyone</td><td>Allows access to use the xplock command on [[fishing|Fishing]]. Will not work without access to the basic xplock command.</td></tr>
<tr><td><code>mcmmo.commands.xplock.herbalism</code></td><td>Everyone</td><td>Allows access to use the xplock command on [[herbalism|Herbalism]]. Will not work without access to the basic xplock command.</td></tr>
<tr><td><code>mcmmo.commands.xplock.mining</code></td><td>Everyone</td><td>Allows access to use the xplock command on [[mining|Mining]]. Will not work without access to the basic xplock command.</td></tr>
<tr><td><code>mcmmo.commands.xplock.repair</code></td><td>Everyone</td><td>Allows access to use the xplock command on [[repair|Repair]]. Will not work without access to the basic xplock command.</td></tr>
<tr><td><code>mcmmo.commands.xplock.smelting</code></td><td>Everyone</td><td>Allows access to use the xplock command on [[smelting|Smelting]]. Will not work without access to the basic xplock command.</td></tr>
<tr><td><code>mcmmo.commands.xplock.swords</code></td><td>Everyone</td><td>Allows access to use the xplock command on [[swords|Swords]]. Will not work without access to the basic xplock command.</td></tr>
<tr><td><code>mcmmo.commands.xplock.taming</code></td><td>Everyone</td><td>Allows access to use the xplock command on [[taming|Taming]]. Will not work without access to the basic xplock command.</td></tr>
<tr><td><code>mcmmo.commands.xplock.unarmed</code></td><td>Everyone</td><td>Allows access to use the xplock command on [[unarmed|Unarmed]]. Will not work without access to the basic xplock command.</td></tr>
<tr><td><code>mcmmo.commands.xplock.woodcutting</code></td><td>Everyone</td><td>Allows access to use the xplock command on [[woodcutting|Woodcutting]]. Will not work without access to the basic xplock command.</td></tr>
<tr><td><code>mcmmo.commands.xprate</code></td><td>Op</td><td>Allows access to the xprate command.</td></tr>
<tr><td><code>mcmmo.commands.xprate.reset</code></td><td>Op</td><td>Allows access to use the xprate command to reset an xp event. Will not work without access to the basic xprate command.</td></tr>
<tr><td><code>mcmmo.commands.xprate.set</code></td><td>Op</td><td>Allows access to use the xprate command to set an xp event. Will not work without access to the basic xprate command.</td></tr>
<tr><td><code>mcmmo.motd</code></td><td>Everyone</td><td>Allows players to see the mcMMO message of the day.</td></tr>
<tr><td><code>mcmmo.perks.activationtime.eightseconds</code></td><td>False</td><td>Increases the activation time of all skills by eight seconds. Overrides shorter activation time perks.</td></tr>
<tr><td><code>mcmmo.perks.activationtime.fourseconds</code></td><td>False</td><td>Increases the activation time of all skills by four seconds.</td></tr>
<tr><td><code>mcmmo.perks.activationtime.twelveseconds</code></td><td>False</td><td>Increases the activation time of all skills by twelve seconds. Overrides shorter activation time perks.</td></tr>
<tr><td><code>mcmmo.perks.cooldowns.halved</code></td><td>False</td><td>Decreases the cool-down period of all skills by 1/2 of its total length. Overrides lesser cool-down reduction perks.</td></tr>
<tr><td><code>mcmmo.perks.cooldowns.quartered</code></td><td>False</td><td>Decreases the cool-down period of all skills by 1/4 of its total length.</td></tr>
<tr><td><code>mcmmo.perks.cooldowns.thirded</code></td><td>False</td><td>Decreases the cool-down period of all skills by 1/3 of its total length. Overrides lesser cool-down reduction perks.</td></tr>
<tr><td><code>mcmmo.perks.lucky.acrobatics</code></td><td>False</td><td>Gives acrobatics abilities and skills a 33.3% better chance to activate.</td></tr>
<tr><td><code>mcmmo.perks.lucky.archery</code></td><td>False</td><td>Gives archery abilities and skills a 33.3% better chance to activate.</td></tr>
<tr><td><code>mcmmo.perks.lucky.axes</code></td><td>False</td><td>Gives axes abilities and skills a 33.3% better chance to activate.</td></tr>
<tr><td><code>mcmmo.perks.lucky.excavation</code></td><td>False</td><td>Gives excavation abilities and skills a 33.3% better chance to activate.</td></tr>
<tr><td><code>mcmmo.perks.lucky.fishing</code></td><td>False</td><td>Gives fishing abilities and skills a 33.3% better chance to activate.</td></tr>
<tr><td><code>mcmmo.perks.lucky.herbalism</code></td><td>False</td><td>Gives herbalism abilities and skills a 33.3% better chance to activate.</td></tr>
<tr><td><code>mcmmo.perks.lucky.mining</code></td><td>False</td><td>Gives mining abilities and skills a 33.3% better chance to activate.</td></tr>
<tr><td><code>mcmmo.perks.lucky.repair</code></td><td>False</td><td>Gives repair abilities and skills a 33.3% better chance to activate.</td></tr>
<tr><td><code>mcmmo.perks.lucky.smelting</code></td><td>False</td><td>Gives smelting abilities and skills a 33.3% better chance to activate.</td></tr>
<tr><td><code>mcmmo.perks.lucky.swords</code></td><td>False</td><td>Gives swords abilities and skills a 33.3% better chance to activate.</td></tr>
<tr><td><code>mcmmo.perks.lucky.taming</code></td><td>False</td><td>Gives taming abilities and skills a 33.3% better chance to activate.</td></tr>
<tr><td><code>mcmmo.perks.lucky.unarmed</code></td><td>False</td><td>Gives unarmed abilities and skills a 33.3% better chance to activate.</td></tr>
<tr><td><code>mcmmo.perks.lucky.woodcutting</code></td><td>False</td><td>Gives woodcutting abilities and skills a 33.3% better chance to activate.</td></tr>
<tr><td><code>mcmmo.perks.xp.150percentboost</code></td><td>False</td><td>Multiplies any mcMMO experience earned by 2.5. Overrides lesser experience perks.</td></tr>
<tr><td><code>mcmmo.perks.xp.50percentboost</code></td><td>False</td><td>Multiplies any mcMMO experience earned by 1.5.</td></tr>
<tr><td><code>mcmmo.perks.xp.double</code></td><td>False</td><td>Multiplies any mcMMO experience earned by 2. Overrides lesser experience perks.</td></tr>
<tr><td><code>mcmmo.perks.xp.quadruple</code></td><td>False</td><td>Multiplies any mcMMO experience earned by 4. Overrides lesser experience perks.</td></tr>
<tr><td><code>mcmmo.perks.xp.triple</code></td><td>False</td><td>Multiplies any mcMMO experience earned by 3. Overrides lesser experience perks.</td></tr>
<tr><td><code>mcmmo.skills.acrobatics</code></td><td>Everyone</td><td>Allows access to the [[acrobatics|Acrobatics]] skill.</td></tr>
<tr><td><code>mcmmo.skills.archery</code></td><td>Everyone</td><td>Allows access to the [[archery|Archery]] skill.</td></tr>
<tr><td><code>mcmmo.skills.axes</code></td><td>Everyone</td><td>Allows access to the [[axes|Axes]] skill.</td></tr>
<tr><td><code>mcmmo.skills.excavation</code></td><td>Everyone</td><td>Allows access to the [[excavation|Excavation]] skill.</td></tr>
<tr><td><code>mcmmo.skills.fishing</code></td><td>Everyone</td><td>Allows access to the [[fishing|Fishing]] skill.</td></tr>
<tr><td><code>mcmmo.skills.herbalism</code></td><td>Everyone</td><td>Allows access to the [[herbalism|Herbalism]] skill.</td></tr>
<tr><td><code>mcmmo.skills.mining</code></td><td>Everyone</td><td>Allows access to the [[mining|Mining]] skill.</td></tr>
<tr><td><code>mcmmo.skills.repair</code></td><td>Everyone</td><td>Allows access to the [[repair|Repair]] skill.</td></tr>
<tr><td><code>mcmmo.skills.smelting</code></td><td>Everyone</td><td>Allows access to the [[smelting|Smelting]] skill.</td></tr>
<tr><td><code>mcmmo.skills.swords</code></td><td>Everyone</td><td>Allows access to the [[swords|Swords]] skill.</td></tr>
<tr><td><code>mcmmo.skills.taming</code></td><td>Everyone</td><td>Allows access to the [[taming|Taming]] skill.</td></tr>
<tr><td><code>mcmmo.skills.unarmed</code></td><td>Everyone</td><td>Allows access to the [[unarmed|Unarmed]] skill.</td></tr>
<tr><td><code>mcmmo.skills.woodcutting</code></td><td>Everyone</td><td>Allows access to the [[woodcutting|Woodcutting]] skill.</td></tr>
</table>