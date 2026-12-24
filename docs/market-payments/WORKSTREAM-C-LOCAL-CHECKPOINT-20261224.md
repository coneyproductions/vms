# #210 / #211 — consolidated Local checkout checkpoint, December24,2026

**Recording, staff confirmation and server-session persistence PASS. Full browser/shutdown qualification and Production remain HOLD.**

Minimum launch retains self-service booth selection, exclusive automatic reservation, automatic order creation, website payment and automatic payment recording. Only final booking confirmation may temporarily be staff-assisted. No manual orders, payment-link distribution or routine manual reconciliation.

## Latest verified milestone

Private source commit `e98bfe2e76f40a8f734485a0d79a57b85e05f8fb`, committed locally and NOT PUSHED. Final installed Market `0.16.63-local.20261224.210split9`, unchanged Square split5. Exact artifact/manifests retained privately; only sanitized documentation is published here.

**Exact booking-reference cause:** the fee name contains a Unicode middle dot. The C commerce table has mixed ASCII/UTF-8 columns; native WordPress whole-query charset validation consequently treats it as ASCII. Embedding the fee name literally in the new paid-reference predicate caused a schema-read refusal and, when that read was temporarily admitted, invalid-data rejection before the update reached MySQL.

**Minimum correction:** encode only the exact fee-name expected-old bytes as prepared hex, comparing `BINARY order_item_name=UNHEX(%s)`. Every original money/customer/payment/receipt/resource/job/session/lease/CAS predicate stays intact. Final payment/schema/ended guards are unchanged. No database isolation/schema change or callback suppression.

Actual wpdb/MySQL isolated schema proof: original Unicode query rejected, byte-equivalent ASCII-hex query updates one exact row, wrong preimage zero affected, original preimages preserved. Changed-scope WPCS0/0 and PluginCheck0 errors/2 inherited warnings on both sides,0 new. Earlier failed/nonrepresentative proof drafts retained; no full-plugin compliance claim.

Using retained synthetic PAID-state evidence without repeating payment/bookkeeping, the corrected native staff status path committed C `paid` and its closed paid proof. Normal capability/nonce-checked staff confirmation completed successfully. Separate fresh authenticated requests, including a new native Operator sign-in/session, verified `confirmed_paid`, valid durable paid evidence, no pending event, exclusive original booth and unchanged claim/generation/payment/deadline. This is NONPAYMENT server/session testing, not actual provider interoperability or browser persistence.

## Remaining blocker

The financial request body commits, but PHP shutdown still refuses the native resource-fingerprint diagnostic UPDATE. An isolated schema-read experiment exposed that later refusal; its failed source/process evidence is retained and the experiment is excluded from final source. No write permission was widened. The earlier recording failure is now fixed; the diagnostic failure remains separate. Whole-financial-request shutdown is NOT PASS.

Actual browser persistence was NOT RUN: separately required access approval remained pending; HTTPS/keychain trust/hosts/listeners were never opened. Server/session persistence does not substitute for browser qualification.

## Remaining path

1. Resolve the exact native diagnostic UPDATE/shutdown boundary and verify a clean complete financial request without replaying payment.
2. Complete actual browser refresh/session persistence.
3. Qualify accepted booth prices and Production merchant configuration; dispose independent infrastructure/candidate acceptance and separate Local→Staging→Production approval gates.

## Containment and retained evidence

Both disposable MySQL servers stopped and sockets absent; original private config/MU/policy hashes exact; provider wire disabled; all new grants permanently closed; temporary auth files removed. Confirmed and failed clones/logs/SQL archived privately with retain-review/removal disposition. Original runtime database never started. No new Square request, payment submission, original133 recovery, hosted change, delegation or cross-thread development. Protected historical native financial/order/meta/C records match retained preimages.133/A1/61/131/9715/B1 and old evidence remain protected; self-service recovery OFF; Agreements.56/Core/PathC untouched.

Prior private source milestones and component evidence (handoff, normal bookkeeping, native binding/environment/HPOS and financial/C CAS qualification) remain preserved at their declared scopes. Superseded artificial-composition proof stays superseded. Previous installed FAIL and failed shutdown chronology are not relabeled successful by this milestone.

Paused for direction. Production and independent infrastructure HOLD remain.
