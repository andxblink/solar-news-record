# Solar News editorial record

The public, signed record of how stories on [solardach.news](https://solardach.news/) (German) and its English twin [solarroof.news](https://solarroof.news/) were written, checked, translated and corrected.

## Map

- `stories/` holds the public Markdown of each German story.
- `records/` holds one JSON per story: sources, assessments, findings, translation and revisions, as recorded.
- `events/` holds the numbered event files (draft, review, rewrite, translation, translation review, publication, live check). Each has a `.sha256` file listing the files to verify at that event's commit.
- `releases/` holds one JSON per verified public edition. One release number covers both domains; its story list names the locale of each page.
- `release-events/` holds edition events for releases without a story event.
- `timestamps/` holds OpenTimestamps proofs for each release file and the initial manifest, indexed in `index.json`.
- `verification/` holds the signers file and short verification notes.
- `rights.json` lists rights entries for every tracked path.
- `manifest.sha256` lists the SHA-256 of every other tracked file. It does not list itself; the signed Git tree covers it.

## Rights

Solar News licenses its own editorial text and original data under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Third-party quotations and referenced media retain their original rights.
