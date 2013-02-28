##
<center>![mcMMO Banner](http://i.imgur.com/1tX0i.png)</center>
---
This page is about the new party system! Everything you need to know about parties will be written here.


##<a name="join" href="#wiki-join">•</a>Join the fun!
Players used to be able to join other mcMMO's parties through party names, now you join other parties by joining another player.  
`/party join <player-name>`

##<a name="partycreate" href="#wiki-partycreate">•</a>Checkout your party!
Players can check the party's status with:  
`/party`  

##<a name="expshare" href="#wiki-expshare">•</a>Sharing is caring!
Players can now share XP and item with their party members.  

###XP Sharing
Use `/party expshare equal` to enable equal XP sharing. Now whenever a party member earns XP, all the other party members who are near will also receive XP!  

[[/images/partyradius.png|XP Sharing]]

While XP sharing is enabled, a share bonus will get added to the shared XP.

<table>
<tbody>
<tr><td><em>Near Party members</em></td><td><em>XP Share bonus</em></td></tr>
<tr><td>1</td><td>10%</td></tr>
<tr><td>2</td><td>15%</td></tr>
<tr><td>3</td><td>20%</td></tr>
<tr><td>9</td><td>45%</td></tr>
<tr><td>10</td><td>50%</td></tr>
<tr><td>11</td><td>50%</td></tr>
</tbody>
</table>


###Item Sharing  
Party item sharing has two different modes that the party leader can choose between. Random and Equal.

#####Random
With the random item share mode, all the near party members will have the same random chance of receiving the item, regardless of the values of the item.

Use `/party itemshare random` to activate.  

#####Equal
With the Equal item share mode, the chance of receiving an item is determined by it's value and how many valuable items a player has received.
If Player A receives the first diamond, Player B will have more chance to receive the second diamond. Resulting in equally shared items by rarity.   

Use `/party itemshare equal` to activate.  

**Greedy? Disable XP / Item sharing:**  
`/party expshare none` Will disable party XP sharing.   
`/party itemshare none` Will disable party item sharing.   

##<a name="partycreate" href="#wiki-partycreate">•</a>Create a party!
Players can create a party by typing:  
`/party create <party-name> [password]`  
This new party will be locked by default, this means that other players will not be able to use `/party join <player-name>`.  

##<a name="partyopen" href="#wiki-partyopen">•</a>Set your party to open?
To allow anyone to join your party members with `/party join <player-name>` set your party to open with:
`/party unlock`   
_Command use is limited to the party leader._

##<a name="partyopen" href="#wiki-partyopen">•</a>How can I set my party to invite-only?
To prevent anyone from joining your party members with `/party join <player-name>` set your party to invite-only with:  
`/party lock`   
_Command use is limited to the party leader._

##<a name="password" href="#wiki-password">•</a>Password protect, locked parties?
If you don't want to be bothered inviting your friends to your locked party, set a party password with `/party password <password>`. Now other players can join any of the party's members by typing `/party join <player-name> <password>`   
_Command use is limited to the party leader._

##<a name="owner" href="#wiki-owner">•</a>Transfer ownership?
Set a new party leader with:   
`/party owner <player-name>`    
_Command use is limited to the party leader._

##<a name="rename" href="#wiki-rename">•</a>Rename your party!
Set a new party name with:   
`/party rename <new-party-name>`    
_Command use is limited to the party leader._

##<a name="leave" href="#wiki-leave">•</a>Leave a party?
Leave the current party with:   
`/party quit` or `/party leave` or `/party q`   
If you were the party leader, leadership will be automatically transferred to another online party member.

##<a name="disband" href="#wiki-disband">•</a>Get rid of all the fun!
If you're sick of your party and you want to get rid of it, use `/party disband` to instantly kick all members and delete the party.   
_Command use is limited to the party leader._