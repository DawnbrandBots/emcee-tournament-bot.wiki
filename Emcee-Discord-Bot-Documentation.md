# Emcee Discord Bot Documentation

This page details how to use the Emcee bot from the perspective of a Discord user. For information on how to use the code, see this repository's [README](https://github.com/AlphaKretin/deck-parse-bot#readme).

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

Different commands have different permissions required. "TO" means the user must have the "MC-TO" role that Emcee creates when it first enters the server. "Organiser" means the user must be listed as an organiser for the specific tournament. "Global" means any user can use the command.
### Open tournament
Usage: `mc!open id`

Permissions: Organiser

Opens the given tournament for registration, by posting a message with its name and description in all public announcement channels, and adding a "✅" reaction that users can click to begin the registration process.
### Start tournament
Usage: `mc!start id`

Permissions: Organiser

Starts the given tournament. This removes all pending participants, that have checked the "✅" but not submitted a valid deck, deletes the registration message from all public announcement channels, changes the status of the tournament on Challonge to "in progress", and posts the announcement for the first round to all public announcement channels. 

### Cancel tournament
Usage: `mc!cancels id`

Permissions: Organiser

Cancels the given tournament. This removes the participant role in each server, changes the status of the tournament on Challonge to "finish", and posts an announcement that the tournament is over to all public announcement channels. 