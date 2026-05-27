# Forms Stripped — Pianoles Lars Nelissen Mirror

Only the WordPress header search form is stripped from all pages.
All GHL iframes are preserved verbatim (see `ghl-forms-preserved.md`).

## Stripped: WordPress Search Form

The form with `role="search"` and `class="ct-search-form"` that submits to
`https://pianoles-larsnelissen.com/?s=...` (WordPress search endpoint).

This form is stripped because:
- It POSTs to the WordPress `/?s=` endpoint
- That endpoint will not exist once Lars deletes the WP site
- It is a site-navigation utility form, not a contact/lead form

### Instances stripped (4 total — one per page):

| Page | Form selector | Action URL (before strip) |
|------|---------------|---------------------------|
| `/` (Home) | `<form role="search" class="ct-search-form" action="https://pianoles-larsnelissen.com/">` | `https://pianoles-larsnelissen.com/` |
| `/pianoles/` | `<form role="search" class="ct-search-form" action="https://pianoles-larsnelissen.com/">` | `https://pianoles-larsnelissen.com/` |
| `/about/` | `<form role="search" class="ct-search-form" action="https://pianoles-larsnelissen.com/">` | `https://pianoles-larsnelissen.com/` |
| `/contact/` | `<form role="search" class="ct-search-form" action="https://pianoles-larsnelissen.com/">` | `https://pianoles-larsnelissen.com/` |

**Total stripped: 4 WP search form instances (1 per page)**

## Not Stripped: All GHL Forms

See `ghl-forms-preserved.md`. The GHL iframes on Home, About, and Contact are untouched.

## Note on `ct-search-form` in CSS

The Blocksy theme inline CSS contains references to `.ct-search-form` as a CSS
class name (in `<style>` blocks). These CSS rules are **not** stripped — they are
stylesheet definitions, not form elements, and removing them would not affect
function (the form element is gone) but removing them would require parsing and
modifying the large inline CSS block. The CSS class definitions are harmless.
