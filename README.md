# garden

Public notes, built with [Quartz](https://quartz.jzhao.xyz) and served at <https://atilileri.github.io/garden>.

1. `content/` is generated from a private repo by an export script. Only pages marked `publish: true` are exported, and only after a leak scan and a manual review.
2. Don't edit `content/` by hand: the next export overwrites it.
3. `.github/workflows/deploy.yml` builds the site with `quartz-community/action` on every push to `main`. It uses only GitHub's built-in token.
