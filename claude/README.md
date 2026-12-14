# Salon — Claude plugin

Manage your beauty salon on the **SALON platform** from Claude, by text or voice. The plugin
is designed for Mexican salons and works primarily in Spanish.

- Book, move, confirm or cancel appointments. Block time for one professional or the whole salon.
- Update the service menu, staff assignments and client records.
- Review your client portfolio, sales for closed months and today's sales.
- Check your salon's subscription status. This is read-only; payments happen on the SALON platform.
- Prepare WhatsApp messages for someone at the salon to send.

The Salon connector reads and writes data under your account. The `salon-operations` skill
helps Claude choose the right tools, describe proposed changes and ask for confirmation.

## Account and permissions

You need an account on the SALON platform. The salon owner decides who can use the connector.
During sign-in, you see the permissions requested for sales, appointments, client records and
contact information. The connector can only access salons and actions your account allows.

## What data flows, and where

- The plugin uses one remote service, the Salon connector, which calls the SALON platform API
  under your account. The plugin itself stores nothing and calls no other service.
- Tool results, including appointments, client names and sales figures, become part of your
  Claude conversation and are retained like other messages in that conversation.
- Client phone numbers returned by the connector are masked. If you explicitly request WhatsApp
  links for a confirmed audience, each link contains the client's full number so it can open
  the chat. Those links also become part of your conversation.
- The connector never sends a message. A person at the salon sends it from the WhatsApp queue
  on the SALON platform or opens a link to send it from WhatsApp.
- Before any change, Claude reads it back and waits for your explicit confirmation. Asking Claude
  to skip the question does not waive that requirement.

## Support

Contact **soporte@salon.now** or **support@salon.now**. You can revoke access in Claude's
connector settings or ask support to remove the connection the same day.

## Licence and trademarks

Licensed under the Apache License, Version 2.0. The names SALON and SALON NOW and their domains
are the property of SALON NOW INC and are not licensed with this plugin. A copy or modification
of this plugin may not be presented as SALON, as SALON NOW, or as an official SALON NOW INC product.
