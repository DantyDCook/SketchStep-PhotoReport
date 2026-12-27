# SketchStep-PhotoReport

## PhotoReport MVP 0.1.2

The source package is version 0.1.2 at `119a5d7c9cbd736a822f3c3ab661c91812f64e08`. Subsequent to the original MVP notes, synthetic browser acceptance tests and CI execution configuration were added. Consult exact workflow receipts before claiming a passing build, live deployment, or physical-device acceptance.
Node 22: `npm install`, `npm run dev`, `npm run build`. Cloudflare Pages: main, `npm run build`, `dist`.

Import images or downloaded ZIP, enter report title, optionally assign floors/rooms/tags/captions, export PDF or editable ZIP. All processing is browser-local. Browser storage can be evicted; export backups. Restore replaces current draft, not a merge. ZIP limits: 200 MB compressed, 300 MB expanded, 1000 entries. HEIC depends on browser. Original backup images may contain sensitive EXIF. Use synthetic test data only.

See [acceptance gate](docs/ACCEPTANCE.md) and [exchange contract](docs/EXCHANGE.md). Build and browser acceptance not yet verified.
