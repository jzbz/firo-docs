# firo-docs

The source of [docs.firo.one](https://docs.firo.one/): documentation for Firo
users and developers, written directly from the Firo source code. The site is
built with [Zensical](https://zensical.org/).

## Layout

| Path | Contents |
| --- | --- |
| `docs/user/` | User docs |
| `docs/dev/` | Developer docs |
| `docs/css/site.css` | Firo theme styles |
| `overrides/` | Sidebar, footer, and page metadata templates |
| `zensical.toml` | Site configuration and navigation |

## Building

The build needs [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/jzbz/firo-docs.git
cd firo-docs
uv sync --locked
uv run zensical serve
```

`zensical serve` previews the site at <http://localhost:8000/> and rebuilds
it when a file changes. `uv run --locked zensical build --strict` writes the
site to `site/` and fails on a broken internal link, which is what CI runs.

The Zensical version is fixed by `uv.lock`. To move to a newer one:

```bash
uv lock --upgrade-package zensical
```

## Deployment

`.github/workflows/docs.yml` builds the site for every pull request and
deploys every push to `master` to GitHub Pages. The custom domain is set in
the repository's Pages settings; no `CNAME` file is used.
