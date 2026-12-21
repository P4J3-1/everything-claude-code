---
name: local-business-agency
description: Run a small local-marketing agency that manages many Google Business Profiles from one account, collects reviews with QR and NFC review plates, and ships simple client sites. Use when the user asks to request or regain access to a client's Google Business Profile, verify a profile, build a direct review link, set up an NFC or QR review plate, or audit a local client's Google presence.
metadata:
  origin: P4J3
---

# Local Business Agency

Operate many local-business clients (restaurants, clinics, shops, trades) from one agency Google account without getting the account restricted, and turn happy customers into Google reviews.

## When to Activate

- the user wants access to a client's Google Business Profile (GBP) or asks why a profile shows as unverified or "copy"
- the user needs the direct "write a review" link for a business
- the user is preparing QR or NFC review plates for a counter, table or bag
- the user is creating the agency's own Business Profile
- the user wants a quick audit of a local client's Google presence

## Ground Rules

1. **Access belongs to the owner.** Never claim, request or verify a profile the client has not authorized. Record who authorized it and when.
2. **One agency account, owner invites it.** The fastest, safest route is always the owner adding the agency email as *Manager* (Profile > Business Profile settings > People and access > Add). It skips verification entirely.
3. **Do not hammer Google.** Many access requests or ownership claims in a short window from one account can lock new claims ("no more verification methods available") or send the account to the policies page. Batch at most a handful per day and stop for 2-3 days at the first warning.
4. **Never type passwords, one-time codes or payment data for the user.** The user completes those steps.
5. **No fake reviews, no review gating, no incentives for stars.** Ask every customer the same way. Google's policies forbid selective solicitation and paid reviews.
6. **Client data stays local.** Phone numbers, emails and place IDs of clients do not go into commits, logs or third-party services.

## Workflows

### 1. Request access to an existing profile

Use when the business already has an owner who is not the agency account.

1. Find the Place ID (from the sale record, or Google's Place ID finder).
2. Open `https://business.google.com/arc/p/<PLACE_ID>` while signed in to the agency account.
3. Fill: access level **Administrator**, relationship **Agency**, contact name, agency name, and allow the owner to see the requester email.
4. Submit and log the date. Google gives the owner a few days to answer; if there is no answer, some listings let the requester verify instead.
5. If the form keeps failing with a generic error, stop retrying. Ask the owner to invite the agency email directly (Ground Rule 2).

Form automation notes: dropdown positions shift when the owner line wraps, and pressing Escape can navigate away from the form. Select options and the submit button by accessibility reference, not by coordinates.

### 2. Claim a profile with no owner

Only with the business owner present or on record as authorizing it.

1. Search the business at `https://business.google.com/create`. A listing with no owner shows "Manage now".
2. Complete the claim. It appears in the account as unverified until verification finishes.
3. Verify with the owner: video verification is now the most common method (see Workflow 4).

### 3. Create the agency's own profile

- Category: the closest real one (for example "Internet marketing service"). Service-area business with **no public address** if clients are served on site.
- Add real services, real hours, phone, WhatsApp link and website. Write the description from what the agency actually does; no prices that may change, no superlatives.
- Creating the agency profile does **not** unlock more claims. Finishing pending verifications does.

### 4. Video verification

Google asks for **one continuous recording** (no cuts) showing:

1. **Location**: the street sign or a neighbouring business, proving the place is inside the stated service area.
2. **Business name in print**: a business card, sticker, uniform, vehicle or signage with the exact profile name. This is the most common reason for rejection; print something first if needed.
3. **Proof of management**: equipment, a booking system, stock or tools that only the business would have, used by the person recording.

Thirty to sixty seconds is enough. Review takes from a few days to a few weeks.

### 5. Direct review link

Build the link that opens the "write a review" dialog, not the listing:

- From the Place ID: `https://search.google.com/local/writereview?placeid=<PLACE_ID>`
- From the owner panel: "Ask for reviews" gives `https://g.page/r/<CODE>/review`

Share links (`maps.app.goo.gl`, `share.google`) open the listing, not the review dialog. Do not print them on plates.

The open-source tool [Avalia Facil](https://github.com/P4J3-1/avalia-facil) turns either input into the link, a QR code, NFC instructions and a WhatsApp message, entirely in the browser.

### 6. QR and NFC review plates

- Write the direct review link (Workflow 5) as a **URL record** on an NTAG213 or NTAG215 tag. NTAG213 holds about 130 characters, which fits both link formats.
- Print the same link as a QR code next to the NFC area so phones without NFC still work.
- Test with two different phones (Android and iPhone) before installing the plate.
- Lock the tag only after the test passes; a locked tag cannot be rewritten if the link changes.
- If the agency wants to change destinations later without touching the plate, encode an agency-owned redirect URL instead and keep the redirect table under version control.

### 7. Ten-minute presence audit

Check and report, with the evidence for each item:

| Item | Pass when |
|---|---|
| Ownership | the agency account appears as Manager or Owner |
| Verification | status is verified and the profile is public |
| Category | primary category matches what the business sells most |
| Hours | real hours, including holidays |
| Contact | phone, WhatsApp and website all open the right place |
| Photos | real photos of the place, team and work; no stock images passed off as the client's |
| Reviews | recent reviews exist and recent ones have replies |
| Website | loads on mobile, shows the same name, address and phone as the profile |

Report "not measured" for anything you could not check. Never invent ratings, review counts or results.

## Anti-Patterns

- Claiming many listings in one sitting from the agency account.
- Printing share links instead of review links on plates.
- Using stock photos as if they were the client's work.
- Asking only happy customers for reviews, or offering discounts for five stars.
- Keeping client passwords; ask for an invite instead.

## Related Skills

- `seo` for the client website behind the profile
- `brand-voice` for review replies and posts in the client's voice
- `lead-intelligence` for finding local businesses that need this service
- `marketing-campaign` for paid campaigns that point to the profile or site
