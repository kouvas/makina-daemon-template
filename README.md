# makina-daemon-template

A [deps-new](https://github.com/seancorfield/deps-new) template for creating
CLI-based daemon services built with [lambdaisland/makina](https://github.com/lambdaisland/makina)
and [lambdaisland/config](https://github.com/lambdaisland/config).

## What you get

- **Makina component system** — `system.edn` declares components and wires them via `#makina/ref`
- **lambdaisland/config** — layered config from EDN files, env vars, and CLI flags; `#config` reader tag
- **lambdaisland/cli** — subcommand dispatch with `run` and `show-config` commands
- **Worker component stub** — a generic `system/worker.clj` to replace with your daemon logic
- **Telemere logging** — `util/log.clj` wrapper with `info` / `warn` / `error` macros
- **Kaocha testing** — `tests.edn` config + sample test; run with `clojure -M:kaocha`
- **REPL dev helpers** — `dev/user.clj` with `go` / `refresh` / `stop!` / `restart!`

## Forking / owning this template

deps-new locates a template by mapping its coordinates to a resource path:

```
:template <top>/<main>  →  resources/<top>/<main>/template.edn
```

This repo uses `template/makina-daemon` as a neutral placeholder. If you publish
the template under your own org (e.g. on GitHub as `acme/makina-daemon-template`),
rename `resources/template/` → `resources/acme/` and use `:template acme/makina-daemon`.

## Usage

### Install deps-new (once)

```bash
clojure -Ttools install-latest :lib io.github.seancorfield/deps-new :as new
```

### Generate a project from this template (locally)

```bash
clojure -Sdeps '{:deps {local/root {:local/root "/path/to/makina-daemon-template"}}}' \
  -Tnew create :template template/makina-daemon \
               :name myorg/myapp \
               :company '"Acme Corp"'
```

### Generated project structure

```
myapp/
├── deps.edn
├── README.md                     # includes {{company}} and {{now/year}}
├── .gitignore
├── dev/
│   └── user.clj                  # REPL helpers
├── resources/
│   └── myapp/
│       ├── config.edn            # Default config values
│       ├── dev.edn               # Dev-profile overrides
│       └── system.edn            # Makina component graph
└── src/
    └── myorg/
        └── myapp/
            ├── app/
            │   ├── config.clj    # Makina + config wiring
            │   └── main.clj      # CLI entry point (-main)
            ├── system/
            │   └── worker.clj    # Generic Makina component stub
            └── util/
                └── log.clj       # Telemere logging wrapper
└── test/
    └── myorg/
        └── myapp/
            └── worker_test.clj   # Sample Kaocha test
```

## Template variables

| Variable          | Passed via         | Default          | Description                              |
|-------------------|--------------------|------------------|------------------------------------------|
| `{{top}}`         | `:name` (prefix)   | —                | Code namespace prefix, e.g. `myorg`      |
| `{{main}}`        | `:name` (suffix)   | —                | App name / CLI binary name, e.g. `myapp` |
| `{{company}}`     | `:company`         | `"My Company"`   | Human-readable owner name (README, etc.) |
| `{{description}}` | `:description`     | see template.edn | Short project description                |
