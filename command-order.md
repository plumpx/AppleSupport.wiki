# /order `shop*` `invoice*`<br><img src="https://plumps.net:1337/role2/?name=Support Command&color=%239B59B6">

The order command allows staff members to check orders based on a shop and the order id. The shops are automatically listed as options and the invoice is the order/invoice ID for the order on that shop.

## Usage Information
Command can be used in any channel to check a order.
> 401 error typically means the order is not from our shop. Review all order errors [here](https://github.com/plumpx/AppleSupport/wiki/order#order-errors-sellix).

| Parameter  | Required* | Additional Info |
| ---------- | --------- | --------------- |
| shop     | true      | Select one of the options (Sellix Default) |
| invoice | true | This is the invoice/order id |

Example of command usage<br>
<img src="https://user-images.githubusercontent.com/63246000/208828137-0ed0ec8a-a6a9-479c-abfc-2c90cb2f2ddb.png" width=35% height=35%><br>
> ⚠️ Never provide a screenshot of the message embed to a user!

The **FBI INFORMATION** section is automatically generated if the bot is able to locate a users username based on the key they received after ordering. If there is the message "Unable to locate key". This just means the key is not claimed or the key is not on FBI panel. If you see **DASH KEYS** this is referencing the old Apple Panel. Any information regarding old keys being transferred needs to be done with [@cavatard](https://discord.com/users/907378444432715877) or [@stoned](https://discord.com/users/932014119136137226).

### Order Status
| Status | Information |
| - | - | 
| `COMPLETED` | Payment was received and order was completed. The user was emailed a copy of their key and instructions. You will also have access to the buttons "Request Email Verification" and "Bypass Verification" |
| `PENDING` | Payment has not yet cleared and funds are still not received. The payment window is still open. |
| `WAITING_FOR_CONFIRMATIONS` | Crypto payment was received now we are waiting for 2+ confirmations |
| `VOIDED` | This means the order was cancelled. Typically this is a result of not receiving money during the allowed payment window. |
| `PARTIAL` | User didn't pay the full balance/amount due only some of the balance. |
| `REFUNDED` | Money was returned to customer by Payment Admin - [@cavatard](https://discord.com/users/907378444432715877) |
| `REVERSED` | Payment was charged back. |
| `CUSTOMER_DISPUTE_ONGOING` | User has a open dispute regarding their payment. "Charge back Attempt" |

### Order Errors (Sellix)
> Sourced from [Sellix Developer Docs](https://developers.sellix.io/#errors)<br>

STATUS | MEANING
-- | --
400 | Bad Request - Invalid parameters
401 | Unauthorized - Unable to authenticate
403 | Forbidden - The request is not allowed
404 | Not Found - The specified resource could not be found.
406 | Not Acceptable - You requested a format that isn't json.
429 | Too Many Requests - You have reached the rate limit
500 | Internal Server Error - We had a problem with our server. Try again later. These are rare.
503 | Service Unavailable - We're temporarily offline for maintenance. Please try again later.

## Extra Information
**Never overshare**<br>
When looking at a order embed never provide the user with their email address, item purchased, or FBI information (if applicable). This is in-case they got a hold of someone order ID you never want to expose their information. Always have them verify it. If they are having trouble you can provide the first 2-3 characters of their email address and the @. So example plump@gmail.com I would say your email is something like pl***@gmail.com. If they still cannot provide email contact admin.