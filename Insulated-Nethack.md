# Insulated Nethack

The aim is to have a version of Nethack with unmodified gameplay but to allow a user to run multiple instances of Nethack that don't interfere with each other, and to not require root access to install or maintain.

This is only intended to run on Linux, although if other, similar operating systems could be supported with minimal effort, that would be good.

This currently resides in the `linuxland` branch.

## Design decisions

* Taking arguments is better than parsing environment variables (because explicit, local configuration is better than implicit, global configuration).
* Requiring explicit configuration is better than having defaults (pretty much the same reason).
* Game configuration should still be file-based (because it's potentially quite large and the code for parsing that already exists).
* Bones files, high scores and other state shared between games of Nethack would be nice to retain (because we want unmodified gameplay), but not essential.
* Email checking and shell invocation can be completely removed if it makes things easier.
