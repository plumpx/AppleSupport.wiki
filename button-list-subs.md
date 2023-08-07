# List Subs Button Command
The `List Subs` button allows you to display subscriptions for a specified FBI username. This command is useful to retrieve subscription information for a user.

## Usage
1. Click the `List Subs` button to display the subscriptions associated with a specific FBI username.

## Execution
1. The button click event triggers the `List Subs` event.
2. The command retrieves subscription data for the FBI profile in the embed.
3. For each subscription, an embed is created to display the subscription details, including the game name, subscription ID, start date, and end date.
4. The embed also includes buttons to add time to the subscription.
5. If the subscription's end date is in the future, the embed color is set to green to indicate an active subscription.

## Example Usage
Click the `List Subs` button to see subscriptions for the FBI username defined in the embed.

## Additional Information
For assistance or questions regarding this command, please contact [Cavatard](https://discord.com/users/907378444432715877), [plump](https://telegram.com/plumpx), or [Stoned](https://discord.com/users/932014119136137226).

## Sub Embed Colors and Time Markers
| Subscription Status | Color       |
| ------------------- | ----------- |
| Active              | Green       |
| Expired             | Default (RED)     |
