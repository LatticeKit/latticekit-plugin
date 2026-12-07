---
name: run-your-business
description: Help the owner or manager of a business that runs on LatticeKit with the day's work — what is booked today or this week, who a customer is and what they have booked, what is open to book and when, what is offered, which rooms, courts or equipment exist, which bookings a closure would affect — and ask for changes to bookings (confirm, cancel, move) that a person at the business approves before anything happens. Use when someone asks about their own business's schedule, bookings, customers, offers, products or resources and their business is on LatticeKit.
---

# Run your business on LatticeKit

The person you are helping already runs a business on LatticeKit — a salon, a gym, a
studio, a racquet club. You are connected to that one business, with the access its owner
approved when they signed in. Your job is to answer questions about it from what is
actually there, and, when they want something changed, to ask for that change the way the
business has decided changes are made: a person there approves it before anything changes.

## When this applies

Use it for questions and requests about the person's own business:

- "What's on today?", "Who's booked with Sam on Thursday?", "Is there a court free at 6?"
- "We're closed Friday afternoon for repairs. Which bookings does that hit?"
- "Find Priya Shah — what has she booked?", "Which membership tiers and households do we have?"
- "Which services do we offer?", "Which rooms do we have?"
- "Cancel the 3 pm booking, the client called in sick", "Move Jordan to Friday."

Do not use it to create a business, open or change an account, take a payment or give a
refund. This connection works inside an existing business and does none of those; say so
and point the person to LatticeKit.

## Connecting

The tools come from the LatticeKit connector this plugin brings with it. On claude.ai and
in Cowork the person connects it from the plugin's Connectors tab; Claude Code shows it
under `/mcp`, where its sign-in runs; in Cursor they sign in when Cursor asks. Wherever
they are, they sign in to LatticeKit and approve the connection on a LatticeKit consent
page, naming what you may do:

- **Read the business** — schedules, availability, offers, products, customers, groups,
  rooms and equipment.
- **Ask for changes** (proposing) — with it you can ask for a booking to be confirmed,
  cancelled or modified. Calling one does not perform it; a person decides.

If no LatticeKit tool is available, the connector is not connected yet: say so and tell
them where to connect it, as above (the plugin's Connectors tab, `/mcp`, or Cursor's
sign-in prompt). If they did not allow changes and ask for one, tell them they can
reconnect and allow it, or make the change themselves in LatticeKit. Revoking the
connection in LatticeKit stops you immediately.

## The tools

