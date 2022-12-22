# /reset password `reason*` `username`<br><img src="https://plumps.net:1337/role2/?name=Administrator Command&color=%23FF1414"><br>/reset key `key*` `reason*`<br>/reset username `reason*` `username`<br><img src="https://plumps.net:1337/role2/?name=Sr Support Command&color=%232ECC71">

The reset command is reserved for server administrators only. This was a recent change to prevent abuse. The command is directly related to FBI account information. This command can be used in any channel.

## Subcommand `password`
> This command should *almost* always be used in a ticket.<br>

| Parameter  | Required* | Additional Info |
| ---------- | --------- | --------------- |
| reason     | true      | Should explain the reason for using the command. Include as much details as possible. |
| username   | false     | FBI Panel username. This can be checked via a order embed or the [/fbi username](https://github.com/plumpx/AppleSupport/wiki/command-fbi/_edit#subcommand-username) command | 

After executing this command...<br>
> **In ticket**, it will send a DM to the user with their new login credentials. <br>
<img src="https://user-images.githubusercontent.com/63246000/208839081-ab3f49b3-9fe2-422c-9318-f0bb6a5ffd91.png" width=50% height=50%><br>

> **In channel**, if you do this command outside a ticket you will receive a ephemeral *(hidden)* message with the login details.<br>
⚠️ There is no log of the password after a reset. Do not reload/refresh discord before saving the password.<br>
🔴 The only acceptable time to not use this command in a ticket is on your own account(s). Always ask users to open a ticket to get their passwords reset.<br>

💡 Newly generate passwords are always 15 characters long `[A-Z][a-z][0-9]` and are not stored in any log or database. Regardless of the logging we always recommend users change their password. Users are informed of this in their ticket.


## Subcommand `key`
> This command should be used for products that are non-FBI. If you are resetting a user on the FBI panel use the /reset username instead.

| Parameter  | Required* | Additional Info |
| ---------- | --------- | --------------- |
| key        | true      | Provide the key the user send when making their request. This can be a FBI key or from other apple products. |
| reason   | false     | Should explain the reason for using the command. Include as much details as possible. | 

After executing this command the user key will be reset if they are allowed to have resets. If you receive a error it will include the reason for the denied reset.

### How to identify the difference between FBI key and non-FBI
| FBI | non-FBI |
| - | - |
| `24` characters long<br>Never includes `-`<br>ie. `qstrpfswjq05m9s2e3x62pcb` | `36` characters long<br>Will have `-`<br>ie. `ln22jq0d-e783-z2ml-tslx-29w5336afhuc`

## Subcommand `username`
> This command can only be used to reset users using FBI panel.

| Parameter  | Required* | Additional Info |
| ---------- | --------- | --------------- |
| reason     | true      | Should explain the reason for using the command. Include as much details as possible. |
| username   | false     | FBI Panel username. This can be checked via a order embed or the [/fbi username](https://github.com/plumpx/AppleSupport/wiki/command-fbi/_edit#subcommand-username) command | 

After reset a log of their old HWID information will be stored and logged.

## Extra Information
**Report Suspicious Resets**<br>
If you feel something is off regarding a users reset to reset their FBI password or resets always ask for a second review before deciding this is the correct action. It is always important the user who bought is the one making the request this is why we **REQUIRE** a order to be email verified before performing resets.