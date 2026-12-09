# Split this receipt

**Status — Planning for discussion.** No implementation has started. Project 1 is paused at its existing planning stage.

## Product

Friends at a restaurant need to work out who owes what when everyone shares a few dishes. One person creates a receipt room and enters the bill. Friends join from a link, claim their own items, and join shared dishes. The app allocates tax and tip and shows each person a clear amount. The final shares must reconcile exactly to the receipt total.

## Intended user and moment of need

A group has finished eating and is ready to pay. One friend has the receipt. Everyone can use a phone browser without installing an app or creating an account. The group needs to resolve shared plates and settle the exact total without passing around a phone or doing mental arithmetic.

## First useful release

The creator enters the receipt item by item, including each purchased item’s quantity and price, tax, discounts, service charge, tip and printed final total. They publish the room when receipt entry is ready. Each participant receives a personal link connected to that room. Opening it again restores that participant’s own selections. Participants choose the items and quantities they ordered, and can change those selections while the room is open. Each person sees their current calculated amount due, marked as provisional until the creator finalizes the split. The creator reviews the room and finalizes it. Final amounts are then locked and cannot be changed by participants.

The app supports manual entry and image viewing in the first release. It does not need OCR to complete the central workflow. If an OCR suggestion is added later, a person must confirm the item text and price against the receipt image before it affects the calculation.

## Core product rules to discuss

1. **Use integer cents.** Never use floating-point dollars for settlement.
2. **Quantities are bounded.** Each participant selects a quantity of each item. The room must not silently allocate more quantity than was purchased. The UI shows remaining quantity as participants select items.
3. **Participants resolve mismatches themselves.** Show selected and unselected quantities to the whole room. If a quantity remains unselected, flag the item so participants can contact each other outside the app and correct their selections. The app does not decide who ordered it and has no chat in the first release. Do not finalize while any billed amount remains unassigned, so calculated shares still reconcile to the receipt total.
4. **Tax and receipt discounts are allocated proportionally.** Item-specific discounts apply first. Remaining receipt-level tax and discount cents are distributed by each participant’s eligible item subtotal using largest remainder and stable tie-breaking.
5. **The receipt total is authoritative.** Require item subtotal plus tax, tip, service charge and adjustments to equal the printed total. A mismatch blocks publishing or finalization and shows the difference.
6. **Tip is the creator’s choice.** If shared, each participant including the creator gets a default share. If not shared, show the tip amount and that the creator covers it. Other participants’ amount due excludes it.
7. **Provisional and final amounts differ by state.** Selection changes recalculate provisional amounts while the room is open. Creator finalization stores a revision and freezes each participant’s final amount.
8. **Repeated actions are safe.** A participant’s link always resolves to the same participant in the room. Reopening or retrying a selection save cannot duplicate the participant or quantities.

## 60-second public demo

Open the fictional Salt Finch Noodle Bar receipt. The creator enters the item list and publishes the room. Ari opens their personal link and selects one miso noodles. Bo uses their link and selects one sesame bowl. Both select one portion of dumplings. Each can see the other participant’s name or email beside their selections. Compare the entered dumpling price with the receipt image and correct it. Show each person’s provisional amount, then have the creator finalize. The personal links now show locked final amounts. Reopen Ari’s link to show their selection remains and cannot be changed after finalization.

## Hardest engineering decision

Keep money allocation deterministic while edits arrive from multiple browsers. The proposed service is a small TypeScript client with a Fastify API and SQLite transactions. Join, claim, correction and settlement operations execute transactionally. Every room has a monotonically increasing revision. A client submits the revision it last observed. If the room changed meanwhile, the server returns the current room and asks the client to reconcile its intent rather than silently overwriting a newer claim or price.

Settlement is a pure function over an immutable snapshot of item prices, participants, claims, tax, tip and adjustment. It returns integer-cent allocations and a reconciliation result. The server checks the bill revision and whether it balances in the same transaction that records settlement. The same inputs must always produce the same shares.

## Proposed data model

- **Room** — ID, secret-token hash, restaurant label, currency, status, revision, created and expiry times.
- **Receipt image** — room ID, private object or local file reference, content type and size. Remove embedded metadata during image processing.
- **Participant** — ID, room ID, opaque personal-link token hash, participant-provided name or email for room visibility, join order and active state.
- **Line item** — ID, room ID, description, unit price in cents, purchased quantity, and optional adjustment type.
- **Selection** — participant ID, line item ID and selected quantity. One participant/item pair is unique.
- **Receipt totals** — tax, tip and printed final total, all integer cents.
- **Room event** — revision, actor, change type and timestamp. No payment credentials or payment events are stored.
- **Final split** — immutable finalized revision and each participant’s integer-cent total.

## Data and privacy

Use a new fictional receipt image and fictional restaurant details. Do not use a real restaurant receipt as demo content. A room link contains an unguessable secret. Guests see display names and claims, but not any unrelated browser identity. The receipt image and room data are accessible only through that room, excluded from application logs, and expire automatically after a short documented period such as 48 hours. Let the host delete the room immediately.

