# The Pyron Lab Website

AcademicPages/Jekyll source for https://colubroid.org, published by GitHub Pages
from rpyron/rpyron.github.io, branch main, repository root.

## Start on another computer

Install Git and authenticate to GitHub on that computer, then:

```sh
mkdir -p ~/Projects
cd ~/Projects
git clone https://github.com/rpyron/rpyron.github.io.git Website
cd Website
```

On an existing checkout, run `git pull --ff-only` before editing. Commit and
push work before switching computers so it can be pulled on the next machine.
Read NOTES.md for current state and AGENTS.md for repository instructions.

## Edit content

| Content | File |
| --- | --- |
| Homepage | _pages/about.md |
| People | _pages/people.md |
| Research | _pages/research.md |
| Publications | _pages/publications.md |
| Collaborators | _pages/collaborators.md |
| Sidebar, profiles, site identity | _config.yml |
| Navigation | _data/navigation.yml |

Add images under images/, using URLs such as /images/people/name.jpg.
Publications contain intentional HTML formatting imported from the CV.
The Word CV and original Squarespace scrape are not build dependencies.
Compiled JavaScript is tracked; npm is only needed when rebuilding it.

## Preview with Ruby

Use Ruby 3.3.14 (recorded in .ruby-version) through a Ruby version manager.
Homebrew's ruby@3.3 is another option on macOS; add its bin directory to PATH
and check `ruby --version` first. Avoid macOS system Ruby.

```sh
gem install bundler -v 2.5.23
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve --config _config.yml,_config_docker.yml
```

Open http://localhost:4000. Restart the server after editing _config.yml.
Keep Gemfile.lock tracked. Update dependencies deliberately using Bundler.
For a build without a server: `bundle exec jekyll build`.

## Preview with Docker

Install Docker with Compose, then run:

```sh
docker compose up --build
```

Open http://localhost:4000; stop with Ctrl-C. Docker uses the same Ruby version
and lockfile. VS Code can also reopen the included devcontainer.

## Save and publish

Review your diff, update NOTES.md, then stage the intended changes:

```sh
git diff
git status
git add <changed-files> NOTES.md
git commit -m "Describe the change"
git push origin main
```

Push only when explicitly requested. Pushing main publishes the site.
Check the repository Actions tab for the Pages deployment result.
Local editing and preview do not publish changes.

CNAME must contain colubroid.org. GitHub Pages manages the custom domain and
HTTPS; the GitHub user-site address redirects to the custom domain.
Microsoft 365 email DNS records must remain untouched.

## Template

Based on [AcademicPages](https://academicpages.github.io/), derived from
Minimal Mistakes. See LICENSE for licensing and attribution.
