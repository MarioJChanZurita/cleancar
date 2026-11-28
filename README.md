# CleanCar

This is the website for CleanCar. It is yours: plain HTML and CSS, with no build
step and nothing to install.

## Files

- `index.html`: the page. Open it in a browser, or upload it to any web host.
- `site.json`: the content of the page as data. Archzu builds `index.html` from it.
- `README.md`: this file.

## Editing

You can keep editing in Archzu, or change `index.html` by hand. If you edit the HTML
yourself, Archzu will not know about those changes: the next version it builds comes
from `site.json`.

## Hosting it yourself

Upload `index.html` to any static host (GitHub Pages, Netlify, Cloudflare Pages, an S3
bucket, your own server). It makes no external requests.

## The signup form

On a published page, the form sends each email to Archzu, where you can see and export
your signups. To collect them somewhere else, change the `action` attribute of the
`<form>` in `index.html` to your own endpoint or form service.

---

Built with [Archzu](https://archzu.com).
