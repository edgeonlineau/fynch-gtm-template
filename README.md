# Fynch Event Tracking — GTM Custom Template

A Google Tag Manager **Custom Tag Template** that loads
[Fynch](https://github.com/edgeonlineau/fynch), a zero-config, client-side event
tracker. Add the tag once and Fynch attaches its own listeners on load and pushes
form, click, scroll, chat, and booking events to the `dataLayer` — no snippet to
paste and no code to maintain in the container.

## What it does

The tag injects the Fynch script from a public CDN (jsDelivr or unpkg). Fynch then
publishes events to `window.dataLayer` under event names of the form
`fynch.<action>` (e.g. `fynch.form_lead`, `fynch.click_to_call`), with the event
details under a single `fynch` object (read in GTM as `fynch.<param>`, e.g.
`fynch.context`, `fynch.provider`). There is nothing to call or configure after it
loads.

## Setup

1. Add the tag: **Tags → New →** choose **Fynch Event Tracking**.
2. **Version:** leave on _Use the version bundled with this template_ (recommended),
   or choose **Pin a specific version** and enter an exact npm release (e.g. `0.3.0`).
3. **CDN:** jsDelivr (default) or unpkg.
4. **Triggering:** fire once per page on **Initialization - All Pages**.

To consume the events, create a **Custom Event** trigger — an exact name such as
`fynch.form_lead` for one action, or the regex `^fynch\.` to match them all — and map
`fynch.*` Data Layer Variables to your GA4 (or other) tags.

Full event reference, the `fynch.context` roll-up, and a ready-made, PII-safe GA4
wiring example are documented in the Fynch repository:
<https://github.com/edgeonlineau/fynch#readme>.

## Notes

- **Version pinning:** _Use the version bundled with this template_ resolves to a
  `LATEST_VERSION` constant fixed at publish time — it never changes on its own. To move
  to a newer Fynch, update to a newer version of this template, or pin a version.
- **Subresource Integrity:** GTM's sandboxed `injectScript` API cannot set an SRI hash.
  If SRI is a hard requirement, load Fynch via the Custom HTML snippet documented in the
  Fynch repository instead.
- **Permissions:** the template only requests injection of scripts from
  `cdn.jsdelivr.net` and `unpkg.com` under the `@edgeonline/fynch` path.

## License

Apache License 2.0 — see [`LICENSE`](LICENSE).
