# /clone `old*` `new*`<br><img src="https://plumps.net:1337/role2/?name=Administrator Command&color=%23FF1414">

The clone commands is a ADMINISTRATOR command. It is used to copy/paste a FBI panel account with a new username. It should primary be used in the event 2 users have the same FBI username and are unable to login. 

❗ Before using this command ensure the issue is in fact a duplicate account. To check use the [/fbi username](https://github.com/plumpx/AppleSupport/wiki/fbi#subcommand-username) command and to scan for usernames. Begin typing their current username and it will display a list. You should see 2 accounts with the same username different cAsE.

<img src="https://user-images.githubusercontent.com/63246000/207488933-07512a5c-7faa-46fc-ac5f-7984a2753945.png" width=35% height=35%>

In the example above you can see there are 3 of the same usernames. This is a value reason to clone an account.

<img src="https://user-images.githubusercontent.com/63246000/207489438-32d04543-a180-4a32-9ed5-0946fe72a5d9.png" width=20% height=20%>

Keep in mind 🚫 before username means account is already banned. In this case there is only 1 account with the "same" username.


💡 Recommended before using command ask the user to pick a new username.

## Usage Information
Command can be used in any channel.
> If ticket, it will require the `old` account is already linked to the user. After clone is complete it will DM the user only.
> If non-ticket, it will DM command sender the new account information.

After command is run it will follow these steps...
* Check if `new` username is taken?
* Edit their `old` UUID to "Cloned to `new`"
* Ban `old` account.
* Generate 15 character long password.
* Create `new` account.
* Get `old` subs and clone them to `new`.
* Delete all `old` subs.
* Send login to appropriate recipient.

| Parameter  | Required* | Additional Info
| ------------- | ------------- | ------------- |
| old | true | Users current FBI Username |
| new | true | New FBI Username |

After command sends it will send the credentials to the appropriate recipient it will look like this...

<img src="https://user-images.githubusercontent.com/63246000/207487290-330cb1bf-b4c5-402e-a796-2504857102f1.png" width=40% height=40%>


## Extra Information
**After Ticket Clone**
<br>
Do not forget to unlink their `old` banned account. Then link their `new` account. This will help prevent confusion the next time they open a ticket.

**Permanent Action**
<br>
Using this command is irreversible. Always ensure before using this command it is the correct option.