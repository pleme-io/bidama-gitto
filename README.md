# bidama-gitto

gitto (ギット): git, as verbs — a repository read as commits, refs, branches and files, and written by commit, fetch, merge, push and clone, always through the git CLI (`ancestor?`, `exists?`, `get`, `list`, `info`, `read`, `diff`, `commit`, `create`, `delete`, `fetch`, `merge`, `push`, `clone`)

gitto (ギット): a blue bidama: git, as verbs — a repository read as commits, refs, branches and files, and written by commit, fetch, merge, push and clone, always through the git CLI (`ancestor?`, `exists?`, `get`, `list`, `info`, `read`, `diff`, `commit`, `create`, `delete`, `fetch`, `merge`, `push...

## Use

In a project's Bluefile:

```
source("bidama-gitto", "github:pleme-io/bidama-gitto", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("gitto", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/gitto/gitto.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/gitto` with its history.
