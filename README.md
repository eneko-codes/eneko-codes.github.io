# Unbuilt

A developer blog written by hand in HTML and CSS and served as static files. There is no
framework, build step, package manager, dependency or JavaScript: every file in the
repository is the file a browser receives.

## Contents

| Path | Contents |
|---|---|
| `index.html` | The home page: the index of every post, newest first, or a note that there are none yet. |
| `posts/*.html` | One standalone HTML file per post (the folder appears with the first post). |
| `404.html` | The page shown for an address that does not exist. Its links are root-relative, so it is styled only when served, not opened from disk. |
| `style.css` | The single stylesheet shared by every page. |
| `feed.atom` | The Atom feed (RFC 4287) of every post. |
| `robots.txt` | Crawler access control (RFC 9309): the feed only. |
| `LICENSE.txt` | The copyright notice: all rights reserved. |
| `CLAUDE.md` | The full specification the site is built to. |
| `.nojekyll` | Tells GitHub Pages to publish the files as they are, without Jekyll. |
| `.github/workflows/check.yml` | The CI workflow that runs the validation and feed checks below on GitHub. |
| `.gitignore` | Keeps local macOS and editor files out of the repository. |

## Previewing

Open `index.html` in a browser. No server is needed: every internal link is relative and
names a file. The exception is `404.html`, whose root-relative links resolve only when
the folder is served.

## Adding a post

1. Create `posts/<slug>.html` from the post template under "Pages" in `CLAUDE.md`, with
   its title, description, date and body.
2. Add an entry for it to the post index in `index.html`, above the newest entry. The
   "There are no posts yet." message stays: CSS hides it once any post is listed.
3. Add an `entry` for it at the top of `feed.atom` and set the feed's `updated` to the new
   entry's.

## Checking

Validate with the Nu Html Checker in a throwaway container (Apple's `container` tool):

```bash
container run --rm --name personal-blog-validator -v "$PWD":/data:ro ghcr.io/validator/validator:latest vnu --Werror --also-check-css /data/index.html /data/404.html /data/style.css $(test -d posts && echo /data/posts)
```

Then confirm that no vendor-prefixed or proprietary CSS crept in; this prints nothing:

```bash
grep -rnE --include='*.html' --include='*.css' --include='*.js' -e '-(webkit|moz|ms|o)-|BlinkMacSystemFont|text-rendering|apple-|msapplication' .
```

That no file holds an email address; this prints nothing too:

```bash
git grep -nIiE '[[:alnum:]._%+-]+@[[:alnum:].-]+\.[[:alpha:]]{2,}'
```

That the feed is well-formed XML, and that the plain-text files are ASCII only:

```bash
python3 -I -c "import xml.dom.minidom; xml.dom.minidom.parse('feed.atom')"
```

```bash
LC_ALL=C grep -nP '[^\x00-\x7F]' LICENSE.txt robots.txt
```

The validation and the feed check also run on GitHub after every push and pull request
(`.github/workflows/check.yml`). They report problems; they do not stop a push from
being published, so run all the checks before pushing.
## Publishing

GitHub Pages publishes the root of `main` on every push.

## Licence

All rights reserved; see `LICENSE.txt`.
