# Admin Commands
Command | Description | Permission Node
------- | ----------- | ----------
/factionadmin help \[page\] | View a list and description of all the admin  commands | demfactions.admin
/factionadmin setfaction \<player\> \<faction\> | Forcefully set a player to be a member of the given faction, ignoring size limits | demfactions.admin
/factionadmin home | Instantly teleport to your faction home, ignoring cooldowns | demfactions.admin
/factionadmin claim \<faction\> | Forcefully claim a chunk for the given faction, or your faction if no faction is given | demfactions.admin
/factionadmin ally \<faction 1\> \<faction 2\> | Forcefully create an alliance between 2 factions | demfactions.admin
/factionadmin enemy \<faction1\> \<faction 2\> | Forcefully make a pair of factions enemies | demfactions.admin
/factionadmin neutral \<faction 1\> \<faction 2\> | Forcefully make a pair of factions neutral | demfactions.admin
/factionadmin kick \<player\> | Remove a given member from the given faction | demfactions.admin
/factionadmin invite \<player\> \<faction\> | Invites a player to the given faction | demfactions.admin
/factionadmin uninvite \<player\> \<faction\> | Remove an invite to a given player from a given faction | demfactions.admin
/factionadmin setmotd \<motd\> | Set the given faction's message of the day | demfactions.admin
/factionadmin sethome \<faction\> | Set the home location for a given faction | demfactions.admin
/factionadmin desc \<description\> | Set the description of a given faction | demfactions.admin
/factionadmin flag \<faction\>  set\|remove \<flag\> | Set or remove the given faction's flags | demfactions.admin
/factionadmin promote \<player\> | Promote a member of a given faction to a higher rank | demfactions.admin
/factionadmin demote \<player\> | Demote a member of a given faction to a lower rank | demfactions.admin
/factionadmin setrank \<player\> grunt\|lieutenant\|sergeant | Set the rank of a member of a given faction faction | demfactions.admin
/factionadmin setowner \<player\> | Set the owning member of a faction | demfactions.admin
/factionadmin disband \<faction\> | Permanently disband the given faction | demfactions.admin
/factionadmin setpower \<faction\> \<power\> | Sets the power of a given faction | demfactions.admin
/factionadmin resetpower \<faction\> | Sets the power of a given faction to its default power | demfactions.admin
/factionadmin setmaxpower \<faction\> | Sets the max power of a given faction | demfactions.admin
/factionadmin resetmaxpower \<faction\> \<max power\> | resets the max power of a given faction back to its default max power | demfactions.admin


## Syntax Meaning

Syntax | Explanation
------ | -----------
\<\> | Required argument
\[\] | Optional argument
argument\|argument | Choice between specific arguments