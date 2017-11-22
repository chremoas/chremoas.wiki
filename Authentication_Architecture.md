# Authentication

Authentication is a means to link all your known virtual entities to your known EVE virtual Entities.  This will enable chat and voice channel permissions, application level permissions and many other features of the provided services.

Things I won't talk about in this document are the User, and the Admin.

The ccp-sso should be self explanatory but if not, please read this: [EVE ONLINE SSO AND WHAT YOU NEED TO KNOW](https://community.eveonline.com/news/dev-blogs/eve-online-sso-and-what-you-need-to-know/)

The esi is the new up and coming way to get ALL the data that people and corporations want.  From market data to character skills and even ways to let third party apps do stuff for you in game.  If you want to know more, read this: [INTRODUCING ESI - A NEW API FOR EVE ONLINE](https://community.eveonline.com/news/dev-blogs/introducing-esi/)

Image blocks in red are external services and will not be covered in this document.

![Authentication Pieces](images/AuthenticationPieces.png)

## chat-service

The chat service is something like discord or slack or anything that's supported by the [auth-bot](AuthenticationBot)

## [chremoas](Chremoas)

The chremoas process is the main bot infrastructure.  It's the piece that actually binds up to the chat service(s) and finds commands that are running and calls them when appropriate.

## [auth-bot](AuthenticationBot)

The auth bot listens for a specific command in your chat service to authenticate yourself.

The auth-web (described below) will have given you a string to copy and paste into a chat channel.  When this thing receives your auth command it will talk to your chat service to get you all setup so you can see what you should see (Channels and such).

More things may come as more services are brought online.

## [auth-web](AuthenticationWeb)

The auth web is just a simple web application which will allow you to tell services who you are in game.

This thing will authenticate you against the ccp-sso, look up *public information* about you, your corporation and your alliance in the esi, save this information by talking to the auth-srv (described below) and then give you a text string to copy and paste into a chat channel of your chat service.  If you are not in your chat service already, it will give you a link to join at which point you should copy the auth command into the channel.

## [auth-srv](AuthenticationServer)

This is the NSA of this little set of things.  It will be the host of all the information that should be known about you.  Most of it will only be public information but as you relinquish more to other services they will store them with this thing.

## The flow for the user

![Authentication Flow](images/AuthenticationFlow.png)

1. You go to the URL given to you by your leadership or 'IT' guys or gals.
2. You click the 'Login with EVE SSO' button image thingy.
3. You login to a CCP server and give this set of applications the permissions to know who you are.
4. The auth-web then looks up public information about you.
5. The auth-web then tells the auth-srv about this information.
6. You register this authed character with your chat service.
7. The auth-bot catches the auth command from step 6 and links your ingame name to your chat id/name.
8. You get the appropriate roles in your chat service.