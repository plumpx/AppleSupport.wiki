# /tag admin `reason` <br> /tag stoned `reason` <br> /tag developer `expected*` `unexpected*` <br> /tag waiting `waiting*`<br><img src="https://plumps.net:1337/role2/?name=Support Command&color=%239B59B6">

The tag command allows you to add or remove tags from a open ticket thread. This command can only be used in a ticket channel, because ticket channels are threads they can only obtain tags because normal channels can't

## Subcommand `admin`
Using the `admin` subcommand you can toggle the `⛔ Admin` tag on and off. 
> If the admin tag exists it will remove the tag. 

| Parameter  | Required* | Additional Info
| ------------- | ------------- | ------------- |
| reason | false | Explain why you are adding or removing the tag. |

## Subcommand `stoned`
Using the `stoned` subcommand you can toggle the `🏳️‍🌈 Stoned` tag on and off. 
> If the stoned tag exists it will remove the tag. 
> Only admins "should" add this tag.

| Parameter  | Required* | Additional Info
| ------------- | ------------- | ------------- |
| reason | false | Explain why you are adding or removing stoneds tag. |

## Subcommand `developer`
Using the `developer` subcommand you add the `🤖 Developer` tag.
> The developer tag can only be removed by a developer. 
> The developer tag remains with the ticket after close. 

| Parameter  | Required* | Additional Info
| ------------- | ------------- | ------------- |
| expected | true | Explain what you expected to happen. |
| unexpected | true | Explain what actually happened. |

After the tag is added it will also the note you tag in [![#to-do](https://img.shields.io/static/v1?label=&message=%23todo&color=5865F2)](https://discord.com/channels/932058787785879563/1018911549928263721)

Also it will send a printed request to plump. 
> Do not spam and waste plumps paper. 

## Subcommand `waiting`
Using the `waiting` subcommand you can toggle between `🟢 Waiting for User` or `🔴 Waiting for Staff` tag.
> This is useful if there is a error with the automated tag or a staff sends a response and deletes it. 

| Parameter  | Required* | Options | Additional Info 
| ------------- | ------------- | ------------- | ------------- |
| waiting | true | `for User`, `for Staff` | Use the options to flag what the ticket is waiting on.

## Extra Information
**Removing Tags**
<br>
You can use the subcommand for `admin` and `stoned` again to "unflag" or remove the tag. When a ticket is closed it will automatically remove those tags. The developer tag is there so plump can review and fix if needed; he will manually remove this tag.