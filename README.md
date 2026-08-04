# OrbitQL Wiki package

This folder is ready to use as a GitHub Wiki repository.

## Publish

1. Enable the Wiki in the OrbitQL repository settings.
2. Clone the Wiki repository: `git clone https://github.com/OWNER/REPOSITORY.wiki.git`.
3. Copy the contents of this folder into that clone, preserving `assets/`, `_Sidebar.md`, and `_Footer.md`.
4. Replace `DEMO_URL` and verify repository-specific links.
5. Commit and push.

GitHub Wiki page links are intentionally extensionless in `_Sidebar.md`. Inline Previous/Next links use Markdown filenames and work in the Wiki renderer.

## Before publication

- Replace `DEMO_URL`.
- Confirm the final repository owner/name.
- Decide whether to expose the current experimental installation notes.
- Update `SECURITY.md` with a private reporting channel.
- Recheck status statements against the commit being documented.
