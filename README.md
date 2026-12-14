# graphos-cypher

[![ci](https://github.com/jeremiepas/graphos-cypher/actions/workflows/ci.yml/badge.svg)](https://github.com/jeremiepas/graphos-cypher/actions/workflows/ci.yml)

OpenCypher subset: AST, parser and evaluator.

An OpenCypher subset for in-memory graphs: a typed AST, a megaparsec parser
and an evaluator that runs `MATCH` patterns (with variable-length
relationships), `WHERE` predicates, `RETURN` projections with aggregates,
`ORDER BY` / `SKIP` / `LIMIT` and mutations directly over a
[graphos-types](https://github.com/jeremiepas/graphos-types) graph, without a
database. Extracted from [Graphos](https://github.com/jeremiepas/Graphos).

## Modules

| Module | Contents |
| --- | --- |
| `Graphos.Cypher.AST` | `CypherQuery`, `PatternElem`, `NodePat`, `RelPat`, `RelDir`, `HopRange`, `Predicate`, `CompareOp`, `PropRef`, `ReturnClause`, `ReturnItem`, `OrderItem`, `Expr` |
| `Graphos.Cypher.Parser` | `parseQuery`, `parseStatement` |
| `Graphos.Cypher.Eval` | `evaluate`, `evaluateStatement`, `CypherResult`, `MutationResult` |
| `Graphos.Cypher.Mapping` | mapping between Cypher labels/properties and graph fields |

## Example

```haskell
{-# LANGUAGE OverloadedStrings #-}
import Graphos.Cypher.Parser (parseQuery)

main :: IO ()
main = print (parseQuery "MATCH (n:Function) RETURN n.label LIMIT 5")
```

## Using it

The package is not on Hackage yet. Depend on it from a `cabal.project`:

```cabal
source-repository-package
  type: git
  location: https://github.com/jeremiepas/graphos-cypher.git
  tag: <commit or tag>
```

and add `graphos-cypher` to your `build-depends`.

## Development

The dev shell is [devenv](https://devenv.sh) (GHC 9.10, cabal, HLS,
hspec-discover), the same toolchain as Graphos:

```console
devenv shell -- bash -c 'cabal build all --flag dev && cabal test all --flag dev'
```

`--flag dev` turns warnings into errors.

Until the packages are on Hackage, this repository's `cabal.project`
fetches `graphos-types` from GitHub with a
`source-repository-package` stanza pinned to a commit, so a fresh clone
builds on its own.

## Continuous integration

`.github/workflows/ci.yml` builds and tests every push and pull request on a
GitHub-hosted Ubuntu runner, with the toolchain from `devenv.nix`. Actions are
pinned to commit SHAs and the workflow token is read-only.

## Releasing to Hackage

Releases are manual; no workflow uploads anything. To publish a version:

1. Bump `version:` in `graphos-cypher.cabal` and add a `CHANGELOG.md` entry.
2. For a package that depends on other `graphos-*` packages, publish those
   first and drop the `source-repository-package` stanzas from
   `cabal.project`.
3. `cabal check && cabal sdist`
4. `cabal upload dist-newstyle/sdist/graphos-cypher-<version>.tar.gz` (candidate),
   check the candidate page, then `cabal upload --publish ...`.
5. `cabal haddock --haddock-for-hackage && cabal upload --documentation --publish dist-newstyle/graphos-cypher-<version>-docs.tar.gz`
6. Tag the commit `v<version>` and push the tag.

Uploading needs the maintainer's Hackage credentials (`~/.config/cabal/config`
or `--token`); none are stored in this repository.

## License

MIT, see [LICENSE](LICENSE).
