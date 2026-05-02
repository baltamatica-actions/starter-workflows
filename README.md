# Baltamatica Starter Workflows

Starter workflow templates for `baltamatica-actions`.

These examples are intentionally small and production-oriented. They use
`setup-baltamatica` first, then one of `run-command`, `run-tests`, or
`run-build`.

## Templates

| Template | Use case |
| --- | --- |
| `baltamatica-command.yml` | Smoke-test a command or script. |
| `baltamatica-tests.yml` | Run tests and emit JUnit/Cobertura report files. |
| `baltamatica-build.yml` | Run standard build tasks such as `test package`. |
| `baltamatica-matrix.yml` | Test across Linux, Windows, and macOS. |

Set `BALTAMATICA_LICENSE_TOKEN` as a repository secret when CI licensing is
required.
