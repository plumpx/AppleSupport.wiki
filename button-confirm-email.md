# Confirm Mail Button Command
The `Confirm Mail` button command allows you to send a verification email to the user based on their order information. Once the user verifies the provided code from the email, additional buttons will be unlocked for staff to use.

## Usage
1. Click the `Confirm Mail` button to trigger the verification email process for the user's order.

## Execution
1. The button click event triggers the `Confirm Mail` command.
2. The command retrieves the user's email address from the embed containing the order information.
3. A verification code is generated (always 8 digits) and inserted into a template email.
4. The email is sent from `applecheatsemail@gmail.com` to the user's email address, including the verification code.
5. The user verifies the code and unlocks additional buttons for staff actions.
6. The embed is updated to indicate that the email has been sent.

## Example Usage
Click the `Confirm Mail` button to initiate the verification email process for the user's order.

## Example Email
<img src="https://i.imgur.com/2yEB30T.png" width=50% height=50%>

In the example above, the user will receive an email with a verification code ("12345678" in the image). The reference code at the bottom of the email corresponds to the ticket number where the email was requested.

## Bypass Email Verification Button
The `Bypass Email Verification` button allows administrators to bypass the email verification process in specific scenarios.

## Usage
1. Click the `Bypass Email Verification` button to bypass the email verification process.
2. This button should only be used by approved administrators and in specific circumstances.

## Additional Information
For questions or assistance related to this command, please contact [Cavatard](https://discord.com/users/907378444432715877), [plump](https://discord.com/users/780514956424642580), or [Stoned](https://discord.com/users/932014119136137226).
