# LatticeKit

Ask your assistant about the business you run on LatticeKit, whether it is a salon, a gym, a
studio or a racquet club, and have it ask for booking changes that a person at your business
approves. The plugin works in Claude Code, claude.ai, Cowork and Cursor.

## What it does

- Reads your business: what is booked today or this week, who a customer is and what they
  have booked, what is open to book and when, what you offer, which rooms, courts and
  equipment you have, and which bookings a closure would affect.
- Asks for booking changes: confirming, cancelling or moving a booking. Your assistant never
  makes the change itself. Each request waits in LatticeKit until a person at your business
  approves or declines it, and your assistant can tell you afterwards what happened to it.

It works inside a business that already runs on LatticeKit. It does not create a business,
change your account, take a payment or give a refund.

## What is in it

- One skill, "run your business", which tells your assistant how to answer from your records
  and how the approval step works.
- One connector, LatticeKit's own remote server at
  `https://api.latticekit.app/agent/v1/mcp`.
- A logo and the licence (MIT).

The plugin contains no scripts, hooks, commands or local servers. It runs nothing on your
computer and downloads nothing.

## What it connects to and what it sends

The connector talks to one place, `api.latticekit.app`, over HTTPS.

- You sign in on a LatticeKit page and choose what your assistant may do: read the business,
  and optionally ask for booking changes. LatticeKit issues the connection through OAuth; the
  plugin holds no password or key.
- When your assistant uses a tool, the tool's inputs go to LatticeKit: for example a date
  range, a booking's id, a customer's email address to look them up, or the change you asked
  for.
- LatticeKit sends back the records you asked about, which can include your customers' names
  and contact details. They are shown in your conversation with your assistant.
- Nothing is sent anywhere else, and the plugin stores nothing itself.

You can revoke the connection at any time in your LatticeKit console, under Agents.
LatticeKit's privacy policy is at https://latticekit.tech/privacy.

## Install

### Claude Code

This repository is a plugin marketplace. Add it, then install the plugin:

```
/plugin marketplace add LatticeKit/latticekit-plugin
/plugin install latticekit@latticekit
```

Then open `/mcp`, choose the LatticeKit connector and sign in.

### claude.ai and Cowork

Once LatticeKit is listed in Claude's plugin directory, add it from Customize, Plugins. Until
then, zip a copy of this repository without `.claude-plugin/marketplace.json` and upload it
under Customize, Plugins, Add, Upload plugin. Then connect the LatticeKit connector from the
plugin's Connectors tab and sign in.

### Cursor

Once LatticeKit is listed in the Cursor Marketplace, install it from there. Until then, use a
local copy, as described under "Try it from a local copy" below. Either way, sign in to
LatticeKit when Cursor asks.

## Use it

Once you are signed in, ask in plain language:

- "What's booked today?"
- "Is anything open tomorrow afternoon?"
- "We're closed Friday afternoon. Which bookings does that affect?"
- "Cancel the 3 pm tomorrow, the client called." Your assistant sends the request and tells you it is waiting for approval in LatticeKit.

## Try it from a local copy

In Claude Code, from the folder that holds your clone of this repository (not from inside
it, where Claude Code would also offer its `.mcp.json` as a project server):

```sh
claude --plugin-dir ./latticekit-plugin
```

In Cursor, put this folder at `~/.cursor/plugins/local/latticekit` and reload the window.

## Support and changes

Email hello@latticekit.app, or open an issue at
https://github.com/LatticeKit/latticekit-plugin/issues.

This repository is a read-only mirror, published from LatticeKit's main codebase: issues are
welcome here, and changes are made upstream.
