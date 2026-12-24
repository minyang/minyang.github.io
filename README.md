# Min Yang Jung's website

Built with [Hugo](https://gohugo.io/) and deployed via GitHub Actions to [minyangjung.com](https://minyangjung.com).

## Workflow

Going forward, just edit files in `content/`, preview locally with `hugo server -D --cleanDestinationDir`, and push to `master` to deploy.

## Analytics

Visitor analytics powered by [Umami Cloud](https://cloud.umami.is/websites/65dca465-e71f-4409-b25d-3814f1f3078b) (configured in `hugo.toml` under `[params.umami]`).

To exclude your own visits, open `https://minyangjung.com` in each browser, open DevTools Console, and run:

```js
localStorage.setItem('umami.disabled', 1)
```

*(Re-enable anytime with `localStorage.removeItem('umami.disabled')`. Local `hugo server` previews are already excluded automatically.)*
