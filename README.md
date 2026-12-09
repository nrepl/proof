# proof

[![CI](https://github.com/nrepl/proof/actions/workflows/ci.yml/badge.svg)](https://github.com/nrepl/proof/actions/workflows/ci.yml)

> the nREPL compatibility suite

proof checks whether an nREPL server will actually work with the clients
people use (CIDER, Calva, Conjure, vim-fireplace, REPLy and so on). It
talks to the server over a socket like any client would, runs a set of
checks against it and tells you what's broken and which clients it breaks.
It can also check the other side of the conversation, i.e. the requests
an nREPL client sends, and stand in for other servers in a client's
tests.

The [nREPL protocol spec](https://spec.nrepl.org) is still a draft and in
a few places it disagrees with what clients actually do. When that
happens proof sides with the clients. After all, a server that follows
the spec to the letter, but that CIDER can't connect to, is not much use
to anyone. All such differences are tracked in
[doc/spec-changes.md](doc/spec-changes.md), so the spec can catch up
eventually.

## Quick Start

proof is a single binary. You can download it from the
[releases](https://github.com/nrepl/proof/releases) or install it with Go
1.23 or newer:

```shell
$ go install github.com/nrepl/proof/cmd/proof@latest
```

Next you'll need a profile for your server. That's a small TOML file that
tells proof how to start the server and gives it a few snippets of code in
the server's language:

```toml
name = "My server"

[launch]
command = ["my-server", "--port", "0"]
port-pattern = 'nREPL server started on port (\d+)'

[snippets.value]
code = "(+ 1 2)"
value = "3"
```

The [profiles](profiles) folder has complete profiles for nREPL itself,
Babashka, nbb, Basilisp, ClojureCLR, jank, let-go, dialtone (Erlang),
repartee (Elixir) and neotop (OCaml), which you can use as a starting
point. They come with proof as well, so `proof run babashka` will check Babashka (provided you
have it installed). The [compatibility matrix](https://nrepl.github.io/proof/)
shows how all of them do, and it's updated every day.

Now you can run the checks:

```shell
$ proof run my-server.toml
```

proof will start your server, run the checks against it and shut it down
afterwards. For every check that didn't pass you'll see what happened,
which clients are affected and links to the client code in question:

```
session
  PASS   session.clone                clone returns a new session
  PASS   session.persistent           Definitions persist within a session
  FAIL   session.isolated             Sessions don't share state
         a fresh session sees state set in another one: "*1" gave [":proof-marker"]
         why: CIDER keeps a separate tooling session so its own evals don't clobber the user's *1, *2 and friends; shared state corrupts them.
         see: CIDER clones a main and a tooling session on connect https://github.com/clojure-emacs/cider/blob/9e049baa.../lisp/nrepl-client.el#L740-L760
```

A failure always means that some client won't work properly with your
server (or that users will lose data). If your server simply does
something differently from the reference nREPL implementation, you'll
get a warning instead.

Some of the checks send what a particular client sends, the way it sends
it, e.g. `cider.connect` sends the requests CIDER sends while connecting.
That way the report tells you directly whether CIDER, Calva, Conjure,
vim-fireplace, REPLy, neorepl, clojure-cli.repl and `bb repl --connect`
will work with your server.

## Checking Clients

If you're working on a client, `proof proxy` can sit between it and a
server and record everything the two of them say to each other:

```shell
$ proof proxy -listen 127.0.0.1:7888 babashka
```

Connect your client to port 7888, use it for a while (or run its test
suite against it) and press Ctrl-C when you're done. proof will then
check the requests your client sent - e.g. that every request has an
`id`, that `need-input` gets answered with `stdin` in the right session
and that sessions get closed in the end. Here a failure means that some
server won't work properly with your client, and the report links to the
server code in question.

To see how your client deals with the replies of different servers, run
its tests against `proof serve`. It's a small nREPL server that behaves
like nREPL itself, unless you ask it to behave like some other server in
one particular way:

```shell
$ proof serve -listen 127.0.0.1:7888 last-value no-err
```

Here it sends only the value of the last form (like Basilisp, jank and
let-go) and drops what the code prints to stderr (like Basilisp, nbb
and let-go). `proof list` shows all the scenarios, and every
one of them is something a real server does (or something TCP can do to
the replies). `-like jank` turns on all of jank's scenarios at once, and
`proof list` shows the other servers it can behave like.

## Documentation

- [Usage](doc/usage.md) - checking your server, reading the report,
  running proof in CI, comparing servers and checking your client
- [Profiles](doc/profiles.md) - all the profile options, the snippets and
  known failures
- [Design](doc/design.md) - the general approach and how checks are graded
- [Hacking](doc/hacking.md) - building and testing proof, adding checks
  and servers
- [Spec Changes](doc/spec-changes.md) - gaps and disagreements found in
  the draft spec so far
- [Contributing](CONTRIBUTING.md)

## Status

proof is still in its early days. Right now it covers the core of the
protocol (`describe`, unknown ops, `eval`, sessions, `stdin`,
`interrupt`, `load-file`, completions, lookups and the wire format),
requests that go wrong, what CIDER, Calva, Conjure, vim-fireplace, REPLy,
neorepl, clojure-cli.repl and `bb repl --connect` send while connecting,
evaluating code and loading files, the requests clients send and the
server differences clients have to deal with, and `proof list` will show
you all the checks.

Check out [PLAN.md](PLAN.md) for what's next.

## Why "proof"?

Many nREPL clients are named after drinks (CIDER, neat, mezcaml, chaser,
etc). proof is not a client, so it bends the rule a bit, but it still
belongs at the bar. The proof of a spirit is a measure of its strength,
which is more or less what this tool measures for nREPL servers. And
running it gives you proof that your server works with the existing
clients (or a list of the reasons why it doesn't). :-)

## License

Copyright © 2026 Bozhidar Batsov and contributors.

Distributed under the Apache License 2.0. See [LICENSE](LICENSE).