Photo input should be cropped or resized before upload and stripped of EXIF metadata. Avoid collecting names beyond a chosen display name. Do not collect payment card details or offer payment processing in the first release. Explain the private-link model so guests understand that anyone with the link can participate or view the receipt.

## Milestones

1. **Confirm product rules.** Agree how to treat discounts, service charges, alcohol restrictions, unequal dish shares and the final adjustment line.
2. **Build and verify settlement math.** Implement item split, tax and tip allocation, stable tie-breaking and exact reconciliation as a pure module. Validate using hand-worked fixtures.
3. **Implement room operations.** Add room creation, private links, participant joins, idempotent claims, revision conflicts, photo access and expiry.
4. **Build host and guest flows.** Create accessible receipt entry and correction, image zoom, item claiming, participant totals, unclaimed states and settlement confirmation.
5. **Exercise the product entry point.** Run a two-browser demo, refresh both clients, race claims and corrections, verify exact totals, then document setup and limitations.
6. **Test with a small dinner group.** Ask one group to use a fictional receipt before trying a real receipt with consent.

## Acceptance tests

- The Salt Finch demo produces shares of $21.01 and $21.90, summing exactly to $42.91, with expected item quantities selected by Ari and Bo.
- Two people save selections concurrently. Both selections survive, selected quantities never silently exceed purchased quantities, and retries do not duplicate a participant or quantity.
- Some purchased quantity remains unselected. The item and amount are visible to every participant, the room cannot be finalized, and participants can correct their selections after resolving it outside the app.
- A nine-cent mismatch between line items, tax, tip and receipt total blocks settlement and identifies the difference. A labeled adjustment can resolve it.
- Two edits arrive for the same room revision. The stale update receives the current room state and a recoverable conflict message.
- Finalization races a participant selection change. Either the selection is included in the frozen revision or the change is told the room is finalized and is not applied.
- After finalization, every participant’s personal link still opens their saved selections and final total, and cannot modify them.
- Tax and tip remainders are allocated deterministically. Across all people, each allocated tax and tip total exactly equals the entered cents.
- A participant link reconnects to the same room participant and restores that person’s saved selections. Active room participants can see names or emails beside selections. A view-only shared link uses anonymous participant labels and rejects edits.
- At 48 hours, the image is unavailable even for retained account rooms. Room data without any account is deleted. A retained room is accessible only to its account holder and people with whom it was explicitly shared.
- Refresh both guest clients and confirm the room state remains consistent. Complete all actions with keyboard controls and verify announcements for errors.

## One realistic person test

Ask three friends to use the fictional receipt in separate browser sessions. Give one person the host role and let the other two join from guest links. Ask them to claim a shared dish, find and correct one mistyped price against the image, and explain their final amounts. Observe whether they understand the unclaimed-item and rounding states without coaching. Record confusion and timing without collecting personal payment details.

## Questions for our planning conversation

1. Should every line item be split equally among claimants in the first release, or should guests be able to choose unequal portions?
2. For discounts and service charges, should the host enter one adjustment line, or should each adjustment have its own allocation rule?
3. Should the app accept receipts that already include tax and tip only, or should it also support calculating a suggested tip from a percentage?
4. Is a private room link with display names acceptable for the first release, given anyone who receives that link can view and edit the bill?

## Agreed decisions

- Participants use anonymous sign-in by default. Each receives a personal link that reconnects to their participant identity and selections. They may choose to create an account later by linking a verified email magic link to the current identity.
- The uploader and room creator is a participant in the room. They also have permission to enter and publish the receipt and finalize the split. Participants see the receipt, shared room status, each other's names or emails, and item selections. Their personal link restores their selections.
- Creating an account preserves the participant's existing identity and room access so they can return to rooms they joined.
- Tax and receipt-level discounts are allocated proportionally by eligible item subtotal. Item-specific discounts apply to the relevant item first. Integer cents and deterministic largest-remainder allocation preserve the exact receipt total.
- A whole-table service charge is split equally among participants, with leftover cents assigned by a stable rule.
- The creator decides whether tip is shared. If shared, each participant, including the creator, sees their allocated tip by default. If not shared, the receipt tip is visible, but the creator is shown as paying it and the other participants' amounts due exclude it.
- Every room, its structured data, and its image expire after 48 hours by default. If any participant creates an account, the room data is retained for that account. The receipt image still expires after 48 hours.
- An account holder can share a retained room for view-only access. Shared viewers see participant labels such as “User 1” and “User 2”, with no identifying profile information.
- If a quantity remains unselected, participants resolve who ordered it outside the app, such as by calling or messaging. The app flags the mismatch and prevents finalization until the selection is corrected. The app does not arbitrate or provide chat in the first release.
- Participants can change selections while the room is open. The creator finalizes once ready. Finalization locks selection and the final calculated amounts. The creator can see if selected orders plus shared charges reconcile with the receipt total.
- The app does not process payments, collect payment credentials, track who paid, or verify that money changed hands. It calculates amounts for the group to settle themselves.
- All room data expires after 48 hours unless a participant creates an account, in which case room data is retained for that account. The receipt image always expires after 48 hours.
- An account holder can share a retained room for view-only access. Shared viewers see participants as “User 1”, “User 2”, and so on, with no profile details.
