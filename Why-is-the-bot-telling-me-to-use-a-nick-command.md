Sometimes, the bot is unable to automatically set your username, and it needs a fallback.
Instead of simply failing with an error or silently breaking, the bot should attempt to be as helpful as possible.
Fortunately, Discord has a convenient `/nick` command.
So, the bot provides you with the correct command and nickname ready to copy and paste.
That's as convenient as we can get, in these circumstances.

Why does this happen?

Discord permissions follow a hierarchy.
Even with privileged permissions, one user can not affect another user that is above them on the hierarchy.
This is a very helpful feature.
It means, for example, that a moderator can not kick or ban an administrator or the server owner.

Unfortunately, changing a user's nickname is considered one of these actions.
So, the bot is unable to change the nicknames of anyone above it on the hierarchy.
This can normally be fixed by shifting the bot's role above moderators, but there is no possible way to give the bot higher permissions than the server owner.
Not even admin permissions solve this!
This is, once again, a good thing for the security of your server.
However, it does mean that activating games can sometimes be a little less convenient.

We hope that the ready-to-copy commands fill in that convenience gap at least a little bit.