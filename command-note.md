# /note add `reason*` `user`<br>/note list `user`<br>/note remove `id*`<br><img src="https://plumps.net:1337/role2/?name=Support Command&color=%239B59B6">

Apple notes system is to be used to keep records of actions and issues regarding users. This will help give other staff members information related to a user directly if they are to open a ticket with Apple Support at a later date. ❗ Notes are the first thing generated at the start of a ticket right below the starting embed.

## Usage Information
Notes command can be used in any channel.
> The user parameter is only required when using the command outside a ticket. In a ticket the bot will always be able to identify the note is for the user of the ticket.

| Parameter  | Required* | Additional Info |
| ---------- | --------- | --------------- |
| reason     | true      | Minimum Length is 5 Character |
| user     | false      | Enter user Discord ID between 17 and 18 digits |
| id     | true      | Note ID *Can be found in the footer of any note.* |

Ensure when leaving a note it contains all the details you have on the situation. **Be as detailed as possible.**

### Understanding the note embed
| Object | Description |
| ------ | ----------- |
| Author | The notes author will be displayed in the header of the embed. It will show their discord tag and profile photo.<br>This information is saved based on their information at the time of creating the note.<br><img src="https://user-images.githubusercontent.com/63246000/208595952-87f764d7-c41c-497c-ad80-87292064e748.png" width=500px height=150px>|
| Reason | The reason of the note will be in the embeds body/description.<br><img src="https://user-images.githubusercontent.com/63246000/208596001-61a17a0f-b1fe-4e63-8a13-a54551ce099d.png" width=500px height=150px>| | 
| Note ID | A notes ID can be found in the footer of any note after `Note ID:` there will be a number. This is the notes ID.<br><img src="https://user-images.githubusercontent.com/63246000/208596053-fa5dab13-f809-4d32-9f55-4ba92f4eb4cd.png" width=500px height=150px>| | 
| Timestamp | The timestamp is the last part of the embeds footer. This is the time when the note was created based on your system time.<br><img src="https://user-images.githubusercontent.com/63246000/208596082-16c26654-ea44-42c6-abad-1f0203862534.png" width=500px height=150px>| |

### Examples of Command
> <img src="https://user-images.githubusercontent.com/63246000/208594141-34867982-756d-46c2-b7cb-49ff69eacf36.png" width=50% height=50%><br>
`/note create` Example of note being created in a ticket.<br>

> <img src="https://user-images.githubusercontent.com/63246000/208595035-2958e925-7b14-440d-8da2-e11008183bfb.png" width=50% height=50%><br>
`/note list` Example of listing notes for user id *780514956424642580*

> <img src="https://user-images.githubusercontent.com/63246000/208595202-923db713-dbad-4218-b663-311b5daef667.png" width=50% height=50%><br>
`/note remove` Example of deleting a note using the notes ID found in the footer of ALL notes.

> <img src="https://user-images.githubusercontent.com/63246000/208596919-6f0912ae-01d8-41f6-96f2-b1cb88a5603d.png" width=50% height=50%><br>
Example of what you will see when a user opens a new ticket with notes on their record.


## Extra Information
**When to add a note?**<br>
Notes are not something to be worried about adding. Whenever you feel something is off/odd feel free to add a note to the user. If you are performing a HWID reset and the circumstances are odd include it in a note. This will better inform the next staff member who helps them to take a closer look at their next requests.

**Deleting Notes**<br>
As a support member you are only allowed to remove notes you have made. If you want to delete a note someone else has made you must contact a Support Manager or above.