# Staff Applications Program

## Overview1

The staff applications program is a feature in our Discord server that allows users to apply for staff positions through a structured application process. This document provides a comprehensive breakdown of how the application process works, including the commands, checks, and actions involved.

### Command

To initiate the application process, users should type the following command in a channel where the support bot has access and permissions to speak:

### `support-app`

<img width="400" alt="image" src="https://github.com/plumpx/AppleSupport/assets/63246000/e870dd97-cb81-4540-aed2-991a528e5830">


## Application Process

1. **Administrative Access**

   - The application command will only listen to administrators defined in the bot's configuration, not defined by server permissions.

2. **Initial Checks**

   - When a user submits an application, the bot performs the following initial checks:
   
     - **Blacklist Check**: It checks if the user has been blacklisted from support. If they are blacklisted, the user receives the following message:
       ```
       Sorry, it appears you have been blacklisted from ${config.name}. If you wish to appeal this blacklist, please contact an admin.
       ```
     - **Multiple Application Check**: The bot fetches the last 99 applications in the Applications channel and filters them by embeds and user IDs in the footer of the embed. It then performs the following checks:
       - If the user's application embed is gray (#757575), the bot denies their new application with the reason: "Your application is already under review. Please wait for my DM for any updates!"
       - If the user has submitted three or more applications, they are denied from applying again during the current application wave.

3. **User Application Modal**

   - If the user passes the initial checks, a Discord modal will appear, allowing users to answer a series of questions:
   
     - **Question 1**: Have you used our products before? (Paragraph Answer)
     - **Question 2**: What timezone are you? (Short Answer)
     - **Question 3**: Do you have a microphone? (Short Answer)
     - **Question 4**: How many hours a week can you dedicate? (Short Answer)
     - **Question 5**: Current or Previous Experience? (Paragraph Answer)<br><img width="300" alt="image" src="https://github.com/plumpx/AppleSupport/assets/63246000/5d04abc2-6c2b-4649-9a97-562dacd27bc7">


4. **User Responses**

   - After the user answers the questions, an embed is posted, in `#「📝」applications`, displaying their responses with the color gray (#757575). This embed includes a 👍 and 👎 reaction and two buttons: Accept and Deny.<br><img width="300" alt="image" src="https://github.com/plumpx/AppleSupport/assets/63246000/bf0c171e-ffce-49e7-b8d0-6897315c14ed">


5. **Support Member Interaction**

   - Support members use the 👍 and 👎 reactions to show their support or disapproval of applications.
   
6. **Acceptance Process**

_Only Support Managers or user with ADMINISTRATIVE permissions in the Support Server are able to use this option._

   - Accepting an application triggers the following events:
     - The bot attempts to fetch the user's information.
     - If the user cannot be found (left the server), the embed turns orangish (#FC8C03) and displays: "SM accepted application! User cannot be found? Did they leave?" The application is treated as denied.
     - If the user is found, a one-time user invite to the `#new-support` channel is generated, which expires in 24 hours and has a one-time use. The user is also sent a DM with an invite to the guild and information about the support manager who accepted their application.
     - If the user's DMs are disabled, the embed turns orangish (#FC8C03) and displays: "SM accepted application! User DMs disabled, unable to contact them." The application is treated as denied.
     - If all goes well, the application embed is accepted and changes to the color green (#40FF36), and the accept/deny buttons disappear while the reactions remain.<br><img width="400" alt="image" src="https://github.com/plumpx/AppleSupport/assets/63246000/bf11b353-beb7-4b68-a0fc-e3159fac9965">


7. **Denial Process**

_Only Support Managers or user with ADMINISTRATIVE permissions in the Support Server are able to use this option._

   - Denied applications prompt a modal for the Support Manager or Admin to input a reason (optional). If a reason is provided, it is sent to the user along with a denial message.<br><img width="504" alt="image" src="https://github.com/plumpx/AppleSupport/assets/63246000/e2ab7e6d-05f8-43d0-a746-efd2d28f3911">

   - Similar to acceptance, there are checks for fetching the user and verifying DMs.
   - If all checks pass, the application changes to the color red (#FF5736), and the accept/deny buttons disappear while the reactions remain. Users can reapply, but there is a limit of three times per application wave (also limited to 99 applications due to Discord's limitations).<br><img width="600" alt="image" src="https://github.com/plumpx/AppleSupport/assets/63246000/734cfabf-4734-48ec-935e-c80d2813899a">

## Prerequisites

For this event to work correctly, the following channels need to exist in your Discord server:

- `#new-support`
- `#「📝」applications`

_(It's recommended to create a new one for each staff wave!)_

This comprehensive guide outlines every aspect of the staff application program, from the initial command to the acceptance and denial processes. Make sure to configure your bot and Discord server accordingly to ensure a smooth application experience for your users.
