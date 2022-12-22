# /logs `staff*` `time*`<br><img src="https://plumps.net:1337/role2/?name=Administrator Command&color=%23FF1414">

The logs command allows the executor to retrieve all ticket logs from the specified user during the specified time frame. The logs will be returned retrieved and compressed into a zip file. 

## Usage Information
This command can be used in any channel in Apple Support.
> Command is reserved for Support Managers and above.

| Parameter  | Required* | Options | Additional Information |
| ---------- | --------- | --------------- | - |
| staff     | true      | Options for this parameter will automatically display. | The options are based on the current users in that channel.
| time     | true      | `ALL` `1 Day` `3 Days` `1 Week` `2 Weeks` `1 Month`| Specify the timeframe you wish to pull. This will pull from NOW to when specified. `ALL` will pull all their log history from day 1 at Apple.

After execution you will see a ephemeral *(hidden)* message with the zip file.

<img src="https://user-images.githubusercontent.com/63246000/208588390-50725f57-a819-49d5-b363-f10966e9f1b7.png" width=50% height=50%><br>
> The file name is configured as follows `logs`\_`staff members name`\_`time frame`\_`UNIX timestamp`.zip
The unix timestamp does nothing except prevent stacking logs in your downloads with (1,2,3,4,ext...).

💡 Keep in mind if you reload/refresh discord this log will disappear. You can always visit [![#check-logs](https://img.shields.io/static/v1?label=&message=%23check-logs&color=5865F2)](https://discord.com/channels/932058787785879563/997713332796653688) to see the logs, log.

After you download the zip file it is recommended extract all .txt files into a folder. Then open a software like [notepad++](https://notepad-plus-plus.org/downloads/).
> If you are using notepad++ you can press `CTRL + SHIFT + F` to *Search in Files...*<br>
> In the input box "**Find what :**" enter the staff member Discord ID.<br>
> In the input box "**Directory :**" enter the path to the folder containing all logs.<br>
> Press the button "**Find All**"<br>
> After complete (may take a minute) it will display all the results for that staff member. This is a simply way to review/audit a specific staff member and how they respond and handle users in tickets.<br>

A visual guided example is as follows...<br>
<img src="https://user-images.githubusercontent.com/63246000/208590168-a687e71f-92b8-433e-80f8-522fa443dd72.png" width=35% height=35%><br>
<img src="https://user-images.githubusercontent.com/63246000/208590469-13ddec4e-285f-4aec-b9f4-dbe3e2503504.png" width=35% height=35%><br>
<img src="https://user-images.githubusercontent.com/63246000/208590722-825f3b09-6a78-4163-bed8-4ddb4152b785.png" width=35% height=35%><br>
> If you double click a response it will open the ticket log where that response is located.


## Extra Information
**Dont see user under `staff`?**<br>
You must use the `/logs` command in a channel the staff member has access to. The staff members list is generate based on who can view this channel.

**How to get Staff Member Discord ID**<br>
On your discord client able developer settings, right click user and "Copy ID". More information regarding how to enable discord developer mode can be found [here](https://beebom.com/how-enable-disable-developer-mode-discord/).

**Are pulling logs required?**<br>
**Yes!** All Support Managers are required to pull a staff members logs before any promotion. This includes from Trial Support to Support. This allows support managers to take a minute and review the person they are about to promote and check they know what they are doing when in tickets. If you see something concerning this should be taken as a note and speak to the user about it before promoting them. This helps let support know you will be watching their logs and reviewing their history so they don't "misbehave" during a ticket. 

**Sr Support Promotion**<br>
When deciding on promoting a Support to Sr Support it is critical to review all their logs from the past 2 weeks. Make sure they have a fundamental understanding of commands and apple solutions. If they are making multiple mistakes giving incorrect information or responses they are not ready to be promoted.

**Logs Missing Information**<br>
Logs do not contain everything. Staff notes and solutions/embeds do not display in staff logs. If you need this information please visit the [![#tickets](https://img.shields.io/static/v1?label=&message=%23tickets&color=5865F2)](https://discord.com/channels/932058787785879563/1045605287740055593) forums and search at the top for the ticket ID to review additional/missing information.
⚠️ If the ticket is missing from the tickets area let [plump](https://discord.com/users/780514956424642580) know ASAP. I can pull my database log which contains everything in the channel with way more detail and I will have to figure out who/how the log was missing and take the actions needed to secure our logging system.