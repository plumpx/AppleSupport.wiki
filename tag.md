# /tag admin `reason`<br> /tag developer `expected*` `unexpected*` <br> /tag stoned `reason` <br> /tag waiting `waiting*` 

The tag command allows you to add or remove tags from a open ticket thread. This command can only be used in a ticket channel, because ticket channels are threads they can only obtain tags because normal channels can't

## Subcommand `admin`
Using the `admin` subcommand you can toggle the `⛔ Admin` tag on and off. 
> If the admin tag exists it will remove the tag. 

| Parameter  | Required* | Additional Info
| ------------- | ------------- | ------------- |
| reason | false | Explain why you are adding or removing the tag. |

## Subcommand `developer`
Using the `developer` subcommand you add the `🤖 Developer` tag.
> The developer tag can only be removed by a developer. 
> The developer tag remains with the ticket after close. 

| Parameter  | Required* | Additional Info
| ------------- | ------------- | ------------- |
| expected | true | Explain what you expected to happen. |
| unexpected | true | Explain what actually happened. |

After the tag is added it will also the note you tag in #to-do

Also it will send a printed request to plump. 
> Do not spam and waste plumps paper. 

## Subcommand `stoned`
Using the `stoned` subcommand you can toggle the `🏳️‍🌈 Stoned` tag on and off. 
> If the stoned tag exists it will remove the tag. 
> Only admins "should" add this tag.

| Parameter  | Required* | Additional Info
| ------------- | ------------- | ------------- |
| reason | false | Explain why you are adding or removing stoneds tag. |

## Subcommand `waiting`
Using the `waiting` subcommand you can toggle between `🟢 Waiting for User` or `🔴 Waiting for Staff` tag.
> This is useful if there is a error with the automated tag or a staff sends a response and deletes it. 

| Parameter  | Required* | Options | Additional Info 
| ------------- | ------------- | ------------- | ------------- |
| waiting | true | `for User`, `for Staff` | determine




## Extra Information
**DM Advertising**

If a user advertises to the bot DO NOT blacklist them. This is not a spam behavior we cannot stop. The blacklist command is only for us to stop users from **continuously** wasting our time. 

**Remove from Blacklist**

If you can find the users ticket they were blacklisted in you can press the red "UNDO" button.

![image](https://user-images.githubusercontent.com/63246000/207475751-9fbe0a0a-37d2-4275-83a2-1d11262450e9.png)

If you cannot find the undo button ask an administrator to remove they can visit [![#blacklist](https://img.shields.io/static/v1?label=&message=%23blacklist&color=5865F2)](https://discord.com/channels/932058787785879563/996295176114937937) channel in logs search in there and find the users log.