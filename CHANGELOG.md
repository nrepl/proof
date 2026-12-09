# Changelog

## main (unreleased)

### Features

- [#26](https://github.com/nrepl/proof/pull/26): A profile for [neotop](https://github.com/bbatsov/neotop), an OCaml toplevel behind an nREPL server, and a column for it in the compatibility matrix. `proof serve -like neotop` acts like nREPL.

## 0.3.0 (2026-11-25)

### Features

- [#23](https://github.com/nrepl/proof/pull/23): A clients tab on the compatibility matrix page, with how many of the checks each client depends on every server passes.

### Changes

- [#22](https://github.com/nrepl/proof/pull/22): The bundled profiles have short names, with versions from their `version` snippets, so the servers in the compatibility matrix get columns of the same width.
- [#24](https://github.com/nrepl/proof/pull/24): `session.persistent` evaluates something else between a definition and its use, so it catches a server that keeps only what each eval uses.
- [#24](https://github.com/nrepl/proof/pull/24): The profile of repartee checks that each expression in an eval gets its own value.
- [#24](https://github.com/nrepl/proof/pull/24): `proof serve -like dialtone` and `-like repartee` act like nREPL, as neither server has the quirks of its scenarios anymore.

## 0.2.0 (2026-11-03)

### Features

- [#18](https://github.com/nrepl/proof/pull/18): The `version` snippet, so reports and the compatibility matrix show which version of a server proof checked.
- [#18](https://github.com/nrepl/proof/pull/18): `proof matrix -html`, which builds the compatibility matrix as a web page, and the daily matrix of the bundled profiles on [GitHub Pages](https://nrepl.github.io/proof/).
- [#19](https://github.com/nrepl/proof/pull/19): Profiles for nbb and let-go, and scenarios for `proof serve` that act like them.
- [#20](https://github.com/nrepl/proof/pull/20): Client profiles for clojure-cli.repl and `bb repl --connect`.

## 0.1.0 (2026-10-26)

Initial release.

### Features

- Checks for what clients need from a server's replies to `describe`, unknown ops, sessions, `eval` and `stdin`, and for every message the server sends (the `wire.*` checks).
- [#4](https://github.com/nrepl/proof/pull/4): Client profiles, which send what CIDER, Calva, Conjure, vim-fireplace, REPLy and neorepl send while connecting and evaluating code ([#6](https://github.com/nrepl/proof/pull/6), [#8](https://github.com/nrepl/proof/pull/8)).
- Profiles for nREPL, Babashka, ClojureCLR, Basilisp, jank, dialtone and repartee, which come with proof, and expected failures that can't go stale.
- `proof matrix`, which builds a compatibility matrix out of the JSON reports of several servers.
- [#1](https://github.com/nrepl/proof/pull/1): `proof proxy`, which checks what a client sends to a server, with `-record` for starting a client profile ([#5](https://github.com/nrepl/proof/pull/5)).
- [#2](https://github.com/nrepl/proof/pull/2): `proof serve`, a server for the tests of clients that can behave like other servers ([#3](https://github.com/nrepl/proof/pull/3)).
- [#10](https://github.com/nrepl/proof/pull/10): Binaries for Linux, macOS and Windows on every release, and a GitHub Action for running proof in the CI of a server.
- [#11](https://github.com/nrepl/proof/pull/11): Checks for `interrupt`, and scenarios for nREPL's interrupt bugs in `proof serve`.
- [#12](https://github.com/nrepl/proof/pull/12): Checks for `load-file`, and `load-file` in `proof serve`.
- [#13](https://github.com/nrepl/proof/pull/13): Checks for completions and lookups, and nREPL's `completions` and `lookup` in `proof serve`.
- [#14](https://github.com/nrepl/proof/pull/14): Checks for requests that go wrong: frames that aren't requests, fields of the wrong type and clients that go away in the middle of an eval.
