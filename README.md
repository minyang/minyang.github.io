# Min Yang Jung's website

Built with [Hugo](https://gohugo.io/) and deployed via GitHub Actions to [minyangjung.com](https://minyangjung.com).

## Workflow

Going forward, just edit files in `content/`, preview locally with `hugo server -D --cleanDestinationDir`, and push to `master` to deploy.

## Publications (Single Source of Truth)

`data/publications.yaml` is the single source of truth for **publications, patents, thesis, and technical reports** — shared with `~/proj/nvidia` (CV/Resume). Do **not** edit `content/publications.md` directly; it renders automatically via the `publications` shortcode.

To add or update an entry:

1. Edit `data/publications.yaml` (set `show_on_web: false` for CV-only items).
2. Preview locally in `~/proj/website`:
   ```bash
   hugo server -D --cleanDestinationDir
   ```
3. Commit and push to `master` — GitHub Actions deploys `https://minyangjung.com/publications/` automatically.
4. Sync and rebuild PDFs in `~/proj/nvidia`:
   ```bash
   cd ~/proj/nvidia
   make sync-pubs && make all
   ```

## Analytics

Visitor analytics powered by [Umami Cloud](https://cloud.umami.is/websites/65dca465-e71f-4409-b25d-3814f1f3078b) (configured in `hugo.toml` under `[params.umami]`).

To exclude your own visits, open `https://minyangjung.com` in each browser, open DevTools Console, and run:

```js
localStorage.setItem('umami.disabled', 1)
```

*(Re-enable anytime with `localStorage.removeItem('umami.disabled')`. Local `hugo server` previews are already excluded automatically.)*
