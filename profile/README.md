<p align="center"><img src="https://geirshq.dev/logo.svg" alt="geirs logo" width="96"></p>

<h1 align="center">geirs</h1>

<p align="center">Typed API clients from OpenAPI 3.0 and 3.1, for Rust, Python, Go, TypeScript, Swift, Kotlin and Java.</p>

<p align="center">
  <a href="https://geirshq.dev">Website</a> ·
  <a href="https://geirshq.dev/guide/getting-started">Getting started</a> ·
  <a href="https://github.com/geirs-dev/geirs">Repository</a> ·
  <a href="https://github.com/geirs-dev/geirs/releases/latest">Latest release</a>
</p>

geirs reads one OpenAPI spec and writes typed models and an API client in
each language you ask for. The output is plain source code:

- **No runtime dependency.** The helpers a client needs are written into
  the generated code, so there is no geirs library to install.
- **Lint-clean.** The language's own formatter formats it, and its strictest
  linters report nothing.
- **Deterministic.** Templates, not AI: the same spec and config always give
  the same files, so `geirs check` can verify them in CI.
- **No silent gaps.** When geirs cannot generate part of a spec, it stops
  with an error instead of leaving that part out.

```bash
cargo install --locked geirs
geirs generate openapi.yaml -l python -o client
```
