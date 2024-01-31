# /secret `message*`<br><img src="https://plumps.net:1337/role2/?name=Support Command&color=%239B59B6">

The secret command is for administrators of apple support to send messages which could potentially contain sensitive information. Only administrators of apple and the user have access to the contents of the message.

## Usage Information
Command can only be used in a ticket channel.<br>
If you need to double check or other ADMINISTRATOR need to view the contents of the message, it will be logged at: [![#secret-message](https://img.shields.io/static/v1?label=&message=%23secret-message&color=5865F2)](https://discord.com/channels/1095045873395830804/1201956998523138058)

| Parameters | Required* | Additional Information |
| ---------- | --------- | -------------- |
| message       |     true | Put "\n" for multi-line text |

After sending the command it will generate two messages, one being ephemeral[*] and the other public
> [*] Only the requester can see the message

> <img src="https://github.com/plumpx/AppleSupport/assets/45220292/8d96c0f2-bd63-4a75-822c-2dfd98149650" width=45% height=45%><br>
Ephemeral message

It will also generate a second message which is the confirmation that it has been sent.<br>
This confirmation is linked with the user message sent, meaning that: if you delete the message it will also delete in their DM's.

> <img src="https://github.com/plumpx/AppleSupport/assets/45220292/ae70157b-4e29-484e-903d-5775a4fb1962" width=45% height=45% alt="Public message"><br>
Public message

## Extra Information
The message received to the user will contain a footer which looks like this:

<img src="https://github.com/plumpx/AppleSupport/assets/45220292/bd0a462b-223c-4947-ab63-932ff912441d" width=45% height=45%>

This will ensure that all the contents of the message is confidential and nothing inside it should be replied.

You can format your message following [Discord Formatting](https://support.discord.com/hc/en-us/articles/210298617-Markdown-Text-101-Chat-Formatting-Bold-Italic-Underline).<br>As an example, this is the command used for this wiki:

> <img src="https://github.com/plumpx/AppleSupport/assets/45220292/0cd308b5-ce0c-4b72-9577-5bb22d5b93da" width=50% height=50%><br>
Note that the "\n" is acting as if you would press SHIFT+ENTER in your keyboard.

