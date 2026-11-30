# Zerotrace Writeups

Penetration testing writeups, HackSmarter lab walkthroughs and red team projects, built with [mdBook](https://rust-lang.github.io/mdBook/).

**Read it:** https://0x0trace.github.io/writeups/

## Writing a new page

1. Add a Markdown file under `src/` (e.g. `src/hacksmarter/newbox.md`), images under `src/assets/newbox/`.
2. Add a line for it in `src/SUMMARY.md`; that is the sidebar.
3. Preview locally with `mdbook serve --open`.
4. Push to `main`. GitHub Actions builds and deploys automatically.

Callouts use GitHub syntax: `> [!NOTE]`, `> [!TIP]`, `> [!IMPORTANT]`, `> [!WARNING]`.