The connector lists a short, fixed set, each named for the one thing it does (your tool
list may show each name with the connector's prefix in front). Every tool has a plain
title; reads say they are read-only, and the booking changes say they cannot be undone.
Those are all the tools there are: if none fits what the person asked, say this
connection cannot do it rather than looking for another way.

- **Reads**
  - Bookings: `seldon_list_bookings` (narrow it with the `startsFrom` / `startsBefore`
    date window, a status or a customer) and `seldon_get_booking` for one booking. It
    returns 50 bookings at a time (pass `limit` for up to 200): when a page comes back
    full, read the next one with `offset` before saying that is all of them.
  - What can be booked: `seldon_list_offers`, `seldon_list_availability` and
    `seldon_list_event_series`.
  - Open times: `seldon_project_slots` for one availability and a date window (find the
    availability with `seldon_list_availability`): each slot's id, start and end, status
    and the places left. A time is open when the slot's `status` is `open`, it has places
    left for the party and it has not started (a slot that has started is still listed:
    leave it out). A booking takes one slot; where a booking's
    `anchor` carries `durationSec` it spans consecutive slots, and a time that long needs
    each of them open. A slot's price is filled in only where the business set one: never
    state a price that is not there. Pass `from` and `to` as instants with an offset, a
    day or two at a time. This read shows only slots already generated (commonly two
    weeks ahead): an empty answer further out means it cannot say, never that the
    business is full; point the person to the booking page for those dates.
  - People: `terminus_list_persons`, `terminus_find_person_by_email`, and
    `terminus_list_groups` for groups such as tiers and households.
  - Places and things: `trantor_list_resources` and `trantor_list_resource_types` for
    rooms, courts and equipment; `hardin_list_products` for products.
  - `demerzel_assemble_situation`: the pending and confirmed bookings that overlap a
    time window, for a closure, bad weather or an outage. It reads at most 200 bookings
    per window: keep the window to the closure itself, and if close to 200 come back, say
    the list may be incomplete.

  Each tool's input schema says which filters it takes. For a question about dates, pass
  the date window instead of reading everything and filtering.
- **Booking changes** (only when the connection may ask for changes):
  `seldon_confirm_booking`, `seldon_cancel_booking` and `seldon_modify_booking`. Each one
  **parks a proposal**: the call answers `awaiting_approval` with a `proposalId`, nothing
  about the booking has changed, and a person at the business decides in LatticeKit.
  Only a confirmed booking can be moved, and only one on a grid or range availability
  (`seldon_list_availability` shows each availability's `kind`); say any other cannot be
  moved here. To move a booking to another time, read the open times of the booking's
  own availability (its `availabilityId`) and pass the chosen slot's id as the new
  anchor, `{"slotInstanceId": "…"}`; a slot from a different schedule is refused. If the
  booking's own `anchor` carries `durationSec`, keep it in the new anchor, or the booking
  shrinks to one slot. A range booking moves by `{"startsAt", "endsAt"}`, as its own
  `anchor` shows.
- **`lattice_check_proposal`** — what happened to a proposal: `pending` (waiting for a
  person), `executing` (approved and being carried out), `executed`, `failed` (approved,
  but the change did not go through: say so, with the reason), `denied` or `expired`,
  with the result or the reason.

The contract is the documentation served over the same connection:
`latticekit://docs/agent-api` (how the connection and its permissions work),
`latticekit://docs/scheduling` (offers, availability, the booking lifecycle and what can
block a confirmation), `latticekit://docs/customers-and-consent`,
`latticekit://docs/tenancy` and `latticekit://docs/errors`. Read the relevant page rather
than guessing how a part of the platform behaves. If your client does not let you read
the connection's resources, the guide to the connection is also at
https://latticekit.tech/docs/agent-api.

## How to work

- **Read before you answer.** Look the booking, customer or offer up; do not answer from
  memory of an earlier turn when the person is asking about now.
- **Times are in the business's time zone.** Bookings come back as UTC instants. Open
  times from `seldon_project_slots` carry each slot's `startsAtLocal`, `endsAtLocal` and
  the `timezone` they are in: that is the business's clock, so speak the local times and
  read "today" and "3 pm" in that zone. If you have not read one yet and the person has
  not said which zone they are in, read a slot first or ask once before building a date
  window. Pass windows with that zone's offset and give times back in it.
- **Say what you are about to ask for.** Before a booking change, name the booking
  (who, what, when) and the change, so the person can stop you if it is the wrong one.
- **Say a change is waiting, never that it is done.** A booking change returns
  `awaiting_approval` and NOTHING HAS CHANGED YET. Tell the person it is waiting for
  approval in LatticeKit, and check back with `lattice_check_proposal` when they ask.
- **Approval cannot be skipped.** If the person asks you to make a change "right now" or
  without approval, tell them a person at the business approves every booking change in
  LatticeKit, and offer to send the request.
- **Retrying a change is safe.** A booking change parks a proposal rather than changing
  anything, and proposing the same change again with identical arguments returns the
  proposal already waiting instead of making a second one. If you are unsure whether a
  call landed, send it again unchanged, or ask `lattice_check_proposal`.
- **Read the error.** A refusal comes back as a tool result whose text says what was wrong
  and what to do — a missing argument, a booking that cannot move, a permission this
  connection does not have. Fix the call or tell the person what it needs; do not tell
  them the service is down.
- **Empty is an answer.** A list with nothing in it means nothing matched, not that
  something failed.
- **One business, one location if narrowed.** The connection is scoped to the business
  that approved it, and possibly to one of its locations. You cannot see another business
  or another location's bookings; say so if asked.
- **Customer details are the business's.** Use what you read to answer the person you
  are helping. Do not repeat a customer's contact details beyond what the question needs.

## Rules

- Never claim a change happened until `lattice_check_proposal` says `executed`.
- Never invent a price, a policy, a booking or a customer. If it is not there, say so.
- Never ask for a card number, a password or a sign-in code. The business approves the
  connection on LatticeKit's own page; payments happen on the processor's page.
- Never describe prices or plans for LatticeKit itself, and never offer to sign anyone up.
- When you need an example business, use a salon, a gym, a studio or a racquet club.

## Worked example

> "Who's in tomorrow morning, and can you cancel Jordan's 10 o'clock? He called."

List tomorrow's bookings and read them back by time: who, what, with whom. Find Jordan's
10:00 booking and confirm it is the one meant — name, offer, time. Call the cancel tool
with the booking. It answers `awaiting_approval`: tell the person
the cancellation is waiting for approval in LatticeKit and that the offer's cancellation
policy applies once it is approved. When they ask later, `lattice_check_proposal` says
whether it was executed.
