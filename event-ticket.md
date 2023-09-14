# Ticketing System Explanation

**Event Trigger:** When users send a DM to the bot, it triggers this event.

**Event Description:** The ticketing system is designed to manage user requests within a Discord bot. It streamlines the process of creating and handling support tickets while ensuring a smooth user experience.

**Steps:**

1. **Blacklist Check:**
   - The system checks if the user is blacklisted from support.
   - If blacklisted, the user is informed and cannot create a ticket.

2. **Thread Creation:**
   - If the user doesn't have an open ticket thread, the bot creates a new thread for them.

3. **Ticket Tags:**
   - The created ticket is assigned specific tags for categorization.

**Ticket Categories:**
- Users can open tickets for various purposes, including:
   1. Sale Question/Issues
   2. General Support
   3. HWID Reset

**Opening a Ticket:**
- Users can open tickets in two ways:
   1. By sending a message to the Support Bot, which triggers the event.
   2. By clicking the "New Ticket" button in the support embed and filling out the popup modal.

**Ticket Limit:** Users can have only one open ticket at a time.

**User Notification:**
- When users open a ticket, they receive a message indicating the purpose of the ticket and an estimate of the expected response time.

**Message Handling:**
- The event handles user messages within the ticket thread, logging messages, processing attachments, and providing buttons for specific actions.

**Message Tag Replacement:**
- The event replaces `@here` or `@everyone` tags in user messages to prevent mass tagging.

**Webhook Trigger:**
- Messages sent by users in the Support DMs trigger a webhook to clone their username and profile picture.

**Additional Features:**
- Depending on the user's previous tickets, additional features such as listing subscriptions or resetting HWID may be available within the ticket thread.

**Language Detection:**
- The bot attempts to detect the user's language and provides an option for automatic translation if necessary.

**Prior Tickets:**
- Staff can access users previous tickets if available, making it easier to reference past interactions from the original opening thread message. There will be a dropdown listing the previous tickets.
