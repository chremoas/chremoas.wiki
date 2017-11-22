# Authentication Admin Bot

This bots sole purpose is for administration ease.  Managing the database directly will not be easy and this bot will bring things up from dealing with ID's to dealing with things by name.  It's general flow looks like:

![Auth Admin Bot Flow](images/AuthAdminBotFlow.png)

You will have to define a set of roles in the ROLES table of the database and then map those roles to the sub commands of this bot.  He'll present himself to you in the chat service as !{whatever you name him} and have several sub commands.  These commands will be to create new roles, add roles to alliances, corps, characters and alliance/corp combinations (so if a corp leaves an alliance they lose those roles), etc.

This is not complete and still undergoing design criticism but work is happening here :D.