# {{name}}

{{description}}

## Development

Start a REPL with dev dependencies:

```bash
clojure -A:dev
```

Inside the REPL, the `user` namespace is loaded automatically and gives you:

```clojure
(go)                      ; Load config + start all components
(refresh)                 ; Reload changed namespaces and restart
(stop!)                   ; Stop all components
(restart! :system/worker) ; Restart a single component
(error)                   ; Show last component error
```

## Running

Run the daemon (blocks until killed):

```bash
clojure -M -m {{top/ns}}.{{main/ns}}.app.main run
```

Show resolved configuration and its sources:

```bash
clojure -M -m {{top/ns}}.{{main/ns}}.app.main show-config
```

## Configuration

Default values live in `resources/{{main/file}}/config.edn`.
Environment-specific overrides go in `resources/{{main/file}}/dev.edn` (dev profile).
Local secrets or overrides go in `config.local.edn` (git-ignored).

Environment variables follow the double-underscore pattern, e.g. `MYAPP__WORKER__SOME_KEY`.

## Building an Uberjar

```bash
clojure -T:build uber
```

---

Copyright © {{now/year}} {{company}}
