## Config.yml

`sendMail: true`

This allows for the plugin to use essentials (or commandbook) commands to send a warning email to a player so that they know their ticket has been taken care of, or assigned. (Experimental).

    customLabels:
      "Bug": "Label this ticket as a bug"
      "Suggestion": "Label this ticket as a suggestion"
      "Grief": "Use this in case of griefing"
      "NeedsReply": "This ticket is waiting for a reply"

From Version 0.0.2 ultimateTickets supports Custom Default Labels, just edit them or add your own, one per line, in the format:

`"Label":"Tooltip Description"`