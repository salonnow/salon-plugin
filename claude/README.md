# Salon — Claude plugin

Manage your beauty salon on the **SALON platform** from Claude, by text or voice. The plugin
is designed for Mexican salons and works primarily in Spanish.

## What you can do

- Book, move, confirm or cancel appointments. Block time for a professional or the whole salon,
  or remove a block.
- Manage the service menu and staff assignments. Add or update client records.
- Prepare WhatsApp messages for a person at the salon to send.

You can also review upcoming birthdays, find clients who have not returned, see campaign
results and check sales for closed months and today. These reports and your salon's
subscription status are read-only. Payments happen on the SALON platform.

## Account and permissions

You need an account on the SALON platform. The salon owner decides who can use the connector.
During sign-in, you see the permissions requested for sales, appointments, client records and
contact information. The connector can only access salons and actions your account allows.

The connector and the included skill instruct Claude to read each proposed change back to you
and wait for your explicit confirmation before saving it. Asking Claude to skip the question
does not waive that requirement.

## What data flows, and where

- The plugin uses the Salon connector to read and write data through the SALON platform API
  under your account. The plugin itself stores nothing.
- For sales trends and forecasts, Claude may use its own web search, when available, to look up
  weather, holidays or local events. The skill limits the business information in those searches
  to the city, country, dates and, if needed to identify the city, the state. It excludes
  names of salons and people, contact details and sales figures.
- Tool results, including appointments, client names and sales figures, become part of your
  Claude conversation and are retained like other messages in that conversation.
- Client phone numbers returned as fields are masked. Claude reads back a new number you dictate
  in full so you can check it. If you request direct WhatsApp links for a confirmed audience,
  each link contains the client's full number. Those links also become part of your conversation.
- The connector never sends a message. A person opens a link or uses the WhatsApp queue on the
  SALON platform to send it. You, the salon owner and anyone you share a queued message with
  at the salon can see it. The skill excludes clients marked as do-not-contact from outreach.
  It tells Claude to include an opt-out in promotional messages it writes for the queue.

## Support

Contact soporte@salon.now or support@salon.now. You can disconnect the Salon connector in
Claude at any time or ask support to remove the connection the same day.

## Licence and trademarks

Licensed under the Apache License, Version 2.0. The names SALON and SALON NOW and their domains
are the property of SALON NOW INC and are not licensed with this plugin. A copy or modification
of this plugin may not be presented as SALON, as SALON NOW, or as an official SALON NOW INC product.
