Here is a list of all commands you can use inside the server.

* `/ticket`   Lists the commands available
* `/ticket new <issue>`   Allows you to open a new ticket, describing <issue>. Your position is saved automatically Example: "/ticket new My house has been griefed"
* `/ticket list all`   Lists all the tickets, open and closed.
* `/ticket list unassigned`   Lists only the tickets that aren't assigned to any staff member
* `/ticket list open`   Lists only the open tickets, assigned or not
* `/ticket list claimed`   Shows the ticket you claimed
* `/ticket list mine`   Shows the tickets you created
* `/ticket teleport <ID>`   Teleports you to the creation place of the Ticket with Identifier <ID>
* `/ticket teleport <ID> <HS>`   Teleports you to the hotspot with <HS> Identifier of the ticket with Identifier <ID>
* `/ticket view info <ID>`   Shows a ticket's general information
* `/ticket view comments <ID>`   List a ticket's comments
* `/ticket view hotspot <ID>`   List a ticket's hotspots
* `/ticket comment <ID> <Comment>`   Allows for adding more details to a ticket. Example "/ticket comment 1 Looks like an explosion."
* `/ticket hotspot <ID> <Comment>`   Allows for creation of a hotspotted comment, this allows staff to teleport directly to the place you commented on. Example: "/ticket hotspot 1 I found another grief here, a bit farther from my house, in my mine"
* `/ticket close <ID>`   Closes a ticket
* `/ticket assign <ID> <Player>`   Assigns the ticket to another staff member. Example: "/ticket assign 1 Notch"
* `/ticket claim <ID>`   Claims the ticket for yours to fix. (Shortcut for `/ticket assign <ID> <YourName>`)
* `/ticket label <ID> <One-word-label>`   Allows to add a label to the ticket. Example "/ticket label 1 Grief"
* `/ticket purge`   Purges away closed tickets. Cleaning up the database (HIGHLY UNSTABLE!)
* `/ticket search owner <name>`   Lists all tickets with a certain owner
* `/ticket search label <text>`   Lists all tickets with a certain label
* `/ticket reopen <ID>`   Reopens a ticket
* `/ticket cachemyname`   Forces the caching of your username and UUID, useful when you're presented with <UNKNOWN PLAYER> in certain fields that should contain your Nickname
* `/ticket reload`   Reloads the plugin's configuration
* `/ticket version`   Views the plugin's information