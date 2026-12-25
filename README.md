# tree-sitter-requirements

[![CI](https://github.com/grammar-grove/tree-sitter-requirements/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-requirements/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for [pip requirements files](https://pip.pypa.io/en/stable/reference/requirements-file-format/), maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [tree-sitter-grammars/tree-sitter-requirements](https://github.com/tree-sitter-grammars/tree-sitter-requirements)
with its history. Upstream changes are merged in by hand; the
[polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced commit.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Known limitations

- A `#` with no whitespace before it is not a comment to pip. The tree is marked as having an error, but the recovery
  still yields a `comment` node and no visible `ERROR` node.
- Templated files (Jinja in a `requirements.txt`) do not parse: they are Jinja until rendered, not requirements files.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE), with the upstream authors' copyright retained.
