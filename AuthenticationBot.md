# Authentication Bot

This is a thing that runs somewhere and helps you get what you need out of your chat services.  It gives you permissions to channels and stuff.

This things sole purpose is to accept a command from you with a token given to you by [auth-web](AuthenticationWeb) and give you the roles you need in your chat service by talking to the [auth-srv](AuthenticationServer) to figure out WHO you are and what you should see.

The second bit that live's inside this is a simple poller.  Every 5 minutes this thing inspects discord, all of the members of the group and their roles and compares this to how auth-srv see's things making adjustments as necessary.