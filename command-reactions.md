# /reaction `message*` `private`<br><img src="https://plumps.net:1337/role2/?name=Administrator Command&color=%23FF1414">

This command is reserved for Support Managers and above only. It will allow the user to check the ✅ reaction of any message by the message ID. It will generate a list of who did and who didn't react ✅ to the message specified.

## Usage Information
Command can be used in any channel.
> The command must be used in the same channel the message was sent in.<br>
*ie. If you are checking an announcement post you must use command in the announcements channel.*

| Parameter  | Required* | Additional Info |
| ---------- | --------- | --------------- |
| message     | true      | The ID of the message you want to check. |
| private     | false     | Boolean, default is `true`.<br>Will send the message as a ephemeral *(hidden)* message only you can see. |

The list will be generated based on the users in the discord with trial support role+.

Once the command runs it will compose a list of users who DID react and who DIDN'T react. The list of users who didn't react will be tagged to remind them they need to react. The ones who did will not be tagged. 


## Extra Information
