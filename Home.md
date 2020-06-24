# Emcee Discord Bot Documentation

This wiki details how to use the Emcee bot from the perspective of a Discord user. For information on how to use the code, see this repository's [README](https://github.com/AlphaKretin/deck-parse-bot#readme).

## Permissions
Emcee requires the following permissions to work. Please make sure you use an invite link that grants them.
 - Manage Roles: Emcee will create a role to designate Tournament Organisers upon joining a server and will create and delete participant roles for each tournament.
 - Send Messages
 - Embed Links: Emcee sends deck profiles in the form of a Discord Rich Embed, which requires this permission
 - Attach Files: Emcee attaches a YDK file to deck profiles.
 - Read Message History
 - Add Reactions: Emcee uses a "reaction button" for tournament registration.

## Commands
Emcee's prefix is `mc!`. For example, to use the `create` command, you would type `mc!create`. All command arguments are separated by `|`. For example, to create a tournament with the name `foo` and the description `bar`, you would type `mc!create foo|bar`.

Many commands use the concept of a "tournament ID". This is the unique portion of the Challonge URL for a given tournament, and will always start with `mc_`. For example, the tournament at `https://challonge.com/mc_foo` is `mc_foo`. Emcee will tell you the ID of a newly created tournament in its response.

Different commands require different levels of permission. "TO" means the user must have the "MC-TO" role that Emcee creates when it first enters the server. "Organiser" means the user must be listed as an organiser for the specific tournament. "Global" means any user can use the command.

- [Commands for tournament organisers](https://github.com/AlphaKretin/deck-parse-bot/wiki/Commands-for-tournament-organisers)
- [Usage for tournament participants](https://github.com/AlphaKretin/deck-parse-bot/wiki/Usage-for-tournament-participants)