# Contributing

Pull requests welcome. Before opening one, check that your addition meets these criteria.

## What we're looking for

- **Active and maintained.** Last release/commit within ~12 months for software, content within ~24 months for resources, fresh enough for talks/podcasts that they're still relevant.
- **Focused on video infrastructure engineering.** Not general video editing, not consumer-facing apps, not marketing pages dressed up as resources.
- **Useful to engineers building production systems.** Codecs, packagers, CDN, observability, testing, security, captioning, color, broadcast workflow — the boring infrastructure layer.
- **Standard-quality license** for software, but **proprietary services and tools are fine** if they're standards-relevant or widely used. We list our competitors honestly.

## How to add an entry

1. Fork this repo.
2. Add your entry under the appropriate section in `README.md`.
3. Format: `- [Name](url) - One-line description, no marketing fluff.`
4. Keep entries alphabetized within each subsection where order isn't intentional. Section ordering within `## Section` blocks reflects rough authority/usage order — preserve that grouping.
5. Submit a PR with a brief explanation of why this entry meets the criteria.

## What we'll reject

- **Self-promotion of proprietary services that don't add unique value.** "Yet another video encoding API" without a differentiator gets a polite no.
- **Stale projects** — last commit >2 years ago, no maintainer activity.
- **Generic catch-all video editing apps** — try `awesome-video` for those.
- **Marketing fluff in descriptions.** "Industry-leading", "best-in-class", "cutting-edge" — rewrite the description plainly.
- **Affiliate or ref links.** Plain canonical URLs only.

## Good description examples

✅ `[Shaka Packager](https://...) - Google's open-source HLS/DASH packager with multi-DRM support.`

✅ `[hls.js](https://...) - The dominant open-source HLS player for browsers.`

❌ `[Acme Encoder](https://...) - The world's fastest most reliable video encoding solution for modern video infrastructure.`

❌ `[VideoTool](https://...) - Best-in-class video tooling.`

## Maintainers

This list is maintained by [MpegFlow](https://www.mpegflow.com). We'll review PRs within a week and merge in good faith. If your PR has been open longer than that with no response, ping us at [hello@mpegflow.com](mailto:hello@mpegflow.com) — sometimes notifications get missed.

## Disagreements about category

If you think an entry belongs in a different section than where we'd put it, mention it in the PR. We'll usually defer to your reasoning unless there's a strong reason otherwise.

## Removing entries

If you maintain a project listed here and want it removed, open an issue or PR. No questions asked.

If you find an entry whose project has died (last commit >2 years ago, broken site, abandoned), open a PR removing it.
