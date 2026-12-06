# Project Notes

## Current State
- AcademicPages/Jekyll source for rpyron/rpyron.github.io; custom domain colubroid.org.
- Desktop checkout: ~/Projects/Website. README covers cloning, editing, preview, and publishing.
- Ruby 3.3.14 and Bundler 2.5.23; Gemfile.lock tracks dependencies for macOS and Linux.
- A clean copy of tracked source plus proposed additions built successfully; every active page image reference is tracked.
- Docker uses the same Ruby/lockfile and bundle exec; Docker is not installed here, so container execution is unverified.

## Key Decisions
- Keep the source CV and original Squarespace scrape outside the public repo; neither is required to build.
- Publications retain imported HTML formatting and are edited directly in _pages/publications.md.
- People/Research use shallow banners; Publications/Collaborators images remain smaller and uncropped.
- Exclude project handoff/setup files and the local scrape from generated output.
- Preserve CNAME and Microsoft 365 email DNS. Do not push without explicit authorization.

## Open Questions
- Whether to archive the original CV and Squarespace scrape separately for historical reference.

## Next Steps
- Clone/pull on the laptop and follow README for preview.
- Test Docker on a machine with Docker installed.
- Check the Pages deployment after this authorized push.
