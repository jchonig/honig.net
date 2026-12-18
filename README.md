# honig.net

honig.net website

## Setup

### Store Flickr API key in .env

```bash
FLICKR_API_KEY=<ENTER KEY HERE>
```

### Enable git hooks

```bash
git config core.hooksPath git-hooks
```

## Dependency updates

[Renovate](https://docs.renovatebot.com) opens pull requests for:

* The `ruby` image and `github-pages` gem used by the local Jekyll
  container in `build/`.
* The `uv` image used by the watcher in `docker-compose.yml`.
* The Bootstrap and Bootstrap Icons versions in the `Makefile`.
* The cdnjs libraries loaded by `docs/jch/wifi-qr-generator.html`.
* The hooks in `.pre-commit-config.yaml`.
* GitHub Actions versions.

Docker images and Actions are pinned by digest. CI runs only the
pre-commit checks on these pull requests, so test changes to `build/`
locally with `make` before merging.

The `ruby` image is held at 3.3, the version
[`actions/jekyll-build-pages`](https://github.com/actions/jekyll-build-pages)
uses to build the live site. The `github-pages` gem cannot run on Ruby
4: its `commonmarker` dependency requires Ruby older than 4.0. When
GitHub moves Pages to a newer Ruby, update the `allowedVersions` rule
in `renovate.json` to match.
