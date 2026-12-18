# rattonero.com

The Rattonero site, served by GitHub Pages at https://rattonero.com.

- `index.html`: the home page, the list of games.
- `games/<game>/`: one page per game. Downloads are not in git: they are assets of a
  release of this repository tagged `<game>-v<version>`, and the page links to the file
  (`/releases/download/<tag>/<file>`).

A new version of a game: make a release here with its tag and files, then update the
link, version, size and SHA-256 on the game's page.
