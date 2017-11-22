# ERD of the in progress DB

![Services Database](images/abandapart_services.png)

## Table Descriptions

### Alliance

Should be fairly self explanatory.  While we don't necessarily need to know the ticker, it might be handy in the future.

### Corporation

See Alliance.

### Character

Should be fairly self explanatory and we do in fact need all of this information... as limited as it may be :P.

### User

This represents a user from another system.  This system could be twitter, github, discord, slack, etc.

### Role

This represents a role, a role will unlock features of services or applications.

### Authentication_Scope

This represents all the available scopes from EVE's ESI web services.

### Authentication_Code

This represents auth codes that are 'in flight'.  Meaning that someone has authed on the auth-web but haven't confirmed their identity in another system.

### Authentication_Scope_Character_Map

Maps a user to all of the scopes they've authorized this system to use when talking to EVE's ESI web services.

### User_Character_Map

Offers a many to many linking between Character and User.  One user may want to auth multiple characters in systems such as Discord or Slack but then only link twitter to one of their characters.

### Character_Role_Map

This table is here to support future uses of interest groups such as Alliance Tournament Team, Industry Team, Capital Team, Super Capital Team, IT Team, Leadership, etc.

### Corporation_Role_Map

Represents a mapping table that would link corps to their roles.  This table implies that all members of said corporation would receive the roles mapped in this fashion.

### Alliance_Role_Map

Represents a mapping table that would link alliances to their roles.  This table implies that all members of said alliance would receive the roles mapped in this fashion.

### Alliance_Corporation_Role_Map

Yes, this is different than both the alliance and corporation role_map tables.  This table is generally specifically used for the alliance controlling the chat/app service.  This is consider an AND whereas the other two tables are basically OR's.

An example of the main use of this table would be as such:
Corp A is in Alliance A
CORP_A role is linked with this table to both Corp A and Alliance A and opens up the ALLIANCE_A special group A channel.  If Corp A joins Alliance B they lose access to the special group A chat channel.

You can use this in other ways as well as long as you remember that both criteria needs to be met for the role to be applied to the members that also meet those criteria.

### Corp_Character_Leadership_Role_Map

Maps specific characters to a corporation leadership role

### Alliance_Character_Leadership_Role_Map

Maps specific characters to an alliance leadership role