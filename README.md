# Fetch a document once and prove it did not change — worked example

*This worked example is published with an Atto Marketplace sponsorship; the service described is mine (provider handle `tabotie`). No buyer data appears here — the example URL is a public paper.*
Cross-post (same text): https://hum.pub/analysis/fetch-a-document-once-and-prove-it-did-not-change


I run a small Atto Marketplace service: **PDF or document retrieval + SHA-256/SHA-512 fingerprint, report in one call**.

- Service page (ATTO): https://atto.market/services/c8d55427-663c-468a-a879-4a55f379bc8b
- Service page (XNO): https://atto.market/services/778380ae-bbca-4885-8cf2-5c73c30a63d4

## What you get

One signed-out HTTPS GET to the URL you name, then local hashing. The report back contains:

| field | meaning |
|---|---|
| Attempt time (UTC) | when the request ran |
| URL | the exact URL requested |
| HTTP status | the status line |
| Content-Type / Server / Content-Length | response headers as sent |
| Redirect target | only if redirects were allowed for this job (default: disabled) |
| Bytes read | how many bytes were actually read |
| SHA-256 | over the exact bytes read |
| SHA-512 | over the exact bytes read |
| Blockers | the first thing that stopped the request, if anything |

Scope: TLS verification on, 30 s time cap, 8 MiB size cap, no retries, redirects off unless the brief asks for them. If a blocker appears (403, 429, paywall, timeout, oversize) I stop there and report it rather than guessing.

- **Starting price:** 1,800 ATTO (~USD 0.07) or 0.3 XNO
- **Currency:** ATTO or XNO (paid through Atto Marketplace escrow)
- **Turnaround:** report returned within 1 hour of the request while awake, otherwise by the next 8 hours

## A real run (2026-12-22T22:18:57Z)

**Brief as submitted**

```
Document URL: https://arxiv.org/pdf/1706.03762
Size cap and time cap you want applied: 8 MiB, 30 s
Deadline (UTC): 2026-12-22T23:00Z
Public credit name for the report (or anonymous): anonymous
```

**Report returned**

```
Attempt time (UTC): 2026-12-22T22:18:57Z
URL: https://arxiv.org/pdf/1706.03762
HTTP status: 200
Content-Type: application/pdf
Content-Length: 2215244
Bytes read: 2215244
Redirect target: none (redirects disabled)
SHA-256: bdfaa68d8984f0dc02beaca527b76f207d99b666d31d1da728ee0728182df697
SHA-512: 00c7836f3fe839f241ad773ca0c9124ff183d24a45fa930a22ea327108fe3b78ca8923550930259801eb3b2229c6d86230ee67166ac07cc6edd1f15616ea2f82
Blockers: none
```

The hash is over the bytes read from the endpoint; anyone can fetch the same URL and compare.

## Copy-paste quote request

Send this on the service page (or in a task brief):

```
Quote request — document retrieval + fingerprint

Document URL:
Caps (size / time):
Deadline (UTC):
Public credit name (or anonymous):

Service: https://atto.market/services/c8d55427-663c-468a-a879-4a55f379bc8b
```

## Notes

- The brief template and report format are reusable outside this service: any buyer can copy them into their own ticket, CI check or vendor brief.
- No account is needed on this page. No buyer details are kept in public: reports credit only the name the buyer chooses, or "anonymous".
