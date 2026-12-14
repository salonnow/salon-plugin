# Salon — Claude plugin

Run your beauty salon on **SALON** from Claude, by text or by voice: book, move, confirm and
cancel appointments; block hours of the agenda for the salon or one professional; keep the menu
and the professionals' assignments; add and update clients and read the client portfolio; see
closed months and today's sales; check the salon's own SALON subscription status (read-only —
payment happens in the SALON app); and write WhatsApp messages to clients that a person at the
salon then sends from the salon's own WhatsApp. Spanish-first, built for Mexican salons.

The plugin bundles two things:

- the **Salon connector** — the remote MCP server, which reads and
  writes your salon's data through the SALON API under your own SALON account;
- the **`salon-operations` skill** — the workflow playbooks (which tool first, what to read back
  before a write, how a message to a client is written) and the output style, so Claude does
  not have to work the sequence out from tool names every conversation.

## Account and permissions

You need an account on the SALON platform. The salon owner decides who can use the connector.
During sign-in, you see the permissions requested for sales, bookings, clients and contact
information. Claude can only access salons and actions your account allows.

## What data flows, and where

- The plugin uses the Salon connector to read and write data through the SALON platform API
  under your account. The plugin itself stores nothing. When you ask about sales trends, Claude
  may use its own web search for local weather, holidays and events.
- Tool results — appointments, client names, sales figures — become part of your conversation
  on Claude and are kept by it like any other message in that conversation.
- Phone numbers that come from SALON are shown masked, and the connector never reads a number
  out. One exception you ask for explicitly: when you request WhatsApp links for an audience
  you confirmed, each link carries that client's full number inside the link (that is
  what makes it open the chat), and those links are part of your conversation too.
- The connector never sends a message by itself: a WhatsApp message is left in the SALON app's
  queue (or handed to you as a link) and a person sends it.
- Every write — a booking, a cancellation, a block, a menu change, a new client, a queued
  message — is read back to you and happens only after you say yes. Asking it not to ask
  ("no me preguntes") does not skip that question.

## Support

Contact soporte@salon.now or support@salon.now. You can disconnect the Salon connector in
Claude at any time or ask support to remove the connection the same day.

## Licence and trademarks

Licensed under the Apache License, Version 2.0. The names SALON and SALON NOW and their domains
are the property of SALON NOW INC and are not licensed with this plugin. A copy or modification
of this plugin may not be presented as SALON, as SALON NOW, or as an official SALON NOW INC product.
