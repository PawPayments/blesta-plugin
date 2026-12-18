# Changelog

The section of each version is the text of its GitHub Release.

## 2.2.0 — 2026-12-18

- A notification with an empty body is answered 400 (it was 401), and a signed one whose body is not a JSON object is answered 400 (it was 200, with nothing recorded).
- Bundled PHP SDK 2.2.0.

## 2.1.1 — 2026-10-11

- Payments are recorded only from PawPayments notifications; the client's return from the payment page no longer changes a payment.
- A partial payment kept after the invoice expires is applied to the client's invoices.
- The gateway accepts notifications only once its API key is set.

## 2.0.3 — 2026-08-28

- A paid invoice is recorded at the amount it was issued for; an underpaid one stays open, so the client can pay the rest.

## 2.0.1 — 2026-06-16

- First release: Blesta gateway with the PawPayments payment page.
