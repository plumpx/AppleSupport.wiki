# /panel username `username`<br>/panel key `key`<br><img src="https://plumps.net:1337/role2/?name=Support Command&color=%239B59B6">

The Panel command accesses the Panel panel backend api to provide information regarding a username or key. This command can be used in any channel. If it is used in a ticket you can only lookup usernames linked to the ticket authors discord. This is designed to prevent confusion if someone else access ticket and sees a embed with account information.

_Command use to be `/fbi`_

## Subcommand `username`
Provide a `username` to lookup a users data.

<img src="https://github.com/plumpx/AppleSupport/assets/63246000/e6b68fbf-88e5-487c-94c9-e223d0d64bae.png" width=35% height=35%>

The embed will display the `username` information such as the creation date, UUID (Hardware ID), and Subscriptions.

It will also include 2 buttons [![List Subs](https://img.shields.io/badge/-List%20Subs-286E3E?style=for-the-badge)](https://github.com/plumpx/AppleSupport/wiki/reopen) and [![RESET HWID](https://img.shields.io/badge/-RESET%20HWID-BF3537?style=for-the-badge)](https://github.com/plumpx/AppleSupport/wiki/reopen)

## Subcommand `key`
Provide a `key` to lookup its data.
UPDATE SOON...

## Extra Information
**User Banned**
<br>
If a user is banned it will show at the top of the embed and the buttons will be unavailable. 

<img src="https://user-images.githubusercontent.com/63246000/207493837-b8a0fc4f-ea62-4a5a-82a6-f9cd892e2222.png" width=20% height=20%>

**Embed Updating**
<br>
Unlike the Subs embed these do not update when a button is pressed. The user embed will only display the most current information when requested.

