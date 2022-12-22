# /close<br><img src="https://plumps.net:1337/role2/?name=Support Command&color=%239B59B6">

The close command simply closes a users ticket. Closing a ticket should only be done when it is understood the user has received the help they requested and there is no reason to continue. Keep in mind a user can easily reopen their ticket once closed.

## Execution Information
Command can only be used in a ticket channel.
* Ticket Log is generated and posted in [![#logs](https://img.shields.io/static/v1?label=&message=%23logs&color=5865F2)](https://discord.com/channels/932058787785879563/933558202442854440)
* Thread channel removes unnecessary tags `🟢 Waiting for User` `🔴 Waiting for Staff` `⛔ Admin` `🏳️‍🌈 Stoned` 
* Thread is Locked & Archived
* User is sent a DM regarding their ticket being closed.

### Ticket Auto Closing
Inactive tickets which are flagged `🟢 Waiting for User`, and the user has **not** responded within a reasonable time frame, will be closed automatically due to inactivity. This is voided if the ticket has `⛔ Admin` or `🏳️‍🌈 Stoned` tags. If these tags exist the inactive closing event is automatically disabled. This is why it is important to remove tags once the tag request has been completed. If you notice a ticket is waiting in limbo for a admin please directly tag the admin it is waiting for.
> The "reasonable time frame" is currently under `6` hours. Anything past will be considered inactive.<br>

> Inactive tickets are checked every `30 seconds`.

## Extra Information
**Reopen Tickets**
<br>
After you close a ticket the user will receive a DM indicating their ticket was closed and a button to [![reopen](https://img.shields.io/badge/-reopen%20ticket-BF3537?style=for-the-badge)](https://github.com/plumpx/AppleSupport/wiki/reopen).

<img src="https://user-images.githubusercontent.com/63246000/207490925-610cfdd0-e424-4571-a838-79879ade1acd.png" width=25% height=25%>
