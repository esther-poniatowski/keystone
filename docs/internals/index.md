# Internals

Developer documentation for {{ package_name }}'s architecture and implementation.

- [Architecture](architecture.md)
- [Design Principles](design-principles.md)
- [Command-Line Conventions](cli-conventions.md)

## Documentation layout

| Folder | Content | Read by Sphinx |
| --- | --- | --- |
| `docs/guide/`, `docs/internals/`, `docs/adr/` | Hand-written Markdown | No |
| `docs/_src/` | Sphinx configuration and one page of `automodule` directives per subpackage | Yes |
| `docs/api/` | API reference generated from the docstrings, committed so that GitHub displays it | No |
| `docs/_build/` | Cache and HTML preview, ignored by Git | No |

Only `docs/_src/index.md` holds a `{toctree}`, since GitHub displays that directive as raw text. The
prose pages link to each other with plain Markdown links.

After a change of a docstring, regenerate the API reference and commit it with the change:

```sh
make -C docs api
```

The CI builds the HTML preview from `docs/_src/`.
