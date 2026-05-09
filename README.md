# Vellum Life Group Website

A static one-page landing site for Vellum Life Group.

## Preview locally

From the repository root, run any static file server. For example:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Files

- `index.html` - page content, structure, and the lightweight quote-form email handoff.
- `styles.css` - responsive visual styling.

## Form notes

The quote form currently opens the visitor's email app with the request details
pre-filled and addressed to `hello@vellumlifegroup.com`. Replace that email or
connect the form to a provider/backend when one is available.
