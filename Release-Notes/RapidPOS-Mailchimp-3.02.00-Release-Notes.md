# Rapid POS Mailchimp Connector v3.02.00 Release Notes

**Release Date:** January 5th 2027

_This release makes addresses, tags, opt-ins and orders reach Mailchimp more reliably, and cuts down on repeated sync errors._

# Action Required: Turn Off Throttling After Every Mailchimp Connector Update

**You will need to complete these steps after this update and after each future Mailchimp Connector update.** Every update turns customer throttling back on, even if you turned it off after the last one, and it stays on until you turn it off.

While throttling is on, the connector sends only a small batch of customers to Mailchimp each day (by default, 3.33% of your plan's contact limit). Items, orders and downloads from Mailchimp are not affected.

We recommend pausing your Mailchimp campaigns until you have finished these steps:

1. In Counterpoint, go to **Connectors > MailChimp > MailChimp Configuration** and check that **MailChimp plan contact limit** matches your Mailchimp plan. If it is blank, no customers are sent to Mailchimp at all. If it is blank or wrong, contact RapidPOS support.
2. Wait for the first batch of customers to reach Mailchimp. A Message Center alert tells you throttling is on, and a daily reminder shows how many customers are still waiting.
3. In Mailchimp, open a few recently synced contacts and check that their names, email addresses, phone numbers and subscribe status match Counterpoint.
4. If everything looks right, choose **Connectors > MailChimp > Disable MailChimp Throttle** in Counterpoint. The rest of your customers start syncing right away, up to your contact limit, with no restart needed.

If something does not look right, leave throttling on and contact RapidPOS support.

## New Features & Improvements

### Choose whether a blank address is cleared in Mailchimp

You can now have a customer's address removed from Mailchimp when you blank it in Counterpoint.

- To turn this on, check **Allow Null (Blank Address Clears Mailchimp)** on the address row of the Mailchimp Field Mapping - Customers Up screen.
- The box is unchecked by default, so nothing is cleared until you check it.

### Orders wait until Mailchimp can accept them

The connector now holds an order as pending when its customer is not ready in Mailchimp, instead of sending it and having it rejected.

- Sales to a customer without a valid email address are sent once the customer has one.
- Orders for customers who are unsubscribed, archived, marked invalid or in error wait until the customer is eligible again.
- Walk-in sales are not sent.

### Only real changes send a customer again

The connector now re-sends a customer only when something it uses has changed, so bulk updates in Counterpoint no longer re-send large numbers of customers. A sale (with **Send Sales** on) or a newly matched tag still sends the customer.

### Safer manual Mailchimp records

A Mailchimp customer record you create by hand now picks up the customer's email address, and you can no longer save one that could never sync.

### Customer Filter is checked when you save it

Counterpoint now refuses a **Customer Filter** that is not valid when you save it, and a valid change takes effect right away.

### Administrators receive Mailchimp alerts

On a first install, we now add your system administrators to the Mailchimp alerts message group.

## Bug Fixes

### Changes, opt-ins and statuses are no longer lost

We fixed several cases where a customer's changes or status could be lost during a sync.

- An edit made while a customer is being sent now goes out on the next run.
- A text-message signup that fails for a temporary reason is kept and tried again.
- Unsubscribed and archived customers keep their status.
- With more than one Mailchimp account, a problem on one no longer changes the customer's status on the others.

### Address changes now reach Mailchimp

We fixed updated addresses not appearing in Mailchimp and old addresses coming back.

- This includes customers who have a mobile number in Mailchimp, and changes to address line 2 only.
- The connector no longer sends a partly filled address, and its log names the customer.
- A US state typed out in full is sent as its two-letter code.
- If the Customers Up screen has no address row, no address is sent.

### Tags are no longer dropped

The connector now keeps a tag waiting to be sent until Mailchimp has it.

- A tag is only marked as sent when it was actually sent.
- With more than one account, tags matched for one account are no longer applied to another.

### Orders and discounts are sent correctly

We fixed discounts and accounts being handled incorrectly on orders.

- Ticket discounts are no longer sent as 0%.
- Manual discounts no longer cause an order to be rejected.
- With more than one account, an order is only sent to an account where the customer is synced.
- A disabled or missing account no longer stops later order runs.

### Imports from Mailchimp keep full values

Imported dates and text are no longer cut short, such as 12/25/1900 being saved as 12/25/19.

- February 29 birthdays now import.
- A field that Mailchimp does not return no longer stops the customer from importing.

### Sales totals and calculated fields stay correct

Total spent and order count now keep updating, even if you turned on **Send Sales** after installing. Long or complex calculated field setups are no longer cut off or garbled.

### Fewer repeated errors and alerts

The connector now marks customers that Mailchimp cannot accept once, instead of failing on every run.

- Archived contacts are marked Archived.
- Mobile numbers that cannot receive texts are marked as an invalid SMS number.
- Email addresses that Mailchimp is blocking from new signups are marked as an invalid email.
- Other errors are retried after an hour.
- Customers left waiting in the sync queue are picked up again without restarting the service.

### Mobile numbers are filled in on Mailchimp records

Records created automatically now include the mobile number, and a number you type gets the country code added. The upgrade also fills in existing records that have no mobile number.

### Items over the sync limit no longer get stuck

Items over the **Max number of items to sync** limit are no longer left stuck, and an item changed while it is uploading is sent again.

## Maintenance

- Install and upgrade now complete on databases set to an older SQL Server compatibility level, and on companies without a RAPID user.
- If the service cannot start, the connector log now shows the reason.
