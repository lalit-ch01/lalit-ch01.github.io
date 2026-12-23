# lalit-ch01.github.io

One page about [Lalit Chaudhari](https://lalitchaudhari.dev), an AI engineer and full stack developer in Pune.

- **Particle field.** 16,742 dots form a portrait, then break apart and re-form into a new figure for each project. Plain WebGL, no libraries. It respects reduced motion settings and has a pause button.
- **Ask bar.** Ask the page a question and it answers from its own text, with citations. If the text doesn't cover it, it says so. The search is BM25 in plain JavaScript and runs in the browser.

Everything is in `index.html`. The search index is built from the page text on load, so editing the text updates the answers. `assets/portrait.bin` holds the portrait, 5 bytes per dot: column, row, size, accent, depth.

Font: [Mona Sans](https://github.com/github/mona-sans), SIL Open Font License.
