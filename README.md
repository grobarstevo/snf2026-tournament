# SNF 2026 tournament guide

The guide and live bracket site for the 2026 SNF basketball tournament in Canton, Ohio: [snf2026.netlify.app](https://snf2026.netlify.app).

**What it's for:** players, families and visiting lodges used it to follow brackets and live scores, and to find the gyms and events. It's a community project: free to use, with no ads and nothing for sale. It stays online as the record of the 2026 tournament.

## How it works

- `index.html` is the whole site, in English, Serbian Latin and Serbian Cyrillic.
- Scores come from a Google Sheet, read through the `/gs/*` relay in `_redirects`.
- `sw.js` keeps it working with no internet.

## License

The code is open source under the [Apache License 2.0](LICENSE). The tournament's name, logo and artwork belong to their owners and aren't covered. The details are in [NOTICE](NOTICE).

Everyone taking part is asked to follow the [Code of Conduct](CODE_OF_CONDUCT.md).
