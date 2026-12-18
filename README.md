# OpenJBOD Docs

Source for the OpenJBOD documentation site, covering the
[OpenJBOD RP2040 board](https://github.com/OpenJBOD/rp2040) and its management
software, [Tank](https://github.com/OpenJBOD/tank).

The site is built with [MkDocs](https://www.mkdocs.org/) and the
[Material](https://squidfunk.github.io/mkdocs-material/) theme, and is published to
GitHub Pages by the workflow in `.github/workflows/pages.yml` on every push to `main`.

## Previewing locally

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
```

```bash
.venv/bin/mkdocs serve
```

Then open <http://127.0.0.1:8000>. Pages live under `docs/`, and the navigation is
defined in `mkdocs.yml`.

## API reference

The API reference page renders `docs/api/openapi.yaml`, a copy of
[`openapi.yaml` from the Tank repository](https://github.com/OpenJBOD/tank/blob/main/openapi.yaml).
The publishing workflow downloads the latest version from Tank's `main` branch before
each build, so the published site follows Tank. The committed copy is what local
previews use; refresh it by copying the file over from Tank.

## Publishing

In the repository settings, set **Pages → Build and deployment → Source** to
**GitHub Actions**. The workflow builds with `mkdocs build --strict`, so broken
internal links fail the build.
